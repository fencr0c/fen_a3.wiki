# Functions for the Mission Maker

This section contains details of the functions included in FEN_A3 add-on. Many of the functions here have EDEN Editor Modules making them easy to use without having to fiddle with code in the init boxes.

## Add Conversation

**Function:** fen_fnc_civTalk_addConversation

**Description:** Allows player to conduct simple conversation with AI unit. Unit can be on AI of any side.

**Parameters:**  
(Object) unit.  
(Array) conversation.

**Usage:**  
`[_unit,["Hello","There where soldiers here yesterday","They went north"]] call fen_fnc_civTalk_addConversation;`

**Module Available:** Yes

## Add Intel

**Function:** fen_fnc_intel_addIntel

**Description:** Allows intel to be gathered from an object.

**Parameters**  
(Object) object to be gathered or picked up.  
(String) intel text.

**Usage**  
`[object,"HVT is hidding towards the south of this position"] spawn fen_fnc_intel_addIntel;`

**Module Available:** Yes

## AI Spotter

**Function:** fen_fnc_aiSpotter

**Description:** Gives AI unit the ability to use nearby crewed artillery to engage targets.

**Parameters**  
(Unit) Spotter.  
(Scalar) maximum range at which spotter will engage targets. Default 1000.  
(Scalar) spotter can use crewed artillery within this range. Default 5000.  
(Array) array of class names spotter can use. Default is ["O_Mortar_01_F"].  
(Scalar) delay between fire missions. Default is 120.
(Side) Side to be engaged by spotter. Default is west.
(Scalar) Percentage change of rounds landing clear of player and AI. Default is 50.

**Usage:**  
`[_unit,1000,5000,["O_Mortar_01_F"],10,west] spawn fen_fnc_aiSpotter;`

**Module Available:** Yes

## Air Resupply

_**WIP**_

**Function:** fen_fnc_airResupply

**Description:** Drops supplies by aircraft.

**Parameters:**   
(Side) side of transport aircraft. Default west.  
(String) transport aircraft class name. Default "B_T_VTOL_01_vehicle_F".  
(Array) array of class names to drop. Default ["Box_NATO_AmmoVeh_F"].  
(Array) start positions of aircraft. Default [0,0,0].  
(Array) array of WP positions inbound and outbound.  
(Scalar) way point number to start drop. Default 0.  
(Object) trigger that starts air resupply.  
(Scalar) flying height. Default 150.  
(String) class name for chute. Default "B_Parachute_02_F".  

**Usage:**  
`[west,"B_T_VTOL_01_vehicle_F",["Box_NATO_AmmoVeh_F"],[1000,1000,0],[[1000,1500],[1000,2000],[1000,2500],[1000,3000]],2,trg_drop,150,"B_Parachute_02_F"] spawn fen_fnc_airResupply;`

**Module Available:** Yes

## Artillery FX

**Function:** fen_fnc_artilleryFX

**Description:** Spawns artillery in area around a position. Safe distance can be used to make artillery non-lethal.

**Parameters:**  
(Array) position.
(Scalar) minimum distance from position to spawn artillery. Default 0.  
(Scalar) maximum distance from position to spawn artillery. Default 300.  
(String) shell class name. Default "Sh_82mm_AMOS".  
(Scalar) closest a shell will land to player or AI unit. Default 75.  
(Scalar) fire mission frequency. Default 60.  
(Scalar) number of shells per fire mission. Default 5.  
(Scalar) number of times function will run. Default 10.

**Usage:**  
`[[1000,1000],0,300,"Sh_82mm_AMOS",75,60,5,10] spawn fen_fnc_artilleryFX;`

**Module Available:** Yes

## Artillery Line

**Function:** fen_fnc_artilleryLine

**Description:** Spawns a line of artillery shells.

**Parameters**   
(Array) start position for first shell.
(Scalar) azimuth for line. Default 0.
(Scalar) number of shells to spawn.
(Scalar) distance between shells. Default 10.
(Scalar) delay between shells. Default is 1.
(String) shell class name. Default "Sh_82mm_AMOS".

**Usage:**  
`[[1000,1000],0,5,10,1,"Sh_82mm_AMOS"] spawn fen_fnc_artilleryLine;`

**Module Available:** Yes

## Building Patrol

