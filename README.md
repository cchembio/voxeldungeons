# Voxel Dungeons

A small Dungeon Keeper-style demo: dig your dungeon, place lairs for goblins, spiders and an ogre, raise skeletons in a
cemetery, and hold off waves of knights and mages. Every creature is a voxel ragdoll and every blow is decided by physics.

**Play in the browser:** https://cchembio.github.io/voxeldungeons/

## Run it on your own computer

The game loads its data and its physics engine (WebAssembly) over HTTP, so opening `index.html` directly from disk does
not work. Serve the folder with any static web server, for example:

```bash
python3 -m http.server 8000
```

then open http://localhost:8000/ in a browser (a recent Chrome, Edge or Firefox).

## Controls

- **Build:** the button at the top or `B` pauses a running game; click or drag to mark rock to dig (press a marked cell to
  take the mark off), pick a structure to place it. Leave build mode to dig.
- **Camera:** pan with `WASD`, the arrows, the screen edge or a middle drag; zoom with the wheel; turn with a right drag or
  `Q` / `E`; `Home` goes back to the home view; `V` changes the view mode.
- **Hand:** press on a creature to pick it up, release to drop it.

The heroes come from the sunlit outside in the north-west corner, through the cave. Join the cave to your HQ (east) before
the countdown runs out. If the HQ's goblin shaman dies, the game is lost.

---

This repository only holds the built demo (published from a private development repository): version 2026-11-28, built 2026-11-28 from commit e9efcff.

**Licence:** all rights reserved. You may play the game for your own personal, non-commercial entertainment; copying,
redistributing, modifying, reverse engineering or reusing any part of it (code, art, models, data) is not permitted.
See [LICENSE](LICENSE).
