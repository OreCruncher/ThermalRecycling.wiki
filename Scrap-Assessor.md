![Scrap Assessor](https://raw.githubusercontent.com/OreCruncher/ThermalRecycling/master/docs/images/ScrapAssessorGui.png)
![Scrap Assessor w/Decomposition Core](https://raw.githubusercontent.com/OreCruncher/ThermalRecycling/master/docs/images/ScrapAssessorGuiDecomp.png)

The Scrap Assessor is a non-powered device that allows you to find out what a [Thermal Recycler](https://github.com/OreCruncher/ThermalRecycling/wiki/Thermal-Recycler) will do with an item.  The image on the left does not have a Core: Decomposition upgrade installed, so it will show what the Recycler would return when it scraps the item.

The image on the right shows the Scrap Assessor with a Core: Decomposition upgrade installed, and shows what items could be returned by a [Thermal Recycler](https://github.com/OreCruncher/ThermalRecycling/wiki/Thermal-Recycler) with the core upgrade installed.  If the Recycler requires more than one of a given item to perform the recycle operation, the image in the Input slot will indicate the number of input items required.

If scrap is shown in the output grid you can find out the probable chance of getting that type of scrap by hovering your mouse over the scrap.  The lore information on that scrap will tell you the percentage chance you have of getting that scrap.

If you want to disable the enhanced lore display you can do so by changing the configuration file:

#+BEGIN_EXAMPLE
assessor {
    # Control whether enhanced lore is provided in the Scrap Assessor View [default: true]
    B:"Enhanced Lore"=true
}
#+END_EXAMPLE