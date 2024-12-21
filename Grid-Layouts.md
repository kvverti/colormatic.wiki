# Grid Layouts
Grid layouts are preset options for how biomes are assigned to columns of a grid format colormap. When creating a colormap that should apply to all biomes, using a layout can be easier than manually assigning each biome a column. Grid layouts are specified in the `layout` property of a grid colormap. The possible layouts are the following.

- `default` (default for colormaps in the `colormatic` namespace): This layout assigns each vanilla biome to the column corresponding to its raw ID, and assigns each custom biome to the column corresponding to the vanilla biome with the closest temperature and humidity.
- `stable`: This layout assigns each vanilla biome to a specific column, and assigns each custom biome to the column corresponding to the vanilla biome with the closest temperature and humidity. This layout is guaranteed to be stable across all future versions, and is recommended for new colormaps.
- `legacy`: This layout matches the behavior of Colormatic before Minecraft 1.18. The column assigned to a vanilla biome is determined by what its raw ID was in Minecraft 1.17. Newer vanilla biomes are assigned the column of the biome with the closest temperature and humidity, and custom biomes are assigned columns starting at 176, ordered by increasing raw ID (usually alphabetical order).
- `optifine` (default for colormaps in the `minecraft:optifine` namespace): This layout assigns each biome (vanilla and custom) to the column corresponding to its raw ID, mirroring the current behavior of Optifine.

## Stable Biome Order
This order defines the column of each vanilla biome, and is guaranteed to remain unchanged through all future versions.

Column | Biome
-------|------
0 | `minecraft:the_void`
1 | `minecraft:plains`
2 | `minecraft:sunflower_plains`
3 | `minecraft:snowy_plains`
4 | `minecraft:ice_spikes`
5 | `minecraft:desert`
6 | `minecraft:swamp`
7 | `minecraft:forest`
8 | `minecraft:flower_forest`
9 | `minecraft:birch_forest`
10 | `minecraft:dark_forest`
11 | `minecraft:old_growth_birch_forest`
12 | `minecraft:old_growth_pine_taiga`
13 | `minecraft:old_growth_spruce_taiga`
14 | `minecraft:taiga`
15 | `minecraft:snowy_taiga`
16 | `minecraft:savanna`
17 | `minecraft:savanna_plateau`
18 | `minecraft:windswept_hills`
19 | `minecraft:windswept_gravelly_hills`
20 | `minecraft:windswept_forest`
21 | `minecraft:windswept_savanna`
22 | `minecraft:jungle`
23 | `minecraft:sparse_jungle`
24 | `minecraft:bamboo_jungle`
25 | `minecraft:badlands`
26 | `minecraft:eroded_badlands`
27 | `minecraft:wooded_badlands`
28 | `minecraft:meadow`
29 | `minecraft:grove`
30 | `minecraft:snowy_slopes`
31 | `minecraft:frozen_peaks`
32 | `minecraft:jagged_peaks`
33 | `minecraft:stony_peaks`
34 | `minecraft:river`
35 | `minecraft:frozen_river`
36 | `minecraft:beach`
37 | `minecraft:snowy_beach`
38 | `minecraft:stony_shore`
39 | `minecraft:warm_ocean`
40 | `minecraft:lukewarm_ocean`
41 | `minecraft:deep_lukewarm_ocean`
42 | `minecraft:ocean`
43 | `minecraft:deep_ocean`
44 | `minecraft:cold_ocean`
45 | `minecraft:deep_cold_ocean`
46 | `minecraft:frozen_ocean`
47 | `minecraft:deep_frozen_ocean`
48 | `minecraft:mushroom_fields`
49 | `minecraft:dripstone_caves`
50 | `minecraft:lush_caves`
51 | `minecraft:nether_wastes`
52 | `minecraft:warped_forest`
53 | `minecraft:crimson_forest`
54 | `minecraft:soul_sand_valley`
55 | `minecraft:basalt_deltas`
56 | `minecraft:the_end`
57 | `minecraft:end_highlands`
58 | `minecraft:end_midlands`
59 | `minecraft:small_end_islands`
60 | `minecraft:end_barrens`
61 | `minecraft:mangrove_swamp`
62 | `minecraft:deep_dark`
63 | `minecraft:cherry_grove`