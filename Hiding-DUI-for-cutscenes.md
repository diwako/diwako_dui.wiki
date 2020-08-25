It is possible to hide DUI during gameplay for cutscene reasons or otherwise.

The variable `diwako_dui_main_toggled_off` is used for the built in toggle feature. Normally this variable is used by the keybind to toggle the visibility of DUI. Thus mission makers should be aware that players that have said keybind bound, can just re-enable the UI during this timespan.

Recommended example:
```sqf
// this script needs to run on the machine that is viewing a cutscene!

// get current state of variable, missionNameSpace used to catch error when machine is not running DUI
private _state = missionNameSpace getVariable ["diwako_dui_main_toggled_off", false];

// time in seconds when ui should be re-enabled
private _wait = 10;

// hide DUI, just setting this variable is enough
diwako_dui_main_toggled_off = true;

[{
    // _this is the boolean that was retrieved using missionNameSpace
    // this will ensure the same value that was set before the cutscene is being set again
    // there are players that prefer having DUI hidden as the default value
    diwako_dui_main_toggled_off = _this;
}, _state, _wait] call CBA_fnc_waitAndExecute;
```