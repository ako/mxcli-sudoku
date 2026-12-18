# Sudoku — application specification

A complete, implementation-independent description of the Sudoku app in this
repository, written so the application can be **rebuilt from scratch** against a
newer mxcli without reading the existing `mdlsource/`.

This is the **phase 2** companion to
[`NEW_PROJECT_PROMPT.md`](NEW_PROJECT_PROMPT.md), which covers phase 1 — the
toolchain, no Mendix app. Run that first; this document describes what to build
in the container it leaves you with.

**What this is not.** It is not a transcription of the MDL. Where the current
implementation made a choice that the next one need not repeat, this says so
(§13). Where a detail is load-bearing and a reimplementation will silently break
without it, this says that too — those are marked **MUST**.

Measured against the model at `Sudoku/Sudoku.mpr`, Mendix 11.13.0:
3 entities (37 + 19 + 3 attributes), 4 associations, 3 enumerations,
50 microflows, 1 nanoflow, 4 pages, 44 microflow tests — and, since the unused
Marketplace modules were removed (§2), four modules in all.

---

## 1. What the application is

A single-player Sudoku that generates a fresh board on every deal, plays it in
the browser, and tracks progress. There are no accounts, no persistence of a
player across sessions, and no multi-user concern: a "game" is one row created
when someone presses a difficulty button.

Four rule sets, chosen from the home page:

| Variant | Board | Rules |
|---|---|---|
| **Classic** | 9×9, 81 squares | rows, columns, nine 3×3 boxes |
| **Diagonal X** | 9×9, 81 squares | classic **plus both main diagonals** |
| **Jigsaw** | 9×9, 81 squares | rows and columns, plus nine **irregular** regions instead of boxes |
| **Mix** | 15×15 canvas, 225 squares | **two** classic 9×9 grids overlapping in one shared 3×3 block |

Difficulty is expressed purely as a **target number of revealed squares**:

| Entry point | Variant | Difficulty | Target givens |
|---|---|---|---|
| `ACT_NewEasy` | Classic | Easy | **50** |
| `ACT_NewMedium` | Classic | Medium | **42** |
| `ACT_NewHard` | Classic | Hard | **30** |
| `ACT_NewDiagonal` | Diagonal | Medium | **36** |
| `ACT_NewJigsaw` | Jigsaw | Medium | **40** |
| `ACT_NewMix` | Mix | — | **40** *(per grid)* |

Diagonal asks for fewer givens than Classic Medium **on purpose**: the extra two
units constrain the board enough that it stays forced-solvable on less.

---

## 2. Platform and dependencies

- **Mendix 11.13.0**, MPR v2, responsive web (optimized client on).
- **Required Marketplace dependencies: `Atlas_Core` 4.1.3 only** (every page uses
  `Atlas_Core.Atlas_Default`), plus **one widget package**,
  `widgets/com.mendix.widget.web.Gallery.mpk` (Gallery 3.4.0).
- **Do not install**: `Administration`, `Atlas_Web_Content`, `DataWidgets`,
  `FeedbackModule`, `NanoflowCommons`, `WebActions`. The template installs all
  six and nothing in the app references any of them; `CONV029` confirms it
  independently. **They have been removed from this project** — about 225
  documents — so the model this spec describes has four modules: `Atlas_Core`,
  `Sudoku`, `System` and the `MyFirstModule` residue.
  **Watch the DataWidgets distinction:** the *module* holds only the
  `Filter_Operators` enumeration and is genuinely unused, but the **Gallery
  widget package is not part of it** — it sits in `widgets/`, and dropping the
  module leaves it untouched (verified: 33 packages before and after). Removing
  the module is safe; removing its widget package would break all three boards.
- **Removing `Administration` costs the demo users.** They pointed at
  `Administration.Account`, the user entity that module supplies, and with it
  gone mxbuild refuses the project (`CE1613`) even though `mx check` on the model
  alone is clean. Since security is `Off` (§12) no demo user was ever created, so
  this project drops both and sets `EnableDemoUsers: false`. A reimplementation
  that wants demo users needs its own account entity.
