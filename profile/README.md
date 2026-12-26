# SAMPA: the microclimate of every square metre

**Spatio-temporal algorithms for microclimatic parameters assessment** (ARIS J7-50095, October 2023 – September 2026)

[![Open the 3D map](https://img.shields.io/badge/3D%20map-sampa3d.si-d32f2f)](https://sampa3d.si/)
[![Project website](https://img.shields.io/badge/project-website-1f6feb)](https://gemma.feri.um.si/sampa/)
[![Open data on Zenodo](https://img.shields.io/badge/open%20data-Zenodo-1682d4)](https://zenodo.org/communities/sampa)
[![Models on Hugging Face](https://img.shields.io/badge/models-Hugging%20Face-ffcc4d)](https://huggingface.co/sampa-project)

How hot does a roof get at noon in June? Which streets stay in the shade in December? Where does the snow melt first? SAMPA developed algorithms that answer such questions metre by metre and hour by hour, by running GPU simulations and deep learning on airborne LiDAR, satellite images and weather measurements.

## SAMPA3D: explore the results in your browser

<a href="https://sampa3d.si/#area=maribor&amp;band=lst&amp;day=2024-06-21&amp;hour=13&amp;view=549800.0,157400.0,2400.0,-25.8,33.0">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SAMPA-Project/.github/main/profile/img/sampa3d-dark.jpg">
    <img alt="SAMPA3D: 3D map of Maribor coloured by the simulated surface temperature on 21 June 2024 at 13:00 CET" src="https://raw.githubusercontent.com/SAMPA-Project/.github/main/profile/img/sampa3d-light.jpg" width="100%">
  </picture>
</a>

**[sampa3d.si](https://sampa3d.si/)** is a free 3D map of the project's results, with nothing to install and no account. Fly over a town, drag the hour slider or press play, and point at any roof, street or meadow to read its value.

- **Three areas of 20 km² each:** Maribor, Koper and Triglav National Park (Pokljuka)
- **Hour by hour:** surface temperature, solar potential, net thermal radiation and local wind on 21 June and 21 December 2024; snow cover in Maribor and the park; an estimate of [PM10 particles in Maribor](https://sampa3d.si/#area=maribor&band=pm10&day=2025-02-23&hour=19&view=549700.0,157500.0,1800.0,-25.0,34.0) on a day of high pollution
- **Links to any view:** the address in the browser always holds the place, quantity, hour and camera, so you can share exactly what you see
- **In English and Slovenian** ([slovenska različica](https://sampa3d.si/sl/))

Click a picture to open the same view in the map.

<table>
  <tr>
    <td width="50%"><a href="https://sampa3d.si/#area=maribor&amp;band=solar_potential&amp;day=2024-12-21&amp;hour=12&amp;view=549700.0,157650.0,1100.0,-30.0,34.0"><img alt="Solar potential in the centre of Maribor on 21 December 2024 at noon: sunlit roofs in red, long shadows in dark blue" src="https://raw.githubusercontent.com/SAMPA-Project/.github/main/profile/img/solar-potential-maribor.jpg"></a><br><b>Solar potential</b>, Maribor, 21 December 2024, 12:00</td>
    <td width="50%"><a href="https://sampa3d.si/#area=koper&amp;band=lst&amp;day=2024-06-21&amp;hour=13&amp;view=400900.0,46050.0,1500.0,20.0,33.0"><img alt="Surface temperature in Koper on 21 June 2024 at 13:00: the old town warmer than the green areas around it" src="https://raw.githubusercontent.com/SAMPA-Project/.github/main/profile/img/surface-temperature-koper.jpg"></a><br><b>Surface temperature</b>, Koper, 21 June 2024, 13:00</td>
  </tr>
  <tr>
    <td><a href="https://sampa3d.si/#area=maribor&amp;band=wind_local&amp;day=2024-06-21&amp;hour=13&amp;view=549800.0,157400.0,1300.0,30.0,35.0"><img alt="Local wind speed in Maribor on 21 June 2024 at 13:00: roofs in the wind, streets and courtyards sheltered" src="https://raw.githubusercontent.com/SAMPA-Project/.github/main/profile/img/local-wind-maribor.jpg"></a><br><b>Local wind speed</b>, Maribor, 21 June 2024, 13:00</td>
    <td><a href="https://sampa3d.si/#area=maribor&amp;band=net_thermal&amp;day=2024-06-21&amp;hour=13&amp;view=549700.0,157500.0,1200.0,-10.0,34.0"><img alt="Net thermal radiation in Maribor on 21 June 2024 at 13:00: hot roofs and roads give off the most" src="https://raw.githubusercontent.com/SAMPA-Project/.github/main/profile/img/thermal-radiation-maribor.jpg"></a><br><b>Net thermal radiation</b>, Maribor, 21 June 2024, 13:00</td>
  </tr>
  <tr>
    <td><a href="https://sampa3d.si/#area=maribor&amp;band=snow_depth&amp;day=2026-02-23&amp;hour=12&amp;view=549700.0,158300.0,2000.0,-25.0,32.0"><img alt="Melting snow in Maribor on 23 February 2026 at noon: some roofs and slopes already bare" src="https://raw.githubusercontent.com/SAMPA-Project/.github/main/profile/img/snow-maribor.jpg"></a><br><b>Snow cover</b>, Maribor, 23 February 2026, 12:00</td>
    <td><a href="https://sampa3d.si/#area=triglav&amp;band=lst&amp;day=2024-06-21&amp;hour=13&amp;view=417150.0,134450.0,1100.0,-20.0,32.0"><img alt="Surface temperature on the Pokljuka plateau in Triglav National Park on 21 June 2024 at 13:00: buildings and roads warmer than the forest around them" src="https://raw.githubusercontent.com/SAMPA-Project/.github/main/profile/img/surface-temperature-triglav.jpg"></a><br><b>Surface temperature</b>, Triglav National Park (Pokljuka), 21 June 2024, 13:00</td>
  </tr>
</table>

<sub>Times are CET. The values are simulated, not measured, and PM10 is an estimate from measuring stations and the simulated wind. Rivers and the sea are simulated as thin surfaces, so their temperatures are not real water temperatures. Map data: CC BY 4.0.</sub>

## Code

**Simulation on the GPU**

| Repository | What it does |
|---|---|
| [SolarGPU](https://github.com/SAMPA-Project/SolarGPU) | Annual solar irradiance over a digital surface model, with shadows, diffuse and reflected light |
| [LSTGPU](https://github.com/SAMPA-Project/LSTGPU) | Hourly land surface temperature at 1 m from the full surface energy balance |
| [MeteoSensorsOpt](https://github.com/SAMPA-Project/MeteoSensorsOpt) | Best places for meteorological sensors, found with a genetic algorithm |

**Deep learning**

| Repository | What it does |
|---|---|
| [contextual-gcn-sparse-uremovic](https://github.com/SAMPA-Project/contextual-gcn-sparse-uremovic) | Forecasts for places without a sensor, with a graph neural network (weather, traffic, air quality) |
| [unet-shadow-prediction-repic](https://github.com/SAMPA-Project/unet-shadow-prediction-repic) | Shadows predicted from the surface model and the position of the sun with a U-Net |
| [semantic-segmentation-snowcovered-areas-Slovenia-sentinel-2](https://github.com/SAMPA-Project/semantic-segmentation-snowcovered-areas-Slovenia-sentinel-2) | Snow cover from Sentinel-2 images |
| [PhD-kavran](https://github.com/SAMPA-Project/PhD-kavran) | Land use from time series of satellite images with graph neural networks (PhD thesis) |
| [approximate-true-orthophoto-construction-ICP](https://github.com/SAMPA-Project/approximate-true-orthophoto-construction-ICP) | Approximate true orthophotos of buildings from satellite images |

**Tools**

| Repository | What it does |
|---|---|
| [UrbanView3D-1.0](https://github.com/SAMPA-Project/UrbanView3D-1.0) | Viewer for LiDAR data, 3D city models and simulation results |
| [realtime-sensor-data-API](https://github.com/SAMPA-Project/realtime-sensor-data-API) | Sensor data from The Things Network into a database, served through an API |

SolarGPU, LSTGPU and MeteoSensorsOpt are free for noncommercial use (PolyForm Noncommercial 1.0.0). Datasets are in the [SAMPA community on Zenodo](https://zenodo.org/communities/sampa), trained models on [Hugging Face](https://huggingface.co/sampa-project).

## Journal articles

- GPU-based solar irradiance estimation over digital surface models using structurally lossless viewshed compression. *Remote Sensing*, 2026. [doi:10.3390/rs18173044](https://doi.org/10.3390/rs18173044)
- High-resolution urban-scale impact of retro-reflective façade materials on building thermal load. *Scientific Reports*, 2025. [doi:10.1038/s41598-025-30085-3](https://doi.org/10.1038/s41598-025-30085-3)
- Contextualized spatio-temporal graph-based method for forecasting sparse geospatial sensor networks. *Expert Systems with Applications*, 2025. [doi:10.1016/j.eswa.2025.128779](https://doi.org/10.1016/j.eswa.2025.128779)
- Optimization-based downscaling of satellite-derived isotropic broadband albedo to high resolution. *Remote Sensing*, 2025. [doi:10.3390/rs17081366](https://doi.org/10.3390/rs17081366)
- Detection and optimization of photovoltaic arrays' tilt angles using remote sensing data. *Applied Sciences*, 2025. [doi:10.3390/app15073598](https://doi.org/10.3390/app15073598)
- Investigating the influence of reflective materials on indoor thermal environment and solar reflectance in buildings. *Case Studies in Thermal Engineering*, 2024. [doi:10.1016/j.csite.2024.104333](https://doi.org/10.1016/j.csite.2024.104333)
- High-resolution spatiotemporal assessment of solar potential from remote sensing data using deep learning. *Renewable Energy*, 2024. [doi:10.1016/j.renene.2023.119868](https://doi.org/10.1016/j.renene.2023.119868)
- Novel GPU-accelerated high-resolution solar potential estimation in urban areas by using a modified diffuse irradiance model. *Applied Energy*, 2024. [doi:10.1016/j.apenergy.2023.122129](https://doi.org/10.1016/j.apenergy.2023.122129)

Conference papers, theses and talks are in the [project bibliography](https://gemma.feri.um.si/sampa/bibliography/).

## Who we are

SAMPA was carried out by the [Faculty of Electrical Engineering and Computer Science, University of Maribor](https://feri.um.si/en/) and the [Geodetic Institute of Slovenia](https://gis.si/en) ([team](https://gemma.feri.um.si/sampa/team/)). Project leader and contact: [Niko Lukač](mailto:niko.lukac@um.si).

The project was funded by the [Slovenian Research and Innovation Agency (ARIS)](https://www.aris-rs.si/en/), project J7-50095.

<sub>The map is derived from LiDAR data of CLSS, GURS (CC BY 4.0), weather data of ARSO (CC BY 4.0) and ERA5, and PM10 measurements of the Municipality of Maribor. Contains modified Copernicus Climate Change Service information 2026. Neither the European Commission nor ECMWF is responsible for any use that may be made of the Copernicus information or data it contains.</sub>
