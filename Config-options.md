This page outlines each of the config options in `vintagefix.properties` and what they do.

## `mixin.backports.new_world_name`

Backports the new naming scheme that modern versions of Minecraft use for duplicated new world names (`New World (5)` instead of `New World------`). Makes having many new worlds significantly less aggravating to manage.

## `mixin.backport.white_button_text`

If the [Modernity](https://legacy.curseforge.com/minecraft/texture-packs/modernity) resource pack is installed, makes button text stay white when hovered, like modern versions of Minecraft, rather than turning yellow on hover.

## `mixin.blockstates`

Significantly reduces the memory usage & construction time of block states by backporting [FerriteCore](https://www.curseforge.com/minecraft/mc-mods/ferritecore)'s optimizations.

## `mixin.branding`

Adds VintageFix to the Forge, MCP, etc. version list on the title screen.