This page describes the automated wind reduction pipeline implemented within the application.

# Understanding the processs
These flowcharts depict the sequence of operations required to produce the morphology based wind reduction map used in the application. It is based on Wind (reduction) map (v1.0) with few notable changes which in turn is based on a study by T et al. (2019) - Ontwikkeling Standaard Stresstest Hitte. https://rivm.openrepository.com/entities/publication/d954021d-7dea-45e0-85e0-b4914c4bd4e9.

For in depth insight into geo-processes as well as understanding QGIS operations it is highly recommended to follow the manual Wind (reduction) map (v1.0) guide first and produce a reconstruction as an introductory tutorial to this domain. Furthermore, doing so will make understanding the automated pipeline much easier as each automated step can be traced back to a manual step.

<img width="300" height="700" alt="Wind Reduction Flowchart Part 1" src="https://github.com/user-attachments/assets/a2096e8a-d649-4af1-8fda-86a020882827" />
<img width="350" height="700" alt="Wind Reduction Flowchart Part 2" src="https://github.com/user-attachments/assets/56a89151-e25c-4cf3-a29f-5c7b208eeeeb" />
<img width="300" height="700" alt="Wind Reduction Flowchart Part 3" src="https://github.com/user-attachments/assets/f5535b76-ef57-4e69-ab24-0354d81aaa3b" />

# Notable differences between the manual and automated pipeline.
- Grid sizing - Exposed as a changable variable. By default set to 125x250/250x125 (according to wind direction) to properly match the extent of the AHN5 datset.
- Trees and Buildings are saved as GeoPackages instead of GeoJsons to allow for the calculation of a spatial index.
- AHN5 dataset used intead of AHN3 as its newer and has consistent extent.

# The position
The Wind reduction pipeline is positioned at the QGIS container as a separate service working independently of the PET map generation service.
It consists of a main wind_reduction_service which orchestrates the entire pipeline and delegates to sub services for the individual steps.