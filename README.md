# GSP Belgrade bus network: SNA analysis

Social network analysis of the bus lines operated by GSP Belgrade in two or three municipalities. The goal is to identify which stops and road segments connect parts of the network, and which failures would break those connections.

## Data

The analysis uses two GTFS feeds of GSP Belgrade (agency `BGPREVOZ`), both downloaded from [data.gov.rs](https://data.gov.rs/sr/datasets/gtfs/), and one dataset of municipal boundaries:

- **City feed**, version 34 (`feed_version` in `feed_info.txt`), downloaded on 04.12.2026, with about 3,300 stops. Used for Savski venac and Voždovac.
- **Suburban feed**, version 9, downloaded on 04.12.2026. Used for Obrenovac, which is served mainly by suburban lines and has 10 stops in the city feed but 641 in the suburban feed.
- **Municipal boundaries:** RGZ (Republički geodetski zavod), via [geosrbija.rs](https://download.geosrbija.rs/download/download), downloaded on 04.12.2026. The GeoPackage (`opstine_gpkg.gpkg`, EPSG:32634) contains 197 municipalities, including the 17 municipalities of the City of Belgrade. The same data is also available as CSV (`opstine_csv.csv`).

The two feeds are different versions with different validity periods. They were prepared separately, and only afterwards were they merged into one set and cleaned, as described below. This is a deliberate choice, and its consequences are described in Limitations.

The GTFS files and the boundary files are not included in this repository because of their size. Download them manually and unzip each one into its folder in `data/`: the city feed into `data/Beograd/`, the suburban feed into `data/prigradske/`, and the boundaries into `data/granice/`.

### Merging and cleaning

Each GTFS file is concatenated from both feeds. A `zone` column (`beograd` or `predgradje`) records which feed each row comes from. Duplicates are then removed by key:

| File | Key | Rows before | Rows after |
|---|---|---|---|
| `stops.txt` | `stop_id` | 5,902 | 5,521 |
| `routes.txt` | `route_id` | 533 | 533 |
| `trips.txt` | `trip_id` | 81,509 | 81,509 |
| `calendar.txt` | `service_id` | 6 | 3 |
| `stop_times.txt` | `trip_id`, `stop_sequence` | 2,086,597 | 2,086,597 |
| `feed_info.txt` | full row | 2 | 2 |

Before merging, the overlap of `trip_id` between the feeds was checked and is zero. A total of 381 stops appear in both feeds with the same `stop_id`, `stop_code`, name and coordinates, so each of them is kept once.

### Assigning stops to municipalities

Each stop is assigned to a municipality with a point-in-polygon test (`geopandas.sjoin`, `predicate='intersects'`). Stop coordinates (WGS 84) are transformed to EPSG:32634 before the test. A stop on a municipal border matches both municipalities, and it is kept once, with the first match.

The municipalities are identified by their official registration numbers (`opstina_maticni_broj`): Voždovac 70106, Savski venac 70220 and Obrenovac 70190. In total 1,280 stops are assigned to them: Obrenovac 641, Voždovac 477 and Savski venac 162.

### Weekday service and trip selection

The analysis uses the weekday service (`service_id = RD`, Monday to Friday, defined in `calendar.txt`). The other services in the data (`N` and `S`) are excluded.

A trip is kept if at least one of its stops is one of the 1,280 stops assigned to the three municipalities. The whole trip is kept, including its stops outside them, so a line that enters the three municipalities keeps its full route. Routes, calendar entries and stops are kept only if the remaining trips use them.

Result, saved in `data/prepared/`:

| File | Rows |
|---|---|
| `stops.txt` | 3,413 |
| `routes.txt` | 243 |
| `trips.txt` | 21,255 |
| `stop_times.txt` | 562,474 |
| `calendar.txt` | 1 |

No rows are orphaned: every `stop_id` in `stop_times` exists in `stops`, every `trip_id` in `stop_times` exists in `trips`, and every `route_id` in `trips` exists in `routes`.

The municipality of each stop is kept in `data/prepared/prepared.csv` (1,280 rows, column `opstina_ime`). `stops.txt` in the same folder has no municipality column.

## Files used

| File | Used for |
|---|---|
| `data/prepared/stops.txt` | Nodes: stop ID, name and coordinates |
| `data/prepared/routes.txt` | Bus lines: route ID and short name |
| `data/prepared/trips.txt` | Links each trip to its line, service and direction |
| `data/prepared/calendar.txt` | Selects the weekday service (`RD`) |
| `data/prepared/stop_times.txt` | Edges between consecutive stops and their travel times |
| `data/prepared/prepared.csv` | Municipality of each stop |
| `opstine_gpkg.gpkg` | Municipality polygons, used to assign each stop to its municipality |

## Structure

```
data/
  Beograd/       # city GTFS feed (not stored in the repository)
  prigradske/    # suburban GTFS feed (not stored in the repository)
  granice/       # municipal boundaries (not stored in the repository)
  spojeno/       # both feeds merged (generated, not stored in the repository)
  prepared/      # final data for the analysis (generated, not stored in the repository)
notebooks/     # priprema_podataka.ipynb: data preparation; analysis notebook
src/           # helper functions for loading data and building the graph
results/       # tables and charts
```

## Methods

- **Graph per municipality:** nodes are stops, edges connect consecutive stops on the same line, and edge weight is the scheduled travel time between those stops, derived from `arrival_time` and `departure_time` in `stop_times.txt`.
- **Structural holes:** `nx.constraint` and `nx.effective_size`.
- **Edge sensitivity:** edge betweenness centrality and bridges (`nx.bridges`).
- **Robustness test:** removal of the most important edges and stops, measuring the size of the largest connected component and the average shortest path length.
- **Comparison of municipalities:** density, number of bridges, share of stops with low constraint, and the result of the robustness test.

## Limitations

GTFS contains the planned timetable, not actual passenger numbers, delays, or stop capacity. The results apply to one weekday (service `RD`), and the conclusions are structural, not direct measurements of load.

The two feeds are different timetable versions: the city feed is version 34 (valid from 27.10.2026) and the suburban feed is version 9 (valid from 13.05.2026). They are merged into one network on purpose, so the network combines two timetable periods. The results describe the network as a whole, and the three municipalities cannot be compared directly in terms of timing.

Because whole trips are kept, the measures for a municipality include some stops outside it.

## Use of generative AI

Three generative AI tools were used. Each use is listed with its purpose and representative prompts. Prompts are quoted in Serbian, as they were written.

**ChatGPT: writing prompts for Claude

- **Purpose:** drafting the prompts that were given to Claude for the coding tasks, so that each request states its inputs, steps and constraints clearly.

**Google Gemini: finding data sources**

- **Purpose:** finding and comparing sources for municipal boundaries, and navigating the RGZ download portal (geosrbija.rs) to choose the right layer and format.
- **Representative prompts:**
  - „Треба ми поуздан извор за граница градских општина Београда у формату који могу да користим за геопросторну анализу“ (a request for a reliable source of municipal boundaries, with a list of questions on official and open sources, formats, CRS, licence and coverage).
  - „kako mogu da pretrazim“ (how to search the portal).


** NAPOMENA, CLAUDE-U SU POSLATI PODACI VEZANI ZA GRANICE **

**Claude (Anthropic): coding, checking and writing**

  - „Imam GTFS podatke u dva foldera: data/Beograd i data/prigradske. Oba foldera
    sadrže iste fajlove: calendar.txt, feed_info.txt, routes.txt, stop_times.txt,
    stops.txt i trips.txt. Folder data je u korenu projekta, a rad je u notebook-u
    koji se nalazi u notebooks/ folderu (Path.cwd() pokazuje na notebooks/).
    
    Primer koji već znam: stops.txt iz Beograd ima 3304 reda, a prigradske 2598.
    Zajedničkih je 381 stanica (isti stop_id, stop_code, ime i koordinate), a ostale
    su različite. Očekujem da spojeni stops.txt ima 5521 red.
    
    Napiši Python kod (pandas, pathlib) koji:
        - Za svaki fajl iz rečnika kljucevi učita fajl iz oba foldera, spoji ih u jedan
           DataFrame i sačuva u data/spojeno/ pod istim imenom.
        - Ukloni duplikate po ključu iz rečnika. Za stop_times.txt ključ je
           trip_id + stop_sequence. Za feed_info.txt, koji nema prirodni ključ, ukloni
           samo potpuno identične redove.
        - Pre brisanja duplikata ispiše broj redova pre i posle, u formatu
           "naziv: pre -> posle".
        - Pre spajanja proveri da li se trip_id ili route_id preklapaju između foldera
           i ispiše broj preklapanja. Ako ima preklapanja, ne briše ništa automatski, nego
           samo prijavi koliko ih ima.
    
    Ograničenja:
      Ne koristi apsolutne putanje, osim ako ih ja ne zadam. Koristi Path.cwd().parent / 'data'.
      Kreiraj izlazni folder ako ne postoji.
      Ne menjaj originalne fajlove u data/Beograd i data/prigradske.
      Nemoj dodavati kolone ni brisati redove izvan opisanog brisanja duplikata.
      Čišćenje "viška" radim u posebnom koraku.
      Kod treba da se pokreće u jednoj ćeliji Jupyter notebook-a i da bude
      čitljiv, sa kratkim komentarima na srpskom.
    
    Na kraju mi reci koje su pretpostavke napravljene i šta bih trebalo da proverim
    pre nego što pokrenem kod.“

  - „pre nego sto nastavimo, hocu da u ovoj for petlji izmenis kod tako da dodas jos jednu kolonu, a to je zone, koji govori da li je rec o beogradu ili predgradju“

  - „Imam GTFS stanice u DataFrame-u `stops` (5521 red, kolone uključujući stop_id,
    stop_name, stop_lat, stop_lon, zone_id i zone). Koordinate su u WGS 84 (EPSG:4326),
    u kolonama stop_lat (širina) i stop_lon (dužina).
    Imam i GeoPackage fajl sa granicama svih opština Srbije, kopiran u folder data
    pod imenom opstine.gpkg. Sloj se zove sql_statement, a koordinatni sistem je
    WGS 84 / UTM zone 34N (EPSG:32634). Važna kolona je opstina_maticni_broj, a
    ime opštine je u opstina_ime.“
  
  - „Napiši Python kod (geopandas, pandas) koji:
    - Učita sloj sql_statement iz opstine.gpkg.
    - Zadrži samo tri opštine po opstina_maticni_broj: 70106 (Vožđovac),
       70220 (Savski venac) i 70190 (Obrenovac). Zadrži kolone opstina_ime i geometry.
    - Pretvori stanice u GeoDataFrame: napravi tačke od stop_lon i stop_lat
       u EPSG:4326, pa ih transformiši u CRS opština (EPSG:32634).
    - Uradi prostorno spajanje (sjoin) sa predicate='intersects', tako da ostanu
       i stanice koje su tačno na granici.
    - Ukloni kolone koje su dodate spajanjem (index_right, geometry) i ukloni
       duplikate po stop_id, ako neka stanica upada u dve opštine.
    - Ispiše ukupan broj zadržanih stanica i broj po opštini (value_counts po opstina_ime).
    - Vrati rezultat u promenljivoj stops_filter.
    
    Ograničenja:
    - Ne menjaj originalni DataFrame `stops`.
    - Ne koristi apsolutne putanje. Putanja do foldera data je već definisana kao
      `data`, i ne treba je ponovo računati.
    - Ne briši stanice iz ostalih opština ako ih nisam tražio. Ovaj korak
      samo filtrira stanice, a čišćenje stop_times, trips, routes i calendar
      radimo u posebnom koraku.
    - Kod treba da radi u jednoj ćeliji Jupyter notebook-a, sa kratkim komentarima na srpskom.
    
    Na kraju navedi pretpostavke koje si napravio (na primer, da stanica na
    granici treba da ostane) i šta bih trebalo da proverim pre nego što pokrenem kod,
    uključujući da li je geopandas instaliran.“
## License

This work was produced for a university course (Napredna analiza podataka).
