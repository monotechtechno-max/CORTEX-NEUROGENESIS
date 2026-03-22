# Active Context: CORTEX — Build the Mind

## Current State

**Project Status**: CORTEX game deployed and running

The project has been transformed from a blank Next.js starter template into a fully functional 3D neural network strategy game called "CORTEX — Build the Mind".

## Recently Completed

- [x] Added CORTEX game as standalone HTML file in `public/cortex.html`
- [x] Updated `src/app/page.tsx` to embed the game via iframe
- [x] Updated layout metadata (title, description, lang="de")
- [x] TypeScript and ESLint checks pass clean
- [x] Committed and pushed to remote

## Current Structure

| File/Directory | Purpose | Status |
|----------------|---------|--------|
| `public/cortex.html` | Full CORTEX game (Three.js, vanilla JS) | ✅ Active |
| `src/app/page.tsx` | Embeds cortex.html via iframe | ✅ Active |
| `src/app/layout.tsx` | Root layout with CORTEX metadata | ✅ Active |
| `src/app/globals.css` | Global styles (minimal, game has own CSS) | ✅ Ready |
| `.kilocode/` | AI context & recipes | ✅ Ready |

## Game Architecture

- **Rendering**: Three.js r128 (loaded via CDN)
- **Language**: German (de) UI
- **Game Mechanics**:
  - 5 node types: RELAY, DAMPENER, AMPLIFIER, SPLITTER, FILTER
  - Progressive tier unlocking system (tiers 0–4)
  - 5 layers (Schicht I–V) unlocked after waves
  - 4 signal colors: BLUE, RED, GREEN, GOLD
  - Heat/burnout system, resonance bonus, BFS pathfinding
  - Wave-based signal delivery from INPUT → OUTPUT
- **Controls**: Mouse (LMB drag rotate, RMB pan, scroll zoom), WASD pan, keyboard shortcuts

## Current Focus

The game is fully functional. Potential future improvements:
- Convert from standalone HTML to React components with Three.js fiber
- Add persistence (save/load game state)
- Add more waves beyond wave 9
- Mobile-optimized controls
- Sound effects

## Session History

| Date | Changes |
|------|---------|
| Initial | Template created with base setup |
| 2026-03-22 | Added CORTEX neural network strategy game |
