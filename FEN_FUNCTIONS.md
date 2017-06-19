# Add Conversation

**Function:** fen_fnc_civTalk_addConversation

**Description:** Allows civilian unit to talk to player. (Doesn't have to be a civilian).
Conversations are recorded on the map diary, in the conversation subject heading, along with location, name of civilian and map grid. 

**Parameters:**
* _this select 0 : (Object) unit
* _this select 1 : (Array) conversation

**Usage:**
`[_unit,["Hello","There where soldiers here yesterday","They went north"]] call fen_fnc_civTalk_addConversation`

**Module Available:** [Yes](http://github.com/fencr0c/fen_a3/wiki/FEN_FUNCTIONS-Modules#add-conversation)

# Add Intel

**Function:** fen_fnc_intel_addIntel

**Description:** Allows inteligence to be gathered from an object e.g. documents, photos etc.

**Parameters:**
* _this select 0 : (Object) object
* _this select 1 : (String) text

**Usage:**
`[object,"HVT is hidding towards the south of this position"] spawn fen_fnc_intel_addIntel;`

**Module Available:** [Yes](http://github.com/fencr0c/fen_a3/wiki/FEN_FUNCTIONS-Modules#add-intel)

# AI Spotter

**Function:** fen_fnc_aiSpotter

**Description:** Gives an AI unit the ability to use nearby artillery to engage targets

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

**Function:** fen_fnc_artilleryLine

**Description:** Spawns a line of artillery shells.

**Parameters:** 
* (Array) Position for first shell.
* (Scalar) Azimuth of line. Default 0.
* (Scalar) Number of shells. Default 5.
* (Scalar) Spacing between shells. Default 10.
* (Scalar) Delay between shells. Default 1.
* (String) Class name for shells. Default "Sh_82mm_AMOS".

**Usage:**
`[[1000,1000],0,5,10,1,"Sh_82mm_AMOS"] spawn fen_fnc_artilleryLine;`

**Module Available:** No

# Building Patrol

**Function:** fen_fnc_bldPatrol

**Description:** Units of the group will act independently and patrol from one building position to another.
If there are not enter-able buildings in patrol range, nothing will happen.

**Parameters:**
* (Group) Group to patrol.
* (Scalar) Patrol range measured from group leader. Default is 300.
* (Array) building classes to exclude.

**Usage:**
`[_group,300] spawn fen_fnc_bldPatrol;`

**Module Available:** [Yes](http://github.com/fencr0c/fen_a3/wiki/FEN_FUNCTIONS-Modules#building-patrol)

# Booby Trap Vehicle

**Function:** fen_fnc_boobyTrapVeh

**Description:** Booby traps a vehicle or static weapon. Triggered when unit of specified side mounts vehicle or static weapon.

**Parameters:**
* (Object) object to boobytrap
* (Text) explosion class, default is "Sh_82mm_AMOS"
* (Array) min/max delay from trigger to explosion, default is [0,10]
* (Side) side that will trigger IED, default is west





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
