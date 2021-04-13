[Home](Home) ▸ **Enum**

    enum
    {
        E_STREAMER_AREA_ID,
        E_STREAMER_ATTACHED_OBJECT,
        E_STREAMER_ATTACHED_PLAYER,
        E_STREAMER_ATTACHED_VEHICLE,
        E_STREAMER_ATTACH_OFFSET_X,
        E_STREAMER_ATTACH_OFFSET_Y,
        E_STREAMER_ATTACH_OFFSET_Z,
        E_STREAMER_ATTACH_R_X,
        E_STREAMER_ATTACH_R_Y,
        E_STREAMER_ATTACH_R_Z,
        E_STREAMER_ATTACH_X,
        E_STREAMER_ATTACH_Y,
        E_STREAMER_ATTACH_Z,
        E_STREAMER_COLOR,
        E_STREAMER_DRAW_DISTANCE,
        E_STREAMER_EXTRA_ID,
        E_STREAMER_HEALTH,
        E_STREAMER_INTERIOR_ID,
        E_STREAMER_INVULNERABLE,
        E_STREAMER_MAX_X,
        E_STREAMER_MAX_Y,
        E_STREAMER_MAX_Z,
        E_STREAMER_MIN_X,
        E_STREAMER_MIN_Y,
        E_STREAMER_MIN_Z,
        E_STREAMER_MODEL_ID,
        E_STREAMER_MOVE_R_X,
        E_STREAMER_MOVE_R_Y,
        E_STREAMER_MOVE_R_Z,
        E_STREAMER_MOVE_SPEED,
        E_STREAMER_MOVE_X,
        E_STREAMER_MOVE_Y,
        E_STREAMER_MOVE_Z,
        E_STREAMER_NEXT_X,
        E_STREAMER_NEXT_Y,
        E_STREAMER_NEXT_Z,
        E_STREAMER_PLAYER_ID,
        E_STREAMER_PRIORITY,
        E_STREAMER_ROTATION,
        E_STREAMER_R_X,
        E_STREAMER_R_Y,
        E_STREAMER_R_Z,
        E_STREAMER_SIZE,
        E_STREAMER_STREAM_DISTANCE,
        E_STREAMER_STYLE,
        E_STREAMER_SYNC_ROTATION,
        E_STREAMER_TEST_LOS,
        E_STREAMER_TYPE,
        E_STREAMER_WORLD_ID,
        E_STREAMER_X,
        E_STREAMER_Y,
        E_STREAMER_Z
    }

## Notes
- These values are intended to be used with the [Data Manipulation](Natives-(Data-Manipulation)) natives (some examples are on that page).
- `E_STREAMER_CUSTOM(x)` (where `x` is the unique ID) can also be be used to store multiple "extra IDs" (and can be used as an alternative to `E_STREAMER_EXTRA_ID`). Here is an example:
  ```pawn
  Streamer_SetIntData(STREAMER_TYPE_OBJECT, objectid, E_STREAMER_CUSTOM(100), 55);
  ```
  - Note that the ID (`100`) must be unique. This can be checked beforehand with `Streamer_HasIntData`.
- Both `E_STREAMER_CUSTOM_ID(x)` and `E_STREAMER_EXTRA_ID` can be used with either integers or arrays, meaning that either a single value or multiple values can be stored.