[Home](Home) ▸ [Natives](Natives) ▸ **Data Manipulation**

#### <a name="Streamer_GetFloatData">Streamer_GetFloatData(_type, STREAMER_ALL_TAGS id, data, &Float:result_)</a>
>* **Parameters:**
>    * `type`: The [item type](Definitions#item-types).
>    * `id`: The item ID.
>    * `data`: The item data (from the [enumerator](Enumerator)).
>    * `result`: The stored result.
>* **Returns:**
>    * `0` on failure, `1` on success.

Gets float data from an item.

***

#### <a name="Streamer_SetFloatData">Streamer_GetFloatData(_type, STREAMER_ALL_TAGS id, data, Float:value_)</a>
>* **Parameters:**
>    * `type`: The [item type](Definitions#item-types).
>    * `id`: The item ID.
>    * `data`: The item data (from the [enumerator](Enumerator)).
>    * `value`: The set value.
>* **Returns:**
>    * `0` on failure, `1` on success.

Sets float data for an item.

***

#### <a name="Streamer_GetIntData">Streamer_GetIntData(_type, STREAMER_ALL_TAGS id, data_)</a>
>* **Parameters:**
>    * `type`: The [item type](Definitions#item-types).
>    * `id`: The item ID.
>    * `data`: The item data (from the [enumerator](Enumerator)).
>* **Returns:**
>    * The integer data.

Gets integer data from an item.

***

#### <a name="Streamer_SetIntData">Streamer_SetIntData(_type, STREAMER_ALL_TAGS id, data, value_)</a>
>* **Parameters:**
>    * `type`: The [item type](Definitions#item-types).
>    * `id`: The item ID.
>    * `data`: The item data (from the [enumerator](Enumerator)).
>    * `value`: The set value.
>* **Returns:**
>    * `0` on failure, `1` on success.

Sets integer data for an item.

***

#### <a name="Streamer_GetArrayData">Streamer_GetArrayData(_type, STREAMER_ALL_TAGS id, data, dest[], maxdest = sizeof dest_)</a>
>* **Parameters:**
>    * `type`: The [item type](Definitions#item-types).
>    * `id`: The item ID.
>    * `data`: The item data (from the [enumerator](Enumerator)).
>    * `dest[]`: The stored array data.
>    * `maxdest[]`: The size of the stored array data (size of `dest` by default).
>* **Returns:**
>    * `0` on failure, `1` on success.

Gets array data for an item.

***

#### <a name="Streamer_SetArrayData">Streamer_SetArrayData(_type, STREAMER_ALL_TAGS id, data, dest[], maxdest = sizeof dest_)</a>
>* **Parameters:**
>    * `type`: The [item type](Definitions#item-types).
>    * `id`: The item ID.
>    * `data`: The item data (from the [enumerator](Enumerator)).
>    * `dest[]`: The set array data.
>    * `maxdest[]`: The size of the set array data (size of `dest` by default).
>* **Returns:**
>    * `0` on failure, `1` on success.

Sets array data for an item.

***

#### <a name="Streamer_IsInArrayData">Streamer_IsInArrayData(_type, STREAMER_ALL_TAGS id, data, value_)</a>
>* **Parameters:**
>    * `type`: The [item type](Definitions#item-types).
>    * `id`: The item ID.
>    * `data`: The item data (from the [enumerator](Enumerator)).
>    * `value`: The value to search in the array.
>* **Returns:**
>    * `0` or `1`.

Returns whether a value is in an array for an item.

***

#### <a name="Streamer_AppendArrayData">Streamer_AppendArrayData(_type, STREAMER_ALL_TAGS id, data, value_)</a>
>* **Parameters:**
>    * `type`: The [item type](Definitions#item-types).
>    * `id`: The item ID.
>    * `data`: The item data (from the [enumerator](Enumerator)).
>    * `value`: The value to append to the array.
>* **Returns:**
>    * `0` on failure, `1` on success.

Appends a value to an array for an item.

***

#### <a name="Streamer_RemoveArrayData">Streamer_RemoveArrayData(_type, STREAMER_ALL_TAGS id, data, value_)</a>
>* **Parameters:**
>    * `type`: The [item type](Definitions#item-types).
>    * `id`: The item ID.
>    * `data`: The item data (from the [enumerator](Enumerator)).
>    * `value`: The value to remove from the array.
>* **Returns:**
>    * `0` on failure, `1` on success.

Removes a value from an array for an item.

***

#### <a name="Streamer_GetUpperBound">Streamer_GetUpperBound(_type_)</a>
>* **Parameters:**
>    * `type`: The [item type](Definitions#item-types).
>* **Returns:**
>    * The upper bound.

Gets the upper bound (highest ID) for an item type.
* This differs from [`Streamer_CountItems`](Natives-(Miscellaneous)#Streamer_CountItems) in that it returns the highest ID and not just the number of items that have been created.
* This native is useful for iterating across all items.