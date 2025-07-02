## Memory Bomb

This module let's you setup a memory bomb which has following features:
- Shows interface with 4 colored buttons. Those buttons flashes in certain order. Player needs to click colored buttons in the same order. (It is very similar to the [Simon Game](https://en.wikipedia.org/wiki/Simon_(game)))
- Can be configured with number of rounds. After each round, the sequence is increased by 1.
- Can be applied to any object.
- Can be interacted with via scroll/ace action system. 
- Can be given an "after defuse" function that will be run locally for the defuser player.
- Can be configured with max defuse attempts.
- Explodes when player clicks wrong button.
- Explodes when receiving a shot.
- Explodes on nearby explosions.

### Parameters
```
0: the thing that the script should be attached to
1: NUMBER - the bomb time (0 = no time, the bomb will explode only on wrong code)
2: BOOLEAN - if the boom should beep every second
3: NUMBER - the number of rounds
4: NUMBER - max (wrong) defuse attempts. Default: 1 
5: STRING - the explosion class name to use
    // "ammo_Missile_Cruise_01" (very big)
    // "helicopterExploBig" (big)
    // "DemoCharge_Remote_Ammo" (medium)
    // "APERSMine_Range_Ammo" (small)
6: BOOL - if the bomb should NOT be vulnerable to shots and nearby explosions after successful defusal. Default: false
7: STRING - the bombs's serial number. Not used by the mod.
8: CODE - after defuse function. Executed LOCALLY when bomb is defused. Passed parameters are ["_bomb", "_defuserPlayer"].
9: BOOL - optional, if the script should be run globally. Can be skipped in most cases.
```

### Code examples

**:warning: NOTE: Run the following scripts on the server side.**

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
- max defuse attempts = 1
- explosion class name = ammo_Missile_Cruise_01
```
[myBombThing, 0, false, 7, 1, "ammo_Missile_Cruise_01"] call abombs_main_fnc_init_memory_bomb_full;
```

Same as above but with shot/explosion vulnerability removed after successful defuse and custom after defuse function.
```
[
  myBombThing,                          // the bomb
  0,                                    // the bomb time
  false,                                // should beep?
  7,                                    // the number of rounds
  3,                                    // max defuse attempts
  "ammo_Missile_Cruise_01",             // the explosion class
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