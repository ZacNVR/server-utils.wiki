Each player's username is automatically stored by Server Utilities as a text component.

## Storage
This is stored in each player's [[Player-Tracking Marker|Player-Tracking Markers]] under the location `data.username`. This is updated every time a player joins the server. If the marker is missing its username data upon [[Data Pack Loading]], it will store the text "Unknown" in `data.username`.

## Displaying
A player's username can be displayed using the following text component, given `@s` is the player's [[Player-Tracking Marker|Player-Tracking Markers]]. It is consistent with both the modern SNBT format and the older JSON format, so it should work in any version.
```json
{"nbt":"data.username","entity":"@s","interpret":true}
```
