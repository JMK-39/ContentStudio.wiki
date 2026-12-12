# Recipe compatibility

[简体中文](配方兼容性)

ContentStudio discovers original datapack recipes and serializers supplied by installed mods. Open **Recipe Manager**, search for a mod, then choose its workstation and recipe type. **Vanilla** stays at the top, including Forge and NeoForge loader recipe types; Create has separate processing and assembly groups. Entry cards have a fixed size and support smooth scrolling and scrollbar dragging.

| Editor | Requirements |
| --- | --- |
| Vanilla workstations | Available on all three supported Minecraft versions. JEI is optional. |
| TaCZ workbenches | Tested with TaCZ 1.2.0 on Forge 1.20.1. The client needs TaCZ and the server must provide its workbench recipe type. JEI and TaCZWorkshop are optional. |
| Other modded workstations | Install the mod and JEI to use its visual category. EMI and REI can display recipes but do not supply this layout. |

Saved recipes still load without JEI. The dedicated TaCZ editor reads categories and filters from the installed packs. See [Recipes](Recipes) for a walkthrough.

Recipe lists show result icons; hover to see the recipe ID and type. Left-click an editable item slot to choose an item or tag. Right-click opens editing, material duplication where applicable, and removal. Tagged inputs in workstation diagrams cycle matching items and have a gold upper-left `#` marker; quantities remain at the lower right. Unedited components, NBT, conditions, probabilities and custom data are preserved.

For Create, **Assembly Steps** adds, copies, moves or removes steps. Each step retains its own materials and settings. Long sequences use whole rows in the step editor. Large JEI layouts scroll at their normal icon size.

Use **Save** to persist a draft while keeping the editor open, or **Restore** to remove its override. Supported native types update the server's running recipes immediately; other changes wait for one reload when the complete recipe UI closes. Closing also synchronizes recipes to clients. The server checks permissions, the recipe serializer, conditions, target ID and draft freshness before writing. Conditional Forge recipes expose their active branch while preserving the surrounding conditions and inactive branches. Overrides continue to apply at the existing late override stage.

## Availability

For JEI layouts, use JEI 15.20+ on Forge 1.20.1, JEI 19+ on NeoForge 1.21.1 or JEI 29+ on NeoForge 26.1.2.

Other modded workstations need an editable datapack recipe and a compatible JEI category for visual editing. A category backed only by a synthetic display object uses field editing instead. Decorative slots and machine icons are not treated as ingredient data. Dynamic special recipes may not expose their ingredients in JSON; adding arbitrary fields does not make those values editable. Recipes generated only at runtime by scripts are outside the original datapack importer.

Each Minecraft version retains its native recipe and item-data format. Recipe files are not automatically converted across versions. Only installed and available recipe types appear on 26.1.2.

See [Recipes](Recipes) for save locations and editing instructions.

Choose **New Recipe** to create a separate recipe from a template. In **Recipe Management**, choose **Added** for vanilla additions or **Third-party** for mod recipes you created or edited.
