[Главная](Home-RU) ▸ **Авто-вызываемые функции**

* **OnDynamicObjectMoved**`(objectid)`
* **OnPlayerEditDynamicObject**`(playerid, objectid, response, Float:x, Float:y, Float:z, Float:rx, Float:ry, Float:rz)`
* **OnPlayerSelectDynamicObject**`(playerid, objectid, modelid, Float:x, Float:y, Float:z)`
* **OnPlayerShootDynamicObject**`(playerid, weaponid, objectid, Float:x, Float:y, Float:z)`
  * Если указано возвращаемое значение `0`, то выстрел не будет зарегистрирован.
* **OnPlayerPickUpDynamicPickup**`(playerid, pickupid)`
* **OnPlayerEnterDynamicCP**`(playerid, checkpointid)`
* **OnPlayerLeaveDynamicCP**`(playerid, checkpointid)`
* **OnPlayerEnterDynamicRaceCP**`(playerid, checkpointid)`
* **OnPlayerLeaveDynamicRaceCP**`(playerid, checkpointid)`
* **OnPlayerEnterDynamicArea**`(playerid, areaid)`
* **OnPlayerLeaveDynamicArea**`(playerid, areaid)`
* **Streamer_OnPluginError**`(error[])`

## Примечание
* `OnPlayerEnterDynamicArea` и `OnPlayerLeaveDynamicArea` также вызываются, когда игрок не заспавнен (к примеру, находится в режиме слежения).