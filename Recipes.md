**English** | [简体中文](新增与移除配方)

# Recipe creation and removal

Press **F6** and open **Recipe Manager** in Content Studio. On a server you need permission level 2. Click a **+** slot to add an item, or click a filled slot to replace it. Hover over an icon to check what it accepts.

## Create a TaCZ workbench recipe

With TaCZ installed, choose **New Recipe**, search for `tacz` and click **Timeless & Classics Guns: Zero** to start with an empty recipe. If a mod has just one available workstation, the editor skips the workstation selection. To reuse a recipe instead, click the TaCZ card on the Recipe Manager home page and choose **Copy recipe** in the workbench list.

1. Under **Materials** on the left, click **+** to open the item picker. Select an item, an interchangeable group by tag or a specific variant from an installed pack. Set the quantity beside each slot. Use **×** to remove a material.
2. Under **Crafting result** on the right, click **+**. The same picker opens with `@tacz` selected in the sidebar and the search field empty. Type a name to narrow the results, or select another mod in the sidebar. For the example below, select `@minecraft`, choose paper and set the output quantity to **2**.
3. Check **Available at**. If the expected workbench is missing, open **Workbench & category…** and choose a category that it accepts. Several workbenches may share one category. A dimmed workbench cannot list the current recipe.
4. Choose **Save** and leave the recipe pages. Open a listed workbench and check the category you selected.

In this example the recipe makes two sheets of paper. Hovering over the iron icon shows that any iron ingot in the group works. You can pick that group from the selector without typing its internal name.

