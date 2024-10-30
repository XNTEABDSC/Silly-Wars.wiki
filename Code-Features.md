# Code Features

Special things are added to make it <del>(me)</del> easier to make code in unitdef instead of jumping everywhere

at below, udcp means ud.customParams

all things in udcp should be string (guide says so), so it will loadstring("return " .. your_thing) when need a non-string thing

## to_make_op_things (LuaRules\Utilities\to_make_op_things.lua)

utils

## `udcp.def_scale`

change unit's module size, select and collide size, footprint, and movementClass. need ud values about unit size to be vanilla and will be changed automatically.  
see to_make_op_things line 657

## tactical ai defs (LuaRules\Configs\tactical_ai_defs.lua)

there units' ai behavior defined

Arrays shows what classes of units are. e.g. medRangeSkirmieeArray

`behaviourConfig` shows how units' ai acts. e.g. whether and when to dodge what enemy

### `udcp.tactical_ai_defs_copy` = a unit's name

ud use the same tactical ai defs of `udcp.tactical_ai_defs_copy`, copy `behaviourConfig`, and be put to all arrays where copyed unit at

### `udcp.tactical_ai_defs_belongs_to` = list of array

put ud into these arrays

### `udcp.tactical_ai_defs_behaviour_config` = lua string of behaviour config

add a behavior config into `behaviourConfig`

## drone defs (LuaRules\Configs\drone_defs.lua)

defines how carrier make drones

### spawn pieces

a list of unit module piece name. drone will spawn at there.

### table drone def

define which ud will be spawn, and how
```
{
  drone = unitdefid of drone,
  reloadTime = when unit ded, how long it need to start spawn, in sec,
  maxDrones = how much drone can exist,
  spawnSize = per 1s, how much drone can be put on spawn pieces,
  range = how long can drone find target,
  maxChaseRange = after find target, how long can it chase,
  buildTime = how much time to finish a drone's build sec,
  maxBuild = how much drone can be built at same time,
  offsets = offset between piece to drone {0, 0, 0, colvolMidX = 0, colvolMidY = 0, colvolMidZ = 0, aimX = 0, aimY = 0, aimZ = 0}
}
```
see `carrierDefNames`

### drone def preset

preset of drone defs, see `presets`

### `udcp.drone_defs_carrier_def` = table{[int]:{drone def},spawnPieces:{spawnPieces}}

define this unit's carrierDef

### `udcp.drone_defs_is_drone` = 1

add ud into `thingsWhichAreDrones`

### `udcp.drones` = list of drone def presets 

will be append to carrierDefs

### `udcp.drone_defs_drone_spawn_pieces` = spawn pieces

will be setted to carrierDef.spawnPieces

### `udcp.drone_defs_drone_preset` = list of drone def presets

will be append to `presets`

## oneclick weapon defs(LuaRules\Configs\oneclick_weapon_defs.lua)

### `udcp.oneclick_weapon_defs_copy` = udname

copy oneclick weapon def fron anouther unit

### `udcp.onclick_weapon_defs` = onclick weapon defs

```
{
  functionToCall = name of function in script to be call ,
  reloadTime = reload time, in frame,
  name = name of command,
  tooltip = tooltip of command,
  texture = picture of command
}
```

## move def auto gen

gamedata/movedefs.lua will try generate all missing movedef.

see to_make_op_things line 785 for how movedef to be generate
