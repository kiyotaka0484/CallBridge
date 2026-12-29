# CallBridge

A browser-based trick-taking card game: **1 human player vs 3 AI opponents**, played with a standard 52-card deck.

Bid how many tricks you think you will win (1–13), follow suit, use trump cards strategically, and try to hit your call exactly.

## Features

- Full Call Bridge gameplay: bidding, trick play, trump suit, and scoring
- 3 AI opponents with difficulty levels
- Strategic AI bidding and card play
- Responsive interface that works on desktop and mobile
- Smooth animations and celebratory effects

## Tech Stack

- React 19 + TypeScript
- Vite
- Tailwind CSS 4
- Motion (animations)
- Lucide icons

## Run Locally

```bash
npm install
npm run dev
```

Then open the local URL Vite prints (default port 3000).

## Build

```bash
npm run build
npm run preview
```

## How to Play

1. Each player is dealt 13 cards and a trump suit is set.
2. Bid the number of tricks (1–13) you expect to win.
3. The player who leads a trick sets the suit; others must follow suit if they can.
4. The highest card of the led suit wins the trick, unless a trump card is played — the highest trump wins.
5. Score points for meeting your bid; miss it and you lose points.

## Author

Built by [Md. Naziur Rahman (Himel)](https://github.com/kiyotaka0484).
