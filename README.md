# Urban Heat in the LA28 Olympics

![LA28](la28.jpg)
Image: [LA Coliseum](https://www.lacoliseum.com/2028-summer-olympics-to-be-held-at-the-greatest-stadium-in-the-world/)

## About
This repository contains an analysis of surface temperatures around the facilities for the 2028 Summer Olympics in Los Angeles. It compares the average surface temperature within 500 m of each facility to the average across the LA urban area. Highlights of this analysis include:
- Visualizing temperature rasters
- Searching a SpatioTemporal Asset Catalog (STAC)
- Using loops to perform calculations
- Data wrangling

## Repository structure

```
├── README.md
├── .gitignore
├── la28.jpg
├── urban-heat.ipynb
└── data                      # not tracked (listed in .gitignore)
    ├── la28-facilities.csv
    └── tl_2026_us_uac20/
```

- `urban-heat.ipynb`: the notebook with the full analysis
- `la28.jpg`: the header image for this README
- `data/`: input data. This folder is not in the repository. See **Data access** below to recreate it.

## Data access

The data files are not stored in this repository. To run the notebook, create a `data` folder in the repository's root and add:

- **Urban area boundaries:** Download the 2026 Urban Areas shapefile from the [Census TIGER/Line website](https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.2026.html) and place the `tl_2026_us_uac20` folder in `data/`.
- **Venue data:** `la28-facilities.csv`, which lists each venue's name, sports and coordinates. The file was provided by the EDS 220 instructors, who compiled it from the LA28 venues page and Wikipedia. It is available through the EDS 220 course materials.
- **Landsat surface temperature:** No download needed. The notebook accesses and downloads Landsat Collection 2 Level-2 data (surface temperature band `lwir11`) directly from the Microsoft Planetary Computer.

## References
1. LA Coliseum. (2017, September 15). 2028 Summer Olympics to be held at "the greatest stadium in the world." Los Angeles Coliseum. https://www.lacoliseum.com/2028-summer-olympics-to-be-held-at-the-greatest-stadium-in-the-world/
2. U.S. Geological Survey. Landsat Collection 2 Level-2. Microsoft Planetary Computer. https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2
3. U.S. Census Bureau. (2026). TIGER/Line Shapefiles: 2020 Census Urban Areas. https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.2026.html
4. LA28. Venues. https://la28.org/en/games-plan/venues.html
5. Wikipedia contributors. Venues of the 2028 Summer Olympics and Paralympics. Wikipedia. https://en.wikipedia.org/wiki/Venues_of_the_2028_Summer_Olympics_a
6. C. Galaz-Garcia and F. Nadeem. EDS 220: Working with Environmental Datasets. (Fall 2026). UCSB Master of Environmental Data Science