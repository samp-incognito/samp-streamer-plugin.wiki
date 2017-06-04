[Home](Home) ▸ [Natives](Natives) ▸ **Settings**

#### <a name="Streamer_GetTickRate">Streamer_GetTickRate`()`</a>
>* **Parameters:**
>    * None.
>* **Returns:**
>    * The tick rate.

Gets the current global tick rate.

***

#### <a name="Streamer_SetTickRate">Streamer_SetTickRate`(rate)`</a>
>* **Parameters:**
>    * `rate`: The tick rate.
>* **Returns:**
>    * `0` on failure, `1` on success.

Sets the current global tick rate.
* Default: 50.
* This controls the frequency of pickup and actor streaming and callback execution.

***

#### <a name="Streamer_GetPlayerTickRate">Streamer_GetPlayerTickRate`(playerid)`</a>
>* **Parameters:**
>    * None.
>* **Returns:**
>    * The tick rate.

Gets the current tick rate for the specified player.

***

#### <a name="Streamer_SetPlayerTickRate">Streamer_SetPlayerTickRate`(playerid, rate)`</a>
>* **Parameters:**
>    * `rate`: The tick rate.
>* **Returns:**
>    * `0` on failure, `1` on success.

Sets the current tick rate for the specified player.
* Default: 50.
* This controls the frequency of all item updates.

***

