
A client-side Fabric mod for Hypixel SkyBlock (Minecraft 26.2) that finds your next Magical Power upgrades: Auction House buys, crafts and recombobulations.

## Disclaimer

**Use MpFinder at your own risk.** It is not approved by or affiliated with Hypixel or Mojang. By using it, you accept that you are responsible for following Hypixel’s rules. Numpyss is not responsible for any bans, mutes, lost items or coins, or other penalties or damage resulting from using this mod or any modified version of it.

Read Hypixel’s [Allowed Modifications](https://support.hypixel.net/hc/en-us/articles/6472550754962/) page before using it.

## Install

1. Install Fabric Loader for Minecraft 26.2.
2. Put Fabric API, [owo-lib](https://modrinth.com/mod/owo-lib) 0.13.1+26.2 and the MpFinder jar in your `mods` folder.

## Quick start

1. Set your slayer levels, for example `/talis slayer zombie 7`.
2. Run `/talis scan`, then open every page of your accessory bag and your Abiphone. Keep each page open for about a second, until you see **All pages read!**
3. Run `/talis` and wait for the search.
4. Click the button on a result to open it, then buy or craft it yourself.

Run `/talis scan` again after you buy, craft or recombobulate something.

## Commands

| Command | What it does |
| --- | --- |
| `/talis` | Search and open the MpFinder screen |
| `/talis scan` | Scan your accessory bag |
| `/talis sort cheapest` | Lowest cost per MP first (default) |
| `/talis sort highest` | Most MP per upgrade first |
| `/talis slayer` | Open the slayer level screen |
| `/talis contacts <count>` | Set your Abiphone contacts, for Abicase Magical Power |
| `/talis slayer <type> <level>` | Set a level: zombie, spider, wolf, enderman, blaze (0–9) or vampire (0–5) |
| `/talis reset` | Clear your saved bag |
| `/talis debug` | Show the last menu the mod saw, for bug reports |

## Data sources

Hypixel’s public API and the NotEnoughUpdates item repository.

## License

MIT. See [LICENSE](LICENSE).
