This quick guide will introduce you to the different variables and scripts who let you enable the function in this addon.

To enable the built in mod, no gps under water, create an initPlayerLocal.sqf-file inside your mission folder, if you don't have one already and add this line:

`[{(eyePos player select 2) < -0.5}, {call NGUW_fnc_blockingSignals;}] call CBA_fnc_waitUntilAndExecute;`

You can block/Jam a players GPS, UAV and Artillery Computer through three different variables, "TMAST_GPSjammed", "TMAST_GPSshadow" and "TMAST_GPSscintillation".

TMAST_GPSjammed is a boolen variable, so its values should either be true or false/nil. When a player or UAV has been given the variable with the value true, they will become jammed.

Example: To set a player as jammed, you could write the players variable name into the place where Target is placed.

`Target setVariable ["TMAST_GPSjammed", true, true];`

TMAST_GPSshadow is a variable which can have the values "Blocked", "Multipathing" or nil. When a player or UAV has been given the variable with the value "Blocked", their GPS will become blocked.

Example: To set all players as blocked, you could write the the setup like this:

`{_x setVariable ["TMAST_GPSshadow ", "Blocked", true]} forEach allPlayers;`

TMAST_GPSscintillation is a variable which can have the values "Blocked", "Multipathing" or nil. When a player or UAV has been given the variable with the value "Blocked", their GPS will become blocked.

Example: To set all players as blocked, you could write the the setup like this:

`{_x setVariable ["TMAST_GPSscintillation", "Blocked", true]} forEach allPlayers;`

You can shift a players GPS position through three different variables, "TMAST_GPSshadow", "TMAST_GPSscintillation" and "TMAST_GPShacked".


When a player or UAV has been given the variable TMAST_GPSshadow with the value "Multipathing", their GPS position will be shifted.
When adding the variable TMAST_GPSshadow with the value "Multipathing" to a target, one do also need to add the variable "TMAST_GPSLaggingData".

The variable "TMAST_GPSLaggingData" needs a array with two values. The first argument is the distance from the original position to the shifted visual position.
The second argument is the heading from the original position to the shifted visual position.

Example: If you want to add some multipathing to a player, you could write it like this:

`Target setVariable ["TMAST_GPSshadow", "Multipathing", true];`

`Target setVariable ["TMAST_GPSLaggingData", [100,45], true];`

Similarly with TMAST_GPSscintillation, if you want to add the variable TMAST_GPSscintillation to someone, with the value "Multipathing", you need to also add the variable TMAST_GPSLaggingData, with some values, to the target.


Then we have TMAST_GPShacked, this one can have the following values, "TargSpoofing", "LocSpoofing" and nil.

If you give a player the variable "TMAST_GPShacked", with the value "TargSpoofing", the GPS will follow a given object instead of the player.
So, if you are adding the variable "TMAST_GPShacked" to a player with the value "TargSpoofing", you also need to add the variable TMAST_GPSHackedData with the value of a object or location.

Example: If you want to add "TMAST_GPShacked" with the value "TargSpoofing" to a player, you could write it like this:

`Target setVariable ["TMAST_GPShacked", "TargSpoofing", true];`

`Target setVariable ["TMAST_GPSHackedData ", UAV_Target, true];`

_here UAV_Target is a variable name for a UAV I want the GPS to be set to_

The other value TMAST_GPShacked had was LocSpoofing, and this works more similarly to multipathing and will shift the shown gps position to another location instead of shifting the shown gps position to another object/location.
And like with the variables who did have the value multipathing, you do also need to add an extra variable with the values to decide the shifted position. This variable is called "TMAST_GPSSpoofedData", whos value should be an array consisting of two numbers. The first argument is the distance from the original position to the shifted position.  The second argument is the heading from the original position to the shifted position. 

Example: If you want to add "TMAST_GPShacked" with the value "LocSpoofing" to a player, you could write it like this:

`Target setVariable ["TMAST_GPShacked", "LocSpoofing", true];`

`Target setVariable ["TMAST_GPSSpoofedData", [45,100], true];`


Then we have the joker, the variable "TMAST_HideGPS", who will hide the GPS screen, but not the GPS coordinates. This variable is also an boolean, so the values should either be true or false. 

Example: If you want to hide the GPS screen for some reason, but let the players have the coordinates, time and direction. 

`Target setVariable ["TMAST_HideGPS", true, true];`


For how the GPS draw its priorities:

Are the player under water (If you have activated the No GPS Under Water Mod)

Are the player/UAV Jammed.

Are the player/UAV Blocked because Signal Shadow.

Are the player/UAV Blocked because Scintillation.

Should the GPS screen be hidden?

Are the player/UAV GPS position shifted because multipathing from Signal Shadow.

Are the player/UAV GPS position shifted because multipathing from Scintillation.

Are the player/UAV GPS position shifted because targeted spoofing from hacking.

Are the player/UAV GPS position shifted because shifted spoofing from hacking.

Nothing above? Run normally.
