Each player's username is automatically stored by Server Utilities as a raw JSON string.

## Storage
This is stored in each player's [[Player-Tracking Marker|Player-Tracking Markers]] under the location `data.username`. This is updated every time a player joins the server. If the marker is missing its username data upon [[Data Pack Loading]], it will store the value `'"Unknown"'` in `data.username`.

## Displaying
A player's username can be displayed using the following JSON text string, given `@s` is the player's [[Player-Tracking Marker|Player-Tracking Markers]].
```json
{"nbt":"data.username","entity":"@s","interpret":true}
```
