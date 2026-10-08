**English** | [简体中文](新增与移除配方)

# Recipe creation and removal

| Creation editor | Input layout |
| --- | --- |
| Crafting table | 3×3 shaped or shapeless ingredients |
| Furnace, blast furnace, smoker | One processing ingredient |
| Smithing table | Template, base, and addition |
| Stonecutter | One cutting ingredient |

- Choose ingredients from items or item tags, and set the output stack and count.
- Input item data can be ignored, matched as required values, or matched exactly; the version-specific behavior is explained below. Output item-data retention is a separate setting.
- Search by name, ID, `@modid`, or `#tag`; inventory and equipment views help select existing stacks.
- Browse saved additions in the preview, reopen a recipe for editing, or mark it for deletion.
- Output stack counts appear at the bottom-right of each preview slot in white with a dark shadow.
- Vanilla workstation screens and embedded JEI layouts retain their own backgrounds and item positions. The custom recipe browser uses KineticCore's checkerboard item slots; removal previews use native slot textures.
- Unresolved items appear as barrier placeholders. Replace invalid slots before saving.

**Slot controls and data modes:** with an empty carried stack, left-click an empty slot to select an item; input selectors also accept item tags. Shift+left-click an occupied editable slot to edit NBT on Forge or components on NeoForge. Right-click a concrete input to cycle `0` (ignore data), `1` (weak), and `2` (exact); tag ingredients do not cycle these modes. Right-click the output to toggle data retention where supported; smithing does not offer this toggle.

On Forge, weak mode matches the required NBT subset and exact mode matches the whole NBT compound. On NeoForge, weak mode checks each configured component value, including a required absence for a removed component; exact mode compares the item's effective components. Component values are compared as complete values, so a `minecraft:custom_data` compound is not recursively treated as a Forge NBT subset.

Recipe bundle stacks use `nbt` on Forge and `components` on NeoForge. The output flag is `output_use_nbt` on Forge or `output_use_components` on NeoForge; each `inputs` entry uses the same numeric `mode` field on both versions. In editor/network code, the input-mode list is `inputNbtModes` on Forge or `inputComponentModes` on NeoForge, and the output flag is `outputUseNbt` or `outputUseComponents`. These editor names are not extra recipe-bundle JSON keys.

The removal manager shows each original datapack recipe's ID, status, and matching rules. Select an output to inspect its individual acquisition paths. Choose a mod, output, item tag, or recipe type to preview a broader rule: the impact list groups all matching original recipes by output and starts fully selected. An output checkbox controls only the recipe IDs currently listed under that output; expand the group to change one recipe. Searching the list does not change hidden selections. Right-clicking an item and choosing a recipe type opens the same impact list for that type across **all** outputs.

| Confirmation | Saved rule | Effect on future original recipes |
| --- | --- | --- |
| **Remove selected recipes only** | One exact ID rule for each selected recipe | New IDs are unaffected |
| **Keep removing within this range** | One persistent range rule; unchecked current recipe IDs become exclusions on that rule | New matching IDs are removed, even for an unchecked output |

When editing an existing range rule, **Remove selected recipes only** replaces that range rule with exact ID rules for the checked recipes. Other range rules remain in place and may still remove an unchecked recipe.

An exclusion belongs to one rule and one original recipe ID. If several rules remove the same recipe, restoring that recipe excludes its ID from every matching range rule and clears its exact ID rule. Other recipes under those range rules remain removed. A missing excluded ID is retained so the exclusion works again if its datapack returns. External recipe-viewer entries without a server-confirmed original ID are preview-only; loot and trade acquisition categories do not enter the recipe list. JEI can still open external recipe details when available.

Removal rules run against the original datapack recipe pool **before** KubeJS and CraftTweaker recipe scripts write recipes. Recipes added later by either optional script mod, including recipes that reuse a removed original ID, and recipes made in Content Studio's own editor are protected from these rules. Rule status describes the original recipe; a later recipe with the same ID may still be craftable. This behavior needs no KubeJS or CraftTweaker installation or ID naming convention.

**Save timing:** recipe additions and edits are written to the bundle first. Closing the complete recipe-editing session requests a server datapack reload to apply pending changes. The removal screen submits the complete draft with **Save and apply**; wait for the server's applied result before treating the draft as saved or testing crafting. If validation or writing fails, the draft remains available to correct and retry. If writing succeeds but reload fails, the rules are on disk but have not yet been applied.