**Function:** fen_fnc_bldPatrol

**Description:** Units of group will independently patrol from one building position to another.

**Parameters**  
(Group) group to patrol.  
(Scalar) patrol range. Default 300.  
(Array) array of building classes to exclude from patrol. Default [].  

**Usage:**  
`[_group,300] spawn fen_fnc_bldPatrol;`

**Module Available:** Yes

## Booby Trap Vehicle

**Function:** fen_fnc_boobyTrapVeh

**Description:** Booby traps vehicle or static weapon so when mounted by unit of particular side BOOM!.

**Parameters:**  
(Object) object to be booby trapped.  
(String) class name for explosion. Default "Sh_82mm_AMOS".  
(Array) min/max delay from mounting to explosion. Default [0,10].  
(Side) side that activates booby trap.  

**Usage:**  
`[object,"Sh_82mm_AMOS",[0,10],west] spawn fen_fnc_boobyTrapVeh;`

**Module Available:** Yes

## Civilian Area

**Function:** fen_fnc_civilianArea

**Description:** Spawns civilians to wander around an area. If buildings are within the area, these will be visited. Civilian units will automatically spawn and despawn based on players proximity. Random conversations can be added to civilians. Use FPS limit to stop function spawning units that would cause server to slow down.

**Parameters:**  
(Array) center of area to wander.  
(Scalar) distance from center to wander. Default 300.  
(Scalar) maximum number of civilian units. Default 10.  
(Array) array of sides causing civilians to spawn. Default is [west].  
(Scalar) activation range. Default is 1500.  
(Array/String) array of civilian class names to spawn or faction. Default CIV_F.  
(Scalar) FPS limit. Default is 20.  
(Array) array of random assigned conversations. Default [].  
(Array) array of building classes to exclude. Default [].  

**Usage:**  
`[[1000,1000],300,10,[west],1500,"CIV_F",10,[["Hello","I see your a soldier"],["Go away","I dont want to speak to you"]]] spawn fen_fnc_civilianArea;`

**Module Available:** Yes

## Dicker

**Functions:** fen_fnc_dicker

**Description:** AI unit will observe, follow and report players to nearby enemy groups.

**Parameters**  
(Object) Unit.  
(Scalar) percentage change of passing on intel. Default is 75.  
(Array) array of sides that will be updated with intel. Default is [east].  
(Scalar) range for group intel updates. Default 1000.  
(Scalar) frequency to check dicker for targets. Default is 10.  

**Usage:**  
`[_unit,75,[east,resistance],1000,10] spawn fen_fnc_dicker;`

**Module Available:** Yes

## Flares 

**Function:** fen_fnc_flares

**Description:** Generates flares in the sky which float down (ahhh).

**Parameters:**  
(Array) center position for flares.  
(Scalar) maximum distance from center flares are generated. Default 300.  
(Scalar) maximum number of simultaneous flares. Default 10.  
(Scalar) frequency of flares. Default 30.  
(Scalar) number of times to run. Default 10.  

**Usage:**  
`[[1000,1000],300,10,30,10] spawn fen_fnc_flares;`

**Module Available:** No

## Group Defend

**Function:** fen_fnc_grpDefend

**Description:** Group will move to defensive positions if no known enemy. Group will prioritize empty static weapons and then garrison nearby buildings.

**Parameters:**   
(Group) group to go defensive.
(Scalar) radius from group leader units will look for static weapons and buildings. Default 100.
(Array) array of building classes to exclude. Default [].

**Usage:**  
`[_group,100,[]] spawn fen_fnc_grpDefend;`

**Module Available:** Yes

## Group Static Positions

**Function:** fen_fnc_grpStaticPos

**Description:** Group will be placed into defensive positions. Group will prioritize empty static weapons and then garrison nearby buildings.

**Parameters:**   
(Group) group to go defensive.
(Scalar) radius from group leader units will look for static weapons and buildings. Default 100.
(Array) array of building classes to exclude. Default [].

**Usage:**  
`[_group,100,[]] spawn fen_fnc_grpStaticPos;`

**Module Available:** Yes

## Group Surrender

**Function:** fen_fnc_grpSurrender

**Description:** Causes group to surrender when specified condition is met.

