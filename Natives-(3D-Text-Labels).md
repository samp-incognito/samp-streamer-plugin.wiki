[Home](Home) ▸ [Natives](Natives) ▸ **3D Text Labels**

> Refer to the [SA-MP wiki](https://wiki.sa-mp.com/wiki/Category:Scripting_Functions) for more information. Many of these natives are derived from the default SA-MP natives.

* CreateDynamic3DTextLabel(_const text[], color, Float:x, Float:y, Float:z, Float:drawdistance, attachedplayer = INVALID_PLAYER_ID, attachedvehicle = INVALID_VEHICLE_ID, testlos = 0, worldid = -1, interiorid = -1, playerid = -1, Float:streamdistance = STREAMER_3D_TEXT_LABEL_SD_)
* DestroyDynamic3DTextLabel(_id_)
* IsValidDynamic3DTextLabel(_id_)
* GetDynamic3DTextLabelText(_id, text[], maxtext = sizeof text_)
* UpdateDynamic3DTextLabelText(_id, color, const text[]_)