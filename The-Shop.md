`/shop` opens the counter. **White is for sale, grey is not, `>` is the cursor.** What you can use always sorts to the top, cheapest first; what you cannot afford sinks below it, and the cursor skips it.

![The shop counter](images/ui-shop.png)

## Buying

![The Buy page](images/ui-shop-buy.png)

| Page | What is on it | Price |
|---|---|---|
| **Coffee** | Faster reeling, livelier fishes, faster botfish. See [[Items]] | $30 |
| **Bait** | Rarer catches and no junk for five casts. See [[Items]] | $15 |
| **Food** | Pellets for `/feed` | $1 a pellet |
| **Fishes** | Every Common and every Rare, named on the spot | Common $126, Rare $341 |
| **Fishtank** | The tanks you can buy. See [[Tanks]] | $3,000 to $5,000 |
| **Robotics** | Botfish parts and Foundry stock. Only once you own a Matrixtank. See [[Parts]] | $50 to $7,700 |

Counted things (coffee, bait, food, parts) open a counter: `←`/`→` change the amount, `Enter` pays. Past 30 pellets, Food's counter jumps 30 at a time. A fish or a tank asks for a name first.

![The Fishes page, sorted by price](images/ui-shop-fishes.png)

**Legendary fishes are never sold.** They are caught in their own tank, bred, cloned, or wished for. See [[Fishes]].

## Selling

![The Sell page](images/ui-shop-sell.png)

The Sell page lists every fish, tank, blueprint and item you could sell, with its price, and for a fish how **Fed** it is (see [[Feeding and Worth]]). A sold fish dies, and its soul goes where its life sent it (see [[Life and Death]]).

From the command bar: `/sell fish "Eva"`, `/sell tank "Coral"`, `/sell blueprint "Latch"`, `/sell coffee 3`.

| Thing | Sells for |
|---|---|
| A fish | Its **worth**: species, size, weight, and any Strawberry. See [[Feeding and Worth]] |
| An item | 80% of its shop price, never more than a fed fish of its rarity ($101 Common, $282 Rare, $1,837 Legendary) |
| A bought tank | Half its price, once it is empty |
| A found tank | What a fed fish of its rarity is worth, once it is empty |
| Junk | $1 |
| A Circuit Blueprint | $48 |
| A printed botfish | Nothing |

**The house always wins:** a fish bought, fattened and resold never makes a profit. Fish you **caught** are where the money is.

## The ledger

![/ledger](images/ui-ledger.png)

`/ledger` is the income statement: every line money came in and went out on, for the last hour of play and since you opened the game, then the net and the net per minute. It starts fresh each time you open the game.
