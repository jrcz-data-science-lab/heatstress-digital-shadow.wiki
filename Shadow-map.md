# Prerequisites

In order to generate the wind reduction map there are a couple of prerequisites. The main one is that you have QGIS installed since this is going to be a tutorial following the GUI. Except that you are going to need the following maps:

* [DSM](https://www.arcgis.com/home/item.html?id=9039d4ec38ed444587c46f8689f0435e) (Digital Surface Model) AHN3 Map w/ 0.5m raster

# Literature sources

The generation of this map is based on the following sources:
* [Ontwikkeling Standaard Stresstest Hitte](https://dataportaal.zeeland.nl:443/dataportaal/srv/api/records/d928f29c-2878-42d4-8e4d-942c8a6b0c6b/attachments/ontwikkeling_standaard_stresstest_hitte_-_erratum_19022020.pdf)
* [Aanvullende informatie over de PET-hittekaart (Nelen en Schuurmans)](https://dataportaal.zeeland.nl/downloads/Hittekaarten/Memo_levering_PET_kaart_provincie_Zeeland.pdf)

# Steps

> **NOTE:** The shadow map is based on the AHN3 DSM w/ 0.5 raster. Despite the original version of the map being based on the AHN2, for the project the AHN3 is used due to the higher accuracy. The raster with the highest resolution is used for better detail capturing. Specifically the DSM is used because the Digital Surface Model includes buildings and trees, while the Digital Terrain Model includes only the bare surface, so in places where there are buildings, they are ignored and that results in no data.<br> This documentation is written in regards of having QGIS installed on your machine as an app (not as a docker container), therefore some commands might have to be reconfigured.


## Installing Astral

It is possible to handle the entire map creation using QGIS, but there are variables like the azimuth and altitude that are calculated via complicated and long formulas. To minimize the risk of having a mistake this early in the map creation process, external scientific library is used. This library is called Astral. 

To install Astral, one must be very careful to install it not towards the "general python path" but rather towards the "secret" python installation that happens with installing QGIS. To install Astral in a way that QGIS would be able to use it do

```powershell
"C:\Program Files\QGIS 3.40.10\bin\python-qgis-ltr.bat" -m pip astral -v
```

## Azimuth and Altitude

To determine how a shadow falls over an area, the azimuth and the altitude of the sun in relation to the Earth are needed. In an oversimplified manner, it could be said that the Azimuth is the angle between the true north and the star (Sun), while the altitude is the angle between the observer (for example a building) and the star (a.k.a how "high" the sun is).

<img width="1200" height="630" alt="image" src="https://github.com/user-attachments/assets/1d9ad070-b753-4566-a084-2a5f05f3eacc" />

Their calculation is very fast if the Astral package is used. In order to determine them, the only necessary object is a `LocationInfo` object that gets created based on location, region, latitude, longitude and datetime (e.g. `datetime(2015, 7, 1, 12, 0, 0)`).

Based on that a small function can be created to isolate this process. It can be found within the `cool-neebours-data` repository.

## Hillshade

The QGIS function that can be used to generate the shadow map is called Hillshade. It requires a height reflecting raster (the AH3 DSM), azimuth and altitude of the sun for the given date and time. According to the documentation provided by the [municipality](https://dataportaal.zeeland.nl/downloads/Hittekaarten/Memo_levering_PET_kaart_provincie_Zeeland.pdf) there are maps generated for each hour between the period 12:00 - 18:00 and after the PET is calculated for each hour, the average is taken.

A proof of concept of the automated process for generating the maps can be found again in the `cool-neebours-data` repository.