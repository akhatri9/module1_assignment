# module1_assignment

Anjali Khatri
INST414
7/24/2026

The complete Trase Brazil Soy Supply Chain dataset is not included due to GitHub file size limitations.

The full dataset can be downloaded from:

Datasource: https://trase.earth/open-data/datasets/supply-chains-brazil-soy

Lathuillière, M. J., Suavet, C., Biddle, H., Su, N., Prada Moro, Y., Carvalho, T., & Ribeiro, V. (2022). Brazil soy supply chain (2004-2022) (Version 2.6) [Data set]. Trase. https://doi.org/10.48650/DCE3-JJ97

Variables

| Column                                                          | Description                                                                                                                                                            | Units                 |
| --------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------- |
| **year**                                                        | Year of commodity trade.                                                                                                                                               | —                     |
| **biome**                                                       | Name of the biome according to the IBGE classification where the production municipality is located.                                                                   | —                     |
| **country_of_production**                                       | Name of the country where the commodity was produced.                                                                                                                  | —                     |
| **forest_500_soy**                                              | Forest 500 commodity score of the exporting company. The score ranks companies according to the strength of their sustainability commitments from 0 to 5.              | Score (0–5)           |
| **zero_deforestation_brazil_soy**                               | Indicates whether the exporting company has a zero-deforestation commitment (ZDC) in its supply chain, based on Global Canopy's annual assessment.                     | Boolean / Indicator   |
| **state**                                                       | State where the municipality of production is located.                                                                                                                 | —                     |
| **municipality_of_production**                                  | Name of the municipality where the commodity was produced.                                                                                                             | —                     |
| **logistics_hub**                                               | Municipality where soy was aggregated (farm or silo/storage facility).                                                                                                 | —                     |
| **port_of_export**                                              | Port through which the commodity was exported.                                                                                                                         | —                     |
| **exporter**                                                    | Company (including subsidiaries) responsible for exporting the commodity.                                                                                              | —                     |
| **exporter_group**                                              | Parent corporate group responsible for exporting the commodity.                                                                                                        | —                     |
| **importer**                                                    | Company (including subsidiaries) responsible for importing the commodity.                                                                                              | —                     |
| **importer_group**                                              | Parent corporate group responsible for importing the commodity.                                                                                                        | —                     |
| **country_of_first_import**                                     | Destination country for the commodity. For 2004–2018, this is the final destination country. From 2019 onward, it is the first importing country before any re-export. | —                     |
| **economic_bloc**                                               | Destination country aggregated into relevant economic blocs (e.g., European Union). If no bloc applies, the destination country name is used.                          | —                     |
| **soy_deforestation_5_year_total_exposure**                     | Soy area in the target year overlapping with deforestation from the previous five years. Exposure is allocated to supply chain actors based on the production unit.    | Hectares              |
| **co2_net_emissions_soy_deforestation_5_year_total_exposure**   | Net CO₂ emissions attributable to soy deforestation after accounting for carbon sequestration from the new soy plantation.                                             | Tonnes CO₂-equivalent |
| **co2_gross_emissions_soy_deforestation_5_year_total_exposure** | Gross CO₂ emissions attributable to soy deforestation, assuming complete release of carbon stored in native vegetation.                                                | Tonnes CO₂-equivalent |
| **volume**                                                      | Volume of the traded commodity. Processed soy products are converted into soybean-equivalent tonnes.                                                                   | Tonnes                |
| **fob**                                                         | Export value of the traded commodity based on Freight on Board (FOB) customs and trade data.                                                                           | U.S. Dollars          |
| **land_use**                                                    | Estimated land area used to produce the exported soy, based on production yields.                                                                                      | Hectares              |
| **state_trase_id**                                              | Unique identifier for the production state, formatted as `BR-` followed by the IBGE geocode.                                                                           | —                     |
| **municipality_of_production_trase_id**                         | Unique identifier for the production municipality, formatted as `BR-` followed by the IBGE geocode.                                                                    | —                     |
| **country_of_production_trase_id**                              | Official ISO 2 country code for the country of production.                                                                                                             | ISO 2 Code            |
| **country_of_first_import_trase_id**                            | Official ISO 2 country code for the first importing country.                                                                                                           | ISO 2 Code            |
