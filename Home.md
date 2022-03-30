This repository contains several Python scripts for updating and maintaining [CMAP](http://www.cmap.illinois.gov/)'s Master Highway Network [geodatabase](http://desktop.arcgis.com/en/arcmap/latest/manage-data/geodatabases/a-quick-tour-of-the-geodatabase.htm), as well as exporting the network information into a format suitable for importing into [Emme](http://www.inro.ca/en/products/emme/index.php) networks for travel demand modeling, which are designed to be called through tools in a custom ArcGIS Toolbox (also included in the repo). Details on getting started with using these tools can be found in the [[getting set up]] wiki entry.

The tools each have their own wiki page containing a detailed overview. They are listed here with a brief explanation of when they should be used:

* **[[Generate Highway Files|Generate Highway Files Tool]]**: to create scenario network highway files for modeling in Emme.
* **[[Generate Transit Files|Generate Transit Files Tool]]**: to create time-of-day-specific scenario network bus transit files for modeling in Emme.
* **[[Import Future Bus Routes|Import Future Bus Routes Tool]]**: to import new or updated _planned_ bus route coding into the network from an Excel spreadsheet.
* **[[Import GTFS Bus Routes|Import GTFS Bus Routes Tool]]**: to import updated _existing_ bus route coding (derived from current [CTA](http://www.transitchicago.com/developers/gtfs.aspx) & [Pace](http://www.pacebus.com/sub/about/data_services.asp) GTFS data in a separate procedure) into the network.
* **[[Import Highway Projects|Import Highway Projects Tool]]**: to import new or updated highway project coding into the network from an Excel spreadsheet.
* **[[Incorporate Edits|Incorporate Edits Tool]]**: to update network topology after geometric (i.e. non-attribute) edits.
* **[[Update Highway Project Years|Update Highway Project Years Tool]]**: to finalize project completion years for a Conformity analysis.

Additionally, the toolbox contains some secondary tools in a toolset called "Utilities", whose functions are not directly related to the day-to-day maintenance of the network, nor the generation of Emme network files, but rather for some miscellaneous tasks that use MHN data as an input:

* **[[Export Future Network|Export Future Network (Utilities) Tool]]**: to build the network to a future year's coded state (mainly for GTFS processing).
* **[[Export Highway Project Coding|Export Highway Project Coding (Utilities) Tool]]**: to export data from the highway project coding table into a CSV to facilitate modification of existing coding.
* **[[Generate Directional Links|Generate Directional Links (Utilities) Tool]]**: to create a copy of the MHN's roads where two-way roads are represented by two distinct line features, digitized in opposite directions.
* **[[Generate IRIS Correspondence Table|Generate IRIS Correspondence Table (Utilities) Tool]]**: to attempt to match all MHN arterial links to an IRIS link, based on a combination of geometry and road name attributes.
* **[[Straighten Selected Links|Straighten Selected Links (Utilities) Tool]]**: to remove all non-endpoint vertices from selected links, to facilitate reshaping.
* **[[Update MHN Base Year|Update MHN Base Year (Utilities) Tool]]**: to create a copy of the MHN geodatabase with the network built to a future year (*a la* Export Future Network) but with all highway project coding, bus routes, etc. fully intact.

Finally, most of these scripts import the **[[MHN module]]**, which contains a wide variety of frequently used methods and constants.
