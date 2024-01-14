To get a hound to spawn into a mission and follow a unit, just past this code into the unit's init-field.

`_hound = createAgent ["Alsatian_Sandblack_F", getPosATL this, [], 5, "NONE"];` 
`_hound setVariable ["BIS_fnc_animalBehaviour_disable", true, true];  `
`_hound playMove "Dog_Run";`

`[_hound, this] spawn { `
` params ["_hound", "_handler"];  `
` while { sleep 5; alive _hound } do `
` { `
`  _hound moveTo getPosATL _handler; `
` }; `
`};`