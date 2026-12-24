# Voxel Dungeons

A small Dungeon Keeper-style demo: dig your dungeon, buy lairs for goblins, spiders and an ogre, raise skeletons in a
cemetery, set traps, and keep your gold from the heroes who come for it. Every creature is a voxel ragdoll and every blow is decided by physics.

**Play in the browser:** https://cchembio.github.io/voxeldungeons/

## Run it on your own computer

The game loads its data and its physics engine (WebAssembly) over HTTP, so opening `index.html` directly from disk does
not work. Serve the folder with any static web server, for example:

```bash
python3 -m http.server 8000
```

then open http://localhost:8000/ in a browser (a recent Chrome, Edge or Firefox).

## Controls

- **Dig:** drag over rock to mark it; idle goblins and skeletons dig it (a drag that starts on a marked cell takes marks off).
- **Build:** pick a room, trap, door or torch from the shelf and paint or place it on dug floor; it is paid for at once.
- **Menu:** `Esc` drops the tool in hand, then pauses and opens the menu (other game modes, video and sound settings).
- **Camera:** pan with `WASD`, the arrows, the screen edge or a middle drag; zoom with the wheel; turn with a right drag or
  `Q` / `E`; `Home` goes back to the home view; `V` changes the view mode.
- **Hand:** press on one of your creatures (not while it fights) or on a dead body to pick it up, release to drop it.

The heroes come in through a cave hidden in one of the four corners; the rock round it glows faintly blue. Your gold lies in
chests. If the heroes carry all of it away, the game is lost.

---

This repository only holds the built demo (published from a private development repository): version v3, built 2026-12-24 from commit 3755972.

**Licence:** all rights reserved. You may play the game for your own personal, non-commercial entertainment; copying,
redistributing, modifying, reverse engineering or reusing any part of it (code, art, models, data) is not permitted.
See [LICENSE](LICENSE).
