# Market and Product Learning Plan

## 1. Purpose

GeoPapi must learn from existing platforms before detailed UX implementation. The goal is not to copy websites, but to understand how strong products solve scientific data discovery, map interaction, metadata and uncertainty, research search, customer education, service enquiries and provider trust.

Two connected tracks should inform one another:
1. **Platform benchmarking:** inspect how existing products work.
2. **Nigeria-first research/data discovery:** identify papers, agency datasets, theses and technical reports that can supply GeoPapi's evidence base.

## 2. Priority benchmark platforms

### Scientific groundwater and water data
| Platform | Why study it | Questions |
|---|---|---|
| [USGS Water Data for the Nation](https://waterdata.usgs.gov/) | Scientific water-data discovery | Stations, observations, time series, units, methods, metadata, APIs and downloads |
| [IGRAC](https://www.un-igrac.org/) and [GGIS](https://ggis.un-igrac.org/) | Global groundwater knowledge | Layers, monitoring information, reports, access conditions and uneven coverage |
| [BGS GeoIndex](https://mapapps2.bgs.ac.uk/geoindex/home.html) | Geological data discovery | Layer controls, search, feature inspection, metadata and downloads |
| [Africa Groundwater Atlas](https://earthwise.bgs.ac.uk/index.php/Africa_Groundwater_Atlas) | African hydrogeological context | Country summaries, aquifer descriptions, maps, citations and limitations |

### Nigerian agencies
| Institution | Why study/contact it | Questions |
|---|---|---|
| [NGSA](https://ngsa.gov.ng/) | National geology and geoscience records | GeoData Centre, map scales, digital data, reports, formats, fees and reuse rights |
| [NIHSA](https://nihsa.gov.ng/) | Hydrological and groundwater data mandate | Monitoring stations, levels, quality records, access and time coverage |
| [Federal Ministry of Water Resources and Sanitation](https://waterresources.gov.ng/) | National water-sector context | Programmes, responsibilities, public reports and data custodians |

### Geospatial and mapping
| Platform | Why study it |
|---|---|
| [OpenStreetMap](https://www.openstreetmap.org/) | Community geographic data, attribution and tile/service distinctions |
| [OpenTopography](https://opentopography.org/) | Elevation data discovery and download/API workflows |
| [Copernicus Data Space](https://dataspace.copernicus.eu/) | Earth-observation catalogue, previews, filters and downloads |
| [Google Earth Engine](https://earthengine.google.com/) | Geospatial datasets and reproducible analysis examples |
| [Esri Living Atlas](https://livingatlas.arcgis.com/) | Curated layer catalogue, descriptions, previews and provenance |
| [MapLibre GL JS](https://maplibre.org/maplibre-gl-js/docs/) | Web map rendering and interaction patterns |

### Commercial services
Identify real Nigerian and international providers of geophysical surveys, drilling, pump services, rehabilitation and water testing. Select and verify actual providers during research; do not assume search rank proves competence.

Inspect service explanations, quote forms, qualifications, project evidence, warranties, failure disclaimers, response process, geographic coverage and customer reviews.

## 3. Benchmarking method

For each platform:
1. Record audience and primary user jobs.
2. Complete a realistic task from start to finish.
3. Test search, filters, map controls, legends and detail panels.
4. Open a dataset/report and inspect metadata.
5. Test downloads/API access and terms.
6. Check mobile usability and accessibility.
7. Record strengths, friction, missing capabilities and complexity.
8. Capture permitted notes/screenshots with URL and date.
9. Translate observations into GeoPapi requirements.
10. Mark each idea adopt, adapt, avoid or investigate.

Use 1–5 scores only with written evidence. Assess audience, tasks, navigation, search, maps, data quality, interaction, learning, downloads, trust, conversion, mobile, accessibility, performance, licensing and business model. Visual polish is not scientific quality.

## 4. Lessons to test

- Scientific portals make provenance and metadata visible.
- Good map tools offer map and non-map ways to inspect records.
- Dataset discovery can be as important as the map canvas.
- Research summaries link to original publications.
- Commercial service sites explain scope and accountability, not just phone numbers.
- AI is grounded in reviewed evidence and admits when it cannot answer.
- Progressive disclosure prevents advanced tools from overwhelming new users.

## 5. Nigeria-specific discovery questions

- Which Nigerian agencies hold geology, hydrogeology, hydrology and borehole information?
- Which data can be accessed, downloaded, purchased or reused?
- Which places have meaningful published studies and which have major evidence gaps?
- Are individual borehole logs available, or only study averages and interpreted maps?
- Are original coordinates, tables, appendices and supplements available?
- What are the age, scale, CRS and methods of available maps?
- How do customers find and evaluate surveyors and drillers?
- What information do contractors need to scope a quote responsibly?
- What rules and permits apply to services across states?
- Which workflows are underserved?

## 6. Outputs before detailed product design

- Dated benchmark report.
- Feature comparison matrix.
- Map interaction and data catalogue reference.
- Data metadata/provenance standard.
- Service enquiry and provider-verification reference.
- Nigeria research/data inventory.
- Ogun/Southwest data-gap assessment.
- Prioritised first-release user tasks.
- Deferred-feature list.
- Validated stack/deployment proof.

The research workflow and catalogue schema are in [Nigeria Groundwater Research and Data Acquisition Programme](nigeria-groundwater-research-programme.md). The provisional stack is in [Technology Stack and Architecture Direction](technology-architecture.md).

## 7. Recommended order

1. NGSA and NIHSA: establish Nigerian data availability and access routes.
2. Nigerian university repositories and journals: build Ogun/Southwest paper and thesis inventory.
3. USGS and IGRAC/GGIS: study groundwater data structures and observations.
4. BGS GeoIndex and Africa Groundwater Atlas: study geological and African regional presentation.
5. OpenStreetMap, Copernicus, SoilGrids and CHIRPS: assess supporting layers and licences.
6. Selected Nigerian providers: assess commercial workflows and verification.
7. Consolidate findings into product requirements before implementation.

The objective is a locally grounded evidence platform, not a generic map demo with a chatbot attached.
