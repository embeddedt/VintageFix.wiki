This page outlines each of the config options in `vintagefix.properties` and what they do.

## `mixin.backports.new_world_name`

Backports the new naming scheme that modern versions of Minecraft use for duplicated new world names (`New World (5)` instead of `New World------`). Makes having many new worlds significantly less aggravating to manage.

## `mixin.backport.white_button_text`

If the [Modernity](https://legacy.curseforge.com/minecraft/texture-packs/modernity) resource pack is installed, makes button text stay white when hovered, like modern versions of Minecraft, rather than turning yellow on hover.

## `mixin.blockstates`

Significantly reduces the memory usage & construction time of block states by backporting [FerriteCore](https://www.curseforge.com/minecraft/mc-mods/ferritecore)'s optimizations. Disabling this option will significantly reduce the effectiveness of the mod.

## `mixin.branding`

Adds VintageFix to the Forge, MCP, etc. version list on the title screen.

## `mixin.bugfix.exit_freeze`

Fixes a bug (likely in vanilla, but seemingly exacerbated by some mods) where the game freezes when trying to exit due to the integrated server stopping too early.

## `mixin.bugfix.extrautils`

Disabled by default due to lack of testing. Attempts to fix the issue where placing items into an already populated Extra Utilities machine slot causes some items to be voided.

## `mixin.bugfix.slow_tps_catchup`

Fixes [MC-121196](https://bugs.mojang.com/browse/MC-121196), a bug preventing the server from catching up on lost ~~sleep~~ ticks.

## `mixin.bugfix.tab_complete_ddos`

Works around an annoying problem in modpacks where attempting to autocomplete the name of a block/item for commands like `/give` causes the game to freeze for huge amounts of time, by limiting the number of entries shown at once.

## `mixin.chunk_access`

Implements some minor optimizations (inspired by modern versions of Minecraft & Lithium) to chunk & block retrieval.

## `mixin.dynamic_resources`

Rewrites the game's model loading & baking systems to be dynamic, loading models when they are first accessed or rendered, rather than all at startup. Models are also allowed to unload if they have not been used in a while. This massively improves runtime memory usage & also reduces launch time somewhat. Partially compatible with OptiFine, but there may be some bugs/crashes and using large texture packs may not work.

Disabling this option will significantly reduce the effectiveness of the mod.

## `mixin.dynamic_structures`

Allows the game to unload structure files that have not been referenced in a while.

## `mixin.jar_discoverer_cache`

Speeds up Forge's JAR file discovery logic. Port of a similar optimization from the 1.7.10 mod CoreTweaks.

## `mixin.mod_opts.agricraft`

Optimizes AgriCraft to use a bit less memory.

## `mixin.model_optimizations`

These optimizations deduplicate redundant model data & use simpler data structures where possible, aiming to minimize the memory usage of loaded models.

## `mixin.resourcepacks`

Optimizes accessing the contents of mod JARs and resource packs, to speed up launch time.

## `mixin.textures`

Simplifies & parallelizes the texture loading process, greatly speeding up texture load times even on modest hardware. Not compatible with OptiFine (will be disabled automatically).

## `mixin.version_protest`

Changes the version name from 1.12.2 to 12.2 LTS.