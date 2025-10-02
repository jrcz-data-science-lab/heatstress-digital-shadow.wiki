# Prerequisites

In order to generate the wind reduction map there are a couple of prerequisites. The main one is that you have QGIS installed since this is going to be a tutorial following the GUI. Except that you are going to need the following maps:

* [DSM](https://www.arcgis.com/home/item.html?id=9039d4ec38ed444587c46f8689f0435e) (Digital Surface Model) AHN3 Map w/ 0.5m raster
* [DTM](https://www.arcgis.com/home/item.html?id=9039d4ec38ed444587c46f8689f0435e) (Digital Terrain Model) AHN3 Map w/ 0.5m raster

# Data preparation steps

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

Using the Aspect function by GDAL (Raster -> Analysis -> Aspect) we can calculate the aspect of each object a.k.a in which direction it is facing. The aspect would be calculated in degrees from 0-360 degrees. GDAL works with true north (0 deg), so north would be between 315-45, east between 45-135, south between 135-225, west between 225-315. Based on that via the raster calculator you can make a primitive switch that separates the aspect layer into the values 1, 2, 3, 4 per each direction instead of dealing with so many values. Then from the `symbology` part choose singleband pseudocolour and validate that you indeed see something similar to the screenshot:

<img width="1486" height="622" alt="image" src="https://github.com/user-attachments/assets/5a3b3d72-f6b0-4298-91fd-0ee751d383f3" />

## Separating aspect directions per object type

Unfortunately a tedious process begins of separating each aspect direction (NESW) by each object type (trees and buildings). The process is simple but must be repeated multiple times - about 8 if you have no mistakes. For this process the `Raster calculator` would be used. In order to get the north facing area of all the trees the calculation should be `(aspect-separated = 1) * (trees-mask = 1)`. If  you want the buildings, you change the trees-mask with the buildings mask. If you want instead east, you change the `aspect-separated` to 2. In the end you should have 8 new layers (4 with buildings and 4 with trees).

## Calculating the frontal area

After the aspect is separated by building and direction, choose one direction for simplicity (preferably the one in which the final wind would blow e.g. west) and using the zonal statistics calculate the only the count of the frontal area for that direction for both trees and buildings. You should end up having two new features in your latest zonal layer.

## Calculating the number of objects in a cell

If you take a closer look in the map you will see it's a top down view. Therefore you would be able to see that the aspect is technically measured by the roof and you'll see something like in the drawing below.

<img width="2606" height="738" alt="image" src="https://github.com/user-attachments/assets/6a2463e3-a043-4eb6-a0e1-cbe4bd0b8f88" />

We are taking the aspect in order to calculate the frontal area which can be seen with Af on the illustration below by the paper by MacDonald. For this we need the height and length of the exposed side. 

<img width="1570" height="710" alt="image" src="https://github.com/user-attachments/assets/f516f1cf-57ab-4636-a119-b658d42fb02f" />

The height is determined already by calculating the mean height in each cell for the buildings and trees. We however as of now have no better way to determine which side is exposed and what is the length. Instead using the aspect we get the area of a roof. The area however if purely summed up is in squared meters. If we follow the measurement units we are going to need instead just meters. The easiest solution is to just take the square root of the frontal area (taking all of the area as a square).

However we can make a closer estimation by taking the square root of the product of the frontal area by the number of buildings or trees respectively. For that we need to count the number of trees/buildings in each cell.

### Calculating the number of trees in the grid

Using the processing toolbox search for the `Count points in polygon` function. Once selected choose the last zonal layer you did (in order to persist all variables needed there) and the tree points layer from earlier. Change the count field number to something meaningful like `tree_count`. This would then return a new layer which would contain all of the previous zonal stats + the new `tree_count` feature.

### Calculating the number of buildings in the grid

Since the buildings are not point but polygons we cannot immediately count them. They require one additional step which is using the `Centroids` function (Vector -> Geometry tools -> Centroids). As an input layer put the buildings polygon layer. This would then create a new layer with points which are going to be the centres of the polygons, which in turn can be counted just like the number of trees in the grid. 

# Calculations

If you have always used the newest zonal layer you should at least have the following features to proceed:

* Mean height of trees in a cell (corrected)
* Mean height of buildings in a cell (corrected)
* Frontal area (of any direction) of buildings in a cell
* Frontal area (of any direction) of trees in a cell
* Count of points of buildings in a cell
* Count of points of trees in a cell

If any of those are missing go back and check what you are missing and redo the step.

## Approximation of the total length of the frontal facing side

For both trees and the buildings new features need to be created in order to approximate the length of the front facing area. For this use `sqrt(frontal-area-count-trees/buildings * count-trees/buildings)` and name those features in like `fa_b_side` or `fa_t_side` depending on the object.

## Total frontal area

For both trees and the buildings new features need to be created to calculate the full frontal area for both buildings and trees. For this use `fa_b/t_side * mean-height-trees/buildings`

## Calculating the lambda's

There are at least three lambdas that you must calculate. Lambda for buildings and trees is calculated by `total_fa_b/t / (280 * 140)`. The 280 * 140 comes from the area of the cell.

Final corrected lambda is calculated by `lambda_buildings * 0.6 + lambda_trees * 0.3 + 0.015`. To determine whether you are on the right route the maximum values should be up to 0.24 (if it is below that it's fine).

## Determining the next values

Based on the lambda make a couple of if statements to determine the next values. Follow the table to determine the value for each feature based on the lambda. Use the lower threshold for higher variability since we approximated a lot of things.

<img width="1476" height="396" alt="image" src="https://github.com/user-attachments/assets/a4dad5ab-d7d3-41e2-9e21-0793bd618085" />

## Calculations for pedestrian levels

Do the following equations:
<img width="1420" height="278" alt="image" src="https://github.com/user-attachments/assets/469e863d-94a7-4041-bf51-865ccf292c38" />

Should be translated approximately to the following*:

- * u_60 is 1.3084 u_10 (so treat it just as 1.3084)

Uzw = u_60 * (ln(("Zw/H"-"d/H")/"Z0/H"))/ (ln((60-"d/H")/"Z0/H"))

U* = 0.4*u_60/(ln((60-"d/H")/"Z0/H"))

Uh = (-"u*")/"B" * ln(("A/H" + "B"*"Zw/H") / ("A/H" + "B"*"building_height_corr")) + "u_zw"

U1.2 = "u_h" * exp(9.8 * lambda_west * ((1.2/"building_height_corr")-1))

If there is null value anywhere for `U1.2` replace the null with 0.6350

## Final calculation

If you stop up until now this would be a wind reduction map. To determine the wind map instead get the wind speed from a KNMI station for specific date. After this in KNMI is the the FG feature. This is in 1 m/s instead of 0.1 m/s. Therefore divide the FG feature by 10. Also since this is the average for the day, make sure to multiple it by 1.2 (because supposedly during daytime it should be higher than in nighttime).

So it should be something like  (fg/10*1.2) * (("u_1.2" -  0.0796) * 0.9175 + 0.1254)

# Visualization

After this final calculation is done, the final result can be visualized by putting the grid above of the DSM or the DSM-DTM map. Then on the grid go to properties -> Symbology -> Value (chose the geschaalde_u_1.2_corr) -> Color ramp (choose two colors and make sure to add transparency about 50%) and then chose a mod like equal count or whatever you prefer. After you click ok you should see where the wind is highest and where it was reduced.

<img width="1782" height="1374" alt="image" src="https://github.com/user-attachments/assets/da8095ce-1e23-409f-a71a-d0a01c2f4a1b" />





