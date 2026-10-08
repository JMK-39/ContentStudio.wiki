# Recipe compatibility

[简体中文](配方兼容性)

ContentStudio discovers the serializers and original datapack recipes provided by installed mods. It does not require JEI, EMI or REI. Open **Recipes**, search for a mod, then select its workstation and recipe type. **Vanilla** stays at the top; Create has separate processing and sequenced-assembly groups. All entry cards use the same size, and long names scroll inside them.

The clickable preview exposes inputs, tools, containers, outputs and recipe parameters. **Advanced Fields** retains access to the complete native JSON, including mod-specific data. Unknown layouts have a labelled generic preview rather than a fabricated machine layout. Native NBT on 1.20.1 and components on newer versions retain their own formats.

## Verified scope

The 2026-10-09 run covered 26 reference mod families across 54 installed mod/version combinations. One editable real recipe per serializer type was changed, saved through the actual network handler, reloaded, checked in the live recipe manager and restored. Totals include bundled/library serializers: **173** types on Forge 1.20.1, **200** on NeoForge 1.21.1 and **45** on NeoForge 26.1.2.

This does not mean every recipe or every physical machine production cycle was exercised. Respectively **23**, **30** and **6** types had no suitable stable editable fields and remain unverified. Only the third-party mods actually installed for that version are available; no matching dependency was included for several mod/version combinations.

See the [per-mod matrix, exact dependency versions and per-type results](https://github.com/JMK-39/ContentStudio/tree/master/docs/validation/2026-10-09-native-recipes).

## Saving safely

- Wait for **Save and Reload** to finish before testing the edited recipe. Invalid serializers, inactive conditions and stale drafts are rejected.
- A copied recipe needs an unused ID. Existing disabled datapack recipe IDs also remain reserved.
- Some Forge serializers derive the ID from fields such as enchantment level; a conflicting derived ID is rejected before writing.
- On 26.1.2, invalid result templates, including counts above an item's maximum stack size, are rejected before writing.
- **Restore Original** removes the native override. Existing script-safe removal rules and the late application of native overrides remain unchanged.

Runtime-only recipes, synthetic viewer displays and non-recipe systems cannot be inferred from datapack JSON. A special recipe containing only its serializer ID may have no editable ingredients or output; adding arbitrary fields does not make that serializer use them.
