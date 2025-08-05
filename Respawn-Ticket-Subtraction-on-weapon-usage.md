Arma 3 do not have weapon class, in that sense that I can't just do something like this: 
`primaryWeapon player == smg;`

But, we can do something like this; 
`["arifle", primaryWeapon player] call BIS_fnc_inString;`

And if the weapon string name contains parts of the text "arifle", who most of the vanilla assault rifle has in its name, then this part will return true, similarly situation will we find also with the other weapon classes. This let us in a way check if a weapon are part of a weapon class. 

https://community.bistudio.com/wiki/BIS_fnc_inString

https://community.bistudio.com/wiki/Arma_3:_CfgWeapons_Weapons 

So, what we need now is to have a [onPlayerKilled.sqf](https://community.bistudio.com/wiki/Event_Scripts#onPlayerKilled.sqf) file inside your mission folder, so if you don't have one, create one! This file will be executed locally when the player gets killed.

<img width="1280" height="720" alt="Lysbilde1" src="https://github.com/user-attachments/assets/6309881a-9866-4b26-a167-62f79c594fc3" />
<img width="1280" height="720" alt="Lysbilde2" src="https://github.com/user-attachments/assets/6b04c0c5-71fa-4209-8f8c-da501baaab62" />
<img width="1280" height="720" alt="Lysbilde3" src="https://github.com/user-attachments/assets/28ba61e8-a0cc-4b83-9dbe-edfa4893d7ef" />
<img width="1280" height="720" alt="Lysbilde4" src="https://github.com/user-attachments/assets/2e929c76-2627-4959-9dcd-9250d3d33a8a" />

When you have created your sqf-file, open it. Here inside we are going to create a [switch](https://community.bistudio.com/wiki/switch). A switch is like a [if](https://community.bistudio.com/wiki/if) [then ](https://community.bistudio.com/wiki/then)statement, but its let us check for more situations in the same time, but in order.

```
switch (true) do
{
case (["arifle", primaryWeapon player] call BIS_fnc_inString): {};
case (["SMG", primaryWeapon player] call BIS_fnc_inString): {};
case (["LMG", primaryWeapon player] call BIS_fnc_inString): {[playerSide, -2] call BIS_fnc_respawnTickets};
case (["srifle", primaryWeapon player] call BIS_fnc_inString): {[playerSide, -1] call BIS_fnc_respawnTickets};
default {};
};
```
<img width="1280" height="720" alt="Lysbilde5" src="https://github.com/user-attachments/assets/f61f4ffb-2e51-48dc-95b1-8fc32f710af3" />


Here if the player has a primary weapon who has LMG in its string name, and they die, playerSide will get subtracted two tickets. And if they have a primary weapon who has the srifle in its string name, and they die, playerSide will get subtracted one ticket. Meanwhile SMG and arifle doesn't do anything here, and you can remove them.

But one thing, if you want the players to lose tickets for using sniper rifles, but not when they are using a specific sniper rifle, for exemple, "srifle_DMR_01_ACO_F", then you can insert this case into the switch statement over the "srifle" case. 


```
switch (true) do
{
case ("srifle_DMR_01_ACO_F" isEqualTo primaryWeapon player): {};
case (["arifle", primaryWeapon player] call BIS_fnc_inString): {};
case (["SMG", primaryWeapon player] call BIS_fnc_inString): {};
case (["LMG", primaryWeapon player] call BIS_fnc_inString): {[playerSide, -2] call BIS_fnc_respawnTickets};
case (["srifle", primaryWeapon player] call BIS_fnc_inString): {[playerSide, -1] call BIS_fnc_respawnTickets};
default {};
};
```

Since a switch statement will exit itself on the first statement who returns true here, therfore in this exemple players with the specefic sniper rifle/dmr will not lose a ticket, but other players using a diffrent sniper rifle will.

https://community.bistudio.com/wiki/isEqualTo

https://community.bistudio.com/wiki/BIS_fnc_respawnTickets 

***

> Basically, I can decide which weapons are the worse weapons and put them into a “group” that uses less tickets?

Yeah. If you want to create your own group to check for, you can do it like this. 
<img width="1280" height="720" alt="Lysbilde6" src="https://github.com/user-attachments/assets/b7afc5a8-be2c-4c03-b645-4bf1abd37238" />
<img width="1280" height="720" alt="Lysbilde7" src="https://github.com/user-attachments/assets/8c37803b-83fd-4d8e-9aa2-12cdabd2e946" />

https://community.bistudio.com/wiki/Arma_3:_CfgWeapons_Weapons 


```
switch (true) do
{
case (primaryWeapon player in ["Good Gun", "Good Gun 2", "Good Gun 3"]): {[playerSide, -1] call BIS_fnc_respawnTickets};
case (primaryWeapon player in ["Super Gun", "Super Gun 2", "Super Gun 3"]): {[playerSide, -2] call BIS_fnc_respawnTickets};
default {};
};
```

There is not always need for a bad gun group since you have alway the default case.

<img width="1280" height="720" alt="Lysbilde8" src="https://github.com/user-attachments/assets/bd2d1408-126e-469e-b1c6-d6940a4083db" />


***

The onPlayerKilled.sqf has some [parameters ](https://community.bistudio.com/wiki/params)who you can use, so I will just recommend to insert this line at the start of the file.

params ["_oldUnit", "_killer", "_respawn", "_respawnDelay"];

Now, we are going to create a [if](https://community.bistudio.com/wiki/if) [then ](https://community.bistudio.com/wiki/then)statement.

And the if is going to check for if the killer, who is designated inside the _killer parameter, is a player, with the [isPlayer ](https://community.bistudio.com/wiki/isPlayer)command.

And then inside then statement, you can subtract one more ticket for the player side (the killed player) for punishment for getting killed by an other player.

Like this:
`if (isPlayer _killer) then { [playerSide, -1] call BIS_fnc_respawnTickets};`

Or you could make it so the side of the player who get killed didn't lose a ticket:
`if (isPlayer _killer) then { [playerSide, 1] call BIS_fnc_respawnTickets};`

Or you could reward the killer by adding a ticket to the killer side. 
`if (isPlayer _killer) then { [side _killer, 1] call BIS_fnc_respawnTickets};`

 Remember, this ticket drain is on top of the one ticket drain of either on ticket lose on death or respawn! 

<img width="1280" height="720" alt="Lysbilde9" src="https://github.com/user-attachments/assets/93ad1be2-32e5-42c3-88f6-70aa4f7d59f9" />
