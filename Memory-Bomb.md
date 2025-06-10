## Memory Bomb

This module let's you setup a memory bomb which has following features:
- Shows interface with 4 colored buttons. Those buttons flashes in certain order. Player needs to click colored buttons in the same order. (It is very similar to the [Simon Game](https://en.wikipedia.org/wiki/Simon_(game)))
- Can be configured with number of rounds. After each round, the sequence is increased by 1.
- Can be applied to any object.
- Can be interacted with via scroll/ace action system. 
- Can be given an "after defuse" function that will be run locally for the defuser player.
- Explodes when player clicks wrong button.
- Explodes when receiving a shot.
- Explodes on nearby explosions.

### Parameters
```
1: the thing that the script should be attached to
2: NUMBER - the bomb time (0 = no time, the bomb will explode only on wrong code)
3: BOOLEAN - if the boom should beep every second
4: NUMBER - the number of rounds
5: STRING - the explosion class name to use
6: STRING - the bombs's serial number. Not used by the mod.
7: CODE - after defuse function. Executed LOCALLY when bomb is defused. Passed parameters are ["_bomb", "_defuserPlayer"].
8: BOOL - optional, if the script should be run globally. Can be skipped in most cases.
```

### Code examples

The simplest bomb.
```
[myBombThing] call abombs_main_fnc_init_memory_bomb_full;
```

A bomb with timer set to `360 seconds`.
```
[myBombThing, 360] call abombs_main_fnc_init_memory_bomb_full;
```

A bomb with following settings:
- Infinite timer
- no beeping sound
- number of rounds (max sequence length) = 7
- explosion class name = ammo_Missile_Cruise_01
```
[myBombThing, 0, false, 7, "ammo_Missile_Cruise_01"] call abombs_main_fnc_init_memory_bomb_full;
```

Same as above but with custom after defuse function.
```
[
  myBombThing, 
  0,
  false, 
  7, 
  "ammo_Missile_Cruise_01",
  {
       params ["_bomb", "_defuser"];

       // Shows a notification to all players about who defused the bomb.
       ["TaskSucceeded", ["", format ["%1 defused the bomb!", name _defuser]]] remoteExec ["BIS_fnc_showNotification", _bomb];
  }
] call abombs_main_fnc_init_memory_bomb_full;
```

For the latest documentation/examples see [Memory Bomb function file](https://github.com/Aquerr/Aquerr-Bombs/blob/master/addons/main/functions/memory/fnc_init_memory_bomb_full.sqf).

### EDEN module

To convert objects to memory bombs, synchronize them with the module.