[Home](Home) ▸ [Natives](Natives) ▸ **Updates**

#### <a name="Streamer_ProcessActiveItems">Streamer_ProcessActiveItems`()`</a>
>* **Parameters:**
>    * None.
>* **Returns:**
>    * Always `1`.

Updates any item that is currently _active_ (that is, moving or attached), including:
* Moving and attached objects.
* Attached areas and 3D text labels.

***

#### <a name="Streamer_ToggleIdleUpdate">Streamer_ToggleIdleUpdate`(playerid, toggle)`</a>
>* **Parameters:**
>    * `playerid`: The player ID.
>    * `toggle`: `0` to turn off, `1` to turn on.
>* **Returns:**
>    * `0` on failure, `1` on success.

Toggles whether updates are issued while the player is idle.
* By default, this is turned off.

***

#### <a name="Streamer_IsToggleIdleUpdate">Streamer_IsToggleIdleUpdate`(playerid)`</a>
>* **Parameters:**
>    * `playerid`: The player ID.
>* **Returns:**
>    * `0` or `1`.

Returns whether [`Streamer_ToggleIdleUpdate`](#user-content-Streamer_ToggleIdleUpdate) is enabled for the player.

***

#### <a name="Streamer_ToggleCameraUpdate">Streamer_ToggleCameraUpdate`(playerid, toggle)`</a>
>* **Parameters:**
>    * `playerid`: The player ID.
>    * `toggle`: `0` to turn off, `1` to turn on.
>* **Returns:**
>    * `0` on failure, `1` on success.

Toggles whether updates are based on the player's current camera position rather than the player's current world position.
* By default, this is turned off.

***

#### <a name="Streamer_IsToggleCameraUpdate">Streamer_IsToggleCameraUpdate`(playerid)`</a>
>* **Parameters:**
>    * `playerid`: The player ID.
>* **Returns:**
>    * `0` or `1`.

Returns whether [`Streamer_ToggleCameraUpdate`](#user-content-Streamer_ToggleCameraUpdate) is enabled for the player.

***

#### <a name="Streamer_ToggleItemUpdate">Streamer_ToggleItemUpdate`(playerid, type, toggle)`</a>
>* **Parameters:**
>    * `playerid`: The player ID.
>    * `type`: The [item type](Definitions#item-types).
>    * `toggle`: `0` to turn off, `1` to turn on.
>* **Returns:**
>    * `0` on failure, `1` on success.

Toggles whether updates are issued for the specified player and item type.
* By default, every item type is turned on, except for NPCs.

***

#### <a name="Streamer_IsToggleItemUpdate">Streamer_IsToggleItemUpdate`(playerid, type)`</a>
>* **Parameters:**
>    * `playerid`: The player ID.
>    * `type`: The [item type](Definitions#item-types).
>* **Returns:**
>    * `0` or `1`.

Returns whether [`Streamer_ToggleItemUpdate`](#user-content-Streamer_ToggleItemUpdate) is enabled for the specified player and item type.

***

#### <a name="Streamer_GetLastUpdateTime">Streamer_GetLastUpdateTime`(&Float:time)`</a>
>* **Parameters:**
>    * `time`: The last automatic update time.
>* **Returns:**
>    * Always `1`.

Stores the time taken by the last automatic update as a float in milliseconds.

***

#### <a name="Streamer_Update">Streamer_Update`(playerid, type = -1)`</a>
>* **Parameters:**
>    * `playerid`: The player ID.
>    * `type`: The [item type](Definitions#item-types).
>* **Returns:**
>    * `0` on failure, `1` on success.

Issues an update for the player.
* Optionally, an item type may be specified.

***

#### <a name="Streamer_UpdateEx">Streamer_UpdateEx`(playerid, Float:x, Float:y, Float:z, worldid = -1, interiorid = -1, type = -1, compensatedtime = -1, freezeplayer = 1)`</a>
>* **Parameters:**
>    * `playerid`: The player ID.
>    * `x`: The game world X coordinate.
>    * `y`: The game world Y coordinate.
>    * `z`: The game world Z coordinate.
>    * `worldid`: The virtual world ID.
>    * `interiorid`: The interior ID.
>    * `type`: The [item type](Definitions#item-types).
>    * `compensatedtime`: The compensated time in milliseconds (see below).
>    * `freezeplayer`: `0` to turn off, `1` to turn on (see below).
>* **Returns:**
>    * `0` on failure, `1` on success.

Issues an update for the player at a specific position.
* This can be used to preload items before setting the player's position or to stream items under `OnPlayerRequestClass`.
* Optionally, a virtual world, interior, and item type may be specified.
* If `compensatedtime` is set to a positive number, it can be used to specify how long, in milliseconds, future automatic updates will be paused for the player. During this time, the player's controls will be disabled (assuming `freezeplayer` is set to `1`), and the player's position will also be set to the new coordinates.