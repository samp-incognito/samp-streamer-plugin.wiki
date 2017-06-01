[Главная](Главная) ▸ [Функции](Natives-RU) ▸ **Текстовые 3D лейблы**

> Для получения более подробной информации посетите официальную [SA-MP вики](http://wiki.sa-mp.com/wiki/Category:Scripting_Functions). Многие из данных функций схожи со стандартными.

* [`STREAMER_TAG_3D_TEXT_LABEL`](Tags-RU) **CreateDynamic3DTextLabel**`( const text[], color, Float:x, Float:y, Float:z, Float:drawdistance, attachedplayer = INVALID_PLAYER_ID, attachedvehicle = INVALID_VEHICLE_ID, testlos = 0, worldid = -1, interiorid = -1, playerid = -1, Float:streamdistance = STREAMER_3D_TEXT_LABEL_SD, areaid = -1, priority = 0 )`
* **DestroyDynamic3DTextLabel**`(`[`STREAMER_TAG_3D_TEXT_LABEL`](Tags-RU)` id`)`
* **IsValidDynamic3DTextLabel**`(`[`STREAMER_TAG_3D_TEXT_LABEL`](Tags-RU)` id`)`
* **GetDynamic3DTextLabelText**`(`[`STREAMER_TAG_3D_TEXT_LABEL`](Tags-RU)` id, text[], maxtext = sizeof text`)`
* **UpdateDynamic3DTextLabelText**`(`[`STREAMER_TAG_3D_TEXT_LABEL`](Tags-RU)` id, color, const text[]`)`