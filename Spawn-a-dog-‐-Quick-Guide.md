To get a hound to spawn into a mission and follow a unit, just past this code into the unit's init-field.

`_hound = createAgent ["Alsatian_Sandblack_F", getPosATL this, [], 5, "NONE"];`

`_hound setVariable ["BIS_fnc_animalBehaviour_disable", true, true];  `

`_hound playMove "Dog_Run";`

`[_hound, this] spawn { `
`params ["_hound", "_handler"];  `
`while { sleep 5; alive _hound } do `
`{ `
`_hound moveTo getPosATL _handler; `
`}; `
`};`

To place down a unit with a dog under a mission, you need to create a unit in eden, and place this code inside it init-field. Then just save the unit as a composition, now you can spawn this composition and when its spawn, the dog going to spawn no with the code.