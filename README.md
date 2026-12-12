# DnD Dashboard

A single-file battle-map display for a TV lying flat on the table. The DM runs it on a laptop; a second window goes fullscreen on the TV and shows only what the players should see. Players use physical minis on top of the TV.

No install, no server, no build step: open `index.html` in Chrome or Edge.

## Quick start

1. Open `index.html` in Chrome or Edge.
2. **New** campaign → pick the folder with your maps (zipped map packs are fine).
3. Click **Open player window**, drag it to the TV, double-click it for fullscreen.
4. Pick a map from the sidebar and reveal areas as the party explores.

## Features

**Maps**
- Reads images and videos straight out of `.zip` map packs, without extracting anything to disk.
- Groups Day/Night and Grid/Gridless versions of the same map into one entry; toggle with ☀/☾ (N) and Grid/Gridless. Fog and drawings are kept when switching versions.
- Sorts maps in Curse of Strahd play order (edit `CAMPAIGN_ORDER` in the script for other campaigns or routes; unknown folders sort after it).
- Skips UVTT/Foundry data, transparent layer packs, "Unedited" duplicates and tokens.
- Very large maps are downscaled to 8192 px for display.

**Fog of war**
- Reveal (1) / Hide (2) with a round soft brush, a square brush, or **Cell** mode that reveals whole grid squares per click. `S` cycles the shape; `,` `.` (or `[` `]`, Alt+wheel) change the size.
- **Detect grid** finds the printed grid automatically. When a pack has both grid and gridless versions it compares them, which is exact. You can also type the number of squares across.

**TV view**
- The yellow box on the DM screen is what the TV shows. Wheel = zoom at cursor, right-drag = move, Shift+click = center, Shift+drag = frame an area.
- Map rotation (Q / E), **Auto-fit (A)** to the TV's aspect ratio, **Fill**, and table rotation (R) for which side the players sit on.
- **Blackout (B)** for scene changes.

**Drawing & tokens** (keys 4–9)
- Pen, arrows, text, numbered tokens (Small to Gargantuan, double-click = defeated), move and erase.
- 8 colors, Ctrl+Z undo, **Show on TV (D)** toggle for DM-only notes.
- Drawings and tokens sit under the fog, so nothing in unrevealed areas leaks to the TV. Text stays upright on both screens.

**Weather & mood**
- Rain, snow, mist, embers, fireflies, lightning, and wind.
- Moods: night, dusk, torchlight, blood moon, eerie, underwater, feywild, darkness.
- One-click presets.

**Saving**
- Fog, TV view, grid, drawings and effects are saved per map in the browser (IndexedDB), automatically every few seconds.
- **Export / Import** a campaign as a `.json` file for backup or moving to another PC.

## Keyboard

| Key | Action |
| --- | --- |
| 1 / 2 / 3 | Reveal / Hide / Move view |
| 4–9 | Pen / Arrow / Text / Token / Move / Erase |
| S | Cycle brush shape |
| , . or [ ] | Brush size (line width while drawing) |
| F / G / D | Fog / Grid overlay / Drawings on TV |
| R / Q / E / A | Table rotation / Map rotate left / right / Auto-fit |
| N | Day ↔ Night version |
| B | Blackout |
| Space | Play/pause video maps |
| PgUp / PgDn | Previous / next map |
| Ctrl+Z | Undo drawing |
| Del | Delete item under cursor |

## Notes

- Chrome/Edge remember the map folder between sessions. After a browser restart, click **Reconnect** once (the browser asks for permission again). Other browsers fall back to picking the folder each session.
- Saves live in the browser profile. Clearing site data deletes them, so use **Export** for backups.
- Map packs are not included and are git-ignored.

## License

[MIT](LICENSE) – free to use, copy, modify and share, including commercially. Map packs you load are covered by their own licenses.
