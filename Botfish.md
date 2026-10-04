A **botfish** is a logic gate that swims. Wire a few together and they compute: blink, count, remember, react to the tank, and run your farm while you sleep. The far end of it is a calculator made of 44 fish.

You need no programming to start. A botfish has **one input** (its eye) and **one output** (the tip of its antenna). That is all a gate is.

## Getting one

1. **Get connected.** Fish up a **Computer** (a Legendary find) and use it: it grows a **Matrixtank**. Owning one opens the **Robotics bench** in the shop.
2. **Get a Botfish.** It is a Legendary: it bites only in the Matrixtank. Breeding, cloning and wishing work too.
3. **Get parts** at the Robotics bench, or by fishing in the Matrixtank, where a third of the catches are parts.

Botfish can live in any tank. A plain one is quieter to work in than the Matrixtank's rain.

## Wires are names

There are no cables. A **channel** is a name you make up (`a`, `clk`, `carry in`), and every fish that mentions the same name is on the same wire.

- A fish **listens** to channels. Its input is **on** if *any* of them is on. Its **eye** shows it: dim red off, bright red on.
- A fish **drives** one channel. Its output goes there. Its **antenna tip** shows it.
- Several fish driving one channel: it is on if any of them is.

A bare botfish copies its input to its output. Install an **Inverter Coil** and it flips it: a **NOT**. Listening to two channels with a coil is a **NOR**, and NOR builds everything.

## Your first circuit: a blinker

One coiled fish that listens to the channel it drives can never agree with itself, so it blinks. That is a clock.

**1. Install a part.** `/consume inverter coil` asks which botfish gets it ("Inverter Coil to the botfishes"). Pick one, `Enter`.

![The install picker](images/install-picker.png)

**2. Wire it.** `/program "Osc"` opens the **wiring panel**. Type `ring` on *listens*, `↓`, type `ring` on *drives*, `Enter` to save. (`Esc` throws your changes away.)

![The wiring panel: Osc listens to ring and drives ring](images/wiring-panel.png)

**3. Watch it.** `/nets` floats each fish's channel above it. Here **Osc** blinks, and a second, bare fish **Lamp** that listens to `ring` follows it one step later. The Delay Spools on Osc slow the blink down so you can see it.

![Osc blinks; Lamp follows](images/ring-oscillator.gif)

## Time comes in stages

The fabric moves in **stages**, and every fish takes **exactly one stage** to answer: it reads what its channels were last stage and writes for the next. So a loop never freezes the game; it oscillates. Botfish think once a frame: `/fps` and **coffee** make them think faster; `/clock <n>` gives them more stages a frame.

A wired fish **stops chasing food and doing zoomies**. It is working.

## Seeing the circuit

`/circuit` lists every wired fish in the tank in the order the signal flows: whether its output is on (`●`/`○`), its parts, what it listens to and what it drives. `Enter` on a row opens its wiring panel.

![/circuit](images/circuit-table.png)

`Tab` draws it as a **schematic**: each fish a box, each channel a wire, loops drawn back underneath.

![The schematic: Osc feeds itself and Lamp](images/circuit-schematic.png)

## Arranging fish

Wired fish still swim. `/freeze "<fish>"` parks one, `/nudge "<fish>" <dx> <dy>` moves a parked one, `/flip "<fish>"` turns it round, `/unfreeze` lets it go.

## Gates, by the recipe

| Gate | Fish | Wiring |
|---|---|---|
| Buffer (copy) | 1 | listens `a`, drives `y` |
| NOT | 1 + coil | listens `a`, drives `y` |
| OR | 1 | listens `a, b`, drives `y` |
| NOR | 1 + coil | listens `a, b`, drives `y` |
| AND | 3 + 3 coils | `na` = NOT `a`, `nb` = NOT `b`, `y` = NOR(`na`, `nb`) |
| Clock | 1 + coil | listens and drives `clk`. Add Delay Spools to slow it |

**A memory cell (SR latch), two coiled fish:** `Q` listens `r, qn` and drives `q`; `Qn` listens `s, q` and drives `qn`. Turn `s` on for a moment and `q` stays on after; turn `r` on and it goes off. That is where logic becomes memory.

> **A cold board lies for one stage.** Every channel starts off, so on the very first stage every coil answers "on". Do not build anything that a one-stage lie can latch for good.

## Radiation

In a Radioactivetank a **wired** fish is never mutated: it is **corrupted**. A wire may be retuned to some other channel in the tank, or a part shaken loose into your inventory. Its script is never touched.

## Next

- [[Parts]]: what each part does.
- [[Scripts and Automation]]: fish that type commands, sense the tank and fish for you.
- [[Blueprints and Chips]]: copy a circuit, or press it into one fish.
- [[Building a Calculator]]: the whole thing, one step at a time.
