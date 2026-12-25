# 체스복싱 서버 설명 (Firebase)

이 문서는 저장소 주인과 그 AI가 서버 부분을 검토할 때 읽는 문서예요. 게임 소스 코드(`net/*.gd`)를 직접 확인하고 썼어요. 소스는 이 저장소에 없고 은호의 PC에 있어요. 여기에는 빌드 결과만 있어서, 코드로 확인하고 싶은 부분은 은호에게 해당 파일을 달라고 하면 돼요.

기준: 2026-12-25, 빌드 번호 `2612251534`

## 1. 지금 상태 (가장 중요)

**Firebase를 쓰는 코드는 빌드에 들어 있지만, 스위치는 꺼져 있어요.** 지금 이 빌드를 사이트에 올려도 Firebase로 가는 요청은 하나도 없어요.

| 항목 | 지금 값 | 뜻 |
|---|---|---|
| `ONLINE_FIREBASE_ENABLED` (`net/firebase_config.gd`) | `false` | 꺼짐. 요청을 보내는 함수가 맨 앞에서 거절해요. |
| 데이터베이스 규칙 (`net/database.rules.json`) | 최신 파일은 게시 확인 안 됨 | 12월 19일에 게시한 기록이 있지만 그 뒤 12월 21일에 파일이 바뀌었어요. 콘솔에 지금 걸린 규칙은 확인하지 못했어요. 전문은 10번에 있어요. |
| App Check (`APP_CHECK_SITE_KEY`, `APP_ID`) | 빈 값 | reCAPTCHA 스크립트를 불러오지 않아요. |
| 중계 서버 TURN (`net/turn_config.gd`) | 빈 목록 | 쓰지 않아요. |

끈 채로 둔 이유는 세 가지예요. 개인정보처리방침이 아직 Firebase를 설명하지 않고, 최신 규칙이 게시됐는지 확인되지 않았고, App Check 키가 없어요. 켜는 순서는 8번에 있어요.

### 꺼짐과 켜짐의 차이

| 기능 | 지금 (꺼짐) | 켠 뒤 |
|---|---|---|
| 봇 대전, 연습장, 전적, 기보 | 됨 | 됨 (똑같음) |
| 랜덤 매칭 | **안 됨** (버튼에 "준비 중") | 됨 |
| 친구 초대 | 됨. 링크를 보내고, 친구가 준 답장 코드를 붙여넣어야 연결돼요. | 됨. 링크만 보내면 바로 들어와요. |
| 초대 링크 모양 | `/chessboxing/play/#join=긴코드` | `/chessboxing/?room=ABCDE` |
| 새로고침 뒤 하던 판으로 돌아가기 | 안 됨 | 됨 (약 25초 안에) |

**주의:** 예전 빌드는 공개 Nostr 중계 서버로 랜덤 매칭을 했어요. 이 빌드에는 Nostr 코드가 없어요. 그래서 예전 빌드를 쓰던 곳을 이 빌드로 바꾸면 Firebase를 켜기 전까지 랜덤 매칭이 사라져요. `csk112514/phoneclimb`의 PR #121에는 예전 빌드가 들어 있고, 이번에 건드리지 않았어요.

## 2. 구조 한눈에 보기

- 게임 서버는 없어요. 대전은 두 브라우저가 WebRTC 데이터 채널로 직접 연결해서 해요. 방장 쪽 브라우저가 판정을 맡아요.
- Firebase는 두 브라우저가 서로를 찾고 연결 정보를 주고받는 데만 써요. 체스 수, 전투, 전적은 Firebase로 가지 않아요.
- Cloud Functions, Firestore, Storage, Hosting, Analytics는 쓰지 않아요.
- Firebase SDK도 쓰지 않아요. 모든 요청은 게임이 HTTPS(REST)로 직접 보내요.

