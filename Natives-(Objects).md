[Home](Home) ▸ [Natives](Natives) ▸ **Objects**

> Refer to the [SA-MP wiki](https://wiki.sa-mp.com/wiki/Category:Scripting_Functions) for more information. Many of these natives are derived from the default SA-MP natives.

* `STREAMER_TAG_OBJECT` **CreateDynamicObject**`(modelid, Float:x, Float:y, Float:z, Float:rx, Float:ry, Float:rz, worldid = -1, interiorid = -1, playerid = -1, Float:streamdistance = STREAMER_OBJECT_SD, Float:drawdistance = STREAMER_OBJECT_DD)`
 * The streaming distance (`streamdistance`) refers to how close the player needs to be to the object before it is streamed in by the plugin.
 * The draw distance (`drawdistance`) is a parameter used by the game that determines how close the player needs to be to the object before it is rendered on the player's screen.
* **DestroyDynamicObject**`(STREAMER_TAG_OBJECT objectid)`
* **IsValidDynamicObject**`(STREAMER_TAG_OBJECT objectid)`
* **SetDynamicObjectPos**`(STREAMER_TAG_OBJECT objectid, Float:x, Float:y, Float:z)`
* **GetDynamicObjectPos**`(STREAMER_TAG_OBJECT objectid, &Float:x, &Float:y, &Float:z)`
* **SetDynamicObjectRot**`(STREAMER_TAG_OBJECT objectid, Float:rx, Float:ry, Float:rz)`
* **GetDynamicObjectRot**`(STREAMER_TAG_OBJECT objectid, &Float:rx, &Float:ry, &Float:rz)`
* **MoveDynamicObject**`(STREAMER_TAG_OBJECT objectid, Float:x, Float:y, Float:z, Float:speed, Float:rx = -1000.0, Float:ry = -1000.0, Float:rz = -1000.0)`
* **StopDynamicObject**`(STREAMER_TAG_OBJECT objectid)`
* **IsDynamicObjectMoving**`(STREAMER_TAG_OBJECT objectid)`
* **AttachCameraToDynamicObject**`(playerid, STREAMER_TAG_OBJECT objectid)`
* **AttachDynamicObjectToObject**`(STREAMER_TAG_OBJECT objectid, attachtoid, Float:offsetx, Float:offsety, Float:offsetz, Float:rx, Float:ry, Float:rz, syncrotation = 1)`
 * This requires [kurta999's YSF plugin](https://github.com/kurta999/YSF) to be loaded.
* **AttachDynamicObjectToPlayer**`(STREAMER_TAG_OBJECT objectid, playerid, Float:offsetx, Float:offsety, Float:offsetz, Float:rx, Float:ry, Float:rz)`
 * This requires [kurta999's YSF plugin](https://github.com/kurta999/YSF) to be loaded.
* **AttachDynamicObjectToVehicle**`(STREAMER_TAG_OBJECT objectid, vehicleid, Float:offsetx, Float:offsety, Float:offsetz, Float:rx, Float:ry, Float:rz)`
* **EditDynamicObject**`(playerid, STREAMER_TAG_OBJECT objectid)`
* **IsDynamicObjectMaterialUsed**`(STREAMER_TAG_OBJECT objectid, materialindex)`
* **GetDynamicObjectMaterial**`(STREAMER_TAG_OBJECT objectid, materialindex, &modelid, txdname[], texturename[], &materialcolor, maxtxdname = sizeof txdname, maxtexturename = sizeof texturename)`
* **SetDynamicObjectMaterial**`(STREAMER_TAG_OBJECT objectid, materialindex, modelid, const txdname[], const texturename[], materialcolor = 0)`
* **IsDynamicObjectMaterialTextUsed**`(STREAMER_TAG_OBJECT objectid, materialindex)`
* **GetDynamicObjectMaterialText**`(STREAMER_TAG_OBJECT objectid, materialindex, text[], &materialsize, fontface[], &fontsize, &bold, &fontcolor, &backcolor, &textalignment, maxtext = sizeof text, maxfontface = sizeof fontface)`
* **SetDynamicObjectMaterialText**`(STREAMER_TAG_OBJECT objectid, materialindex, const text[], materialsize = OBJECT_MATERIAL_SIZE_256x128, const fontface[] = "Arial", fontsize = 24, bold = 1, fontcolor = 0xFFFFFFFF, backcolor = 0, textalignment = 0)`