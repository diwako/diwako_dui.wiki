# Custom unit names
Beginning with DUI version 1.9.0 a feature has been added which allows mission makers to change the shown unit name on namelist and nametags.

To do so, write the variable `diwako_dui_main_customName` directly onto the unit with the desired name.

Example:
```sqf
// change players name
player setVariable ["diwako_dui_main_customName", "Hans Wurst", true];
```

If you are using ACE and want a cohesive name change, you must overwrite the variable "ACE_name" on the unit. Do mind this variable is being set one frame AFTER the unit has initialized. It is recommended to set that variable 2 frames after the unit has been initialized or as an easier way 1 second after unit was initialized.

```sqf
// change players ACE name
player setVariable ["ACE_name", "Hans Wurst", true];
```

# Custom group names
With version 1.9.0 is it possible to give a unit a custom group name. It will then ignore the mission set or generated group name and use the custom one instead. For example this name will then be shown on a units DUI nametag.

```sqf
// change custom group name
player setVariable ["diwako_dui_nametags_customGroup", "The misfit squad", true];
```