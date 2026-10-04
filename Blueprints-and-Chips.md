Once a circuit works, you can keep it, copy it, or press the whole thing into a single fish.

## Capture: the blueprint

Use a **Blank Circuit Blueprint** ($60) in a tank with wired fish and name it. It remembers every wired fish: its parts, its wiring, its script and where it swam. It forgets the fish themselves.

A blueprint works out its own **pins**: a channel the circuit only listens to is an **input**, a channel it only drives is an **output**. A channel it both drives and hears (a latch's `q`) counts as inside; mark it as an output with `X` in the Foundry if you want it outside.

## The Foundry

`/foundry` lists your blueprints. For each: its pins, its parts, what printing or etching it would cost, and a drawing of its circuit.

![The Foundry: a nine-fish Full Adder, inputs a, b, cin and outputs cout, sum](images/foundry.png)

| Key | |
|---|---|
| `P` | **Print** it |
| `E` | **Etch** it |
| `X` | Choose which inside channels are outputs |
| `Tab` | Scroll the drawing |

## Print: fresh botfish

Printing spends a **Fabricator**, one **Blank Wafer** per fish, and every part the circuit holds, and puts a working copy of the whole circuit in the tank you are in. Its inside channels are renamed for that copy, so two prints never cross wires; its inputs and outputs keep their names. `/print "<blueprint>"` does it from the command bar, or from a script.

Printed fish sell for nothing.

## Etch: a chip

Etching spends a Fabricator, two wafers per fish and the parts, and **presses the whole circuit into one fish you choose**. That fish's pins are now the blueprint's pins, wired to channels of the same names. Its insides are sealed: radiation cannot touch them. And it answers in **one stage**, like any fish, however many fish went into it.

That is what makes big machines possible. A nine-fish Full Adder becomes one fish; four of them chained carry to carry make a 4-bit adder of four fish instead of thirty-six.

`/etch "<blueprint>" "<fish>"`, or `E` in the Foundry.

## Materials

What you hold is spent first. **What you lack is bought at bench price**, but only while you are connected (own a Matrixtank).

## Selling

A Circuit Blueprint sells for $48: `/sell blueprint "<name>"`.

Next: [[Building a Calculator]].
