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

**Save timing:** saving writes the relevant grouped file and keeps the current editor open. Supported native recipe types update the server's running recipe manager immediately; built-in additions and changes that need a rebuild wait for one datapack reload when the complete recipe-editing session closes. Closing also synchronizes recipes to clients. Each Save no longer runs a full reload. The removal screen still submits its complete draft with **Save and apply**; wait for the server's applied result before testing removal rules. Validation or write failure retains the draft. A pending/reload-failed message means the saved file still needs its application step.

## Installed mods' native recipe fields

### Change a Create milling recipe’s output in its visual layout

Open a Create milling recipe and click its output slot. Keep the same item, change the quantity from one to three and save. Decoding the stored recipe override with the game’s recipe serializer verifies that its configured quantity is three.

![Opening a Create milling recipe, editing its output quantity from one to three and saving it in the visual editor](https://raw.githubusercontent.com/wiki/JMK-39/ContentStudio/media/bilingual-editors/ContentStudio/en.gif)

[Watch with English narration](https://raw.githubusercontent.com/wiki/JMK-39/ContentStudio/media/bilingual-editors/ContentStudio/en.mp4) · [Download English subtitles](https://raw.githubusercontent.com/wiki/JMK-39/ContentStudio/media/bilingual-editors/ContentStudio/en.srt)


The enlarged recipe hub pins **Vanilla** at the top and shows installed mods below it in a scrollable grid. Search by a mod's registered name or ID, then click **Search**. Vanilla opens the existing crafting, cooking, smithing and stonecutting editors with their native layouts. A mod opens its workstation/type icons; Create separates **Basic Processing** and **Sequenced Assembly** before showing individual workstations.

1. Search by recipe ID or serializer ID, such as `farmersdelight:cutting`. The list comes from the server's original datapack recipes and your saved native overrides; no hardcoded mod list or extra compatibility dependency is required.
2. Select a result icon to open its recipe. Left-click an editable slot to choose its item or tag; right-click for editing, material duplication and removal. **Recipe Parameters** shows root values such as time, energy and loop count. **Selected Slot Fields** and **Advanced Fields** expose full nested data.
3. Use **Add Field** for optional values omitted by the original recipe, such as `count`. Select Text, Number, Boolean, Object, Array or Null and enter the serializer's actual field name. Arrays can add their first member, duplicate an existing member with `+`, or remove a member with `−`. Removing a field asks for confirmation.
4. Leave **Save ID** unchanged to replace that recipe. Change it to an unused ID to add a copy. The editor refuses an existing target ID rather than replacing another recipe through the copy action.
5. Choose **Save**. The server checks permissions, draft freshness, native recipe conditions and the installed serializer before writing. The page stays open for further edits; returning to its list shows the latest saved state. The result indicates whether the change applied immediately or waits for the complete recipe UI to close. **Restore Original** removes the saved override through the same application flow; deleting an added copy removes that recipe.

Unchanged JSON fields, custom ingredients, probabilities, tools, containers, conditions and other mod-specific data are retained. Each version keeps its own schema: Forge 1.20.1 uses native NBT data, while the newer versions use their native component representation. A recipe from one Minecraft version is not automatically converted into another version's format.

Every mod, group and workstation card has the same fixed size; long labels scroll inside the card.

On Forge 1.20.1, a few serializers derive the recipe ID from their own fields. For example, changing an Ars Nouveau enchantment level also changes its native ID. The editor rejects a mismatched ID before saving, so another existing recipe cannot be replaced accidentally. Keep that identity unchanged, or copy to the indicated ID if it is unused.

Third-party visual editing directly uses the mod's JEI category and requires JEI. Without JEI, Vanilla remains visual, third-party editing entries are hidden, and saved recipes keep loading. Categories without an editable native recipe also use fields. Workstation icons and familiar native slot layouts are retained; large layouts scroll at normal icon size. **Assembly Steps** can add, copy, reorder and remove Create steps. **Add Material** copies an existing material for further selection and editing.

Fluid and Mekanism chemical slots use the installed mod's native textures and colors. Their quantities remain editable in the original recipe fields.

New overrides live in `config/kineticcore/datapack/data/contentstudio/recipe/<modid>.json`, in each file's `overrides` field. Grouping follows the registered runtime recipe type's owner, so Vanilla crafting, cooking, smithing and stonecutting remain in `minecraft.json` even when the recipe or serializer comes from another mod. Conditional recipes use their active branch, and recipe IDs stay unchanged. Existing legacy bundles and override files remain readable and are preserved.

The existing late override stage remains in use: an explicit saved override takes precedence over a baseline or scripted recipe with the same ID. Removal rules still target original datapack recipes before scripts. Invalid or unusable saved entries are retained without blocking unrelated valid edits; saving editor settings does not overwrite an ordinary recipe JSON file. Unedited native fields, supported TACZ result groups, NBT and components are preserved.

Only recipes supplied as valid datapack JSON enter this importer. Runtime-only script recipes, synthetic JEI displays and non-recipe systems are not inferred. Dynamic special recipes may have no material/output fields in their JSON; adding arbitrary fields does not make that mod support them. A missing serializer or inactive condition rejects the draft; unsupported or oversized data reports an error. The fields available depend on the installed mod and its version, so 26.1.2 only exposes the recipe types actually present there. A stale draft stays open for copying your changes, but must be reopened before another save.

See [Recipe compatibility](Recipe-Compatibility) for supported scope and saving rules.

Choose **New Mod Recipe** to browse mods and their registered recipe types. Select a template, change its materials and output, then save under the generated or your own recipe ID. This creates an independent recipe and leaves the template unchanged. In **Added Recipe Management**, filter Vanilla records by the output mod; **Saved Mod Recipes** lists native saved recipes with a mod filter. Added native recipes have a Delete action; edited originals have Restore Original.

Recipe tag inputs show a gold # marker at the upper left. Quantities stay at the lower right. Recipe, loot, trade and tooltip editor Back controls are at the upper left whenever the header has space, or at the lower left for inventory-style layouts.

Item lists and workstation entry icons use the API checkerboard slot background. Native workstation recipe diagrams retain their original backgrounds.
