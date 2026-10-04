Parts are installed in a botfish to change what it computes, or to let it sense and act on the world. Buy them at the **Robotics bench** (Shop → Buy → Robotics, once you own a Matrixtank) or fish them up in the Matrixtank. Install one with `/consume <part>` and pick the fish.

A part's **pins** appear in the fish's wiring panel. You wire a pin to a channel the same way you wire *listens* and *drives*: type the channel's name. `◂` is a pin the part reads, `▸` a pin it writes. A pin wider than one bit is a number spread over several channels: wire `count` to `n` and it drives `n0`, `n1` … `n7`, lowest bit first.

| Tier | Price |
|---|---|
| Fabric | $496 |
| Senses, Hands | $1,400 |
| Peripherals | $7,700 |

## Fabric

| Part | Pins | Does |
|---|---|---|
| **Inverter Coil** | - | Flips the fish's output: the NOT that makes NOR |
| **Delay Spool** | - | Delays the output by one stage. Stacks: install several for a longer delay |

> **Inverter Coil.** *The wound against itself. Everything it is told, it denies. Not. Will invert the fish's output.*

## Senses

Each sense reads the tank. Most have a **threshold** you set in the wiring panel and an `over`/`under` flag against it.

| Part | Pins | Does |
|---|---|---|
| **Shoal Counter** | ▸ `count` (8), `full`, `empty`, `over`, `under` | Counts the fish in the tank, or only one species (`target`) |
| **Tidal Clock** | ▸ `time` (8), `night`, `dawn` | The hour of the game's 24-minute day; `dawn` pulses once a day |
| **Assay Scale** | ▸ `weight` (16), `value` (16), `over`, `under`, `full` | Weighs one fish, picked by `target`: a name, or `heaviest`, `lightest`, `richest`, `cheapest`, optionally with a species (`richest mutantfish`). `full` is its Fed gauge |
| **Ledger Nerve** | ▸ `cash` (16), `tank_value` (16), `over`, `broke` | Your money, and what this tank's fish are worth |
| **Geiger Coil** | ▸ `rads` (8), `hot`, `mutated` | How fast the tank is mutating; `mutated` pulses on every mutation |
| **Startle Nerve** | ▸ `death`, `birth`, `sale`, `catch`, `abduction` | Each pulses for one stage when it happens in this tank |

## Hands

| Part | Pins | Does |
|---|---|---|
| **Command Module** | ◂ `fire` | When `fire` turns on, the fish **runs its script**. See [[Scripts and Automation]] |
| **Angler Rig** | ◂ `cast`, ▸ `caught`, `bait_low` | When `cast` turns on, the fish **fishes**: it spends one bait, waits 30 to 60 seconds and **always** lands something from this tank's fish. `caught` pulses when it does; `bait_low` is on when bait runs short. With no room anywhere it waits, spending nothing |

> **Angler Rig.** *It fishes without hunger, the only honest way to fish. The line goes down. Something always comes up. Neither party consents. Automates the fishing.*

## Peripherals

| Part | Pins | Does |
|---|---|---|
| **Cochlea** | ▸ `char` (8), `ready`, `done`; ◂ `strobe` | An ear. It keeps the last line said in its tank (or typed by you) and hands it over **one character per rise of `strobe`**. `ready` while a line waits, `done` when it ends |
| **Glyph Panel** | ◂ `char` (8), `write`, `clear` | A little screen in a speech bubble. Each rise of `write` prints `char`; `clear` wipes it. Set its `width` and `height` |
| **Core Stack** | ◂ `addr` (8), `data_in` (8), `write`; ▸ `data_out` (8) | Memory: 256 bytes. `data_out` always shows the byte at `addr`; a rise of `write` stores `data_in` there |
| **Cathode Array** | ◂ `addr`, `bit`, `write`, `byte`, `write_byte` | Turns the fish's own body into a pixel screen |
| **Reflex Arc** | ▸ eight key lines | Live keys: `/console "<fish>"` hands your keyboard to the fish until `Esc`. Each key you hold turns its line on. Choose the keys in the panel |
| **Relay Mast** | ◂ `in`, ▸ `out` | Sends a channel to another tank (`tank`, `channel`) in the same stage |

> **Core Stack.** *Woven by hand in a room that no longer exists. Every bit is a ring you can hold. It remembers what you were, which is more than what you can do. Addressed memory.*

## Materials

| Item | Price | For |
|---|---|---|
| **Blank Wafer** | $50 | The body of a printed fish. See [[Blueprints and Chips]] |
| **Fabricator** | $400 | Spent on every print or etch |
| **Blank Circuit Blueprint** | $60 | Captures a tank's wiring |
