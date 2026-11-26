**English** | [简体中文](实体方块与容器战利品)

# Entity, block, and container loot

Open the appropriate loot editor and select an entity, block, or container loot table. Changes affect subsequent loot generation for that table.

- Inspect and edit pools and entries, including item stacks and generated item data (Forge NBT or NeoForge components).
- Adjust pool roll ranges and luck-based bonus rolls.
- Edit entry weights, counts, chances, and supported drop conditions; entity-specific controls apply to entity death loot.
- Apply an entry or pool edit to the working table, then use **Save** on the main editor to persist it.
- Restore a table to its underlying resource definition by clearing the Content Studio override.

Container tools also provide global additions, global removal rules, and a table exclusion list. Forge removal rules match an item ID, the same item with any NBT, a required NBT subset, or exact NBT. Excluded tables receive neither global additions nor global removals.

On Forge, item loot functions use `minecraft:set_nbt`; global removal rules store `nbt` and use `item`, `nbt_present`, `nbt_fuzzy`, or `nbt_exact`. On NeoForge, item editing writes native `minecraft:set_components` with codec-encoded component data. Global removal rules store the component expression in `components` and use `item`, `components_present`, `components_fuzzy`, or `components_exact`.

NeoForge global removal compares explicit component patches, ignoring item counts and implicit item defaults: `item` checks the ID; `components_present` requires a nonempty patch; `components_fuzzy` requires every configured patch entry (an empty requirement instead requires a nonempty patch); `components_exact` requires the same complete patch. Component-removal entries are part of the patch comparison. Rebuild old `nbt`/`nbt_*` rules with component data and these native mode names; they are not converted automatically.

The server validates saved table data and updates the affected runtime loot tables. These changes do not replace items already generated inside an opened chest.

At runtime, an entry for a missing item or `minecraft:air` yields no item when selected. Its weight and conditions still count. If a whole override cannot be parsed, that table yields no loot. A valid entry that explicitly lists `minecraft:barrier` can still drop it. The server applies this cleanup to an in-memory copy and leaves the saved JSON intact.
