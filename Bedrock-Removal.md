It is common for dimensions to generate Bedrock at their top and/or bottom end. To deal with this, this mod provides its own bedrock removal feature.

To register removal of a bedrock layer just add the following line to the `INIT()` section of the config:  
`add("bedrockRepl", <dimId>, "<repBlock>", [<minY>, <maxY>]#);`
* `<dimId>` must be replaced with the numerical id of the dimension where a bedrock layer is to be removed.
* `<repBlock>` must be replaced with the resource id (see `F3`-`H`) enclosed in `" "` of the block to place instead of bedrock. If it has a special metadata value, the `resource:id` is followed by `@` and this value.
* `<minY>` and `<maxY>` must be replaced with the lower (inclusive) and upper (exclusive) height bound where bedrock is expected to be generated. _It is not recommended to simply set them to 0 and 256 because this would cause unnecessary lag during world generation since all the blocks would need to be scanned._

## Some examples:
```
INIT() {
    add("bedrockRepl", 0, "minecraft:air", [0, 5]#);
    !replace the Overworld bedrock layer (ranging between heights 0-5) with air.
    !Note: Replacing bottom bedrock layers with air is recommended if the dimension below has an open sky so the expected block on the other side is air too.
    
    add("bedrockRepl", -1, "minecraft:netherrack", [123, 128]#);
    !replace the ceiling bedrock layer in the nether (ranging between heights 123-128) with regular netherrack.
    
    ...
}
```