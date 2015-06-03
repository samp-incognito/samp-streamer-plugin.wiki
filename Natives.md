## Settings

#### Streamer_GetTickRate();
Gets current tick rate

#### Streamer_SetTickRate(rate);
Sets current tick rate
* Default: 50
* The tick rate does not represent any specific measurement of time and varies depending on the server's processing power. If items stream too slowly, lower the tick rate; if CPU usage gets too high, raise the tick rate.

#### Streamer_GetMaxItems(type);
Gets current maximum item amount (number of items that can be created with the plugin natives) for specified type

#### Streamer_SetMaxItems(type, items);
Sets current maximum item amount (number of items that can be created with the plugin natives) for specified type
* By default, there is no imposed limit.

#### Streamer_GetVisibleItems(type, playerid = -1);
Gets current visible item amount (number of items that can be streamed) for specified type and player

#### Streamer_SetVisibleItems(type, items, playerid = -1);
Sets current visible item amount (number of items that can be streamed) for specified type and player
* Defaults:
    * Objects: 500
    * Pickups: 4096
    * Map Icons: 100
    * 3D Text Labels: 1024
* This native cannot be used with checkpoints, race checkpoints, or areas.

#### Streamer_GetRadiusMultiplier(type, &Float:multiplier, playerid = -1);
Gets current streaming radius multiplier for specified type and player

#### Streamer_SetRadiusMultiplier(type, Float:multiplier, playerid = -1);
Gets current streaming radius multiplier for specified type and player
* By default, the streaming radius multiplier is 1.0 for all players.
* For example, a radius multiplier of 0.5 will reduce the streaming radius of all items of the type specified by half. This will require the player to be twice as close as normal before the item will begin to stream.

#### Streamer_GetCellDistance(&Float:distance);

#### Streamer_SetCellDistance(Float:distance);

#### Streamer_GetCellSize(&Float:size);

#### Streamer_SetCellSize(Float:size);

#### Streamer_ToggleErrorCallback(toggle);

#### Streamer_IsToggleErrorCallback();
## Updates

## Data Manipulation

## Miscellaneous

## Objects

## Pickups

## Checkpoints

## Race Checkpoints

## Map Icons

## 3D Text Labels

## Areas

## Extended