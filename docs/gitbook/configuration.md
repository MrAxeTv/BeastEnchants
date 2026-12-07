# Configuration

Edit `plugins/BeastEnchants/config.yml`. Keep a copy of the previous configuration, make one change at a time, and run `/beastenchant reload`. A failed reload keeps the previous active definitions.

| Setting | What it controls |
| --- | --- |
| `RomanLevels` | Whether `{level}` renders as a Roman numeral. `{level_number}` remains decimal. |
| `Definitions.<id>.Name`, `Lore` | How the enchantment appears on an item. |
| `MaxLevel`, `AllowedTypes`, `Incompatible` | Which applications are accepted. Use canonical IDs for incompatibilities. |
| `ActiveSlots` | Equipment positions where an effect can apply. Examples include `HAND`, `OFF_HAND`, `AMULET`, `RING_LEFT` and `RING_RIGHT`. |
| `Effect`, `CooldownTicks` | The built-in effect type and trigger interval. Effect-specific controls include `AmountPerLevel`, `MaximumAmount`, `DurationTicks` and `AmplifierPerLevel`. |
| `VanillaAliases` | Name and lore overrides for vanilla enchantments such as Sharpness and Unbreaking. |
| `Messages` | Command replies and status text. |

Definition changes apply to future effect checks. They do not rewrite the saved levels on existing items. Apply or remove an enchantment on test gear after changing definitions to check the edited item presentation.
