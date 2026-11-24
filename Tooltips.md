**English** | [简体中文](物品提示编辑)

# Tooltip authoring

The tooltip editor saves rules to **`config/kineticcore/contentstudio/item_tooltips.json`**. Rules are keyed by item ID and append text or replace a specified line; line 0 is the item name. Conditions are always, Shift only, Alt only, or Shift+Alt. Text-color controls are included.

Content Studio renders the rules directly on clients. The server sends them when a player joins and after an editor save or `/kt reload`, so saved changes apply immediately to connected players. These rules do not contain an item NBT or component matching condition. Existing KubeJS tooltip scripts are neither imported nor modified; remove an old `tooltipadd.js` yourself if KubeJS still runs it and duplicates the new tooltips.
