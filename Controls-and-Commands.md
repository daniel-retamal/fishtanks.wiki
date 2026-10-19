## Keys

| Where | Keys |
|---|---|
| The command bar | Type. `Tab` completes, `↑`/`↓` walk history, `Enter` runs |
| Any window | Arrows move, `Enter` chooses, `Esc` (or `q`) closes or goes back |
| Fishing | `↓` hooks and reels, `←`/`→` steer. See [[Fishing]] |
| The casino | `←`/`→` stake, `Tab` a fish, `Enter` plays, `D` double or nothing. See [[Casino]] |
| The dungeon | `←`/`→` route and target, `↑`/`↓` choose, `Enter` goes, `P` party, `I` items, `Esc` pauses. See [[Dungeon crawling]] |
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
| `/casino [table]` | Gamble cash, or a fish. See [[Casino]] |
| `/toybox` | Dress your Toyfish and look at your shelf. See [[Toyfish]] |
| `/dungeon` | Dive into the dungeon, or go back to the dive waiting below. See [[Dungeon crawling]] |
| `/exit` | Leave. The game is saved |

### Looking

| Command | What it does |
|---|---|
| `/index ["<tank>"]` | Every fish you own: species, weight, worth, how fed. Name a tank to see only its fishes. More below |
| `/show "<name>"` | One fish up close |
| `/fishtanks` | Every tank you own. `Enter` on one goes there |
| `/switch "<tank>"` | Go to a tank |
| `/move "<fish>" "<tank>"` | Carry a fish to another tank |
| `/names` | Show or hide names |
| `/stats` | Show or hide the status bar |
| `/zen` | Only the water. Any key brings the rest back |
| `/fps <n>` | Frames per second. Botfish compute once a frame, so this also sets how fast they think |

![/index](images/ui-index.png)

**Sorting and filtering the index.** Inside the table, `←`/`→` pick a column, `S` sorts by it (up, down, then off) and `F` filters it as you type (`Enter` keeps the filter, `Esc` takes it back); `C` clears everything. The line above the table is the command that asks the same question, so you can type it next time:

| You type | You get |
|---|---|
| `/index species:koi` | Every fish whose species has "koi" in it |
| `/index "Coral"` | Only the tank called Coral (the same as `fishtank:"Coral"`) |
| `/index sort:-worth` | The dearest fish first (`sort:worth` is the cheapest first) |
| `/index weight:>1kg fed:full` | Fish over a kilo that food can no longer fatten |

Any column works by its name in lowercase: `name`, `species`, `weight`, `worth`, `fed`, `fishtank` (or `tank`), `status`, and `grade` once a fish has been to [[the dungeon|Dungeon crawling]]. Quotes match a whole cell; `>`, `<`, `>=` and `<=` compare amounts.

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
