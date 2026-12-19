# Chess Boxing..?

체스를 두다가 돈을 걸고 싸우고, 다시 체스로 돌아오는 1대1 온라인 브라우저 게임이에요. 여기에는 사이트에 올릴 빌드 결과만 있어요.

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
3. 확인: `/chessboxing/`을 열고 Play를 눌러요. 친구 초대 링크는 `/chessboxing/play/?room=방코드`예요.

새 버전으로 바꿀 때는 `play/` 안의 파일을 모두 함께 바꿔야 해요.

## 알아 둘 것

- 제일 큰 파일은 `play/index.wasm`(약 39.5MB)이에요. 100MB를 넘는 파일은 없어요.
- 스레드를 쓰지 않아서 COOP/COEP 같은 특수 헤더 설정이 필요 없어요. GitHub Pages에 그대로 올려도 돼요.
- 온라인 대전은 Firebase(익명 로그인, 실시간 데이터베이스)와 플레이어끼리의 직접 연결(WebRTC)을 써요. 최근 10판의 전적과 기보가 Firebase에 저장돼요.
- 플레이어끼리 직접 연결하므로 상대에게 IP 주소가 전달될 수 있어요.
- 지금 개인정보처리방침(1, 2번)과 About 페이지에는 로그인, 서버, 데이터베이스가 없고 기록은 브라우저에만 남는다고 되어 있어요. 이 게임은 예외라는 설명을 공개 전에 추가해 주세요.
- 키보드와 마우스가 있는 PC 브라우저용이에요.
