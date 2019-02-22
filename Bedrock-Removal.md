It is common for dimensions to generate Bedrock at their top and/or bottom end. To deal with this, this mod provides its own bedrock removal features.

There are two ways to remove a block from the world: [Block replacement](#block-replacement) and [Block deactivation](#block-deactivation)

## Block replacement
To register replacement of a bedrock layer just add the following line to the `INIT()` section of the config:  
`add("bedrockRepl", <dimId>, "<repBlock>", [<minY>, <maxY>]#);`
* `<dimId>` must be replaced with the numerical id of the dimension where a bedrock layer is to be removed.
* `<repBlock>` must be replaced with the resource id (see `F3`-`H`) of the block to place instead of bedrock. If it has a special metadata value, the `resource:id` is followed by `@` and this value.
* `<minY>` and `<maxY>` must be replaced with the lower (inclusive) and upper (exclusive) height bound where bedrock is expected to be generated. _It is not recommended to simply set them to 0 and 256 because this would cause unnecessary lag during world generation since all the blocks would need to be scanned._

There is also a more generalized version of this in case you wan't to replace other blocks than bedrock:  
`add("blockRepl", <dimId>, ["<targetBlocks>"...], "<repBlock>", [<minY>, <maxY>]#);`  
where `["<targetBlocks>"...]` is a list of resource id strings specifying the blocks to replace (like in [Ore Gen](Ore-Generation)).

## Block deactivation:
To entirely prevent a block from being generated in the first place add this to the `INIT()` section of the config:  
`rem_block_gen:<dimId> = "<block>";`
* `<dimId>` must be replaced with the numerical id of the affected dimension
* `<block>` must be replaced with the resource id of the block to prevent from generation.

This method differs from the previous replacement method in that:
* **[-]** it removes the block entirely from given dimension (not possible to address specific height ranges). So you would have to manually re add the bedrock layer you wan't to keep.
* **[-]** you can only specify one such block per dimension (can't remove multiple block types this way). This is not a problem if you're only interested in removing bedrock.
* **[+]** it's more performance efficient than replacement
* **[+]** it preserves the original terrain that would otherwise get overridden by the disabled block. This is especially relevant since bedrock usually generates after the terrain generators of this mod.

## Some examples:
```
INIT() {
    add("bedrockRepl", 0, "minecraft:air", [0, 5]#);
    !replace the Overworld bedrock layer (ranging between heights 0-5) with air.
    !Note: Replacing bottom bedrock layers with air is recommended if the dimension below has an open sky so the expected block on the other side is air too.
    
    add("blockRepl", 0, ["minecraft:water", "minecraft:lava"], "minecraft:stone", [1, 6]#);
    !fill up lava and water lakes below y = 6 with stone.
    
    rem_block_gen:-1 = "minecraft:bedrock";
    !remove all bedrock from the nether (both floor and ceiling).
    
    ...
}
```