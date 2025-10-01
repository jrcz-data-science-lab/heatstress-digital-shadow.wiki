# Prerequisites

In order to generate the wind reduction map there are a couple of prerequisites. The main one is that you have QGIS installed since this is going to be a tutorial following the GUI. Except that you are going to need the following maps:

* [DSM](https://www.arcgis.com/home/item.html?id=9039d4ec38ed444587c46f8689f0435e) (Digital Surface Model) AHN3 Map w/ 0.5m raster
* [DTM](https://www.arcgis.com/home/item.html?id=9039d4ec38ed444587c46f8689f0435e) (Digital Terrain Model) AHN3 Map w/ 0.5m raster

# Steps to reproduce

## Preparing the height layers

Import the DSM and the DTM layers and rename them to point to meaningful names because they would be used in raster calculations (e.g. "DSM-0.5", 'DTM-0.5'). After importing them it is important to use the `Warp` function (Raster -> Projection -> Warp) to 1m resolution based on the **geographical unit**. Make sure that the warped layers have proper names as well. The warped layers are very important so keep short names. 

Due to the nature of the DTM layer there is no height present in places of the buildings and water. The missing data would be fixed using two approaches: 1) use the `Fill NoData` function from GDAL with approximately 10 m. for interpolation. This should fill in approx. all of the gaps that are left from the buildings. Most of the remaining gaps are of big bodies of water. 2) To fill in the remaining gaps make use of the `Fill NoData cells` function from Raster tools by using simply 0 to impute. 

To get something close to the actual values of the buildings and the trees we need to subtract the DTM layer from the DSM layer. This is done using `raster calculation` function and can be as simple as writing down `"DSM@1" - "DTM_FILLED@1"` (depends on your layer names). This should give the "absolute" value of the buildings (no longer in relation to the sea level).

Unfortunately since we are working with approximation some unexpected values might pop up (e.g. minimum value of -1 instead of 0). To deal with that those places can be corrected by again using the `Raster calculator` using `("layer" < 0) * 0 + ("layer" >= 0) * "layer"`.

The resulted layer of this point is used as a base for the height throughout the entire guide and would be referred to as `corrected DSM-DTM`. 

## Importing trees and buildings

In order to follow the standard and determine the different height between trees and buildings, additional imports are needed. There are many ways to get this data but in this one we are sticking to PDOK.

### Importing the buildings

To import the buildings in the map, an older version of the PDOK API is used. The endpoint is `https://service.pdok.nl/lv/bag/wfs/v2_0?` but this will fetch everything possible. To actually zoom in only in the area of interest the data can be limited via a query parameter `bbox`. In the case of Middelburg, the parameter would be `?bbox=30000,387500,35000,393750` making the full address `https://service.pdok.nl/lv/bag/wfs/v2_0?bbox=30000,387500,35000,393750`. 

To add this WFS provider to a QGIS project go to `Data Source Manager` -> Server Connections -> New (Add name and put the URL). After that chose the provider from the dropdown and connect to them. After connection choose the layer that says "pand" or "bag:pand".

Calculations and any sorts of manipulations are easier if the resulted layer is exported first as a GeoJSON package. This can be done by right clicking on the layer -> Export -> Save Features As and make sure to select extent. The extent can be derived by the Layer -> corrected DSM-DTM. After exporting, the export automatically loads in the new layer so you can remove the WFS layer (the original one). 

### Importing the trees

To import the treesin the map, another version of the PDOK API is used. The endpoint is `https://api.pdok.nl/lv/bgt/ogc/v1`. It is possible to add bounding box but if you do that the API then limits you to retrieving at maximum 1000 objects. Instead use the entire dataset and when exporting, select the extent to the layer one. This way dealing with API won't be necessary since the newly extracted layer would contain only the trees in the bounding box of the layer.

To add this WFS provider to a QGIS project go to `Data Source Manager` -> Server Connections -> New (Add name and put the URL). After that chose the provider from the dropdown and connect to them. After connection search for a layer with keyword `vegetatieobject` and select the one that is working with dots (punt).

