# Voxel Dungeons

A small Dungeon Keeper-style demo: dig your dungeon, buy lairs for goblins, spiders and an ogre, raise skeletons in a
cemetery, set traps, and guard the dungeon heart and your gold from the heroes who come for them. Every creature is a voxel ragdoll and every blow is decided by physics.

**Play in the browser:** https://cchembio.github.io/voxeldungeons/ (made for computers)

## Run it on your own computer

The game loads its data and its physics engine (WebAssembly) over HTTP, so opening `index.html` directly from disk does
not work. Serve the folder with any static web server, for example:

```bash
python3 -m http.server 8000
```

then open http://localhost:8000/ in a browser (a recent Chrome, Edge or Firefox).

## Controls

- **Dig:** the pickaxe coin on the right, then drag over rock to mark it; idle goblins and skeletons dig it (a drag that starts on a marked cell takes marks off).
- **Build:** take a tile (room, trap, door or torch) from the stack at the bottom and drag it over dug floor; it is paid for at once. Rooms never touch.
- **Other coins:** patrol paths, the horn that calls your creatures, the purse that sells and takes away.
- **Hourglass:** the time to the next boss raid; click it to hold the game. A coin over its skull decides whom the cesspit takes first.
- **Menu:** `Esc` puts back what is in hand, then pauses and opens the menu (other game modes, video and sound settings).
- **Camera:** pan with `WASD`, the arrows, the screen edge or a middle drag; zoom with the wheel; turn with a right drag or
  `Q` / `E`; `Home` goes back to the home view; `V` changes the view mode.
- **Hand:** press on one of your creatures (not while it fights) or on a dead body to pick it up, release to drop it.

The heroes come in through a cave hidden in one of the four corners; the rock round it glows faintly blue. Your gold lies in
the dungeon heart until you build a treasure room; what thieves carry off is gone. If a hero lord breaks the heart, the game is lost.

---

This repository only holds the built demo (published from a private development repository): version v10, built 2026-12-29 from commit 591727d.

**Licence:** all rights reserved. You may play the game for your own personal, non-commercial entertainment; copying,
redistributing, modifying, reverse engineering or reusing any part of it (code, art, models, data) is not permitted.
See [LICENSE](LICENSE).