**Parameters:**  
(Group) group to surrender.  
(String) condition to run on surrender (_group can be used in string).  
(String) command to run on surrender. Default is "".  

**Usage:**  
`[_group,"{alive _x} count units _group<3","{[_x,['You win','I surrender']] spawn fen_fnc_civTalk_addConversation} forEach units _group"] spawn fen_fnc_grpSurrender;`

**Module Available:** Yes

## Hidden Enemy

**Function:** fen_fnc_hiddenEnemy

**Description:** Group will act as unarmed civilians that will wander around. When they encounter hostile player group will run to nearby weapons cache and switch sides to hostile. Group can be civilians.

**Parameters:**  
(Group) group.  
(Array/String) array of equipment to armed with or faction to be armed with random equipment from that faction.  
(Array) array of class names acting as weapons caches.  
(Scalar) distance unit will travel to arm from weapons caches.  
(Scalar) maximum distance units will wander from their initial location.  
(Scalar) distance from player to trigger arming from weapons caches.  

**Usage:**  
`[_group,"RDS_RUS",["ACE_AMMO_CRATE"],200,300,100] spawn fen_fnc_hiddenEnemy;`

**Module Available:** Yes

## IED Man

**Function:** fen_fnc_iedMan

**Description:** AI unit will place IED's at a specified location. The unit will be equipped with a backpack and a number of IED's.The unit will first move to a position to observe planting area, and if clear move in and plant all IED's in there inventory. Using ACE interaction the unit can be stopped and the function will detect if the IED's have been removed. Unit should only be equipped with BIS vanilla IED's.

**Parameters:**  
(Object) unit placing IED's.  
(Array) position to place IED.  
(Array) array of IED classes to place. Default ["IEDLandBig_F","IEDLandBig_F"].  
(Array) optional trigger name starting unit.  

**Usage:**  
`[_unit,[1000,1000],["IEDLandBig_F","IEDLandBig_F"]] spawn fen_fnc_iedMan;`

**Module Available:** Yes

## IED Object

**Function:** fen_fnc_iedObject

**Description:** Turns any object into a proximity based IED.

**Parameters:**  
(Object) object.  
(Boolean) delete object after explosion. Default false.  
(String) explosion class name. Default "M_NLAW_AT_F".  
(Array) array defining minimum/maximum proximity for triggering IED. Default [1,8].  
(Array) array defining minimum/maximum delay from trigger to explosion. Default [0,5].  
(Side) side that will trigger IED. Default west.  

**Usage:**  
`[_object,true,"M_NLAW_AT_F",[1,8],[0,5],west] spawn fen_fnc_iedObject;`

**Module Available:** Yes

## IED PP

**Function:** fen_fnc_iedPP

**Description:** Turns all BIS IED objects place in editor into proximity based IED's.

**Parameters:**  
(String) side triggering IED. Default is "WEST".  
(Array) array defining minimum/maximum proximity for triggering IED. Default [1,10].  
(Array) array defining minimum/maximum delay from trigger to explosion. Default [0,5].  

**Usage:**  
`["WEST",[0,10],[0,5]] spawn fen_fnc_iedPP;`

**Module Available:** Yes

## Retreat Group

**Function:** fen_fnc_retreatGroup

**Description:** All units in group will retreat to a position. Upon reaching position group will either be despawned or take up defensive positions using fen_fnc_grpDefend.
Retreat can be triggered by causalities taken and/or proximity of enemy.

**Parameters**  
(Group) group  
(Array) proximity array [[side],distance] retreat when units of side are in proximity. Default [[west],300].  
(Scalar) retreat when this % of causalities sustained. Default 50.  
(Array) retreat position.  
(Boolean) delete group on reaching retreat (true) or take up defensive positions (false).  

**Usage:**  
`[_group,[[west],300],10,[1000,1000],false] spawn fen_fnc_retreatGroup;`

**Module Available:** Yes

## Rolling Barrage

**Function:** fen_fnc_rollingBarrage

**Description:** Spawns a rolling barrage.

**Parameters:**  
(Array) start location for first shell.  
(Scalar) direction of barrage.  
(Scalar) x axis number of shells. Default 10.  
(Scalar) x axis shell spacing. Default 10.  
(Scalar) x axis delay between shells. Default 1.  
(Scalar) y axis number of rows. Default 5.  
(Scalar) y axis row spacing. Default 5.  
(Scalar) y axis delay between rows. Default 1.  
(String) shell class name.  

