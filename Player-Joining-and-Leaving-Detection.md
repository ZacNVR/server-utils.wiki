Server Utilities provides function tags which run when players join or leave the server.

## Join detection
When a player joins the game, the function tag `#server_utils:player_join` is run as the player(s) who joined. This will occur after any [[player ID|Player ID System]] updates, the spawning of [[player-tracking markers|Player-Tracking Markers]] and [[player registration|Player Registration]].

## Leave detection
The function tag `#server_utils:player_leave` will be run when a player leaves the game. It is run as all the [[Player-Tracking Markers]] whose corresponding player left.

## Example
For a simple example, let's consider displaying a title to anyone who joins the server, and displaying a goodbye message in the server's chat. We will assume our example pack's namespace is `example`, and that Server Utilities (v2.0.0 and above) is running on the same world.

### Creating the functions
We will need two functions in the pack's `data/example/function` folder (or `data/example/functions` prior to 1.21). First, we can call the player join function `hello.mcfunction` (where @s is the player who has joined) with the following text:
```mcfunction
#example:hello
title @s title "Welcome to the server!"
```

Then, we can call the player leave function `goodbye.mcfunction` (where @s is the player-tracking marker of the player who has left) with the following text:
```mcfunction
#example:goodbye
tellraw @a ["Goodbye, ", {"nbt":"data.username","entity":"@s"}]
```

It should be noted that the above also utilises the username storage functionality of player-tracking markers to display the player's username as part of the goodbye message.

### Function tags
In order to make these functions actually trigger at the appropriate time, they must be put under the appropriate function tags, defined in `data/server_utils/tags/function` (or `data/server_utils/tags/functions` prior to 1.21). 

Create a file `player_join.json` with the following text:
```json
{
    "values": [
        "example:hello"
    ]
}
```

Similarly, create `player_leave.json` with the following text.
```json
{
    "values": [
        "example:goodbye"
    ]
}
```

In these files, `example:hello` and `example:goodbye` are the namespaced IDs of the functions we wish to use.

