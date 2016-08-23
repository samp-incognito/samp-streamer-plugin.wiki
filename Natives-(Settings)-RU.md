[Главная](Главная) ▸ [Функции](Функции) ▸ **Настройки**

> Страница находится в стадии перевода.

#### <a name="Streamer_GetTickRate">Streamer_GetTickRate`()`</a>
>* **Параметры:**
>    * Нет.
>* **Возвращаемые значения:**
>    * Частота обновления.

Получает текущую частоту обновления.

***

#### <a name="Streamer_SetTickRate">Streamer_SetTickRate`(rate)`</a>
>* **Параметры:**
>    * `rate`: Частота обновления.
>* **Возвращаемые значения:**
>    * `0` в случае неудачи, `1` в случае успеха.

Изменяет текущую частоту обновления.
* По умолчанию: `50`.
* Частота обновления не является какой-то конкретной единицей измерения времени и меняется в зависимости от мощности процессора сервера.

***

#### <a name="Streamer_GetMaxItems">Streamer_GetMaxItems`(type)`</a>
>* **Параметры:**
>    * `type`: [Тип элемента](Определения#item-types).
>* **Возвращаемые значения:**
>    * Максимальное количество (лимит) элементов данного типа.

Получает максимальное количество элементов указанного типа, которое может быть создано с использованием функций плагина.

***

#### <a name="Streamer_SetMaxItems">Streamer_SetMaxItems`(type, items)`</a>
>* **Параметры:**
>    * `type`: [Тип элемента](Определения#item-types).
>    * `items`: Лимит элементов (`-1` для неограниченного количества).
>* **Возвращаемые значения:**
>    * `0` в случае неудачи, `1` в случае успеха.

Изменяет максимальное количество для элементов указанного типа, которое может быть создано с использованием функций плагина.

* По умолчанию, ограничения нет (`-1`).

***

#### <a name="Streamer_GetVisibleItems">Streamer_GetVisibleItems`(type, playerid = -1)`</a>
>* **Параметры:**
>    * `type`: [Тип элемента](Определения#item-types).
>    * `playerid`: ID игрока.
>* **Возвращаемые значения:**
>    * Количество видимых элементов.

Получает текущее количество видимых элементов указанного типа и игрока.

***

#### <a name="Streamer_SetVisibleItems">Streamer_SetVisibleItems`(type, items, playerid = -1)`</a>
>* **Параметры:**
>    * `type`: [Тип элемента](Определения#item-types).
>    * `items`: Количество видимых элементов.
>    * `playerid`: ID игрока.
>* **Возвращаемые значения:**
>    * `0` в случае неудачи, `1` в случае успеха.

Изменяет количество видимых элементов указанного типа для игрока

* Стандартные значения:
    * Объекты: 500
    * Пикапы: 4096
    * Иконки карты: 100
    * Текстовые 3D лейблы: 1024
* Эта функция **не может** быть использована с чекпоинтами, гоночными чекпоинтами, или зонами.

***

#### <a name="Streamer_GetRadiusMultiplier">Streamer_GetRadiusMultiplier`(type, &Float:multiplier, playerid = -1)`</a>
>* **Параметры:**
>    * `type`: [Тип элемента](Определения#item-types).
>    * `multiplier`: Коэффициент.
>    * `playerid`: ID игрока.
>* **Возвращаемые значения:**
>    * `0` on failure, `1` on success.

Получает текущий коэффициент радиуса прорисовки для элементов указанного типа и игрока.

***

#### <a name="Streamer_SetRadiusMultiplier">Streamer_SetRadiusMultiplier`(type, Float:multiplier, playerid = -1)`</a>
>* **Параметры:**
>    * `type`: [Тип элемента](Определения#item-types).
>    * `multiplier`: Коэффициент.
>    * `playerid`: ID игрока.
>* **Возвращаемые значения:**
>    * `0` в случае неудачи, `1` в случае успеха.

Изменяет коэффициент радиуса прорисовки для указанного типа элементов и игрока.
* По умолчанию, коэффициент равен `1.0` для всех игроков.
* К примеру, коэффициент 0.5 уменьшит радиус прорисовки всех объектов в два раза.
Эта функция требует того, чтобы игрок был вдвое ближе, чем обычно, перед тем как объект будет отображён.

***

#### <a name="Streamer_GetTypePriority">Streamer_GetTypePriority`(types[], maxtypes = sizeof types)`</a>
>* **Параметры:**
>    * `types`: Массив со списком [типов элементов](Определения#item-types).
>    * `maxtypes`: Размер массива `types` (должен быть равным [`STREAMER_MAX_TYPES`](Определения#miscellaneous)).
>* **Возвращаемые значения:**
>    * `0` в случае неудачи, `1` в случае успеха.

Получает приоритет для указанных типов элементов (порядок, согласно которому элементы будут появляться).

***

#### <a name="Streamer_SetTypePriority">Streamer_SetTypePriority`(const types[], maxtypes = sizeof types)`</a>
>* **Параметры:**
>    * `types`: Массив со списком [типов элементов](Определения#item-types).
>    * `maxtypes`: Размер массива `types` (должен быть равным [`STREAMER_MAX_TYPES`](Определения#miscellaneous)).
>* **Возвращаемые значения:**
>    * `0` в случае неудачи, `1` в случае успеха.

Изменяет приоритет для указанных типов элементов (порядок, согласно которому элементы будут появляться).
* По умолчанию, порядок следующий: зоны, объекты, чекпоинты, гоночные чекпоинты, иконки карты, текстовые 3D лейблы, пикапы.

***

#### <a name="Streamer_GetCellDistance">Streamer_GetCellDistance`(&Float:distance)`</a>
>* **Параметры:**
>    * `distance`: Дистанция ячейки.
>* **Возвращаемые значения:**
>    * `0` в случае неудачи, `1` в случае успеха.

Получает текущую дистанцию ячейки.

***

#### <a name="Streamer_SetCellDistance">Streamer_SetCellDistance`(Float:distance)`</a>
>* **Параметры:**
>    * `distance`: The cell distance.
>* **Возвращаемые значения:**
>    * `0` в случае неудачи, `1` в случае успеха.

Изменяет текущую дистанцию ячейки.
* Значение по умолчанию: `600.0`.
* This value is used to determine whether or not an item needs to be put in a cell for spatial indexing purposes. If an item's streaming distance (or, in the case of areas, an item's size) exceeds that of the cell distance, it will be streamed from any point on the map.
* For example, if a map icon's streaming distance is set to 100.0, it will only be visible if the player is in the same cell as the map icon or in an adjacent cell (assuming the default cell distance of 600.0 has not been changed). However, if the map icon's streaming distance is set to 1000.0, it will be visible no matter where the player is.
* In most cases, this value should not be changed. A reason to increase the cell distance would be if there are large numbers of items with streaming distances that exceed 600.0, but the scripter still desires to keep them within cells to benefit from spatial indexing.
* The cell size might need to be adjusted as well. See the documentation for [`Streamer_SetCellSize`](#Streamer_SetCellSize).
* This native rebuilds the grid, so use it only when necessary.

***

#### <a name="Streamer_GetCellSize">Streamer_GetCellSize`(&Float:size)`</a>
>* **Параметры:**
>    * `size`: The cell size.
>* **Возвращаемые значения:**
>    * `0` on failure, `1` on success.

Gets the current cell size.

***

#### <a name="Streamer_SetCellSize">Streamer_SetCellSize`(Float:size)`</a>
>* **Параметры:**
>    * `size`: The cell size.
>* **Возвращаемые значения:**
>    * `0` on failure, `1` on success.

Sets the current cell size.
* Default: 300.0
* This value determines the size of each cell in the grid.
* In most cases, this value should not be changed. A reason to increase the cell size would be if the cell distance has changed. See the documentation for [`Streamer_SetCellDistance`](#Streamer_SetCellDistance).
* A good cell size is approximately half of the cell distance.
* The larger the cell size is, the less efficient the grid will become at spatial indexing.
* This native rebuilds the grid, so use it only when necessary.

***

#### <a name="Streamer_ToggleErrorCallback">Streamer_ToggleErrorCallback`(toggle)`</a>
>* **Параметры:**
>    * `toggle`: `0` to turn off, `1` to turn on.
>* **Возвращаемые значения:**
>    * `0` on failure, `1` on success.

Toggles the error callback ([`Streamer_OnPluginError`](Callbacks)).
* If the error callback is enabled, the script will be able to handle all error messages as soon as they occur.
* This could be particularly useful in combination with the `PrintAmxBacktrace` native provided by the CrashDetect plugin, which would allow the script to pinpoint exactly where the error occurred.
* While the error callback is enabled, no messages will be printed by the plugin, but they will be passed to the callback.

***

#### <a name="Streamer_ToggleItemStatic">Streamer_ToggleItemStatic`(type, id, toggle)`</a>
>* **Параметры:**
>    * `type`: The [item type](Definitions#item-types).
>    * `id`: The item ID.
>    * `toggle`: `0` to turn off, `1` to turn on.
>* **Возвращаемые значения:**
>    * `0` on failure, `1` on success.

Toggles whether an item is _static_.
* If the item is static, all distance checks will be omitted, and the item will take priority over non-static items.
* This has the same effect as specifying a negative streaming distance. When this is turned on, the item's streaming distance will change to a negative value. When it is turned off, the item's streaming distance will be restored.

***

#### <a name="Streamer_IsToggleItemStatic">Streamer_IsToggleItemStatic`(type, id)`</a>
>* **Параметры:**
>    * `type`: The [item type](Definitions#item-types).
>    * `id`: The item ID.
>* **Возвращаемые значения:**
>    * `0` or `1`.

Returns whether [`Streamer_ToggleItemStatic`](#Streamer_ToggleItemStatic) is turned on.

***

#### <a name="Streamer_ToggleItemAntiAreas">Streamer_ToggleItemAntiAreas`(type, id, toggle)`</a>
>* **Параметры:**
>    * `type`: The [item type](Definitions#item-types).
>    * `id`: The item ID.
>    * `toggle`: `0` to turn off, `1` to turn on.
>* **Возвращаемые значения:**
>    * `0` on failure, `1` on success.

Toggles whether the per-item area functionality (used via the `areaid` or `areas` parameters) is used to _exclude_ items from being streamed if they are within the areas specified.

***

#### <a name="Streamer_IsToggleItemAntiAreas">Streamer_IsToggleItemAntiAreas`(type, id)`</a>
>* **Параметры:**
>    * `type`: The [item type](Definitions#item-types).
>    * `id`: The item ID.
>* **Возвращаемые значения:**
>    * `0` or `1`.

Returns whether [`Streamer_ToggleItemAntiAreas`](#Streamer_ToggleItemAntiAreas) is turned on.

***

#### <a name="Streamer_IsToggleErrorCallback">Streamer_IsToggleErrorCallback`()`</a>
>* **Параметры:**
>    * None.
>* **Возвращаемые значения:**
>    * `0` or `1`.

Returns whether [`Streamer_ToggleErrorCallback`](#Streamer_ToggleErrorCallback) is enabled.