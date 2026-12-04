# GSP Belgrade bus network: SNA analysis

Social network analysis of the bus lines operated by GSP Belgrade in two or three municipalities. The goal is to identify which stops and road segments connect parts of the network, and which failures would break those connections.

## Data

The analysis uses two GTFS feeds of GSP Belgrade (agency `BGPREVOZ`), both downloaded from [data.gov.rs](https://data.gov.rs/sr/datasets/gtfs/), and one dataset of municipal boundaries:

- **City feed**, version 34 (`feed_version` in `feed_info.txt`), downloaded on 04.12.2026, with about 3,300 stops. Used for Savski venac and Voždovac.
- **Suburban feed**, version 9, downloaded on 04.12.2026. Used for Obrenovac, which is served mainly by suburban lines and has 10 stops in the city feed but 641 in the suburban feed.
- **Municipal boundaries:** RGZ (Republički geodetski zavod), via [geosrbija.rs](https://download.geosrbija.rs/download/download), downloaded on 04.12.2026. The GeoPackage (`opstine_gpkg.gpkg`, EPSG:32634) contains 197 municipalities, including the 17 municipalities of the City of Belgrade. The same data is also available as CSV (`opstine_csv.csv`).

The two feeds are different snapshots of the timetable. The analysis compares the municipalities built from them, and this is taken into account in the Limitations.

The GTFS files and the boundary files are not included in this repository because of their size. Download them manually and unzip each one into its folder in `data/`: the city feed into `data/Beograd/`, the suburban feed into `data/prigradske/`, and the boundaries into `data/granice/`.

The analysis uses the weekday service (`service_id = RD`, Monday to Friday, defined in `calendar.txt`).

| Source | File | Used for |
|---|---|---|
| City feed | `stops.txt` | Nodes: stop ID, name, and coordinates |
| City feed | `routes.txt` | Bus lines: route ID and short name |
| City feed | `trips.txt` | Links each trip to its line, service, and direction |
| City feed | `calendar.txt` | Selects the weekday service (`RD`) |
| City feed | `stop_times.txt` | Edges between consecutive stops and their travel times |
| Suburban feed | `stops.txt`, `routes.txt`, `trips.txt`, `calendar.txt`, `stop_times.txt` | The same uses, for Obrenovac |
| Boundaries | `opstine_gpkg.gpkg` | Municipality polygons; assigns each stop to its municipality (point in polygon) |

Municipal boundaries: see above.

## Structure

```
data/
  Beograd/       # city GTFS feed (not stored in the repository)
  prigradske/    # suburban GTFS feed (not stored in the repository)
  granice/       # municipal boundaries (not stored in the repository)
notebooks/     # Jupyter notebook with the analysis
src/           # helper functions for loading data and building the graph
results/       # tables and charts
```

## Running the analysis

```bash
pip install -r requirements.txt
jupyter notebook notebooks/analysis.ipynb
```

## Methods

- **Graph per municipality:** nodes are stops, edges connect consecutive stops on the same line, and edge weight is the scheduled travel time between those stops, derived from `arrival_time` and `departure_time` in `stop_times.txt`.
- **Structural holes:** `nx.constraint` and `nx.effective_size`.
- **Edge sensitivity:** edge betweenness centrality and bridges (`nx.bridges`).
- **Robustness test:** removal of the most important edges and stops, measuring the size of the largest connected component and the average shortest path length.
- **Comparison of municipalities:** density, number of bridges, share of stops with low constraint, and the result of the robustness test.

## Limitations

GTFS contains the planned timetable, not actual passenger numbers, delays, or stop capacity. The results apply to one weekday (service `RD`), and the conclusions are structural, not direct measurements of load. The city feed (version 34, valid from 27.10.2026) and the suburban feed (version 9, valid from 13.05.2026) are different timetable snapshots, so the Obrenovac graph reflects a different timetable period than the Savski venac and Voždovac graphs. The comparison is therefore structural, and the results are not directly comparable in terms of timing.

## Use of generative AI

Two generative AI tools were used. Each use is listed with its purpose and representative prompts. Prompts are quoted in Serbian, as they were written.

**Google Gemini: finding data sources**

- **Purpose:** finding and comparing sources for municipal boundaries, and navigating the RGZ download portal (geosrbija.rs) to choose the right layer and format.
- **Representative prompts:**
  - „Треба ми поуздан извор за граница градских општина Београда у формату који могу да користим за геопросторну анализу“ (a request for a reliable source of municipal boundaries, with a list of questions on official and open sources, formats, CRS, licence and coverage).
  - „kako mogu da pretrazim“ (how to search the portal).

**Claude (Anthropic): coding, checking and writing**
## License

This work was produced for a university course (Napredna analiza podataka).
