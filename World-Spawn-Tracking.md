Server Utilities has the ability to track the world’s spawn point should it ever change.

## Detecting spawn point change
If the world spawn ever changes, the function tag `#server_utils:spawn_changed` will run.

## Keeping entities at world spawn
If there are entities you wish to keep at world spawn, applying the tag `spawnlocked` will teleport them to world spawn if it ever changes.