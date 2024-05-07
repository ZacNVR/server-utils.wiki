Player registration is an [[Optional Feature|Optional Features]] of Server Utilities which allows a function to be performed when a player joins the server for the first time. There are also registration levels which allows you to give updates to existing players.

## Usage
### Configuration Menu
By running the function `server_utils:config`, the configuration menu will be displayed. From here, player registration can be turned on and the registration level can be set.

### Forcibly Enabling
Player registration can be forcibly enabled by running the following command in a function tagged with `#server_utils:load`.
```mcfunction
scoreboard players add registration required_configs 1
```

While registration level could be modified by data packs, Server Utilities is not designed to handle it, and attempting this could cause conflicts with other packs.

### Running Commands
When a player is below the current registration level, the function tag `#server_utils:register_player` will be run as the player being registered. This runs after [[Player ID|Player ID System]] updates and the spawning of [[Player-Tracking Markers]], but before [[Player Join Detection|Player Joining and Leaving Detection]]. Any functions with this tag should first check for the appropriate registration level before running the necessary command.

### Registration Level
Registration levels allow server owners to add more features over time, applying new things to new players and updating existing players without resetting them entirely.

Let's say you add a data pack which gives players some special item upon joining, say a diamond. This would be a feature of registration level 1, and the following command would be run in a function tagged with `#server_utils:register_player`.
```mcfunction
execute unless score @s registration_level matches 1.. run give @s diamond
```

Let's suppose at a later time, you also want to give players a score of 100 in an objective called `money`. This would be a feature of registration level 2, and so the registration level should be increased in the configuration menu. The following command would be run in a function tagged with `#server_utils:register_player`.
```mcfunction
execute unless score @s registration_level matches 2.. run scoreboard players set @s money 100
```

Registration level is then updated by Server Utilities after calling `#server_utils:register_player`.