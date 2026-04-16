# Network Data Analysis Coursework

This repository contains the Python implementation for the Network Data Analysis coursework. The project is divided into two main sections: analyzing Wikidata editor social networks and evaluating spatial road networks in Leeds.

## Repository Structure

* **`Part1_Wikidata_Networks.ipynb`**
    * **Task A:** Memory-safe construction of editor communication networks from Wikidata Talk pages.
    * **Task B:** Extraction of network metrics to identify Small-World and Scale-Free (power-law) properties.
    * **Task C:** Implementation of shortest-path and linear threshold epidemic models to track complex contagions.
* **`Part2_Leeds_Spatial_Analysis.ipynb`**
    * **Task A:** Extraction of a 1 sq km driving network in Leeds using OSMnx, and verifying Kuratowski's theorem for planarity.
    * **Task B:** Snapping accident coordinates to the network and calculating spatial autocorrelation (Moran's I & K-Function).
    * **Task C:** Network Node Voronoi partitioning and heuristic waypoint routing to map non-overlapping 42km marathon routes.

## Dependencies

To run the notebooks , please install the required libraries:

```bash
pip install pandas numpy matplotlib networkx osmnx geopandas shapely spaghetti libpysal esda