# Natural climate-regulating benefits of mountain systems: analysis code

This repository holds the code for:

> McDowell, G. & Berman, E. E. Natural climate-regulating benefits of mountain systems. *Cell Reports Sustainability* (in revision).

The code quantifies carbon stocks, forest carbon fluxes and irrecoverable carbon across the Yellowstone to Yukon (Y2Y) region of western North America, and compares mountain and non-mountain areas across Canada and the USA, by continent, and globally.

## What the code reproduces

Nearly all of the analysis runs in [Google Earth Engine](https://earthengine.google.com/) (GEE) through the Python API, from Jupyter notebooks. Two notebooks do local preprocessing on GeoTIFFs. One step, the hot spot analysis, was done in ArcGIS Pro (see below).

| Run order | Notebook | What it does | Figures and tables |
|---|---|---|---|
| 1 | `mask_carbon_stocks.ipynb` | Local. Clips the Canada soil organic carbon (SOC) layers to Y2Y and sums the OpenLandMap SOC depth intervals into 0–30 cm, 30–100 cm and 0–100 cm layers. | Inputs to Figure 2, Table 1 |
| 2 | `fix_scan_lines_artifact_soc_sothe_krigging.ipynb` | Local. Corrects two artifacts in the Canada SOC layers (scanline striping and a block of anomalous values) for the 0–1 m and 0–30 cm layers. | Figures S1–S3 |
| 3 | `calculate_carbon_stock.ipynb` | Builds the biomass carbon and SOC (0–1 m) layers and summarises them for Y2Y, the Canadian portion of Y2Y, ecosystems, biomes and protected areas. | Figure 2A–B, Table 1, Tables S1, S3 |
| 4 | `calculate_irrecoverable_carbon.ipynb` | Classifies ecosystems; builds manageable, vulnerable and irrecoverable carbon layers for biomass and for SOC under two scenarios (seismic lines, mining); derives priority zones; summarises hot spots. | Figure 1, Figure 2C, Figures S4–S6, Table 1, Tables S3–S6, S8, S9 |
| 5 | `calculate_tundra_permafrost_soc.ipynb` | Cross-tabulates SOC and irrecoverable SOC by tundra biome and permafrost class. | Table S10 |
| 6 | `calculate_carbon_sequestration.ipynb` | Forest carbon emissions, removals and net flux for 2001–2024, for Y2Y, Canada and the USA, Canada, and globally, inside and outside mountains (K1, K2, K3) and by continent. | Results, Figure 3, Tables S2, S7 |
| 7 | `calculate_forest_emissions_by_driver.ipynb` | Splits Y2Y gross forest emissions by year and by dominant driver of tree cover loss; approximates annual net flux. | Figure S7, Table S11 |
| 8 | `calculate_regional_global_carbon_stats_mountains.ipynb` | Carbon stocks, irrecoverable carbon and land area in mountain and non-mountain areas for four geographies and three mountain classifications; overlap of Global Biodiversity Hotspots with K1 mountains. | Figure 3, Table S2, Introduction |
| 9 | `calculate_global_carbon_stats_k1_continents.ipynb` | The same statistics for K1 mountains by IPCC WGII continental region. | Figure 3, Table S7 |

Dependencies between notebooks:

- Notebook 2 reads the clipped SOC layers written by notebook 1, and the ecosystem classification raster exported by notebook 4. Its outputs are the artifact-corrected SOC assets that notebooks 3 and 4 read.
- Notebook 5 reads assets exported by notebooks 3 and 4, and checks its totals against their CSV outputs.
- Notebook 7 checks its totals against the Y2Y output of notebook 6.
- Notebooks 6, 8 and 9 are independent of notebooks 1 to 5.

Table S4 (the parameters for vulnerable and irrecoverable carbon) has no output file; the values are set in the code of notebook 4.

### Hot spot analysis (ArcGIS Pro)

Notebook 4 exports the irrecoverable carbon priority zones (top 20% of density) at 1000 m resolution. Statistically significant hot spots (p < 0.05) were then calculated in ArcGIS Pro 3.5.3 with the Hot Spot Analysis (Getis-Ord Gi*) tool, using a fixed distance band of 5000 m. The resulting rasters were uploaded to GEE as `irrecoverable_bio_hotspots_1000m`, `irrecoverable_soc_sl_hotspots_1000m` and `irrecoverable_soc_m_hotspots_1000m`, and notebook 4 reads them back to calculate the hot spot statistics (Table S6). To rerun this step, export the priority zones, run the tool, and upload the results before running the hot spot cells.

## Running the code

1. Install Python 3.14 and the packages in `requirements.txt`:

   ```
   python -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   ```

2. Get access to Google Earth Engine and a Google Cloud project. Each notebook calls `ee.Initialize(project='mountain-climate-benefits')`; replace this with your own project ID.

3. Run the notebooks in the order above. Things to know:

   - Small results are returned to the notebook and written to `./outputs/`. Create this folder first.
   - Large results are batch exports to Google Drive. When a task finishes, download the CSV into `./outputs/drive/`, keeping the export name, then run the "Ingest Drive exports" cell in the same notebook to write the final CSV into `./outputs/`.
   - Calls that export rasters, either to local GeoTIFFs or as GEE assets, are commented out so that running a notebook top to bottom does not write large files or assets. Uncomment them to rebuild the layers. The asset exports point at `projects/mountain-climate-benefits/assets/outputs/`, which you cannot write to; change the `assetId` to a location in your own project, or use the published assets listed below.
   - Notebooks 1 and 2 expect local data under `./carbon_stock_data/`, `./irrecoverable_data/` and `./study_area/`, at the paths set in their first cells. You only need to run them to rebuild the SOC inputs from the source data; the results are already available as GEE assets.

## Earth Engine assets

All assets below are in `projects/mountain-climate-benefits/assets/`.

### Layers generated by this study (`outputs/`)

These layers, and the hot spot rasters listed under inputs, are released under CC BY-SA 4.0. The soil organic carbon layers build on OpenLandMap, which is share-alike.

| Asset | Contents |
|---|---|
| `biomass_c_t_ha` | Aboveground, belowground and total biomass carbon density (tC ha⁻¹) |
| `soc_0_1m_t_ha_scanline_fix` | SOC density, 0–1 m (tC ha⁻¹), after artifact correction |
| `manageable_biomass_t_ha`, `manageable_soc_t_ha` | Manageable biomass carbon and SOC density |
| `vulnerable_biomass_t_ha`, `vulnerable_soc_sl_t_ha`, `vulnerable_soc_m_t_ha` | Vulnerable carbon density; SOC under the seismic lines (`sl`) and mining (`m`) scenarios |
| `irrecoverable_biomass_t_ha`, `irrecoverable_soc_sl_t_ha`, `irrecoverable_soc_m_t_ha` | Irrecoverable carbon density |

### Input layers (`inputs/`)

| Asset | Contents | Source | Licence |
|---|---|---|---|
| `y2y` | Y2Y region boundary | Yellowstone to Yukon Conservation Initiative | Provided by Y2Y for reproducing this study |
| `y2y_biomes` | Biomes within Y2Y | Dinerstein et al. (2017) | CC BY 4.0 |
| `y2y_hebblewhite_prot_dissolved` | Protected areas within Y2Y | Hebblewhite et al. (2022) | Provided for reproducing this study |
| `us_can_simple` | Simplified Canada and USA boundary | Simplified from Large Scale International Boundaries 2017, US Department of State | Public domain |
| `land_polygons` | Global land polygons | OpenStreetMap land polygons (Topf, 2025) | ODbL 1.0, © OpenStreetMap contributors |
| `IPCC_WGII_continental_regions_no_antarc` | IPCC WGII continental regions, excluding Antarctica | IPCC | CC BY 4.0 |
| `k1_binary`, `k2_binary`, `k3_binary` | Mountain classifications | Kapos et al. (2000); Körner et al. (2011); Karagulle et al. (2017); Sayre (2023) | Public domain (USGS) |
| `McMaster_WWFCanada_soil_carbon1m_250m_kg-m2_version3_SCANLINE_ARTIFACT_FIX`, `McMaster_WWFCanada_soil_carbon30cm_250m_kg-m2_version3_SCANLINE_ARTIFACT_FIX` | Canada SOC, 0–1 m and 0–30 cm, after artifact correction (notebook 2) | Sothe et al. (2022) | CC0 (source data) |
| `McMaster_WWFCanada_soil_carbon1m_uncertainty_250m_kg-m2_version3` | Canada SOC uncertainty | Sothe et al. (2022) | CC0 |
| `soc_0_1m_kg_m2_olm`, `soc_0_30cm_kg_m2_olm`, `soc_30_100cm_kg_m2_olm` | OpenLandMap SOC, Y2Y extent, summed by depth (notebook 1) | Hengl & Wheeler (2018) | CC BY-SA 4.0 |
| `soc_0_10cm_kg_m2_olm_global`, `soc_10_30cm_kg_m2_olm_global`, `soc_30_60cm_kg_m2_olm_global`, `soc_60_100cm_kg_m2_olm_global` | OpenLandMap SOC, global, by depth interval | Hengl & Wheeler (2018) | CC BY-SA 4.0 |
| `Root_shoot_ratio_Map_Merged` | Root-to-shoot ratio | Ma et al. (2021); Mo et al. (2024) | CC BY 4.0 |
| `Irrecoverable_Carbon_Uncertainty_20210329`, `Irrecoverable_Carbon_Biomass_Uncertainty_20210329`, `Irrecoverable_Carbon_Soil_Uncertainty_20210329` | Irrecoverable carbon uncertainty | Noon et al. (2022) | CC BY-NC 4.0 |
| `irrecoverable_bio_hotspots_1000m`, `irrecoverable_soc_sl_hotspots_1000m`, `irrecoverable_soc_m_hotspots_1000m` | Hot spots from ArcGIS Pro | This study | CC BY-SA 4.0 |
| `UiO_PEX_PERPROB_5_0_20181128_2000_2016_NH` | Northern Hemisphere permafrost probability | Obu et al. (2019) | CC BY 3.0 |
| `glob_bio_hotspots` | Global Biodiversity Hotspots v2016.1 | Hoffman et al. (2016) | CC BY-SA 4.0 |

Input layers are re-shared unchanged from their providers, apart from clipping, summing by depth or the artifact correction noted in the table. Each remains under its provider's licence; cite the original source when using one. The Noon et al. layers are for non-commercial use only.

### Public datasets read directly

| GEE path | Contents | Source |
|---|---|---|
| `projects/sat-io/open-datasets/ESA/ESA_CCI_AGB` | Aboveground biomass, 2022 | Santoro & Cartus (2025) |
| `projects/sat-io/open-datasets/ESA/C3S-LC-L4-LCCS` | Global land cover, 2022 | Copernicus Climate Change Service (2019) |
| `projects/sat-io/open-datasets/GLOBAL-PEATLAND-DATABASE` | Global Peatland Map 2.0 | Greifswald Mire Centre (2022) |
| `projects/sat-io/open-datasets/irrecoverable_carbon/*` | Irrecoverable carbon, 2018 | Noon et al. (2022) |
| `USGS/NLCD_RELEASES/2020_REL/NALCMS` | 2020 Land Cover of North America | CEC (2024) |
| `projects/forma-250/assets/gfw_forest_carbon_*` (v1.4.2, 2001–2024) | Forest carbon gross emissions, gross removals and net flux | Harris et al. (2021) |
| `UMD/hansen/global_forest_change_2024_v1_12` | Tree cover and year of loss | Hansen et al. (2013) |
| `projects/wri-datalab/hansen_pixel_area` | Pixel area for the forest change grid | Global Forest Watch |
| `projects/landandcarbon/assets/wri_gdm_drivers_forest_loss_1km/v1_2_2001_2024` | Dominant driver of tree cover loss | Sims et al. (2025) |
| `USDOS/LSIB/2017` | Country boundaries | US Department of State |

Datasets under `projects/sat-io/open-datasets/` are provided through the awesome-gee-community-catalog (Roy et al., 2025).

## Data sources

- Commission for Environmental Cooperation (CEC) (2024). 2020 Land Cover of North America at 30 meters. Ed. 2.0. http://www.cec.org/north-american-environmental-atlas/land-cover-30m-2020/
- Copernicus Climate Change Service (2019). Land cover classification gridded maps from 1992 to present derived from satellite observations. ECMWF. https://doi.org/10.24381/CDS.006F2C9A
- Dinerstein, E., Olson, D., Joshi, A., et al. (2017). An ecoregion-based approach to protecting half the terrestrial realm. BioScience 67, 534–545. https://doi.org/10.1093/biosci/bix014
- Getis, A., and Ord, J.K. (1992). The analysis of spatial association by use of distance statistics. Geogr. Anal. 24, 189–206. https://doi.org/10.1111/j.1538-4632.1992.tb00261.x
- Greifswald Mire Centre (2022). Global Peatland Map 2.0. Underlying dataset of the UNEP Global Peatland Assessment.
- Hansen, M.C., Potapov, P.V., Moore, R., et al. (2013). High-resolution global maps of 21st-century forest cover change. Science 342, 850–853. https://doi.org/10.1126/science.1244693
- Harris, N.L., Gibbs, D.A., Baccini, A., et al. (2021). Global maps of twenty-first century forest carbon fluxes. Nat. Clim. Change 11, 234–240. https://doi.org/10.1038/s41558-020-00976-6
- Hebblewhite, M., Hilty, J.A., Williams, S., et al. (2022). Can a large-landscape conservation vision contribute to achieving biodiversity targets? Conserv. Sci. Pract. 4, e588. https://doi.org/10.1111/csp2.588
- Hengl, T., and Wheeler, I. (2018). Soil organic carbon stock in kg/m2 for 5 standard depth intervals at 250 m resolution. v0.2. Zenodo. https://doi.org/10.5281/ZENODO.2536040
- Hoffman, M., Koenig, K., Bunting, G., Costanza, J., and Williams, K.J. (2016). Biodiversity Hotspots (version 2016.1). Zenodo. https://doi.org/10.5281/zenodo.3261807
- Kapos, V., Rhind, J., Edwards, M., Price, M.F., and Ravilious, C. (2000). Developing a map of the world's mountain forests. In Forests in sustainable mountain development (CABI Publishing), pp. 4–19. https://doi.org/10.1079/9780851994468.0004
- Karagulle, D., Frye, C., Sayre, R., et al. (2017). Modeling global Hammond landform regions from 250-m elevation data. Trans. GIS 21, 1040–1060. https://doi.org/10.1111/tgis.12265
- Körner, C., Paulsen, J., and Spehn, E.M. (2011). A definition of mountains and their bioclimatic belts for global comparisons of biodiversity data. Alp. Bot. 121, 73–78. https://doi.org/10.1007/s00035-011-0094-4
- Ma, H., Mo, L., Crowther, T.W., et al. (2021). The global distribution and environmental drivers of aboveground versus belowground plant biomass. Nat. Ecol. Evol. 5, 1110–1122. https://doi.org/10.1038/s41559-021-01485-1
- Mo, L., Zohner, C.M., and Crowther, T.W. (2024). Integrated global assessment of the natural forest carbon potential. Zenodo. https://doi.org/10.5281/ZENODO.10550045
- Noon, M.L., Goldstein, A., Ledezma, J.C., et al. (2022). Mapping the irrecoverable carbon in Earth's ecosystems. Nat. Sustain. 5, 37–46. https://doi.org/10.1038/s41893-021-00803-6
- Obu, J., Westermann, S., Bartsch, A., et al. (2019). Northern Hemisphere permafrost map based on TTOP modelling for 2000–2016 at 1 km2 scale. Earth-Sci. Rev. 193, 299–316. https://doi.org/10.1016/j.earscirev.2019.04.023
- Roy, S., Sturm, J., Swetnam, T., and Saah, A. (2025). samapriya/awesome-gee-community-datasets: 3.4.0. Zenodo. https://doi.org/10.5281/ZENODO.15190103
- Santoro, M., and Cartus, O. (2025). ESA Biomass Climate Change Initiative (Biomass_cci): Global datasets of forest above-ground biomass, v6.0. https://doi.org/10.5285/95913ffb6467447ca72c4e9d8cf30501
- Sayre, R. (2023). Global Mountains K3. U.S. Geological Survey data release. https://doi.org/10.5066/P9O035QJ
- Sims, M., Stanimirova, R., Raichuk, A., et al. (2025). Global drivers of forest loss at 1 km resolution. Preprint. https://doi.org/10.31223/X5HQ6K
- Sothe, C., Gonsamo, A., Arabian, J., Kurz, W.A., Finkelstein, S.A., and Snider, J. (2022). Large soil carbon storage in terrestrial ecosystems of Canada. Glob. Biogeochem. Cycles 36, e2021GB007213. https://doi.org/10.1029/2021GB007213
- Topf, J. (2025). Land Polygons. Derived from OpenStreetMap. https://osmdata.openstreetmap.de/data/land-polygons.html

The forest carbon flux notebook (notebook 6) is adapted from the Global Forest Watch "Forest Carbon Emissions, Removals, and Net Flux Zonal Statistics" Earth Engine script by Melissa Rose (World Resources Institute).

## How to cite

Please cite the article:

> McDowell, G. & Berman, E. E. Natural climate-regulating benefits of mountain systems. *Cell Reports Sustainability* (in revision).

and the archived version of this code on Zenodo: https://doi.org/10.5281/zenodo.25532254 (this DOI always resolves to the latest version).

The carbon stock, manageable, vulnerable and irrecoverable carbon, hot spot and ecosystem classification layers generated in the study are archived on Zenodo as GeoTIFFs: https://doi.org/10.5281/zenodo.25532863

Citation metadata is in `CITATION.cff`.

## License

The code in this repository is released under the MIT License (see `LICENSE`). The layers generated by this study are released under CC BY-SA 4.0. The input datasets remain under the licences of their providers, listed in the asset tables above.

## Contact

- Code, data layers and Earth Engine assets: Ethan E. Berman (ethan@earthlineanalytics.com), or open an issue in this repository.
- The study and manuscript: Graham McDowell (graham@y2y.net), lead contact.