#### <a name="Streamer_GetChunkTickRate">Streamer_GetChunkTickRate`(type, playerid = -1)`</a>
>* **Parameters:**
>    * `type`: The [item type](Definitions#item-types).
>    * `playerid`: The player ID.
>* **Returns:**
>    * The chunk tick rate.

Gets the current chunk tick rate for the specified item type and player.

***

#### <a name="Streamer_SetChunkTickRate">Streamer_SetChunkTickRate`(type, rate, playerid = -1)`</a>
>* **Parameters:**
>    * `type`: The [item type](Definitions#item-types).
>    * `rate`: The chunk tick rate.
>    * `playerid`: The player ID.
>* **Returns:**
>    * `0` on failure, `1` on success.

Sets the current chunk tick rate for the specified item type and player.
* Defaults:
    * Objects: `1`
    * Map Icons: `1`
    * 3D Text Labels: `1`
* This controls the frequency of all items streamed in chunks (objects, map icons, and 3D text labels).
* Use [Streamer_SetChunkSize](Natives-(Settings)#Streamer_SetChunkSize) to set the chunk size.

***

#### <a name="Streamer_GetChunkSize">Streamer_GetChunkSize`(type)`</a>
>* **Parameters:**
>    * `type`: The [item type](Definitions#item-types).
>* **Returns:**
>    * The chunk size.

Gets the current chunk size for the specified item type and player.

***

#### <a name="Streamer_SetChunkSize">Streamer_SetChunkSize`(type, size)`</a>
>* **Parameters:**
>    * `type`: The [item type](Definitions#item-types).
>    * `size`: The chunk size.
>* **Returns:**
>    * `0` on failure, `1` on success.

Sets the current chunk size for the specified item type.
* Defaults:
    * Objects: `100`
    * Map Icons: `100`
    * 3D Text Labels: `100`
* This controls how many items are processed on each chunk tick for all items streamed in chunks (objects, map icons, and 3D text labels).
* Use [Streamer_SetChunkTickRate](Natives-(Settings)#Streamer_SetChunkTickRate) to set the chunk tick rate.

***

#### <a name="Streamer_GetMaxItems">Streamer_GetMaxItems`(type)`</a>
>* **Parameters:**
>    * `type`: The [item type](Definitions#item-types).
>* **Returns:**
>    * The maximum item amount.

Gets the current maximum item amount (number of items that can be created with the plugin natives) for specified item type.

***

#### <a name="Streamer_SetMaxItems">Streamer_SetMaxItems`(type, items)`</a>
>* **Parameters:**
>    * `type`: The [item type](Definitions#item-types).
>    * `items`: The maximum item amount (-1 for no imposed limit).
>* **Returns:**
>    * `0` on failure, `1` on success.

Sets the current maximum item amount (number of items that can be created with the plugin natives) for the specified item type.
* By default, there is no imposed limit (-1).

***

#### <a name="Streamer_GetVisibleItems">Streamer_GetVisibleItems`(type, playerid = -1)`</a>
>* **Parameters:**
>    * `type`: The [item type](Definitions#item-types).
>    * `playerid`: The player ID.
>* **Returns:**
>    * The visible item amount.

Gets the current visible item amount (number of items that can be streamed) for the specified item type and player.

***

#### <a name="Streamer_SetVisibleItems">Streamer_SetVisibleItems`(type, items, playerid = -1)`</a>
>* **Parameters:**
>    * `type`: The [item type](Definitions#item-types).
>    * `items`: The visible item amount.
>    * `playerid`: The player ID.
>* **Returns:**
>    * `0` on failure, `1` on success.

Sets the current visible item amount (number of items that can be streamed) for the specified item type and player.
* Defaults:
    * Objects: `500`
    * Pickups: `4096`
    * Map Icons: `100`
    * 3D Text Labels: `1024`
* This native cannot be used with checkpoints, race checkpoints, or areas.

***

#### <a name="Streamer_GetRadiusMultiplier">Streamer_GetRadiusMultiplier`(type, &Float:multiplier, playerid = -1)`</a>
>* **Parameters:**
>    * `type`: The [item type](Definitions#item-types).
>    * `multiplier`: The float multiplier.
>    * `playerid`: The player ID.
>* **Returns:**
>    * `0` on failure, `1` on success.

Gets the current streaming radius multiplier for the specified item type and player.

***

#### <a name="Streamer_SetRadiusMultiplier">Streamer_SetRadiusMultiplier`(type, Float:multiplier, playerid = -1)`</a>
>* **Parameters:**
>    * `type`: The [item type](Definitions#item-types).
>    * `multiplier`: The float multiplier.
>    * `playerid`: The player ID.
>* **Returns:**
>    * `0` on failure, `1` on success.

Sets the current streaming radius multiplier for the specified item type and player.
* By default, the streaming radius multiplier is 1.0 for all players.
* For example, a radius multiplier of 0.5 will reduce the streaming radius of all items of the type specified by half. This will require the player to be twice as close as normal before the item will begin to stream.

***

#### <a name="Streamer_GetTypePriority">Streamer_GetTypePriority`(types[], maxtypes = sizeof types)`</a>
>* **Parameters:**
>    * `types`: The [item types](Definitions#item-types).
>    * `maxtypes`: The size of `types` (should be exactly equal to [`STREAMER_MAX_TYPES`](Definitions#miscellaneous)).
>* **Returns:**
>    * `0` on failure, `1` on success.

Gets the item type priority (order in which items will be streamed).

***

#### <a name="Streamer_SetTypePriority">Streamer_SetTypePriority`(const types[], maxtypes = sizeof types)`</a>
>* **Parameters:**
>    * `types`: The [item types](Definitions#item-types).
>    * `maxtypes`: The size of `types` (should be exactly equal to [`STREAMER_MAX_TYPES`](Definitions#miscellaneous)).
>* **Returns:**
>    * `0` on failure, `1` on success.

Sets the item type priority (order in which items will be streamed). 
* By default, the order is: areas, objects, checkpoints, race checkpoints, map icons, 3D text labels, pickups, and actors.

***

#### <a name="Streamer_GetCellDistance">Streamer_GetCellDistance`(&Float:distance)`</a>
>* **Parameters:**
>    * `distance`: The cell distance.
>* **Returns:**
>    * `0` on failure, `1` on success.

Gets the current cell distance.

***

#### <a name="Streamer_SetCellDistance">Streamer_SetCellDistance`(Float:distance)`</a>
>* **Parameters:**
>    * `distance`: The cell distance.
>* **Returns:**
>    * `0` on failure, `1` on success.

Sets the current cell distance.
* Default: `600.0`.
* This value is used to determine whether or not an item needs to be put in a cell for spatial indexing purposes. If an item's streaming distance (or, in the case of areas, an item's size) exceeds that of the cell distance, it will be streamed from any point on the map.
* For example, if a map icon's streaming distance is set to `100.0`, it will only be visible if the player is in the same cell as the map icon or in an adjacent cell (assuming the default cell distance of `600.0` has not been changed). However, if the map icon's streaming distance is set to `1000.0`, it will be visible no matter where the player is.
* In most cases, this value should not be changed. A reason to increase the cell distance would be if there are large numbers of items with streaming distances that exceed `600.0`, but the scripter still desires to keep them within cells to benefit from spatial indexing.
* The cell size might need to be adjusted as well. See the documentation for [`Streamer_SetCellSize`](#Streamer_SetCellSize).
* This native rebuilds the grid, so use it only when necessary.

***

#### <a name="Streamer_GetCellSize">Streamer_GetCellSize`(&Float:size)`</a>
>* **Parameters:**
>    * `size`: The cell size.
>* **Returns:**
>    * `0` on failure, `1` on success.

Gets the current cell size.

***

#### <a name="Streamer_SetCellSize">Streamer_SetCellSize`(Float:size)`</a>
>* **Parameters:**
>    * `size`: The cell size.
>* **Returns:**
>    * `0` on failure, `1` on success.

Sets the current cell size.
* Default: `300.0`.
* This value determines the size of each cell in the grid.
* In most cases, this value should not be changed. A reason to increase the cell size would be if the cell distance has changed. See the documentation for [`Streamer_SetCellDistance`](#Streamer_SetCellDistance).
* A good cell size is approximately half of the cell distance.
* The larger the cell size is, the less efficient the grid will become at spatial indexing.
* This native rebuilds the grid, so use it only when necessary.

***

#### <a name="Streamer_ToggleItemStatic">Streamer_ToggleItemStatic`(type, id, toggle)`</a>
>* **Parameters:**
>    * `type`: The [item type](Definitions#item-types).
>    * `id`: The item ID.
>    * `toggle`: `0` to turn off, `1` to turn on.
>* **Returns:**
>    * `0` on failure, `1` on success.

Toggles whether an item is _static_.
* If the item is static, all distance checks will be omitted, and the item will take priority over non-static items.
* This has the same effect as specifying a negative streaming distance. When this is turned on, the item's streaming distance will change to a negative value. When it is turned off, the item's streaming distance will be restored.

***

#### <a name="Streamer_IsToggleItemStatic">Streamer_IsToggleItemStatic`(type, id)`</a>
>* **Parameters:**
>    * `type`: The [item type](Definitions#item-types).
>    * `id`: The item ID.
>* **Returns:**
>    * `0` or `1`.

Returns whether [`Streamer_ToggleItemStatic`](#Streamer_ToggleItemStatic) is turned on.

***

#### <a name="Streamer_ToggleItemInvAreas">Streamer_ToggleItemInvAreas`(type, id, toggle)`</a>
>* **Parameters:**
>    * `type`: The [item type](Definitions#item-types).
>    * `id`: The item ID.
>    * `toggle`: `0` to turn off, `1` to turn on.
>* **Returns:**
>    * `0` on failure, `1` on success.

Toggles whether the per-item area functionality (used via the `areaid` or `areas` parameters) is used to _exclude_ items from being streamed if they are within the areas specified.

***

#### <a name="Streamer_IsToggleItemInvAreas">Streamer_IsToggleItemInvAreas`(type, id)`</a>
>* **Parameters:**
>    * `type`: The [item type](Definitions#item-types).
>    * `id`: The item ID.
>* **Returns:**
>    * `0` or `1`.

Returns whether [`Streamer_ToggleItemInvAreas`](#Streamer_ToggleItemInvAreas) is turned on.

***

#### <a name="Streamer_ToggleItemCallbacks">Streamer_ToggleItemCallbacks`(type, id, toggle)`</a>
>* **Parameters:**
>    * `type`: The [item type](Definitions#item-types).
>    * `id`: The item ID.
>    * `toggle`: `0` to turn off, `1` to turn on.
>* **Returns:**
>    * `0` on failure, `1` on success.

Toggles the callbacks ([`Streamer_OnItemStreamIn`](Callbacks) and [`Streamer_OnItemStreamOut`](Callbacks)) for the specified item.
* By default, this is turned off for each item.

***

#### <a name="Streamer_IsToggleItemCallbacks">Streamer_IsToggleItemCallbacks`(type, id)`</a>
>* **Parameters:**
>    * `type`: The [item type](Definitions#item-types).
>    * `id`: The item ID.
>* **Returns:**
>    * `0` or `1`.

Returns whether [`Streamer_ToggleItemCallbacks`](#Streamer_ToggleItemCallbacks) is enabled for the specified item.

***

#### <a name="Streamer_ToggleErrorCallback">Streamer_ToggleErrorCallback`(toggle)`</a>
>* **Parameters:**
>    * `toggle`: `0` to turn off, `1` to turn on.
>* **Returns:**
>    * `0` on failure, `1` on success.

Toggles the error callback ([`Streamer_OnPluginError`](Callbacks)).
* If the error callback is enabled, the script will be able to handle all error messages as soon as they occur.
* This could be particularly useful in combination with the `PrintAmxBacktrace` native provided by the CrashDetect plugin, which would allow the script to pinpoint exactly where the error occurred.
* While the error callback is enabled, no messages will be printed by the plugin, but they will be passed to the callback.

***

#### <a name="Streamer_IsToggleErrorCallback">Streamer_IsToggleErrorCallback`()`</a>
>* **Parameters:**
>    * None.
>* **Returns:**
>    * `0` or `1`.

Returns whether [`Streamer_ToggleErrorCallback`](#Streamer_ToggleErrorCallback) is enabled.


# Move paths
#### <a name="fcnpc_createmovepath">FCNPC_CreateMovePath`()`</a>
> * **Return values:**
>   * The function returns created move path id.

Creates new move path.

#### <a name="fcnpc_destroymovepath">FCNPC_DestroyMovePath`(pathid)`</a>
> * **Parameters:**
>   * `pathid`: The ID of the move path.
> * **Return values:**
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid move path id was given.

Destroys move path from the memory.

#### <a name="fcnpc_isvalidmovepath">FCNPC_IsValidMovePath`(pathid)`</a>
> * **Parameters:**
>   * `pathid`: The ID of the move path.
> * **Return values:**
>   * `1`: The function executed successfully. The move path is valid.
>   * `0`: The function failed to execute. An invalid move path id was given.

Checks whether a move path is valid.

#### <a name="fcnpc_addpointtopath">FCNPC_AddPointToPath`(pathid, Float:x, Float:y, Float:z)`</a>
> * **Parameters:**
>   * `pathid`: The ID of the move path.
>   * `Float:x`: The X coordinate to position the point at.
>   * `Float:y`: The Y coordinate to position the point at.
>   * `Float:z`: The Z coordinate to position the point at.
> * **Return values:**
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid move path id was given.

Adds point to the move path.

#### <a name="fcnpc_addpointstopath">FCNPC_AddPointsToPath`(pathid, Float:points[][3], const size = sizeof(points))`</a>
> * **Parameters:**
>   * `pathid`: The ID of the move path.
>   * `Float:points[][3]`: The array of the array of coordinate points.
>   * `size`: The size of the `points` array. Default is `sizeof(points)`.
> * **Return values:**
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid move path id was given.

Adds points to the move path.

#### <a name="fcnpc_addpointstopath2">FCNPC_AddPointsToPath2`(pathid, Float:points_x[], Float:points_y[], Float:points_z[], const size = sizeof(points_x))`</a>
> * **Parameters:**
>   * `pathid`: The ID of the move path.
>   * `Float:points_x[]`: The array of the X coordinate points.
>   * `Float:points_y[]`: The array of the Y coordinate points.
>   * `Float:points_z[]`: The array of the Z coordinate points.
>   * `size`: The size of the `points` arrays. Default is `sizeof(points_x)`.
> * **Return values:**
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid move path id was given.

Adds points to the move path.

#### <a name="fcnpc_removepointfrompath">FCNPC_RemovePointFromPath`(pathid, pointid)`</a>
> * **Parameters:**
>   * `pathid`: The ID of the move path.
>   * `pointid`: The ID of the move path point.
> * **Return values:**
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid move path id or point id was given.

Removes point from the move path.

#### <a name="fcnpc_isvalidmovepoint">FCNPC_IsValidMovePoint`(pathid, pointid)`</a>
> * **Parameters:**
>   * `pathid`: The ID of the move path.
>   * `pointid`: The ID of the move path point.
> * **Return values:**
>   * `1`: The function executed successfully. The move path point is valid.
>   * `0`: The function failed to execute. An invalid move path id or point id was given.

Checks whether a move path point is valid.

#### <a name="fcnpc_getmovepoint">FCNPC_GetMovePoint`(pathid, pointid, &Float:x, &Float:y, &Float:z)`</a>
> * **Parameters:**
>   * `pathid`: The ID of the move path.
>   * `pointid`: The ID of the move path point.
>   * `&Float:x`: The X coordinate to position the point at.
>   * `&Float:y`: The Y coordinate to position the point at.
>   * `&Float:z`: The Z coordinate to position the point at.
> * **Return values:**
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid move path id or point id was given.

Gets a move path point coordinates.

#### <a name="fcnpc_getnumbermovepoint">FCNPC_GetNumberMovePoint`(pathid)`</a>
> * **Parameters:**
>   * `pathid`: The ID of the move path.
> * **Return values:**
>   * `-1`: The function failed to execute. An invalid move path id was given.
>   * The number of the move points in the move path.

Gets the number of the move points in the move path.

#### <a name="fcnpc_gobymovepath">FCNPC_GoByMovePath`(npcid, pathid, type = MOVE_TYPE_AUTO, Float:speed = MOVE_SPEED_AUTO, bool:UseMapAndreas = false, Float:radius = 0.0, bool:setangle = true, Float:dist_offset = 0.0)`</a>
> * **Parameters:**
>   * `npcid`: The ID of the NPC
>   * `pathid`: The ID of the move path.
>   * `type`: The [type](./Definitions) of the move. Default is `MOVE_TYPE_AUTO`.
>   * `Float:speed`: The [speed](./Definitions) of the move. Default is `MOVE_SPEED_AUTO`.
>   * `bool:UseMapAndreas`: Use whether MapAndreas plugin for the getting Z coords while NPC is moving. Default is `false`.
>   * `Float:radius`: To change a position on the point at random offset. Default is `0.0`.
>   * `bool:setangle`: Change whether NPC angle while moving. Default is `true`.
>   * `Float:dist_offset`: The offset distance to the point. Default is `0.0`.
> * **Return values:**
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid move path id or point id was given.

Moves an NPC by the move path.