- Of the 33 widget packages the template ships, the app proper needs **only
  Gallery**. The rest (Combobox, Data Grid 2 and its filters, Charts, Maps,
  sliders, Badge, …) appear only on `Administration`'s pages.
- Database HSQLDB by default (`Default` configuration, port 8080); the
  verification loop runs on mxcli's own local runtime.
- Java 21, BCrypt password hashing, default language `en_US`.
- `MyFirstModule` exists with one page and one microflow — **scaffolding
  residue, not part of the app**. A reimplementation may drop it.

Everything in the `Sudoku` module is authored through mxcli/MDL. Nothing is
hand-edited in the `.mpr` and nothing is drawn in Studio Pro.

---

## 3. Domain model

Three persistent entities. No access rules, no event handlers, no indexes, and
no validation rules — see §12 and §13 for why each of those is deliberate.

### 3.1 `Sudoku.Game` — one game: board metadata and running counters

| Attribute | Type | Default | Purpose |
|---|---|---|---|
| `Level` | enum `Difficulty` | `Easy` | tier the board was dealt at |
| `Variant` | enum `Variant` | `Classic` | rule set |
| `Status` | enum `GameStatus` | `Playing` | lifecycle |
| `PuzzleNo` | AutoNumber | 2831 | human-facing board number |
| `GivenCount` | Integer | 0 | squares revealed at deal time |
| `FilledCount` | Integer | 0 | squares the player has filled |
| `EmptyCount` | Integer | 81 | squares still blank — **MUST** follow board size, not a constant (Mix is 153 playable) |
| `ErrorCount` | Integer | 0 | filled squares conflicting with the solution |
| `HintCount` | Integer | 0 | hints used |
| `Remaining1` … `Remaining9` | Integer | 9 each | how many of each digit are still to place |
| `ProgressBucket` | Integer | 0 | 0–20 progress step, rendered as a CSS width class |
| `BarBucket` | Integer | 0 | second bucket for the progress bar |
| `SelRow`, `SelCol`, `SelBox` | Integer | 0 | 1-based coordinates of the selection, for the status line |
| `HasSelection` | Boolean | false | whether a square is selected |
| `SelEditable` | Boolean | true | whether the selected square may be changed |
| `NotesMode` | Boolean | false | pencil-mark mode on/off |
| `MoveSeq` | Integer | 0 | current position in the undo log |
| `MaxSeq` | Integer | 0 | highest sequence written, for redo |
| `CanUndo`, `CanRedo` | Boolean | false | precomputed button state |
| `Message` | String(200) | — | status line above the board |
| `DealtAt` | DateTime | — | deal timestamp |
| `DateLabel` | String(40) | — | **preformatted** date for the header |
| `SolvedAt` | DateTime | — | stamped once, on completion |
| `ElapsedSeconds` | Integer | 0 | solve duration |
| `ElapsedLabel` | String(60) | — | preformatted duration |
| `CreatedDate` | AutoCreatedDate | — | — |

Two shapes here are worth preserving because they exist to keep expressions out
of the page: **`DateLabel`/`ElapsedLabel` are formatted at write time** (a widget
cannot apply a date pattern through `contentparams`), and **`CanUndo`/`CanRedo`
and the `Remaining*` set are precomputed** rather than derived in the UI.

### 3.2 `Sudoku.Cell` — one square

| Attribute | Type | Default | Purpose |
|---|---|---|---|
| `Row`, `Col` | Integer | 0 | **zero-based** indices |
| `Value` | Integer | *empty* | the player's entry; empty means blank |
| `SolutionValue` | Integer | 0 | the correct answer |
| `IsGiven` | Boolean | false | revealed at deal time |
| `IsEditable` | Boolean | true | the player may change it |
| `IsInvalid` | Boolean | false | current entry conflicts with the solution |
| `IsSelected` | Boolean | false | the selection |
| `IsPeer` | Boolean | false | holds the same digit as the selection |
| `N1` … `N9` | Boolean | false each | pencil marks |
| `CellClass` | String(100) | — | **precomputed CSS classes**, see §9 |

