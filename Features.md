# Features

Here you can find full list of features with their code examples.

***

## Keypad Bomb

- [x] Zeus module
- [ ] EDEN module

This module let's you setup a keypad bomb which has following features:
- Can be applied to any object.
- Can be interacted with via scroll/ace action system. 
- Can be defused by entering a code via keyboard panel (scroll/ace actions).
- Can be given a serial number (not usable ATM but you can think about using it in your scenario, maybe tell players the solution code after they give you bomb's serial number)
- Explodes on bad code.
- Explodes when receiving a shot.
- Explodes on nearby explosions.

### Parameters
```
1: the thing that the script should be attached to
2: NUMBER - the bomb time (0 = no time, the bomb will explode only on wrong code)
3: STRING - the solution code
4: BOOLEAN - if the boom should beep every second
5: STRING - the explosion class name to use
```

Code example:
The simplest bomb
`_myBombThing` = target object. Use `this` when in init EDEN field.
```
[_myBombThing, 60, "2454"] call abombs_main_fnc_scroll_action_keypad_bomb; // Where _myBombThing is the target object reference.	

[_myBombThing, 0, "123", true, "GrenadeHand"] call abombs_main_fnc_scroll_action_keypad_bomb;
[_myBombThing, 0, "123", true, "DemoCharge_Remote_Ammo"] call abombs_main_fnc_scroll_action_keypad_bomb;
```
For the latest documentation/examples see [Keypad Bomb function file](https://github.com/Aquerr/Aquerr-Bombs/blob/master/addons/main/functions/fnc_scroll_action_keypad_bomb.sqf).

***

## Wire Bomb

- [x] Zeus module
- [ ] EDEN module

This module let's you setup a wire bomb which has following features:
- Can be applied to any object.
- Can be interacted with via scroll/ace action system. 
- Shows colored wires in "hint message". Player need to cut the wire color that occurs the most times.
- Defusable by "cutting" the correct wire. (via scroll/ace action)
- Explodes when cutting wrong wire.
- Explodes when receiving a shot.
- Explodes on nearby explosions.

### Parameters
```
1: OBJECT - the thing that the script should be attached to
2: NUMBER - optional, the bomb time (0 = no time, the bomb will explode only on wrong cable cut)
3: BOOLEAN - if the bomb should beep every second
4: STRING - optional, the wire sign (default "|"). Pass nil if you want to use the default sign.
5: NUMBER - optional, the wires count (default 40). Pass nil if you want to use the default count.
6: STRING - optional, the explosion class name to use
```

Code example:
The simplest bomb with timer set to 360 seconds
```
[myBombThing, 360] call abombs_main_fnc_scroll_action_bomb_hint_text_image;
```

A bomb with infinite timer. 

No beeping sound.

Wire sign = /

Wire count = 60

Explosion class name = ammo_Missile_Cruise_01
```
[myBombThing, 0, false, "/", 60, "ammo_Missile_Cruise_01"] call abombs_main_fnc_scroll_action_bomb_hint_text_image;
```
For the latest documentation/examples see [Wire Bomb function file](https://github.com/Aquerr/Aquerr-Bombs/blob/master/addons/main/functions/fnc_scroll_action_bomb_hint_text_image.sqf).

***

## Shot/Explosion Vulnerable Object

- [x] Zeus module
- [ ] EDEN module

### Single Object

This option lets you apply vulnerability to single object via its reference.

#### Parameters
```
1: OBJECT - the object that should be registered as explosive.
2: BOOL - if the wreck should be deleted after explosion.
3: STRING - optional, the explosion class name to use
4: NUMBER - optional, the number of required hits. Default: 5
5: BOOLEAN - whether the number of hits is fixed or random. Default: random
6: BOOLEAN - if initialize script globally.
```

**Code example:**

The simplest way. Simply put that line in object's `init` field in EDEN.
```
[this] call abombs_main_fnc_register_explosive_handlers_for_object;
```

`myVulnerableObject` - is the object that should be vulnerable to shots and explosions.

`false` - the wreck/object should not be deleted after explosion

`DemoCharge_Remote_Ammo` - the explosion type

`10` - the maximum number of shots needed to trigger explosion. Does not apply to nearby explosions. The more hits the higher chance to trigger the explosion. The explosion chance will be increased with each hit, where the maximum chance will be at `10`. 
```
[myVulnerableObject, false, "DemoCharge_Remote_Ammo", 10] call abombs_main_fnc_register_explosive_handlers_for_object
```

`myVulnerableObject` - is the object that should be vulnerable to shots and explosions.

`false` - the wreck/object should not be deleted after explosion

`DemoCharge_Remote_Ammo` - the explosion type

`30` - the number of hits required to trigger the explosion.

`true` - sets the number of hits to `fixed`. That means, explosion will be triggered when object receives 30 hits (no chance to trigger it earlier with each shot).
```
[myVulnerableObject, false, "ammo_Missile_Cruise_01", 30, true] call abombs_main_fnc_register_explosive_handlers_for_object
```

For the latest documentation/examples see [Vulnerable objects function file](https://github.com/Aquerr/Aquerr-Bombs/blob/master/addons/main/functions/fnc_register_explosive_handlers_for_object.sqf).

### Multiple Objects (via Class Name)

This option lets you apply vulnerability to multiple objects via class name. That means, all objects in the entire scenario of that class name will become vulnerable to shots and explosions. Super useful when you placed a lot of e.g. same barrels in EDEN and you want to make all of them vulnerable.

#### Parameters
```
1: ARRAY - the array of class names to register as explosive objects.
2: BOOL - if the wreck should be deleted after explosion.
3: STRING - optional, the explosion class name to use
4: NUMBER - optional, the number of required hits. Default: 5
5: BOOLEAN - whether the number of hits is fixed or random. Default: random
6: BOOLEAN - if initialize script globally.
```

**Code example:**

Registers all `Land_MetalBarrel_F`, `Land_GasTank_02_F` and `Barrel1` in the scenario as shot/explosion vulnerable objects. They will explode when fired at or on nearby explosion.
```
[["Land_MetalBarrel_F", "Land_GasTank_02_F", "Barrel1"]] call abombs_main_fnc_register_explosive_handlers_global;
```

`["Land_MetalBarrel_F", "Land_GasTank_02_F", "Barrel1"]` - the class names to register

`false` - do not delete object after explosion

`DemoCharge_Remote_Ammo` - the type of explosion
`10` - required number of hits

`true` - number shots is fixed. You need 10 shots to trigger the explosion (and no less).

`true` - execute command globally. Should be `true` or omitted almost always.
```
[["Land_MetalBarrel_F", "Land_GasTank_02_F", "Barrel1"], false, "DemoCharge_Remote_Ammo", 10, true, true] call abombs_main_fnc_register_explosive_handlers_global;
```

For the latest documentation/examples see [Multiple Vulnerable Objects function file](https://github.com/Aquerr/Aquerr-Bombs/blob/master/addons/main/functions/fnc_register_explosive_handlers_global.sqf).