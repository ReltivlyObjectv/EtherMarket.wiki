#Database Login Information
Setting | Default Value
--- | ---
mysqlHostName | localhost
mysqlPort | 3306
mysqlUsername | root
mysqlPassword | `''`
mysqlDatabase | EtherMarket
#General Settings
Setting | Default Value | Use 
--- | --- | ---
debugenabled | false | Enables logging during essentially every step of the plugin's functions. Only enable this if you are planning to submit a bug report, because it will flood your console and make it unusable for day-to-day activities.
item-receipt | true | Adds some novelty to special items that were bought by allowing players to see who they bought their items from.
item-receipt-text | Purchased from | The text that appears on the lines before the seller's name when item-receipt is true.
log-transactions | true | If enabled, the plugin will log every transaction in the database. This will assist in tracing transactions as well as allowing web portals to show statistics.
sign-header | [Shop] | This is what must be typed on the top line of a sign for it to be considered a shop. Changing the sign header WILL cause problems if shops and ATMs have been created


#Messages
| Setting | Default Value
| --- | --- |
| begin-making-shop | Hit the shop with the item you want to sell.
| shop-established | Shop has been established!
| destroy-again | Destroy the sign again to confirm destruction.
| destroy-success | Shop destroyed!
| stock-success | Shop stock adjusted!
| already-making-shop | Finish making your other shop before attempting to create another one. |
| finish-other-shop | Finish making your shop before conducting a transaction. |
| incorrect-syntax | The buyline was written incorrectly. Please try again. |
| shop-being-made | Someone is making a shop here. You cannot destroy it. |
| shop-is-owned | You cannot destroy someone else's shop. |
| not-sneaking | You must be sneaking to destroy a shop. |
| no-permission-creation | You do not have permission to make a shop. |
| no-permission-setstock | You do not have permission to adjust a shop's stock. |
| not-exist | This shop does not exist. |
| invalid-item | You cannot sell this. |
| attached-shop | That block is attached to a shop. |
| syntax-setstock | /ethermarket setstock `<number>` |
| look-at-sign | You must be looking at a shop to use this command. |
#Enchantments
| Enchantment Name | User-Friendly Name |
| --- | --- |
| ARROW_DAMAGE | Power |
| ARROW_FIRE | Flame |
| ARROW_INFINITE | Infinity |
| ARROW_KNOCKBACK | Punch |
| DAMAGE_ALL | Sharpness |
| DAMAGE_ARTHROPODS | Bane of Arthropods |
| DAMAGE_UNDEAD | Smite |
| DEPTH_STRIDER | Depth Strider |
| DIG_SPEED | Efficiency |
| DURABILITY | Unbreaking |
| FIRE_ASPECT | Fire Aspect |
| KNOCKBACK | Knockback |
| LOOT_BONUS_BLOCKS | Fortune |
| LOOT_BONUS_MOBS | Looting |
| LUCK | Luck of the Sea |
| LURE | Lure |
| OXYGEN | Respiration |
| PROTECTION_ENVIRONMENTAL | Protection |
| PROTECTION_EXPLOSIONS | Blast Protection |
| PROTECTION_FALL | Feather Falling |
| PROTECTION_FIRE | Fire Protection |
| PROTECTION_PROJECTILE | Projectile Protection |
| SILK_TOUCH | Silk Touch |
| THORNS | Thorns |
| WATER_WORKER | Aqua Affinity |