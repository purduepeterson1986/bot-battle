# Bot Battle

A robot survival simulation that runs in any web browser, with a mouse or a touch screen. Four kinds of bot compete for tokens until only one kind is left. You can add a bot of your own, set the mix of styles it acts out, and watch how it does.

**Play it here:** https://purduepeterson1986.github.io/bot-battle/

## The four types

- **Nice** (blue): shares vaults and trusts others, until it is betrayed.
- **Bad** (red): raids other bots for their tokens.
- **Cunning** (yellow): looks cooperative, then betrays its partner at a vault.
- **Loner** (green): farms small nodes alone and keeps away from everyone.

## How it works

- Every bot pays a small upkeep each moment and dies when its tokens run out.
- Small nodes pay one bot. Vaults need two bots to open and pay them both, unless one of them is Cunning.
- Nice, Bad and Cunning bots that are low on tokens can **pair** with one of their own kind and share the load, and **unpair** once they have recovered.
- Bots remember who has betrayed or robbed them (and who saw it), and Nice bots avoid them.
- Once only ten bots are left, the food slowly runs out, so every game ends.
- **Lightning** strikes now and then, reviving a dead bot. Each bot can be revived only once.
- **Team Standings** ranks the types by the average place of their best three bots.
- The game ends when only one type has living bots. Your bot counts as a side of its own. If the last bots of different sides run out on the same tick, it is a tie.

## Using it

- Pause, step, change the speed, or start a new random run. **Replay Same Start** reruns the same starting layout.
- Click a bot to see where it is heading (blue), who it is running from (red) and who is coming for it (orange).
- **Settings** has simple controls for your bot, the bot counts, food, cost of living and pairing, with separate presets for your bot and for the game. An **Advanced** section holds every raw number. **Batch Test** runs many games and reports who tends to win.

It is one file, `index.html`, with no libraries and nothing to install.
