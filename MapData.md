# Map Data Sources

## About

This section describes the method and data sources for constructing the world map SVG from shapefiles.

> It does not cover the steps for constructing the country metadata that describes the landmass classification and their territories, as these were gathered and curated from various sources and aren't necessary for the SVG.

## Introduction: Why SVG?

We're opting for SVG to display the world map in React Leaflet. It's a practical choice compared to GeoJSON, which can be bulky. SVG keeps things lightweight and allows us to style the map directly in the JSX using SVG and CSS.

## Constructing the World Map SVG from GeoJSON

In order to construct the SVG, we'll need to construct the GeoJSON from shapefiles. Then we'll clean it up and convert it to SVG in a few processing steps:

1. First, download the raw map data from [Natural Earth](https://www.naturalearthdata.com/downloads/50m-cultural-vectors/) and unzip it. The file I used was `ne_50m_admin_0_countries.zip` and includes the _cultural_ data for each country at a 50m resolution.
2. We need to simplify the data while preserving the islands:

   - Drag and drop the [shapefile](https://en.wikipedia.org/wiki/Shapefile) (.shp), project (.prj) and database files (.dbf) into [MapShaper](https://mapshaper.org/) so that we keep the country attributes. Make sure "detect line intersections" is applied (see top-left corner of the page).
   - In the `Console` tab, run the command

   ```bash
   -explode -simplify weighted keep-shapes 10% -clean -proj merc -dissolve ADM0_A3 copy-fields=ADMIN -o map.geojson format=geojson
   ```

   This will:

   - split the multi-polygons into individual polygons to simplify the shapes down to 10% while preserving the islands (otherwise they would be completely gone)
   - clean up the shape intersections
   - project the data into Mercator
   - join the polygons back to multi-polygons

   The `-o` command will output the data as a GeoJSON file called "map.geojson" and the file size will be ~700kb.

   > Check the [commands documentation](https://github.com/mbloch/mapshaper/wiki/Command-Reference) for more information.

3. Finally, we need to convert the GeoJSON to SVG while keeping the data attributes.

   - Get my [GeoJSON to SVG converter](https://github.com/digitalNaut/geojson2svg). Follow the instructions to set it up. It's as easy as `npm install` in a terminal with [Node.js](https://nodejs.org/en/).
   - Drop the "map.geojson" file into the `/in` folder and run

   ```bash
   npm start -o world-map-mercator -a "properties.ADMIN" "properties.ADM0_A3 A3"
   ```

   This will convert the GeoJSON to SVG and keep the attributes `ADMIN` and `A3` by pulling them from the GeoJSON properties. The `-o` command will output the data as an SVG file called "world-map-mercator.svg".

   - The output will be in the `/out` folder. Copy the new 'world-map-mercator.svg' file to the `/src/assets/images` folder.

No further processing is required. The map is ready to use. The size of the image should be 250px squared, the file size should be under 200 KB, and it should contain the attributes `ADMIN` and `A3` for each country. The ADMIN code is the name of the country, while the A3 code is its ISO 3166-1 alpha-3 code.

## Country Metadata

Since the SVG map only contains the polygons and the country names, we'll need to provide the rest of the information by associating it with the country A3 code. This is data I've curated in a spreadsheet from various trusted sources.

The country metadata is stored in the `src/assets/data/country-metadata.json` file of the project.

It contains the following fields:

| Field    | Type    | Description                                                                 |
| -------- | ------- | --------------------------------------------------------------------------- |
| `a2`     | string  | [ISO 3166-1 alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) code |
| `a3`     | string  | [ISO 3166-1 alpha-3](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-3) code |
| `name`   | string  | Country name                                                                |
| `isl`    | boolean | Is the country an island?                                                   |
| `terr`   | boolean | Is the country a territory?                                                 |
| `cont`   | string  | Continent name                                                              |
| `lat`    | number  | Latitude of the country's capital city                                      |
| `lon`    | number  | Longitude of the country's capital city                                     |
| `wiki`\* | string  | Wikipedia article title                                                     |

> \* The `wikipedia` field is only present if the Wikipedia article title is different from the country name.
