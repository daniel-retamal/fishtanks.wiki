## Feeding

![/feed: a portion of food falling](images/ui-feed.png)

`/feed` drops a portion of food: 30 pellets in a shower, or what is left in your bag. A pellet costs $1 and adds 50 g to the fish that eats it. Swimming fish chase falling food; floor walkers and crawlers graze what lands near them.

**Feeding always pays.** Every pellet that goes into a fish raises its worth by more than the dollar it cost: small fish return the most per cent, big fish the most dollars.

A fish that cannot earn anything more from food **does not eat**, so pellets go to the fish that pay. When the pellet a fish eats fills it, it **burps** and closes its eyes for a moment.

## Worth

A fish's worth is its **species**, its **size**, its **weight**, and any **Strawberry** it carries. Nothing else: not its age, not its mutations, not its name.

| Rarity | Bought for | Feeding returns (small fish → large) |
|---|---|---|
| Common | $126 | +100% → +25% of the food's cost |
| Rare | $341 | +282% → +70% |
| Legendary | never sold | +1,550% → +385% |

Every fish is born a **size**: S, M, L or XL. Bigger fish weigh more, eat more before they are full, and are worth more.

## The Fed gauge

`/index`, `/show`, the shop's Sell page and the Chocolate Milk picker show how fed each fish is:

| Reading | Meaning |
|---|---|
| `0%` to `99%` | Growing: food still raises its worth |
| `Full` | Food can add nothing more. `/show` tells you what it is worth now |
| `∞` | No limit: food keeps paying (the Mutantfish) |
| `-` | Worthless or unsellable: food does nothing for its price |

![/show tells you what a fish is worth now, and what it will be worth full](images/ui-show.png)

Full is information, not advice: a full Cashfish is usually worth keeping.

## Past full

Food stops at full. **Other things do not**:

- **Chocolate Milk** adds 5 kg to any fish, full or not, and grows it a segment.
- A **Candyfish** turns food it touches into candy (ten times the weight per pellet) and fattens fish it brushes against.
- **Strawberry Milk** adds +25% to a fish's price, every glass, without a ceiling.
- **Engulfment** adds the swallowed fish's weight. See [[Mutations]].

Mass gained past full is worth money on the same line as before.
