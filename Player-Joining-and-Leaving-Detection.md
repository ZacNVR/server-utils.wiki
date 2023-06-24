Server Utilities provides function tags which run when players join or leave the server.

## Join Detection
When a player joins the game, the function tag `#server_utils:player_join` is run as the player(s) who joined. This will occur after any [[Player ID|Player ID System]] updates, the spawning of [[Player-Tracking Markers]] and [[Player Registration]].

## Leave Detection
The function tag `#server_utils:player_leave` will be run when a player leaves the game. It is run as all the [[Player-Tracking Markers]] whose corresponding player left.