This repository contains several Python scripts for updating and maintaining [CMAP](http://www.cmap.illinois.gov/)'s Master Highway Network [geodatabase](http://resources.arcgis.com/en/help/main/10.1/index.html#/A_quick_tour_of_the_geodatabase/003n00000002000000/), as well as exporting the network information into a format suitable for importing into [Emme](http://www.inro.ca/en/products/emme/index.php) networks for travel demand modeling, which are designed to be called through tools in a custom ArcGIS Toolbox (also included in the repo).

The tools each have their own wiki page containing a detailed overview. They are listed here with a brief explanation of when they should be used:
* [Generate Highway Files](Generate-Highway-Files-Tool)
* [Generate Transit Files](Generate-Transit-Files-Tool)
* [Import Future Bus Routes](Import-Future-Bus-Routes-Tool)
* [Import GTFS Bus Routes](Import-GTFS-Bus-Routes-Tool)
* [Import Highway Projects](Import-Highway-Projects-Tool)
* [Incorporate Edits](Incorporate-Edits-Tool)
* [Update Highway Project Years](Update-Highway-Project-Years-Tool)

Additionally, the toolbox contains some secondary tools, whose functions are not directly related to the day-to-day maintenance of the network, nor the generation of Emme network files, but rather for some miscellaneous tasks that use MHN data as an input:
* [Generate Directional Links (Utilities)](Generate-Directional-Links-(Utilities)-Tool)

Finally, most of these scripts import the [MHN module](MHN-Module), which contains a wide variety of frequently used methods and constants.