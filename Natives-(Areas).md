[Home](Home) ▸ [Natives](Natives) ▸ **Areas**

* `STREAMER_TAG_AREA` **CreateDynamicCircle**`(Float:x, Float:y, Float:size, worldid = -1, interiorid = -1, playerid = -1)`
* `STREAMER_TAG_AREA` **CreateDynamicCylinder**`(Float:x, Float:y, Float:minz, Float:maxz, Float:size, worldid = -1, interiorid = -1, playerid = -1)`
* `STREAMER_TAG_AREA` **CreateDynamicSphere**`(Float:x, Float:y, Float:z, Float:size, worldid = -1, interiorid = -1, playerid = -1)`
* `STREAMER_TAG_AREA` **CreateDynamicRectangle**`(Float:minx, Float:miny, Float:maxx, Float:maxy, worldid = -1, interiorid = -1, playerid = -1)`
* `STREAMER_TAG_AREA` **CreateDynamicCuboid**`(Float:minx, Float:miny, Float:minz, Float:maxx, Float:maxy, Float:maxz, worldid = -1, interiorid = -1, playerid = -1)`
* `STREAMER_TAG_AREA` **CreateDynamicPolygon**`(Float:points[], Float:minz = -FLOAT_INFINITY, Float:maxz = FLOAT_INFINITY, maxpoints = sizeof points, worldid = -1, interiorid = -1, playerid = -1)`
 * The points need to be specified as a sequence of ordered pairs (x<sub>1</sub>, y<sub>1</sub>, x<sub>2</sub>, y<sub>2</sub>, ..., x<sub>n</sub>, y<sub>n</sub>). The number of elements in the array must be divisible by two for this reason. The first point must also be equal to the last point to form a closed path.
* **DestroyDynamicArea**`(STREAMER_TAG_AREA areaid)`
* **IsValidDynamicArea**`(STREAMER_TAG_AREA areaid)`
* **GetDynamicPolygonPoints**`(STREAMER_TAG_AREA areaid, Float:points[], maxpoints = sizeof points)`
* **GetDynamicPolygonNumberPoints**`(STREAMER_TAG_AREA areaid)`
* **TogglePlayerDynamicArea**`(playerid, STREAMER_TAG_AREA areaid, toggle)`
* **TogglePlayerAllDynamicAreas**`(playerid, toggle)`
* **IsPlayerInDynamicArea**`(playerid, STREAMER_TAG_AREA areaid, recheck = 0)`
* **IsPlayerInAnyDynamicArea**`(playerid, recheck = 0)`
* **IsAnyPlayerInDynamicArea**`(STREAMER_TAG_AREA areaid, recheck = 0)`
* **IsAnyPlayerInAnyDynamicArea**`(recheck = 0)`
* **GetPlayerDynamicAreas**`(playerid, STREAMER_TAG_AREA areas[], maxareas = sizeof areas)`
* **GetPlayerNumberDynamicAreas**`(playerid)`
* **IsPointInDynamicArea**`(STREAMER_TAG_AREA areaid, Float:x, Float:y, Float:z)`
* **IsPointInAnyDynamicArea**`(Float:x, Float:y, Float:z)`
* **GetDynamicAreasForPoint**`(Float:x, Float:y, Float:z, STREAMER_TAG_AREA areas[], maxareas = sizeof areas)`
* **GetNumberDynamicAreasForPoint**`(Float:x, Float:y, Float:z)`
* **AttachDynamicAreaToObject**`(STREAMER_TAG_AREA areaid, STREAMER_TAG_OBJECT_ALT objectid, type = STREAMER_OBJECT_TYPE_DYNAMIC, playerid = INVALID_PLAYER_ID)`
 * Only circles and spheres may be attached to objects.
 * The [object types](Definitions#object-types) are defined in `streamer.inc`.
* **AttachDynamicAreaToPlayer**`(STREAMER_TAG_AREA areaid, playerid)`
 * Only circles and spheres may be attached to players.
* **AttachDynamicAreaToVehicle**`(STREAMER_TAG_AREA areaid, vehicleid)`
 * Only circles and spheres may be attached to vehicles.

> * The `recheck` parameter allows an area check to occur without issuing a full update for the player.