# Add Conversation

**Function:** fen_fnc_civTalk_addConversation

**Description:** Allows AI unit to conduct simple conversation. 

**Parameters:**
* (Unit) Unit that can be interacted with.
* (Array) Array of conversation.

**Usage:**
`[unit,["HVT is hidding to the south","Go now you may catch them"] spawn fen_fnc_civTalk_addConversation;`

**Module Available:** [Yes](http://github.com/fencr0c/fen_a3/wiki/FEN_FUNCTIONS-Modules#add-conversation)

# Add Intel

**Function:** fen_fnc_intel_addIntel

**Description:** Adds Intel to object which can be gathered by player.

**Parameters:**
* (Object) Thing to be picked up by player.
* (String) Details of INTEL.

**Usage:**
`[object,"HVT is hidding towards the south of this position"] spawn fen_fnc_intel_addIntel;`

**Module Available:** [Yes](http://github.com/fencr0c/fen_a3/wiki/FEN_FUNCTIONS-Modules#add-intel)

# AI Spotter

**Function:** fen_fnc_aiSpotter

**Description:** Turns AI units into FAO, allowing them to engage with nearby crewed artillery.

**Parameters:**
* (Unit) Unit to act as FAO.
* (Scalar) Defines maximum range for engaging hostile targets. Default 1000.
* (Scalar) FAO can use all artillery within this range. Default 5000.
* (Array) Array of artillery class names FAO can call on for fire. Default ["O_Mortar_01_F"]
* (Scalar) Delay between fire missions. Default 120.
* (Scalar) Hostile side. Default west.
* (Scalar) Percentage change of inaccurate round. Default is 50.

**Usage:**
`[unit,1000,5000,["O_Mortar_01_F"],10,west] spawn fen_fnc_aiSpotter;`

**Module Available:** [Yes](http://github.com/fencr0c/fen_a3/wiki/FEN_FUNCTIONS-Modules#ai-spotter)

# Air Assault

**Function:** fen_fnc_airAssault

**Description:**  Insert AI group by helicopter

**Parameters:**
* (Side) Side for units being inserted. Default is east.
* (String) Transport helicopter class name.
* (Array) spawn in position for transport helicopter.
* (Array) array of infantry classes in assault group.
* (Array) spawn in position for assault group.
* (Array) landing position.
* (Array) spawn out position for transport helicopter.
* (Array) inbound waypoint positions.
* (Array) outbound waypoint positions.
* (String) script to call once assault group disembark. Group is passes as parameter.
* (String) Owned by string

**Usage**
`[east,"helicopter",[1000,1000],["solder1","soldier2"],[1050,1050],[3000,3000],[1000,1000],[[1500,1000],[2000,1000]],[[2000,1000],[1500,1000]],"myfolder\myscript.sqf",] spawn fen_fnc_airAssault;`

**Module Available:** No

# Air Resupply

_**(WIP)**_

**Function:** fen_fnc_airResupply

**Description:** Allows supplies to be dropped from aircraft.

**Parameters:**
* (Side) Side of transport aircraft. Default west.
* (String) Class name of transport aircraft. Default "B_T_VTOL_01_vehicle_F".
* (Array) Array of class names to be dropped. Default ["Box_NATO_AmmoVeh_F"].
* (Array) Start position of transport aircraft. Default [0,0,0].
* (Array) Array of way point positions.
* (Array) Drop way point number. Drop will commence at this way point. Default 0.
* (Object) Name of trigger that will start resupply.
* (Scalar) Flying height for transport aircraft. Default 150.
* (String) Class name of parachute. Default "B_Parachute_02_F".

**Usage:**
`[west,"B_T_VTOL_01_vehicle_F",["Box_NATO_AmmoVeh_F"],[1000,1000,0],[[1000,1500,0],[1000,2000,0],[1000,2500,0],[1000,1000,0]],2,trg_drop,150,"B_Parachute_02_F"] spawn fen_fnc_airResupply.`

**Module Available:** [Yes](http://github.com/fencr0c/fen_a3/wiki/FEN_FUNCTIONS-Modules#air-resupply)

# Artillery FX

**Function:** fen_fnc_artilleryFX

**Description:** Spawns artillery shells around position which can be made non-lethal to players.

**Parameters:**
* (Array) Center position artillery.
* (Scalar) Minimum distance from center shells will land. Default 0.
* (Scalar) Maximum distance from center shells will land. Default 300.
* (String) Shell class name. Default "Sh_82mm_AMOS".
* (Scalar) Closest shells will land to player. Default 75.
* (Scalar) Frequency of fire missions. Default 60.
* (Scalar) Number of shells per fire mission. Default 5.
* (Scalar) Number of fire missions. Default 10.

**Usage:**
`[[1000,1000],0,300,"Sh_82mm_AMOS",75,60,5,10] spawn fen_fnc_artilleryFX;`

**Module Available:** No

# Artillery Line

# Building Patrol

# Booby Trap Vehicle

# Civilian Area

# Counter Attack

# Add Intel

# Dicker

# Add Intel

# Flares

# Group Defend
# Group Static Positions
# Group Surrender
# Hidden Enemy
# IED Man
# IED Object
# IED PP
# Retreat Group
# Rolling Barrage
# Scramble Crew
# Suicide Bomber
