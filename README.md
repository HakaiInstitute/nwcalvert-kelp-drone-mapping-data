<div align='center'>
    <a href='https://tula.org'><img height='75px' src=docs/logos/tula-logo.png /></a>
    &nbsp;&nbsp;&nbsp;&nbsp;
    <a href='https://hakai.org'><img height='75px' src=docs/logos/hakai-logo.png /></a>
</div>

# Time series of surface kelp canopy area derived from remotely piloted aerial systems (RPAS, or drone) surveys, northwest Calvert Island, British Columbia

https://doi.org/10.21966/xhzt-2v65

This data package contains a time series of surface canopy area of giant kelp, _Macrocystis pyrifera_, and bull kelp, _Nereocystis luetkeana_, derived from remotely piloted aerial system (RPAS, or drone) surveys of the outer coast of northwest Calvert Island, Central Coast, British Columbia, Canada. Surveys cover the coast from 7th Beach north to Choked Passage, including West Beach, North Beach and Crabapple Point. They were flown each summer from 2015 to 2019 and from 2021 to 2026; no drone survey of this area was flown in 2020. The kelp canopy is the portion of fronds, stipes and blades floating on the water surface. These data are collected by the Hakai Institute Habitat Mapping Program, which documents long-term trends in kelp forest dynamics and their drivers at local, regional and coast-wide scales in British Columbia.

The area surveyed differed between years, so each orthomosaic outline is included. Canopy area should be compared between years only within the area imaged in both years.

This data package is freely available to everyone, following the principles of equitable access and benefit sharing. However, we expect all data users to give attribution to the data providers (read our data license) and the use of these data should happen in the light of fair use, i.e.: 1) respect the data providers, and provide helpful feedback on data quality, and 2) communicate and/or collaborate with the providers if you are considering using this dataset for manuscripts or other forms of reporting.

```
Reshitnyk, L., Guyn, A., & Holmes, K. (2026). Time series of surface kelp canopy area derived from remotely piloted aerial systems (RPAS, or drone) surveys, northwest Calvert Island, British Columbia (v1.0). Hakai Institute. https://doi.org/10.21966/xhzt-2v65
```

![Location map](docs/NWCalvert_location_map.png)

*Kelp canopy mapped in any of the 18 surveys (2015–2026), northwest Calvert Island: giant kelp in red, bull kelp in yellow. Where the two species were mapped at the same place in different surveys, giant kelp is drawn on top. The dashed line is the general survey area (the combined area imaged by the 21 orthomosaics, smoothed for display). Coastline: Hakai Institute BC land layer (BC_Land_Hakai). The inset shows the location on the Central Coast. NAD83 / UTM zone 9N.*

## Method

Drone surveys are flown in July or August at low tide and collect RGB (red-green-blue) imagery. NW Calvert is typically flown at 200 m altitude under a Special Flight Operations Certificate (SFOC) from Transport Canada. Imagery is processed into orthomosaics in Agisoft Metashape. The kelp delineation method changed over the series: VARI pixel classification with expert species assignment from 2015 to 2019, then the Hakai machine learning tool Habitat-Mapper (formerly Kelp-O-Matic) from 2021 onwards. The method and tool version for each survey are recorded in the `delin_meth` attribute. Areal data are classified to species level, and all outputs were reviewed by a trained analyst. Both layers are in NAD83 / BC Albers (EPSG:3005).

## Reports

The metadata report for this dataset is in [docs](docs/).

## Resources

This data package includes a geodatabase, `NWCalvert_Kelp_Drone_20261217.gdb.zip`, which contains:

- Polygon vector features of canopy kelp (`NWCalvert_DroneKelpPolygons_2015_2026`, 211,117 polygons from 18 surveys)
- Polygon vector features of the valid-data outline of each source orthomosaic (`NWCalvert_DroneImageBounds_2015_2026`, 21 outlines)

The `docs` folder contains:

- A metadata report (.pdf) which describes the surveys, imagery collection, orthomosaic production and kelp delineation.
- Data dictionaries (.csv) for the two layers.
- The location map shown above.

## Related datasets

- Kelp canopy from the 2020 ACO fixed-wing aerial survey, which covers the year with no drone survey: https://doi.org/10.21966/kqzp-f639
- Drone kelp canopy at the Central Coast long-term monitoring sites: https://doi.org/10.21966/9cbv-ra30 ([kelp-drone-mapping-data](https://github.com/HakaiInstitute/kelp-drone-mapping-data))

## How to contribute

To contribute to the code or contents, please fork this repository, make your suggested modifications and generate a pull request (PR). For any issues related to the code or contents, please create an issue in this repository. A good issue sufficiently outlines the problem, and where possible suggests a solution. Please give the owners of this repository ample time to review issues or suggestions. Finally, for general inquires related to the data, please contact the data provider as listed in the referenced metadata record in the Hakai Catalogue.

*This repository follows the [Hakai dataset repository template](https://github.com/HakaiInstitute/hakai-dataset-repository-template)*
