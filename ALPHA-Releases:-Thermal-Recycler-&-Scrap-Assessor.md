**NOTE:  The discussion below applies to the v0.3.2ALPHA release**

###Thermal Recycler
![Thermal Recycler](https://raw.githubusercontent.com/OreCruncher/ThermalRecycling/master/docs/images/ThermalRecyclerGuiDecomp.png)

The Thermal Recycler is a machine that accepts items and breaks them down into smaller parts.  Without a core upgrade, the Thermal Recycler will scrap the item turning it into Inferior, Standard, or Superior scrap.  There is a chance, though, that the item will be lost and nothing will be gained.  The image above shows a Thermal Recycler with a Decomposition upgrade installed and it is currently in a jammed state - there isn't any more room in the output inventory to put new items.

Scrap has it's uses.  Putting the scrap in a crafting grid in a circular pattern (just like a wooden chest) will create a scrap box.  The type of scrap box that is created is dependent on the scrap that is used.  When a scrap box is equipped, you can right mouse click to use the box.  This action will destroy the box.  There is a good chance, however, that something special may happen.  Such things can include getting random items, potion effects, and enchanted books.  Superior gives the best drops, followed by Standard and then Inferior.

The recipes that the Thermal Recycler uses are obtained internally from the Minecraft recipe list.  The recipes that are used are filtered based on the mods that are supported by Thermal Recycling.  Furthermore, some recipes will be filtered out to avoid situations where an infinite supply of resource could be obtained with little work.  To assist you another machine called the Scrap Assessor can be used to give an analysis of what the Recycler will do with the item.

Most any item can be placed into the input slot of the thermal recycler.  Some items are automatically block, such as ingots, blocks, and dusts as defined by the Forge Ore Dictionary.  You can find out what is blocked by using the Scrap Assessor.

You can attach piping and RF power mechanisms to the Thermal Recycler.  Items can only be inserted into the input slot, and extracted from the output slots.  The augment slot has to be manually manipulated by you.  The Recycler has an internal energy storage of 32000 RF, and will use 40RF/t during operations.  The device will charge at the rate of 120RF/t.

The Extraction upgrade causes the Thermal Recycler to only accept scrap and scrapboxes.  The Recycler will then attempt to convert the scrap into metal dust that can be smelted into ingots.  The type of dust is dependent on the scrap - higher tiers of scrap gives better dusts.  If scrap boxes are used you get a bonus - each scrap box is worth 10 scrap during the scrapping process.  What each scrap and scrap box can be converted to can be discovered by placing the scrap into the Scrap Assessor with an Extraction upgrade.

The machine has several states it reports visually as well as textually:

* __Idle__ - the machine is not doing anything
* __Active__ - the arrow will progress left to right indicating level of progress.  During operation the machine will give off a green particle effect similar to that of the happy Villager animation.  Gotta go green!
* __Jammed__ - the machine cannot fit any more items into the output slots.  Items have to be removed.  When in this state the Recycler will give off a red particle effect - similar to that of redstone ore blocks.
* __No Power__ - the machine does not have enough energy to operate.  The power bar gives a visual indication about how much power it has.
* __No Resources__ - the machine needs multiple items as input.  For example, to recycle oak logs requires 32 logs to be inserted.

The Thermal Recycler will not consume an item until it reaches 100% progress.  If an item is removed prior to that time operation will stop and progress will reset.

###Scrap Assessor
![Scrap Assessor](https://raw.githubusercontent.com/OreCruncher/ThermalRecycling/master/docs/images/ScrapAssessorGui.png) ![Scrap Assessor w/Decomposition Core](https://raw.githubusercontent.com/OreCruncher/ThermalRecycling/master/docs/images/ScrapAssessorGuiDecomp.png)

The Scrap Assessor is a non-powered device that allows you to find out what a Thermal Recycler will do with an item.  The image on the left does not have a Decomposition Core installed, so it will show what the Recycler would return when it scraps the item.

The image on the right shows the Scrap Assessor with a Decomposition Core installed, and shows what items could be returned by a Thermal Recycler with a decomp core installed.  If the Recycler requires more than one of a given item to perform the recycle operation, the image in the Input slot will indicate the number of input items required.

If scrap is shown in the output grid you can find out the probable chance of getting that type of scrap by hovering your mouse over the scrap.  The lore information on that scrap will tell you the percentage chance you have of getting that scrap.