## Keys

| Where | Keys |
|---|---|
| The command bar | Type. `Tab` completes, `↑`/`↓` walk history, `Enter` runs |
| Any window | Arrows move, `Enter` chooses, `Esc` (or `q`) closes or goes back |
| Fishing | `↓` hooks and reels, `←`/`→` steer. See [[Fishing]] |
| `/zen` | Any key brings everything back |
| Anywhere | `Ctrl+C` quits (the game is saved first) |

Names with spaces go in quotes: `/show "Mr Bubbles"`.

## Commands

### Every day

| Command | What it does |
|---|---|
| `/feed` | Drop a portion of food (30 pellets, or what is left) |
| `/fish` | Go fishing. See [[Fishing]] |
| `/shop` | Buy and sell. See [[The Shop]] |
| `/inventory` | What you carry. `Enter` on a row uses it |
| `/consume <item>` | Use an item: drink, install, grow a tank. Same as `Enter` in the inventory |
| `/buy <item> [n]` | Buy without the menu: `/buy coffee 3` |
| `/sell fish "<name>"` | Sell a fish. Also `/sell tank "<name>"`, `/sell blueprint "<name>"`, and stock: `/sell junk 5` |
| `/ledger` | Where your money came from and where it went |
| `/exit` | Leave. The game is saved |

### Looking

| Command | What it does |
|---|---|
| `/index ["<tank>"]` | Every fish in a tank: species, weight, worth, how fed |
| `/show "<name>"` | One fish up close |
| `/fishtanks` | Every tank you own. `Enter` on one goes there |
| `/switch "<tank>"` | Go to a tank |
| `/move "<fish>" "<tank>"` | Carry a fish to another tank |
| `/names` | Show or hide names |
| `/stats` | Show or hide the status bar |
| `/zen` | Only the water. Any key brings the rest back |
| `/fps <n>` | Frames per second. Botfish compute once a frame, so this also sets how fast they think |

![/index](images/ui-index.png)

![/show "Eva"](images/ui-show.png)

![/zen: only the water](images/ui-zen.png)

### Speaking

| Command | What it does |
|---|---|
| *anything without a `/`* | You say it. Botfish everywhere hear it |
| `/say "<text>"` | A speech bubble, heard only in this tank |
| `/cowsay "<text>"` | A cow says it (only where a cow lives) |

### Botfish

`/program`, `/circuit`, `/nets`, `/console`, `/freeze`, `/unfreeze`, `/nudge`, `/flip`, `/clock`, `/foundry`, `/print`, `/etch`: see [[Botfish]], [[Scripts and Automation]] and [[Blueprints and Chips]].

### Your save

| Command | What it does |
|---|---|
| `/export "<file>"` | Write your whole game to a file |
| `/import "<file>"` | Load a game from a file. The game it replaces is set aside, not lost |

### And

`/cheat` opens a box that takes a code. This wiki does not know any.

## The status bar

The bottom row shows the tank you are in, your cash, your food, and how full the tank is (`fishes: 3/50`), plus every buff running (`caffeinated I: 00:41`, `baiting II: 3 casts`). On a small screen it abbreviates instead of hiding anything.
