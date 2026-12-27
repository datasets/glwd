<a className="gh-badge" href="https://datahub.io/core/glwd"><img src="https://badgen.net/badge/icon/View%20on%20datahub.io/orange?icon=https://datahub.io/datahub-cube-badge-icon.svg&label&scale=1.25" alt="badge" /></a>

GLWD - Global Lakes and Wetlands Database
====

The Caspian Sea covers about 380,000 km², more than the next five largest lakes combined. The database maps the outlines of the world's 3,067 largest lakes and 654 largest reservoirs, plus about 245,000 smaller lakes, reservoirs and rivers, as GeoJSON and shapefiles; it is WWF's Global Lakes and Wetlands Database, published in 2004.

Global Lakes and Wetlands Database Levels 1 and 2 Polygons as GeoJSON (.geojson/.topojson) with original format (.shp), via WWF https://worldwildlife.org/pages/global-lakes-and-wetlands-database. 

## Before you use it

- **No wetlands in the GeoJSON.** The GeoJSON and TopoJSON files hold lakes, reservoirs and rivers (levels 1 and 2). The wetlands are in level 3, a raster grid in [shp/level-03](shp/level-03).
- **This is the 2004 version.** The outlines are older still: the Aral Sea is drawn at about 66,000 km², its size before it dried up. For current work use [version 2](https://www.hydrosheds.org/products/glwd), published in 2025 under a CC BY 4.0 licence.
- **Non-commercial use only.** The authors allow version 1 to be used "for non-commercial scientific, conservation and educational purposes" and say users may not republish or redistribute it. Their full terms are in [GLWD_Data_Disclaimer.pdf](shp/level-01/GLWD_Data_Disclaimer.pdf). This page used to call the data public domain, which was wrong.

Source: Lehner, B. and Döll, P. (2004), Development and validation of a global database of lakes, reservoirs and wetlands, Journal of Hydrology 296, 1-22.
