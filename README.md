# 🎈 The Hangout

<p align="center">
  <strong>A single-file, offline-capable party game for friends.</strong><br>
  Banter, dares, trivia, charades, and confessions. Play on one device or sync a whole room.
</p>

Built as one HTML file with zero build steps, zero backend, and zero accounts. Drop it on any static host, share the link, and play.

> Looking for the couples version? That lives [here](https://github.com/MmedaraU/couple-games) with its own README.

---

## Features

- **1,000+ prompts** across a curated set of decks — from lighthearted Nigerian banter to deep conversations, dares, charades, and spicy confessions.
- **Merged Decks** — A few decks are combined for variety:
  - **Banter** = Naija Banter + Friendship.
  - **Charades** = Classic Charades + Bible Charades.
  - **Hot Takes & Dilemmas** — Controversial opinions and "Would You Rather" scenarios (currently selectable as separate chips or combined, depending on your `FILTERS` setup).
- **Timed Game Modes** — Charades (60s), Song Association (30s), and Bible Trivia & Riddles (20s) run on a live countdown bar. Trivia awards speed bonuses: under 5s = 3 points, under 10s = 2 points, otherwise 1 point.
- **Real-time Party Mode** — One host, unlimited guests. Everyone sees the same card, the same timer, and the same scores in sync. Guests dedup on rejoin via a persistent client ID.
- **Seating-Agnostic Real Talk** — Prompts are framed as "Pick someone in the room" or "The person who spoke last," so the game works in a circle, on a couch, or over a video call.
- **Interactive Trivia** — Hints, answers, and a live guess feed where the host can award points to correct guesses.
- **Dark mode** — Light, Dark, and System themes, saved per device, with no flash of light content on load.
- **Fully responsive** — Works beautifully on phones, tablets, and laptops.

---

## Quick Start

### On one device
1. Download `index.html` (or copy the code into a file with that name).
2. Double-click it to open in any modern browser.
3. Pick a deck, tap **Next Card**, and read the prompt aloud.

### Long-distance or multiple devices
1. Open the file on one device and tap **🎉 Party → Host a Party**.
2. Share the 4-character code, link, or QR code with your friends.
3. They open the link or join by typing the code. Both screens will stay in perfect sync.

*Party Mode requires internet access for the initial WebRTC peer connection. Solo mode works fully offline.*

---

## How to Play

- **Next Card:** Tap the button, swipe left, or press `Space / → / Enter`.
- **Action Cards (Leave It or Drop It):** Tap **😎 EASY** or **❌ NO CHANCE** (press `1` or `2`). Choosing either fires confetti and moves to the next card automatically.
- **Scoring Cards:** Everyone taps **✋ I HAVE** or **🙅 I HAVEN'T** on their own device. The host can reveal the live scorecard.
- **Trivia Cards:** Tap **💡 Hint** for a nudge, or **👁️ Reveal Answer** to see the solution. If you're a guest, type your guess into the box; the host sees a live feed and can award points.
- **The Guide:** An interactive intro overlay appears on first open. Reopen it anytime with the **❓** button in the header.

---

## The Decks

| Deck                       | Key              | Emoji | Prompts | Notes                                                            |
| :------------------------- | :--------------- | :---- | :------ | :--------------------------------------------------------------- |
| **Classic Mix**            | `all`            | 🎲     | ~700+   | Excludes Charades, Heart to Heart, NHIE, Confessions, Song Assoc |
| **Banter**                 | `banter`         | 🇳🇬     | 180     | Naija Banter + Friendship (merged)                               |
| **Heart to Heart**         | `realtalk`       | 💗     | 100     | Deep questions, perception, and reflection                       |
| **Leave It or Drop It**    | `doam`           | 🔥     | 84      | Dares and physical challenges                                    |
| **Charades**               | `charades`       | 🎭     | 200     | General + Bible Charades (merged, 60s timer)                     |
| **Bible Trivia & Riddles** | `trivia`         | ✝️     | 190     | Trivia & riddles (20s timer, scoring)                            |
| **Pick Your Poison**       | `wouldyourather` | ☠️     | 50      | "Would You Rather" dilemmas                                      |
| **Hot Takes**              | `hottakes`       | 🔥     | 100     | Controversial opinions                                           |
| **Never Have I Ever**      | `nhie`           | 🙊     | 110     | 18+                                                              |
| **Confessions**            | `confessions`    | 🤫     | 110     | 18+                                                              |

> Counts are computed dynamically at runtime via `deckCount()`. If you add or remove prompts from `RAW`, the numbers update automatically. `Song Association` (`songassoc`, 100 prompts, 30s timer) also exists in `DECKS` but is currently hidden from `FILTERS` unless you add it back.

---

## Safety & Privacy

- **Consent is continuous.** Ticking the 18+ gate is the start of consent, not the end. Anyone can stop, pause, or skip at any time.
- **Skip is always free.** Skipping has no counter, no record, and no penalty.
- **Privacy:** Everything runs in the browser. Party Mode is peer-to-peer; the only data leaving your device is the current card, the draw counters, the timer state, and the votes/guesses for scoring decks.

---

## Technical Stack & Customization

- **Stack:** HTML, CSS, Vanilla JavaScript. No frameworks, no build steps.
- **Sync:** WebRTC via [PeerJS](https://peerjs.com/).
- **Audio/Visuals:** Canvas 2D (confetti) and Web Audio API (synthesized sounds).
- **Storage:** LocalStorage is used for theme, sound, intro-seen state, and guest name.

### Customizing the Game
All content is managed in the `<script>` tag in `index.html`:
- `RAW`: The prompt arrays. Add strings for plain cards, or `{ text, answer, hint }` objects for trivia.
- `RAW_SOURCES`: Maps deck keys to one or more `RAW` arrays. This is how merges work (e.g., `banter: ["naija", "friends"]`, `charades: ["charades", "biblec"]`).
- `DECKS`: Defines labels, emojis, colors, and flags: `mature`, `scoring`, `timer` (in seconds).
- `FILTERS`: Defines what appears in the chip row and deck-selection sheet.

---

## Deployment

Everything lives in a single HTML file. Host it anywhere static. **HTTPS is required for Party Mode** (WebRTC).

- **GitHub Pages:** Commit the file, go to Settings → Pages, and select your branch.
- **Netlify:** Drag the folder onto [app.netlify.com/drop](https://app.netlify.com/drop).
- **Vercel:** Run `vercel --prod` in the directory.

---

## License

Free to use, modify, and share for personal use. All prompt content is original and written for this project. **Play responsibly.**