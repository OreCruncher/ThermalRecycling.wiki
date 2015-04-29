###Introduction
Starting with release v0.3.0ALPHA there is a new RF powered machine called the Thermal Recycler.  It's job in life is to take one or more items that are input, process them, and output component parts.  During this process there is a chance that parts will be lost or turned into scrap.  The engineers are still working out to make the process lossless, but they do not think it is possible.

As a result of operations the Thermal Recycler can produce Scrap as a byproduct.  Scrap comes in three versions: Inferior, Standard, and Superior.  Combining this scrap in a crafting grid will allow you to make Scrap Boxes corresponding to the three versions of scrap.

When a scrap box is equipped, you can right mouse click to use the box.  This action will destroy the box.  There is a good chance, however, that something special may happen.  Such things can include getting random items, potion effects, and enchanted books.  Superior gives the best drops, followed by Standard and then Inferior.

Recipe support is currently limited to Vanilla, Thermal Expansion, MineFactory Reloaded, and Thermal Foundation.  A listing of what the Thermal Recycler will do can be found in the Forge trace log during startup.  I do not have any type of NEIIntegration, though it is on my list of things to do.

###Operations
The Thermal Recycler will only operate on recipes it knows, or items that have been whitelisted through internal mechanisms.  When something attempts to insert an item into the input slot it will validate whether or not it can handle the item.  If it cannot, it will not allow insertion.

The machine has several states it reports visually as well as textually:

* __Idle__ - the machine is not doing anything
* __Active__ - the arrow will progress left to right indicating level of progress
* __Jammed__ - the machine cannot fit any more items into the output slots.  Items have to be removed.
* __No Power__ - the machine does not have enough energy to operate.  The power bar gives a visual indication about how much power it has.
* __No Resources__ - the machine needs multiple items as input.  For example, to recycle oak logs requires 32 logs to be inserted.

The Thermal Recycler will not consume an item until it reaches 100% progress.  If an item is removed prior to that time operation will stop and progress will reset.

You can use extract pipes to remove items from the output slots.  You can use insertion pipes, hoppers, etc. (anything that understands ISideInventory) to automate the Thermal Recycler.

The internal battery can store 32000 RF.  It consumes 40 RF/t during operation, and requires 3 seconds to process an item.  Energy systems can charge the machine at 120 RF/t.