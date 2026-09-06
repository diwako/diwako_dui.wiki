In the radar module it is possible to implement your own sorting algorithm for the namelist.

## Custom sorting function

In order to activate the sorting, choose the sorting option "Custom" in the radar module CBA settings. The internal value of it is `diwako_dui_radar_sortType = "custom"`. Also keep in mind `diwako_dui_radar_sortType` is a global setting!

DUI will look into the `missionNamespace` variable `diwako_dui_radar_customSort` if a custom sorting function is defined. As return value DUI expects an array of units and will display them in the order of appearance.

Example for a sorting algorithm:
```sqf
diwako_dui_radar_customSort = {
    // _grp: array of units that needs sorting (careful SQL could be removed from the array)
    // _player: the current unit the player is controling
    // DUI expects an array as return value. e.g. [_unit1, _unit2, etc]
    params ["_grp", "_player"];
    _grp = _grp apply { [_x getVariable ["ACE_Name", name _x], _x] };
    _grp sort false;
    _grp apply { _x select 1 };
};
```

If something else than code is found in the variable, DUI will not sort the names at all. If a wrong output format is found for the return value it will display a message using CBA notify and will not sort the names in the list.

## Custom namelist order

It is possible to tell DUI the priority of sorting the namelist without relying on a custom function, it is more limited, but often if you just want colors to be reordered it is enough.

The CBA namespace named `diwako_dui_radar_sortNamespace` is used to sort the list. First it will sort via color, the order is **ascending**, thus options with the lowest number takes priority. If there are collisions, such as multiple people with the same team color it will sort via rank, which also can be adjusted if needed.

You can set the values any time **after pre-init**, that is post-init, initPlayerLocal.sqf etc

**Make sure there are no numbers be reused in each category!** Color must not have the same number used, and rank must not have the same number used. It is fine if a color and rank have the same number.

```sqf
// default values
diwako_dui_radar_sortNamespace setVariable ["main", 4];
diwako_dui_radar_sortNamespace setVariable ["red", 0];
diwako_dui_radar_sortNamespace setVariable ["green", 1];
diwako_dui_radar_sortNamespace setVariable ["blue", 2];
diwako_dui_radar_sortNamespace setVariable ["yellow", 3];
diwako_dui_radar_sortNamespace setVariable ["PRIVATE", 6];
diwako_dui_radar_sortNamespace setVariable ["CORPORAL", 5];
diwako_dui_radar_sortNamespace setVariable ["SERGEANT", 4];
diwako_dui_radar_sortNamespace setVariable ["LIEUTENANT", 3];
diwako_dui_radar_sortNamespace setVariable ["CAPTAIN", 2];
diwako_dui_radar_sortNamespace setVariable ["MAJOR", 1];
diwako_dui_radar_sortNamespace setVariable ["COLONEL", 0];
```