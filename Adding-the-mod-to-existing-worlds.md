Since this mod heavily affects world generation, adding its features to an already generated World is not trivial. The mod won't have any effect if you just drop it into the mods folder and launch your savegame without any further configuration.

**Before you proceed, create a backup of your world just in case something goes wrong!**

Normally you would configure your dimension stack and world generation features in the Dimension Stack Editor during world creation (or use the config file). In this case you do the same but instead of clicking `Create new world` at the end, you click `Cancel` and then start your old savegame instead. For multiplayer servers you just do the normal setup with either "config only" or copying the `dimensionstack.dat` from a singleplayer test world over into the server savegame. (see [configuration](General-Configuration))

However, at this point all preexisting chunks would still be missing the portal blocks and other world generation features. Only new chunks would have them generated.

## Adding portals and removing bedrock in existing chunks
There are two ways to do this:

The first option is to set `retrogen_portals = true` in the [mod's config](General-Configuration). This will automatically generate missing portals when updating blocks near the floor or ceiling of the world. Often you would also want to remove bedrock that might otherwise be blocking the portals. For that set `retrogen_portals = 2` instead and also configure [block replacements for bedrock](Bedrock-Removal#block-replacement). *Note: the deactivation method doesn't work for retrogen!*

The second option is to regenerate things manually using the `\ds_regen` command:  
You have to run this command for all affected dimensions and specify a block region by coordinates where it should run. Alternatively you can also run it over all chunks that are currently loaded by using the `loaded` keyword instead of coordinates but this usually only covers a small part of your generated world. Finally you also have to specify in the command what generators you want to run:
- `portals` will generate both floor and ceiling portals (unless you have `ceil_on_demand = true` in the config)
- `blockRepl` will perform all configured [block replacements](Bedrock-Removal#block-replacement).
- `ores` will add all configured [ore generation](Ore-generation). *It always runs with the same random seed so accidentally running it multiple times on the same chunk would **not** cause duplicate ores.*

These usually run relatively fast and should be able to handle even large areas like 4000 x 4000 blocks within a few minutes, depending on how many of the chunks in that region actually exist and how many blocks need to be checked & modified by the generators. The game will continue to run during the process but with a slightly lagging tickrate (+50 ms/tick).
Also, running multiple generators at once is more efficient than running them individually since most of the time is spend loading the chunks from disk.

Full command example: `/ds_regen ~ -2048 -2048 2048 2048 portals blockRepl` (the '~' can be used instead of an explicit dimension id to refer to whatever dimension the player is currently in)

*Remember that all the world generation configurations (including bedrock **replacement**) must be set up **before** you add the `dimensionstack.dat` to your world save, otherwise they won't work! If you messed that up, you must delete the file and add it again with the correct settings.*