`SolutionValue` on every square is what makes the whole move layer
rule-agnostic: validation is a comparison against this square's answer, never an
evaluation of Sudoku rules. **This is the single most important design decision
in the app** — it is why Mix needed no new entity and no new move logic (§6.4).

### 3.3 `Sudoku.Move` — one reversible change (the undo/redo log)

| Attribute | Type | Default | Purpose |
|---|---|---|---|
| `Seq` | Integer | 0 | position in this game's log, **1-based** |
| `OldValue` | Integer | *empty* | value before; empty when the square was blank |
| `NewValue` | Integer | *empty* | value after; empty when cleared |

**Only answer changes are logged. Pencil marks are not reversible.**

### 3.4 Associations

All four are plain references, owner Default, storage Column, delete behaviour
"delete me but keep references" on both ends:

| Association | From → To | Meaning |
|---|---|---|
| `Cell_Game` | `Cell` → `Game` | a square belongs to one game |
| `Game_SelectedCell` | `Game` → `Cell` | the current selection |
| `Move_Game` | `Move` → `Game` | a log entry belongs to one game |
| `Move_Cell` | `Move` → `Cell` | the square the entry changed |

### 3.5 Enumerations

- `Difficulty`: `Easy`, `Medium`, `Hard`
- `GameStatus`: `Playing`, `Solved`
- `Variant`: `Classic` ('Classic'), `Diagonal` ('Diagonal X'), `Jigsaw`, `Mix`

---

## 4. The grid as a string

**MUST.** Every generator, solver and validator works on an **81-character,
row-major string**, `'0'` for an empty square, `'1'`–`'9'` for a digit. Index of
`(row, col)` is `row * 9 + col`.

Two functions return **162 characters**, because a microflow returns one value
and the two halves must come from the same random transform:

| Flow | Returns |
|---|---|
| `SUB_ShuffleSolutionJ` | 81 of solution **then** 81 of region ids `'0'`–`'8'` |
| `SUB_ShuffleSolutionMix` | 81 of grid A **then** 81 of grid B |

A jigsaw's regions cannot be computed from the index, so the map travels with
the grid. Splitting either into two flows would make a mismatch *representable*;
concatenating makes it impossible. **Keep this shape.**

---

## 5. The grid engine

Four stages, in order. A reimplementation that changes the order will produce
unsolvable boards.

### 5.1 Generate a complete solution

Start from the canonical seed pattern and apply **only validity-preserving
shuffles**: relabel the digits 1–9, permute rows within each band, permute
columns within each stack. Each variant extends this:

| Flow | Transform set | Board space |
|---|---|---|
| `SUB_ShuffleSolution` | digit relabel + band/stack permutation | classic |
| `SUB_ShuffleSolutionX` | as above, kept valid on both diagonals | Sudoku X |
| `SUB_ShuffleSolutionJ` | digit relabel + the 8 orientations, applied to **grid and region map together** | jigsaw |
| `SUB_ShuffleSolutionMix` | digit relabel + **identity and transpose only** | 9! × 2 = 725,760 |

**MUST, and the failure is silent:** Mix admits only identity and transpose. A
flip or 180° rotation leaves *each grid individually valid* while moving the
shared corners apart, so the two grids stop agreeing on the nine squares they
share — a board that passes every per-grid check and is nonetheless unsolvable.
The same trap applies to jigsaw: transform the grid without the map and you get
an invalid board.

### 5.2 Blank squares to the target

`SUB_BlankSquares` walks the board in a **strided order**, not at random, so
blanks spread evenly. Any stride coprime with 81 visits every square exactly
once; 81 = 3⁴, so any stride not divisible by three qualifies.

