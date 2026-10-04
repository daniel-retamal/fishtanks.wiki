Type `6 + 7`, press `Enter`, and a fish answers **13**. No fish parses anything: every character crosses a wire. This guide builds it, block by block. It is the endgame of [[Botfish]]; read that page and [[Blueprints and Chips]] first.

![The player types three sums and the calculator answers 13, 18 and 7](images/calculator.gif)

**What it really is:** an adding machine for one-digit numbers. It keeps the **last two digits it hears** and adds them, so the `+` is only a separator: `6 + 7`, `6 7` and `6 plus 7` all answer `13`.

## What you need

| Thing | Why |
|---|---|
| A Matrixtank | to be connected |
| 53 botfish | 9 for the Full Adder's bench, 44 for the board. Catch a few, then **print** the rest: a blueprint of *n* wired fish prints *n* fresh botfish |
| Inverter Coils | 104 (72 of them go into the eight chips) |
| Delay Spools | 57 |
| 1 Cochlea, 2 Core Stacks, 1 Glyph Panel | |
| 1 Blank Circuit Blueprint, 8 Fabricators, 144 Blank Wafers | for the chips |
| Two tanks | a **bench** for the adder, and a tank with room for the board's 44 fish (a bought tank holds 50) |

Name every fish as in the tables: the wiring refers to them. In the wiring panel, *listens* takes channels separated by commas; a part's pins are the rows under its name.

## 1 · The Full Adder, nine fish

A full adder adds three bits (`a`, `b`, a carry in `cin`) into a `sum` bit and a carry out `cout`. Built from NOR gates only, it is nine coiled fish. Build it in a tank of its own (the bench).

| Fish | Parts | Listens | Drives |
|---|---|---|---|
| `N1` | Coil | `a, b` | `n1` |
| `N2` | Coil | `a, n1` | `n2` |
| `N3` | Coil | `b, n1` | `n3` |
| `N4` | Coil | `n2, n3` | `n4` |
| `N5` | Coil | `n4, cin` | `n5` |
| `N6` | Coil | `n4, n5` | `n6` |
| `N7` | Coil | `cin, n5` | `n7` |
| `Sum` | Coil | `n6, n7` | `sum` |
| `Cout` | Coil | `n1, n5` | `cout` |

