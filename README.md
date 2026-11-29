# How hot is the walk to Dhaka's MRT Line 6 stations?

Most metro riders in Dhaka reach their station on foot, often in strong heat. This project asks four questions:

1. Which of the 16 MRT Line 6 stations have the hottest and least shaded walks?
2. How much do tree canopy and building shade lower street surface temperature?
3. How many people live within a 10-minute walk of each station?
4. Do field thermometer readings agree with the satellite estimates?

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/aktarfariha/dhaka-mrt6-heat-walk/blob/main/notebooks/Dhaka_MRT6_heat_shade_exposure.ipynb)

![Surface temperature along the streets within a 10-minute walk of each MRT Line 6 station](figures/mrt6_corridor_map.png)

## Key findings

- **Hottest walks:** Kazipara and Mirpur 10, with a mean surface temperature of **37.8 °C** on streets within a 10-minute walk. **Coolest:** Bijoy Sarani (35.3 °C) and Dhaka University (35.6 °C).
- **North vs south:** northern stations (Uttara North–Shewrapara) averaged **37.3 °C**, southern stations (Agargaon–Motijheel) **36.5 °C** (Mann–Whitney p = 0.038).
- **Trees and shade matter:** across the 16 stations, walks with more tree canopy were cooler (Spearman ρ = −0.76), and so were walks with more shade at noon (ρ = −0.74). Across 7,106 street segments, surface temperature fell with greenery (NDVI, ρ = −0.51) and tree canopy (ρ = −0.34).
- **Who is exposed:** about **48,000 residents** live along Kazipara's hottest streets, the most of any station, followed by Mirpur 10 (about 28,500).
- **Worth checking:** Uttara Center has the 4th-hottest walk although it has few buildings and the least shade at 3 pm (7% of street length), which suggests open or newly developed land heats up as much as dense neighbourhoods.

![One map per station, all on the same scale and colour scale](figures/mrt6_station_maps.png)

![Surface temperature, tree canopy, shade and residents on hot streets, station by station](figures/mrt6_station_profiles.png)

## Method

| Step | What is done | Data |
|---|---|---|
| Stations | 16 stations, north to south, checked by hand | OpenStreetMap, Wikipedia coordinates |
| Heat and greenery | Hot-season (March–May, 2022–2025) median land surface temperature (LST) and NDVI, cloud-masked with the QA band | Landsat 8/9 Collection 2 Level-2, Google Earth Engine |
| Shade | Simple shadow model at 9 am, 12 noon and 3 pm on a hot-season day | Google Open Buildings 2.5D heights; ESA WorldCover 2021 tree cover |
| Walking catchments | Streets reachable in 5, 10 and 15 minutes at 4.5 km/h, sampled every 15 m | OpenStreetMap walking network (osmnx) |
| People | Residents within a 10-minute walk | WorldPop 2020 (100 m) |
| Comparison | Station ranking, Spearman correlations, north–south test (Mann–Whitney) | — |
| Field check | Picks hot, shaded and typical points at three stations and compares thermometer readings with the satellite values | Handheld IR thermometer and thermo-hygrometer |

## Run it

1. Open the notebook in Google Colab with the button above.
2. In the settings cell, set `GEE_PROJECT` to your own Google Earth Engine project ID.
3. Click **Runtime → Run all**, and sign in to Earth Engine when asked.

Outputs are saved in Colab with the prefix `mrt6_`. Download them before the runtime disconnects.

To change only the look of the maps, use `notebooks/MRT6_soft_maps_from_saved_outputs.ipynb`. It redraws the maps from `mrt6_streets.gpkg` and `mrt6_station_stats.csv` in about a minute, without Earth Engine.

## Files

```
notebooks/   main analysis notebook and map restyle notebook
figures/     corridor map, station maps, station profiles, scatter plots
data/        station statistics, correlations, a short summary, street layer (GeoPackage, opens in QGIS)
```

## Limitations

- **Surface is not air temperature.** Landsat LST measures surface heat at about 10:30 am, at roughly 100 m resolution (delivered at 30 m). The field check tests how well it matches conditions on the street.
- **Shade is modelled, not measured.** Building heights are satellite-derived (accurate to a few metres), and small street trees are missed at 10 m. Awnings and the elevated metro viaduct are not included.
- **Residents are not riders.** WorldPop counts where people live, not workers or passengers. Station ridership data would be better.
- **Catchments overlap.** Neighbouring stations share streets, and each station is analysed separately.
- **Uttara South is less reliable.** Its OpenStreetMap walking network is short (about 7 km of streets) and WorldPop 2020 shows no residents around it, so its numbers should be read with care.

## Author

Fariha Aktar, urban planner, Bangladesh
[Research portfolio](https://aktarfariha.github.io/) · [LinkedIn](https://www.linkedin.com/in/fariha1999)

The code was developed with the help of an AI coding assistant (Claude). I designed the questions, chose the data and methods, and checked the results.

## License

MIT. See [LICENSE](LICENSE).