### 5.3 Solve as far as logic allows

`ACT_SolveGrid(Grid, Diagonal, Regions)` applies two rules **in cost order**:

1. **naked single** — a square with only one candidate left
2. **hidden single** — a digit that fits only one square in a unit

Naked singles run to exhaustion first because they are cheap (one scan of 81).
Hidden singles cost an order of magnitude more, so they only run once naked
singles stall — which is exactly when they are needed. **Naked singles alone
stall below roughly 40 givens, far too weak to carve a Hard board.**

Any square still `'0'` in the result is one that logic could not determine.

Variants enter as parameters, not as separate solvers:
- `Diagonal = true` adds the square's diagonal to its used set and gives the
  hidden-singles pass units 27 and 28.
- `Regions` = 81 region ids replaces the nine boxes; `''` keeps the arithmetic
  box path so the common case stays fast.

Unit indices: **0–8 rows, 9–17 columns, 18–26 boxes/regions**, then 27–28 for
the diagonals.

### 5.4 Repair until forced logic can finish

`SUB_RepairToSolvable` hands squares back until the puzzle is solvable by forced
logic alone, then tops it up to the target. Restoring every undetermined square
at once massively over-restores, so it repairs in **three graded passes — a
third, then a half, then whatever still resists** — before a final pass that
guarantees reachability. Revealing a square never costs uniqueness, so the
closing top-up is always safe.

### 5.5 Validate (test-only)

`SUB_ValidateGrid(Grid, Diagonal, Regions)` returns `'OK'` or a reason
(`'length n'`, `'incomplete'`, `'unit u size n'`, `'overlap i j'`). It must
reject a region map that is not a partition — a unit naming fewer than nine
squares is itself a defect, and one that would otherwise pass every duplicate
check.

---

## 6. Dealing a board

### 6.1 Classic, Diagonal, Jigsaw — `ACT_DealGame(Level, TargetGivens, Variant)`

Shuffle a solution → blank to the target → repair until forced-solvable →
materialise one `Game` and its **81 `Cell` rows**. Each cell carries its
`SolutionValue`, whether it is a given, and its precomputed `CellClass`.

### 6.2 Mix — `ACT_DealMix(TargetGivens)`

Canvas geometry, from which every index follows:

```
grid A   canvas rows 0-8,  cols 0-8     local index = R*9 + C
grid B   canvas rows 6-14, cols 6-14    local index = (R-6)*9 + (C-6)
shared   canvas rows 6-8,  cols 6-8     in BOTH grids
void     the two 6x6 corners no grid reaches
```

**225 squares: 153 playable, 72 void.** Void squares **are still created** — the
board is one gallery flowing 15 across, so something must occupy those
positions. They carry `sd-void` and are inert.

**MUST: a shared square is ONE `Cell`, not two.** Each grid is blanked and
repaired independently, then the overlap is reconciled. This is why Mix needed no
new entity: a shared square is simply one that sits inside both grids' borders,
and select / apply / refresh / mark-peers all work on it unchanged because they
act per-`Cell` against `SolutionValue` rather than against rules.

### 6.3 Entry points

`ACT_New*` are thin: each calls the dealer with its constants (§1) and opens the
board. Mix opens `Game_Mix`; everything else opens `Game_Play`.

---

## 7. The move layer

All of these act on a `Cell` via `SolutionValue`. None of them knows the variant.

