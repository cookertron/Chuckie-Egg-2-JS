# PLAN OF ACTION — Chuckie Egg 2 (A&F Software, 1985) → self-contained browser port

Method: `PORTING-ZX-TO-JS.txt` (the field manual). Reference implementation: `game.html`
(the completed port of the prequel, which **is** that manual's own case study).

Status of this document: the manual's **pre-harness diagnostic battery (Q1–Q9) has been
run**, not just planned. Everything in §2 is a measured result with the tool output behind
it. §4 onward is the forward plan. Recon artifacts live in the session scratchpad:
`…\66c5eeda-…\scratchpad\` — `mem.bin`, `ce2_realstart.z80`, the decoders, the closure
tests, the contact sheets, and `recon\*.md` (nine reports, ~250 KB).

---

## 0. THE HEADLINE

Chuckie Egg 2 is **not** a harder version of the case study. It is a **different shape of
game**, and four of the manual's load-bearing assumptions do not hold. The single most
valuable thing this plan does is name those four before any engine code is written.

| | Case study (Chuckie Egg 1) | **Chuckie Egg 2** |
|---|---|---|
| Clock | free-running loop, per-path T-states | **HALT-synced main loop + a 50 Hz IM 2 ISR that updates and draws every entity** |
| ROM | never called in gameplay; dummy pattern fine | **called at runtime** — `RST $10`, `CHAN-OPEN`, `BEEPER`, tape SAVE/LOAD, `LAST_K`, and the ROM character set as glyph data |
| World | 1 screen, 8 levels, raw 32×21 grid | **120 rooms**, flick-screen, a **type-tagged display-list byte-code** interpreted into three 768-byte planes |
| Hot code | all above `$8000`, uncontended | **main loop, ISR, all screen addressing below `$8000` — contended** |

Consequences: `game.html`'s time model is the **wrong** model and must not be copied. The
manual's `672/672` buffer gate and its "ROM-less harness" advice are both inapplicable.
A real 48K ROM is mandatory **in the harness** (never shipped).

---

## 1. LEGAL AND SCOPE POSITION (manual §0.5) — settled before anything else

- The game code, data, artwork and music are A&F Software's copyrighted work. This is a
  **reimplementation for the owner of the tape, for personal use.** Nothing is published.
- **Do not** commit extracted assets (rooms, sprites, tune tables) to any public repo, and
  do not host the built artifact. Keep assets in a `assets/` directory that `.gitignore`
  excludes, or keep the whole project private.
- **The Spectrum ROM is a separate copyrighted work.** We must use a real one locally
  because gameplay calls it (§2.4). **It is never shipped, and neither is a transcription
  of its behaviour.** Where the port needs ROM-derived output (the character set for room
  signage), that is a fidelity gap to be declared, not silently reproduced — see §7.
- Method, notes, tooling and engine source **minus** embedded assets are ours and are
  publishable.
- Credit A&F Software by name in the artifact. No third-party disassembly exists to credit
  (§2.9), so there are no corrections to send upstream.

---

## 2. WHAT IS ALREADY ESTABLISHED (measured; do not re-derive)

Confidence is marked against the manual's evidence ladder (§5.1). **R2** = closure
invariant, **R3** = byte cross-check, **R6** = measured on the original executing.

### 2.1 The tape and the loader — Q1 **CLOSED, gate passed**
TZX v1.10, five blocks, **every checksum verified**, no unhandled IDs, no turbo/pure-data/
direct-recording blocks. Stock ROM loader; nothing to defeat.

```
#0 0x32 archive   "Chuckie Egg 2 / A & F Software Ltd / 1985 / Arcade: Platform / £7.95"
#1 0x10 header    BASIC "CHUCK 2   ", len 66, autostart line 0
#2 0x10 data      66 bytes of BASIC
#3 0x10 header    CODE, declared len 49152 ($C000), start $4000
#4 0x10 data      48,896 bytes ($BF00)   <-- 256 BYTES SHORT OF THE DECLARED LENGTH
```

The BASIC, detokenised in full:
```
0 CLEAR VAL "65520": POKE VAL "23624",VAL "0": POKE VAL "23693",VAL "0":
  OUT (VAL "254"),VAL "0": CLS : LOAD ""CODE
```

### 2.2 The autostart — **dynamically confirmed** (R6)
The under-run is deliberate. `LOAD ""CODE` uses the header's length, the tape runs out, the
ROM raises *R Tape loading error* — and the block spans `$4000-$FEFF`, which includes the
system variables, so the tape has already **overwritten the ROM's own error vector**:

```
ERR_SP ($5C3D) as loaded = $A488 ;  word at $A488 = $60C2
```
`LD SP,(ERR_SP)` then one `RET` → **PC = `$60C2`, SP = `$A48A`**. Exactly one word is
popped. Confirmed three ways: statically; by the game re-arming it itself at `$9B25`
(`LD HL,$60C2 / LD ($A488),HL / LD HL,$A488 / LD ($5C3D),HL`); and **dynamically** by
`tap2sna.py -c fast-load=0` running the real 48K ROM against the real tape.

> **The manual's phase 2 assumes a `JP nnnn` at the end of a loader. There isn't one.**
> This is why the dynamic confirmation was mandatory here, not optional.

### 2.3 The boot chain and the cold start (R6)
```
tape error → $60C2  instructions screen (ROM print; HALT + LAST_K key wait; ZX Printer option)
            $76A8  JP $7703
            $7703  COLD START
            $7740  JP $9BDC   main menu ("P TO PLAY GAME")
```
`$7703` is a textbook of the manual's own idioms and must be reproduced exactly:
```
$7703  LD SP,$FFF0                 ; matches CLEAR 65520
$7706  LD HL,$FE00 / LD BC,$00FD   ; B=0  →  DJNZ ITERATES 256 TIMES  (manual C5, live)
$770C  LD (HL),C / INC HL / DJNZ   ; fill $FE00-$FEFF with $FD
$7710  LD (HL),C                   ; …and $FF00 → 257 identical bytes
$7711  LD HL,$FDFD / LD (HL),$C3   ; plant  JP $7ED9  at $FDFD
$771D  LD A,$FE / LD I,A           ; I = $FE          ; IM 2 selected at $77A8
$7721  3× LDIR, 41 bytes each, $6600/$6700/$6800 → $5B00..  (printer buffer as working RAM)
$773D  JP $9BDC
```
**This explains the tape's 256-byte shortfall.** The IM 2 table needs 257 identical bytes at
`$FE00-$FF00`; `$FF00` is the first byte the tape does not supply, and the game writes it
itself. A harness that builds the image from tape and jumps straight to gameplay **without
running `$7703`** gets a vector table of zeros.

### 2.4 Q4 — the game calls the ROM at runtime. **YES, in all three of manual §3.7's kinds.**
This is the opposite of the case study and it is the most expensive finding in the recon.
```
explicit :  RST $10 ×29 (PRINT-A-CHARACTER) · CALL $1601 ×4 (CHAN-OPEN)
            CALL $03B5 (BEEPER, at $A301) · JP $04D0 (tape SAVE) · JP $056B (tape LOAD)
            JP $0000 (reset — the ABORT key)
implicit :  five sites do  XOR A / LD ($5C08),A / HALT / LD A,($5C08)  under a deliberate
            IM 1 — i.e. they depend on the ROM's own 50 Hz handler maintaining LAST_K.
            ($5C78 FRAMES is never read.)
data     :  CHARS ($5C36) is switched between the game's tile set at $73B8 and the
            ROM font at $3C00 ($A15C/$A165), and $A0E9 reads $3C00 for score digits.
```
The game switches `IM 1` ↔ `IM 2` around its ROM calls (`IM 1` at `$779E,$9485,$9BEC,$9CF8,
$9E2D,$A2EE`; `IM 2` at `$77A8,$A294,$A309`).

**⇒ manual §6.2's ROM-less harness is off the table. Use a real 48K ROM locally.**
Two copies are already on this machine, agreeing on sha1 `5ea7c2b824672e914525d1d5c419d71b84a426a2`.

### 2.5 The clock — Q10. **Frame-synced main loop + a working ISR. Hybrid.**
```
$7895  LD SP,$FFF0
$7898  EI / NOP / HALT          ; frame sync #1
$789B  DI
$789C  CALL $9CC2               ; input   ($9CC3 = IN A,($1F) Kempston)
$789F  CALL $92E7               ; sound
$78A2  CALL $936B               ; → $937D collision
$78A5  CALL $8C0A
$78AB  CALL $7F01
$78AE  LD SP,$FFF0
$78B1  EI / NOP / HALT          ; frame sync #2
$78BB  CALL $936B
$78BE  JP $77B9
```
> ⚠ **CORRECTED BY PHASE 8 (§4c).** The listing above is wrong in two ways that all five
> probes read past: the loop has **THREE** frame syncs, not two (`$786A` is missing above),
> and `$A41C` is **not a persistent entity list** — it is a redraw queue the main loop
> rebuilds from scratch every iteration. See §4c for the corrected structure.

and the ISR at `$7ED9`, reached **only** through the IM 2 vector (recursive descent from the
entry point never finds it — it had to be read out of the vector-planting code):
```
$7ED9  DI / LD HL,$A41C              ; the per-iteration REDRAW QUEUE (not a roster)
$7EDD  LD A,(HL) / LD IYL,A          ; FD 6F — UNDOCUMENTED half-index register
       INC HL / LD A,(HL) / OR A / JP z,$7EF4   ; zero high byte terminates
       LD IYH,A                      ; IY now points at an ENTITY RECORD
       CALL $7FC9 (erase) / CALL $8063 (attr+draw) / next
$7EF4  LD IY,$A402 / LD A,(IY+3) / OR A / CALL nz,$8063
$7EFF  EI
```
So the **ISR does the per-entity erase/draw at 50 Hz** while the main loop does logic across
**two** HALTs per iteration. Whether that means a 25 Hz logic tick is a *prediction from the
code*, not a measurement — it is Q10's histogram, first thing after the harness exists.

> **`game.html`'s `passAcc / T_GROUNDED=406 / T_AIRBORNE=560` accumulator is the wrong
> model for this game.** Manual §7.2's ISR-driven shape applies instead.

### 2.6 Q2 — the port inventory (R6, exhaustive opcode scan over all 65,536 bytes)
```
$FE   ULA — border, beeper bit 4, keyboard, EAR      8×OUT, 4×IN
$1F   Kempston joystick, ACTIVE HIGH — read every frame at $9CC3
$FB   ZX PRINTER — at $612B, the instructions screen's "CAPS/SHIFT-P TO PRINTOUT"
```
**Zero** AY (`$FFFD`/`$BFFD`), **zero** `$7FFD` paging, **zero** floating-bus, and **zero**
ED-family I/O anywhere in the image. 48K, one load, no compression, no multi-load.

### 2.7 The rooms — Q7. **FOUND AND CLOSED** (R2, a genuine closure gate)
```
120 rooms, 1-BASED.  Pointer table $A96C-$AA5B (indexed $A96A + 2*room, from $7920).
Room data $AA5C-$DFA0 = 13,637 bytes = 115.6 bytes/room.
```
A raw grid was **arithmetically impossible** and the budget arithmetic said so before any
hunting started: 120 × 768 = 92,160 bytes = 1.9× the entire game.

The format is a **type-tagged variable-length display list**, dispatched 13 ways at `$79AF`.
The workhorse is a 6-byte run `[tile][attr][row][col][len|vert<<7][propmask]` — which is
exactly the lag-6 periodicity that showed up in the raw autocorrelation.

**Closure test — this is the phase-5 gate and it passes:**
```
parse failures                          : 0
unrecognised opcodes                    : 0
rooms parsing byte-exact to the next    : 119 / 119 checkable (1 has 4 bytes of dead slack
                                          AFTER its terminator, provably never read)
bytes classified                        : 13,633 / 13,637   (99.971%)
geometry control (rows/cols swapped)    : 2 overflows vs 656 — a 328:1 margin
```
The interpreter materialises **three 768-byte (32×24) shadow planes** at room entry:
```
$5D00  attribute plane      $6000  tile-code plane      $6300  property bitmask (OR-accumulated)
```

**Map topology (R6):** `new_room = room + delta`, `delta ∈ {+1,−1,+10,−10}` written at
`$88AF/$8900/$892E/$8990` ⇒ a **10 × 12** grid. There is **no bounds check**, plus exactly
one hard-coded exception at `$77D7` making rooms 71–80 a closed horizontal ring.
**Do not add a bounds check** — that is the highest-risk plausible-but-wrong edit available.

**The object table closes too:** 41 initial placements (SoA at `$6600/$6700/$6800/$6900`),
type descriptors at `$6A00` stride 3, names at `$999E` stride 8 (11 entries: `NOTHING`,
`TOY PART`, `MILK`, `COCOA`, `SUGAR`, `A BONE`, `GIRDER`, `LADDER`, `THE TOY!`, `THE EGG!`,
`BASKET`). Counts: 8+8+8+8+1+1+1+1+1+4 = **41 = `$29` = the loop count `LD B,$29` at
`$99FD`**, and the game's own instruction text says *"Eight of each of these"*. Three
independent confirmations.

### 2.8 The graphics — **format recovered, closure passes** (R2)
One record format, **pixel-row-major**: `[height_in_cells][width_in_BYTES]` then `h*8` rows
of `w` bytes; size `2 + 8*h*w`.
```
$7106-$74B7    53 records   carryables, signs, vehicles, ladder, "LIFT"/"OUT OF ORDER"/"FULL!"
$73B8-$7697    92 glyphs    THE TILE SET — cell-major 8×8, no header, addressed via CHARS
$DFA2-$E0C7    11 records   Henhouse Harry (verified visually)
$E0C8-$FDF7   127 records   everything else: dog, cat, birds, caterpillars, monsters,
                            ostriches, scooters, pipes, rocking horse, …
closure: 192 records chain byte-exact; 16 bytes unexplained of 8,712 (0.18%)
```
**Two layouts ⇒ two draw routines** (manual A2), and both were found.

> **A correction the recon had to make on itself, worth keeping:** one report concluded
> "there is no font in the image" and another concluded "`$73B8` is the font". Both were
> half right. `$73B8-$7697` is a **CHARS-indexed glyph table whose glyphs are tiles** —
> pipes, ramps, arcs, chequers — and it ends at exactly `$7698`, where code begins. Room
> **signage** (`BEWARE OF THE DOG`) is stored as ASCII in the room data with **bit 7 set**
> on the tile code, and `$8032 JP P` sends bit-7-set codes to the **ROM font at `$3C00`**.
> So the letters really do come from the ROM, at runtime, during gameplay.

**Q9 pre-shift (R2, interpretation OPEN):** 17 families / 38 records — **15 families of 2
copies exactly 4 px apart**, **2 families of 4 copies at 0/+2/+4/+6**. Harry and the dog are
in the 4-px group. Per manual F1 that reads as a *compensation*, and "do not smooth" is the
right prior — **but it is not settled**: `(IY+10)` is a **four-state** sub-cell x
(`$8E9B AND 3`) feeding a four-step edge mask at `$9396`, and no code selecting the sprite
pointer from it has been found. Two bitmaps cannot serve four sub-positions. **Open.**

### 2.9 Q6 — is there a reference disassembly? **No.** (measured negative)
Checked the SkoolKit disassembly index (68 projects; CE1 present twice, CE2 absent), GitHub
repo + code search in six query forms, and ZXDB entry 0000959's complete file list. Nothing.

**Take the Q6 tax — but it is much smaller than the manual budgets**, because the room
format, the object table and the graphics format are all already decoded to closure, and
because **R3 is available to us**: unlike the snapshot route, our tape bytes *are* the
ground truth, so byte-level cross-checks remain possible. What is still owed is *semantics*,
not *format*.

### 2.10 Other settled facts
- **Coordinates: top-down, no Y inversion** (`$7E34`). Manual A1/D8 do not bite. Stronger:
  the entity's stored position **is the address triple** — `(IY+2)` shared low byte,
  `(IY+3)` attribute high, `(IY+5)` screen high. There is no game-space `x,y` to convert.
- **Blitter: a bare `OR (HL)` at `$808C`** — unmasked, additive, one sprite stream (not two
  interleaved). The erase at `$7FF8` restores the background **from the tile map**, not from
  a saved bitmap.
- **Attributes are a split:** tile runs own the **whole** attribute byte; sprites own **INK
  only** (`$8063: AND $F8 / OR (IY+9)`, ink table at `$6A00`, values 0–7 exclusively).
- **BRIGHT is used in gameplay, sparingly** — tile-run attributes include `$53` ×8. FLASH is
  never set. So **neither `$D7` nor `$FF` alone is right**; the renderer needs a per-cell
  bright flag. (The loading screen is BRIGHT throughout and proves nothing about gameplay.)
- **PRNG: a 32-bit LFSR at `$918A`** over `$91B1-$91B4`, seed `39 30 39 30`. There is **no
  `LD A,R`, no `LD A,I`, no floating-bus read, no ROM walk** — it has **no entropy source at
  all**. ⇒ **Implement it exactly; no substitute is needed, and the case study's entire E1
  problem is moot.** Its bit 4 also drives the speaker, so it is audible as well as
  behavioural.
- **Sound: exactly two speaker writes** in 48,896 bytes — `$92F1` (`AND $10`, LFSR noise)
  and `$9357` (`XOR $10`, tone). Architecture is a **per-frame slice**, *plus* one
  **blocking** exception: the tune at `$A2EE` switches to IM 1 and calls ROM `BEEPER $03B5`.
  Two models, not one.
- **Self-modifying code exists and it rewrites opcodes, not just operands:** `$78D5`
  (`JP $7902` → 3× NOP) and `$8A7D` (`DEC (HL)` → NOP), both gated on `($FFFF)` — a
  developer cheat (infinite lives / room skip). `($FFFF)` is `$00` on a real machine, so the
  cheat is off by default. Operand patches also exist (`$65FD`, `$91B5`, `$9A73`).
- **Controls: eight**, not the case study's six — UP, DOWN, LEFT, RIGHT, JUMP, TAKE/DROP,
  ABORT, SAVE. Default table at `$A42C`, stride 3 `(half-row select, bit mask, display char)`:
  `0, 1, S, Q, A, O, P, SYM-SHIFT`. **8/8 entries self-consistent against half-row
  semantics — a closure test, zero unrecognised values.** Which slot drives which control is
  *not* settled by that and must come from the redefine screen's write order near `$9D11`.

### 2.11 Tooling — **everything the manual asks for is already installed**
```
python 3.12.10 · skoolkit 10.0 (WITH compiled C simulators) · z80dis 1.0.6
numpy 2.4.2 · pillow 12.1.0 · node v22.14.0 · npm 10.9.2 (registry reachable)
Fuse 1.9.0            E:\Software\Emulation\Fuse\fuse.exe        (portable; GUI-only debugger)
Spectaculator 9.1     E:\Software\Emulation\Spectraculator\
48K ROM ×2, agreeing  …\skoolkit\resources\48.rom  and  …\Fuse\roms\48.rom
tap2sna.py works on our tape:
    python tap2sna.py -c fast-load=0 --start 0x60C2 ChuckieEgg2.tzx ce2_realstart.z80
```
**The manual's §6.4 performance warning is obsolete on this machine.** Measured, with
hand-verified benchmarks (both cores agree on all 64K and all 30 registers):
```
CSimulator (C)                      178,000,000 instr/s      4M-instruction boot: 0.02 s
CSimulator.trace() + exec_map        38,000,000 instr/s                          0.10 s
Simulator (pure Python)               2,800,000 instr/s                          1.13 s
Simulator + memory-write tracer       2,823,000 instr/s                          1.42 s
CMIOSimulator (contended, Python)     1,808,000 instr/s                          2.21 s
```
**⇒ Build the harness in Python on SkoolKit.** Use `CSimulator` for bulk runs and the pure
Python `Simulator` when you need the memory hooks (the C core silently drops them —
a trap worth a comment in the harness).

---

## 3. THE 8.20 DECISION CHECKLIST, FILLED IN

| Question | Answer |
|---|---|
| Tape protected/packed? | **No.** Stock loader, clean checksums. **R3 is available** — no snapshot-route loss. |
| Ports touched? | `$FE`, `$1F` (Kempston, active-high, default `$00`), `$FB` (printer). Nothing else. |
| Self-modifying / decrypting? | **Yes — opcode rewrites** at `$78D5`, `$8A7D`, gated on `($FFFF)`; plus operand patches. Run Q3's two watches before trusting Q13 or any differential. |
| ROM called at runtime? | **Yes, all three kinds.** Real 48K ROM in the harness, never shipped. |
| Loader-left state? | Enumerated (§2.2/§2.3). Authoritative image = `ce2_realstart.z80`. |
| Clock model? | **Hybrid: HALT-synced main loop (2 HALTs/iteration) + 50 Hz IM 2 ISR doing entity update+draw.** Confirm by histogram. |
| Frames dropped on overrun? | **UNKNOWN.** Q10/B2b. Must be measured or declared. |
| Per-path pass costs? | **Probably unavailable.** See RISK 2. |
| Hot code below `$8000`? | **Yes** — ISR, main loop, all screen addressing, room painter. **Contended.** |
| Render model? | **Model 1 (tile grid + shadow planes) with a hard Model-2 exception** at `$93ED`. See RISK 1. |
| Level format? | **Byte-code display list, decoded to closure.** 120 rooms. Not a grid. |
| Coordinate origins? | **One**, top-down, no inversion. Position *is* the screen-address triple. |
| Camera / scroll granularity? | **n/a** — flick-screen, no bulk screen moves, no camera variable. Pre-shift count measured (2 @ 4 px ×15, 4 @ 2 px ×2), **meaning open**. |
| Random source? | **32-bit LFSR, no entropy source, fully deterministic. Reproduce exactly.** |
| Sound? | Beeper only. Two speaker writes. **Per-frame slice + one blocking ROM-BEEPER tune.** T-state model **not yet derived** (must not be hand-counted). |
| Reference disassembly? | **None exists.** Tax reduced by the closures already achieved. |
| BRIGHT / FLASH / attr owner? | **BRIGHT used sparingly; FLASH never.** Tiles own the whole byte; sprites own INK only. |
| Paging / multi-load? | **No.** 48K, one load, uncompressed. |
| Hand-written Z80? | **Yes** — inline-parameter calls, `JP (IX)` into a NOP sled, `DJNZ` with `B=0`, undocumented `LD IYL,A`, stack unwinding as control flow, deliberate opcode patching. |
| Scope of "faithful"? | **UNDECIDED — §4 Step 0. Cheapest and most consequential line on the sheet.** |

---

## 4. THE PLAN

### STEP 0 — Decide the scope of "faithful". ✅ **DECIDED — see the decision log below.**

> **DECISION (owner, recorded):** *"When the player presses start the game begins. No
> scoreboard, printer stuff, load/save — none of that. Just the game."*
>
> **IN:** the game itself (`$A290`) — all 120 rooms, entities, collision, physics, the
> object/carry/drop mechanic, the egg objective, lives, the in-room signage, the sounds and
> the death tune. A minimal start prompt stands in for the menu.
> **OUT:** instructions reader (`$60C2`), ZX Printer dump (`$612B`), menu options R/L/S,
> key redefinition screen (`$9D11`), high-score table and name entry (`$9EA0`/`$9F49`),
> tape SAVE/LOAD (`$04D0`/`$056B`), in-game save, the `($FFFF)` developer cheat.
>
> **Consequence — the ROM dependency collapses to exactly two items**, both with clean
> answers, and both now the *only* ROM-facing work in the project:
> 1. **In-room signage glyphs.** 32 `$02` text records across the 120 rooms store ASCII
>    with bit 7 set; `$8032 JP P` sends those to the ROM font at `$3C00`. This is
>    **gameplay**, not front end, so it stays in scope. We will **not** transcribe the ROM
>    font into the artifact (§1, §7). Substitute a freely-licensed 8×8 pixel font and
>    declare the visual difference; optionally allow the artifact to read a locally-supplied
>    `48.rom` the owner selects at runtime, so the shipped file never contains it.
> 2. **The death tune** at `$A2EE`, which calls ROM `BEEPER $03B5`. We reproduce the *tone*
>    in JavaScript from the note table at `$A30C` — we do not port ROM code. The tune
>    **blocks** in the original; reproduce that, it is part of the feel.
>
> Everything else the ROM was needed for — `CHAN-OPEN`, `RST $10` for menus and tallies,
> `LAST_K`, the tape routines — is now out of scope. **The harness still uses a real 48K ROM
> locally**, because booting through the original's own start-up path is how we reach live
> play, and because `EI/NOP/HALT` needs a working IM 1 handler until `$77A8` selects IM 2.

The front end (all now out of scope, retained here for the record):

1. Two-page instructions reader (`$60C2`) — ROM `RST $10` throughout
2. **ZX Printer dump** (`IN ($FB)`, stream 3) — a peripheral
3. Main menu `$9BDC` (P / R / L / S)
4. Key redefinition, eight controls, table `$A42C`
5. High-score table with **real tape SAVE and LOAD** (`$04D0` / `$056B`) — the game writes
   genuine tapes carrying its own BASIC loader text
6. In-game save/load of the object table `$6600-$6928`
7. `EGGS DELIVERED` tally, name entry
8. The `($FFFF)`-gated developer cheat
9. **The game itself (`$A290`)**

**Recommendation: scope IN 3, 4, 7, 9 and the in-game save/load as a browser-local slot
(6). Scope OUT 1, 2, 5, 8**, and declare them. That collapses the ROM dependency to two
things — the room-signage glyphs and the death tune — both of which have clean answers
(§7). Scoping 1/2/5 in means reimplementing `CHAN-OPEN`, `PRINT-A-CHARACTER` and two tape
routines. **Cost of deciding: one conversation. Cost of not deciding: discovered in phase 11.**

### STEP 1 — Freeze the memory image and the harness (manual phase 7, the pivot)

- **Adopt `ce2_realstart.z80` as *the* image.** Retire `mem.bin` from the evidence chain.
  It differs from the real loader's postcondition by exactly five bytes (`$5C3A`,
  `$5C5F-$60`, `$A486-$87`) **plus 192 real bytes at `$FF00-$FFFF` that `mem.bin` zeroes**.
  Also delete the third-party RZX snapshot entirely — it is a **128K** machine and disagrees
  on `I`, `IX`, `BC`, `DE` and the RAM residue.
- Add an assertion that reproduces exactly that diff, so the claim becomes a gate.
- Harness on SkoolKit, ~150 lines, per manual §6: `run(stop=)`, own single-step honouring
  interrupt acceptance, `step_until(targets)` with a sample stride, `profile(n)`.
- **Interrupt discipline (§6.3):** start with interrupts **disabled**; run to just past
  `$77A8`; **assert `IM == 2` and `I == $FE`**; **dump all 257 bytes at `$FE00-$FF00` and
  count them**; then arm. You must arm — `EI/NOP/HALT` is the main loop's frame sync and an
  unarmed run deadlocks on the first iteration.
- **Ports object (§6.5):** half-row dispatch; handle `B=0` (all eight half-rows AND'ed);
  **Kempston defaults to `$00`, not `$FF`**; press a key by returning the game's own stored
  mask **verbatim**. Before any measurement, **assert that pressing right moves right.**
- Write at the top of the harness what the substitute environment does and does not
  preserve (manual E2).

**GATE:** boot from `$60C2` into the running main loop; a PC histogram over a few hundred
thousand instructions concentrates inside `$786A-$78BE` and `$7ED9`; profile **twice**,
interrupts armed and suppressed, and diff (§6.4) to separate ISR work from loop work.

### STEP 2 — Drive into live play, then run the five experiments that collapse the open questions

Menu keys are already known from the text and the control table; script them (`P` to play).
Then, in **one** driven-play run, with tracers attached:

| # | Experiment | Settles | Cost |
|---|---|---|---|
| **A** | Read-watch over `$4000-$57FF`; count executions of `$93EE` and how often the branch is **taken** | **RISK 1** — the whole renderer architecture | ~1 h |
| **B** | PC histogram; report the fraction of *executed instructions* below `$8000` | **RISK 2** — whether per-path T-state constants exist at all | +10 lines |
| **C** | Q10 histogram of T-states between successive main-loop tops; then suppress interrupts and see whether entities still move | the clock model; frame drops (B2b) | ~1 h |
| **D** | Q3's two watches — write-into-executed-region, and execute-outside-the-static-image | validity of Q13, phase 4, phase 10 and every differential | ~1 h |
| **E** | **Q19 dynamic stack-imbalance scan** — record SP at every `CALL` and its matching `RET`, flag mismatches | *the rules nobody knows exist* — `$940A` already does `POP AF ×3` | cheap |

Then the two free wins the recon identified but nobody took:

- **The save-game payload is the variable map, handed over.** `$A21B` saves five blocks
  (lengths `$0011, $02C5, $0100, $0129, $0029`). **The set of bytes the game itself considers
  to be a saved game is, by construction, the complete mutable world state.** Decode the five
  `LD IX,nn` source addresses — 30 minutes, and it gives the variable map *before* phase 8.
- **Ask the multi-room question the manual's checklist does not contain:** hash
  `$6600-$6928` and `$A380-$A3F8` before and after a room round-trip. **Does a dropped object
  stay dropped? Does a killed monster respawn?** This determines the level-manifest shape,
  the snapshot/reset set, and whether extracting the tape-loaded initial state is sufficient.
  Ten minutes.

**GATE (this is the phase-8 gate and it is unusually strong):** poke the room number
`$A3FE`, call `$7920`, dump `$5D00`/`$6000`/`$6300`, and **diff all 2,304 bytes against the
static decode, for all 120 rooms.** That is **100% differential coverage of the level data**
— far stronger than the case study's pixel diff, and it costs an afternoon. Print
`rooms 120/120 identical, 276,480/276,480 bytes`.

### STEP 3 — Measure time (manual phase 9)
Histogram **before** characterising. Expect the ISR and the main loop to need separate
treatment. Cross-check every headline figure two ways, **at least one of them human-scale**
(seconds to cross a room, time to climb a ladder, the tune's real duration) — those catch an
error of 130×; internal consistency never will. Log every derivation/measurement
disagreement as **OPEN** and ship the measurement (manual B5).

### STEP 4 — Read the routines and write the spec (manual phase 10)
Priority order, because these block everything downstream:
1. **Name the `$6300` property bits from the predicates that read them** — not from the
   artwork. This blocks all physics. (Masks and per-tile distribution are already measured;
   `$01` appears on 1,063 solid-looking cells and `$02` on 478 climbable-looking ones —
   **do not assume that is what they mean.**)
2. The entity record layout via `IY` (the ISR hands it over: list at `$A41C`, player at
   `$A451`, 26-byte records).
3. Collision — `$93ED` and whatever else; count the tests before writing one (manual D2).
4. Room transition and what persists.
5. The monster tables, which nobody has found yet.

Quote the original beside the code it becomes, with its address. Every rule cites an address.

### STEP 5 — Sound (manual phase 11)
Derive the tone model **by instrumented simulation, never by hand count** — log `(T, bit4)`
at every `$92F1`/`$9357` execution and fit across the range, including the two `B=0 ⇒ 256`
wraps and the asymmetric half-cycle. Make the fit a **build gate**. Stamp every sound event
with the **simulated** T-state count and convert to `AudioContext` time in the player
(manual 11.10); cap voices by counting **scheduled end times**, never by an `ended` callback
(G9). Cross-check the tune against the published `.ay` rip as an independent human-scale
reference.

### STEP 6 — Write the engine (manual phase 12)
- **Mirror the original's dispatch exactly**: an ISR-shaped `oneInterrupt()` that walks the
  entity list, and a `mainLoopIteration()` that consumes two frame syncs. Not an
  approximation of that structure — *that* structure.
- **Time:** fixed-step accumulator with a stall clamp, **never one update per
  `requestAnimationFrame`** (60 Hz would be a 20% speed error that looks entirely right;
  144 Hz would be 188% fast). The accumulator's remainder is **state** and belongs in the
  reset set (B7).
- **Renderer: `fillRect` only.** No `drawImage`, `putImageData`, offscreen canvas, CSS
  filters or WebGL. This is not stylistic — it is what makes the headless pixel diff,
  draw-call capture and filmstrip buildable at all, and it cannot be retrofitted.
  *If experiment A says the display-file read-back is live, the engine additionally
  maintains a real 256×192 bitplane and the collision test reads it.*
- **One test hook** (`globalThis.__GAME__`) that can **seed** as well as read. Design it in
  from the start.
- Build the single file from a **template**; escape `</` in inlined JSON and **re-parse the
  escaped payload in the build step** to prove the escaping held.

**What transfers from `game.html` unchanged:** the audio bridge shape, the accumulator/clamp
pattern, the renderer primitives, the test-hook design, the build/packaging, the input model
(keyboard + gamepad + touch, one input mask, recording/replay).
**What must be rebuilt:** the time model, the room/level model, room transitions, the entity
model, collision, the HUD.
**What would be actively wrong to copy:** every Chuckie Egg 1 *constant* — `T_GROUNDED`,
`T_AIRBORNE`, `FRAME_RELOAD=$82`, `PASSES_PER_TIME=1181`, the tile-ink table, the 8-level
rotation, `sy = 191 - y`. Copying a prequel's constants into a sequel is precisely the
"plausible, not broken" failure this method exists to prevent.

### STEP 7 — Proof (manual phases 13–15)
- Differential test at every clean call boundary, snapshotting **the mutable world** per
  transition, with a **printed branch histogram** beside every match rate and sub-counts
  labelled as such. A "900/900" without the histogram is a claim about early returns.
- **Then run it against the shipped artifact**, not only against a Python model (manual 6.9
  step 8). This step is usually skipped and it is half the value.
- The 120-room plane diff (Step 2's gate) is the strongest single check available and it is
  cheap — keep it as a regression test.
- Headless suite loads the **built** file; canvas stub records draw calls; render twice with
  one flag changed and diff the draw lists.
- Provenance record: routine map, assumption/reality/caught-by table, open questions named,
  **and our own inventions named as ours**.

### STEP 8 — Hand it to a human who knows the original (manual phase 16)
In the case study **six of thirteen** headline corrections came from a person *playing* the
port. A play report is a **bug report, never a specification** — it tells you where to point
the simulator. Never fix one by tuning a constant.

---

## 4b. HARNESS BUILT, AND THE RISK EXPERIMENTS RUN — results

`tools/harness.py` exists, boots the real image through the game's own start-up path, and
reaches live gameplay in room 1. Verified at the gate:

```
PC=$60C2  SP=$A48A  IX=$FF01  I=$3F  IM=1 IFF=1   <- the loader's genuine postcondition
diff vs the naive tape image: exactly 5 bytes ($5C3A,$5C5F,$5C60,$A486,$A487)
                              + 192 real bytes at $FF00-$FFFF that mem.bin zeroed
($FFFF) = $00                                     <- developer cheat OFF
after pressing P at the menu:
  IM 2 selected, I=$FE, all 257 bytes $FE00-$FF00 identical ($FD), $FDFD = C3 D9 7E = JP $7ED9
  room $A3FE = 1, three shadow planes populated, main loop and ISR both cycling
```
`recon/images/live_room01.png` is the frame it produces — room 1, the van, the sign, the
moon, Harry, the ladder, the HUD. **RISK 3 is closed and is now an assertion in the harness.**

### THE CLOCK — Q10, measured. This is the project's most consequential number.
```
main-loop iterations sampled     : 68
ISR invocations per iteration    : {3: 67, 1: 1}      <-- exactly three, near-unanimous
T-states per iteration           : mean 209,417 = 2.996 frames of 69,888
```
**The IM 2 ISR runs at 50 Hz and does the per-entity erase and draw. The main loop's logic
runs once per three frames — about 16.7 Hz.** The T-state spread (2.70–3.30 frames) is
phase drift in *where* the sample lands relative to the interrupt; the **invariant is the
ISR count, not the T-count**. Histogram, then pick the quantity that is actually invariant.

⇒ The engine's shape is: `onInterrupt()` at 50 Hz walking the entity list (erase + draw),
and `mainLoopIteration()` gated to every third interrupt. A fixed-step accumulator drives
the 50 Hz tick; **nothing is keyed to `requestAnimationFrame`.**

### RISK 2 — RESOLVED, and it went the bad way (as predicted)
```
executed instructions below $8000 (CONTENDED) : 2,987,658 of 3,350,000 = 89.2%
      of which in ROM (<$4000)                :         0 = 0.0%
at or above $8000                             :   362,342 = 10.8%
hottest addresses: $78B3, $786F, $789A  — all three are HALTs
```
**89.2% of executed instructions are in contended memory**, so per-path T-state constants
are **not available** (manual §3.8). Anchor timing to the ISR tick and to observable
in-game rates instead. Two bonus findings: **gameplay executes zero ROM instructions** (the
ROM is needed for boot and for signage glyph *data*, not in the steady-state loop), and the
game spends most of its time **halted** — it has spare frame budget, which makes dropped
frames (B2b) unlikely but still worth measuring.

### RISK 1 — PARTIALLY RESOLVED. The read-back is real; its semantics are not yet proven.
```
$93ED (AND (HL) on a screen address) executed : 4,064–4,608 per ~3.3M instructions
$940A (the collision branch) taken            : 0
```
**The game does consult the display file for collision, continuously, every frame.** The
branch was never observed taken, so its *semantics* remain unconfirmed — my attempt to
force it was invalid, because the entity record I overlaid turned out to be the player's
own (`$A451`), so I overwrote the player with itself.

**The architectural conclusion stands regardless.** The predicate is
`screen AND NOT(my_sprite OR background_tile OR edge_mask)` — it explicitly subtracts the
background, so the only thing the display file contributes is **other sprites' painted
pixels**. A tile grid alone cannot answer it. **The engine needs a sprite-occupancy
bitplane** (or an equivalent per-pixel overlap test against other entities).
**Still to do:** find a genuine non-player entity record and force an overlap, or simply
play until the dog reaches Harry, and confirm what `$940A` does (`POP AF ×3` then
`CALL $968C` — an abandon-the-caller idiom, manual C1).

### A correction the harness forced, and it is the manual's G2 exactly
My control-table labels came from the redefine screen's **prompt** order (UP, DOWN, LEFT,
RIGHT, JUMP, TAKE/DROP, ABORT, SAVE). **That is not the table's storage order**, and the
mandatory direction assertion caught it: slot 5 moved the player left, slot 6 right, slot 7
up — and slot 0 froze the player record entirely. Derived from the code rather than the
prompts:
```
$78C1  LD HL,$A42C / LD C,1 / {LD A,(HL); INC HL; IN A,($FE); AND (HL); INC HL ×2;
       JR nz,+1; CCF; RL C; JR nc,loop}     -> slot i lands in BIT (7-i)
$7902  BIT 7,A / JP nz,$9BDC                -> SLOT 0 = ABORT (it jumps to the menu, which
                                               is why the player stopped being updated)
       BIT 5,A / CALL nz,$A16E              -> SLOT 2 = the save action
       LD ($A48A),A                         -> the input byte the movement code reads
```
Defaults are the classic Spectrum layout: **Q/A/O/P + SYM SHIFT**, with `0` abort, `1`
take/drop, `S` save. Slots 1, 3, 4 are still INFERRED — confirm against `$A48A`'s consumers.
Had this not been asserted before measuring, every input-driven number would have been
precise nonsense.

---

## 4c. PHASE 8 COMPLETE — the verification battery, and what it corrected

Five probes ran against the live harness, then an adversarial audit that **re-ran every
load-bearing measurement itself**. Reports: `notes/probe*.md`; audit scripts `tools/audit_*.py`.

### THE PHASE-8 GATE: PASSED
```
=== 120-ROOM PLANE DIFF  (static decode vs live CALL $7920) ===
  rooms compared : 120/120     rooms identical : 120/120
  bytes compared : 276480      bytes mismatching : 0      rooms skipped : 0
negative controls: 1/7/250 injected byte errors -> reported 1/7/250
                   static room n vs live room n+1 -> 119/119 mismatch
                   paint order reversed -> 0/120 rooms changed
```
Independently re-run by the auditor with its own comparator. **Our static extraction is no
longer a hypothesis: it is verified against the running original at 100% coverage.**

One residual, now fully attributed: the game enters a room through `$7913` (paint + spawn +
place objects + `$9088`), not `$7920` alone. That adds **72 property cells across 32 rooms**
— all `XOR $40/$41/$42` at `$9A72`, all inside a carryable object's footprint, `$41` = the
girder (room 96), `$42` = the ladder (room 109). Zero unexplained cells. `tools/audit_entry.py`
must join `p7_diff.py` as a standing regression test, because the manifest currently omits
this overlay and **the property plane is the collision map**.

### RISK 1: CLOSED — and the answer is the expensive one
The branch fires in real play and it kills: `$93EE → $940A → $9674 overlap → $94E5 → $8A29`,
lives 5→4, reached by *playing*, not poking. Structure recovered:

- **Broad phase** — the display-file pixel test at `$937D`, always the player, column-major,
  first hit wins, and `$940A` is a **tail continuation of `$937D`** (the three `POP AF`
  remove its own `PUSH BC/HL/DE`), *not* an abandon-the-caller. The rule it encodes is
  "stop the scan at the first foreign pixel".
- **Narrow phase** — `$968C` builds a cell-space AABB from `(IY+2/3/6/7)`; `$9674` is a
  4-compare separating-axis test, `$A402` first then the `$A490` array, first hit wins.
- **Outcome** — the *other* entity's `(IY+18)`: bit 1 = lose a life, bit 2 = bounce, neither
  = nothing. Census of 47 live types: 39 kill, 8 bounce, never both.

**The background subtraction is NOT exact**: 118/120 rooms are clean, but rooms 1 and 111
carry bitmap painted by `$9011→$8FC1→$7F4F` that the tile map does not describe — 82 foreign
background cells, plus the lift (rooms 26/34/55/104) and the HUD rows. 18 background-only
firings were measured in room 1 alone. **⇒ the port needs a real 6,144-byte 256×192 bitplane,
updated in the game's own draw order. A sprite-occupancy layer is not faithful.**

### THE MAIN LOOP HAS THREE FRAME SYNCS, NOT TWO — my §2.5 was wrong
```
$77B9  housekeeping + player update    <- runs with interrupts still OFF (DI from $78B4)
$77C2  rebuild the redraw queue at $A41C: [player], terminator
$77CF  room transition / checkpoint
$786A  EI/NOP/HALT   <- FRAME SYNC #0   (absent from my §2.5)
$7871  input, sound, $8EE8, $90F0, $7F01,  entity update $8C0A
$7895  EI/NOP/HALT   <- FRAME SYNC #1
$789C  input, sound, collision scan $936B, entity update $8C0A, $7F01
$78AE  EI/NOP/HALT   <- FRAME SYNC #2
$78B5  input, sound, collision scan $936B  ->  JP $77B9
```
And **`$A41C` is a per-iteration derived redraw queue, not a persistent roster** — the loop
writes the player into it every pass and entities *append themselves when they move*. The
live entity array is `$A490`, stride 26, count at `$A48F`. Nothing about the queue belongs
in a snapshot; the array does.

### NEW FACTS THE BATTERY HANDED OVER
- **The monster tables, which nobody had found**: SoA at `$6B00` (room, bit 7 = disabled),
  `$6C00` (row), `$6D00` (col), `$6E00` (type); descriptors `$6F00` stride 4. 255 placements,
  47 distinct types. Only `$6B00` is mutable — and the per-egg difficulty ramp at `$9AE6`
  enables slots progressively, which is the game's difficulty curve.
- **`$6300` property bit 7 = LETHAL** — measured by a point differential with three negative
  controls (poke `$80` → death on the first read; poke `$01` and `$40` → nothing). 535 cells
  across 34 rooms, concentrated in the vats, the generator and the toy maker. Bit 6 (`$40`)
  = a carryable object is here. Solidity is `AND $21` / `AND $2D` — **never a single bit**.
- **`$A3FA` = lives**, confirmed across a real death.
- **The save payload decodes** to five blocks (1,303 bytes), XOR-ciphered with the LFSR
  re-seeded to `$7B7B7B7B` — and by construction it *is* the mutable world state.
- **Q19**: 693M instructions, 3,451,598 stack frames created, every one accounted for.
  `$8A84 LD SP,$FFF0 / JP $77B9` is death — an explicit early exit from the whole iteration.

### FOUR THINGS THE AUDIT CAUGHT THAT WOULD OTHERWISE HAVE SHIPPED
1. **A wrong collision edge-mask formula.** `$9405` does a `CPL` on the mask *between
   columns*; the probe sampled only the pre-flip value. Shipping its formula would test the
   wrong end of the byte on column 1 — spurious collisions on roughly half of all frames.
2. **A false asserted negative.** "`$8699`/`$86AC` do not reach the property plane" rested on
   an arithmetic slip: `(IY+3)` is the *attribute-file* high byte, and `$5800 + $0B00 =
   $6300` exactly. They do read it, 38 times per 1.75M instructions.
3. **Both death write-ups omit `$8A37 LD IY,$A451`.** On entry to `$8A29`, IY is the
   *monster*. A port written from either listing would take the respawn room from the
   monster's flag byte.
4. **`placeObjects` is `XOR $40`, not OR.** They agree on first application and diverge on
   the second — which is exactly the pick-up/re-place path.

### HONEST COVERAGE STATEMENT
Unassisted driven play has reached **3 of 120 rooms** (1, 2, 11), because the player keeps
dying in room 1. The collect/score path `$9515` has **never executed** in 693M+45M+35M
instructions — so the game's entire objective, scoring and pick-up mechanics remain at R0.
Everything about entity behaviour outside those three rooms is unexercised. **A
checkpoint-teleport tour of all 120 rooms is the next priority**, and until it runs, no
claim about entity rules should be quoted above R2.

---

## 4d. PHASE 10 — coverage raised, and the behavioural spec written

Five probes toured all 120 rooms twice (1.53 **billion** instructions), then an audit that
re-ran every load-bearing measurement with its own code. **The deliverable is
`notes/phase10-audit-and-spec.md` — §4 is the behavioural specification, 1,035 lines, every
rule citing an address. Phase 12 is written from that document, not from this plan.**

### The objective path finally executed
`$9515` (collect) had never run in 773M instructions across the phase-8 battery. It fired
**63 times**. With it: `$956B` ×38, `$96B7` (TAKE/DROP dispatch) ×30, `$94F1` (bounce) ×101.

### Coverage, stated honestly
```
distinct PCs, union of both tour passes      4,282   (+1,413 new, 0 lost)
static recursive descent, 9 seeds            4,314
  descended AND never executed                 976
  EXECUTED and NOT DESCENDED                   497   <-- the denominator was wrong
```
So **≤20.3% never executed, and a lower bound in both directions** — descent misses
computed-jump targets. Split by scope: 318 of the 976 are the out-of-scope front end, 51 sit
below `$8000`, and **607 are the gameplay engine**.

### The property bits — all named, by point differential with negative controls
| bit | meaning | player | entity |
|---|---|---|---|
| `$01` | **FLOOR** | blocks, supports; the only bit that crushes under a lift | blocks |
| `$02` | **LADDER** | climbable, state 3 | the only bit a vertical mover may enter, and required |
| `$04`/`$08` | **RAMP** | catches a fall on landing column 1 only | blocks |
| `$10` | **POLE/CHUTE** | controlled descent, `dy = (dy>>1)−2` | blocks |
| `$20` | **TRACK** | holds you up **only while a horizontal key is held** — release and you sink | blocks; the one bit a descending lift passes |
| `$40` | object / vat mouth | ignored by every player mask | blocks |
| `$80` | **LETHAL** | kills from **seven** sites | blocks, never kills |

**Six masks — `$21`, `$2D`, `$12`, `$0C`, `$FD`, `$DF` — and never `if (prop & 1)`.** There
are also **two** property-address helpers that are not the same function: `$8841` uses `ADC`
(carry propagates), `$86AC` uses `ADD` (carry discarded, so it **wraps in page**). They
disagree on 7 of 14 tested cases. Implement both.

### New rules nobody had written down
- **A second fall threshold** at `$8476` (`CP $14`, ≥20) distinct from `$8583`'s `CP 15`.
- **The lift can crush you** — `$8779`, property bit 0 while riding.
- **The factory lever follows the direction you were walking** (`$95FF` branches on
  `(IY+11) = RIGHT − LEFT`), so you can switch the factory off by accident.
- Slot 4 = **DOWN**, measured unassisted with a stationary control.

### Corrections, including to my own work
- **My teleport recipe was not a controlled entry.** `$7838/$7843` rewrites the checkpoint on
  room entry, so poking only `$A46B+$12` inherits a history-dependent respawn position. Pass 2
  restores the whole 26-byte checkpoint. Anything measured under the pass-1 recipe is suspect.
- The phase-8 lethal-cell census said 535; it is **551** (verified two ways, per room).
- `$A52C` (the lift record) is **not** cleared on leaving a lift room — "record populated" ≠
  "room has a lift", and 91 lift-less rooms have a non-zero record.
- A probe claimed the pick-up never completed; its own execution map showed `$95C9
  LD ($A560),A` had run. It had sampled only at room entry and exit, so a completed
  take-and-drop looked like nothing happening.

### THE HONEST LIMIT, and it governs everything above
**Nothing in this battery has ever *played* the game.** Every room was teleported into, at
one arbitrary cell (row 18, col 6) with no relation to any doorway, and both drive policies
are "hold one key". So **`$77CF–$7855`, the room-entry path, was never entered as a room
entry**, the rooms 71↔80 ring (`$77E5`/`$77F5`) has **never executed** despite the plan
naming it the highest-risk edit, and every rate in the document — including "39 kill / 8
bounce" — is a property of the driver, not the game. Manual A5: tables define, screenshots
falsify, and a poked spawn is worse than a screenshot.

**Next: a seeking driver** that walks the property plane toward the `$40` marker, takes,
carries to a vat and drops — run from a natural room-1 start with no pokes. That converts the
objective chain from "reachable under intervention" to measured behaviour, and it is the
precondition for trusting any number in §4 of the spec.

### ✅ DONE — the driver works (`tools/beam.py`, `notes/seeking-driver-status.md`)
```
room 83  -> ARRIVED  40 s  770 expansions
   TAKE:  $96B7 x15   $9515 x1   $956B x1     $A560  $FF -> $01
```
Harry walked to a carryable and picked it up **using only the game's own control table** —
no poke touched the navigation. Beam search over key sequences with the emulator as the
transition function, scored by BFS distance *through the property grid*; the heuristic is
deliberately permissive so it can never call a reachable cell unreachable.

Two earlier designs failed, instructively: a planner over the property plane (it needed a
correct model of the rules, and inherited the `if (prop & 1)` error on an OR-accumulated
plane), and greedy with the same oracle (1-step lookahead sits still in the first local
minimum). Two bugs in the instrument itself were also found — a dedup key too coarse to see
sub-cell movement, which emptied the search at depth zero, and a success test off by the
player's 2-cell sprite height, which reported failure at one cell from the goal.

**Rule carried forward: nothing the search learns may become the engine's physics.** The
heuristic reaches states; the rules still come from the disassembly and the differentials.

Remaining before §4's numbers can be quoted as behaviour rather than driver artefacts: a full
take → carry → vat → drop run from a natural room-1 start, and re-measurement of the rates
the spec currently carries under intervention.

---

## 4e. PHASE 12 SLICE 1 — SHIPPED. Tick, renderer, build, gate.

```
src/engine.js        the engine (12.8 KB)      src/template.html   the page
tools/build.mjs      template -> web/game.html (563 KB, both payloads re-parse)
tests/headless.mjs   22 assertions, all passing, against the BUILT file
tools/shot.mjs       headless rasterizer -> PNG (possible only because render() is fillRect-only)
```

**The pixel gate, run against the built artifact:**
```
rooms compared         : 120       rooms byte-exact : 120
bitmap bytes differing : 0         attr bytes differing : 0
signage cells excluded : 209 across 16 rooms, of which 195 actually differ
22 passed, 0 failed
```

**The clock, asserted as a property rather than a constant:**
```
ticks after 10 s at 30 / 60 / 75 / 120 / 144 / 240 Hz -> 500, 500, 500, 500, 500, 500
```
Refresh-rate independent, one main-loop iteration per three interrupts, stall clamp bounds a
30-second hitch. Plus a determinism property (run 30 → mark, run 90 → later; re-seed and
reproduce both fingerprints exactly) and draw-call capture proving `render()` has no side
effects and paints only colours the Spectrum attribute model can produce.

`recon/images/engine_all_rooms.png` is all 120 rooms rendered by the shipped engine. They
tile into one coherent factory, which is an independent visual confirmation of the 10×12
topology derived from the `±1/±10` deltas.

### Two things deliberately not done in slice 1, both recorded so they cannot be forgotten
1. **The room painter is short-circuited.** The original stores a 13,637-byte display list
   and interprets it at room entry (`$79AF`, 13-way dispatch); slice 1 ships pre-decoded
   planes — 184 KB instead of 13.6 KB, and it does **not** mirror the original's structure
   (manual 7.1). Slice 1b replaces it with the interpreter, and **this same gate verifies the
   swap**. That is the whole point of having built the gate first.
2. **Room-entry painting is absent.** Room 1's van and room 111's delivery bay come from
   `$9011→$8FC1→$7F4F` on the entry path, not from `$7920`. That is the "foreign background"
   the collision predicate reads, so it arrives with slice 3, not before.

### A measurement error worth keeping
The suite first failed asserting the substitute-font gap at 195. Both numbers were right and
they mean different things: **209 cells use the substitute font; 195 of them render
differently; the other 14 are spaces**, blank in both fonts. Both are now asserted, so
neither can drift.

---

## 4f. SLICE 4 — COLLISION, PORTED AND WIRED. And what the WIRING mutation test found.

`$936B` is transliterated (`src/collision.js`, mirroring `tools/s4_model.py`) and gated by a
**332-case differential against the original Z80**, bracketed at `$936F -> $9372`. Every
outcome, firing address, credited record and watched write comes from the original
executing; never from any model. The vectors carry the ROM glyph bytes, so the signage path
cannot be tested against the port's own substitute font (`notes/signage-collision.md`).
The census partitions cleanly: RET, DEATH, BOUNCE, COLLECT, WIN, HARMLESS all non-empty.

Slice 4's model was correct. **Every one of the eight anomalies was a defect in the
instrument, not the model** — that is the slice's real finding, and it is recorded in
`notes/slice4-audit.md`.

### Wiring it in cost one assertion and gained four

`$936B` is called TWICE per main-loop iteration: `$78A2` and `$78BB`. Wiring both turned the
suite from green to `599` entity passes where `600` was asserted. The one-pass shortfall is
**faithful abandonment**, not a dropped call: death inside the first scan goes
`$94E9 -> JP $8A29 -> $8A84 LD SP,$FFF0 / JP $77B9`, which **discards the stack**, so
`$78A5`'s `CALL $8C0A` never runs. Confirmed by isolation — room 1 (no deaths) gives exactly
600/600; room 11 gives 599 passes + 1 abandonment + 1 death.

The assertion was therefore not relaxed but **tightened into an exact identity**:

    entity passes + abandonments == 2 x iterations

Then `tools/s4_wiremutate.mjs` mutation-tested the wiring itself, because slice 3 had already
shown that deleting an entire `CALL $8C0A` left the suite fully green. **Three of five
mutants survived the first run.** Two were real holes:

* **"the collision writes are never committed to memory"** — survived. Worse, the assertion
  written to catch it *also* passed under the mutant, for the wrong reason. The LFSR at
  `$91B1..$91B4` is not a witness for the collision commit, because `$8C0A` steps the same
  `$918A` generator and advances it regardless. Measurement settled it: over 300 iterations
  in rooms 1/5/11 the scan produced **zero writes** — every outcome was RET — so no soak can
  witness the commit at all. It is now gated on the **38 BOUNCE vectors that do write**,
  driven through `Game.collisionScan()` (the method the main loop calls) and then read back
  out of the engine's own memory. Seven addresses genuinely change: the four LFSR bytes,
  `$A459`, `$A45E`, `$A485`.
* **"the DEATH outcome is ignored"** — survived, because the outcome is counted *before* the
  branch, so both the histogram and the pass identity still balanced (0 abandonments, 600
  passes). The **consequence** is what had to be asserted: in room 11, one death costs
  exactly one life (5 -> 4) and re-enters at checkpoint room 1.

The third "survivor" was an artefact of my own tool: a multi-line anchor written with `
`
against a CRLF file silently failed to apply, and **a mutant that never applies reports
exactly like a missing assertion.** Fixed in the mutator, not worked around.

Final state: **5 killed, 0 survived, of 5.** Suite 108 assertions, 0 failing.

### The lesson, stated so slice 5 inherits it

A gate on a *count* does not gate a *consequence*, and a witness shared with another
subsystem is not a witness. Both holes were invisible to review and obvious to mutation.
**For slice 5 the gate is built and shown to fail before the model is written.**

## 4g. SLICE 5 — THE OBJECTIVE. Gate first, and it already found 44 blind spots.

Full detail in `notes/slice5-gate.md`. **There is deliberately no model yet.** §4f ended by
committing to build slice 5's gate and prove it can fail before writing the model; this is
that, and it paid immediately.

**The bracket, confirmed from the bytes** (`tools/s5_dis.py`, recursive descent): `$936B` is
`CALL $937D` (slice 4's scan) then `CALL $96B1` (drop) then `CALL $97BA` (delivery landing)
then `RET`. All 54 objective addresses are reachable inside one call and none is outside, so
the slice-5 bracket `$936B -> $937C` SUBSUMES slice 4's rather than competing with it.

**The comparison set is measured, not written down.** Every address the original writes
inside the bracket is classified by zone, and anything unclassified is reported loudly. That
caught two live variables embedded in the code image -- `$7F84/$7F85` and `$9A73` -- of
exactly the same shape as the already-known `$9B24`, which a hand-authored set would have
missed. Render writes are compared by CELL, not pixel, because slices 1 and 3 gate the
pixels; that boundary is stated rather than assumed.

**225 cases, frozen at the bracket entry, and 225/225 replay bit-identically.** That
self-check runs first in every sweep, because without it everything downstream is noise.

**Then the gate was attacked before being trusted.** Every conditional branch in the
subsystem is inverted in THE ORIGINAL'S OWN CODE and the frozen cases replayed. No model is
involved: the oracle is the unmutated original, the subject is the mutated one. It measures
the CASE SET -- the thing a model differential silently inherits.

    first case set   (80 cases)   41 killed, 44 SURVIVED
    after widening  (225 cases)   50 killed, 35 survived, of which 26 are slice 5's own
                                  (the other 9 are slice 4's tail, gated by its 332 vectors)

Had the model been written first, it would have been differentialled against a case set
blind to 44 branches, and every one of those would have read as a pass.

**Widening bought two things worth naming.** The 12 dead branches in `$9752..$9793` were the
vat dispatch: only room 33 had ever been tested. Acceptance cells were then SEARCHED for
rather than guessed -- the first room-95 case failed because its band was nowhere near the
125 cells that actually accept. With rooms 33/51/110/95 all delivering, one case now reaches
the entire completion chain (VAT-FULL -> vat-score -> score-add -> extra-life -> egg-reveal),
and **the spec's "derived, never run" overshoot quirk has now actually been run**: a basket
carrying a vat from 6 to 9 skips `$982B CP 8`, and that vat can never be completed.

**Three defects in my own instruments, all found by using them.** `--named` generated zero
mutants and the summary printed "the gate bites" over an empty set -- the exact failure the
tool exists to detect, now refused. Survivors were labelled by `max(m <= a)` and reported
"`$9445` inside DEATH `$8A29`", a routine 11 KB away. And "cases that killed nothing" (211 of
225) actually means "never got there first", because the sweep early-exits; pruning on that
number would have deleted working coverage, so the output now says so.

### Closing the holes — four rounds, and the fourth was the useful one

    round 1   80 cases   41 killed   44 survived
    round 2  225 cases   50 killed   35 survived   (26 slice 5's own)
    round 3  362 cases   68 killed   17 survived   (13 slice 5's own)
    round 4  467 cases   68 killed   17 survived   -- 105 new cases killed NOTHING

Rules never reached fell 20 -> 13 -> 4 -> 3. Four things had to be found out to get there,
none of them guessable: the DESCRIPTOR TABLE at `$6A00` (indexed type*3, `ADD A,L` so the
index wraps in the page) without which the lever is unreachable by construction; the WIN's
three preconditions (room 111, column < 7, carrying slot `$28`); that ROOM 115 CANNOT BE
ENTERED at all -- 200,000 instructions after a successful goto reach nothing, confirming the
spec's PROVISIONAL flag; and that THE WIN WAITS FOR A KEYPRESS (`$94D8` zeroes the ROM's
LAST_K, HALTs, loops until non-zero).

**Round 4's negative result was the important one.** 105 new cases killing nothing meant the
survivors were not the kind of thing cases can kill. `$98E6 "20 20"` is not `JR nz`; it is
two ASCII SPACES, and `$98F0 FF` terminates the string. `$94A1 "4C 49 56"` is `"LIV"`. The
mutant generator had been editing INLINE TEXT that the `RST $10` printer consumes, and a text
byte no case executes can never be killed by any case. Those were reported as coverage holes
while being nothing of the kind. The sweep now records every address the case set actually
EXECUTES and splits survivors accordingly:

    6 executed by some case but UNOBSERVABLE -- the real weak spots
   11 never executed at all -- unreached code OR inline data; more cases cannot close these

So the honest remaining gap is **6, not 17** -- and the earlier "26 holes" overstated it by
close to 2x. Two more instrument defects were found the same way: the bracket's end had been
defined by ENUMERATING exits, which failed when the win left by a third route (`$779B`), and
is now defined by SP returning above its entry value -- which is what bracketing a call site
actually means.

## 4h. SLICE 5 — PORTED, WIRED, MUTATION-TESTED. And what the wider gate found.

`src/objective.js` transliterates `tools/s5_model.py`; `tools/s5_freeze.py` exports the
frozen bracket entries; the gate lives in `tests/headless.mjs`; `Game.collisionScan()` now
runs the whole of `$936B`. **466 of 466 brackets the objective owns match the original
exactly on MARKS + STATE + RENDER.** Suite: 118 passed, 0 failed.

### The wider comparison was the point, and it paid immediately

`s5_diff.py` excluded record bytes `+14..+25` and `$7F84/$7F85`, both because the LAST
WRITER of those addresses is the render path and Python has no renderer. Re-gating in JS on
the same narrowing would have thrown the reason for porting away. Nothing is excluded here,
and on the first run **state fell to 22/467** — every failure in the excluded range. That
found **six calls the model had filed under "render" and skipped, four of which are not
render at all**: `$9561 CALL $8BDE` (writes height, width and the bitmap pointer — decided
state), `$884D` at six sites (the previous-field snapshot, i.e. the excluded range itself),
`$A2E7 CALL $A2B9` (the life repaint, last writer of `($7F84)` in any bracket ending on an
extra life), `$98DD CALL $7E51` (the room-95 congratulation, whose `AT 22,9` leaves
`($7F84)` at `$5ACD` — exactly the original's value), `$999A CALL $A36E`, `$A0DE CALL
$A0E2`. Each site was read off the bytes, not guessed. `$97BA` also had a branch the model
missed: `$97D8 JP nz,$97E8` splits still-falling from landed, and the snapshot runs BEFORE
the tally because the tally chain can reach `$9A10` and rewrite the record it snapshots.

### The four "known gaps" were one phenomenon, not two

The notes named them separately — "`$8A29` decrements `$A3FA`" and "the congratulations
sequence repaints digits". Both wrong in detail. Death leaves via `$8A84 LD SP,$FFF0 →
$77B9` and the win via `$94E2 JP $7763 → $779B`, and **both RESTART THE ROOM before SP
returns above the bracket entry**. All four answers carry a whole room entry: 768/768 tile
plane, 768/768 property plane, 1536 render cells, the player and entity records rebuilt.
That is `$7913`, slice 3's code, which the engine calls at the call site. So the boundary is
structural rather than a list of awkward tags: their state is out of scope and what is
asserted instead is that the port's marks are a **prefix** of the original's. A test holds
the count at 4 — if it grows, something has stopped being modelled.

### The wiring mutation test found a missing CASE, not a missing assertion

`tools/s5_wiremutate.mjs`, 8 mutants: **8 killed, 0 survived** — but only after two rounds.

* **`$970A`, the refused-drop undo, SURVIVED.** Of 467 cases, 20 attempted a real drop and
  **all 20 placed the object**; nothing had ever been refused, so nothing could notice the
  undo going missing. `tools/s5_refusal.py` *searched* for the condition rather than guessing
  it and found 20 refusing cells in room 1 alone. Three captured → **470 cases**, and the
  mutant dies. The port had `$970A` right; the point is that nothing could have said so.
* **The multi-line anchor reported ANCHOR NOT FOUND**, which the tool refuses to score as a
  kill. `src/objective.js` is LF while the older sources are CRLF, and slice 4's normaliser
  guessed one newline style from the first file. The same trap slice 4 documented, one level
  along. Per-file now.

### Still open
1. The 6 executed-but-unobservable branches in `notes/slice5-gate.md` — weak spots in the
   case set, not in the model. Porting cannot close them; more cases can.
2. `tools/s5_model.py` is now BEHIND `src/objective.js` by those six call sites. It is the
   spec of record for the derivation and is left as it was when it was gated; the JS is the
   shipped artefact and has its own 470-vector gate.
3. Slice 6: sound. Then the HUD, game-over, the provenance record and the declared gaps.

## 4i. SLICE 7 — THE HUD. Where the reconnaissance was wrong, and the two bugs it hid.

`src/hud.js` ports `$A107`; `tools/s7_hudcap.py` freezes 864 spans of `$7982..$79AA` from
the original; `Game.paintRoom` runs the block. **864/864 exact** on display-file rows 0-1,
the 64 attribute cells under them, all ten score digits, all 121 bonus-table entries and
the seven scratch bytes — plus 864/864 on `$A107`'s own postcondition at `$79A4`.
`tools/s7_wiremutate.mjs`: **17 killed, 0 survived.** Suite: 149 passed, 0 failed.

### The note guessed, the bytes answered

`notes/slice7-hud.md` read `$7968..$79A7` as a screen INITIALISATION with an entry point
nothing in the image targets, and framed the wiring question as "once per game, per egg or
per room?". `tools/s7_hud.py` walks it backwards: of the 98 addresses that decode into
`$7982` without an intervening RET/JP, **exactly one is referenced anywhere — `$7920`, the
room paint the port already calls.** The HUD is not a routine at all; it is a span in the
middle of `paintRoom`. There was nothing to hang it off and never had been.

### Three of four pieces were already ported — and one of them was mis-commented

`$A36E`, `$A2B9` and `$A0E2` arrived in slices 3 and 6 for reasons unrelated to the HUD.
Only `$A107` was missing, and it is **not render**: its tail reads `($A380 + room)`, returns
if bit 7 is set, else sets it and awards that room's egg bonus `($A3F9)` times through
`$A0BD`. Porting it as paint would have dropped a scoring rule silently; 396 of the 864
vectors exercise it. `$A2B9`'s trailing `$37` was commented as "the trailing '7'" — with
`($5C36)` at `$73B8` it is a TILE, and tile `$37` is the blank that fills all 7680 cells of
rows 0-1 in all 120 rooms. It is an ERASER for the icon a higher life count left behind,
which is also why the display caps at nine: nine icons plus the eraser is exactly ten cells
from column 22 to the screen edge.

### What the gate found that reading could not

* **Six bytes nobody shipped.** `$A107`'s own inline string at `$A10A` (`AT 1,0 / INK 7 /
  $FF`) was in no extracted region. Missing data that contains no text does not look
  missing — `$7E51` walks zeroed memory treating every `$00` as an INK code, so the score
  printed **18 glyphs from row 0 column 27** instead of ten from row 1 column 0. The
  wiring assertions were green; only the differential saw it.
* **A bracket too coarse.** Sixteen of seventeen mutants died at once. The survivor —
  "'fix' the `$A136` quirk" — was not a missing assertion: `$A107` leaves `($5C36)` pointing
  at `$A44F`, inside the score variable, and `$79A4`'s own `$7E51` overwrites it four
  instructions later, so at `$79AA` it is genuinely invisible. The answer was a finer
  bracket (a mid-span snapshot at `$79A4`), not a new assertion. **A survivor is a question
  about the gate's shape, not always about its assertions.**
* **Three fixtures that had been comparing the wrong world.** Wiring the HUD in broke the
  pixel gate, the transition assertion and the `$9011` background measurement — all three
  because they used `new Game(assets)` with RAM zeroed, so `($A3FA)` was 0, and `$A2B9`'s
  `DJNZ` with B=0 paints **256** life icons across the whole screen. Faithful (`$A2C7 CP 9`
  takes the carry branch at zero); the fixtures were comparing a state the original is never
  in. They had looked correct for six slices because nothing painted rows 0-1 at all.

### The ordering, measured rather than assumed

The port replaces the display-list walk with a captured-plane render, so the HUD has to go
AFTER the render or be wiped by it — equivalent only if the walk never writes rows 0-1. Two
measurements, not an argument: the captured tile plane is `$37` in all 7680 cells of rows
0-1 across all 120 rooms, and one single run of `$7920` snapshotted at `$79AA` and again at
its return gives identical rows 0-1 in 12/12 rooms. (The first version of that second
measurement compared the HUD span alone against a whole `$7920` and said 12/12 DIFFERENT —
it was reading a screen still holding the settle's leftovers against one `$7959` had just
cleared. Two snapshots of ONE run cannot make that mistake.)

## 4j. SLICE 8 — THE LIFT. The fourth subsystem to ship absent behind a green suite.

`src/lift.js` ports `$90F0`; `tools/s8_liftcap.py` freezes 924 spans from the original;
`Game.liftMove` runs it at `$7886`. **924/924 exact** on the whole of RAM from `$3C00` up,
address for address, *and* on the marks as an ordered sequence.
`tools/s8_wiremutate.mjs`: **29/29 killed, 3 declared equivalent with proofs.**
Suite: 193 passed, 0 failed. Full record in `notes/slice8-lift.md`.

### The assertion was written first, and it failed

`$9088` (the per-room arming) had been ported since slice 3; `$90F0` (the per-iteration
move) had not. So the lift record was built correctly on entering rooms 26, 34, 55 and 104
and then never moved: **one distinct attribute address over 200 iterations in all four
rooms.** Nothing in a 157-assertion suite could see it — the same shape as `$7F01` shipping
unported for six slices. §21b of the suite was written before `src/lift.js` existed and
failed 15 times, which is the only evidence that it can fail at all.

### Three lessons that generalise

1. **A mutation survivor is sometimes a missing NUMBER, not a missing assertion.** A mutant
   that called `$90F0` twice per iteration passed everything: it covered the same ground at
   twice the speed and every "does it move" assertion was still satisfied. The fix was to
   measure the RATE — four iterations per cell row, 80 per traverse — and assert it. Slice 7
   learned that a survivor can mean a bracket too coarse; this is the other case.

2. **A call site's unconditionality has to be asserted where it is invisible.** `$90F4`'s
   `OR A / RET z` is the routine's own no-lift test, so a call site that skipped rooms with
   `($A534) == 0` behaves identically in all four lift rooms. It is only detectable in a
   room with no lift, and that is now an assertion.

3. **Equivalent mutants are worth keeping, with proofs.** Three survived and cannot be
   killed: two provably (nothing writes `($A52F)` between `$9107` and `$911C`; `$9131`'s
   high byte is dead because `$8E94` recomputes `(IY+3)` from `(IY+5)`), and one only under
   measurement (the lift-vs-entity draw order is pixel-identical in all four rooms, because
   no entity there ever occupies a cell the lift is drawn into — labelled
   EQUIVALENT-UNDER-MEASUREMENT rather than EQUIVALENT, and flagged for promotion if a later
   slice moves an entity through a lift's column span). Deleting them would have made them
   look like mutants nobody thought of.

### And one about capture hygiene

The first freeze kept the Z80's own return-address pushes and 16 of 924 vectors failed at
`$FEF2` — all of them the *first* span of a group, because later spans matched only where
the previous span had already scribbled the same bytes into the base. The fix was not to
exclude a guessed range from the comparison but to **measure** the SP window each span
visited (`$FFE2..$FFEE`) and drop those 251,814 writes at freeze time with a count. The gate
then compares all of `$3C00..$FFFF` with no exclusion at all — stricter than slice 5, which
excluded whole zones by name.

## 4k. THE `$77CC` NOISE SLICE — a gate measured against the port instead of the original

`$92E7` has eight main-loop call sites. The port wired seven, and slice 6 asserted
`calls + abandonments == 7 * iterations` **as an exact identity**. It passed for eight
slices, because 7 was measured against the port. Self-consistent, and blind.

`tools/s6_sitecount.py` asks the original instead, and records for each iteration the
**SET** of sites that fired rather than how many — the first version counted, and a count
cannot tell "missing `$78A8` and `$78B8`" from "missing `$77CC` and `$7867`". Exactly three
shapes, over three sessions (199/1 idle, 67/3 walking, 294/6 in room 5):

| shape | when | `$8C0A` | `$936B` | ISR ticks | `$92F4` |
|---|---|---|---|---|---|
| **8/8** | completed | 2 | 2 | 3 | 2 |
| **6/8** | death in `$78A2`'s scan | 1 | 1 | 2 | 2 |
| **0/8** | death in `$80B6` at `$77BF` | 0 | 0 | 1 | 0 |

### The second defect, which only the site-set could show

`$8A84`'s `JP $77B9` goes to the **loop top**, not to the next frame sync — so a death in
the first collision scan skips *every phase that would have followed*. The port modelled it
as skipping `$78A8` alone and still ran phase 2, which meant `$78B8`'s noise slice firing
when the original skips it **and an extra `$78BB` collision scan the original never
performs.** Two divergences hidden behind one plausible-looking comment.

### Three rules this leaves behind

1. **A rate asserted against your own implementation is not a gate.** The number has to come
   from the original, exactly as a state vector does. "Seven per iteration" had the form of a
   measurement and the content of an assumption.
2. **Count the SET, not the total,** whenever you are attributing a shortfall to a cause.
3. **A total is satisfied by a swap.** Eight calls is satisfied by calling one site twice and
   dropping another, so the per-site counter is now the assertion and the total is a
   corollary — there is a mutant for exactly that swap and it is killed.

Cost: three assertions in §12a and one in §16c had to be rewritten, because they used the
completed-iteration count as their denominator and an abandoned iteration no longer reaches
phase 2. Each now states what its own shape contributes. That intricacy is the honest price
of describing three shapes; the previous single number was simpler and wrong.

## 4l. SLICE 9 — THE DEATH TUNE. Found by asking a question no gate had asked.

`src/sound.js` ports `$A2EB` and the ROM BEEPER's measured law; `tools/s10_tune.py` freezes
the original's 726-edge train. **Exact on edge count, on every level, and on every
within-note span.** `tools/s10_tunemutate.mjs`: **13/13 killed, 2 declared equivalent with
proofs.** Suite: 212 passed, 0 failed. Full record in `notes/slice9-death-tune.md`.

### The find was the method, not the routine

Nine slices of gates, all green, and the game was silent on death. No assertion could see it
because every sound assertion was about `$92E7` and `$92F4`. What found it was a question
nobody had asked: **descend from the loop top, list every `CALL` target, and report which are
never named in `src/`** (`tools/s9_coverage.py`), then narrow that list by driving the
ORIGINAL and recording which actually execute (`tools/s9_reached.py`). 32 static candidates,
10 executed, 1 real gap.

Worth keeping as a habit: the vector sets answer *"is what we ported correct?"*. They cannot
answer *"is there something we never ported?"* — that needs a reachability sweep, and it is
cheap.

### Both halves of that sweep are weak evidence on their own

The static walk over-approximates badly — it lists a dozen call sites in `$7A00-$7AC1`, a
region nothing `CALL`s or `JP`s into, and reports `$BAC3` from inside the sprite bitmap
block. And *"src/ never mentions `$XXXX`"* is not evidence of absence: six of the ten hits
were the glyph/property-plane cursor primitives behind `$7E34`/`$7E51`/`$7E91`, whose
behaviour is gated to the byte and which src/ simply implements without quoting their
addresses. Both tools now carry that warning in their own headers.

### The lesson that generalises

**A second voice breaks every assertion that used the first one's total as its own count.**
Two assertions read `sound.events.length` as "the number of tone edges" — true while the tone
was the only source, false the moment the tune existed. The repair was to subtract the tune's
edges, *not* to give the tune a private sink: the machine has one speaker, and modelling two
would have made the audio bridge wrong to make the test easy.

The same shape appeared twice more in one slice: `renderPCM` tested the speaker level
truthily (fine for `$10`/`$00`, wrong the moment `$03B5` ORs in a non-zero border), and a
fixture asked for 150 *ticks* when it meant 50 iterations' worth of progress — the blocking
pause turned those into 28 and the test failed on entirely faithful behaviour.

## 4m. SLICE 10 — THE FACTORY MACHINE. A bug report that was better than the gates.

`src/machine.js` ports `$8EE8`; `tools/s11_machcap.py` freezes 1364 brackets.
**1364/1364 exact on state and on marks.** `tools/s11_machmutate.mjs`: **21/21 killed.**
Suite: 235 passed, 0 failed. Full record in `notes/slice10-machine.md`.

Reported as cosmetic — *"a van segment that covers Harry as he jumps out is missing in the
original graphics version"* — and it was neither cosmetic nor a renderer bug. `$8EE8` runs
at `$7883` every iteration, repaints one of the van's seven strips per pass, roves the
machine through rooms 71-80, and clears and re-arms the noise. None of it was ported.

### Three rules

1. **Split a difference before you threshold it.** The enhanced-vs-faithful check watched a
   TOTAL pixel count against `> 50`. Room 1 carried a steady 251-pixel hole, and the hole was
   helping the assertion pass. Recolour and shape are different things and a total cannot
   tell them apart.
2. **Being named in a comment is not being ported.** `tools/s9_coverage.py` looks for
   routines the loop reaches that `src/` never names — and `$8EE8` was named twice, as "the
   thing that clears `($91B5)`". Its own header warns about this; the warning was written one
   commit before the case that proves it.
3. **A driven coverage sweep only proves what the drive reached.** `tools/s9_reached.py`
   would have caught this, but it drives with `Cases.goto()`, a death-teleport that lands
   after the room-1 intro. Both tools now say so in their headers.

### And the assertion that replaced the wrong one

Not "the two renderers agree" — faithful mode IS the display file and is gated in all 120
rooms, while enhanced mode is our own invention that re-derives the background, so they are
allowed to differ. The gate is against the ORIGINAL's own numbers: every van column heals to
its room-entry value, and column 6 must actually have been damaged first, or the healing was
never exercised. The original's curve is 402 -> 377 -> 371 -> 402; the port's was 402 -> 331
-> 331 for ever.

## 5. RISK REGISTER — the three assumptions most likely to sink this
*(RISK 3 closed, RISK 2 resolved, RISK 1 partially resolved — see §4b. Retained for the
record, because the "caught by" column is the only honest signal about what verification
is worth investing in.)*

### RISK 1 — "The engine can be state-then-render, because the game has a tile grid."
Six of the eight recon diagnostics converge on a clean Model-1 picture, and it is what an
engineer reading them would build. **One instruction contradicts it:**
```
$93ED  AND (HL)        ; HL = a display-file address in $4000-$57FF
$93EE  JP NZ,$940A     ; -> POP AF ×3, abandon the caller
```
The predicate is *"is any lit pixel here neither mine nor the background that belongs in
this cell?"* — sprite-vs-sprite collision read **out of the framebuffer**, on the main loop,
twice per iteration. If that branch is live, **the display file *is* game state** and a
state-only engine cannot reproduce the game.
**Falsify it:** experiment A, ~1 hour. **It gates a multi-week architectural decision — run
it before writing one line of renderer.**

### RISK 2 — "Per-path T-state constants are available."
The claim that the hot code is above `$8000` came from a **byte-coverage** histogram, not an
execution histogram, and it is contradicted by the addresses: the ISR entry, the entity
update, the whole screen-address family, the cell writer, the room painter and the main loop
are **all below `$8000`**. If this survives into the plan, we budget for a
`T_GROUNDED`/`T_AIRBORNE` pair, spend a week trying to measure clean modes, get a smeared
bimodal mess from ULA contention, and then either ship a wrong constant or restart the time
model. Manual §3.8's fallback (frame mean, or calibrate to an observable in-game rate) is a
**different design, not a tweak**.
**Falsify it:** experiment B, ten extra lines. Predicted outcome: >30% of executed
instructions below `$8000`, and the answer becomes "contended, mean only".

### RISK 3 — Freezing the wrong memory image.
`mem.bin` is what every static diagnostic analysed, and it is **192 bytes wrong at
`$FF00-$FFFF`** plus five bytes elsewhere. The third-party RZX snapshot is a **128K**
machine. The entry point is not at risk (`$60C2` is triply confirmed), but a document
declaring phase 2 closed against the wrong image would have every later measurement inherit
it silently — the manual's "precise nonsense".
**Fix:** Step 1's assertion. Twenty minutes, and it converts a claim into a gate.

**Lower-tier open items, all named:** what each `$6300` bit means · the pre-shift/`(IY+10)`
contradiction · what persists across a room transition · the monster tables · the `$20`/`$21`
FRAME record's meaning (232 records, 14.6% — a conveyor or track, *guessed*) · whether
anything re-seeds the LFSR · the 16-byte graphics orphan at `$EA8E` · the unclassified
regions `$70F0-$7105`, `$7AC7-$7D96`, `$A30C-$A36D`.

---

## 6. REPOSITORY LAYOUT

```
E:\Software\Chuckie2\
  ChuckieEgg2.tzx          the tape (owner's)
  PORTING-ZX-TO-JS.txt     the method
  game.html                the prequel port (reference only — do NOT copy constants)
  PLAN-CHUCKIE-EGG-2.md    this file
  tools/                   tzx parser · disassembler wrapper · room decoder · gfx extractor
                           · harness (SkoolKit) · differential runners · filmstrip · WAV render
  notes/                   the behavioural spec, routine map, assumption/reality table,
                           open questions, the decision log
  src/                     engine template + modules
  assets/                  EXTRACTED GAME DATA — gitignored, never published
  web/game.html            the built artifact — never published
  tests/                   headless suite, run against the BUILT file
```

---

## 6b. THE FAITHFUL / ADDED BOUNDARY — decided, and enforced by an assertion

> **DECISION (owner, recorded):** ship **two colour modes**. `faithful` reproduces the ZX
> Spectrum's one-ink-per-8×8-cell attribute clash exactly as the original had it.
> `enhanced` gives every object its own colour with no bleed.

Manual §0.3 allows exactly this and imposes two rules: build the faithful engine first, and
**make the boundary an assertion, not an intention.**

### Why this is safe, measured rather than assumed
A read-watch over `$5800-$5AFF` across ~1.4M instructions of driven play found **three**
reader sites and no others:
```
$807C x255   the sprite attribute paint   LD A,(HL) / AND $F8 / OR (IY+9) / LD (HL),A
$7F5E x217   the attribute restore        read-modify-write
$7FE4 x124   reads the shadow plane to restore background colour on erase
```
All three are **read-modify-write inside the drawing path; not one feeds a comparison or a
branch.** Contrast the bitmap, where `$93ED` reads the display file and *branches* on it —
that is why the framebuffer is game state and the attribute file is not. **Colour cannot
affect behaviour in this game.**

The bleed itself is one instruction: `$8063`'s `AND $F8 / OR (IY+9)` keeps the cell's paper
and BRIGHT and **replaces its ink with the sprite's**. Harry staining a sign yellow is that
`OR`.

### The design — and a correction to what I first proposed
I originally suggested a per-pixel **ownership plane** (49,152 bytes tracking which object
painted each pixel). **That is the wrong design and I am not building it.** A byte of the
display file is 8 pixels — the same width as a character cell — so per-byte ownership
reproduces the very quantisation we are removing, and per-*pixel* ownership is 48 KB of
duplicated state that must then be kept coherent with the bitmap through every erase and
redraw. A second source of truth for something already derivable is exactly the kind of
state that rots.

Instead the renderer takes a **draw list**: the background planes, plus, per entity, its
bitmap, position, dimensions and its own ink (`(IY+9)`, fed from the per-type table at
`$6A00`). Then:
```
faithful : composite bitmap + one ink per cell        (today's path, byte-exact, gated)
enhanced : background from the tile/attr planes, then each entity's pixels in ITS ink
```
**The enhanced mode invents no colour.** It uses the original's own per-object ink
assignments and simply declines to quantise them to the cell grid.

### The boundary, as a test rather than a promise
The headless suite asserts that running N iterations with `enhanced` on and off leaves the
simulation fingerprint **byte-identical**. `render()` is already asserted side-effect-free,
so this should hold by construction — which is exactly why it is cheap to assert and worth
asserting anyway. Intent is not a boundary; a test is.

Known limit, stated rather than discovered later: this removes **sprite-over-background**
bleed. Background-against-background clash is inherent in the artwork, because each tile
cell carries its own attribute in the room data.

---

## 7. DECLARED GAPS (state these in the README, per manual §5.2 check 5)

- **ULA memory contention is not modelled** in the harness's default core (a contended
  `CMIOSimulator` exists and can be run for calibration). Magnitude to be measured, not
  assumed — see RISK 2.
- **The Spectrum ROM is not shipped.** Where gameplay needs ROM output — the room-signage
  glyphs drawn from `$3C00`, and the `BEEPER` tune — the port must either render those
  glyphs from a **freely-licensed** 8×8 font of our own choosing (declared as a deliberate
  visual difference) or omit the affected surface. **We will not transcribe the ROM font
  into the artifact.** Decide at Step 0 and record which.
- Whatever Step 0 scopes out (instructions reader, printer dump, tape save/load, the
  developer cheat) is listed as *deliberately not reproduced*.
- Frame drops on update overrun: reproduced or declared, per experiment C.
- Anything still open at ship time is named in the provenance record, **including which
  parts are our own invention rather than the original's behaviour**.

---

## 8. STATUS AND THE NEXT STEP

**Done:**
1. ✅ Step 0 — scope decided (gameplay only).
2. ✅ `ce2_realstart.z80` frozen as *the* image, with the 5-byte + 192-byte assertion.
3. ✅ SkoolKit harness built (`tools/harness.py`), boots through the game's own path.
4. ✅ Driven into live play; experiments **A, B, C** run; **RISK 3 closed, RISK 2 resolved,
   RISK 1 partially resolved**; the clock model measured (50 Hz ISR, logic every 3rd frame);
   the control-table mislabelling caught by the mandatory direction assertion.

**Next, in order:**
5. **Force the collision branch** — find a genuine non-player entity record and overlap it,
   or play until the dog reaches Harry. Confirms RISK 1's semantics and what `$940A`
   abandons. *(~1 hour)*
6. **Experiments D and E** — Q3's two self-modification watches (there is real opcode
   rewriting at `$78D5` and `$8A7D`) and Q19's dynamic stack-imbalance scan. Q19 is the one
   scan that finds rules nobody knew existed, and this game already shows `POP AF ×3` at
   `$940A`. *(~2 hours)*
7. **The 120-room plane diff gate** — poke `$A3FE`, call `$7920`, dump `$5D00`/`$6000`/
   `$6300`, diff all 2,304 bytes per room against the static decode, for all 120 rooms.
   100% differential coverage of the level data. *(an afternoon)*
8. **Decode the save-game payload** (`$A21B`, five blocks) — by construction it is the
   complete mutable world state, i.e. the variable map, free. *(30 min)*
9. **Ask the multi-room question** — hash `$6600-$6928` and `$A380-$A3F8` across a room
   round-trip. Does a dropped object stay dropped? Does a killed monster respawn?
   *(10 min, and it sizes the whole state model)*
10. Then phase 10 proper: name the `$6300` property bits **from the predicates that read
    them**, and the entity record layout via `IY`.

Format archaeology is finished. The architecture is now determined rather than guessed:
**a 50 Hz ISR walking an entity list, logic every third frame, a tile grid plus a real
sprite-occupancy bitplane, timing anchored to the ISR tick rather than to T-states.**
