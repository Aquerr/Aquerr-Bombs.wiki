## Wire Bomb

This module let's you setup a wire bomb which has following features:
- Shows colored wires in "hint message". Player need to cut the wire color that occurs the most times.
- Can be applied to any object.
- Can be interacted with via scroll/ace action system. 
- Can be defused by "cutting" the correct wire. (via scroll/ace action)
- Can be given an "after defuse" function that will be run locally for the defuser player.
- Explodes when cutting wrong wire.
- Explodes when receiving a shot.
- Explodes on nearby explosions.

### Parameters
```
1: OBJECT - the thing that the script should be attached to
2: NUMBER - optional, the bomb time (0 = no time, the bomb will explode only on wrong cable cut)
3: BOOLEAN - if the bomb should beep every second
4: STRING - optional, the wire sign (default "|"). Pass nil if you want to use the default sign.
5: NUMBER - optional, the wires count (default 40). Can't be less than 4. Pass nil if you want to use the default count.
6: NUMBER - max (wrong) defuse attempts. Default: 1 
7: STRING - optional, the explosion class name to use
            // "ammo_Missile_Cruise_01" (very big)
            // "helicopterExploBig" (big)
            // "DemoCharge_Remote_Ammo" (medium)
            // "APERSMine_Range_Ammo" (small)
8: BOOL - if the bomb should NOT be vulnerable to shots and nearby explosions after successful defusal. Default: false
9: CODE - optional, after defuse function. Executed LOCALLY when bomb is defused. Passed parameters are ["_bomb", "_defuserPlayer"]
10: BOOL - optional, if the script should be run globally. Can be skipped in most cases.
```

### Code examples

**:warning: NOTE: Run the following scripts on the server side.**

The simplest bomb.
```
[myBombThing] call abombs_main_fnc_init_wire_bomb_full;
```

A bomb with timer set to `360 seconds`.
```
[myBombThing, 360] call abombs_main_fnc_init_wire_bomb_full;
```

A bomb with following settings:
- Infinite timer
- no beeping sound
- wire sign = /
- wire count = 60
- max defuse attempts = 1
- explosion class name = ammo_Missile_Cruise_01
```
[myBombThing, 0, false, "/", 60, 1, "ammo_Missile_Cruise_01"] call abombs_main_fnc_init_wire_bomb_full;
```

Same as above but with removed shot/explosions vulnerability after defuse and custom after defuse function.
```
[
  myBombThing,                   // the bomb
  0,                             // the bomb time
  false,                         // should beep?
  "/",                           // the wire sign
  60,                            // the wire count
  1,                             // the max defuse attempts
  "ammo_Missile_Cruise_01",      // the explosion class
  true,                          // should the shot/explosion vulnerability be removed on defuse?
  {
       params ["_bomb", "_defuser"];

       // Shows a notification to all players about who defused the bomb.
       ["TaskSucceeded", ["", format ["%1 defused the bomb!", name _defuser]]] remoteExec ["BIS_fnc_showNotification", _bomb];
  }
] call abombs_main_fnc_init_wire_bomb_full;
```

For the latest documentation/examples see [Wire Bomb function file](https://github.com/Aquerr/Aquerr-Bombs/blob/master/addons/main/functions/wire/fnc_init_wire_bomb_full.sqf).

### EDEN module

To convert objects to wire bombs, synchronize them with the module.