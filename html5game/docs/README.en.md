<p align="center">
  <img src="../logo-banner.png" alt="GBChess Logo" width="600" />
</p>

<p align="center">
A simple chess game with visuals inspired by the <b>classic Game Boy</b>, made with <b>GameMaker</b> (GML) and exported to <b>HTML5</b> to run directly in the browser.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/-GameMaker-306230" alt="GameMaker">
  <img src="https://img.shields.io/badge/-GML-8BAC0F" alt="GML">
  <img src="https://img.shields.io/badge/-HTML5-306230" alt="HTML5">
</p>

<p align="center">
  <a href="../../README.md">
    <img src="https://img.shields.io/badge/-🌐_Ler em Português-000000?style=for-the-badge" alt="Ler_em_português"/>
  </a>
</p>


<p align="center">
   <img width="298" height="267" alt="gif3_GBChess" src="https://github.com/user-attachments/assets/8401478c-4696-4946-a002-6c93d989f7f4" />
</p>

<p align="center">
  <a href="https://otavioggm.github.io/GBChess/">
    <img src="https://img.shields.io/badge/-▶_Play_in_Browser-000000?style=for-the-badge" alt="Jogar no navegador · Suporte mobile" height="48"/>
  </a>
</p>


---

## About the project

GBChess is a **learning challenge**: building a complete chess game in just **3 sessions of 1 hour each**, with almost no prior experience in GameMaker/GML. The focus is not on producing a complete game, but on learning by doing: board, rules, interface, a computer opponent and publication on the web, all within a short period of time.
The challenge has been completed. The game is **playable from start to finish** (two players or against the CPU), with the main chess rules implemented, and has **room to grow**: a future version, **GBChess+**, could be the finalized version of the game (see [Roadmap](#roadmap-gbchess)).

| | |
|---|---|
| Engine | GameMaker (LTS 2026) |
| Language | GML |
| Platform | HTML5 (browser, desktop and mobile) |
| Resolution | 160×144 px (Game Boy), zoomed 4× → 640×576, sharp pixels |
| Art | handmade by the author in the GameMaker sprite editor |
| Development time | 3 1-hour sessions + export and documentation |

---

## How to play

1. Open the game, click **START** and choose the mode:
   - **2 PLAYERS:** two people on the same device. The board rotates with each move, so whoever plays always has the pieces at the bottom.
   - **VS CPU:** you play as **white** against the computer, which plays as black.
   - **THEMES:** choose the color palette (Classic, Amber or Night).
2. **First click** selects the part. The possible squares appear: **point** = bid, **corners** = capture.
3. **Second click** moves. Clicking on another piece of the same color changes the selection; clicking on the same square or outside the board cancels it.
4. During the game, the buttons on the right: **R** restarts the game and **M** returns to the mode selection menu.
5. At the end of the game, one click starts another in the same mode.

The square on the left margin shows whose turn it is: **light = white, dark = black**.

The king in check gets a double contour.

---

## What the game has

### Chess rules

- [x] Movement of all pieces
- [x] Shift alternation
- [x] Check, **checkmate** and **drowning**
- [x] Moves that leave the king himself in check are refused
- [x] **Roque** (short and long), with all conditions
- [x] **En passant**
- [x] **Promotion** with choice of piece (queen, rook, bishop or knight)
- [x] **Draw due to insufficient material** (only kings, or kings + a bishop/knight)

### Interface and gameplay

- [x] Menu with title, mode choice and theme list
- [x] 1-level **CPU** (plays as black): takes material, avoids delivering pieces, gives check, **finds checkmate in 1 move**, castles and promotes to queen
- [x] Possible squares marked when selecting a piece
- [x] **Board rotation** in 2 player mode
- [x] 3 **color themes**
- [x] Restart and return to menu buttons
- [x] Display adjusted for **mobile** (separate CSS)

### Outside the scope of this version

- Tie by position repetition
- 50 moves rule
- Stronger CPU variations (hard mode, difficulty levels)
- Music and sounds
- CRT effect and animations
- Online multiplayer
- Bid/undo history

See the complete list in [`docs/TODO.md`](docs/TODO.md).

---

## How it was done: the 3 sessions

| Session | Focus | Result |
|---|---|---|
| **1** | Playable prototype | Base art of the pieces, board, movement of all pieces, turns, check, checkmate, drowning, rule of not leaving the king in check, clear enlarged screen, first HTML5 export |
| **2** | Complete PvP Rules | Roque, en passant, promotion with choice, possible houses, correction of edges and boxes, final art of the pieces, adjustment for cell phone |
| **3** | Gaming experience | Tie for insufficient material, **CPU**, **menu**, **themes**, board rotation, restart/back to menu buttons, solid color interface, logo, final adjustments |

The detailed record of each session (decisions, problems and how they were resolved) is in [`docs/DEVELOPMENT_LOG.md`](docs/DEVELOPMENT_LOG.md).

---

## Roadmap: GBChess+

Some ideas for a future, finalized version of the game, **GBChess+**. (None of this is done, these are just ideas):

- **Strongest CPU:** hard mode and difficulty levels (checking unprotected parts and threats, 2-level search, evaluation by position). It's also worth researching whether there is a chess library that can be used with GameMaker/HTML5.
- **Remaining rules:** draw by repetition, 50 moves rule and more cases of insufficient material.
- **Audio:** music and sound effects.
- **Visual:** themes with real palettes (today the themes only tint the colors), CRT effect, move animations and a Game Boy look around the screen.
- **Options in the menu:** choose color against CPU, volume, difficulty.
- **Extras:** move history, undo, timer games and online multiplayer.

---

## How the code is organized

The entire game lives in **a single object** (`obj_game`) plus some rules scripts. The complete guide is in [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) and the code in [`docs/CODE_REFERENCE.md`](docs/CODE_REFERENCE.md).

### Board

An 8×8 matrix (`board[line][column]`) in which each space holds a letter:

| Lyrics | Ask |
|---|---|
| `p` `n` `b` `r` `q` `k` | pawn, knight, bishop, rook, queen, king **white** (lower case) |
| `""` | empty house |
| `P` `N` `B` `R` `Q` `K` | the same pieces, **black** (capital letters) |

### Sprites

| Sprite | Content |
|---|---|
| `spr_tiles` | 2 frames: light house (0) and dark house (1) |
| `spr_pieces` | 12 frames, in the order of the string `"pnbrqkPNBRQK"` |
| `spr_pixel` | plain white square, used for solid color blocks (buttons, turn indicator) |
| `spr_logo` | game logo, used in the menu |

The origin of the board sprites is **Top Left**, so that the drawing and click are aligned with the corner of the house.

### `obj_game` object

| Event | Function |
|---|---|
| Create | defines themes, buttons, board and game functions (`novo_jogo`, `finaliza_lance`, `executa_lance`, `calcula_marcas`, `cpu_joga`...) |
| Step | menu, match buttons, CPU turn and click on the board |
| Draw | menu, squares, pieces, marks, selection, check, endgame and promotion boxes, buttons |

### Rules scripts

| Script | What does it do |
|---|---|
| `scr_mov_valid` | tells whether a piece can go from one square to another, according to the rules of that piece (includes en passant) |
| `scr_acha_rei` | finds the position of the king of a color |
| `scr_em_xeque` | checks if the king of a color is being attacked |
| `scr_lance_legal` | tests the move on a **copy** of the board and refuses if the king himself is in check |
| `scr_tem_lance` | checks if the current color still has some cool flair (base of matte and drowning) |
| `scr_roque_ok` | checks all the castling conditions |
| `scr_material_insufficient` | detects tie due to lack of material |

The central idea: `scr_em_xeque` reuses `scr_mov_valido` (an enemy piece that "manages to go" to the king's square gives check), and `scr_lance_legal` reuses both. The **CPU** reuses all these scripts: tests each legal move, gives a score and plays the best.

### Game states

The `state` variable controls what appears on the screen (this part is very important to understand the code):

| Value | Meaning |
|---|---|
| 0 | normal bid |
| 1 | check |
| 2 | checkmate |
| 3 | drowning |
| 4 | waiting to choose the promotion |
| 5 | draw due to insufficient material |

---

## Paleta (Game Boy)

The Game Boy itself did not have colors in the sense of HEX or RGB, but processed the image in 4 intensity levels (from light to dark), adopting a greenish color due to the LCD panel of the time. To maintain the nostalgic tone of the console, but seeking a greater level of detail, I decided to go with 5 shades of green:

| Tom | Hex |
|---|---|
| Very dark green | `#0F380F` |
| Dark green | `#306230` |
| Medium green | `#3E7F3E` |
| Light green | `#8BAC0F` |
| Very light green | `#9BBC0F` |

The **Amber** and **Night** themes are made by dyeing (multiplying) the colors above, so they are variations of the same palette.

---

## Publishing and export

The repository contains **only the compiled version** of the game, published via **GitHub Pages** (`index.html` in the root). The GameMaker source project (`.yyp`) is not here.

- Export in GameMaker: target **HTML5** → **Compile → Create Executable**.
- Opening `index.html` with double click shows a blank screen (the browser blocks `file://`). To test locally, use a server, for example `python -m http.server 8000`.
- On mobile, the `mobile.css` file (included in export) adjusts the size of the canvas so the board fits the screen.

---

## Documentation

The files in `docs/` describe the project in detail (they were also written so that someone, or an AI, could continue the work without prior context):

| Archive | Content |
|---|---|
| [`PROJECT_OVERVIEW.md`](docs/PROJECT_OVERVIEW.md) | overview, constraints, priorities, collaboration guide |
| [`ARCHITECTURE.md`](docs/ARCHITECTURE.md) | how systems relate to each other, data model, decisions |
| [`CODE_REFERENCE.md`](docs/CODE_REFERENCE.md) | all GML code, with explanations |
| [`TODO.md`](docs/TODO.md) | future tasks, limitations and testing checklist |
| [`DEVELOPMENT_LOG.md`](docs/DEVELOPMENT_LOG.md) | record of each session |

---

## Author

**Otávio Gasparetto** (`OtavioGGM`) · [GitHub](https://github.com/OtavioGGM) · [LinkedIn](https://www.linkedin.com/in/otavioggm/) · [Portfolio](https://otavioggm.github.io/Portfolio/)
