Server Utilities features username change detection.

## Function tag
When a player logs in with a new username, Server Utilities will run the function tag `#server_utils:player_changed_name` as the player who changed their name. This is run before [[Player Registration]] and [[Player Join Detection|Player Joining and Leaving Detection]].

In addition, the player and their [[Player-Tracking Marker|Player-Tracking Markers]] will have the tag `current_player`.

## Updating data
When a player changes their name, their [[Player ID|Player ID System]] and [[Registration Level|Player Registration]] are updated automatically by Server Utilities. This is done before `#server_utils:player_changed_name` is run.