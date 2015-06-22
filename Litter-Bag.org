|[[https://raw.githubusercontent.com/OreCruncher/ThermalRecycling/master/src/main/resources/assets/recycling/textures/items/Material2.png|width=32px]]|Litter Bag|

The Litter Bag is a consumable item which cleans out trash items from a player inventory.  To activate hold a Litter Bag in your hand and Shift + Right Click.  A Litter Bag is consumed every time the operation is performed.  Note that these items are irretrievable.

The list of items that are considered trash can be modified by editing the configuration file:

#+BEGIN_EXAMPLE
    # List of items to delete from inventory when using a Litter Bag [default: [minecraft:cobblestone], [minecraft:sandstone:*], [minecraft:sand:*], [minecraft:gravel], [minecraft:dirt]]
    S:"Inventory Trash List" <
        minecraft:cobblestone
        minecraft:sandstone:*
        minecraft:sand:*
        minecraft:gravel
        minecraft:dirt
    >
#+END_EXAMPLE