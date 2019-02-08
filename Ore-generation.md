You can add custom ore generation for individual dimensions in the `INIT` section of the config script. The general syntax is:  
`add("oregen", <dimId>, <targetBlock>, <veinsPerChunk>, <oreVein>, <mode>, <heights>);`
- `<dimId>`: the numerical id of the dimension to generate in.
- `<targetBlock>`: a string or Array `[]` of strings specifying wich blocks to replace.  
For example `["minecraft:stone", "minecraft:netherrack"]` would generate ore in both stone and netherrack. The following formats are possible:
    - `"modId:blockId"` represents all block state variants of a block
    - `"modId:blockId@meta"` represents a single block state
    - `"ore:oreDictName"` represents all blocks registered under the OreDictionary entry `oreDictName`.  
- `<veinsPerChunk>`: the number of ore veins to generate per chunk which may be a fractional number. For example `2.2` veins per chunk means 80% of the chunks have 2 veins and 20% of the chunks have 3 veins.
- `<oreVein>`: is an ItemStack value representing the block to generate in each vein, where the stack size specifies the number of blocks per vein. For example `8 * it("minecraft:iron_ore")` would generate 8 block sized veins of iron ore.
- `<mode>`: the height distribution mode which may be one of
    - `"even"` spreads ore veins evenly between `minY` and `maxY`.  
`<heights>`= `[minY, maxY]#`
    - `"centered"` spreads ore veins between `minY` and `maxY` with (~ 2x) higher density towards `mainY`.  
`<heights>`= `[minY, mainY, maxY]#`
    - `"gaussian"` spreads ore veins with a Gaussian distribution centered around `mainY` with standard deviation `devY`.  
`<heights>`= `[mainY, devY]#`

## Removing existing ore generation
The vanilla ore generation can be disabled for individual ores by setting the corresponding `disable_ore` variable to `true`.  
This affects Overworld and Nether ore generation.

Modded ore generation can only be disabled via the respective mod's config if it provides such an option (usually they do).