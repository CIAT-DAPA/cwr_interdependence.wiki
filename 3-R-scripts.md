Through these folders you can run an interdependence analysis using flow's information related to calories, protein, fat and food weight. Flows have an origin and a destiny, in our case are 23 regions. Inside each flow, you can add more information about e.g. food composition in each flow.

The content of this folder as follow:

-**_interactive**: its content allow to create the JSON file used by web_app to show the relation between regions.
-**_macro**: this folder has input files for macro regions, those macro regions are: America, Africa, Asia, Europe, Pacific and Mediterranean.
-**_macro_to_region**: inside this folder, there are code and input files to create transitions from macro regions to micro regions. In this case micro regions were the 10 regions: North America, Latin America, Africa, Central Asia, South Asia, East Asia, Southeast Asia, Europe, Pacific and finally West Asia and Southeast Mediterranean. Those micro regions were linked to macro regions creating flows within them.
-**_production_systems**: it contains the main inputs for doing and interchange analysis and create the inputs needed to do interdependence analysis for Production Systems. Its measurements are harvested area, production quantity and production value.
-**_region_to_macro**: create transitions from micro regions to macro regions. This allow to fill gaps in **_macro_to_region** folder for making a complete matrix to show all flows.
-**_regions**: it contains the main inputs for doing and interchange analysis and create the inputs needed to do interdependence analysis for Food Supplies. Its measurements are calories, protein, fat and food weight.