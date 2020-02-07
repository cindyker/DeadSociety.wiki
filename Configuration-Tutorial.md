## ▒ How to Disable/Enable features such as Block-Placement, Block-Use, Block-Breaking & Block-Entities

**Tutorial Example:**

The below materials are 1.13 as an example, please make sure the materials are in the same version your server is running/supporting.

```
Enable:                                            Disable:
allow-certain-blocks-from-breaking:                allow-certain-blocks-from-breaking: [] 
- STONE_BUTTON                                     #- STONE_BUTTON
- BIRCH_BUTTON                                     #- BIRCH_BUTTON
- ACACIA_BUTTON                                    #- ACACIA_BUTTON
- DARK_OAK_BUTTON                                  #- DARK_OAK_BUTTON 
- JUNGLE_BUTTON                                    #- JUNGLE_BUTTON
- SPRUCE_BUTTON                                    #- SPRUCE_BUTTON
- OAK_BUTTON                                       #- OAK_BUTTON
- CHEST                                            #- CHEST
- TRAPPED_CHEST                                    #- TRAPPED_CHEST
- TORCH                                            #- TORCH
- WALL_TORCH                                       #- WALL_TORCH
- COBWEB                                           #- COBWEB
```

**Explanation:**

```
allow-certain-blocks-from-breaking: [] <-
```

If you don't want to remove the types above but disable this feature, add `[]` as mentioned above and add `#` before each material type.

This tutorial is for all the options as mentioned above not only this specific option such as `enable-mob-spawning`, `allow-certain-blocks-placement` or `cancel-certain-blocks-from-opening`.