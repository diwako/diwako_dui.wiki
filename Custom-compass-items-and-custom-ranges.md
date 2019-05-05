As of version 1.5.4 DUI supports custom compass items and custom ranges on them. The module this belongs to is the `radar` module.

With this update two new `missionNameSpace` variables were added, `diwako_dui_radar_compassWhitelist` and `diwako_dui_radar_oddDirectionCompasses`.

Both are being initialized during pre init, meaning they are available in post init, `init.sqf`, `initPlayerLocal.sqf`, `initServer.sqf` and any time after these are being run!


`diwako_dui_radar_compassWhitelist` is an array consisting out of strings. You can simply append (`pushBack` or `pushBackUnique`) this array at any time after pre init. This array __expects__ a string in all lower case!

`diwako_dui_radar_oddDirectionCompasses` is a namespace, meaning you read and add to it with the commands `getVariable` and `setVariable`. The namespace uses the compass item class name as _key_  and the value it is expecting is a number. If the compass item is not found, it is assumed the compass is using 360°.