| Flow | Behaviour |
|---|---|
| `ACT_SelectCell(Cell)` | moves `Game_SelectedCell`, sets `SelRow`/`SelCol`/`SelBox` (1-based) and `SelEditable`, then marks peers |
| `ACT_MarkPeers(Game, Cells)` | sets `IsPeer` on every square holding the same digit as the selection; **touches only squares whose flag actually moves**, so the commit stays small |
| `ACT_ApplyValue(Game, Digit)` | writes a digit into the selected square. Silently ignores a missing selection, a given square, or a digit already placed nine times. In notes mode on a **blank** square it pencils instead (§7.1) |
| `ACT_Set1` … `ACT_Set9` | number-pad wrappers; take the `Game` so the pad can sit in its data context and show remainders |
| `ACT_ClearValue(Game)` | clears the player's entry from the selected square; remains undoable |
| `ACT_Hint(Game)` | reveals the solution for **one** empty square and increments `HintCount` |
| `ACT_ResetBoard(Game)` | clears every square the player filled, keeps the givens, **drops the undo history** |
| `ACT_Refresh(Game)` | recomputes counters, per-digit remainders, per-cell `IsInvalid`, the progress bucket; returns true when complete and correct |

### 7.1 Pencil marks

`ACT_ToggleNote(Cell, Digit)` flips one of `N1`–`N9`. `ACT_ToggleNotes` /
`NF_ToggleNotes` switch the mode (the nanoflow is the client-side path used by
the page). **Notes must leave the board counters untouched** and are not logged
for undo.

### 7.2 Undo / redo

`ACT_LogMove(Game, Cell, NewValue)` appends to the log, **dropping any redo tail
first**. `ACT_Undo` steps back, `ACT_Redo` steps forward, both maintaining
`MoveSeq`, `MaxSeq`, `CanUndo`, `CanRedo`. Undo must restore the counters, not
just the digit.

### 7.3 Completion

`ACT_Refresh` sets `Status = Solved` when every playable square matches its
solution, and **stamps `SolvedAt` once** — re-running refresh on a solved board
must not keep resetting the clock. It does **not** navigate; reaching the
completion screen is a manual press on `Game_Play` (§8).

---

## 8. Pages and navigation

One navigation profile, `Responsive`, home page `Sudoku.Home`, with a single
menu item "Play Sudoku". App title `Mendix`, icon `Atlas_Core.Content.Mendix`.

| Page | Params | Purpose |
|---|---|---|
| `Home` | — | hero, then six cards: three difficulties and three variants |
| `Game_Play` | `$Game` | the 9×9 board, keypad and tools |
| `Game_Mix` | `$Game` | the 15×15 Mix board |
| `Game_Done` | `$Game` | completion screen and a list of recently solved boards |

Routing between them is worth stating exactly, because two gaps live here:

```
Home  ──(6 buttons)──>  Game_Play          (Classic, Diagonal, Jigsaw)
Home  ──────────────>  Game_Mix           (Mix)
Game_Play  ─────────>  Game_Done, Home
Game_Mix   ─────────>  Home                 ... only
Game_Done  ─────────>  (nothing)
```

- **`Game_Done` is not reached automatically on completion.** It opens from a
  tool button on `Game_Play` whose class reflects `Status = Solved`
  (`sd-tool-on` / `sd-tool-off`), so the player has to press it. `ACT_Refresh`
  sets the status; it does not navigate.
- **Mix has no route to `Game_Done`** and `Game_Done` has no outbound
  navigation of its own — you leave it by the menu. A reimplementation should
  decide whether to keep that or wire both up; neither is intentional design.

All four use `Atlas_Core.Atlas_Default`. Every board page is a **data view over
the `Game`** containing a **gallery of its cells**:

| Page | Gallery source | Page size |
|---|---|---|
| `Game_Play` | `Cell` where `Cell_Game = $Game`, sorted `Row`, `Col` | **81** |
| `Game_Mix` | same | **225** |
| `Game_Done` | `Game` where `Status = 'Solved'`, sorted `PuzzleNo` | 7 |

**`Game_Mix` is a separate page, not a variant of `Game_Play`.** The board page
is fixed at nine columns and 81 rows per gallery; changing those would have
reshaped every existing game. Keeping it separate was additive — nothing about
the other three boards moved.

