# PokÃ©mon Chess â€” Where Strategy Meets the PokÃ©mon World

A PokÃ©mon-themed chess battle game: classic chessboard strategy blended with PokÃ©mon pieces, abilities, energy systems, evolutions, and battle animations â€” plus an AI opponent that "thinks" on screen.

## âœ¨ Features

- Full chessboard gameplay with PokÃ©mon pieces
- Abilities system with animated ability panels, energy bars & counters
- Evolution animations and cards
- Battle event toasts, AI thinking indicator, game-over & match-info modals

## ðŸ› ï¸ Tech Stack

- React + TypeScript + Vite
- Tailwind CSS, Motion (Framer Motion)
- `chess.js` for rules, `@google/genai` for AI features

## ðŸš€ Setup Guide

### Prerequisites

- Node.js 18+

### Run locally

```powershell
git clone https://github.com/bhnandan313-pixel/POKE_CHESS.git
cd POKE_CHESS
npm install
Copy-Item .env.example .env   # then set GEMINI_API_KEY (and APP_URL if needed) in .env
npm run dev                   # Vite dev server on http://0.0.0.0:3000
```

### Production build

```powershell
npm run build
npm run preview
```

### Checks

```powershell
npm run lint   # tsc --noEmit type check
npm test       # vitest run
```

## ðŸ“ Project Structure

```
src/
â”œâ”€â”€ App.tsx
â”œâ”€â”€ components/
â”‚   â”œâ”€â”€ Chessboard/        # Board UI
â”‚   â”œâ”€â”€ Abilities/         # Ability panels, energy bars
â”‚   â”œâ”€â”€ Evolution/         # Evolution animations & cards
â”‚   â”œâ”€â”€ BattleEvents/      # Battle toasts
â”‚   â”œâ”€â”€ GameControls/      # Controls & energy counter
â”‚   â”œâ”€â”€ GameOver/          # Game-over modal
â”‚   â”œâ”€â”€ MatchInfo/         # Match info modal
â”‚   â””â”€â”€ AiThinkingIndicator/
â””â”€â”€ assets/images/         # PokÃ©mon artwork
```

---

*Made by [Nandan B H](https://github.com/bhnandan313-pixel)*
