Server Utilities has a few optional features which can be turned on and off at will or can be forcibly enabled by data packs. Namely, these features include [[loops|Loops]], the [[player registration|Player Registration]] system and the [[player ID|Player ID System]] triggers.

## Configuration menu
Server Utilities has a chat-based configuration menu that can be opened by running the function `server_utils:config`.

Opening this menu will enable you to turn any optional feature on or off and change the current registration level. All features are off by default and registration level is set to 1.

![In-game configuration menu](https://github.com/user-attachments/assets/45ac89ba-f45b-4992-a64d-3a198f62d8b9)

### Turning off required features
Data packs can forcibly enable optional features (see below). If this is the case, the on button will appear orange in the configuration menu.

These features can still be turned off, however, by clicking the off button as usual. A confirmation message will pop up, and clicking confirm will disable the feature.

## Forcibly enabling features
If any data pack should require the use of one of the optional features, it should be forcibly enabled. This can be done with the following command, run in a function tagged with `#server_utils:load`.
```mcfunction
scoreboard players add <feature> required_configs 1
```
`<feature>` should be replaced by the following scoreholder for each given feature.

|Feature|Scoreholder|
|---|---|
|1 second loop|`1_sec_loop`|
|10 second loop|`10_sec_loop`|
|1 minute loop|`1_min_loop`|
|Player registration|`registration`|

Note that the player ID triggers cannot be forcibly enabled, since they are meant as server features and are not for data pack creators.

