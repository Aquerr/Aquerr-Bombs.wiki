## Keypad Bomb

### Features

This module let's you setup a keypad bomb which has the following features:
- Can be applied to any object.
- Can be interacted with via scroll/ace action system. 
- Can be defused by entering a code via keyboard panel (scroll/ace actions).
- Can be given a serial number (not usable ATM but you can think about using it in your scenario, maybe tell players the solution code after they give you bomb's serial number)
- Can be given an "after defuse" function that will be run locally for the defuser player.
- Explodes on bad code.
- Explodes when receiving a shot.
- Explodes on nearby explosions.

### Parameters
```
1: OBJECT - required, the thing that the script should be attached to
2: NUMBER - optional, the bomb time (0 = no time, the bomb will explode only on wrong code). Default: 60 seconds
3: STRING - optional, the solution code. Default: 000000
4: BOOL - optional, if the boom should beep every second. Default: true
5: STRING - optional, the explosion class name to use. Default: DemoCharge_Remote_Ammo
6: STRING - optional, the bombs's serial number. Not used by the mod. Feel free to use it how you want. Default: Unknown
7: CODE - optional, after defuse function. Executed LOCALLY when bomb is defused. Passed parameters are ["_bomb", "_defuserPlayer"]. Default: {}
8: BOOL - optional, if the script should be run globally. Can be skipped in most cases. Default: true
```

### Code examples

The simplest bomb with default values.
`_myBombThing` = target object. Use `this` when in init EDEN field.
```
[_myBombThing, 60, "2454"] call abombs_main_fnc_scroll_action_keypad_bomb; // Where _myBombThing is the target object reference.	
```

A keypad bomb with indefinite timer, solution code `123`, beeping sound and big explosion:
```
[_myBombThing, 0, "123", true, "ammo_Missile_Cruise_01"] call abombs_main_fnc_scroll_action_keypad_bomb;
```

Sam as above but with custom serial number and after defuse function.
```
[
  _myBombThing, 
  0, 
  "123", 
  true, 
  "ammo_Missile_Cruise_01", 
  "KWX123-334-99", 
  {
       params ["_bomb", "_defuser"];

       // Shows a notification to all players about who defused the bomb.
       ["TaskSucceeded", ["", format ["%1 defused the bomb!", name _defuser]]] remoteExec ["BIS_fnc_showNotification", _bomb];
  }
] call abombs_main_fnc_scroll_action_keypad_bomb;
```

For the latest documentation/examples see [Keypad Bomb function file](https://github.com/Aquerr/Aquerr-Bombs/blob/master/addons/main/functions/fnc_scroll_action_keypad_bomb.sqf).


### EDEN module

To convert objects to keypad bombs, synchronize them with the module.