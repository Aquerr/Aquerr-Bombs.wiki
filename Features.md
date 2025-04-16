# Features

Here you can find full list of features.

***

- [Keypad Bomb](https://github.com/Aquerr/Aquerr-Bombs/wiki/Keypad-Bomb)
- [Wire Bomb](https://github.com/Aquerr/Aquerr-Bombs/wiki/Wire-Bomb)

## Shot/Explosion Vulnerable Object

- [x] Zeus module
- [x] EDEN module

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