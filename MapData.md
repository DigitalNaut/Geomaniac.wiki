# Map Data Sources

## About

This section describes the method and data sources for constructing the world
map SVG from shapefiles.

> It does not cover the steps for constructing the country metadata that
> describes the landmass classification and their territories, as these were
> gathered and curated from various sources and aren't necessary for the SVG.

## Introduction: Why SVG?

We're opting for SVG to display the world map in React Leaflet. It's a practical
choice compared to GeoJSON, which can be bulky. SVG keeps things lightweight and
allows us to style the map directly in the JSX using SVG and CSS.

## Constructing the World Map SVG from GeoJSON

In order to construct the SVG, we'll need to construct the GeoJSON from
shapefiles. Then we'll clean it up and convert it to SVG in a few processing
steps:

1. First, download the raw map data from
   [Natural Earth](https://www.naturalearthdata.com/downloads/50m-cultural-vectors/)
   and unzip it. The file I used was `ne_50m_admin_0_countries.zip` and includes
   the _cultural_ data for each country at a 50m resolution.
2. We need to simplify the data while preserving the islands:

- Drag and drop the [shapefile](https://en.wikipedia.org/wiki/Shapefile) (.shp),
  project (.prj) and database files (.dbf) into
  [MapShaper](https://mapshaper.org/) so that we keep the country attributes.
  Make sure "detect line intersections" is applied (see top-left corner of the
  page).
- In the `Console` tab, run the command

```bash
-clip bbox=-180,-84,180,84 remove-slivers -explode -simplify weighted keep-shapes 10% -clean -proj merc -dissolve GEOUNIT copy-fields=SOVEREIGNT,SOV_A3,ADM0_DIF,ADMIN,ADM0_A3,GEOU_DIF,GEOUNIT,GU_A3,MAPCOLOR7,CONTINENT,SUBREGION,MIN_ZOOM,MIN_LABEL,MAX_LABEL,scalerank,LABEL_X,LABEL_Y,WIKIDATAID,ISO_A2_EH -sort 'SOVEREIGNT' -o features-data.json format=json -o world-map-mercator.svg id-field=GU_A3 format=svg
```

This will:

- clip the map to the bounding box, avoiding a stretched out Antarctica
- split the multi-polygons into individual polygons to simplify the shapes down
  to 10% while preserving the islands (otherwise they would be completely gone)
- clean up the shape intersections
- project the data into Mercator
- join the polygons back to multi-polygons while keeping the country attributes
- output a JSON file with the country data
- export the data as SVG while assigning the geounit's Alpha 3 code to each
  feature id

Attribute data included in the JSON file:

- SOVEREIGNT: Name of the sovereign country
- SOV_A3: Sovereign country Alpha 3 code
- ADM0_DIF: Difference between the sovereign country and the country Alpha 3
  codes
- ADMIN: Name of the administration
- ADM0_A3: Administration Alpha 3 code
- GEOU_DIF: Difference between the geographical unit and the administrative unit
  Alpha 3 codes
- GEOUNIT: Geological unit
- GU_A3: Geological unit Alpha 3 code
- MAPCOLOR7: Map color matching the sovereign country
- CONTINENT: Name of the country's continent
- SUBREGION: Name of the country's subregion
- MIN_ZOOM: Approximate zoom level to display the country label
- MIN_LABEL: Recommended minimum zoom level to display the country label
- MAX_LABEL: Recommended maximum zoom level to display the country label
- scalerank: Relative scale of the country
- LABEL_X: Longitude of the country's label
- LABEL_Y: Latitude of the country's label
- WIKIDATAID: Wikidata ID used to obtain the country data from Wikimedia
- ISO_A2_EH: Alpha 2 code of the sovereign country (for fetching the country
  flags from [Flagpedia's CDN](https://flagcdn.com/))

> Check the
> [commands documentation](https://github.com/mbloch/mapshaper/wiki/Command-Reference)
> for more information.

The resulting file will be called "world-map-mercator.svg" and the file size
will be ~250kb, as well as the JSON file "features-data.json".

The map is ready to use. No further processing is required besides an optional
minimization step using [SVGOMG](https://svgomg.net/).

> Note that SVGOMG minimization has a possibility of breaking the map depending
> on the settings selected.
