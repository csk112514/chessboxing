# Chess Boxing..?

체스를 두다가 돈을 걸고 싸우고, 다시 체스로 돌아오는 1대1 브라우저 게임이에요. 친구나 봇과 할 수 있어요. 게임과 소개 페이지는 영어로만 나와요. 여기에는 사이트에 올릴 빌드 결과만 있고, 게임 소스는 없어요.

**온라인 대전에 쓰는 서버 설명은 [SERVER.md](SERVER.md)에 있어요.**

| 폴더 | 내용 |
|---|---|
| `chessboxing/index.html` | 소개 페이지 (영어), 그림, 트레일러 |
| `chessboxing/play/` | 게임 (Godot 4.7 웹 빌드) |

## oddlemma.com에 넣는 방법

1. `chessboxing/` 폴더를 사이트 저장소의 `public/chessboxing/`으로 그대로 복사해요. 소개 페이지가 들어 있어서 `src/pages/`에 따로 만들지 않아도 돼요.
2. 첫 화면 목록(`src/pages/index.astro`의 `games`)에 아래 줄이 없으면 넣어요.

   ```js
   { slug: 'chessboxing', name: 'Chess Boxing..?', line: 'Losing at chess? Bring a hammer.', image: 'chessboxing/trailer.jpg', platforms: ['desktop'] as ('desktop' | 'mobile')[] },
   ```
3. 확인: `/chessboxing/`을 열고 Play free를 눌러요. 친구 초대 링크는 `/chessboxing/play/?room=ABCD`예요.

새 버전으로 바꿀 때는 `play/` 안의 파일을 모두 함께 바꿔야 해요. 버전이 다른 두 사람은 서로 만날 수 없어요.

## 알아 둘 것

- 제일 큰 파일은 `play/index.wasm`(약 39.5MB)이에요. GitHub Pages가 압축해서 보내서, 처음 열 때 받는 양은 약 15MB예요.
- `play/shaders.json`은 첫 로딩을 줄이는 파일이에요. 없어도 게임은 되지만 첫 판 전에 더 기다려요.
- 스레드를 쓰지 않아서 COOP/COEP 같은 특수 헤더 설정이 필요 없어요. GitHub Pages에 그대로 올려도 돼요.
- 계정과 데이터베이스가 없어요. 전적과 최근 10판의 기보는 플레이어의 브라우저(localStorage)에만 남아요.
- 친구 대전은 4글자 방 코드나 초대 링크로 만나고, 그 뒤에는 두 브라우저가 직접 연결돼요(WebRTC). 그래서 상대에게 IP 주소가 보여요. 소개 페이지와 게임 안에 안내가 있어요.
- 중계 서버(TURN)가 없어서 어떤 인터넷끼리는 연결이 안 될 수 있어요.
- 키보드와 마우스가 있는 PC 브라우저용이에요.