| Firebase 제품 | 용도 | 주소 |
|---|---|---|
| Authentication (익명) | 무작위 ID 발급. 규칙이 "내 방인가"를 판단하는 데 써요. | `identitytoolkit.googleapis.com`, `securetoken.googleapis.com` |
| Realtime Database | 방과 매칭 대기열 | `chessboxing-online-default-rtdb.asia-southeast1.firebasedatabase.app` (싱가포르) |
| App Check | 우리 페이지에서 온 요청인지 확인 (키를 넣어야 동작) | `content-firebaseappcheck.googleapis.com`, `www.google.com/recaptcha/enterprise.js` |

Firebase 프로젝트 ID는 `chessboxing-online`이고 은호의 계정에 있어요.

STUN 서버는 스위치와 상관없이 온라인 대전을 할 때 써요: `stun.cloudflare.com:3478`, `stun.l.google.com:19302`. 브라우저가 자기 공인 IP를 알아내는 용도예요.

## 3. 켰을 때 연결되는 순서

1. **온라인 화면을 열면** 익명 로그인을 하고, 빨리 시작하려고 빈 방을 하나 미리 만들어요. 즉 버튼을 누르기 전에도 익명 ID와 닉네임이 Firebase에 올라가요. 대전 없이 화면을 나가면 그 방을 지워요.
2. **친구 초대:** 방 코드 5글자가 든 링크를 보내요. 친구가 열면 그 방의 손님 자리에 들어가요.
3. **랜덤 매칭:** 자기 방 코드를 대기열에 올려요. 약 0.4초마다 최근 20명을 보고, 나보다 먼저 온 사람의 방으로 들어가요. 게임 빌드 번호가 같은 사람끼리만 만나요.
4. 방장이 offer를, 손님이 answer를 방에 쓰고 양쪽이 ICE 후보를 써요. 이 정보로 브라우저끼리 직접 연결해요.
5. 연결된 뒤 게임 내용은 모두 직접 연결로만 오가요. 대전 중 방은 다시 연결할 때를 위해 남아 있고, 끝나고 나가면 지워요.

## 4. 저장하는 데이터

| 위치 | 필드 | 지워지는 때 |
|---|---|---|
| `rooms/{코드}` | `host`, `guest` (익명 ID), `host_name`, `guest_name` (닉네임, 최대 12자), `ver`, `created`, `round`, `back_host`, `back_guest` (새로고침 후 돌아온 시각) | 방장이 나가거나 페이지를 닫으면 방 전체를 지워요. 손님이 나가면 손님 필드만 지워요. |
| `rooms/{코드}/sig/r{번호}` | `offer`, `answer`, `ice_host`, `ice_guest` (**IP 주소 포함**) | 방과 함께 지워져요. |
| `matchmaking/queue/{익명 ID}` | `code`, `ver`, `since`, `seen` | 짝을 찾거나 취소하면 지워요. 30초 동안 신호가 없으면 다른 플레이어의 게임이 지워요. |
| Authentication | 익명 계정 (무작위 ID, 만든 시각과 마지막 로그인 시각) | **자동으로 지우는 코드는 없어요.** 콘솔에서 지울 수 있어요. |

- 브라우저가 갑자기 꺼지거나 인터넷이 끊기면 삭제 요청이 못 갈 수 있어요. 그러면 방이 남아요. 규칙에 따라 만든 지 2시간이 지난 방은 덮어쓸 수 있지만, 같은 코드가 다시 뽑혀야 덮어쓰이니 **자동 삭제는 아니에요.** 남은 방은 콘솔에서 지워야 해요.
- 플레이어 브라우저에만 남는 것: 닉네임, 꾸미기, 설정, 전적, 최근 10판 기보, 익명 계정의 갱신 토큰(`localStorage`의 `chessboxing.account`).
- 받지 않는 것: 이메일, 비밀번호, 실명, 전화번호, 결제 정보.

## 5. 보안에서 알아 둘 것

