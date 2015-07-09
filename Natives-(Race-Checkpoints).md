[Home](Home) ▸ [Natives](Natives) ▸ **Race Checkpoints**

> Refer to the [SA-MP wiki](https://wiki.sa-mp.com/wiki/Category:Scripting_Functions) for more information. Many of these natives are derived from the default SA-MP natives.

* `STREAMER_TAG_RACE_CP` **CreateDynamicRaceCP**`(type, Float:x, Float:y, Float:z, Float:nextx, Float:nexty, Float:nextz, Float:size, worldid = -1, interiorid = -1, playerid = -1, Float:streamdistance = STREAMER_RACE_CP_SD)`
* **DestroyDynamicRaceCP**`(STREAMER_TAG_RACE_CP checkpointid)`
* **IsValidDynamicRaceCP**`(STREAMER_TAG_RACE_CP checkpointid)`
* **TogglePlayerDynamicRaceCP**`(playerid, STREAMER_TAG_RACE_CP checkpointid, toggle)`
* **TogglePlayerAllDynamicRaceCPs**`(playerid, toggle)`
* **IsPlayerInDynamicRaceCP**`(playerid, STREAMER_TAG_RACE_CP checkpointid)`
* **GetPlayerVisibleDynamicRaceCP**`(playerid)`