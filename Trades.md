**English** | [简体中文](村民与流浪商人交易)

# Villager and wandering-trader trades

Manage trades by profession and level. Wandering traders have common and rare groups. A group can add trades, replace a level, replace all levels, or disable a level, with a configurable number of weighted offers to select.

Custom offers support two payment stacks and one result, including version-specific item data. Controls include maximum/current uses, villager experience, player experience rewards, price multiplier, demand, special price, restocking, and selection weight. Default offers can be disabled or reweighted without rebuilding the profession.

The `villager.trade_offers` list stores pipe-separated columns. Forge item-data columns are `buy_a_nbt`, `buy_b_nbt`, and `sell_nbt`; NeoForge uses `buy_a_components`, `buy_b_components`, and `sell_components` in the same positions. Their values are `{...}` NBT on Forge or `[...]` component expressions on NeoForge. The stack-text helper is `stackNbt` on Forge or `stackComponents` on NeoForge; this is a code helper, not another configuration key.

The full column order is `profession_id|level|buy_a_item|buy_a_count|buy_a_nbt|buy_b_item|buy_b_count|buy_b_nbt|sell_item|sell_count|sell_nbt|max_uses|villager_xp|price_multiplier|demand|special_price|reward_player_xp|uses|allow_restock|weight` on Forge. On NeoForge replace only the three item-data column names with the `*_components` names above; the order and other columns remain the same.

NeoForge payment slots use native `ItemCost` component predicates: configured present component values are required, while additional components are allowed. A removed-component entry in either payment slot is rejected because native payment predicates cannot represent it. Result stacks preserve their native component patches, including component removals. Use the editor's validation result when saving an offer.

Saving applies changes live to standard trade pools. Optional late-override mode reapplies rules after villager or wandering-trader trade refresh, helping control trades dynamically appended during that refresh.

The module also provides villager follow items and AI check/pathfinding intervals. The default interval is 100 ticks; setting it to 1 restores the original frequency. Trade-update protection preserves the minimal updates needed for trade level-up timers when AI is reduced.
