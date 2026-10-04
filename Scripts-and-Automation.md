A botfish can **type commands**. Give it a trigger and up to eight script lines in its wiring panel, and it runs them, one after another, as if you had typed them.

## Triggers

| Trigger | Runs the script when |
|---|---|
| a phrase, e.g. `feed them` | someone says exactly that. Anything you type that is not a command is heard in **every** tank; `/say` and a cow's `/cowsay` only in their own tank |
| `/run <name>` (the default) | another script says `/run <name>` |
| a **Command Module**'s `fire` pin | its channel turns on. This is how circuits act on the world |

A script runs **one line every 30 frames**; coffee makes it quicker. While it runs, the fish's antenna blinks blue.

## What a script may do

`/feed`, `/buy`, `/sell`, `/move`, `/say`, `/cowsay`, `/freeze`, `/unfreeze`, `/nudge`, `/flip`, `/print`, `/etch`, `/names`, `/nets`, `/stats`, `/fps`, `/clock`.

Windows (the shop, `/circuit`, the panel) never open from a script. **A line that fails stops the script**: a `/buy` you cannot afford, a `/sell` of a fish that is not there.

A `/say` from a fish shows a bubble over it, and other botfish in the tank hear it. Fish can talk to each other.

## Selectors

A script line can name a fish by what it is instead of who it is, in braces:

```
/sell fish {richest mutantfish}
/move {heaviest} "Market"
/sell fish {cheapest}
```

`heaviest`, `lightest`, `richest`, `cheapest`, each optionally followed by a species. If nothing matches, the line fails and the script stops, so a farm never sells the wrong fish.

## A circuit that acts

The smallest useful machine: a clock that feeds the tank.

| Fish | Parts | Wiring |
|---|---|---|
| `Clk` | Inverter Coil | listens `clk`, drives `clk` |
| `Feeder` | Command Module | `fire` ◂ `clk`, script line 1: `/feed` |

Every time `clk` turns on, `Feeder` feeds the tank. Slow the clock with Delay Spools on `Clk`, or it feeds very often.

## A farm, on paper

The **Reaper** sells the best mutant in a Radioactivetank whenever it is worth enough, and only while enough stay to breed:

| Fish | Parts | Does |
|---|---|---|
| `clk` | Inverter Coil, 20 Delay Spools | a slow clock |
| `assay` | Assay Scale, `target` = `richest mutantfish`, threshold 1500 | `over` ▸ `ripe` |
| `count` | Shoal Counter, `target` = `mutantfish`, threshold 6 | `over` ▸ `spare` |
| AND gate | 4 coiled fish | `harvest` = `clk` AND `ripe` AND `spare` |
| `reaper` | Command Module, `fire` ◂ `harvest` | `/sell fish {richest mutantfish}` |

Farms are not a feature of the game. They are sensors, gates and a command line, and you build them.

## Fishing by machine

An **Angler Rig** fishes on its own when its `cast` pin turns on: 30 to 60 seconds a cast, one bait each, and it never fails. Wire a slow clock to `cast` and it fishes for ever, or until the bait runs out; wire `bait_low` to a Command Module whose script says `/buy bait 5` and it never runs out. About a third of what a good human angler earns, while you are away. See [[Parts]].

## Console mode

Install a **Reflex Arc**, then `/console "<fish>"`: your keyboard belongs to the fish until `Esc`. The command bar becomes a row of the keys it listens for, lit while you hold them. Wire a key's line to a Command Module and a key press runs a script; wire the arrow keys into a circuit and you have a game controller.
