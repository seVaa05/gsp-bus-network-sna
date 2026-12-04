# GSP Belgrade bus network: SNA analysis

Social network analysis of the bus lines operated by GSP Belgrade in two or three municipalities. The goal is to identify which stops and road segments connect parts of the network, and which failures would break those connections.

## Data

GTFS dataset of GSP Belgrade, version 34, downloaded from [data.gov.rs](https://data.gov.rs/sr/datasets/gtfs/) on [date].

The GTFS files are not included in this repository because of their size. Download them manually and unzip them into the `data/` folder.

Municipal boundaries: [source and download date].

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

- **Graph per municipality:** nodes are stops, edges connect consecutive stops on the same line, and edge weight is travel time.
- **Structural holes:** `nx.constraint` and `nx.effective_size`.
- **Edge sensitivity:** edge betweenness centrality and bridges (`nx.bridges`).
- **Robustness test:** removal of the most important edges and stops, measuring the size of the largest connected component and the average shortest path length.
- **Comparison of municipalities:** density, number of bridges, share of stops with low constraint, and the result of the robustness test.

## Limitations

GTFS contains the planned timetable, not actual passenger numbers, delays, or stop capacity. The results apply to one weekday, and the conclusions are structural, not direct measurements of load.

## Use of generative AI

[Name the tool, its purpose, and representative prompts, in line with the course rules.]

## License

[Choose a license, or state that this work was produced for a university course.]
