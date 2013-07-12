This repository contains several Python scripts for updating and maintaining [CMAP](http://www.cmap.illinois.gov/)'s Master Highway Network [geodatabase](http://resources.arcgis.com/en/help/main/10.1/index.html#/A_quick_tour_of_the_geodatabase/003n00000002000000/), as well as exporting the network information into a format suitable for importing into [Emme](http://www.inro.ca/en/products/emme/index.php) networks for travel demand modeling, which are designed to be called through tools in a custom ArcGIS Toolbox (also included in the repo).

The tools each have their own wiki page containing a detailed overview. They are listed here with a brief explanation of when they should be used:
* [**Generate Highway Files**](wiki/Generate-Highway-Files-Tool): to create scenario network highway files for modeling in Emme
* [**Generate Transit Files**](wiki/Generate-Transit-Files-Tool): to create time-of-day-specific scenario network bus transit files for modeling in Emme 
* [**Import Future Bus Routes**](wiki/Import-Future-Bus-Routes-Tool): to import new or updated future (planned) bus route coding into the network from an Excel spreadsheet
* [**Import GTFS Bus Routes**](wiki/Import-GTFS-Bus-Routes-Tool): to import new bus route coding (derived from current [CTA](http://www.transitchicago.com/developers/gtfs.aspx) & [Pace](http://www.pacebus.com/sub/about/data_services.asp) GTFS data in a separate procedure) into the network
* [**Import Highway Projects**](wiki/Import-Highway-Projects-Tool): to import new or updated highway project coding into the network from an Excel spreadsheet
* [**Incorporate Edits**](wiki/Incorporate-Edits-Tool): to update network topology after geometric (i.e. non-attribute) edits
* [**Update Highway Project Years**](wiki/Update-Highway-Project-Years-Tool): to finalize project completion years for a Conformity analysis


Additionally, the toolbox contains some secondary tools in a toolset called "Utilities", whose functions are not directly related to the day-to-day maintenance of the network, nor the generation of Emme network files, but rather for some miscellaneous tasks that use MHN data as an input:
* [**Generate Directional Links**](wiki/Generate-Directional-Links-%28Utilities%29-Tool)


Finally, most of these scripts import the [**MHN** module](wiki/MHN-Module), which contains a wide variety of frequently used methods and constants.