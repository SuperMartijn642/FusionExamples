This example resource pack makes the grass on grass blocks connect to other grass blocks below or diagonally below itself.

There are two parts to accomplishing this:

1. The model for the grass block, `assets/minecraft/models/block/grass_block.json` is overwritten to use a connecting model with connection predicates to connect to grass blocks below itself.
2. The side grass texture, `assets/minecraft/textures/block/grass_block_side_overlay.png` is replaced with a connecting texture and appropriate metadata.

> [!NOTE]  
> This example uses a connecting model to specify what blocks the texture should connect to. The connections can also be set in the texture metadata in which case a connecting model is not needed.

More information is available in the directories of the respective files.

The result will look like this:

![better grass.png](../images/better%20grass.png)
