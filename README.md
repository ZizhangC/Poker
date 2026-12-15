# 德州扑克六人桌

A browser Texas Hold'em table: play against 5 robot opponents with different styles, or open an online table where friends join from a link with no account.

**Play:** https://zizhangc.github.io/Poker/

## Playing with friends

1. Open the page and click **联机对战** (Online play).
2. Choose how many humans (including you) and robots, enter names, and click create.
3. Copy each friend's personal invite link and send it to that friend. Clicking it seats them; no sign-up needed.
4. Click **开始游戏** (Start game) when everyone is in.

Your browser runs the table (dealing, robots, timers), so keep the page open while you play. Friends connect directly to your browser through [PeerJS](https://peerjs.com/), a free public connection service. A few strict office or school networks block direct browser connections; if a friend can't connect, have them try a phone hotspot or home network.

## Files

- `index.html` — the whole game
- `peerjs.min.js` — PeerJS 1.5.4 (MIT license), used for online play