- **빌드 안의 Firebase 웹 API 키는 비밀이 아니에요.** 웹 게임에는 원래 공개로 들어가는 식별 값이고, 데이터는 규칙과 App Check가 지켜요. 서비스 계정 키 같은 진짜 비밀 값은 빌드와 이 저장소에 없어요.
- **10번의 규칙을 게시하기 전에 스위치를 켜면 안 돼요.** 콘솔의 규칙이 "테스트 모드"로 열려 있지 않은지도 먼저 확인해야 해요.
- **상대에게 IP 주소가 보여요.** 브라우저끼리 직접 연결하는 방식이라 막을 수 없어요. 지금의 친구 초대도 마찬가지예요. 숨기려면 중계 서버(9번)가 필요해요.
- **치트는 막지 못해요.** 방장 브라우저가 판정하므로 코드를 고친 플레이어가 속일 수 있어요. 순위나 상금이 생기면 이 구조로는 부족해요.
- 닉네임은 길이만 제한하고 욕설은 거르지 않아요.

## 6. 비용

- 무료 요금제(Spark)만 쓰고 결제 수단을 연결하지 않는 계획이에요. 이 상태에서는 한도를 넘으면 돈이 나가지 않고 그 제품이 **그 달 말까지 멈춰요**([Firebase 요금제 설명](https://firebase.google.com/docs/projects/billing/firebase-pricing-plans)).
- Realtime Database 무료 한도는 저장 1GB, 다운로드 월 10GB, 동시 연결 100개예요([Firebase 요금](https://firebase.google.com/pricing), 2026-12-25 확인).
- 먼저 찰 가능성이 큰 것은 다운로드예요. 매칭을 기다리는 사람은 약 0.4초마다 대기열과 방을 읽어요. 사람이 늘면 이 간격을 늘리는 것이 첫 번째 개선점이에요.
- 한도가 차면 랜덤 매칭과 방 만들기가 안 되고, 봇 대전과 연습장은 계속 돼요.

## 7. 개인정보처리방침에 넣을 내용 (제안)

켜기 전에 oddlemma.com의 방침(`src/pages/privacy.astro`)을 고쳐야 해요. "서버나 데이터베이스가 없다"는 문장은 켜는 순간 사실이 아니게 돼요. App Check까지 켜면 "쿠키를 쓰지 않는다"는 문장도 바꿔야 해요. 법적으로 충분한지는 확인하지 못했어요.

수집 항목 (영어 원문용):

> The Site has no accounts that ask for your name, email address or password. When you open the online screen of Chess Boxing..?, Google Firebase briefly holds a random anonymous ID, your nickname, a room code and the game version. When you connect to an opponent, it also holds the connection details your browsers need, which include your IP address and are visible to your opponent. The game removes matchmaking entries when the search ends and rooms when the host leaves; an entry can remain longer if your browser closes unexpectedly. Your settings, win/loss/draw counts and 10 most recent games stay in your browser.

처리 업체:

> Chess Boxing..? uses Google Firebase (Authentication and Realtime Database, hosted in Singapore) to connect players. To find network addresses for direct connections, your browser contacts STUN servers run by Cloudflare and Google.

App Check를 켤 때 더할 문장:

> Google reCAPTCHA (through Firebase App Check) helps block automated abuse. It may use cookies and collect device and browser information, as described in Google's Privacy Policy.

**스위치가 꺼진 지금도** 친구와 대전하면 상대에게 IP가 보이고 STUN 서버에 접속하니, 그 내용은 지금 방침에도 있어야 해요.

## 8. 켜는 순서

누가 할지는 두 사람이 정하면 돼요. 콘솔 작업은 Firebase 프로젝트 권한이 있는 사람이, 빌드는 소스가 있는 은호가 할 수 있어요.

1. 서버 구조와 10번의 규칙을 검토해요. (형)
2. 개인정보처리방침을 고쳐서 게시해요. (형)
3. Firebase 콘솔에서 요금제가 Spark인지, Authentication의 익명 로그인이 켜져 있는지 확인해요. (은호)
4. Realtime Database에 10번의 규칙을 게시해요. (은호)
5. App Check에 웹 앱을 등록해요. 점수형 reCAPTCHA Enterprise 웹 키를 만들 때 허용 도메인에 `oddlemma.com`을 넣어요. 사이트 키와 앱 ID는 공개돼도 되는 값이에요([설정 문서](https://firebase.google.com/docs/app-check/web/recaptcha-enterprise-provider)). (은호)
6. `net/firebase_config.gd`에 사이트 키와 앱 ID를 넣고 `ONLINE_FIREBASE_ENABLED`를 `true`로 바꿔 새로 빌드해요. (은호)
7. 테스트 주소에서 PC 두 대로 친구 초대, 랜덤 매칭, 새로고침 뒤 복귀, 방 삭제를 확인해요.
8. App Check 요청이 정상으로 잡히는 것을 본 다음 콘솔에서 강제 적용을 켜요. 먼저 켜면 정상 플레이어도 막혀요.
9. 사이트의 `play/` 파일을 모두 함께 바꿔요. (형)

`?room=` 초대 링크는 소개 페이지로 들어와요. `chessboxing/index.html`에 이 코드를 게임으로 넘기는 줄을 넣어 두었으니, 소개 페이지를 따로 만들었다면 같은 처리가 필요해요.

문제가 생기면 스위치를 `false`로 되돌린 빌드로 바꾸면 돼요. 급하면 콘솔에서 규칙의 읽기와 쓰기를 모두 `false`로 바꿔 바로 막을 수 있어요.

## 9. 나중 계획: 중계 서버 (지금은 없음)

IP를 숨겨야 하거나(순위, 상금, 스트리머) 회사나 학교 네트워크에서 연결이 자주 안 되면 TURN 중계를 검토해요. 지금 생각하는 안은 Cloudflare TURN이에요. Cloudflare Workers가 짧게 쓰는 임시 열쇠를 발급하고, 비밀 키는 게임 빌드에 넣지 않아요. 이때는 결제 수단 등록이 필요해질 수 있고 방침에도 Cloudflare 중계를 적어야 해요. 아직 만들지 않았어요.

## 10. 데이터베이스 규칙 전문

`net/database.rules.json`의 내용이에요. 이 내용이 콘솔에 게시돼 있는지는 확인하지 못했어요.

```json
{
  "rules": {
    ".read": false,
    ".write": false,
    "matchmaking": {
      "queue": {
        ".read": "auth != null && query.orderByChild === 'seen' && query.limitToLast <= 20",
        ".indexOn": ["seen"],
        "$uid": {
          ".write": "auth != null && (auth.uid === $uid || (!newData.exists() && data.child('seen').val() < now - 30000))",
          ".validate": "newData.hasChildren(['code', 'ver', 'since', 'seen'])",
          "code": { ".validate": "newData.isString() && root.child('rooms').child(newData.val()).child('host').val() === auth.uid" },
          "ver": { ".validate": "newData.isNumber()" },
          "since": { ".validate": "newData.val() === now || newData.val() === data.val()" },
          "seen": { ".validate": "newData.val() === now || newData.val() === data.val()" },
          "$other": { ".validate": false }
        }
      }
    },
    "rooms": {
      "$code": {
        ".read": "auth != null && (data.child('host').val() === auth.uid || data.child('guest').val() === auth.uid)",
        ".write": "auth != null && (!data.exists() || data.child('host').val() === auth.uid || data.child('created').val() < now - 7200000) && (!newData.exists() || newData.child('host').val() === auth.uid)",
        ".validate": "$code.matches(/^[A-HJKMNP-Z2-9]{5}$/) && newData.hasChildren(['host', 'host_name', 'ver', 'round', 'created'])",
        "host": { ".validate": "newData.val() === auth.uid || newData.val() === data.val()" },
        "host_name": { ".validate": "newData.isString() && newData.val().length <= 12" },
        "ver": { ".validate": "newData.isNumber()" },
        "round": { ".validate": "newData.isNumber()" },
        "created": { ".validate": "newData.val() === now || newData.val() === data.val()" },
        "guest": {
          ".write": "auth != null && ((!data.exists() && newData.val() === auth.uid && data.parent().child('host').exists() && data.parent().child('host').val() !== auth.uid && data.parent().child('created').val() > now - 7200000) || (data.val() === auth.uid && !newData.exists()))",
          ".validate": "newData.isString()"
        },
        "guest_name": {
          ".write": "auth != null && (newData.parent().child('guest').val() === auth.uid || data.parent().child('guest').val() === auth.uid)",
          ".validate": "newData.isString() && newData.val().length <= 12"
        },
        "back_host": {
          ".write": "auth != null && data.parent().child('host').val() === auth.uid && newData.exists()",
          ".validate": "newData.val() === now || newData.val() === data.val()"
        },
        "back_guest": {
          ".write": "auth != null && data.parent().child('guest').val() === auth.uid && newData.exists()",
          ".validate": "newData.val() === now || newData.val() === data.val()"
        },
        "sig": {
          "$round": {
            ".validate": "$round.matches(/^r[0-9]{1,4}$/)",
            "offer": { ".validate": "newData.isString() && newData.val().length < 20000" },
            "answer": {
              ".write": "auth != null && root.child('rooms').child($code).child('guest').val() === auth.uid",
              ".validate": "newData.isString() && newData.val().length < 20000"
            },
            "ice_host": {
              "$n": {
                ".validate": "newData.hasChildren(['m', 'i', 'c']) && newData.child('c').isString() && newData.child('c').val().length < 1000"
              }
            },
            "ice_guest": {
              ".write": "auth != null && root.child('rooms').child($code).child('guest').val() === auth.uid",
              "$n": {
                ".validate": "newData.hasChildren(['m', 'i', 'c']) && newData.child('c').isString() && newData.child('c').val().length < 1000"
              }
            },
            "$other": { ".validate": false }
          }
        },
        "$other": { ".validate": false }
      }
    }
  }
}
```

이 규칙을 읽으면서 찾은, 켜기 전에 고치면 좋은 점이에요.

1. **ICE 후보의 크기 제한이 덜 촘촘해요.** `c`만 1,000자 미만으로 막고 `m`과 `i`의 형식과 길이, 그 밖의 필드, 후보 개수는 막지 않아요. 로그인한 사람이 자기 방에 큰 데이터를 넣어 저장 한도를 채울 수 있어요. `m`은 짧은 문자열, `i`는 숫자로 제한하고 `$other`를 거절하면 돼요.
2. **한 사람이 만들 수 있는 방 수에 제한이 없어요.** 익명 가입은 누구나 할 수 있어서 규칙만으로는 막기 어려워요. App Check 강제 적용이 이 부분을 줄여 줘요.
3. **대기열에 있는 방 코드는 로그인한 사람이면 볼 수 있어요.** 랜덤 매칭에 필요한 동작이에요. 다만 게임을 고친 사람이 빈 방에 계속 들어가 매칭을 방해할 수는 있어요.

## 11. 검토할 때 확인할 것

이 저장소만으로 확인할 수 있는 것:

- [ ] 브라우저 개발자 도구의 네트워크 탭을 열고 게임을 했을 때 `googleapis.com`과 `firebasedatabase.app` 요청이 없다. (꺼짐 확인)
- [ ] 저장소에 서비스 계정 키나 개인 키가 없다.

규칙(10번)에서 확인할 것:

- [ ] 쓸 수 있는 곳이 `matchmaking/queue`와 `rooms/{코드}`뿐이다.
- [ ] 로그인한 사람만 읽고 쓸 수 있고, 남의 방과 대기열 항목은 고칠 수 없다. (30초 지난 대기열 항목 삭제는 예외)
- [ ] 방을 코드 없이 목록으로 훑어볼 수 없다. (IP가 든 연결 정보가 새지 않는지)
- [ ] 닉네임 길이와 연결 정보의 크기에 상한이 있고, 정해지지 않은 필드는 거절한다.

소스를 받아서 확인할 것:

- [ ] 로그인 요청이 `net/firebase_rest.gd`의 익명 가입과 토큰 갱신뿐이다.
- [ ] 전적과 기보는 `net/local_records.gd`로 브라우저에만 저장된다.

함께 정할 것:

- [ ] 남은 방과 익명 계정을 얼마나 자주 정리할지, 누가 할지.
- [ ] Firebase 프로젝트에 형도 권한을 가질지.