**Usage:**  
`[[1000,1000],0,10,5,1,10,10,1,"Sh_82mm_AMOS"] spawn fen_fnc_rollingBarrage;`

**Module Available:** Yes

## Scramble Crew

**Function:** fen_fnc_scrambleCrew

**Description:** Crew of vehicles will start dismounted. Upon detecting enemy they will mount vehicles and either fight or flee.

**Parameters:**  
(Object) Empty vehicle class.  
(Side) Side of vehicle. Default East.  
(Side) Side of enemy. Default West.  
(Scalar) enemy detection radius. Default 500.  
(Array) Array of class names to spawn as clutter around vehicles. Default [].  
(Array) Array of class names to override crew classes. Default [].  

**Usage:**  
`[_vehicle,east,west,500,true,["box","tyres","barrels"],["soldier1","soldier2"]] spawn fen_fnc_scambleCrew;`

**Module Available:** Yes

## Suicide Bomber

**Function:** fen_fnc_suicideBomber

**Description:** Turns a civilian unit into a suicide bomber. Bomber can be on foot or in vehicle. Bomber can be assigned way points. When player is detected bomber will move towards them and boom.

**Parameters:**  
(Object) civilian unit.  
(Boolean) bomb jacket. Default false.

**Usage:**  
`[_unit,true] spawn fen_fnc_suicideBomber;`

**Module Available:** Yes

# Functions for the Scripter

The functions in this section are aimed at those that know how to script. As such documentation here limited as each function can be viewed in the in-game function viewer.

## Air Assault

**Function:** fen_fnc_airAssault

**Description:** A transport helicopter is spawned with crew, the infantry group is spawned and moved into the helicopter.
The helicopter follows the inbound way points and lands at the landing location, where the infantry group will disembark.
Once infantry group is disembarked their script will be execVM'd, the group parameter is passed as a parameter.
The helicopter will then take off, fly outbound way points to the end location where is will despawn.

## Count Owned Units

**Function:** fen_fnc_cntOwnedUnts

**Description:** Many of the functions in FEN_A3 add a group level variable called "fen_ownedBy". In FEN_AIS the fen_ownedBy will be set to the AIS location name. This function can be used to return the number of units alive for number of owned by values.

## Counter Attack

**Function:** fen_fnc_counterAttack

**Description:** This function generates a balance counter attacking enemy on a specified position.
The counter attacking forces are held as a pool, and topped up each time the number of attacking forces falls below the desired ratio i.e. OPFOR to BLUFOR.

## Delete Group

**Function:** fen_fnc_dltGroup

**Description:** Immediately delete all units in a group and their vehicles.

## Find Clear Location

**Function:** fen_fnc_fndClearLoc

**Description:** Returns a location that is clear of objects (buildings, trees, etc) and units of a specified side. Useful when you want to spawn enemy away from players.

## Near Targes

**Function:** fen_fnc_nearTargets

**Description:** Returns array of enemy units near player. This was ripped from BIS function of same name with errors corrected.

## Players In Trigger

**Function:** fen_fnc_playersInTrigger

**Description:** Returns array on players within a trigger.

## Release Sentries

**Function** fen_fnc_releaseSentries

**Description:** Used by fen_fnc_spawnSentries, but can be standalone used to release a group from "disableAI "PATH"" when enemy are within range.

## Return Building Positions

**Function:** fen_fnc_rtnBuildingPos

**Description:** Returns array of buildingPos for all nearby buildings. Optional array of building classes to exclude can be passed.

## Say 3D

**Function:** Runs the say3D command if player is here. Probably better using remoteExec nowadays.

## Spawn Group

**Function:** fen_fnc_spawnGroup

**Description:** Uses the BIS_fnc_spawnGroup function with a few extra bits and pieces.

## Spawn Vehicle

**Function:** fen_fnc_spawnVehicle

**Description:** Uses the BIS_fnc_spawnVehicle function with a few extra bits and the ability to say if vehicle is crewed or empty.

## Vehicle Assault

**Functions:** fen_fnc_vehAssault

**Description:** Same as air assault but in land vehicles Doh!.


