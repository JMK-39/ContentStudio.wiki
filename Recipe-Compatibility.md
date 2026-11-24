# Recipe compatibility

[简体中文](配方兼容性)

ContentStudio discovers original datapack recipes and serializers supplied by installed mods. Open **Recipes**, search for a mod, then choose its workstation and recipe type. **Vanilla** stays at the top, including Forge and NeoForge loader recipe types; Create has separate processing and assembly groups. Entry cards have a fixed size and support smooth scrolling and scrollbar dragging.

**JEI is required for third-party visual editing.** The editor directly draws the mod's JEI category, including its background, animations and slot positions. Without JEI, Vanilla editors remain visual, third-party editing entries are hidden, and previously saved recipes keep loading. EMI and REI can open recipe views, but do not supply this visual editing layout.

Recipe lists show result icons; hover to see the recipe ID and type. Left-click an editable item slot to choose an item or tag. Right-click opens editing, material duplication where applicable, and removal. Tagged inputs cycle matching items and have a gold upper-left `#` marker; quantities remain at the lower right. Unedited components, NBT, conditions, probabilities and custom data are preserved.

For Create, **Assembly Steps** adds, copies, moves or removes steps. Each step retains its own materials and settings. Long sequences use whole rows in the step editor. Large JEI layouts scroll at their normal icon size.

Use **Save** to persist a draft while keeping the editor open, or **Restore Original** to remove its override. Supported native types update the server's running recipes immediately; other changes wait for one reload when the complete recipe UI closes. Closing also synchronizes recipes to clients. The server checks permissions, the recipe serializer, conditions, target ID and draft freshness before writing. Conditional Forge recipes expose their active branch while preserving the surrounding conditions and inactive branches. Overrides continue to apply at the existing late override stage.

## Availability

Install the mod and a matching JEI version for that Minecraft version: JEI 15.20+ for Forge 1.20.1, JEI 19+ for NeoForge 1.21.1, or JEI 29+ for NeoForge 26.1.2. No third-party mod is required by ContentStudio itself.

An editable datapack recipe and a compatible JEI category are both needed for visual editing. A category backed only by a synthetic display object uses field editing instead. Decorative slots and machine icons are not treated as ingredient data. Dynamic special recipes may not expose their ingredients in JSON; adding arbitrary fields does not make those values editable. Recipes generated only at runtime by scripts are outside the original datapack importer.

Each Minecraft version retains its native recipe and item-data format. Recipe files are not automatically converted across versions. Only installed and available recipe types appear on 26.1.2.

See [Recipes](Recipes) for save locations and editing instructions.

Choose **New Mod Recipe** to browse mods and their registered recipe types. Select a template, change its materials and output, then save under the generated or your own recipe ID. This creates an independent recipe and leaves the template unchanged. In **Added Recipe Management**, filter Vanilla records by the output mod; **Saved Mod Recipes** lists native saved recipes with a mod filter. Added native recipes have a Delete action; edited originals have Restore Original.
