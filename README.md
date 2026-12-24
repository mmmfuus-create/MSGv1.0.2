# MSG (MahjongSolitaireGame) v1.0.2

Mahjong solitaire in one HTML file.

## Features
- Layouts: Pyramid, City, Random; boards from 3×3 to 50×50
- Tile color themes and shapes
- Auto-zoom, seeds up to 10 digits, record saving

## Files
- `MSGv1.0.2.zip` — game archive
  - `game/MSGv1.0.2.html` — the game itself
  - `game/icon-64.png`, `game/icon-180.png` — icons
  - `records/` — records folder

## Run
1. Unzip the archive.
2. Open `game/MSGv1.0.2.html` in a browser.
   The HTML and icons must be in the same folder.

## Controls
- Click/tap free tiles to select a pair
- `Undo move` / `Ctrl+Z` — undo move
- `Shuffle` — reshuffle tiles
- `Random` — new random layout
- ⚙ Settings — shadows/animations/volume toggles and device info

## Seeds and records
- Seed: digits only, maximum 10.
- Empty field + Enter — new random seed.
- At the end of the game the **Save record** button saves `MSG-record-<seed>.txt`.
- On Android the record is downloaded to Downloads.
