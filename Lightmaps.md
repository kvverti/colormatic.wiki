# Lightmaps

Colormatic allows you to define lightmaps on a per-dimension basis. Lightmap files are stored in `colormatic:lightmap/<dimensionId>`, where `<dimensionId>` is the string name of the dimension. Use the simple name for vanilla dimensions (e.g. `overworld.png`) and the full name for modded dimensions, replacing the `:` in the ID with a `/` (e.g. `twilightforest/twilight_forest.png`).

Colormatic also supports loading lightmaps from the Optifine lightmap directory (`minecraft:optifine/lightmap/`). For backwards compatibility reasons, lightmap files in this directory follow the original MCPatcher convention of naming the lightmap after the integer dimension ID (e.g. `world0.png` for the overworld or `world7.png` for the twilight forest).

## Lightmap Image Format

Colormatic lightmaps must be either 32 or 64 pixels high and at least two pixels wide. The upper Nx16 region defines sky light colors. Each row corresponds to a sky light level (top 0). The rightmost column is used when lightning is flashing, and the other columns are used depending on the time of day*, with night at the leftmost column and day at the second to rightmost.

The lower Nx16 region defines block light colors. Each row corresponds to a light level in the same way as the upper Nx16 region, but the block light columns are randomly sampled in order to simulate flicker.

Optionally, the lightmap may be made 64 pixels high, in which case the lower two regions define light colors for the night vision status effect in the same way as above.

For detailed documentation of the lightmap format, see the [MCPather lightmap documentation](https://bitbucket.org/prupe/mcpatcher/wiki/Lightmaps) and [Alvoria's lightmap tutorial](https://www.minecraftforum.net/forums/mapping-and-modding-java-edition/resource-packs/resource-pack-discussion/1256353-making-lightmaps-an-mcpatcher-tutorial) (slightly outdated). Note that in Colormatic there is no unused space in the lightmap regardless of size, unlike the original MCPatcher implementation.

_* Note: Columns in the sky light map do not actually correspond to day time, rather they correspond to "ambience". Ambience is lowered at night, when raining, and when the wither is out. This is especially the case for dimensions other than the overworld, where ambience may be some fixed value regardless of the time of day. Note also that some dimensions (such as the nether and end) do not give off sky light whatsoever._

## Color Blending

Colormatic blends lightmap colors in the following circumstances. Sky light colors are blended between different ambiences (for example, during sunrise and sunset) in order to create a smooth transition between colors. Also, the final light color at a particular position is determined by taking the maximum of the red, green, and blue channels of the colors corresponding to the sky and block light levels at that position. This may result in seemingly brighter light when block and sky light are both high, especially if block and sky light have substantially different hues.

Colormatic allows you to tune both of these blending behaviors by defining a file `colormatic:lightmap.json` with the following keys.

**Property:** `blendAmbience`  
**Default:** `true`  
**Description:** Whether to blend ambience transitions (e.g. sunrise and sunset).

**Property:** `blockWane`  
**Default:** `15`  
**Description:** If sky light is greater than block light at a position, then the color for the block light level is taken from the row corresponding to `block - (sky - blockWane)`. This has the result of dimming block light when in the presence of high sky light levels. Lower values result in dimmer block light. The default (`15`) is equivalent to no waning.