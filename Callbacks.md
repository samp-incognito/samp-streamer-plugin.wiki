[Home](Home) ▸ **Callbacks**

* **OnDynamicObjectMoved**`(objectid)`
* **OnPlayerEditDynamicObject**`(playerid, objectid, response, Float:x, Float:y, Float:z, Float:rx, Float:ry, Float:rz)`
* **OnPlayerSelectDynamicObject**`(playerid, objectid, modelid, Float:x, Float:y, Float:z)`
* **OnPlayerShootDynamicObject**`(playerid, weaponid, objectid, Float:x, Float:y, Float:z)`
* **OnPlayerPickUpDynamicPickup**`(playerid, pickupid)`
* **OnPlayerEnterDynamicCP**`(playerid, checkpointid)`
* **OnPlayerLeaveDynamicCP**`(playerid, checkpointid)`
* **OnPlayerEnterDynamicRaceCP**`(playerid, checkpointid)`
* **OnPlayerLeaveDynamicRaceCP**`(playerid, checkpointid)`
* **OnPlayerEnterDynamicArea**`(playerid, areaid)`
* **OnPlayerLeaveDynamicArea**`(playerid, areaid)`
* **Streamer_OnPluginError**`(error[])`

## Notes
* `OnPlayerEnterDynamicArea` and `OnPlayerLeaveDynamicArea` are also called when the player is not spawned (example: spectating).