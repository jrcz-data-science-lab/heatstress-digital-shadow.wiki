This page describes the automated wind reduction pipeline implemented within the application.

# Understanding the process
These flowcharts depict the sequence of operations required to produce the morphology-based wind reduction map used in the application. The implementation is based on Wind (reduction) map (v1.0), with a few project-specific changes, and follows the methodology from T et al. (2019), Ontwikkeling Standaard Stresstest Hitte: https://rivm.openrepository.com/entities/publication/d954021d-7dea-45e0-85e0-b4914c4bd4e9.

For deeper insight into the geoprocesses and QGIS operations, it is recommended to first follow the manual Wind (reduction) map (v1.0) guide and reproduce the workflow once. That makes the automated pipeline easier to understand because each automated step maps to a manual operation.

<img width="300" height="700" alt="Wind Reduction Flowchart Part 1" src="https://github.com/user-attachments/assets/a2096e8a-d649-4af1-8fda-86a020882827" />
<img width="350" height="700" alt="Wind Reduction Flowchart Part 2" src="https://github.com/user-attachments/assets/56a89151-e25c-4cf3-a29f-5c7b208eeeeb" />
<img width="300" height="700" alt="Wind Reduction Flowchart Part 3" src="https://github.com/user-attachments/assets/f5535b76-ef57-4e69-ab24-0354d81aaa3b" />

# Notable differences between the manual and automated pipeline
- Grid sizing is exposed as a configurable variable. Default dimensions are 125x250 or 250x125 (depending on wind direction) to match the AHN5 extent.
- Trees and buildings are stored as GeoPackage layers instead of GeoJSON to support spatial indexing.
- AHN5 is used instead of AHN3 because it is newer and has a consistent extent for this area of interest.

# The position
The wind reduction pipeline runs in the QGIS container as a separate service, independent of the PET map generation service.  
It is coordinated by a main wind reduction service that orchestrates the full flow and delegates each processing stage to dedicated sub-services.

# Implementation overview
The implementation is split across two connected environments:

- Front-end environment: collects user inputs and triggers processing actions.
- QGIS environment: performs all GIS processing and wind reduction calculations.

# Front-end implementation
A dedicated Wind Debug tab is provided to run wind-related stages independently from the full PET workflow as well as independently from other wind stages.

# QGIS implementation
The QGIS side is organized into three layers:

- API receiver layer: accepts HTTP requests and routes them to services.
  - This is done in _wind_controller.py_
- Service layer: orchestrates the full processing sequence and validates required inputs.
  - This layer orchestrates the sequential steps needed to produce the maps. The central service is _wind_service.py_.
  - _wind_service.py_ delegates the individual wind pipeline steps to sub-services responsible for performing the steps required for the intermediate layers. (such as _aspect_service.py_, _grid_service.py_, _wfs_service.py_, _height_service.py_).
  (! _rasterization_service.py_ is a sub-service of the wind reduction pipeline responsible for orchestrating the rasterization intermediate layers. It is different than _raster_service.py_ which is a utility)
- Utility layer: wraps low-level QGIS operations such as rasterization, masking and spatial calculations
 - This layer is responsible for acting as an interface to qgis. It involves files such as _grid_utils.py_, _layer_utils.py_, _raster_service.py_. They perform the actual low-level functions that execute the gdal/qgis operations.

<img width="1259" height="1081" alt="image" src="https://github.com/user-attachments/assets/9125e92f-4df8-4f07-b474-f4bbdbf64d49" />


# Data management notes
DSM and DTM datasets are relatively large (around 250 MB).  
For this project scope, static AOI-specific DSM/DTM inputs are stored inside the project data structure under the wind folder. Intermediate layers are generated in a sub-folder containing all intermediate layers and run config.