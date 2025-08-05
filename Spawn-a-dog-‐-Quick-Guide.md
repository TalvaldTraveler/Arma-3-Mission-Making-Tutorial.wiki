To spawn a hound into a mission and follow a unit as a Zeus, just past this code into the unit's init-field.


```
if (not local this) exitWith();
_hound = createAgent ["Alsatian_Sandblack_F", getPosATL this, [], 5, "NONE"];

_hound setVariable ["BIS_fnc_animalBehaviour_disable", true, true];

_hound playMove "Dog_Run";

[_hound, this] spawn {
params ["_hound", "_handler"];
while { sleep 5; alive _hound } do
{
_hound moveTo getPosATL _handler;
};
};

```

Then, save the unit as a composition. Now, you can spawn this composition, and when it spawns, the dog will also spawn with the code
(Just remember to delete this unit from the mission map)!