# Siege of Arrakeen OpenRA D2K TD map

A single-player **Tower Defense** map for the **Dune 2000** mod of [OpenRA](https://www.openra.net/).
Hold the Residency as House Atreides while waves of Harkonnen troops, with Sardaukar hidden among them, push through the ruins of Arrakeen.

> **Status:** Work in progress. See the [Roadmap](#roadmap).

<!-- Add a screenshot once the map is playable:
![Screenshot](docs/screenshot.png)
-->

## Overview

| | |
|---|---|
| **Mode** | Single-player, survival |
| **Player** | House Atreides (defender) |
| **Enemy** | Scripted Harkonnen bot (Sardaukar in later waves) |
| **Objective** | Survive 10 waves and keep the Residency alive |
| **Defeat** | The Residency (Construction Yard) is destroyed |
| **Engine / mod** | OpenRA, Dune 2000 (`d2k`) |

The setting is inspired by the attack on Arrakeen in *Dune*. The map is a "what if" scenario in which the defenders hold.

## How it plays

- The shield wall at the north is impassable, so every attack comes from the south, along a winding road through the ruined city.
- The city shield has failed. You start with only a few turrets, some of them damaged, and a short window to build before the first wave.
- Your build options are limited to defensive structures. There is no spice harvesting. Income comes from kills and wave rewards.
- Enemies follow scripted attack-move routes from the landing field toward the Residency, engaging anything in their way.

### Waves

| Waves | Enemy composition |
|---|---|
| 1-3 | Light infantry, trikes |
| 4-6 | Quads, combat tanks |
| 7-9 | Sardaukar join the assault |
| 10 | Siege tanks, devastators |

*Composition is a design target and may change during balancing.*

## Installation

**Requirements:** [OpenRA](https://www.openra.net/download/) with the Dune 2000 mod and its game content installed (OpenRA's content installer can download this).

1. Download `siege-of-arrakeen.oramap` from the [Releases](../../releases) page.
2. Copy it into your OpenRA user maps folder for the Dune 2000 mod:

   | OS | Path |
   |---|---|
   | Windows | `%APPDATA%\OpenRA\maps\d2k\` |
   | macOS | `~/Library/Application Support/OpenRA/maps/d2k/` |
   | Linux | `~/.config/openra/maps/d2k/` |

3. Launch OpenRA, choose **Dune 2000**, then start a **Skirmish** game and select *Siege of Arrakeen*.

## Repository structure

```
siege-of-arrakeen/
├── map/            # Unpacked map files (map.yaml, rules.yaml, map.bin, scripts)
│   ├── map.yaml
│   ├── rules.yaml  # Rule overrides: build restrictions, costs, stats
│   ├── map.bin
│   └── tower-defense.lua   # Wave and objective logic
├── docs/           # Design notes and screenshots
└── README.md
```

An `.oramap` file is a zip archive of the contents of `map/`. Adjust the layout above to match the repository as it evolves.

## Development

1. Install OpenRA from source or a release that includes the Dune 2000 mod.
2. Edit the terrain with the in-game **Map Editor**, and edit `rules.yaml` and the Lua script in any text editor.
3. Zip the contents of `map/` and rename the archive to `.oramap`, or save from the editor, then place it in the maps folder above.
4. Launch the game and check `lua.log` in the OpenRA support directory for script errors.

## Roadmap

- [ ] Terrain layout and waypoints
- [ ] Rule overrides (build restrictions, economy)
- [ ] Wave spawner and attack routes
- [ ] Win and lose conditions, mission text
- [ ] Balancing pass across all 10 waves
- [ ] Screenshots and first release

## Contributing

Issues and pull requests are welcome, especially for balancing feedback and bug reports. Please include the OpenRA version and wave number when reporting a problem.

## License

Choose a license for your own work before publishing, for example [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) for the map and [GPL-3.0](https://www.gnu.org/licenses/gpl-3.0.html) for scripts. Add it as a `LICENSE` file and update this section.

## Credits and disclaimer

- Built on [OpenRA](https://www.openra.net/), an open-source project licensed under GPL-3.0.
- *Dune* is the creation of Frank Herbert. *Dune 2000* is a game by Westwood Studios, published by Electronic Arts.
- This is an unofficial fan project, not affiliated with or endorsed by the rights holders. It contains no original game assets: players must install the game content separately.
