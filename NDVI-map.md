# Prerequisites

All of the data needed for the NDVI map is fetched using WMS connection with PDOK. The connections used are the following:

* [Infrared sky photo (Luchtfoto) via PDOK](https://service.pdok.nl/hwh/luchtfotocir/wms/v1_0)

# Literature sources

The generation of this map is based on the following sources:
* [Ontwikkeling Standaard Stresstest Hitte](https://dataportaal.zeeland.nl:443/dataportaal/srv/api/records/d928f29c-2878-42d4-8e4d-942c8a6b0c6b/attachments/ontwikkeling_standaard_stresstest_hitte_-_erratum_19022020.pdf)
* [Normalized Difference Vegetation Index article](https://en.wikipedia.org/wiki/Normalized_difference_vegetation_index)

# Steps

> **NOTE:** This documentation is written in regards of having QGIS installed on your machine as an app (not as a docker container).

# Preparing the Infrared Sky photo

In order to get the data needed for the photo, a connection with the PDOK server is needed. To establish such, add a new connection via the WMS server and insert the following url `https://service.pdok.nl/hwh/luchtfotocir/wms/v1_0`. After a connecting to the channel, a list of multiple images would be presented and the one that needs to be selected is the one from 2018.

Make sure that the project is in the right coordinate system (CRS:28892). If the layer is not in that system, make sure to reproject it to match up. 

Because the import has the extend of the entirety of the Netherlands, to save up on computational power, a smaller bounding box can be taken. Also since this layer is coming from WMS, the layer is read-only. For that an export is needed, in order for the file to become local.

The export should follow all usual steps (Layer -> Export -> Save as) but apart from the extend (e.g. for Middelburg - 30000,35000,387500,393750 [EPSG:28992]) it should also include the **resolution**. The resolution should remain the same so 1 horizontally and 1 vertically. This operations should open a new layer with the given extent, now only locally. 

# Calculating the NDVI

After the layer is prepared (resized (optional) and exported locally) it be automatically imported and separated in 3 different channels (technically 4).

> **NOTE:** A very important assumptions follows! An email has been sent to request the values to confirm this, but so far it is just an assumption!

Those layers for infrared map are as it follows:

| Channel    | Meaning in PDOK CIR      | Wavelength region |
| ---------- | ------------------------ | ----------------- |
| R (band 1) | **Near Infrared (NIR)**  | ~800–900 nm       |
| G (band 2) | **Red**                  | ~600–700 nm       |
| B (band 3) | **Green**                | ~500–600 nm       |
| A (band 4) | **Alpha / Transparency** | —                 |

The calculation for NDVI is the following:

```math
NDVI = (NIR - Red) / (NIR + Red)
```

Therefore in order to create a layer that is the NDVI calculation, the use of raster calculator is needed. Within the equations something along the lines of this would be done:

```python
("infrared-middelburg@1"-"infrared-middelburg@2")/("infrared-middelburg@1"+"infrared-middelburg@2")
```