Widgets are deliberately plain: containers, data views, dynamic text, action
buttons and galleries. **Gallery is the only pluggable widget the app uses** —
`Home` uses none at all — and there are no custom widgets. Measured: the four
`Sudoku` pages place `com.mendix.widget.web.gallery.Gallery` and nothing else
pluggable.

---

## 9. The styling contract

The engine precomputes a cell's classes into `CellClass` **at deal time** so the
page needs no large inline expression. A reimplementation must emit the same
tokens, because the theme is written against them:

| Token | Meaning |
|---|---|
| `sd-cell` | every square (base) |
| `sd-br` | heavy rule on the **right** edge (box/region boundary) |
| `sd-bb` | heavy rule on the **bottom** edge |
| `sd-given` | revealed at deal time |
| `sd-open` | player-editable |
| `sd-diag` | on a main diagonal (Sudoku X only) |
| `sd-shared` | in both grids (Mix only) |
| `sd-void` | unreachable canvas square (Mix only) — inert |

Classic box edges fall at `col = 2, 5` and `row = 2, 5`. Jigsaw edges are
wherever the next square along belongs to a **different region**; the outer
border is drawn by the board frame, so the last row and column need no rule.
Mix carries heavy rules on each grid's own 3×3 lines and takes the **union** on a
shared square.

Styling lives in `theme/web/` (`_sudoku.scss`, `_theme-dark.scss`,
`custom-variables.scss`), about 119 `sd-*` classes. `Game_Play`, `Game_Mix` and
`Game_Done` carry `sd-dark`.

---

## 10. Tooling and conventions to carry over

- **`mdlsource/` is the source of truth.** 11 numbered scripts, ~4,200 lines,
  replayable in order. The `.mpr` is a build artifact that happens to be
  committed.
- **`mdl 1;` header on every script**, and no `mdl 2` deprecations.
- **`scripts/verify.sh` is the gate** — `mxcli verify` (check, lint, `mx check`
  against a committed baseline) plus the page and microflow round trips, the
  tests and `brain check`. Run it before calling anything done.
- **`Sudoku/verify-baseline/`** records the accepted lint state so the gate
  reports only what a change made worse.

---

## 11. Acceptance criteria

A reimplementation is complete when all of the following hold.

1. **44 microflow tests pass** (`sudoku.test.mdl`). They assert properties, not
   fixed output, because the board is generated unseeded. The groups are:
   - generators return complete 81/162-character grids with no `'0'` left
   - the solver is idempotent on a finished board (the one fixed-value canary)
   - the solver fills a single forced square
   - the **classic** solver *cannot* finish a board needing the diagonal rule, and
     the diagonal solver *can* — the negative control is the real assertion
   - the **box** solver cannot finish an irregular board, and the region solver can
   - the Mix grids agree on the first, centre and last shared square
   - the validator rejects an invalid grid and a region map that is not a partition
   - a repaired puzzle solves back to the grid it came from
   - play, undo, redo, erase, reset, hint and notes each behave per §7
   - **the empty count follows the board size, not a constant 81**
   - a dealt board of each variant transcribes to a grid valid under its own rules
2. **`mx check` reports 0 errors.**
3. **Every page round-trips**: `describe` → `exec` reports `Unchanged` for all
   four on a second pass (the first pass may normalise storage; see §13).
4. **Every microflow round-trips**: each flow's own description checks clean.
5. **`scripts/verify.sh` exits 0.**

---

## 12. Security

**Security level is `Off`, deliberately.** This is a single-player puzzle with no
data worth protecting. The project defines a `Sudoku.User` module role, two user
roles (`Administrator`, `User`) and two demo users, all of which the runtime
therefore ignores. The linter flags this (`SEC013`) and the finding is **accepted,
not a defect** — if a reimplementation turns security on, it must then add entity
access rules, which this app has none of.

---

## 13. Decisions, traps and known findings to carry forward

Earned the hard way across 79 recorded findings. Each of these will cost a
reimplementation real time if rediscovered.

**Carry these over:**

