# Population data terms

The calculator uses the *Global Rural-Urban Mapping Project, Version 1 (GRUMPv1): Population Count Grid* ([doi:10.7927/H4VT1Q1H](https://doi.org/10.7927/H4VT1Q1H)). These data are not part of this repository and are not covered by its code license ([Apache-2.0](LICENSE)). Each user downloads them directly from NASA Earthdata.

## Use constraints

The following text is quoted verbatim from the dataset's [NASA collection metadata](https://cmr.earthdata.nasa.gov/search/concepts/C3540929345-ESDIS.umm_json) (field `UseConstraints`, metadata last updated 2024-10-23):

> The Trustees of Columbia University in the City of New York, International Food Policy Research Institute (IPFRI), The World Bank, and Centro Internacional de Agricultura Tropical (CIAT) hold the copyright of this data set. Users are prohibited from any commercial, non-free resale, or redistribution without explicit written permission from CIESIN, IFPRI, The World Bank, and CIAT. Users should acknowledge CIESIN, IFPRI, The World Bank, and CIAT as the source used in the creation of any reports, publications, new data sets, derived products, or services resulting from the use of this data set. CIESIN, IFPRI, The World Bank, and CIAT also request reprints of any publications and notification of any redistributing efforts.

The same terms ship with the data. Each downloaded country archive (`<iso3>_grumpv1_pcount_00_bil_30.zip`) contains:

- `readme.txt`, whose "DATA RESTRICTIONS" section states: "These data are for noncommercial use only. No third party distribution of all, or parts, of the electronic files is authorized. The data used in the creation of this dataset were provided to CIESIN by the organizations identified in the source data."
- `GlobalRuralUrbanMappingProjectVersion1GRUMPv1PopulationCountGrid.html` and `.xml`, which repeat the use constraints above.

## Relation to NASA's general data policy

NASA's general terms, under which most NASA data is in the public domain or licensed as CC0, do not apply to this dataset. NASA's [Data Use Guidance](https://www.earthdata.nasa.gov/engage/open-data-services-software-policies/data-use-guidance) states:

> Non-NASA data available through the ESDIS project is subject to the license arrangements of the sponsoring organization.

> Unless the content is marked with a use restriction or license, data provided from a NASA-led mission are licensed as Creative Commons Zero (CC0).

GRUMPv1 was produced by CIESIN (Columbia University), IFPRI, The World Bank and CIAT, not by a NASA mission. It is also marked with the use restriction quoted above.

## How this repository handles the data

- The repository does not contain or redistribute any GRUMPv1 raster files.
- The Docker container downloads the archives with the user's own NASA Earthdata credentials and stores them locally.
- The API returns MU values calculated from the data. It does not serve raster files.

Anyone who redistributes the data, or uses it commercially, needs written permission from the rights holders listed above.

## Citation

Center for International Earth Science Information Network (CIESIN), Columbia University; International Food Policy Research Institute (IFPRI); The World Bank; and Centro Internacional de Agricultura Tropical (CIAT). 2011. *Global Rural-Urban Mapping Project, Version 1 (GRUMPv1): Population Count Grid*. Palisades, NY: NASA Socioeconomic Data and Applications Center (SEDAC). [doi:10.7927/H4VT1Q1H](https://doi.org/10.7927/H4VT1Q1H).

This file summarizes the published terms and is not legal advice. The rights holders' statement is authoritative.
