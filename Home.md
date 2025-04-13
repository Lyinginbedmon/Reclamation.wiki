# Introduction to Decay

"Decay" is the process by which a block of one material becomes another material or otherwise alters its context. Stone bricks may crack, cobblestone may degrade into gravel, iron may rust, and so on. Whilst this mod by default concentrates on such overgrowth and deteriorative effects, however, the decay system itself can be used for a variety of effects based on the loaded datapack.

## Natural vs Artificial

"Natural" decay occurs in the vicinity of players, regardless their dimension or proximity. The naturalDecaySpeed gamerule determines how many decay "updates" are generated per tick, and each decay update affects a random block near a random player, out to a maximum distance determined by the naturalDecayRadius gamerule. The `/reclamation` command includes specific subcommands for ease of accessing and adjusting these gamerules, and their starting values are determined by the server-side config.

"Artificial" decay occurs as the result of the `/reclamation decay` command, affecting one block or a specified region, optionally with just one [decay entry or the entire library](https://github.com/Lyinginbedmon/Reclamation/wiki/Decay-Library). Whilst the decay is calculated within the same period, the results of the decay are applied after calculations, so one block changing into another does not affect the chances of another block in the same region from decaying as well. This makes artificial decay overall very similar to a concentrated application of natural decay, without altering the ultimate results much at all.

Artificial decay is generally recommended for adding extra flair to buildings, whereas natural decay is recommended for adding a little more variety and life to Minecraft worlds during survival play.