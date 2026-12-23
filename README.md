# Stadestér
<img src = "https://i.postimg.cc/cJn6F4hc/stadester-japan-1900-2020.png" width = "1080">

<div align = "center">Figure 1. Uniform 1ha/ihb. visualisation of cities in Stadestér Base in East Asia, 1900 and 2025.</div>
<br>

<img src = "https://i.postimg.cc/3ND2B1zL/crd-coat-of-arms-logo.png" height = "64"/> <img src = "https://i.postimg.cc/HxNQXRvc/ctd-coat-of-arms-logo.png" height = "64"/>

---

[![Join our community!](https://img.shields.io/discord/548994743925997570?label=Discord&style=for-the-badge)](https://discord.gg/89kQY2KFQz) ![](https://img.shields.io/github/languages/code-size/Confoederatio/Eoscala-Velkscala?style=for-the-badge) 

[![](https://zenodo.org/badge/DOI/10.5281/zenodo.17172244.svg)](https://doi.org/10.5281/zenodo.17172244)

## Abstract.

> [!NOTE]
> **Stadestér** is part of the **Naissance World Model**, a digital model of human society from 10000BC to Now.
> - E-mail: [vf@confoederatio.org](mailto:vf@confoederatio.org)
> - Collation: [Github](https://github.com/ConfoederatioVF/Collation) | [Projects](https://projects.confoederatio.org/c/Collation)
> - Dataview: https://dataview.confoederatio.org/
> - <ins>Download:</ins>
>   - **Stadestér (Cities, part of Velkscala)** | [Github](https://github.com/ConfoederatioVF/Stadester) | [Projects (1.1)](https://projects.confoederatio.org/c/Stadester) | [Datavault](https://datavault.confoederatio.org/s/QcXSrmcA7qYSmR6)
>   - Velkscala (Demographics) | [Github](https://github.com/ConfoederatioVF/Velkscala) | [Datavault (1.0)](https://datavault.confoederatio.org/s/44Pfgt7ya8wE77b)
>     - Hollinger (Ecology) | [GitHub](https://github.com/ConfoederatioVF/Hollinger) | [Datavault (1.0)](https://datavault.confoederatio.org/s/L6qFywbosK3Fy5E)
>   - Eoscala (Economics) | [Github](https://github.com/ConfoederatioVF/Eoscala) | [Datavault (1.5)](https://datavault.confoederatio.org/s/2Kytdej7ABpw4rr)
>   - Atlas (Polities) | [Github](https://github.com/ConfoederatioVF/Atlas) | [Datavault (0.7)](https://datavault.confoederatio.org/s/rPntqXwCxzXg4Bk)

## Stadestér 1.0

See <https://doi.org/10.5281/zenodo.17180328> or [README_1.0.md](https://github.com/ConfoederatioVF/Stadester/blob/main/README_1.0.md) for more information on Stadestér 1.0 usage.

## Stadestér 1.1

### Base Files.

JSON data structures for base/extended files. Satellite data refers to the use of [GHS-POP](https://human-settlement.emergency.copernicus.eu/ghs_pop.php)/[GHS-UCDB](https://doi.org/10.1038/s41597-023-02691-1) modelling.

<details>
<summary><kbd>stadester_1.1_base.json</kbd> - Contains base Stadestér cities without satellite data.</summary>
  
`<city_name>-<country_name>`: Object

- `.name`: string
- `.other_names`: string\[\]
- `.population`: Object
  - `<year>`: number
- `.coords`: number\[lat, lng\]
- `.country`: string
- `.key`: string
- `.original_names`: string\[\]
- `.type`: string - The original source this city came from.

</details>
<details>
<summary><kbd>stadester_1.1_extended.json</kbd> - Contains Stadestér cities plus satellite data.</summary>
  
`stadester/ghsl-<city_name>-<country_name>`: Object

- `.name`: string
- `.population`: Object
  - `<year>`: number
- `.coords`: number\[lat, lng\]
- `.country`: string
- `.key`: string
- `.original_names`: string\[\]
- `.type`: string - The original source this city came from.
- Extra fields:
- `.area`: Object
  - `<year>`: number
- `.centre_density`: Object - Estimated density at city centre.
  - `<year>`: number
- `.density`: Object
  - `<year>`: number
- `.radial_buffers`: Object
  - `<year>`: number\[\] - In 5-arcmin gridcells, estimated dropoffs in ihb/gridcell, based off radial distance.
- `.rni`: Object - Rate of Natural Increase.
  - `<year>`: number
- `.region`: string - The Eoscala region the city belongs to.
- `.pixel_coords`: number\[\] - X, Y coords on a Cartesian plane, assuming 4320×2160 WGS84 Equirectangular.
- `.colour`: number\[\] - The R, G, B colour for the given region.

</details>

## Stadestér 2.0

Uses the same metadata scheme as `stadester_1.1_extended.json`, with the exception of an additive `.source` property. Sources are delimited by `;`, indicating numeric index lookups, i.e. `171;493`. Sources are placed in a unified `stadester_sources.json` file, with the following schema:

- `.sources`: Object
  - `<source_key>`: string
 
Due to the number of settlements, only discrete locations with more than 5k inhabitants are included in Velkscala's urban rasters.

---

### City Metadata.

Rich metadata can also be included for individual cities. Note that the use of `<state_id>` implies the `.state_id` field from [Atlas 1.0](https://datavault.confoederatio.org/s/rPntqXwCxzXg4Bk). City metadata is contained in `city_metadata.json` starting from Stadestér 1.1 forwards.

Metadata is meant to function as an injected layer, with Stadestér Objects being mapped onto `city_metadata.json` spatially, i.e. via nearest distance. It is formatted as an Object\[\] in JSON terms.

- `.name`: string
- `.coords`: number\[lng, lat\]
- `.historical_names`: Object\[\]:
  - `[n]`: Object:
    - `.date`: string - Formatted as `yyyy.mm.dd`, negative years represent BC.
    - `.name`: string - The historical name of the city at this date.
- `.capital`: Object
  - `<yyyy.mm.dd>`: number|null - Where the value is the same as `<state_id>` from Atlas 1.0. If the value is null, the city stops being a capital at that date.

### Extended Fields.

Angel, Clark, and Eoscala all use different regions. Note that `.region` is the same as Eoscala regions. These regions are defined as follows for statistical and modelling purposes:

`.angel_region`: east_asia, eu_and_japan, latin_america, lrdc, mena, sub_saharan_africa

`.clark_region`: anglo_settler, eu_and_east_asia, global_south, socialist_world

`.region`: central_asia, eastasia, eastern_europe_and_russia, europe, indian_subcontinent, latin_america, maghreb_egypt, middle_east, northern_america, oceania, southeast_asia, sub_saharan_africa.

### State-centred Metadata (Capital Cities):

Data structured around individual `<state_id>` values are available in the `/capital_cities/` folder and are structured as follows.

`acapital_states.json`: Object\[n\]:

- `.state_id`: number
- `.name`: string
- `.reason`: string - The reason why the polity is listed as an acapital state.

`chunk_<#>.txt`: 

```
# Format:
#   STATE: [ID] Name (start_date -> stop_date) [fill: #HEX]
#   STATUS: CAPITAL | ACAPITAL
#   TIMELINE: (for CAPITAL)
#     <y.m.d> start_date -> <y.m.d> stop_date: City Name [city_key]
#   REASON: (for ACAPITAL) Reason for acapital status
```

Example of individual entry:

```
STATE: [7573] Vijayanagara Empire (1336.1.1 -> 1647.1.1) [fill: #4E825E]
STATUS: CAPITAL
TIMELINE:
  1336.1.1 -> 1565.1.26: Hampi
  1565.1.26 -> 1592.1.1: Penukonda
  1592.1.1 -> 1646.1.1: Chandragiri
---
```

Because historical names are already encoded in `city_metadata.json` via nearest-coordinate name timelines, capital city chunks utilise consistent Stadestér keys, which reflect the names such cities had at their peak population.
