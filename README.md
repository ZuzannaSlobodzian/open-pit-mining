# Development of a Continuous Monitoring Method for Mining Excavation Sites Using Satellite Data

Open-pit mining supplies more than two thirds of annual mineral production worldwide, while the excavations fragment the landscape and, in some cases, contaminate the environment for decades. After closure a former pit is commonly turned into a reservoir, a forest or agricultural land, or the pit is filled with permitted waste. In 2019–2022 the Polish Geological Institute identified 4,172 former pits in which waste had been deposited without authorisation.

The aim of the thesis is to develop a system for the continuous monitoring of open-pit mining sites based on Earth Observation techniques. Detection of surface movement is based on the coherence analysis of Sentinel-1 radar scenes, supported by Sentinel-2 imagery for the water and vegetation masks. The procedure is automated and adjusted to various sites over various intervals of time. Radar pairs with an interval of twelve days are obtained from March to November, with the winter season excluded due to the weather conditions. After the coherence analysis, the Normalised Difference Activity Index is obtained for each pair by comparing the coherence of a pixel with the mean coherence of stable ground, in order to improve accuracy. For every pair the outcomes of the algorithm are summarised on two maps understandable to a user without a technical background.

The workflow was applied to Łubienica XII during the 2024 and 2026 seasons and to Ryczołek IV during the seasons of 2019, 2020 and 2022. Both sites, former sand and gravel mines located in the Mazowieckie Voivodeship, were under reclamation throughout the analysed period. Across most of the observed pairs an unchanged surface was successfully distinguished from disturbed ground, with some local misreadings remaining. In the 2026 season the Łubienica XII mine was also observed with the NISAR satellite, in order to test whether an L-band measurement can improve the quality of the analysis.

![Activity map and optical images for Lubienica, 22.09.2024–04.10.2024](docs/2024.09.22-2024.10.04_activity_map_optical_images.png)

## Requirements

- Windows with **SNAP** + **esa_snappy** (Python linked to SNAP)
- **Python 3.9+**
- **NASA Earthdata** token (`token_asf`)
- **Google Earth Engine** project id (`gee_project`)

```bash
cd /c/open_pit_mining/open-pit-mining

python -m pip install -e .

python -m pip install -e ".[nisar]"
```

Place `token_asf` and `gee_project` in this folder.

## Run

```bash
open-pit-mining init --root /c/output/path \
  --mine /c/path/to/mine.geojson \
  --start START_DATE \
  --end END_DATE \
  --reference-center LON LAT \
  --voivodeship VOIVODESHIP
  
open-pit-mining pipeline --root /c/output/path
```

The default call leaves out `--sensor`. The sensor then follows the start date: Sentinel-1 when `--start` is before 2026-06-17, and NISAR when `--start` is on or after 2026-06-17.

Add `--sensor nisar` to use NISAR for any period. Add `--sensor sentinel1` to keep Sentinel-1 for any period.

```bash
open-pit-mining init --root /c/output/path \
  --mine /c/path/to/mine.geojson \
  --start START_DATE \
  --end END_DATE \
  --reference-center LON LAT \
  --voivodeship VOIVODESHIP \
  --sensor nisar

open-pit-mining pipeline --root /c/output/path
```

### Example for Łubienica XII mine

```bash
open-pit-mining init --root /c/output/lubienica \
  --mine /c/open_pit_mining/open-pit-mining/lubienica_mine_polygon.geojson \
  --start 2024-03-01 \
  --end 2024-11-30 \
  --reference-center 21.0828 52.7025 \
  --voivodeship mazowieckie \

open-pit-mining pipeline --root /c/output/lubienica
```

## Outputs

```text
lubienica/
  project.yaml
  raw/                 # SAFE .zip  or  NISAR GSLC .h5 subsets
  coherence/
    mine/              # GeoTIFF coherence (+ layover/shadow when SNAP)
    reference/
  activity_maps/       # PNG maps
```
