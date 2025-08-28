So you want to create a situation where, when the players finish a [hold action](https://community.bistudio.com/wiki/BIS_fnc_holdActionAdd), an artillery strike will be called on their position. 

Our first step will be creating our artillery script.
This is going to be a [function](https://community.bistudio.com/wiki/Function) because we need to remote execute the script. The reason is that the [command](https://community.bistudio.com/wiki/doArtilleryFire) that triggers the artillery uses [local arguments](https://community.bistudio.com/wiki/Multiplayer_Scripting#Locality), meaning the unit being ordered must exist on the machine where the script is executed. At the same time, the hold action has only a local effect, which means the effect must either be global or sent to the machine where you want the action to take place.

So we're first going to create a folder inside our mission folder, this folder is going to be named Functions.
<img width="1000" height="452" alt="bilde" src="https://github.com/user-attachments/assets/b3b1284f-7c59-4c03-a3b4-2d2f720aaa6b" />

Then inside that folder, we're going to creat anoter folder. You can name it whatever you want, so long you rember that name. In this case, I will name it ArtyFunctions.
<img width="1000" height="452" alt="bilde" src="https://github.com/user-attachments/assets/a82fd78a-f628-47e9-a161-6f5ffee2403f" />

Now, inside that folder create a sqf-file called fn_CommandArtilleryStrike, or something of your choice, so long it starts with the fn_ prefix.

Inside that file we're going to write this code:
```
params ["_arty", "_pos", "_distance"];
_artycar = vehicle _arty;

_ammos = getArtilleryAmmo [_artycar];
_ammo = _ammos select 0;
_dir = floor random 360;
_firePos = _pos getPos [_distance, _dir];
_arty doArtilleryFire [_firePos, _ammo, 3];

```

[params](https://community.bistudio.com/wiki/params) will let us easily set up local variables based on the arguments given to it. In this case, when no arguments are provided, it will default to the magic variable [_this](https://community.bistudio.com/wiki/Magic_Variables#this), which represents an array containing the arguments passed when calling the function. This will help us later. For now, _arty will represent the artillery gunner we’re going to use. _pos will represent the original position, and _distance will represent the distance from that position to a new possible target position for the artillery strike.

Setting it up like this, will let us easier reuse and modify the code =)

Our next variable is called _artycar, we have defined it as the vehicle the _arty is in.

Then we use [getArtilleryAmmo](https://community.bistudio.com/wiki/getArtilleryAmmo), this will return us an array of all available magazines of the artillery vehicle. This list is defined as the local variable _ammos.

Then we use [select](https://community.bistudio.com/wiki/select), to select the first item on the list we recently created of ammunitons the artillery has. Usally the first item is the item who can deal some damage. By using this setup we're bypassing the need to head to [the BI wiki page for Arma 3 CfgMagazines](https://community.bistudio.com/wiki/Arma_3:_CfgMagazines) and locate the specefic ammuniton we want to use for the artillery.

The next step is just adding some randomness to the command, you can jump over this step. But for the variable _dir, we set it to be [floored](https://community.bistudio.com/wiki/floor) of a [random](https://community.bistudio.com/wiki/random) number between 0 to 359.

Then we select a position based on the given position, distance and the created direction.

Then we order the artillery gunner to fire, with [doArtilleryFire ](https://community.bistudio.com/wiki/doArtilleryFire), at the given position, with the given ammo, with 3 shells. (You can change this will the number of shells you want). 


Now, the script is created. We have to now define this as a function. We can do that by heading back to the main folder of the mission.
<img width="1000" height="452" alt="bilde" src="https://github.com/user-attachments/assets/f9919947-b630-4343-9a3e-75fb54319fc8" />
Here, you want to create a new file called description.ext if you don't have that one allready.
<img width="1887" height="853" alt="bilde" src="https://github.com/user-attachments/assets/5cc4ba29-5b42-429c-befe-b0cd3bb02eb9" />

Inside this file you want to create a setup like this.
<img width="1000" height="452" alt="bilde" src="https://github.com/user-attachments/assets/989f0b03-0432-4c15-9a3b-61b618a482e8" />

```
class CfgFunctions
{
	class TYST
	{
		class ArtyFunctions
		{
			class CommandArtilleryStrike;
		};
	};
};
```

You start with creating a class called CfgFunctions, you can only have one class of this. So if you have one allready.

Inside that class, we're going to create a new class. This class is going to be the tag class, and this will normally define the tag who is going to be the prefix of the function we are creating. 
A good practise is that the tag should be unique for you, don’t use tags like BIS or some mods tag. A tag could be two characters long to eight characters long. It can be composed of letters and numbers. But the letters must be uppercase, and the tag must start with a letter.
So in my exemple TYST_ is going to be the prefix.

Then inside that class, we're going to create a new class. This class is going to be the category class, and this will define the function’s category in the Functions Viewer, and normally the category folder the function will be loaded from. So, remember that I named the folder inside the Functions folder ArtyFunctions? Since I named that folder that, I will have to name the class this name.

Now, inside that class, we are going to create our last class. This class will be the function itself, and you should use the name of the file we created earlier, but without the fn_ prefix. So, CommandArtilleryStrike.

Now we have both the script done, and the function defined. It's time to set it up so the script gets called through a [hold action](https://community.bistudio.com/wiki/BIS_fnc_holdActionAdd). 

[You can find a tutorial taking a closer look on the hold action here.](https://www.youtube.com/watch?v=Bdx1f-Qv-YEhttps://www.youtube.com/watch?v=Bdx1f-Qv-YE)

```
DeadBodyActionID = [  
 this,  
 "Search Body",  
 "\a3\ui_f\data\IGUI\Cfg\holdactions\holdAction_search_ca.paa",   
 "\a3\ui_f\data\IGUI\Cfg\holdactions\holdAction_search_ca.paa",  
 "(!alive _target) && (_this distance _target < 3)",   
 "(_caller distance _target < 3)",  
 {},  
 {},  
 {
 [ArtyGunner, _target, 250] remoteExec ["TYST_fnc_CommandArtilleryStrike", ArtyGunner];
 [_target, DeadBodyActionID] remoteExec ["BIS_fnc_holdActionRemove", 0, true];
 },  
 {},  
 [],   
 3,   
 1,   
 true,   
 false  
] call BIS_fnc_holdActionAdd;
```

This is the code I'm going to use, and drop inside the init-field of a unit in the game. Since I want this code to be run on every player machine, putting it in a init field for the selected unit will work good enough for me.

The first thing I will do is to set the code call BIS_fnc_holdActionAdd to be equal to DeadBodyActionID. 

Since I will drop this code inside the init-field of the unit I want to connect the hold action to when they die, I can easly set them as a target of the action by putting in the variable `this` inside the first field in the code.

The next line in the hold action code is the text of the action, so I put in the text Search body. 
Then I have added some icons to the action, so you will get the magnifying glass symbol when selecting the action and holding down the action.
In the condtion for showing the action I have put down the need for the unit the action is connected to be dead, the player need to be closer then 3 meter to the dead unit.

Then in the conditon for continum the progress of holding the action, is that the player need to be closer then 3 meter to the dead unit.

Then in the code I give the variable name for an artillery gunner I have named ArtyGunner, I give then _target (the unit the action is connected to) as the position and a distance on 250 meters (you can have a lower number). Then I use [remoteExec](https://community.bistudio.com/wiki/remoteExec), this command asks the server to execute the given function or script command on the given target machine. Our target machine here is going to be the machine where ArtyGunner is localy. We want TYST_fnc_CommandArtilleryStrike to be the function remoteExec will remote execute, and the target machine is set to be the machine where ArtyGunner is.
The next code inside the codeCompleted-field is the code [BIS_fnc_holdActionRemove](https://community.bistudio.com/wiki/BIS_fnc_holdActionRemove) to remove the action instead. Here we're again using remoteExec to send this code out to others, but this time we're sending it to everybody by using the number 0 as target. We have also added a true argument, this will place the this code inside the JIP queue, and when some new players join afther this hold action is done, will also get it removed. 
The arguments for we are sending with the function is _target, also the unit the hold action is connected to and the variable DeadBodyActionID who is a global variable on every machine. The holdActionRemove comand will remove the action on every machine, preventing it to be shown for others.

Now, to reuse this hold action code, just copy it and place a _(then a number) on the end of the DeadBodyActionID variable, and replace the old DeadBodyActionID with the new inside the new units init field.

Now, for a test:

<img width="1000" height="925" alt="bilde" src="https://github.com/user-attachments/assets/dfcb0ef1-0c3f-405a-9015-004781617884" />
I drop the hold action code inside the init-field of a unit.

<img width="1960" height="1080" alt="bilde" src="https://github.com/user-attachments/assets/ca186bfb-29db-4574-89cd-6f8481d0dd64" />
Here, the unit is alive. No action is shown.

<img width="1960" height="1080" alt="bilde" src="https://github.com/user-attachments/assets/cc7ac02b-4266-4b6f-b81b-851a1270da4e" />
The unit is dead, action is shown.

<img width="1960" height="1080" alt="bilde" src="https://github.com/user-attachments/assets/5023bd76-ffdb-4e76-9348-dcbd0c4c7a24" />
The unit is dead, but distance is more than 3 meters.

<img width="1960" height="1080" alt="bilde" src="https://github.com/user-attachments/assets/07754af6-05de-4108-9f77-84e9c0b6c0be" />
Holding down the action, to it is finnised, will make the selected artillery fire it's gun.



