# GSP Belgrade bus network: SNA analysis

Social network analysis of the bus lines operated by GSP Belgrade in three municipalities: Savski venac, Voždovac and Obrenovac. The analysis identifies stops with structural holes and road segments (edges) whose failure would break connections in the network, and compares the three municipalities.

The analysis is structural. It describes the planned timetable and does not measure passenger load or load by time of day.

## Data

The analysis uses two GTFS feeds of GSP Belgrade (agency `BGPREVOZ`) and one dataset of municipal boundaries. All were downloaded on 04.12.2026.

- **City feed**, version 34 (`feed_version` in `feed_info.txt`), valid from 27.10.2026, from [data.gov.rs](https://data.gov.rs/sr/datasets/gtfs/).
- **Suburban feed**, version 9, valid from 13.05.2026, from [data.gov.rs](https://data.gov.rs/sr/datasets/gtfs/).
- **Municipal boundaries:** RGZ (Republički geodetski zavod), via [geosrbija.rs](https://download.geosrbija.rs/download/download). The GeoPackage `opstine_gpkg.gpkg` (layer `sql_statement`, EPSG:32634) contains 197 municipalities. The same data is also available as `opstine_csv.csv`.

The two feeds are different sources with different timetable versions. They were prepared separately, then merged into one dataset and cleaned, as described below.

The GTFS files and boundary files are not stored in the repository because of their size. Download them and unzip each one into its folder: the city feed into `data/Beograd/`, the suburban feed into `data/prigradske/`, and the boundaries into `data/granice/`.

### Merging

Each GTFS file is concatenated from both feeds. A column `zone` (`beograd` or `predgradje`) records the feed each row comes from. Duplicates are then removed by key:

| File | Key | Rows before | Rows after |
|---|---|---|---|
| `stops.txt` | `stop_id` | 5,902 | 5,521 |
| `routes.txt` | `route_id` | 533 | 533 |
| `trips.txt` | `trip_id` | 81,509 | 81,509 |
| `calendar.txt` | `service_id` | 6 | 3 |
| `stop_times.txt` | `trip_id`, `stop_sequence` | 2,086,597 | 2,086,597 |
| `feed_info.txt` | full row | 2 | 2 |

Before merging, the overlap of `trip_id` between the feeds was checked and is zero. A total of 381 stops appear in both feeds with the same `stop_id`, `stop_code`, name and coordinates, so each is kept once.

### Assigning stops to municipalities

Each stop is assigned to a municipality with a point-in-polygon test (`geopandas.sjoin`, `predicate='intersects'`). Stop coordinates (WGS 84) are transformed to EPSG:32634 first. A stop on a municipal border matches both municipalities and is kept once, with the first match.

Municipalities are identified by their registration numbers (`opstina_maticni_broj`): Voždovac 70106, Savski venac 70220, Obrenovac 70190. In total 1,280 stops are assigned: Obrenovac 641, Voždovac 477, Savski venac 162. The assignment is saved in `data_clear/stops_filter.csv` (column `opstina_ime`).

### Service and trip selection

Only the weekday service is used (`service_id = RD`, Monday to Friday). Services `N` and `S` are excluded.

A trip is kept if at least one of its stops is one of the 1,280 stops in the three municipalities. The whole trip is kept, including stops outside them. Routes, calendar entries and stops are kept only if the remaining trips use them.

Result, saved in `data_clear/`:

| File | Rows |
|---|---|
| `stops.txt` | 3,413 |
| `routes.txt` | 243 |
| `trips.txt` | 21,255 |
| `stop_times.txt` | 562,474 |
| `calendar.txt` | 1 |

`stop_times.txt` in `data_clear/` is prepared for the analysis and is not a standard GTFS file. Times in `arrival_time` and `departure_time` are stored as seconds after midnight (for example `20400` instead of `05:40:00`), so that travel times can be calculated directly. Two columns are added: `next_stop`, the ID of the next stop on the same trip (empty for the last stop of a trip), and `next_arr`, the arrival time at that next stop in seconds. The columns `pickup_type`, `drop_off_type` and `timepoint` are not included.

The columns `zone` and `parent_station` are removed from these files. No rows are orphaned: every `stop_id` in `stop_times` exists in `stops`, every `trip_id` in `stop_times` exists in `trips`, and every `route_id` in `trips` exists in `routes`.

## Method

### Graph per municipality

- **Nodes:** stops assigned to the municipality.
- **Edges:** consecutive stops (by `stop_sequence`) of the same trip. An edge is kept only if both of its stops are in the municipality. Stops with no such edge are not in the graph. For Savski venac, 162 stops are assigned and 152 appear in the graph.
- **Edge attributes:** `n_trips` is the number of distinct trips that use the edge. `mean_travel` is the mean scheduled travel time in seconds, from the departure at the first stop to the arrival at the next one.
- **Direction:** the graph is undirected (`nx.Graph`). The two directions of a pair (A→B and B→A) become one edge. When both directions exist, the attributes of the later row are kept and the other direction is not summed.
- **Weight:** no edge weight is set. Travel time is stored as the attribute `mean_travel`.

### Measures

- **Structural holes:** `nx.constraint` and `nx.effective_size` for each stop. A stop with high constraint is connected mostly to stops that are already connected to each other.
- **Edge sensitivity:** edge betweenness centrality, which shows how many shortest paths pass through each edge, and bridges (`nx.bridges`), whose removal disconnects the graph.
- **Hubs:** the number of neighbours of each stop (degree).
- **Robustness test:** stops are removed in decreasing order of node betweenness, which is computed once on the full graph. After each removal the size of the largest connected component is recorded. The average shortest path length of that component is recorded every 10 removals.
- **Comparison of municipalities:** density, number of bridges, share of bridges, share of stops with low constraint, mean constraint and effective size, and the robustness curve for each municipality.

Community detection is not used, because it is not part of the question.

### Status

Data preparation, graph construction and the structural measures are complete for all three municipalities: structural holes (`constraint` and `effective_size`), edge betweenness, bridges and the robustness test. The comparison of the municipalities is in the Results section. The interactive graphs are saved to `result/` by running `notebooks/grafici.ipynb` with `sacuvaj=True`.

## Results

Comparison of the three municipalities (graphs with edges inside each municipality only):

| Municipality | Stops | Edges | Components | Density | Bridges | Share of bridges | Share of low constraint | Mean constraint | Mean effective size |
|---|---|---|---|---|---|---|---|---|---|
| Savski venac | 152 | 186 | 1 | 0.0162 | 68 | 0.366 | 0.263 | 0.557 | 2.322 |
| Voždovac | 470 | 513 | 8 | 0.0047 | 148 | 0.288 | 0.211 | 0.527 | 2.150 |
| Obrenovac | 640 | 755 | 3 | 0.0037 | 104 | 0.138 | 0.278 | 0.474 | 2.327 |

Savski venac has the highest share of bridges (about 37 %), so its network is the closest to a tree. Obrenovac has the lowest share (about 14 %), which fits its more alternative paths between parts of the network. The mean constraint is lowest in Obrenovac (0.474) and highest in Savski venac (0.557). The mean effective size is similar in all three (2.15 to 2.33).

The share of stops with low constraint depends on the threshold. With a threshold of 0.5, Voždovac has the lowest share (0.211), but at 0.3 and 0.4 it is also the lowest, while at 0.6 the order changes. Many stops have a constraint of exactly 0.5, so a strict comparison at that value is sensitive to ties. For this reason the ranking of the municipalities on this indicator is not treated as a result.

The robustness test removes stops in decreasing order of betweenness and tracks the size of the largest connected component. Savski venac loses its largest component fastest: after 10 removed stops, 52 of its 152 stops remain in the largest component, and after 50 removals only 12 remain. Voždovac's largest component contains 446 of its 470 stops, and after 10 removals 236 remain. Obrenovac keeps its largest component for longest, with 225 stops remaining after 50 removals. Absolute sizes depend on network size, so the relative curve is the better comparison.

## Limitations

- **Planned timetable:** GTFS describes the scheduled timetable, not actual passengers, delays or stop capacity. The results describe structure and do not measure load.
- **One weekday:** only the weekday service (`RD`) is analysed.
- **Two timetable versions:** the city feed (version 34) and the suburban feed (version 9) are different snapshots of the timetable. The merged network combines these two periods. The comparison between municipalities is therefore structural, and the timing of the two graphs is not directly comparable.
- **Municipal cut:** each graph uses only edges with both ends in its municipality. Measures for stops near the border are affected by this, and stops with a single connection to another municipality are excluded from the graph.
- **Border stops:** a stop on a municipal border is assigned to the first matching municipality.
- **Scheduled times:** travel times are averages of planned values, not observed times.
- **Undirected graph:** the direction of travel is not represented, so A→B and B→A are one edge.
- **Low-constraint threshold:** the threshold of 0.5 was chosen by hand. Stops with only one neighbour always have constraint 1, and many stops have constraint exactly 0.5, so the share of low-constraint stops changes with the threshold and with the inclusion of end stops.

## Conclusion

The network of Savski venac is the most vulnerable to the removal of key stops: most of its edges are bridges, and its largest component breaks apart quickly. Obrenovac has the smallest share of bridges and the slowest relative decline of its largest component, so it is the most robust of the three. Voždovac lies between the other two on the share of bridges (0.288) and the mean constraint (0.527). All conclusions are structural and apply to the planned timetable, not to actual passenger numbers.

## Use of generative AI

Three generative AI tools were used during the project. Prompts are quoted in Serbian, as they were written.

**Google Gemini: finding data sources**

- **Purpose:** finding and comparing sources for municipal boundaries, and navigating the RGZ download portal (geosrbija.rs) to choose the right layer and format.
- **Representative prompts:**
  - „Треба ми поуздан извор за граница градских општина Београда у формату који могу да користим за геопросторну анализу“ (a request for a reliable source of municipal boundaries, with questions on formats, CRS, licence and coverage).
  - „kako mogu da pretrazim“ (how to search the portal).

**ChatGPT: writing prompts for Claude**

- **Purpose:** drafting the prompts given to Claude for coding tasks, so that each request states its inputs, steps and constraints.

**Claude (Anthropic): coding, checking and writing**

- **Purpose:** writing the data preparation and graph code, checking results, and drafting the README.
- **Representative prompts:**
  - „Imam GTFS podatke u dva foldera: data/Beograd i data/prigradske. Oba foldera sadrže iste fajlove…“ (a request for code that merges the two feeds and removes duplicates, with the constraints listed).
  - „pre nego što nastavimo, hoću da u ovoj for petlji izmeniš kod tako da dodaš još jednu kolonu, a to je zone…“ (a request to add the `zone` column to the merge).
  - „Potrebno je da mi uredis trenutnu svesku koju sam napisao tako da bude lepo citljiva i da jasno prikazuje svaki od grafika.“

The author checked and ran all code and verified the numbers in this README against the notebook output.

## License

This work was produced for a university course (Napredna analiza podataka).

## Structure

```
data/
  Beograd/          # city GTFS feed (not stored in the repository)
  prigradske/       # suburban GTFS feed (not stored in the repository)
  granice/          # municipal boundaries (not stored in the repository)
  spojeno/          # merged feeds, generated (ignored by git)
data_clear/         # cleaned data for the analysis, generated (ignored by git)
notebooks/
  priprema_podataka_ociscen.ipynb   # data preparation
  grafici.ipynb                     # graphs and measures
result/             # HTML visualisations of the graphs
```

## How to run

1. Download the feeds and boundaries and unzip them into the folders described in Data.
2. Run `notebooks/priprema_podataka_ociscen.ipynb`. It creates `data/spojeno/` and `data_clear/`.
3. Run `notebooks/grafici.ipynb`. It reads `data_clear/` and builds the graph for each municipality, the measures, and the comparison. Set `sacuvaj=True` to save the interactive graphs to `result/`.

Required Python packages: `pandas`, `geopandas`, `networkx`, `numpy`, `matplotlib`, `plotly`.