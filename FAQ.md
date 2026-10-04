## Fishing

**I keep losing fish.** You are probably reeling while the control is red. Let go of `↓` the moment it turns red, steer it back with `←`/`→`, and reel again when it is green. Steer *before* the fish reaches the red. See [[Fishing]].

**The fish never bites / the cast ends at once.** You pressed `↓` before the bite. Wait for the rod tip to dip, then press it once.

**I can't reel and steer at the same time on my Mac.** macOS Terminal only reports the last key held. Reel between steers, or use a terminal that reports key releases: Ghostty, kitty, WezTerm, Alacritty or iTerm2.

**Fishing gives me no fish.** Every one of your tanks is full. Sell a fish or a tank, or buy a tank.

## The game

**Do I have to keep it open?** No, but it only lives while it is open: fishes grow, Cashfish pay and botfish think only while the game runs. It saves itself constantly.

**Where is my save?** `~/.local/share/fishtank/` on Linux, `~/Library/Application Support/fishtank/` on macOS, `%APPDATA%\fishtank\` on Windows. `/export "file.ron"` writes a copy you can carry to another computer, and `/import "file.ron"` brings it back.

**How do I update?** Run `fishtanks update` in a terminal. The game tells you when a new version is out. Your save carries over.

**It says it is "already swimming in another window".** Another copy of the game is open. Close it first.

**A fish disappeared.** A UFO may have taken it (Desertank, at night), an octopus may have walked to another tank, or a phantom may have drifted off. Check `/fishtanks`. If it died, it is in the graveyard, and it can come back. See [[Life and Death]].

**What is `/cheat`?** A box that takes codes. Finding them is your business.

## Botfish

**My botfish won't stop swimming around.** `/freeze "<name>"` parks it.

**My script stops halfway.** A line failed: something could not be bought, a fish was not there, or a `{selector}` matched nothing. The script stops on purpose so a farm never acts on the wrong fish.

**My circuit went wrong in the Radioactivetank.** Radiation retunes the wires of wired fish and shakes parts loose. Check the panel and your inventory. Etched chips are sealed against it.

## Bugs

Report them on [GitHub](https://github.com/daniel-retamal/fishtanks/issues).
