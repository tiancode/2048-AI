# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A 2048 game with a self-playing AI, built on the **Cocos2d-x** C++ game engine
(circa 2014, v3.x). The same `Classes/` source is compiled into native apps for
multiple platforms via per-platform project files.

## Building

There is no single build command — the Cocos2d-x engine is **not vendored in
this repo**. It is expected to live at `./cocos2d/` (the project root referenced
as `COCOS2D_ROOT` in `CMakeLists.txt` and as `../../cocos2d` in the Android
makefiles). You must obtain a matching Cocos2d-x v3.x SDK and place/symlink it
there before any build will succeed.

Build per target:
- **Linux / CMake**: `cmake . && make` from the repo root (needs GLFW headers in
  `/usr/include/GLFW`). Output goes to `bin/`.
- **Android**: `python proj.android/build_native.py` (drives `ndk-build` against
  `proj.android/jni/Android.mk`).
- **Windows**: open `proj.win32/2048Ai.sln` in Visual Studio.
- **iOS/macOS**: open the Xcode project under `proj.ios_mac/`.
- **Windows 8.1 / WP8**: `proj.win8.1-universal/` and `proj.wp8-xaml/` solutions.

> **Important build gotcha:** `CMakeLists.txt` is still the stock Cocos template —
> its `GAME_SRC` only lists `AppDelegate.cpp` and `HelloWorldScene.cpp`, so the
> CMake build does **not** include the actual game (`Map2048.cpp`, `AI.cpp`,
> `GameLayer.cpp`, etc.). The authoritative source list lives in the platform
> project files. `proj.android/jni/Android.mk` has the complete, correct list;
> use it as the reference for which files make up the game. If you add a new
> `.cpp` to `Classes/`, register it in **every** platform project file (Android.mk,
> the .vcxproj files, the Xcode project) — not just CMakeLists.

There is no test suite, linter, or CI configuration in this repo.

## Architecture

### Scene flow (Cocos2d-x conventions)
`AppDelegate` (`applicationDidFinishLaunching`) sets the GL view, design
resolution, and frame rate, then runs `GameScene`. `GameScene::init()` creates
and adds a single `GameLayer`. (`HelloWorldScene` is leftover template code and
not part of the real flow.) `GameOverLayer` is a modal overlay shown on loss.

### Game logic vs. rendering — the key split
- **`Map2048`** is the game model: it owns a `MAP_SIZE x MAP_SIZE` (4x4) grid of
  `Tile` structs, each pairing a visual `TileSprite` with a logical `num`.
  `doControl(CONTROL)` handles a human swipe (UP/DOWN/LEFT/RIGHT), performs the
  slide/merge, spawns a random 2 or 4, and returns `false` on game over.
- **`GameLayer`** is the view/controller: touch handling (swipe detection in
  `onTouchBegan`/`onTouchEnded`), score labels, the New Game / AI toggle menu,
  and scheduled callbacks (`Ai`, `aiControl`, `updateScore`).
- **`TileSprite`** renders one numbered tile; **`Score`** handles score
  persistence/display.

### The AI (`AI.cpp` / `AI.h`)
Ported from **nneonneo/2048-ai**. This is the heart of the project and uses a
representation completely different from `Map2048`'s sprite grid:

- The 4x4 board is packed into a single **64-bit `board_t`**, one 4-bit nibble
  per cell storing the log2 rank of the tile (so max tile is 2^15).
- All moves and heuristics are **precomputed per-row into 65536-entry lookup
  tables** (`row_left_table`, `col_up_table`, `heur_score_table`, …). You **must
  call `init_tables()` once at startup** before using the AI, or every lookup is
  garbage.
- `find_best_move(board)` runs **expectimax search** over the four moves with a
  transposition table (`trans_table_t`), depth limited and pruned by a
  cumulative-probability threshold (`CPROB_THRESH_BASE`). Heuristic weights
  (monotonicity, smoothness/merges, empty cells, sum) are the `SCORE_*`
  constants near the top of `AI.cpp` — tune the AI there.
- The `extern "C"` API (`init_tables`, `find_best_move`, `score_toplevel_move`,
  `ask_for_move`, `play_game`) bridges the C engine to the C++ game.

### Bridging the two board representations
`Map2048` converts its sprite grid into the AI's bitboard via `setBoard()` /
`getBoard()` (building `cboard`), then calls `find_best_move(cboard)` and maps
the returned move index back to a `CONTROL`. Because expectimax is expensive,
this runs **off the main thread**: `findBestMoveThread()` / `getBestMove()` with
the `isThreadRuning` flag, so the Cocos render loop stays responsive while the AI
thinks. `aiDoControl()` applies the computed move. When editing AI-driven play,
keep this thread handshake intact — don't call `find_best_move` directly on the
render thread.

## Conventions
- Source comments and some identifiers are in Chinese; mirror the existing style.
- Header guards use the `_hpp` suffix even on `.h` files (e.g. `Map2048_hpp`),
  an artifact of the original Xcode generation.
- Image/UI assets live in `Resources/`; the build copies this directory next to
  the executable. `S6062*.jpg` at the repo root are README screenshots only.
