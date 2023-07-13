The Player ID system is a major feature of Server Utilities. It assigns each player a unique value on the scoreboard objective `player_id`.

Each player also has a [[Player-Tracking Marker|Player-Tracking Markers]] associated with them, which has a score in the objective `owner_id` equal to that player's ID.

## Updating of Player ID
Player IDs are maintained across username changes, i.e. changing one's username will not change their ID.

The assignment and updating of one's player ID occurs before [[Username Change Detection]], [[Player Registration]] and [[Player Joining Detection|Player Joining and Leaving Detection]], so a player's ID will be correct when these mechanisms are called.

## Testing Valid IDs
Player IDs are assigned in increasing numeric order, i.e. the first player to join gets ID 1, second player gets ID 2, etc. The next ID to be assigned is stored as a scoreholder in the `player_id` objective, called `#counter`. Values less than `#counter` (and greater than zero) are valid IDs.

## Note on Scoreboard Objectives
The `player_id` objective is created and maintained by Server Utilities and should NOT be written to by other data packs. `player_id` can be freely read from, but it is not designed to be written to. If you wish to associate entities with players based on their ID, use the `owner_id` objective instead.

This is recommended to ensure that the `player_id` objective can be displayed cleaning to the sidebar and to ensure there are no conflicts with other data packs.

## Triggers
There are three triggers associated with the player ID system. They are all [[Optional Features]], individually configurable in the configuration menu (by running `/function server_utils:config`).

They are as follows.
|Syntax|Description|
|---|---|
|`/trigger get_username set <id>`|Gets the user name of player with ID `<id>`.|
|`/trigger list_all_ids set <page>`|Displays a list of 10 player IDs and their usernames.|
|`/trigger list_ids`|List the usernames and IDs of all online players.|