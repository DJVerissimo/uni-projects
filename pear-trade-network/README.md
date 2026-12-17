# Global Pear Trade Network Analysis

This master's coursework project explores international exports of fresh pears as a directed, weighted network. Exporters and importers are represented as nodes; directed edges represent reported trade flows, weighted by quantity in kilograms.

## Project files

- [Final report](ORRS%20Vers%C3%A3o%20Final%202-1.pdf) — the submitted report, written in Portuguese.
- [Analysis notebook](perastrabalho.ipynb) — Python code, saved outputs and visualisations.

## Data and methods

The report describes 2024 trade records for fresh pears (commodity code 080830) from [UN Comtrade](https://comtradeplus.un.org/). The notebook uses pandas for preparation, NetworkX to build and analyse the graph, and Matplotlib and Basemap for a geographic visualisation. It examines in-degree, out-degree, weighted strength and individual edge weights.

The submitted report describes a network of 187 nodes and 787 directed edges. These are findings of the submitted analysis, not independently verified official trade totals.

## Reproducibility and limitations

The input trade file `Peras2024.csv` and coordinate file `in-nodes-All.csv` are not included. The notebook refers to local file paths, so the data and paths must be supplied before rerunning it. Consult the source provider's terms before redistributing data.

The report describes retaining quantities of at least 1,500 kg, whereas the notebook filters for quantities strictly greater than 1,500 kg. The notebook also calls `drop_duplicates()` without assigning its result, so duplicates may remain. The aggregation and source records should be reviewed before using the reported trade volumes as verified totals. The network reflects the selected reporting data and threshold, not necessarily every international trade flow.

## Author

David João Ferreira Veríssimo.
