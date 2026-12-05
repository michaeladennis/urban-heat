# Urban Heat in the LA28 Olympics

![LA28](la28.jpg)
Image: [LA Coliseum](https://www.lacoliseum.com/2028-summer-olympics-to-be-held-at-the-greatest-stadium-in-the-world/)

## About
The purpose of this notebook is to perform an analysis investigating the temperatures at the facilities for the 2028 Summer Olympics in Los Angeles. Highlights of this analysis include:
- Visualizing temperature rasters
- Searching a STAC
- Using loops to perform calculations
- Data wrangling

## Repository structure

This repository consists of three different components. This README.md, the python notebook to complete the analysis, titled `urban-heat.ipynb`, and a .gitignore where the data is listed due to large files. The data necessary to recreate this analysis can be accessed at the links listed in the references. The repository structure is as follows: 

```
├── README.md
├──.gitignore
|    └── data
|       ├── la28-facilities.csv
|       └── tl_2026_us_uac20
|           ├── tl_2026_us_uac20.cpg
|           ├── tl_2026_us_uac20.dbf
|           ├── tl_2026_us_uac20.prj
|           ├── tl_2026_us_uac20.shp
|           ├── tl_2026_us_uac20.shp.ea.iso.xml
|           ├── tl_2026_us_uac20.shp.iso.xml
|           └── tl_2026_us_uac20.shx
├── la28.jpg
└── urban-heat.ipynb
```

## Data
- The Landsat data comes from the Microsoft Planetary Computer STAC. Specifically, this analysis uses the 2026 imagery with surface temperature band `lwir11`. The data comes from Landsat Collection-2 Level-2, with atmospherically corrected surface reflectance and temperature data.
- The boundary data in this analysis is from the US Census Bureau. This shape file contains all legal boundaries of urban areas as of January 2026.
- The venus data comes directly from the LA28 website, cross-referenced with Wikipedia. This data gives locations for each of the venues that will be hosting different events at the 2028 Summer Olympics. 

## References
1. LA Coliseum. (2017, September 15). 2028 Summer olympics to be held at “the greatest stadium in the world” - Los Angeles Coliseum. Los Angeles Coliseum. https://www.lacoliseum.com/2028-summer-olympics-to-be-held-at-the-greatest-stadium-in-the-world/
2. Microsoft planetary computer. (2024). Microsoft.Com. https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2
3. US Census Bureau. (2026, October 14). TIGER/line shapefiles. Census.Gov. https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.2026.html
4. Venues. (2024). La28.Org. https://la28.org/en/games-plan/venues.html
5. Wikipedia Contributors. (2024, October 31). Venues of the 2028 summer olympics and paralympics. Wikipedia; Wikimedia Foundation.
6. C. Galaz-Garcia and F. Nadeem. EDS 220: Working with Environmental Datasets.
(Fall 2026). UCSB Master of Environmental Data Science