# Getting started

Install the BeastEnchants JAR and [BeastLib](https://modrinth.com/plugin/beastlib) 1.6.32 or a compatible later runtime in your server's `plugins/` directory, then restart. BeastEnchants targets the Spigot 1.20.2 API and emits Java 8 bytecode. Use the Java version required by your actual server. Test a new server version on staging before using it with live inventories.

1. As an operator, hold a sword or axe and run `/beastenchant list`.
2. Run `/beastenchant apply beastenchants:lifesteal 2` and check its lore.
3. While below full health, land a direct melee hit on a target in a test area. Check your health and repeat after the configured cooldown.
4. Run `/beastenchant remove beastenchants:lifesteal` to remove it from the test weapon.

For Ring and Amulet effects, provide compatible equipment slots and item types through a supported integration such as BeastRPGInventory.
