###Core: Decomposition

Various levels of decomposition cores can be crafted, each level granting special abilities to the scrapping process:

* __Basic__ - This is the standard core that is already present.  Nothing is changed.
* __Hardened__ - This core reduces the chance of destroying an item or having it made into Debris by 50%.  As a consequence the chances of keeping a component, dusting, converted to scrap, etc. are increased.
* __Reinforced__ - This core reduces the chance of destroying an item or having it made into Debris by another 50%.  Also, the chances of converting an item to dust is decreased by 50%, and the chance of keeping an item is increased by 50%.
* __Resonant__ - This core eliminates the chance of destroying an item or having it converted to Debris.  The chance of having it converted to dust is further reduced by 50%, and the chance of keeping it increases by 50%.
* __Ethereal__ - With this core component parts are preserved.  Components that are normal scrubbed from output are still scrubbed (like glass, wood, etc.).

Crafting of these cores is similar to that of the different tiers of Thermal Expansion machines.  You can use an appropriate machine frame while crafting the core, or an existing core can be upgraded using and upgrade recipe.

Because of the new dynamic that Scrap Assessor has been enhanced to show the outcome probability when processing a component.  Hovering over an item in the Scrap Assessor output region will show lore that contains this probability information.  This information will change based on the Core: Decomposition installed.

(This lore can be disabled by changing the configuration settings in the config file.  The lore is generated server side, not client side.  Depending on how heavily a server is used turning the lore off could help with tick processing.)

###Creative Mode
If you are playing in Creative Mode and want to spawn in the different Tiers of decomposition cores use the `/give` command:

    /give OreCruncher recycling:ProcessingCore 1 0 {Level:0}

The command above would give the player OreCruncher one Core: Decomposition (Basic).  To give a higher tier core change the value of Level in the command: 0-Basic, 1-Hardened, 2-Reinforced, 3-Resonant, 4-Ethereal.  Note that if you give yourself an Ethereal core this way it will not have the enchantment glow, but it will still function.
