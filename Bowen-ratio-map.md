# Prerequisites

In order to generate the bowen map there are a couple of prerequisites. The main one is that you have QGIS installed since this is going to be a tutorial following the GUI. Except that you are going to need the following maps:

* [Landgebruikskaart 2018](https://lgn.nl/bestanden)
* Or Landgebruikskaart 2024

# Literature sources

The generation of this map is based on the following sources:
* [Ontwikkeling Standaard Stresstest Hitte](https://dataportaal.zeeland.nl:443/dataportaal/srv/api/records/d928f29c-2878-42d4-8e4d-942c8a6b0c6b/attachments/ontwikkeling_standaard_stresstest_hitte_-_erratum_19022020.pdf)
* LGN2018: Een nieuwe weergave van het grondgebruik in Nederland (found within the ZIP of the LGN2018)

# Steps

> **NOTE:** This documentation is written in regards of having QGIS installed on your machine as an app (not as a docker container).

## Opening the Landgebruikskaart

This map unlike the AHN3 is a category based map, therefore each value reflects a specific type of terrain. Because of this the map has special styling that can be seen only by opening/importing the `LGN2018.qlr`, instead of the tiff file. 

Once the map renders it will show the entirety of the Netherlands. In order to lower down the processing costs, it would be beneficial to export only the section needed. This can be done by right clicking on the Layer -> Export -> Save as. As an extent write down the coordinates of the bounding box required. For example Middelburg - 30000,35000,387500,393750 [EPSG:28992]. 

## Determining the vegetation and infrastructures

From the LGN2018 report a legend can be seen regarding the type of terrains classified. Most of them are filled with vegetation of sorts (agriculture, nature, water, etc.) But there a couple of categories that contain infrastructures. They are namely:

* 18 - Bebouwing in primar beboud gebied (buildings in primary built-up area)
* 19 - Bebouwing in secundair beboud gebied (buildings in secondary built-up area)
* 24 - Kale grond in beboud gebied (bare soil in built-up area)
* 25 - Wegen en spoorwegen (roads and traintracks)
* 26 - Bebouwing in buitengebied (buildings in rural areas)
* 27 - Overig grondgebruik in buitengebied (other land use in rural areas)

## Extracting the necessary values

As per the Ontwikkeling Standaard Stresstest Hitte:

> _De Bowen verhouding wordt 
berekend uit de landgebruikskaart: 3 voor een stad (verhard oppervlak) 
en een lage Bowen verhouding van 0.4 voor open water en goed 
verdampende vegetatie_

Which roughly translates to the infrastructures (paved surfaces) should have a Bowen ratio of 3, while the vegetation and the open waters should have 0.4.

To extract the values as required by the standard, the only thing that needs to be used in the Raster Calculator. Within it, a lengthy if statement can be written to separate the land in the given values:

```python
if("middelburg_lgn2018@1" = 18
 or "middelburg_lgn2018@1" = 19
 or "middelburg_lgn2018@1" = 24
 or "middelburg_lgn2018@1" = 25
 or "middelburg_lgn2018@1" = 26
 or "middelburg_lgn2018@1" = 27, 
3, 
0.4)
```

Or for the whole of the Netherlands including roads using the 2024 version.

```python
if(
"LGN2024@1" = 18 OR
"LGN2024@1" = 19 OR
"LGN2024@1" = 26 OR
"LGN2024@1" = 27 OR
"LGN2024@1" = 251 OR
"LGN2024@1" = 252 OR
"LGN2024@1" = 253,
3,
0.4
)
```

After this is completed do not forget to export the finished map.