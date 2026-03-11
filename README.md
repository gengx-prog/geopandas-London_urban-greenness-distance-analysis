 GeoPandas-Based Urban Greenness Distance Analysis in London

A reproducible Python/GeoPandas spatial analysis workflow for measuring the proximity of address points to urban green areas in London. This project was developed in JupyterLab as part of SSCI 586: GIS Programming and Customization at the University of Southern California.

 Project Overview

This project builds a reproducible spatial workflow for:

- reading and cleaning vector datasets in Python
- transforming all layers into an appropriate projected coordinate system
- extracting urban green areas from land use data
- calculating minimum Euclidean distance from address points to green areas
- visualizing land use, road networks, green-space patterns, and distance outputs

The workflow demonstrates how GeoPandas can support distance-based urban spatial analysis in a notebook environment.

 Study Area

 London, United Kingdom
- Analysis projection: EPSG:27700
- Distances are measured in meters

London is used as the sole study area for the full GeoPandas-based urban greenness distance workflow, including land use processing, green-space extraction, distance calculation, thematic mapping, and histogram-based summary.

 Main Objective

The main analytical objective is to calculate the minimum Euclidean distance from each address point to the nearest urban green area and visualize the resulting spatial pattern.

This project also explores how land use data, road context, and proportional-symbol mapping can be combined to better interpret urban greenness accessibility.

 Data Sources

This project uses OpenStreetMap-based vector data and Google Earth Engine outputs for London.

 London datasets
- `gis_osm_roads_free_1.shp`  
  Road network data used for spatial context and mapping
- `gis_osm_landuse_a_free_1.shp`  
  Land use polygons used to identify urban green areas
- `gis_osm_pois_a_free_1.shp`  
  Points of interest data used for reference and spatial context

These datasets are originally in **EPSG:4326** and must be reprojected before any distance-based analysis.

 Google Earth Engine
Google Earth Engine was used primarily to support reference mapping and visualization for the London study area.

 Methods

The workflow includes the following major steps:

1. Import vector datasets for London
2. Check geometry validity and clean missing or problematic inputs
3. Reproject all datasets into EPSG:27700
4. Prepare study-area layers for consistent spatial processing
5. Extract urban green categories from land use data
6. Create green-space visualization outputs, including proportional-symbol or bubble-style mapping
7. Calculate the minimum Euclidean distance from address points to green areas
8. Save results into a `min_distance` attribute
9. Visualize the outputs using thematic mapping
10. Summarize the distribution of distance values with a histogram

Additional display refinements were applied to the histogram, including:
- removal of zero-distance values
- clipping of extreme outliers for visualization
- consistent bin widths
- mean and median reference lines

 Outputs

The workflow produces a consistent set of maps and analytical outputs, including:

- land use classification maps
- green areas and road network reference maps
- bubble/proportional-symbol visualizations of green space
- address point distribution maps
- `min_distance` thematic maps
- histogram summary of distance values

 Key Result

For the London study area, after removing zero-distance values and clipping extreme outliers for display:

- nonzero sample size: **42,257**
- median distance: **232 meters**
- mean distance: **269 meters**
- only **2 values above 1300 meters**

These results suggest that many addresses in the study area are located within a few hundred meters of an urban green area.

 Repository Structure

```text
geopandas-London_urban-greenness-distance-analysis/
├── README.md
├── requirements.txt
├── London_Project3.ipynb
├── Google_Earth_project3.ipynb
├── data/
│   └── README_data.md
└── figures/
Notebooks
London_Project3.ipynb

Main GeoPandas workflow for:

land use processing

urban green area extraction

distance calculation

map production

histogram summary

Google_Earth_project3.ipynb

Google Earth Engine notebook used to support London study-area visualization and reference mapping.

Requirements

Typical Python libraries used in this project include:

geopandas

pandas

numpy

matplotlib

jupyter

earthpy

earthengine-api

geemap

A simple requirements.txt can be used to recreate the environment.

How to Run

Clone this repository

Install the required Python libraries

Prepare the input datasets in the expected folders

Open the notebooks in JupyterLab

Run the workflow cells in sequence

Export or save the resulting figures and outputs

Data Availability

Raw datasets are not included in this repository.

To reproduce the workflow, users should prepare the required London input datasets separately, including:

OpenStreetMap vector layers

optional Google Earth Engine exports for reference visualization

A separate data/README_data.md file is recommended to describe:

source information

download links

folder structure

projection requirements

Limitations

This project has several limitations:

Euclidean distance only
The min_distance metric is based on straight-line distance rather than network distance, so it does not represent realistic walking routes or travel time.

Green-space definition sensitivity
Urban green areas were derived by filtering land use categories. Different classification choices, or the inclusion/exclusion of small fragmented polygons, may change the distance distribution and map patterns.

Reproducibility of Earth Engine exports
The Google Earth Engine export process can be further improved by standardizing visualization parameters and adding clearer logging for AOI selection and task status.

Future Improvements

Possible future extensions include:

replacing Euclidean distance with network distance

evaluating accessibility to other destination types such as schools or hospitals

packaging the workflow into reusable functions

enabling batch processing for other cities

automating comparative reporting workflows

Acknowledgment

AI tools were used during workflow refinement, debugging, and documentation support.

Author

XC Geng