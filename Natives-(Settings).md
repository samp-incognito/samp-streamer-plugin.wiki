* [Streamer_GetTickRate](#Streamer_GetTickRate)
* [Streamer_SetTickRate](#Streamer_SetTickRate)
* [Streamer_GetMaxItems](#Streamer_GetMaxItems)
* [Streamer_SetMaxItems](#Streamer_SetMaxItems)
* [Streamer_GetVisibleItems](#Streamer_GetVisibleItems)
* [Streamer_SetVisibleItems](#Streamer_SetVisibleItems)
* [Streamer_GetRadiusMultiplier](#Streamer_GetRadiusMultiplier)
* [Streamer_SetRadiusMultiplier](#Streamer_SetRadiusMultiplier)
* [Streamer_GetCellDistance](#Streamer_GetCellDistance)
* [Streamer_SetCellDistance](#Streamer_SetCellDistance)
* [Streamer_GetCellSize](#Streamer_GetCellSize)
* [Streamer_SetCellSize](#Streamer_SetCellSize)
* [Streamer_ToggleErrorCallback](#Streamer_ToggleErrorCallback)
* [Streamer_IsToggleErrorCallback](#Streamer_IsToggleErrorCallback)

#### <a name="Streamer_GetTickRate">Streamer_GetTickRate()</a>
>* **Parameters:**
>    * None.
>* **Returns:**
>    * The tick rate.

Gets the current tick rate.

***

#### <a name="Streamer_SetTickRate">Streamer_SetTickRate(_rate_)</a>
>* **Parameters:**
>    * `rate`: The tick rate.
>* **Returns:**
>    * `0` on failure, `1` on success.

Sets the current tick rate.
* Default: 50.
* The tick rate does not represent any specific measurement of time and varies depending on the server's processing power. If items stream too slowly, lower the tick rate; if CPU usage gets too high, raise the tick rate.

***

#### <a name="Streamer_GetMaxItems">Streamer_GetMaxItems(_type_)</a>
>* **Parameters:**
>    * `type`: The item type.
>* **Returns:**
>    * The maximum item amount.

Gets the current maximum item amount (number of items that can be created with the plugin natives) for specified type.

***

#### <a name="Streamer_SetMaxItems">Streamer_SetMaxItems(_type, items_)</a>
>* **Parameters:**
>    * `type`: The item type.
>    * `items`: The maximum item amount.
>* **Returns:**
>    * `0` on failure, `1` on success.

Sets the current maximum item amount (number of items that can be created with the plugin natives) for specified type.
* By default, there is no imposed limit.

***

#### <a name="Streamer_GetVisibleItems">Streamer_GetVisibleItems(_type, playerid = -1_)</a>
>* **Parameters:**
>    * `type`: The item type.
>    * `playerid`: The player ID.
>* **Returns:**
>    * The visible item amount.

Gets the current visible item amount (number of items that can be streamed) for specified type and player.

***

#### <a name="Streamer_SetVisibleItems">Streamer_SetVisibleItems(_type, items, playerid = -1_)</a>
>* **Parameters:**
>    * `type`: The item type.
>    * `items`: The visible item amount.
>    * `playerid`: The player ID.
>* **Returns:**
>    * `0` on failure, `1` on success.

Sets the current visible item amount (number of items that can be streamed) for specified type and player.
* Defaults:
    * Objects: 500
    * Pickups: 4096
    * Map Icons: 100
    * 3D Text Labels: 1024
* This native cannot be used with checkpoints, race checkpoints, or areas.

***

#### <a name="Streamer_GetRadiusMultiplier">Streamer_GetRadiusMultiplier(_type, &Float:multiplier, playerid = -1_)</a>
>* **Parameters:**
>    * `type`: The item type.
>    * `multiplier`: The float multiplier.
>    * `playerid`: The player ID.
>* **Returns:**
>    * `0` on failure, `1` on success.

Gets the current streaming radius multiplier for specified type and player.

***

#### <a name="Streamer_SetRadiusMultiplier">Streamer_SetRadiusMultiplier(_type, Float:multiplier, playerid = -1_)</a>
>* **Parameters:**
>    * `type`: The item type.
>    * `multiplier`: The float multiplier.
>    * `playerid`: The player ID.
>* **Returns:**
>    * `0` on failure, `1` on success.

Gets the current streaming radius multiplier for specified type and player.
* By default, the streaming radius multiplier is 1.0 for all players.
* For example, a radius multiplier of 0.5 will reduce the streaming radius of all items of the type specified by half. This will require the player to be twice as close as normal before the item will begin to stream.

***

#### <a name="Streamer_GetCellDistance">Streamer_GetCellDistance(_&Float:distance_)</a>
>* **Parameters:**
>    * `distance`: The cell distance.
>* **Returns:**
>    * `0` on failure, `1` on success.

Gets the current cell distance.

***

#### <a name="Streamer_SetCellDistance">Streamer_SetCellDistance(_Float:distance_)</a>
>* **Parameters:**
>    * `distance`: The cell distance.
>* **Returns:**
>    * `0` on failure, `1` on success.

Sets the current cell distance.
* Default: 600.0.
* This value is used to determine whether or not an item needs to be put in a cell for spatial indexing purposes. If an item's streaming distance (or, in the case of areas, an item's size) exceeds that of the cell distance, it will be streamed from any point on the map.
* For example, if a map icon's streaming distance is set to 100.0, it will only be visible if the player is in the same cell as the map icon or in an adjacent cell (assuming the default cell distance of 600.0 has not been changed). However, if the map icon's streaming distance is set to 1000.0, it will be visible no matter where the player is.
* In most cases, this value should not be changed. A reason to increase the cell distance would be if there are large numbers of items with streaming distances that exceed 600.0, but the scripter still desires to keep them within cells to benefit from spatial indexing.
* The cell size might need to be adjusted as well. See the documentation for `Streamer_SetCellSize` below.
* This native rebuilds the grid, so use it only when necessary.

***

#### <a name="Streamer_GetCellSize">Streamer_GetCellSize(_&Float:size_)</a>
>* **Parameters:**
>    * `distance`: The cell size.
>* **Returns:**
>    * `0` on failure, `1` on success.

Gets the current cell size.

***

#### <a name="Streamer_SetCellSize">Streamer_SetCellSize(_Float:size_)</a>
>* **Parameters:**
>    * `distance`: The cell size.
>* **Returns:**
>    * `0` on failure, `1` on success.

Sets the current cell size.
* Default: 300.0
* This value determines the size of each cell in the grid.
* In most cases, this value should not be changed. A reason to increase the cell size would be if the cell distance has changed.
* A good cell size is approximately half of the cell distance.
* The larger the cell size is, the less efficient the grid will become at spatial indexing.
* This native rebuilds the grid, so use it only when necessary.

***

#### <a name="Streamer_ToggleErrorCallback">Streamer_ToggleErrorCallback(_toggle_)</a>
>* **Parameters:**
>    * `toggle`: `0` to turn off, `1` to turn on.
>* **Returns:**
>    * `0` on failure, `1` on success.

Toggles the error callback (`Streamer_OnPluginError`).
* If the error callback is enabled, the script will be able to handle all error messages as soon as they occur.
* This could be particularly useful in combination with the `PrintAmxBacktrace` native provided by the CrashDetect plugin, which would allow the script to pinpoint exactly where the error occurred.
* While the error callback is enabled, no messages will be printed by the plugin, but they will be passed to the callback.

***

#### <a name="Streamer_IsToggleErrorCallback">Streamer_IsToggleErrorCallback()</a>
>* **Parameters:**
>    * None.
>* **Returns:**
>    * `0` or `1`.

Returns whether the error callback (`Streamer_OnPluginError`) is enabled.