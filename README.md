# Parkerandaustin

**Decathlon Duel** — a two-player, ten-game tournament for Parker and Austin, played in the browser.

Open the site, pick your side, and when the other player is online, invite them. Players connect directly peer-to-peer; the page finds your rival automatically — no room codes, no accounts, no backend to run.

## The gauntlet

Ten rounds, one per game — most rounds won takes the series (sudden death if it's tied):

1. **Math Blitz** — shared addition problems, first to 5 correct
2. **Perfect Timing** — stop the clock closest to 5.00 seconds
3. **Word Scramble** — unscramble the word, first submission wins
4. **Number Hunt** — deduce the secret number with higher/lower hints
5. **Trivia Blitz** — tech trivia, first correct answer wins
6. **Code Break** — Mastermind-style color code cracking
7. **Minesweeper Mini** — race to clear a 5×5 board
8. **Typing Duel** — best-of-three 15-second typing tests
9. **Connect Four** — classic, first to four in a row
10. **Logo Guess** — name the logo before it's fully revealed

## How it works

- Purely static site — `index.html` plus a few plain-JS modules (`engine.js` game logic, `data.js` question/word banks, `logos.js` logo art).
- Peer-to-peer data channel between the two browsers (WebRTC via PeerJS public signaling), with the inviting player's browser running the authoritative game engine.
- Deploys as-is on GitHub Pages (served from the `main` branch root). No build step.

## Run it locally

Any static file server works:

```sh
npx serve .        # or: python3 -m http.server
```

Open the URL in two browser windows (one normal, one private) and invite each other.