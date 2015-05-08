**NOTE:  The discussion below applies to the v0.3.3ALPHA release**

###Thermal Recycler
![Thermal Recycler](https://raw.githubusercontent.com/OreCruncher/ThermalRecycling/master/docs/images/ThermalRecyclerGuiDecomp.png)

The Thermal Recycler is a machine that accepts items and breaks them down into smaller parts.  Without a core upgrade, the Thermal Recycler will scrap the item turning it into [Inferior](https://github.com/OreCruncher/ThermalRecycling/wiki/ALPHA:-Scrap-and-Scrap-Boxes), [Standard](https://github.com/OreCruncher/ThermalRecycling/wiki/ALPHA:-Scrap-and-Scrap-Boxes), or [Superior](https://github.com/OreCruncher/ThermalRecycling/wiki/ALPHA:-Scrap-and-Scrap-Boxes) scrap.  There is a chance, though, that the item will be lost and nothing will be gained.

The Thermal Recycler has several operational modes depending on the core upgrade installed:

* **No core upgrade.**  The Recycler operates in scrapping mode.  All items it accepts will be scrapped based on the items scrap quality rating.
* **Core: Decomposition.**  The Recycler will attempt to break the item down into it's component parts.  During this process it is possible that a component could be lost, made into scrap, or turned into dust.
* **Core: Extraction.**  The Recycler will only accept [Scrap](https://github.com/OreCruncher/ThermalRecycling/wiki/ALPHA:-Scrap-and-Scrap-Boxes) and [Scrap Boxes](https://github.com/OreCruncher/ThermalRecycling/wiki/ALPHA:-Scrap-and-Scrap-Boxes).  These have a chance of being converted into metallic dust, or converted into a higher tier piece of scrap.

The recipes that the Thermal Recycler uses are obtained internally from the Minecraft recipe list.  The recipes that are used are filtered based on the mods that are supported by Thermal Recycling.  Furthermore, some recipes will be filtered out to avoid situations where an infinite supply of resource could be obtained with little work.  To assist you another machine called the Scrap Assessor can be used to give an analysis of what the Recycler will do with the item.

Most any item can be placed into the input slot of the thermal recycler.  Some items are automatically block, such as ingots, blocks, and dusts as defined by the Forge Ore Dictionary.  You can find out what is blocked by using the [Scrap Assessor](https://github.com/OreCruncher/ThermalRecycling/wiki/ALPHA:-Scrap-Assessor).

You can attach piping and RF power mechanisms to the Thermal Recycler.  Items can only be inserted into the input slot, and extracted from the output slots.  The augment slot has to be manually manipulated by you.  The Recycler has an internal energy storage of 32000 RF, and will use 40RF/t during operations.  The device will charge at the rate of 120RF/t.

The machine has several states it reports visually as well as textually:

* __Idle__ - the machine is not doing anything
* __Active__ - the arrow will progress left to right indicating level of progress.  During operation the machine will give off a green particle effect similar to that of the happy Villager animation.  Gotta go green!
* __Jammed__ - the machine cannot fit any more items into the output slots.  Items have to be removed.  When in this state the Recycler will give off a red particle effect - similar to that of redstone ore blocks.
* __No Power__ - the machine does not have enough energy to operate.  The power bar gives a visual indication about how much power it has.
* __No Resources__ - the machine needs multiple items as input.  For example, to recycle oak logs requires 32 logs to be inserted.

The Thermal Recycler will not consume an item until it reaches 100% progress.  If an item is removed prior to that time operation will stop and progress will reset.