![The Full Adder's schematic](images/full-adder-schematic.png)

Now use a **Blank Circuit Blueprint** in the bench tank and call it `Full Adder`. The Foundry shows its pins: `a, b, cin → cout, sum`.

![The Full Adder in the Foundry](images/foundry.png)

## 2 · Eight chips

In the calculator's tank, have eight botfish named `Fa0`…`Fa3` and `Fb0`…`Fb3`, and etch the adder into each:

```
/etch "Full Adder" "Fa0"
```

Each is now one fish with five pins, answering in one stage. An etched fish's pins start out wired to channels named like the pins (`a`, `b`, `cin`…); you rewire them below.

## 3 · The ear

| Fish | Parts | Listens / pins | Drives |
|---|---|---|---|
| `Ear` | Coil, 3 Spools, **Cochlea** | listens `clk, fin`; `char ▸ kbd`, `strobe ◂ clk`, `ready ▸ rdyln`, `done ▸ fin` | `clk` |
| `Nk4` | Coil | `kbd4` | `nk4` |
| `Nk5` | Coil | `kbd5` | `nk5` |
| `Dig` | Coil | `nk4, nk5` | `dig` |
| `Line` | - | `rdyln` | `line` |

`Ear` is a slow clock that pulls one character a tick out of what you typed, onto the 8-bit bus `kbd`. Every digit is `0x30` to `0x39`, so a digit is exactly "bits 4 and 5 are on": `dig = kbd4 AND kbd5`, three coils, no parsing.

## 4 · The two numbers

| Fish | Parts | Pins |
|---|---|---|
| `Stacka` | **Core Stack** | `data_in ◂ kbd`, `write ◂ dig`, `data_out ▸ a` |
| `Stackb` | **Core Stack** | `data_in ◂ a`, `write ◂ dig`, `data_out ▸ b` |

On every digit, `Stacka` stores the character and `Stackb` stores what `Stacka` held a stage earlier. Two memories in a chain are a shift register: after `6 + 7`, `a` holds `'7'` and `b` holds `'6'`.

## 5 · The sum

`'6'` is `0x36`, and its low four bits *are* six. So the four `Fa` chips add the low nibbles, carry to carry:

| Fish | `a` ◂ | `b` ◂ | `cin` ◂ | `cout` ▸ | `sum` ▸ |
|---|---|---|---|---|---|
| `Fa0` | `a0` | `b0` | `zero` | `c1` | `s0` |
| `Fa1` | `a1` | `b1` | `c1` | `c2` | `s1` |
| `Fa2` | `a2` | `b2` | `c2` | `c3` | `s2` |
| `Fa3` | `a3` | `b3` | `c3` | `c4` | `s3` |

(`zero` is a channel nobody drives: always off.)

**Is it ten or more?** `ten = c4 OR (s3 AND (s1 OR s2))`, true for exactly 10 to 18:

| Fish | Parts | Listens | Drives |
|---|---|---|---|
| `Nor12` | Coil | `s1, s2` | `nor12` |
| `Ns3` | Coil | `s3` | `ns3` |
| `And10` | Coil | `ns3, nor12` | `and10` |
| `Ten` | - | `c4, and10` | `ten` |

**The units digit** is the sum plus six whenever `ten` is on (because sum − 10 = sum + 6, in four bits). Six is `0110`, so `ten` goes into bits 1 and 2:

| Fish | `a` ◂ | `b` ◂ | `cin` ◂ | `cout` ▸ | `sum` ▸ |
|---|---|---|---|---|---|
| `Fb0` | `s0` | `zero` | `zero` | `d1` | `u0` |
| `Fb1` | `s1` | `ten` | `d1` | `d2` | `u1` |
| `Fb2` | `s2` | `ten` | `d2` | `d3` | `u2` |
| `Fb3` | `s3` | `zero` | `d3` | `d4` | `u3` |

## 6 · The display

The answer is written on a **Glyph Panel** in two strokes: a `1` if `ten`, then the units digit. Delay Spools time the strokes long after the adders have settled.

| Fish | Parts | Listens | Drives |
|---|---|---|---|
| `Rdy` | 20 Spools | `fin` | `rdy` |
| `Rdy6`, `Rdy8`, `Rdy14` | 6, 8, 14 Spools | `rdy` | `rdy6`, `rdy8`, `rdy14` |
| `Nrdy`, `Nrdy8`, `Nten` | Coil | `rdy`, `rdy8`, `ten` | `nrdy`, `nrdy8`, `nten` |
| `P1` | Coil | `nrdy, rdy6, nten` | `p1` (first stroke) |
| `P2` | Coil | `nrdy8, rdy14` | `p2` (second stroke) |
| `W1`, `W2` | 3 Spools each | `p1`, `p2` | both drive `wr` |
| `Ch0p` | - | `p1` | `ch0` |
| `Np2`, `Nu0`…`Nu3` | Coil | `p2`, `u0`…`u3` | `np2`, `nu0`…`nu3` |
| `G0`…`G3` | Coil | `nu0, np2` … `nu3, np2` | `ch0`…`ch3` |
| `Ch4`, `Ch5` | Coil | *(nothing)* | `ch4`, `ch5` |
| `Say` | **Glyph Panel**, `width` 2, `height` 1 | `char ◂ ch`, `write ◂ wr`, `clear ◂ line` | - |

`Ch4` and `Ch5` listen to nothing, so their coils keep `ch4` and `ch5` on: that makes every character on the bus `0x30` + something, a digit. A sum under ten never fires the first stroke, so `3 + 4` reads `7`, not `07`.

![The finished board in /circuit: 43 fish, too many to draw](images/calculator-schematic.png)

## 7 · Ask it

Freeze `Say` somewhere you can see it (`/freeze "Say"`, `/nudge`), wait a few seconds for the cold board to settle, then type `6 + 7` and press `Enter`. Watch the bubble over `Say`.

Answers it has given: `9 + 9 → 18`, `8 + 7 → 15`, `5 + 5 → 10`, `3 + 4 → 7`, `0 + 0 → 0`, `6 + 7 → 13`.

## If it answers nonsense

- Open `/circuit`, `Enter` on a fish, and compare its panel with the tables, letter for letter. A pin left on its default channel is the usual culprit.
- Coffee and `/fps` change how fast it thinks, not what it thinks.
- Keep it out of a Radioactivetank: radiation retunes wires.
