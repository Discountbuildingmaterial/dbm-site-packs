# DBM site packs

Temporary site packs made by DBM MCP's `nsw_site_pack` tool: an aerial photo
and lot boundaries for a site in NSW, in matching GDA2020 / MGA coordinates.

Each folder holds:

- `aerial.jpg`: grid-north-up aerial photo, plus `aerial.jgw` (world file)
- `lots.geojson`: lot boundaries with lot and plan numbers
- `addresses.geojson`: house-number points
- `terrain.json`: ground heights (metres AHD) on a regular grid
- `buildings.geojson`: neighbouring building outlines with ESTIMATED heights
- `site.glb`: 3D scene (terrain + draped aerial + buildings + lot lines)
- `planning.geojson`: mapped planning controls and hazards (zoning, height, FSR, lot size, heritage, flood, bushfire)
- `roads.geojson`, `easements.geojson`: named road centrelines and cadastral easements
- `history_YYYY.jpg` (+ `.jgw`): historical NSW aerials of the same area
- `site.json`: EPSG code, image bounds, metres per pixel, capture date, how the 3D scene maps to the ground

Folders are deleted automatically 7 days after they are made, and this
repository keeps no history, so deleted packs are gone.

Data: © State of New South Wales (Spatial Services). Licensed under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/).
Building footprints and heights: Microsoft Global ML Building Footprints, licensed under the
Open Database License (ODbL).
