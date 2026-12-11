# LSD_MCDA_SK

A multi-criteria analysis to map the risk of introduction and spread of lumpy skin disease (LSD) in South Korea, work done by ENVT (National Veterinary School of Toulouse, France) to inform the APQA (Animal and Plant Quarantine Agency, South Korea) on the planning of surveillance and control strategies.

Repository containing the data and code associated with the manuscript *"A multi-route risk assessment of lumpy skin disease virus introduction into South Korea"*
Timmerman Lou, Woo-Hyun Kim, Vergne Timothée, Delecroix Clara
The manuscript focuses on the introduction and does not include the between-district spread risk assessment, included in this repository. 

## Scripts

The main analysis is in `scripts/Code final.qmd` (R / Quarto). It follows these steps:

* Import the raw data
* Standardization of the data for each pathway
* Weighting of the criteria (expert elicitation)
* Raw risk maps, then final risk maps, for the introduction and spread pathways

The Tropolink analysis is in `scripts/Tropolink.qmd`. It includes the backward analysis, the forward analysis and the processing of the results.

The folder `scripts_example_tropolink/` contains a simplified example of how to use Tropolink. The data related to this script are in `data/examples_tropolink/`.

## Data

All the data are in the `data/` folder.

### Introduction risk data

* `raw_cow_import/`: raw data on cattle imports (shapefile)
* `raw_horse_import/`: raw data on horse imports (shapefile)
* `tropolink_china_raw/`, `tropolink_japan_raw/`, `tropolink_NK_raw/`: raw Tropolink outputs for China, Japan and North Korea (shapefiles)

### Spread risk data

* `matrix_raw_transport_cows/`: raw flow matrix (gravity model) of cattle movements between farms
* `matrix_raw_transport_horses/`: raw flow matrix (gravity model) of horse movements between farms
* `matrix_markets_raw/`: raw flow matrix (gravity model) of movements between markets
* `wind_short_dist/`: short-distance spread of vectors between districts
* `transport_cows_slaughter/`: cattle transport to slaughterhouses
* `transport_horses_slaughter/`: horse transport to slaughterhouses

## District susceptibility

* `raw_density_cows/`: cattle density by district (shapefile)

### Introduction risk results

* `final_df/`: results of the introduction risk analysis. Each row is a district and each column is either an introduction pathway or a raw scenario (the raw scenarios combine all the pathways and are used to produce the raw risk maps). The values are the normalized relative risk of each district.

### Expert elicitation

* `expert_elicitation/`: results of the expert elicitation, with the weight given by each expert to each introduction and spread pathway.

## Final maps

The data are processed in R, but the final maps are visualized with QGIS.
