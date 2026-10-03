**English** | [简体中文](文件位置与生效方式)

# Files and application behavior

Paths are relative to the game/server instance running the editor's server side.

| File | Contents and application |
| --- | --- |
| `config/kineticcore/datapack/data/contentstudio/recipe/recipe_bundle.json` | Added recipes and removal rules; applied through the recipe reload flow |
| `config/kineticcore/loot_overrides.json` | Table overrides, global container rules, and exclusions; editor saves update runtime tables |
| `config/kineticcore/villager.toml` | Trade rules, follow items, and villager settings; trade editor saves apply live |
| `config/kineticcore/contentstudio_tooltips.json` | Native tooltip rules; server synchronizes them to clients |

These paths belong to the instance, rather than separate editor files in each world. Include the relevant files when distributing a pack, and retain a copy before replacing a set of rules.
