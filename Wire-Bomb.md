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
1: OBJECT - required, the thing that the script should be attached to
2: NUMBER - optional, the bomb time (0 = no time, the bomb will explode only on wrong cable cut). Default: 60
3: BOOL - optional, if the bomb should beep every second. Default: true
4: STRING - optional, the wire sign (default "|"). Pass nil if you want to use the default sign.
5: NUMBER - optional, the wires count (default 40). Pass nil if you want to use the default count.
6: STRING - optional, the explosion class name to use. Default: DemoCharge_Remote_Ammo
7: CODE - optional, after defuse function. Executed LOCALLY when bomb is defused. Passed parameters are ["_bomb", "_defuserPlayer"]. Default: {}
8: BOOL - optional, if the script should be run globally. Can be skipped in most cases. Default: true
```

### Code examples

The simplest bomb.
```
[myBombThing] call abombs_main_fnc_scroll_action_bomb_hint_text_image;
```

A bomb with timer set to `360 seconds`.
```
[myBombThing, 360] call abombs_main_fnc_scroll_action_bomb_hint_text_image;
```

A bomb with following settings:
- Infinite timer
- no beeping sound
- wire sign = /
- wire count = 60
- explosion class name = ammo_Missile_Cruise_01
```
[myBombThing, 0, false, "/", 60, "ammo_Missile_Cruise_01"] call abombs_main_fnc_scroll_action_bomb_hint_text_image;
```

Same as above but with custom after defuse function.
```
[
  myBombThing, 
  0, 
  false, 
  "/", 
  60, 
  "ammo_Missile_Cruise_01",
  {
       params ["_bomb", "_defuser"];

       // Shows a notification to all players about who defused the bomb.
       ["TaskSucceeded", ["", format ["%1 defused the bomb!", name _defuser]]] remoteExec ["BIS_fnc_showNotification", _bomb];
  }
] call abombs_main_fnc_scroll_action_bomb_hint_text_image;
```

For the latest documentation/examples see [Wire Bomb function file](https://github.com/Aquerr/Aquerr-Bombs/blob/master/addons/main/functions/fnc_scroll_action_bomb_hint_text_image.sqf).

### EDEN module

To convert objects to keypad bombs, synchronize them with the module.