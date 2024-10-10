Silly Wars allows to load multiple mods together to makes game more silly.

To do this, put mods list in lobby -> Options -> Silly -> mods.

e.g. greed_silly() random_units_unlimited() scale{scale=0.25}

All mods are needed to be in Silly Wars.

Note that option mods are done by loadstring and mods are setted as functions, and you can put parameters in it by table.

WARNING: The combination of mods are not promised to be safe, anything may happen (won't do harms to your computer :)

# Json Metadata

in /gamedata/mods

For mods which only uses Zero-K options, they can be simply downloaded from https://zero-k.info/Mods and put in /gamedata/mods.

* greed
* king_builder
* quad_mode
* drunk
* close_ranged
* random_gun
* home_base
* protect_the_singu

# Lua Mods

in /gamedata/lua_mods

Optional tweak codes to be done on game.

* silly_build:

    Allows silly cons to make silly things

* silly_tech:

    Makes Caretakers can build Silly Con, which can build Big Silly Con, which can build Very Big Silly Con

* silly_morth:

    Allows silly things to morth fron other things

* add_chixs:

    Allows Silly Con to build Chicken Blood Queen, change price of chickens for balance, White Dragon can morth to Chicken Queen

* more_build:

    Allows Some build. Strider Hub -> Commanders (include campaign comm) and Nebula; Big Silly Con-> Leaper and Spicula (Nebula's Drone)

* silly:

    silly_tech + silly_build + silly_morth + more_build + add_chixs

* greed_silly_tech:

    To match greed's tech, Caretaker -> Silly Con; Athena -> Big Silly Con; Strider Hub -> Very Big Silly Con

* greed_silly:

    silly_build + greed + greed_silly_tech

* random_units_unlimited:

    Uses Normal Random to change almost all possible values of all units. Notice that the range of change are infintity so everything may happen (e.g.10000 hp 200 speed 1000 range 1000 dps flea)
    parameter variance : how crazy the value deffers, default 2
    parameter bias : extra multiple on all values, default 1
    values are multipled by bias*variance^normalrandom

* random_units_limited:

    Uses random values from 0.25 to 4 to change values of all units.

* scale:

    Makes everything x scale size. 
    parameter scale : default 0.25

# MAY TODO

read mods form local folder.
