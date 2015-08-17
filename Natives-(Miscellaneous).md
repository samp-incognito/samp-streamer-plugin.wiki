[Home](Home) ▸ [Natives](Natives) ▸ **Miscellaneous**

#### <a name="Streamer_GetDistanceToItem">Streamer_GetDistanceToItem`(Float:x, Float:y, Float:z, type, STREAMER_ALL_TAGS id, &Float:distance, dimensions = 3)`</a>
>* **Parameters:**
>    * `x`: The game world X coordinate.
>    * `y`: The game world Y coordinate.
>    * `z`: The game world Z coordinate.
>    * `type`: The [item type](Definitions#item-types).
>    * `id`: The item ID.
>    * `data`: The stored distance.
>    * `dimensions`: The number of dimensions to be used in the distance calculation (`2` or `3`).
>* **Returns:**
>    * `0` on failure, `1` on success.

Gets the distance from a game world point to an item.

***

#### <a name="Streamer_ToggleStaticItem">Streamer_ToggleStaticItem`(type, STREAMER_ALL_TAGS id, toggle)`</a>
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

#### <a name="Streamer_IsToggleStaticItem">Streamer_IsToggleStaticItem`(type, STREAMER_ALL_TAGS id)`</a>
>* **Parameters:**
>    * `type`: The [item type](Definitions#item-types).
>    * `id`: The item ID.
>* **Returns:**
>    * `0` or `1`.

Returns whether [`Streamer_ToggleStaticItem`](#Streamer_ToggleStaticItem) is turned on.

***

#### <a name="Streamer_GetItemInternalID">Streamer_GetItemInternalID`(playerid, type, STREAMER_ALL_TAGS streamerid)`</a>
>* **Parameters:**
>    * `playerid`: The player ID.
>    * `type`: The [item type](Definitions#item-types).
>    * `streamerid`: The streamer ID.
>* **Returns:**
>    * The internal ID.

Returns the internal ID (assigned by the SA-MP server) from the specified player, item type, and streamer ID (assigned by the server plugin).

***

#### <a name="Streamer_GetItemStreamerID">Streamer_GetItemStreamerID`(playerid, type, internalid)`</a>
>* **Parameters:**
>    * `playerid`: The player ID.
>    * `type`: The [item type](Definitions#item-types).
>    * `internalid`: The internal ID.
>* **Returns:**
>    * The streamer ID.

Returns the streamer ID (assigned by the server plugin) from the specified player, item type, and internal ID (assigned by the SA-MP server).

***

#### <a name="Streamer_IsItemVisible">Streamer_IsItemVisible`(playerid, type, STREAMER_ALL_TAGS id)`</a>
>* **Parameters:**
>    * `playerid`: The player ID.
>    * `type`: The [item type](Definitions#item-types).
>    * `id`: The item ID.
>* **Returns:**
>    * `0` or `1`.

Returns whether an item is currently streamed in for the specified player and item type.

***

#### <a name="Streamer_DestroyAllVisibleItems">Streamer_DestroyAllVisibleItems`(playerid, type, serverwide = 1)`</a>
>* **Parameters:**
>    * `playerid`: The player ID.
>    * `type`: The [item type](Definitions#item-types).
>    * `serverwide`: `0` for the current script, `1` for all scripts.
>* **Returns:**
>    * `0` on failure, `1` on success.

Destroys all items streamed in for the specified player and item type.

***

#### <a name="Streamer_CountVisibleItems">Streamer_CountVisibleItems`(playerid, type, serverwide = 1)`</a>
>* **Parameters:**
>    * `playerid`: The player ID.
>    * `type`: The [item type](Definitions#item-types).
>    * `serverwide`: `0` for the current script, `1` for all scripts.
>* **Returns:**
>    * Number of visible items.

Counts all items streamed in for the specified player and item type.

***

#### <a name="Streamer_DestroyAllItems">Streamer_DestroyAllItems`(type, serverwide = 1)`</a>
>* **Parameters:**
>    * `type`: The [item type](Definitions#item-types).
>    * `serverwide`: `0` for the current script, `1` for all scripts.
>* **Returns:**
>    * `0` on failure, `1` on success.

Destroys all created items of the specified item type.

***

#### <a name="Streamer_CountItems">Streamer_CountItems`(type, serverwide = 1)`</a>
>* **Parameters:**
>    * `type`: The [item type](Definitions#item-types).
>    * `serverwide`: `0` for the current script, `1` for all scripts.
>* **Returns:**
>    * Number of created items.

Counts all created items of the specified item type.
* This differs from [`Streamer_GetUpperBound`](Natives-(Data-Manipulation)#Streamer_GetUpperBound) in that it returns the the number of items that have been created and not the highest ID. It should not be used for iteration purposes.