- **One `Cell` per square, validated against `SolutionValue`** (§3.2). The whole
  variant story depends on it.
- **Mix transforms: identity and transpose only** (§5.1). A flip passes every
  per-grid check and silently breaks the overlap.
- **Transform a jigsaw's grid and its region map together** (§5.1).
- **Precompute `CellClass`, `DateLabel`, `ElapsedLabel`, `CanUndo/CanRedo` and
  the `Remaining*` set** — the page is kept expression-free on purpose.
- **Graded repair, not a single restore pass** (§5.4).
- **Strided blanking, stride coprime with 81** (§5.2).
- **Naked singles before hidden singles** (§5.3), and know that naked singles
  alone cannot carve Hard.
- **Decisions carry short captions**, not their own condition (`'Column unit?'`,
  not `$u >= 9 and $u < 18`). Studio Pro draws the caption inside the diamond.
- **`commit without events`** throughout. Safe here only because the project has
  **zero entity event handlers** — verify that before copying the pattern.
- **Fold `change`/`create` + `commit` into one activity**, not two.

**Known open items, carried as-is:**

- `MPR008` — one overlapping-activity pair remains after `layout flows`
  ([ako/mxcli#684](https://github.com/ako/mxcli/issues/684)).
- `MPR019` — five unindexed XPath constraints. Correct and **info-level**: on an
  81-row table a scan is cheaper than an index. Do not add indexes for it.
- `MPR011` — 13 activities drawn outside their loop container.
- `CONV010`/`CONV009` — non-UI activities in `ACT_` flows, and flows over 15
  activities. Accepted: the engine flows are genuinely algorithmic.

**Traps that cost time here:**

- **Three entities on one row makes `MPR021` unavoidable.** `Game`, `Cell` and
  `Move` sat at `y = 100`; `Move` references both `Game` and `Cell`, so the
  `Move_Game` line must cross the `Cell` box. `mxcli layout` cannot fix it — it
  keeps them in one row. `Cell` is at `(400, 340)` by hand for this reason.
- **A changed decision inside a loop cannot be spliced** (`MDL-V1-REBUILD`). Use
  `alter microflow … { replace body of <loop> … }`. Watch for two loops sharing a
  header — `ACT_DealGame` has two `while $i < 81`, and the captions are in the
  second.
- **`alter entity … add attribute` is not re-runnable**, so a full `mdlsource`
  replay onto an already-built model reports four collisions. Expected.
- **The page round trip converges on the *second* pass.** Pass 1 reporting
  "Replaced" for some pages is storage normalisation, not loss — pass 2 at
  20 of 20 is the number that means anything.

**Do not copy:**

- `MyFirstModule` (scaffolding residue).
- **Six Marketplace modules** — already removed here, see §2. Keep `Atlas_Core`
  and the Gallery widget package, and expect the demo-user consequence.
- 32 of the 33 shipped widget packages. Only Gallery is used.
- `PuzzleNo`'s starting value of 2831. It is wherever the counter happened to
  reach.
- `BarBucket` alongside `ProgressBucket` — two buckets for one progress bar is
  historical.

---

## 14. Suggested build order

Mirrors `mdlsource/`'s numbering, which exists because dependencies must be
declared before use (`exec` halts on the first unresolved reference):

1. Domain model — entities, enumerations, associations, positions
2. Domain refinements — the attributes added after the first cut
3. Grid engine — `SUB_Shuffle*`, `SUB_BlankSquares`, `SUB_RepairToSolvable`, `ACT_SolveGrid`, `SUB_ValidateGrid`
4. Move layer — select, apply, clear, notes, log, undo, redo, hint, reset, refresh
5. Deal flows — `ACT_DealGame`, `ACT_DealMix`, the six `ACT_New*`
6. Pages — `Home`, `Game_Play`, `Game_Mix`, `Game_Done`
7. Navigation and settings
8. Theme
9. Tests, then record the verify baseline

Write microflows before the pages that call them, and the domain model before
everything.
