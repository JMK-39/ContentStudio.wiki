**English** | [简体中文](文件位置与生效方式)

# Files and application behavior

Paths are relative to the game/server instance running the editor's server side.

| File | Contents and application |
| --- | --- |
| `config/kineticcore/datapack/data/contentstudio/recipe/minecraft.json` | Built-in recipe additions and removal rules, plus native overrides for Vanilla recipe types |
| `config/kineticcore/datapack/data/contentstudio/recipe/<modid>.json` | Native overrides grouped by the registered runtime recipe type's owning mod, such as `create.json` or `tacz.json` |
| `config/kineticcore/contentstudio/loot_overrides.json` | Table overrides, global container rules, and exclusions; editor saves update runtime tables |
| `config/kineticcore/contentstudio/villager.toml` | Trade rules, follow items, and villager settings; trade editor saves apply live |
| `config/kineticcore/contentstudio/item_tooltips.json` | Native tooltip rules; server synchronizes them to clients |

These paths belong to the instance, rather than separate editor files in each world. Include the relevant files when distributing a pack, and retain a copy before replacing a set of rules.

Version 26.11.24 requires matching KineticCore 26.11.24 or newer. Old flat `loot_overrides.json` and `villager.toml` move into `kineticcore/contentstudio/`; `contentstudio_tooltips.json` becomes `item_tooltips.json` there. Migration runs before loading, preserves existing destinations, and leaves conflicting old files in place.

The shared `kineticcore/datapack` tree and data-pack resource paths do not move. Existing recipe bundles and override files remain readable and are preserved. New saves use the grouped files above; native edits are in each file's `overrides` field. Existing recipe IDs remain unchanged, and TACZ Workshop recipe files are not automatically converted.

Saving keeps the current editor open. Supported native recipe types update the server's running recipe manager directly; other changes wait for one reload when the complete recipe UI closes. Closing also synchronizes recipes to clients. See [Recipes](Recipes) for the full save flow.
