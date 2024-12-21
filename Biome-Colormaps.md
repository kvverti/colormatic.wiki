# Biome Colormaps

Biome colormaps allow you to define color overlays for block states based on biome. In Colormatic, biome colormaps are defined in `.json` files. For those familiar with Optifine's custom colors, these files have a structure similar to the Optifine custom colors `.properties` files.

The following colormaps are predefined and have the same functionality as in Optifine.
* `colormatic:colormap/water.json` - determines the color of water (and anything waterlogged)
* `colormatic:colormap/fog0.json` - determines the color of overworld fog
* `colormatic:colormap/sky0.json` - determines the color of overworld sky
* `colormatic:colormap/birch.json` - determines the color of birch leaves
* `colormatic:colormap/pine.json` - determines the color of spruce leaves
* `colormatic:colormap/underwater.json` - determines the color of underwater fog
* `colormatic:colormap/underlava.json` - determines the color of under-lava fog

Additional biome colormaps may be defined in `colormatic:colormap/custom/`, again similarly to Optifine. Any of the above files may be replaced with a similarly named `.png` file (e.g. `colormatic:colormap/water.png`) if the default options are okay.

## Colormap Options

Biome colormaps have the following options.

**Option:** `format`  
**Default:** `"vanilla"`  
**Description:** The format of the colormap image. The `vanilla` format is the temperature-humidity gradient, the `grid` format is the mcpatcher biome grid, and the `fixed` format is an imageless single-color format. `vanilla` colormaps must be 256x256 pixels, and `grid` colormaps may be any dimensions.

**Option:** `blocks`  
**Default:** `[ "minecraft:<filename>" ]`  
**Descrption:** A list of block states this colormap applies to. The format for these is identical to the mcpatcher block descriptor format, repeated here as follows. A block descriptor is made up of a block ID (namespace defaulting to `minecraft`) optionally followed by `:` and a `:`-separated list of block state property-value pairs. Properties may match multiple values by specifying a comma-separated list of values. If the block represents a fluid (such as `minecraft:water`), then all blocks that use this fluid (such as waterlogged blocks and bubble columns) are also tinted. Examples:
* `grass_block`
* `minecraft:spruce_leaves`
* `redstone_ore:lit=true`
* `minecraft:lever:attach=wall:facing=north,south`

The following pseudo-block states may also be listed in order to match sky, fog, and fluid fog.
* `colormatic:sky:dimension=<dimID>`: Sky colors
* `colormatic:sky_fog:dimension=<dimID>`: Fog colors
* `colormatic:fluid_fog:fluid=<fluidID>`: Underwater/under-fluid colors

When writing the namespace of a dimension or fluid ID in the above three pseudo-block states, use a `/` instead of `:`.
* `colormatic:sky_fog:dimension=minecraft/the_nether`
* `colormatic:fluid_fog:fluid=minecraft/lava`

**Option:** `source`  
**Default:** `"./<filename>.png"`  
**Description:** For `vanilla` and `grid` formats, the image from which colors are taken. The file path must be a valid resource location (e.g. no spaces or capital letters), except that it may begin with one of the following prefixes.
* `./`: Image path is relative to the directory of the colormap file.
* `~/`: Image path is relative to the directory `minecraft:optifine/`.

**Option:** `color`  
**Default:** *format-defined*  
**Description:** The color of items in the inventory for `vanilla` and `grid` formats, and the sole color for `fixed` format. The color is defined using string hexadecimal (e.g. `1a2b3c`). The default for the `vanilla` format is the color of the pixel at position (127, 127). The default for the `grid` format is the color in the first column at altitude `y=63`. The default for the `fixed` format is `"ffffff"` (white).

### Grid Colormap Options
When using the `grid` format, these additional options are available.

**Option:** `layout`  
**Default:** *location-specific*  
**Description:** Determines the default assignment of biomes to columns of the grid. See the dedicated page for details on each value.

**Option:** `grid`  
**Default:** `[]`  
**Description:** This defines which columns in the colormap image correspond to which biomes. Each element of the list is an object with the following keys.
- `biomes`: (required) a list of biome IDs (e.g. `minecraft:ocean`)
- `column`: (required) an integer identifying a column in the colormap image (0 is the leftmost).
- `width`: (default: 1) specifies how many columns to the should also be used to color the given biomes (with `width > 1` using additional columns to the right).

Alternatively, any element can be replaced with a string specifying a single biome ID. In this case, the width defaults to 1 and the column is automatically incremented.

If `grid` is nonempty, then _only_ the listed biomes are colored according to the map. This allows you to define a base biome colormap that applies to all biomes, and then define overrides for specific biomes. It also allows you to define colormaps for modded biomes without depending on the modded biome's internal integer ID.

For example, the the following colormap will result in something like the vanilla swamp color distribution.
```json
{
  "format": "grid",
  "grid": [
    {
      "biomes": ["swamp", "swamp_hills"],
      "column": 0,
      "width": 2
    }
  ]
}
```

**Option:** `yVariance`  
**Default:** `0`  
**Description:** Controls altitude noise. For a block at altitude `y`, the pixel chosen will be in the vertical range `y +- yVariance`, determined randomly (but consistently).

**Option:** `yOffset`  
**Default:** `0`  
**Description:** Controls colormap sampling by altitude. A block at altitude `y` will have its color taken from the pixel at the vertical position `y - yOffset`, floored at `0`. Since Minecraft 1.18, negative Y coordinates are valid, so a negative `yOffset` is needed to have a vertical color gradient below `y = 0`.

## Example Colormaps

This colormap changes the color of ice depending on the biome (using the vanilla format).

```json
{
  "source": "./ice.png",
  "blocks": [ "ice", "frosted_ice" ]
}
```

This colormap gets rid of the color applied to sugar cane by vanilla. Note that the default `color` for the `fixed` format is already white, so it doesn't need to be defined in the file.

```json
{
  "format": "fixed",
  "blocks": [ "sugar_cane" ]
}
```

These two files override the overworld sky colors. The first defines a base colormap, while the second provides overrides for swamp and roofed forest biomes.

```json
{
  "source": "sky_base.png",
  "blocks": [ "colormatic:sky:dimension=overworld" ]
}
```

```json
{
  "format": "grid",
  "source": "sky_override.png",
  "blocks": [ "colormatic:sky:dimension=overworld" ],
  "grid": [
    {
      "biomes": [ "swamp", "swamp_hills" ],
      "column": 0
    },
    {
      "biomes": [ "roofed_forest" ],
      "column": 1
    }
  ]
}
```