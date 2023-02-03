This "API" is composed of Skript functions that allow you to adapt and use Player Worlds within your own scripts.

## World Management
`world_create(player, template)`

`world_delete(player)`

`world_join(player, uwid)`

`world_openPanel(player)`

 ## Group Manager
`group_create(uwid, name)`

`group_delete(uwid, name)`

`group_changePermission(uwid, name, permission, state)`

`group_checkPermission(uwid, player, permission)`

`group_setDefaultGroup(uwid, name)`

`group_setPlayerGroup(uwid, player, name)`

`group_getPlayerGroup(uwid, player)`

## Network Management
`network_deleteWorld(player, uwid)`

`network_suspendPlayer(player, uuid)`

`network_unsuspendPlayer(player, uuid)`

`network_openPanel(player)`

`network_load(uwid)`

`network_unload(uwid)`