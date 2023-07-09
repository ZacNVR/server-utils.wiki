Server Utilities assigns each player a player-tracking marker. These can be used to store data related to a player that is maintained across name changes.

## Properties
Player-tracking markers have a score in the `owner_id` objective equal to their player's [[Player ID|Player ID System]] (stored in the `player_id` objective). 

Each of these markers also has the tag `player_tracker`, and thus can be referred to using `@e[type=marker,tag=player_tracker]`.

In addition, each marker stores its player's username as a string of raw JSON text in the data tag `data.username`. If for any reason this tag is absent in a marker upon [[Data Pack Loading]], its value will be set to `'"Unknown"'`. This tag is updated every time a player joins the server but before the running of [[Username Change Detection]], [[Player Registration]] and [[Player Joining Detection|Player Joining and Leaving Detection]].

## Spawning
The spawning of player-tracking marker is handled entirely by Server Utilities. A new marker is spawned for each new player that joins the server. If a player changes their username, they are not spawned a new marker, but maintain their old one.

Player-tracking markers are spawned and ready to use before [[Username Change Detection]], [[Player Registration]] and [[Player Joining Detection|Player Joining and Leaving Detection]].

## Finding a Marker of a Given Player
### Using a Scoreboard Value
Let's suppose you are running a command as some player and you are trying to run a command as their marker. This can be done by:
1. Setting the score of some fake player scoreholder equal to the player's ID
2. Running as all player markers and checking if their score in `owner_id` matches the fake player

Here is such an example
```mcfunction
scoreboard players operation id var = @s player_id
execute as @e[type=marker,tag=player_tracker] if score @s owner_id = id var ...
```

### Using a Player Tag
One can also give the player in question a unique tag so that they can be found and their score directly found. This is generally less efficient than using a scoreboard value, but can be more useful for readability if that specific player is needed again from the marker's context (or some context other than the player themselves). When the tag is no longer needed, it should be removed.

Here is such an example
```mcfunction
tag @s add unique_tag
execute as @e[type=marker,tag=player_tracker] if score @s owner_id = @p[tag=unique_tag] player_id ...
tag @s remove unique_tag
```