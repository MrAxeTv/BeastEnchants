# Enchantments and lore

| Enchantment | Default behavior |
| --- | --- |
| `beastenchants:lifesteal` | Heals the attacker by a configurable amount after an uncancelled, positive direct melee hit with an eligible sword or axe. |
| `beastenchants:frost` | Slows a target briefly after the same kind of melee hit. |
| `beastenchants:ward` | Refreshes short regeneration from a genuinely equipped Amulet or Ring in one of the configured accessory slots. |

Healing and slowing respect their individual cooldowns. Projectile hits do not trigger the bundled melee effects. The passive uses the strongest matching level across eligible slots. When the item is removed, its short potion effect expires on its normal timer.

Vanilla aliases change the displayed name and optional lore of a native enchantment. The game still uses the original enchantment level and mechanics. If an alias causes native lines to be hidden, BeastEnchants adds readable fallback lines for the remaining vanilla enchantments.
