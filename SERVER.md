# Server / 서버

Replaces the earlier Firebase description: this build does not use Firebase.
예전 Firebase 설명을 대신해요. 이 빌드는 Firebase를 쓰지 않아요.

## English

- **What it is:** a small Cloudflare Worker (Durable Objects, free plan) at `https://chessboxing-rooms.chessboxing-game.workers.dev`. It only introduces two players to each other (signaling).
- **How players meet:** the host creates a room and gets a 4-letter code. The friend types the code or opens the invite link `/chessboxing/play/?room=ABCD`. A room takes two players and closes if nobody joins within 30 minutes.
- **After that** the two browsers talk directly over WebRTC. Moves and fights do not go through the server. The connection to it stays open during a match, so that a player who reloads the page can come back.
- **IP addresses:** because the connection is direct, each player's IP address is visible to the other. The intro page and the game say so. Cloudflare sees the IP address of whoever connects, and to find their own address the browsers ask public STUN servers (Cloudflare, Google).
- **What is kept:** no accounts, no database, no logs. Names and codes exist only while the connection is open; the only thing written down is the time at which an idle room is to be closed.
- **Who may connect:** pages on `oddlemma.com` and `www.oddlemma.com` (and a developer's own PC). On another domain, online play will not work until that domain is added on the server.
- **Limits:** when the free plan's daily share is used up, new rooms cannot be opened until the next day; matches already running go on. There is no relay (TURN), so some networks cannot connect to each other.

## 한국어

- **무엇인지:** Cloudflare Worker(Durable Objects, 무료 요금제)로 만든 작은 서버예요. 주소는 `https://chessboxing-rooms.chessboxing-game.workers.dev`이고, 두 사람을 만나게만 해 줘요.
- **만나는 방법:** 방을 만들면 4글자 코드가 나와요. 친구가 코드를 넣거나 초대 링크 `/chessboxing/play/?room=ABCD`를 열면 들어와요. 방에는 두 명까지 들어오고, 30분 동안 아무도 안 오면 닫혀요.
- **그 뒤에는** 두 브라우저가 WebRTC로 직접 주고받아요. 체스 수와 전투는 서버를 거치지 않아요. 새로고침한 사람이 돌아올 수 있게 판이 도는 동안 서버 연결은 열어 둬요.
- **IP 주소:** 직접 연결이라서 서로의 IP 주소가 상대에게 보여요. 소개 페이지와 게임 안에 안내가 있어요. Cloudflare는 접속한 사람의 IP를 보고, 브라우저는 자기 주소를 알아내려고 공개 STUN 서버(Cloudflare, Google)에 물어봐요.
- **남기는 것:** 계정, 데이터베이스, 로그가 없어요. 이름과 코드는 연결이 열려 있는 동안만 있고, 적어 두는 것은 빈 방을 닫을 시각뿐이에요.
- **접속할 수 있는 곳:** `oddlemma.com`과 `www.oddlemma.com`의 페이지(와 개발하는 사람의 PC)예요. 다른 주소에 올리면 서버에 그 주소를 더하기 전까지 온라인 대전이 안 돼요.
- **한도:** 무료 요금제의 하루 한도를 다 쓰면 다음 날까지 새 방을 못 만들어요. 이미 하던 판은 계속돼요. 중계 서버(TURN)가 없어서 어떤 인터넷끼리는 연결이 안 될 수 있어요.
