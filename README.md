# GSP Belgrade bus network: SNA analysis

Social network analysis of the bus lines operated by GSP Belgrade in two or three municipalities. The goal is to identify which stops and road segments connect parts of the network, and which failures would break those connections.

## Data

The analysis uses two GTFS feeds of GSP Belgrade (agency `BGPREVOZ`), both downloaded from [data.gov.rs](https://data.gov.rs/sr/datasets/gtfs/):

- **City feed**, version 34 (`feed_version` in `feed_info.txt`), downloaded on 04.12.2026, with about 3,300 stops. Used for Savski venac and Voždovac.
- **Suburban feed**, version 9, downloaded on 4.12.2026. Used for Obrenovac, which is served mainly by suburban lines and has 10 stops in the city feed but 641 in the suburban feed.

The two feeds are different snapshots of the timetable. The analysis compares the municipalities built from them, and this is taken into account in the Limitations.

The GTFS files are not included in this repository because of their size. Download them manually and unzip each feed into its own folder in `data/`.

The analysis uses the weekday service (`service_id = RD`, Monday to Friday, defined in `calendar.txt`).

| GTFS file | Used for |
|---|---|
| `stops.txt` | Nodes: stop ID, name, and coordinates |
| `routes.txt` | Bus lines: route ID and short name |
| `trips.txt` | Links each trip to its line, service, and direction |
| `calendar.txt` | Selects the weekday service (`RD`) |
| `stop_times.txt` | Edges between consecutive stops and their travel times |

Municipal boundaries: RGZ (Republički geodetski zavod), via [geosrbija.rs](https://download.geosrbija.rs/download/download), downloaded on 04.12.2026. The GeoPackage (`opstine_gpkg.gpkg`, EPSG:32634) contains 197 municipalities, including the 17 municipalities of the City of Belgrade. The same data is also available as CSV (`opstine_csv.csv`).

## Structure

```
data/          # GTFS files (not stored in the repository)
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

[Name the tool, its purpose, and representative prompts, in line with the course rules.]

## License

This work was produced for a university course (Napredna analiza podataka).
