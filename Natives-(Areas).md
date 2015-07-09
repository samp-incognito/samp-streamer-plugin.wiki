[Home](Home) ▸ [Natives](Natives) ▸ **Areas**

* `CreateDynamicCircle(_Float:x, Float:y, Float:size, worldid = -1, interiorid = -1, playerid = -1_)`
* `CreateDynamicCylinder(_Float:x, Float:y, Float:minz, Float:maxz, Float:size, worldid = -1, interiorid = -1, playerid = -1_)`
* CreateDynamicSphere(`_Float:x, Float:y, Float:z, Float:size, worldid = -1, interiorid = -1, playerid = -1_`)
* CreateDynamicRectangle(_Float:minx, Float:miny, Float:maxx, Float:maxy, worldid = -1, interiorid = -1, playerid = -1_)
* **CreateDynamicCuboid**`(_Float:minx, Float:miny, Float:minz, Float:maxx, Float:maxy, Float:maxz, worldid = -1, interiorid = -1, playerid = -1_)`
* **CreateDynamicPolygon**`(_Float:points[], Float:minz = -FLOAT_INFINITY, Float:maxz = FLOAT_INFINITY, maxpoints = sizeof points, worldid = -1, interiorid = -1, playerid = -1_)`
* DestroyDynamicArea(_areaid_)
* IsValidDynamicArea(_areaid_)
* GetDynamicPolygonPoints(_areaid, Float:points[], maxpoints = sizeof points_)
* GetDynamicPolygonNumberPoints(_areaid_)
* TogglePlayerDynamicArea(_playerid, areaid, toggle_)
* TogglePlayerAllDynamicAreas(_playerid, toggle_)
* IsPlayerInDynamicArea(_playerid, areaid, recheck = 0_)
* IsPlayerInAnyDynamicArea(_playerid, recheck = 0_)
* IsAnyPlayerInDynamicArea(_areaid, recheck = 0_)
* IsAnyPlayerInAnyDynamicArea(_recheck = 0_)
* GetPlayerDynamicAreas(_playerid, areas[], maxareas = sizeof areas_)
* GetPlayerNumberDynamicAreas(_playerid_)
* IsPointInDynamicArea(_areaid, Float:x, Float:y, Float:z_)
* IsPointInAnyDynamicArea(_Float:x, Float:y, Float:z_)
* GetDynamicAreasForPoint(_Float:x, Float:y, Float:z, areas[], maxareas = sizeof areas_)
* GetNumberDynamicAreasForPoint(_Float:x, Float:y, Float:z_)
* AttachDynamicAreaToObject(_areaid, objectid, type = STREAMER_OBJECT_TYPE_DYNAMIC, playerid = INVALID_PLAYER_ID_)
* AttachDynamicAreaToPlayer(_areaid, playerid_)
* AttachDynamicAreaToVehicle(_areaid, vehicleid_)