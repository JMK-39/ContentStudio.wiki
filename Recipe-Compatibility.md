# Recipe compatibility

[简体中文](配方兼容性)

ContentStudio discovers the serializers and original datapack recipes provided by installed mods. It does not require JEI, EMI or REI. Open **Recipes**, search for a mod, then select its workstation and recipe type. **Vanilla** stays at the top; Create has separate processing and sequenced-assembly groups. All entry cards use the same size, and long names scroll inside them.

The clickable preview exposes inputs, tools, containers, outputs and recipe parameters. **Advanced Fields** retains access to the complete native JSON, including mod-specific data. Unknown layouts have a labelled generic preview rather than a fabricated machine layout. Native NBT on 1.20.1 and components on newer versions retain their own formats.

Left-click a recipe slot to choose its item or tag. Right-click opens the slot menu with editing and removal; the Vanilla editor retains its NBT/data-component matching options there. Removing one shaped-recipe cell keeps other cells that share the same ingredient.

## Additional workstation previews

The following layouts use the mods' own recipe-viewer categories as references while keeping ContentStudio independent of JEI:

| Mod | Dedicated previews | Available versions in this extension |
| --- | --- | --- |
| Powah | Energizing inputs, result and FE cost | 1.20.1, 1.21.1, 26.1.2 |
| Youkais' Feasts | Cuisine, kettle, basin, fermentation, steaming, drying and pot cooking | 1.20.1, 1.21.1 |
| The Twilight Forest | Uncrafting, block conversion, 3D entity conversion and drying, where exposed as recipes | 1.20.1, 1.21.1 |

Cuisine base definitions are resolved through the mod's native ingredient collector. Mixed-cuisine ingredient groups stay separate, and full ingredient rows leave space for the arrow and result. Empty fermentation fluids do not create blank slots. Uncrafting preserves the consumed item count in each version's own format. Outer window, controls and navigation remain consistent across versions.

Tag ingredient slots cycle through real matching items. A gold `#` badge in the lower-right corner identifies the tag rule; any quantity shares that corner without covering the badge. Hover to see the current item and tag ID. Vanilla recipe editing and native recipe fields use the same presentation, including older saved tag entries. Saving preserves the tag rather than replacing it with the currently displayed item.

Only installed native datapack recipes are editable. Twilight Forest's newer entity/block conversion data maps and synthetic viewer displays are separate systems; their presence in JEI does not turn them into recipe JSON. Special crafting serializers without editable fields remain unavailable for ingredient editing. Powah's 26.1.2 dependency is currently an alpha release; no matching 26.1.2 dependency was included for the other two mods.

## Goety

With Goety installed, search for **Goety** in Recipes and choose its workstation or recipe type. The native editor supports rituals, brazier recipes, brewing, cursed infusing, pulverizing and soul absorbing. Goety on 1.21.1 also provides cauldron and suspicious-stew cauldron recipes.

Click the input or result to choose items or tags; use the parameter fields for soul cost, duration and other data exposed by that recipe. Ritual activation items remain separate from the surrounding ingredients. **Save and Reload** applies the override, and **Restore Original** removes it. Available categories follow the installed Goety version; no matching 26.1.2 dependency is currently included.

## Saving safely

- Wait for **Save and Reload** to finish before testing the edited recipe. Invalid serializers, inactive conditions and stale drafts are rejected.
- A copied recipe needs an unused ID. Existing disabled datapack recipe IDs also remain reserved.
- Some Forge serializers derive the ID from fields such as enchantment level; a conflicting derived ID is rejected before writing.
- On 26.1.2, invalid result templates, including counts above an item's maximum stack size, are rejected before writing.
- **Restore Original** removes the native override. Existing script-safe removal rules and the late application of native overrides remain unchanged.

Runtime-only recipes, synthetic viewer displays and non-recipe systems cannot be inferred from datapack JSON. A special recipe containing only its serializer ID may have no editable ingredients or output; adding arbitrary fields does not make that serializer use them.
