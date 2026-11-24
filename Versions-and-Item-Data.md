**English** | [简体中文](版本与物品数据语法)

# Versions and item-data syntax

The enabled nodes are **1.20.1-forge**, **1.21.1-neoforge**, and **26.1.2-neoforge**, using Java **17**, **21**, and **25** respectively. Install the JAR matching your Minecraft and loader, together with KineticCore **26.11.24+** for that node. Release names follow `contentstudio-<loader>-<minecraft>-<version>.jar`, for example `contentstudio-forge-1.20.1-26.11.24.jar`, `contentstudio-neoforge-1.21.1-26.11.24.jar`, and `contentstudio-neoforge-26.1.2-26.11.24.jar`.

- **Forge 1.20.1:** item data uses an NBT compound, such as `{Damage:3}` for an iron sword. A complete item expression is `minecraft:iron_sword{Damage:3}`; an item-data-only editor takes `{Damage:3}`. Empty data is `{}`.
- **NeoForge 1.21.1 and 26.1.2:** item data uses native component syntax, such as `[minecraft:damage=3]`. A complete item expression is `minecraft:iron_sword[minecraft:damage=3]`; a component-only editor takes `[minecraft:damage=3]`. Empty data is `[]`. Component removal syntax, such as `[!minecraft:custom_name]`, is preserved where the editor supports component patches. Other components must use the schema defined by the selected Minecraft version.

NeoForge does **not** convert old Forge item NBT into components. Recreate item data using native components when moving configurations between versions. The examples describe item data; the surrounding recipe, loot, or trade configuration format still follows the selected editor. Use the editor to save valid structures rather than renaming an old field alone.
