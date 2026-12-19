# Chess Boxing..?

체스를 두다가 돈을 걸고 싸우고, 다시 체스로 돌아오는 1대1 브라우저 게임이에요. 모르는 사람, 친구, 봇과 할 수 있어요. 여기에는 사이트에 올릴 빌드 결과만 있어요.

| 폴더 | 내용 |
|---|---|
| `chessboxing/index.html` | 소개 페이지 (영어가 기본, 한국어 버튼 있음), 그림, 트레일러 |
| `chessboxing/play/` | 게임 (Godot 4.7 웹 빌드) |

## oddlemma.com에 넣는 방법

1. `chessboxing/` 폴더를 사이트 저장소의 `public/chessboxing/`으로 그대로 복사해요. 소개 페이지가 들어 있어서 `src/pages/`에 따로 만들지 않아도 돼요.
2. 첫 화면 목록(`src/pages/index.astro`의 `games`)에 한 줄 넣어요.

   ```js
   { slug: 'chessboxing', name: 'Chess Boxing..?', line: 'Losing at chess? Bring a hammer.', image: 'chessboxing/trailer.jpg', platforms: ['desktop'] as ('desktop' | 'mobile')[] },
   ```
3. 확인: `/chessboxing/`을 열고 Play를 눌러요. 친구 초대 링크는 `/chessboxing/play/#join=코드`예요.

새 버전으로 바꿀 때는 `play/` 안의 파일을 모두 함께 바꿔야 해요.

## 알아 둘 것

- 제일 큰 파일은 `play/index.wasm`(약 39.5MB)이에요. 100MB를 넘는 파일은 없어요.
- 스레드를 쓰지 않아서 COOP/COEP 같은 특수 헤더 설정이 필요 없어요. GitHub Pages에 그대로 올려도 돼요.
- 로그인, 데이터베이스, 우리 쪽 서버가 없어요. 전적과 최근 10판의 기보는 플레이어의 브라우저(localStorage)에만 남아요.
- 대전은 두 브라우저가 직접 연결돼요(WebRTC). 자기 주소를 알아내려고 공개 STUN 서버(Cloudflare, Google)에 물어봐요. 친구 초대 링크와 답장 코드는 플레이어가 메신저로 직접 주고받아요.
- 랜덤 매칭은 공개 Nostr 중계 서버(nos.lol, relay.primal.net, offchain.pub)를 잠깐 거쳐요. 연결 정보는 상대만 풀 수 있게 암호화하고, 저장되지 않는 종류의 메시지로 보내요.
- 상대와 중계 서버 운영자에게 IP 주소가 보일 수 있어요.
- 개인정보처리방침에 넣을 문장은 사이트 PR(csk112514/phoneclimb#121) 설명에 있어요.
- 키보드와 마우스가 있는 PC 브라우저용이에요.