![TaCZ recipe showing two materials on the left, two sheets of paper on the right and the matching workbenches below](https://raw.githubusercontent.com/wiki/JMK-39/ContentStudio/media/recipe-editor/tacz-en.png)

If **Save** is unavailable, check the message at the top. A new recipe needs a result, at least one material, positive quantities, a result that fits in one stack, and a matching workbench. If the server’s recipes change while you create a new one, use **Refresh draft**, check your selections and save again.

## Edit a vanilla workstation recipe

Choose **Vanilla**, then a workstation. The left slots follow the workstation layout. In a shaped recipe, leave gaps where the player should leave slots empty. Set **Produced per craft** on the right and check the count in the center preview. Right-click an occupied side slot to replace or clear it.

![A crafting table recipe with a recovery compass on the left and two sheets of paper in the live preview](https://raw.githubusercontent.com/wiki/JMK-39/ContentStudio/media/recipe-editor/vanilla-en.png)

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

In the **center preview**, click a slot with an empty cursor to choose or replace an item. Shift+left-click a filled slot to edit NBT on Forge or components on NeoForge. Right-click an individual input to cycle between ignoring data, matching required values and matching exactly. Right-click the output to toggle data retention where supported. Smithing always uses its own output rules.

On Forge, weak mode matches the required NBT subset and exact mode matches the whole NBT compound. On NeoForge, weak mode checks each configured component value, including a required absence for a removed component; exact mode compares the item's effective components. Component values are compared as complete values, so a `minecraft:custom_data` compound is not recursively treated as a Forge NBT subset.

## Remove or restore recipes

The removal manager shows each original datapack recipe's ID, status, and matching rules. Select an output to inspect its individual acquisition paths. Choose a mod, output, item tag, or recipe type to preview a broader rule: the impact list groups all matching original recipes by output and starts fully selected. An output checkbox controls only the recipe IDs currently listed under that output; expand the group to change one recipe. Searching the list does not change hidden selections. Right-clicking an item and choosing a recipe type opens the same impact list for that type across **all** outputs.

| Confirmation | Saved rule | Effect on future original recipes |
| --- | --- | --- |
| **Remove selected recipes only** | One exact ID rule for each selected recipe | New IDs are unaffected |
| **Keep removing within this range** | One persistent range rule; unchecked current recipe IDs become exclusions on that rule | New matching IDs are removed, even for an unchecked output |

When editing an existing range rule, **Remove selected recipes only** replaces that range rule with exact ID rules for the checked recipes. Other range rules remain in place and may still remove an unchecked recipe.

An exclusion belongs to one rule and one original recipe ID. If several rules remove the same recipe, restoring that recipe excludes its ID from every matching range rule and clears its exact ID rule. Other recipes under those range rules remain removed. A missing excluded ID is retained so the exclusion works again if its datapack returns. External recipe-viewer entries without a server-confirmed original ID are preview-only; loot and trade acquisition categories do not enter the recipe list. JEI can still open external recipe details when available.

Removal rules run against the original datapack recipe pool **before** KubeJS and CraftTweaker recipe scripts write recipes. Recipes added later by either optional script mod, including recipes that reuse a removed original ID, and recipes made in Content Studio's own editor are protected from these rules. Rule status describes the original recipe; a later recipe with the same ID may still be craftable. This behavior needs no KubeJS or CraftTweaker installation or ID naming convention.

**Save timing:** saving writes the relevant grouped file and keeps the current editor open. Supported native recipe types update the server's running recipe manager immediately; built-in additions and changes that need a rebuild wait for one datapack reload when the complete recipe-editing session closes. Closing also synchronizes recipes to clients. Each Save no longer runs a full reload. The removal screen still submits its complete draft with **Save and apply**; wait for the server's applied result before testing removal rules. Validation or write failure retains the draft. A pending/reload-failed message means the saved file still needs its application step.

## Edit another mod’s recipes

### Change a Create milling recipe’s output in its visual layout

Open a Create milling recipe and click its output slot. Keep the same item, change the quantity from one to three and save. Decoding the stored recipe override with the game’s recipe serializer verifies that its configured quantity is three.

![Opening a Create milling recipe, editing its output quantity from one to three and saving it in the visual editor](https://raw.githubusercontent.com/wiki/JMK-39/ContentStudio/media/bilingual-editors/ContentStudio/en.gif)

[Watch with English narration](https://raw.githubusercontent.com/wiki/JMK-39/ContentStudio/media/bilingual-editors/ContentStudio/en.mp4) · [Download English subtitles](https://raw.githubusercontent.com/wiki/JMK-39/ContentStudio/media/bilingual-editors/ContentStudio/en.srt)

Search for the mod by name or ID. Click the mod, choose a group or workstation if prompted and open the result you want to change. A step with one choice is skipped, including when you go back. Returning to the list keeps your search and scroll position.

1. Click a material or result slot to replace its item. Right-click for actions such as duplicating or removing an ingredient, where supported.
2. Adjust values such as time, energy or output quantity. Use **More → Advanced settings** if you need to change a recipe ID or a mod-specific setting.
3. Choose **Save**. To use an existing recipe as a template, choose **New Recipe** in the workbench list, or **Copy recipe** for TaCZ. Use **Restore** to undo a change to an original recipe, or **Delete Recipe** to remove a recipe you added.

Unchanged JSON fields, custom ingredients, probabilities, tools, containers, conditions and other mod-specific data are retained. Each version keeps its own schema: Forge 1.20.1 uses native NBT data, while the newer versions use their native component representation. A recipe from one Minecraft version is not automatically converted into another version's format.

Every mod, group and workstation card has the same fixed size; long labels scroll inside the card.

On Forge 1.20.1, a few serializers derive the recipe ID from their own fields. For example, changing an Ars Nouveau enchantment level also changes its native ID. The editor rejects a mismatched ID before saving, so another existing recipe cannot be replaced accidentally. Keep that identity unchanged, or copy to the indicated ID if it is unused.

The vanilla and dedicated TaCZ editors work without JEI. For another mod’s visual workstation layout, install its matching JEI version. Large layouts scroll at normal icon size. **Assembly Steps** can add, copy, reorder and remove Create steps. **Add Material** copies an existing material for further editing.

Fluid and Mekanism chemical slots use the installed mod's native textures and colors. Their quantities remain editable in the original recipe fields.

New overrides live in `config/kineticcore/datapack/data/contentstudio/recipe/<modid>.json`, in each file's `overrides` field. Grouping follows the registered runtime recipe type's owner, so Vanilla crafting, cooking, smithing and stonecutting remain in `minecraft.json` even when the recipe or serializer comes from another mod. Conditional recipes use their active branch, and recipe IDs stay unchanged. Existing legacy bundles and override files remain readable and are preserved.

The existing late override stage remains in use: an explicit saved override takes precedence over a baseline or scripted recipe with the same ID. Removal rules still target original datapack recipes before scripts. Invalid or unusable saved entries are retained without blocking unrelated valid edits; saving editor settings does not overwrite an ordinary recipe JSON file. Unedited native fields, supported TACZ result groups, NBT and components are preserved.

Only recipes supplied as valid datapack JSON enter this importer. Runtime-only script recipes, synthetic JEI displays and non-recipe systems are not inferred. Dynamic special recipes may have no material/output fields in their JSON; adding arbitrary fields does not make that mod support them. A missing serializer or inactive condition rejects the draft; unsupported or oversized data reports an error. The fields available depend on the installed mod and its version, so 26.1.2 only exposes the recipe types actually present there. If someone else has edited the same existing recipe, reopen the latest version before applying your changes.

See [Recipe compatibility](Recipe-Compatibility) for supported scope and saving rules.

Use **Recipe Management → Added** for recipes created with vanilla editors. Choose **Third-party** for new or edited mod recipes, including TaCZ. You can filter this list by mod.

In workstation diagrams, tagged inputs show a gold # marker at the upper left. Quantities stay at the lower right. Recipe, loot, trade and tooltip editor Back controls are at the upper left whenever the header has space, or at the lower left for inventory-style layouts.

Item lists and workstation entry icons use the API checkerboard slot background. Native workstation recipe diagrams retain their original backgrounds.
