# Further Ideas

### Programming Block
 - **Item Name:** ____  
 - **Type:** Block  
 - **Recipe:** Unknown - should be somewhat advanced, but not too hard to obtain either.  
 - **Usage:** To program advanced redstone circuitry inside of a single block.  
 - **Description:** The player can Right Click on the block to open the programming interface. This UI is mostly just a word processor of sorts with some extra bits. The goal is to make a simple IDE in the game. A main area to write logic, maybe a window on the side for a wiki integration so you can either browse the wiki or select a word and see more information on it. Maybe a window below that for any console output (errors, warnings, syntax issues, general output).   

### Devstone Dust
 - **Item Name:** ____  
 - **Type:** Item  
 - **Recipe:** Perhaps some way of transforming redstone into devstone dust. Perhaps it is expensive at first, but a machine can be made to easily and cheaply convert redstone dust into devstone dust. (see below: Dust Enrichment)  
 - **Usage:** Used in other recipe's for this mod. Also can be used as redstone wire with no drop in current (like an insulated wire).  
 - **Description:** A replacement for redstone with some enhancements. Devstone dust will transfer redstone current with no falloff. That is that a single devstone line can be hundreds of blocks long and will still transfer their current at the end. Devstone dust automatically converts between redstone's existing 0-15 power scale. However, devstone dust can support up to 256 (maybe too high? unsigned char size = 256). There are two ways we can transfer between redstone:  
     1. redstone 0-15 = devstone 0-15. Devstone > 15 -> redstone 15.  
     2. redstone 0 = devstone 0. redstone 1 = devstone ((max/16) * 1) (ie: ((256/16)*1) = 16). ...  (scaled devstone = redstone)  

     Maybe devstone can also be used up walls and vertically as well as on ceilings like a proper cable. Or maybe devstone + slime drop = sticky devstone. Then the sticky devstone can go on walls and stuff.  

### Dust Enrichment
 - **Item Name:** ____  
 - **Type:** Block  
 - **Recipe:** Unknown - should be somewhat advanced, but not too hard to obtain either. Must include devstone dust.  
 - **Usage:** To easily and cheaply convert redstone to devstone.  
 - **Description:** If we make devstone dust (see above: Devstone Dust) somewhat hard to make, then we should make this block be able to make it cheaper. This would encourage people to build this block and use it as a machine to make more redstone instead of having a large difficulty curve with devstone dust materials.  

### In-Block Documentation
 - What if we had documentation for the programming language built into the programming blocks themselves. This could be context aware, show images, ... and would help with understanding of the language while in the game. 