The following article contains all the features of Server Utilities intended to be used by data pack makers and server admins.

## Functions
|Function|Description|Article|
|---|---|---|
|`server_utils:config`|Opens the configuration menu.|[[Optional Features]]|
|`server_utils:clear_inventory`|Run as a player to clear and store their inventory.|[[Inventory Clearing and Restoring]]|
|`server_utils:restore_inventory`|Run as a player to restore their inventory (if it was previously cleared by `server_utils:clear_inventory`).|[[Inventory Clearing and Restoring]]|
|<code>server_utils:uninstall</code>|Removes all entities and scoreboard objectives related to Server Utilities and attempts to disable the data pack.|[[Uninstalling]]|
|`server_utils:fix_text/block`|Upgrade JSON text stored in block NBT.|[[Text-fixing macros]]|
|`server_utils:fix_text/entity`|Upgrade JSON text stored in entity NBT.|[[Text-fixing macros]]|
|`server_utils:fix_text/storage`|Upgrade JSON text stored in command storage NBT.|[[Text-fixing macros]]|

## Function Tags
|Function tag|Description|Article|
|---|---|---|
|`#server_utils:load`|Runs after Server Utilities creates all necessary scoreboard objectives but before it checks for required features.|[[Data Pack Loading]]|
|`#server_utils:spawn_loaded`|Runs after world spawn loads for entity processing.|[[Data Pack Loading]]|
|`#server_utils:player_join`|Runs as all players who joined in the last tick.|[[Player Joining and Leaving Detection]]|
|`#server_utils:player_leave`|Runs as all player-tracking markers whose corresponding players left in the last tick.|[[Player Joining and Leaving Detection]]|
|`#server_utils:player_changed_name`|Runs as a player who has joined with a new username.|[[Username Change Detection]]|
|`#server_utils:spawn_changed`|Runs when world spawn changes.|[[World Spawn Tracking]]|
|`#server_utils:1_sec_loop`|Runs every second if enabled.|[[Loops]]|
|`#server_utils:10_sec_loop`|Runs once every 10 seconds if enabled.|[[Loops]]|
|`#server_utils:1_min_loop`|Runs once every minute if enabled.|[[Loops]]|
|`#server_utils:register_player`|Runs if player registration is enabled and a player joins with a registration level below the current value.|[[Player Registration]]|

## Scoreboard Objectives
These are the scoreboard objectives designed to be used by data pack creators. Server Utilities uses some additional objectives not mentioned here, but such objectives are meant for internal use only.
|Objective|Description|Article|
|---|---|---|
|`player_id`|Meant as a read-only objective. Stores the player ID for each player. Additionally, a scoreholder called `#counter` stores one more than the highest ID in use.|[[Player ID System]]|
|`owner_id`|Used for entities associated with players. The value is the player ID of the associated player.|[[Player ID System]]|
|`required_configs`|Used to check if any of the optional features are required by any data packs.|[[Optional Features]]|
|`registration_level`|Meant as a read-only objective. Stores the registration level of each player.|[[Player Registration]]|

## Entities
|Entity|Description|Article|
|---|---|---|
|Player-Tracking Markers (`@e[type=marker,tag=server_utils,tag=player_tracker]`)|These markers can be used to store player information which can be kept across username changes. These markers' score in <code>owner_id</code> corresponds to their players' <code>player_id</code> score. These markers also store their players username in their NBT data at `data.username`.|[[Player-Tracking Markers]]|

## Entity Tags
These tags can be applied to entities for the following effect
|Tag|Description|Article|
|---|---|---|
|`spawnlocked`|Entities tagged with this will stay at world spawn.|[[World Spawn Tracking]]|

## Triggers
The following triggers are [[Optional Features]].
|Tag|Description|Article|
|---|---|---|
|`get_username`|Gets the username of a player with the given ID.|[[Player ID System]]|
|`list_all_ids`|Lists 10 usernames and IDs out of every player who has joined the server.|[[Player ID System]]|
|`list_ids`|Lists the IDs and usernames of every online player.|[[Player ID System]]|