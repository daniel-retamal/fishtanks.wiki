`/casino` opens the lobby. **Tollomind** runs the house: a Tollo in a gold bow tie, with yellow eyes. Six tables, one rule above them all: **the house always wins** (in cash), except at the Claw, where a steady hand can come out ahead. Every paytable says how the odds stand.

![The lobby](images/casino-lobby.png)

`/casino blackjack` (or `spins`, `pufferfish`, `bubbleup`, `derby`, `claw`) sits you straight at a table. A grey table is one you cannot sit at right now: you are short of cash.

The lobby keeps four numbers: **Tonight** (what you are up or down since you opened the game, counting a lost fish at its worth), your **Best win**, how far you are from the **Next coffee**, and **The Pot**.

## The same keys at every table

| Key | What it does |
|---|---|
| `←`/`→` | Change the stake: $1, $2, $5, $10, $20, $50, $100… |
| `A` | All in |
| `Tab` | Put a fish on the line instead of cash (see below) |
| `Enter` | The table's action: deal, stand, puff, cash out, blow, race, pay |
| `↓` | Hit at blackjack, pull the lever at Spins |
| `D` | Double or nothing, after a win |
| `P` | The paytable (Spins, Bubble Up, the Claw) |
| `Esc` | Back. In the middle of a round it asks first, because leaving loses the round |

The colours are the fishing reel's: **green** is yours, **yellow** is on the line, **red** is lost, **gold** is stupid money.

## Blackjack

![Blackjack, a seahorse on the line](images/casino-blackjack.gif)

Beat Tollomind to 21. Blackjack pays 3 to 2, Tollomind checks for blackjack first and stands on soft 17. `↓` hits, `Enter` stands, `D` doubles your stake for exactly one more card, `S` splits a pair (once). Pays back **99.5%**: the fairest table in the house.

## Spins

![Spins](images/casino-spins.gif)

Three reels, one line across the middle. `↓` pulls the lever.

| Line | Pays |
|---|---|
| 3 Cash | ×100 |
| 3 Coffee | ×40 |
| 3 Anchoveta | ×25 |
| 3 Pufferfish | ×20 |
| 3 Merluza | ×10 |
| 3 Bubbles | ×5 |
| Any three fish (a shoal) | ×3 |
| 2 Anchoveta | ×2 |
| 1 Anchoveta | your stake back |

When the last reel slows down and the frame flashes yellow, two pearls (or two dear symbols) are already showing, and the last reel crawls into place symbol by symbol. The odds have not changed; your heart rate has. A win card always waits a moment, so you see what won before it opens.

### The Pearl Dive

![The Pearl Dive](images/casino-pearl-dive.gif)

**Three Golden Pearls anywhere in the window** (about one spin in 300) start the Pearl Dive. The pearls glow, the board clears, and they open one by one. Every pearl holds a value from ×1 to ×50 and stays put. The grid respins three times (the lamps under it count them down); every new pearl resets the count to three. When the lamps go out, the dive pays the sum of every pearl. **Fill all nine cells and you win The Pot as well.**

Spins pays back **90%**, and 1% of every spin's stake goes into The Pot, which keeps growing until somebody fills a grid.

## Pufferfish

![Pufferfish](images/casino-pufferfish.gif)

`Enter` and the pufferfish puffs: the multiple doubles every 7 seconds and climbs without end. `Enter` again cashes out. If it pops first, the stake is gone. `↑`/`↓` set an automatic cash out from ×1.5 to ×1,000, for the faint-hearted. Spikes come out at ×2.5, it turns gold at ×100. The last few pops are listed under it. Pays back **97%** at any target.

## Bubble Up

![Bubble Up on the Stupid board](images/casino-bubble-up.gif)

Plinko, upside down: `Enter` blows a bubble from the bottom, it bounces up through the pegs and lands in a shell. Blow as many as you like; up to twelve rise at once. `↑`/`↓` pick the board:

| Risk | Rows | Edge shells |
|---|---|---|
| Low | 10 | ×8.9 |
| High | 10 | ×70 |
| Stupid | 16 | ×1,000 |

Every board pays back about **97%**. An ordinary bubble offers no double or nothing (you are meant to blow lots of them). A bubble that lands ×10 or more opens a win card, which does.

![A Stupid win](images/casino-stupid-win.gif)

## Derby

![The Derby](images/casino-derby.gif)

Five wild fish race. `↑`/`↓` pick the one you back, `Enter` starts the race. The odds are written beside each lane and fixed before the start; fish break into **zoomies** whenever they please. Pays back **92%**.

## Claw

![The Claw](images/casino-claw.gif)

Claw your favorite Toyfish. **A go costs $50**, the same for everyone: no stake, no fish, no double or nothing. `Enter` pays, `←`/`→` move the claw (it swings a little when you stop: let it settle), `↓` drops it. The claw closes on the first thing it touches and carries it to the prize chute, if it holds on.

- How well it holds depends on how heavy the prize is (the dots beside its name, `●○○○` light to `●●●●` heavy) and on where you grab it. The middle grips best. `P` lists everything in the glass with its size and its best grip, from 60% down to 7%.
- The glass holds **Toyfish** and **capsules**. A capsule holds a part for your toys. See [[Toyfish]].
- Win something and someone drops a new prize in. Leave the casino and the glass is different next time.
- A Toyfish is named on the spot, like a catch, and needs a tank with room. While every tank is full the toys in the glass turn grey and the claw slips past them.
- Everything the Claw gives sells for at least $50, so a good hand can make money here.

## A fish on the line

At Blackjack, Spins, Pufferfish, Bubble Up and the Derby, `Tab` picks a fish to stake instead of cash. **A fish plays for 125% of its worth**, because it is betting its life. It plays exactly like that much cash: it doubles down, it splits, it races, it puffs.

- **Win or tie and it swims home**, with its winnings in cash.
- **Lose and Tollomind eats it.** Whatever the round still paid comes back in cash.
- Walking away mid-round (quitting the game included) loses the round.

A dead fish goes where every dead fish goes. See [[Life and Death]].

## Double or nothing

![Double or nothing](images/casino-double.gif)

After a win, `D` flips a Goldfish. Call `←` or `→`: if it lands facing your side, **everything on the line doubles**. The cash doubles, and **every fish on the line is copied**: win with Adam and you go home with Adam and Adam II. Call wrong, or watch it land belly up (one time in twenty), and Tollomind swims in from the side you did not call and eats the Goldfish: the cash is gone and the fish die. Flip as long as you dare: the ladder has no top. Double or nothing is only offered while your tanks have room for the copies.

## Stupid money

- **Win cards** open at ×10: Big Win, Huge Win (×50), Stupid Win (×250), Absolutely Stupid Win (×1,000) and Jackpot (The Pot).
- **Nothing has a ceiling.** Past a million, a multiple is written like ×1.2e7; past a sextillion dollars, so is money.
- **Comps:** Tollomind hands you a Coffee for every $5,000 you wager.
- Stakes and winnings each get their own line in `/ledger`. See [[The Shop]].
- **A Marked Card** from [[the dungeon|Dungeon crawling]] plays itself: the first round you lose while you hold one never happened. Your stake comes back, a staked fish swims home, and the card is spent.
