**English** | [简体中文](村民与流浪商人交易)

# Villager and wandering-trader trades

Manage trades by profession and level. Wandering traders have common and rare groups. A group can add trades, replace a level, replace all levels, or disable a level, with a configurable number of weighted offers to select.

Custom offers support two payment stacks and one result, including version-specific item data. Controls include maximum/current uses, villager experience, player experience rewards, price multiplier, demand, special price, restocking, and selection weight. Default offers can be disabled or reweighted without rebuilding the profession.

The `villager.trade_offers` list stores pipe-separated columns. Forge item-data columns are `buy_a_nbt`, `buy_b_nbt`, and `sell_nbt`; NeoForge uses `buy_a_components`, `buy_b_components`, and `sell_components` in the same positions. Their values are `{...}` NBT on Forge or `[...]` component expressions on NeoForge. The stack-text helper is `stackNbt` on Forge or `stackComponents` on NeoForge; this is a code helper, not another configuration key.

The full column order is `profession_id|level|buy_a_item|buy_a_count|buy_a_nbt|buy_b_item|buy_b_count|buy_b_nbt|sell_item|sell_count|sell_nbt|max_uses|villager_xp|price_multiplier|demand|special_price|reward_player_xp|uses|allow_restock|weight` on Forge. On NeoForge replace only the three item-data column names with the `*_components` names above; the order and other columns remain the same.

NeoForge payment slots use native `ItemCost` component predicates: configured present component values are required, while additional components are allowed. A removed-component entry in either payment slot is rejected because native payment predicates cannot represent it. Result stacks preserve their native component patches, including component removals. Use the editor's validation result when saving an offer.

Saving applies changes live to standard trade pools. Optional late-override mode reapplies rules after villager or wandering-trader trade refresh, helping control trades dynamically appended during that refresh.

## Trade source

The **Source** button offers two server-wide modes, stored as `villager.trade_source_mode`:

- `merge_all` uses all registered trades together with your existing group and default-offer rules. This is the default and preserves existing behavior.
- `local_only` permits only ContentStudio custom offers. It removes unmarked offers already present on villagers and wandering traders, keeping surviving custom offer objects and their usage, price and restock state. Disabled levels, pick counts and custom weights still apply. A profession with no custom offers has no permitted trades.

This setting takes effect after the server acknowledges it. It is independent of **Late Override**, ordinary editor drafts and Undo. Switching back to `merge_all` enables normal future trade generation; it does not recreate offers already removed from an existing trader.

## Saving and repairing drafts

**Save trade** updates the editor draft; the top **Save** sends its valid rules and offers to the server. Rejected records remain in the editor after a successful partial save. The saved and rejected counts count offers, so several bad fields in one offer count as one rejected offer. Group and default-offer issues are also reported.

Use the problem arrows to find the affected record. Red markers and tooltips show the offending value and reason. Click the problem status to see details and **Remove invalid entry**; this also handles malformed records that cannot be opened as an offer. Removal changes the draft and can be undone. Replacing an item preserves the existing slot quantity; right-click clears a slot.

Leaving with edits offers **Save and close**, **Discard unsaved edits**, or **Keep editing**. A failed save keeps the draft open. Discard after a partial save restores the last accepted server snapshot. It does not revert the independent source mode.

The **Toggle villager trade editor** key binding is unbound by default. Set it under Controls. In game or the creative inventory it opens the editor; inside the editor it suspends the page, and pressing it again resumes the same draft and form state. A new server connection starts a new editing session. Remote editing and saving require administrator permission level 2; singleplayer editing follows the same server permission checks.

All three versions use the current Kinetic GUI and the same trading workflow. On 26.1.2 the server supplies vanilla trade previews, because that version's client does not hold the original trade tables. Item data remains version-specific: NBT on 1.20.1, native components on 1.21.1 and 26.1.2.

The module also provides villager follow items and AI check/pathfinding intervals. The default interval is 100 ticks; setting it to 1 restores the original frequency. Trade-update protection preserves the minimal updates needed for trade level-up timers when AI is reduced.
