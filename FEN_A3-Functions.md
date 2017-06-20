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

## 