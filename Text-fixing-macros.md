> *This feature is only available for Minecraft 1.21.5 and above*

Minecraft's text component format received a considerable update in 1.21.5. Minecraft's "Data Fixer-Upper" is generally useful for updating NBT fields that the game knows to interpret as text components. But if you have stored JSON text components in custom NBT locations, these will not be updated automatically. As such, Server Utilities includes macros to upgrade JSON text to the new NBT format.

## Blocks
The function `server_utils:fix_text/block` updates JSON text components in block NBT. It runs at the current block location (`~ ~ ~`).

Usage: `function server_utils:fix_text/block {path:"foo.bar"}`

Where `foo.bar` is the [NBT path](https://minecraft.wiki/w/NBT_path). 

## Entities
The function `server_utils:fix_text/entity` updates JSON text components in entity NBT. It runs as the current entity (`@s`).

Usage: `function server_utils:fix_text/entity {path:"foo.bar"}`

Where `foo.bar` is the [NBT path](https://minecraft.wiki/w/NBT_path).

## Command storage
The function `server_utils:fix_text/storage` updates JSON text components in [storage](https://minecraft.wiki/w/Command_storage) NBT.

Usage: `function server_utils:fix_text/storage {path:"foo.bar",storage:"namespaced:id"}`

Where `foo.bar` is the [NBT path](https://minecraft.wiki/w/NBT_path) and `namespaced:id` is the ID of a [command storage](https://minecraft.wiki/w/Command_storage).