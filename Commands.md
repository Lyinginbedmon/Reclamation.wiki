Reclamation features a single catch-all command, `/reclamation`, with a selection of subcommands for ease of use.

# Settings
Each of the following subcommands have three variations: get, set, and reset. `/reclamation [x] get` will return the current setting value, `/reclamation [x] set [value]` will change the setting value, and `/reclamation [x] reset` will return the setting to the value specified in the server config. These settings are also modifiable as gamerules using the vanilla `/gamerule` command.

## `/reclamation rate`

This subcommand manages how many natural decay updates happen per ingame tick (of which there are 20 per second, given optimal conditions). Its value is 3 by default.

Note: By virtue of Minecraft having 20 ticks per second, every integer of this setting constitutes an additional 20 decay ticks per ingame second. Every 10 decay rate is therefore another 200 decay ticks per second, every 100 another 2000, etc. etc. This means that the decay system can quickly cause significant lag if the rate is set too high.

## `/reclamation radius`

This subcommand manages how far away from any given player a natural decay update can be. Its value is 50 blocks by default.

## `/reclamation spawn`

This subcommand manages whether or not natural decay updates can happen within the boundaries of the Overworld spawn radius. Its value is true by default.

# Decay
## `/reclamation chance`
* `/reclamation chance [block position]`
* `/reclamation chance [block position] [decay entry]`

This subcommand calculates the chance of a block decaying. It can optionally return the chance of it decaying by a specific [decay entry in the library](https://github.com/Lyinginbedmon/Reclamation/wiki/Decay-Library) or its chances across all applicable entries.

## `/reclamation decay`
* `/reclamation decay [block position]`
* `/reclamation decay [block position 1] [block position 2]`
* `/reclamation decay [block position 1] [block position 2] [decay entry]`

This subcommand artificially decays the given block position or region bounded by two block position, and can also apply one specific decay entry to the region. This can be useful for testing a work-in-progress datapack or adding some visual flair to a Creative build.