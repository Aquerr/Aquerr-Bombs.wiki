## Keypad Bomb

### Features

This module let's you setup a keypad bomb which has the following features:
- Can be applied to any object.
- Can be interacted with via scroll/ace action system. 
- Can be defused by entering a code via keyboard panel (scroll/ace actions).
- Can be given a serial number (not usable ATM but you can think about using it in your scenario, maybe tell players the solution code after they give you bomb's serial number)
- Can be given an "after defuse" function that will be run locally for the defuser player.
- Can be configured with max defuse attempts.
- Explodes on bad code.
- Explodes when receiving a shot.
- Explodes on nearby explosions.

### Parameters
```
0: the thing that the script should be attached to
1: NUMBER - the bomb time (0 = no time, the bomb will explode only on wrong code)
2: STRING - the solution code
3: NUMBER - max (wrong) defuse attempts. Default: 1 
4: BOOLEAN - if the boom should beep every second
5: STRING - the explosion class name to use
    // "ammo_Missile_Cruise_01" (very big)
    // "helicopterExploBig" (big)
    // "DemoCharge_Remote_Ammo" (medium)
    // "APERSMine_Range_Ammo" (small)
6: BOOL - if the bomb should NOT be vulnerable to shots and nearby explosions after successful defusal. Default: false
7: STRING - the bombs's serial number. Not used by the mod.
8: STRING - the gui type. Available types: CLASSIC, STANDARD
9: CODE - after defuse function. Executed LOCALLY when bomb is defused. Passed parameters are ["_bomb", "_defuserPlayer"].
10: BOOL - optional, if the script should be run globally. Can be skipped in most cases.
```

### Code examples

**:warning: NOTE: Run the following scripts on the server side.**

The simplest bomb with default values.
`_myBombThing` = target object. Use `this` when in init EDEN field.
```
[_myBombThing, 60, "2454"] call abombs_main_fnc_init_keypad_bomb_full; // Where _myBombThing is the target object reference.	
```

A keypad bomb with indefinite timer, solution code `123`, only one defuse attempt, beeping sound and big explosion:
```
[_myBombThing, 0, "123", 1, true, "ammo_Missile_Cruise_01"] call abombs_main_fnc_init_keypad_bomb_full;
```

```
[
  _myBombThing,                        // the bomb
  0,                                   // the bomb time
  "123",                               // the solution code
  3,                                   // max defuse attempts
  true,                                // should beep?
  "ammo_Missile_Cruise_01",            // explosion class
  true,                                // remove shot/explosion vulnerability after successful defuse?
  "KWX123-334-99",                     // serial number
  "CLASSIC",                            // GUI type
  {
       params ["_bomb", "_defuser"];

       // Shows a notification to all players about who defused the bomb.
       ["TaskSucceeded", ["", format ["%1 defused the bomb!", name _defuser]]] remoteExec ["BIS_fnc_showNotification", _bomb];
  }
] call abombs_main_fnc_init_keypad_bomb_full;
```

For the latest documentation/examples see [Keypad Bomb function file](https://github.com/Aquerr/Aquerr-Bombs/blob/master/addons/main/functions/keypad/fnc_init_keypad_bomb_full.sqf).


### EDEN module

To convert objects to keypad bombs, synchronize them with the module.