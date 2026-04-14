By default, DUI offers 5 colours for Arma 3's team system. While this is already very customizable with colour presets and custom colours per team, it does not allow you to freely set the team colour of an individual unit. Some users asked for support for more than the 5 team colours provided by default.

Beginning with version 1.12.5, it is possible to set custom colours for a unit independent of the default team system. This allows mission makers or modders to create their own team management frameworks separate from Arma's default 5 team colours.

To set a colour for a unit, you only need to set the RGB and hex colour values using `setVariable`. The RGB colour is used for icons (such as on the radar), while the hex colour code is used for text (such as in the namelist and name tags). Note that for the RGB colour you must only use RGB values - that means 3 numbers in the array, not 4.

Example:

```sqf
// possible since 1.12.5
private _colour = [1, 0, 1]; // red as an example
player setVariable ["dui_customRGBColor", _colour, true];
player setVariable ["dui_customHexColor", _colour call BIS_fnc_colorRGBtoHTML, true];

// possible since 1.12.10
player setVariable ["dui_customInfoHexColor", _color call BIS_fnc_colorRGBtoHTML, true];
```

That is all there is to it. Note the `BIS_fnc_colorRGBtoHTML` function call, which converts the RGB colour into a hex colour code.

Since version 1.12.10 it is possible to set overrides for the [custom UI component for name tags](https://github.com/diwako/diwako_dui/wiki/Custom-unit-specific-(group)-names-and-information#custom-information-for-name-tags). This override will take full priority of the component's color be it for group members, dead/unconscious, or units outside your group.

### Advanced example

And for a fun example, random colours ever 0.5 seconds.

```sqf
[{
    params ["", "_pfhHandle"];
    if !(alive player) exitWith {
        [_pfhHandle] call CBA_fnc_removePerFrameHandler;
    };
    private _color = [random 1, random 1, random 1];
    player setVariable ["dui_customRGBColor", _color, true];
    player setVariable ["dui_customHexColor", _color call BIS_fnc_colorRGBtoHTML, true];
    player setVariable ["dui_customInfoHexColor", _color call BIS_fnc_colorRGBtoHTML, true];
}, 0.5] call CBA_fnc_addPerFrameHandler;
```