Again calculations and any sorts of manipulations are easier if the resulted layer is exported first as a GeoJSON package. This can be done by right clicking on the layer -> Export -> Save Features As and make sure to select extent. The extent can be derived by the Layer -> corrected DSM-DTM. After exporting, the export automatically loads in the new layer so you can remove the WFS layer (the original one). 

## Rasterizing the vector layers

The buildings are currently polygons and the trees are points, both element types are vectors. In order to extract the height for each polygon or point, masks need to be created. The masks can be done by rasterizing the vector layers.

### Rasterizing the buildings

Use the `Rasterize` function (Raster -> Conversion -> Rasterize) and select the buildings layer (**NOTE: Make sure this is the exported layer not the original one**). Except the layer select that the burn-in value should be 1, use geographical units (not pixels) and for height and width put 1 (this means retain the original dimensions basically). This would create a new layer that would be referred here as `buildings-mask`

### Rasterizing the trees

The process is similar to the buildings one but with one additional step. The buildings are polygons while the trees are points. This means that they do not have an area. To fix that we create a buffer. Use the `Buffer` function (Vector -> Geoprocessing -> Buffer) and for a radius put something like 3 meters (supposed average on tree sizes in urban areas). This would create a layer in which the points are now converted to polygons with radius of 3 meters (not perfect but it's approximation).

Use the `Rasterize` function (Raster -> Conversion -> Rasterize) and select the new tree-polygon layer (**NOTE: Make sure this is the polygon layer of the trees and not the points**). Except the layer select that the burn-in value should be 1, use geographical units (not pixels) and for height and width put 1 (this means retain the original dimensions basically). This would create a new layer that would be referred here as `trees-mask`

## Extract height from the masks

Using the raster calculator we can extract the height of the trees and buildings. Open the raster calculator and in the equation write `"corrected DSM-DTM" * ("buildings-mask" = 1)` in order to create a new layer that contains only the buildings - referred to as `buildings-height`. To create such layer for the trees do `"corrected DSM-DTM" * ("trees-mask" = 1)` - referred to as `trees-height`.

## Creating a grid and basic zonal statistics

Using the Processing toolbox search for a grid and create a grid. The grid type should be rectangle and the extend should be the layer "corrected DSM-DTM". As dimensions the width/horizontal side should be 140m and the vertical 280m (based on the standard). 

After the grid is created, again in the Processing toolbox search for Zonal Statistics. Now unfortunately for each action in relation to zonal statistics another layer will get created so make sure to change always the base/input layer to the newest one. For example for the buildings, add input layer of the grid, raster layer is the `buildings-height`, a prefix ("buildings_height_") and the stats should be [sum, count, mean].

For the trees then, add input layer of the resulting zonal statistic layer from the buildings, raster layer is the `trees-height`, a prefix ("trees_height_") and the stats should be [sum, count, mean].

NOTE: If something looks suspicious you can go in properties of the grid/zonal stats layer and use rule base symbology for specific grid id

## Normalize/Correct mean heights

For both buildings and trees (specifically the means) you need to normalize the heights. By normalizing it means that for example if a cell has a buildings_height_mean lower than 5 but higher than 0, the mean should be equal to 5. This is the same for trees, but it is 3 instead. This can be achieved via an if statement in the Field calculator (accessible via Properties -> Field Attributes).

## Aspect calculation

Using the Aspect function by GDAL (Raster -> Analysis -> Aspect) we can calculate the aspect of each object a.k.a in which direction it is facing. The aspect would be calculated in degrees from 0-360 degrees. GDAL works with true north (0 deg), so north would be between 315-45, east between 45-135, south between 135-225, west between 225-315. Based on that via the raster calculator you can make a primitive switch that separates the aspect layer into the values 1, 2, 3, 4 per each direction instead of dealing with so many values. Then from the symbology part choose singleband pseudocolour and validate that you indeed see something similar to the screenshot:

<img width="1638" height="960" alt="image" src="https://github.com/user-attachments/assets/3596cf18-b465-48c2-a18d-029b5f0c0267" />

## Separating each direction per object type







