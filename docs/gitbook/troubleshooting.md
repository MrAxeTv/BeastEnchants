# Troubleshooting

| Symptom | Check |
| --- | --- |
| The plugin fails to load | Check the version and startup log for BeastLib. Use the server runtime JAR in the plugins directory. |
| A command cannot apply an enchantment | Compare the requested level, held type, existing enchantments and permission with the current definition. Keep the same item selected while the update completes. |
| A melee effect never fires | Check `beastenchants.use`, the allowed weapon type and cooldown. Test a direct positive-damage hit in an area where combat is allowed. Test healing while injured. |
| An accessory grants no regeneration | Check the item's recognized type and the active slot. Equip it in a real supported slot and wait for the next eligible effect check. |
| Reload reports an error | Read the config error, correct the affected definition or restore the last saved copy, and reload again. |

When reporting a problem, include the server build, plugin and BeastLib versions, the command used, the item type and a minimal config excerpt.
