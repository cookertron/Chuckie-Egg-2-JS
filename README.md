# Chuckie Egg 2 — a browser port

A reimplementation of **Chuckie Egg 2** (A&F Software Ltd, ZX Spectrum, 1985) in JavaScript.
No Z80 executes: every rule is JS written from the disassembly, with the original quoted
beside the code it became.

**Personal use. Not for distribution.** This repository holds no game data and no ROM — see
*Provenance* below.

```
node tools/build.mjs      ->  web/game.html   (one self-contained file)
node tests/headless.mjs   ->  257 assertions   (the engine)
node tools/ui_smoke.mjs   ->   49 assertions   (the shipped page's own controls)
```

`tests/headless.mjs` loads the engine out of the built file and never runs the page's own
script, so the UI was untested by construction. `tools/ui_smoke.mjs` runs that script against
a small DOM shim and drives every control.

## How it was built

Harness before engine. Every rule was a hypothesis until the original answered, and the
answer is a frozen vector set the suite replays. Nothing here was ported from a reading of
the disassembly alone.

| slice | what | gate |
|---|---|---|
| 1 | tick, renderer, room planes | 120/120 rooms byte-exact outside signage |
| 2 | the player (`$80B6`) | 2031 vectors |
| 3 | room entry, sprites, entities | 921 vectors + 2800 sprite-pass |
| 4 | collision (`$937D`) | 332 brackets, marks + state |
| 5 | the objective (`$936B`) | 470 brackets; the 466 it owns exact on marks + state + render |
| 6 | sound (`$92E7`/`$92F4`) | 352-point waveform law + 363 call-site vectors |
| 7 | the HUD (`$7982`), game over (`$76B5`) | 864 spans, 17/17 mutants killed |
| 8 | the lift (`$90F0`) | 924 spans exact on state + marks, 29/29 mutants killed |
| 9 | the death tune (`$A2EB`) | 726 edges exact vs the ROM BEEPER, 13/13 mutants killed |
| 10 | the factory machine (`$8EE8`) | 1364 brackets exact on state + marks, 21/21 mutants killed |

Each slice was **mutation-tested**: a gate that cannot fail is not a gate. That is what
found the missing `$8C0A` call in slice 3, the unasserted silence in slice 6, a bracket that
was too coarse to see `$A136` in slice 7, and in slice 8 a lift that could be moved twice
per iteration without a single assertion noticing.

Two slices came from **playing it** rather than from a gate: the death tune (`$A2EB`) and
the factory machine (`$8EE8`). Both had been reachable every iteration for ten slices.
The vector sets answer *"is what we ported correct?"* — they cannot answer *"is there
something we never ported?"*, and neither can a name search: `$8EE8` was mentioned in two
comments while being entirely absent.

## Declared gaps — what is NOT the original's behaviour

Stated because a port that hides its gaps is not testable.

**1. The Spectrum ROM font is not shipped.** It is not ours to distribute. The port
synthesises its own 8×8 glyphs at `$3C00`. This is **not cosmetic**: `$93CB`/`$93D0` send
bit-7 tile codes to the ROM font and the *collision predicate* subtracts the glyph's own
pixels as background, so collisions near signage can differ. Measured: 209 cells across 16
of the 120 rooms use it, 195 render differently. The pixel gate excludes exactly those cells
and asserts both counts, so the difference cannot silently grow.
Because those cells are excluded, the gate is also blind to a character having NO glyph at
all — which is how `&` came to be missing from room 3's "A & F CHOCOLATE FACTORY", the one
cell in the whole game that uses it. A separate sweep now asserts that every character the
room data puts on a sign renders something.
See `notes/signage-collision.md`.

**2. The input scan is deliberately replaced.** `$78C1`/`$9CE7` read the Spectrum key matrix
and `$9CC2` reads the Kempston joystick at port `$1F`; neither exists here. The port writes
the browser's keyboard into `($A48A)` — the byte `$7902` would have produced — and
everything downstream of that byte is ported. A substitution, not a gap.

**3. Nobody has finished the game.** Every rule is gated against the original, and the WIN
(`$9464`) is gated as a bracket by slice 5 — but no end-to-end play-through has been done in
either engine, so *"the port is completable"* is untested. A scripted drive reaches two rooms
out of 120; ladders need real navigation. This is the largest remaining unknown and it is a
**testing** gap, not a known defect.

**4. Out of scope entirely:** the front end — menu, key redefinition, tape save/load, high
scores. `$76B5` paints the original's own "PLEASE TRY AGAIN" and then the port stops, where
the original waits 150 frames and does `JP $0000` into the loader.

**5. ULA memory contention is not modelled.** Timing is anchored to the 50 Hz ISR tick, never
to a T-state budget — 89.2% of the original's executed instructions are in contended memory,
so per-path T-state constants are not available. Sound is the exception and is a *measured
law*, not a counted one.

**6. Our own inventions, named as such:**
- an out-of-range room number (reachable — `$77FA` is an 8-bit `ADD` with no bounds check)
  is counted and not painted, rather than walking off the 120-entry table;
- the sprite pass is suppressed after game over, or the dead player is drawn over the
  message;
- `enhanced` colour mode is renderer-only and asserted not to change simulation state.
  Its z-order paints the PLAYER LAST, so an overlapping sprite never recolours him. The
  original does the opposite — the attribute write follows whoever drew last, and faithful
  mode still shows that, measured at 66 tick-pairs recolouring all 61 of his pixels in one
  scene. Keeping Harry whole is the point of enhanced mode; the cost is that he can partly
  cover a collectable (worst 46 px across 27 rooms, 0.017% of object pixels, never once
  hiding one completely).
  It re-derives the background from the tile plane, so it must also enumerate the room's
  OBJECTS itself: `$7F01` cycles one shared record at `$A402` and the composited list
  would otherwise show a single collectable at a time, flickering. Reported from play;
  the enumerator is asserted to be read-only against the whole fingerprint.

**7. Known bugs** are in `notes/known-bugs.md` — including §6, which is closed because the
GATE was wrong rather than the engine, and one *faithful* behaviour that
looks like a defect: at zero lives `$A2B9`'s `DJNZ` runs 256 times and smears life icons
across the screen. The original does the same.

## Provenance

- **Source:** `ChuckieEgg2.tzx`, the owner's own tape image.
- **Extraction:** `tools/extract_assets.py` and `tools/s3p_extract.py`, from
  `tools/p7_image.image()` — the real 48K ROM plus the loader's genuine postcondition RAM,
  i.e. the same 64K the oracle executes.
- **Oracle:** SkoolKit's pure-Python `Simulator` (the C simulator silently drops the memory
  hooks every differential depends on).
- **Not in this repository:** `assets/`, `web/`, `recon/image/`, and any `.tzx`/`.z80`/`.rom`
  — all gitignored. The build reads them locally; they are A&F Software's copyrighted work.
- **Not in the artifact:** the Spectrum ROM, in any form.

Method: `PORTING-ZX-TO-JS.txt`. Full record: `PLAN-CHUCKIE-EGG-2.md`.
