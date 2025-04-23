## CBA Events

Aquerr's Bombs publishes a set of useful CBA events that other mods can listen for.

#### Clear entered code in bomb event

key = `abombs_main_BombClearedEnteredCode`  
side = global event.  
params = `[_bomb, _defuser]`  
  
Example:
```
_id = ["abombs_main_BombClearedEnteredCode", {systemChat str _this}] call CBA_fnc_addEventHandler;
```

#### Entered digit event

key = `abombs_main_BombEnteredDigit`  
side = global event   
params = `[_bomb, _defuser]`  

Example:
```
_id = ["abombs_main_BombEnteredDigit", {systemChat str _this}] call CBA_fnc_addEventHandler;
```


#### Bomb defused event
key = `abombs_main_BombDefused`  
side = global event  
params `[_bomb, _defuser]`  

Example:
```
_id = ["abombs_main_BombDefused", {systemChat str _this}] call CBA_fnc_addEventHandler;
```
