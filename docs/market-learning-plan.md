# Market and Product Learning Plan

## 1. Why this research comes before detailed design

Before choosing the technology stack, infrastructure or screen layouts, GeoPapi needs to understand how excellent existing products solve similar problems.

The goal is not to copy another website. It is to study:
- How users discover and search information.
- How maps, layers, legends and data metadata are presented.
- How scientific uncertainty and data limitations are communicated.
- How complex technical information is made understandable.
- How users move from research to a practical decision.
- How service providers, enquiries and trust signals are handled.
- Which capabilities are genuinely useful and which are unnecessary complexity.

The benchmark should include scientific portals, national geological and water agencies, geospatial platforms, research libraries, commercial groundwater services and service marketplaces.

## 2. Initial benchmark targets

These are a first-pass research list, not completed evaluations or endorsements. During the next research phase, inspect the live products, record dated observations and capture screenshots/notes where permitted.

### Scientific groundwater and water-data portals

| Platform | Why study it | Questions to investigate |
|---|---|---|
| [USGS National Water Information System (NWIS)](https://waterdata.usgs.gov/nwis) | A major public water-data service | How users search stations and observations; how time series, maps, units, metadata and data downloads are presented |
| [USGS Water Data for the Nation](https://waterdata.usgs.gov/) | Public-facing access to US water information | How the landing page guides different user types; how data freshness and station status are shown |
| [International Groundwater Resources Assessment Centre (IGRAC)](https://www.un-igrac.org/) | International groundwater knowledge and information | How groundwater information is organised globally; how reports, maps and data access are explained |
| [Global Groundwater Information System (GGIS)](https://ggis.un-igrac.org/) | Groundwater-focused mapping and information | Map navigation, layers, regional discovery, metadata and communication of uneven data coverage |
| [British Geological Survey (BGS)](https://www.bgs.ac.uk/) | Geological science, maps and public information | How scientific research is turned into accessible services, map products and explainers |
| [BGS GeoIndex](https://mapapps2.bgs.ac.uk/geoindex/home.html) | Geological map and data discovery | Layer controls, search, legends, feature details, map navigation and data downloads |

### Nigerian and regional data institutions

| Platform / organisation | Why study it | Questions to investigate |
|---|---|---|
| [Nigeria Geological Survey Agency (NGSA)](https://ngsa.gov.ng/) | Core national geological information institution | Available geological products, map catalogues, data access, licensing, research publications and gaps |
| [Federal Ministry of Water Resources and Sanitation](https://waterresources.gov.ng/) | National water-sector context | Water programmes, policy information, public resources and institutional responsibilities |
| [Nigeria Hydrological Services Agency (NIHSA)](https://nihsa.gov.ng/) | Hydrological information and services | How flood, surface-water and hydrological information is communicated and mapped |
| [African Groundwater Atlas](https://earthwise.bgs.ac.uk/index.php/Africa_Groundwater_Atlas) | Regional groundwater knowledge | Country profiles, hydrogeological summaries, regional comparisons and source citations |

### Geospatial data and mapping platforms

| Platform | Why study it | Questions to investigate |
|---|---|---|
| [OpenStreetMap](https://www.openstreetmap.org/) | Open geographic data and map interaction | Search, place discovery, contribution model, attribution and limitations of community-sourced data |
| [OpenTopography](https://opentopography.org/) | Access to topographic and elevation data | Dataset discovery, area-of-interest workflows, processing options, downloads and user guidance |
| [Copernicus Data Space Ecosystem](https://dataspace.copernicus.eu/) | Earth-observation data access | How complex data catalogues, filters, previews, downloads and documentation are organised |
| [Google Earth Engine](https://earthengine.google.com/) | Large-scale geospatial analysis ecosystem | How datasets, examples, analysis workflows and technical documentation are exposed to users |
| [Esri Living Atlas](https://livingatlas.arcgis.com/) | Curated geospatial content and map layers | Layer discovery, descriptions, provenance, previews and reuse workflows |

### Commercial groundwater and service experiences

Research this category separately from public scientific portals. Identify credible Nigerian and international providers of geophysical surveys, drilling, pump services, water testing and groundwater consulting.

Questions:
- How do they explain the service and the steps involved?
- What information do they collect before providing a quote?
- How do they describe qualifications, equipment and past projects?
- Do they show actual project evidence, testimonials or case studies?
- How do they explain what is and is not guaranteed?
- How are enquiries routed and followed up?
- What is included in a quote, and what can change the price?
- How do they distinguish survey, drilling, pump installation and water testing?

Specific companies should be selected and verified during live research rather than inventing a list or treating search rankings as proof of quality.

## 3. Benchmarking framework

For every selected product, assess the following:

| Dimension | What to inspect |
|---|---|
| Audience | Who is the primary user? Who is secondary? |
| User jobs | What practical task can the user complete? |
| Navigation | How does the product organise complex subject matter? |
| Search | What can users search by: place, dataset, station, topic or service? |
| Maps | How are layers, legends, scale, coordinates and feature details handled? |
| Data quality | Are source, date, units, resolution, method and uncertainty visible? |
| Interaction | What happens when a user selects a map feature, chart, result or filter? |
| Learning | Are there tutorials, definitions, examples and plain-language explanations? |
| Downloads | Can users export data, maps, reports or summaries? |
| Trust | How are institutional authority, provider qualifications and verification shown? |
| Conversion | What is the next action: download, sign up, request service, contact or purchase? |
| Mobile | Which workflows remain usable on a phone? |
| Accessibility | Are labels, contrast, keyboard use and non-map alternatives considered? |
| Performance | Does the product remain responsive with complex maps and data? |
| Business model | Public service, grant-funded resource, paid data, SaaS, consultancy or marketplace? |

Score each dimension from 1–5 only after observing it. Add a note and evidence for each score; do not use unsupported impressions as facts.

## 4. Suggested research workflow

For each benchmark:
1. Open the homepage and identify the stated audience and purpose.
2. Complete one realistic user task from start to finish.
3. Test search, filters, map controls and detail views.
4. Open at least one dataset or report and inspect its metadata.
5. Test the mobile experience.
6. Record what is excellent, confusing, missing or too complex.
7. Capture a small number of reference screenshots where permitted, with source URL and date.
8. Translate observations into potential GeoPapi requirements.
9. Label each idea as **adopt**, **adapt**, **avoid** or **investigate further**.

Do not copy protected content, branding, code, proprietary datasets or distinctive visual assets. Learn from interaction patterns and product principles.

## 5. What GeoPapi should learn from each category

### From scientific data portals
- Provenance and metadata are part of the product, not hidden footnotes.
- A dataset needs clear definitions, units, dates and limitations.
- Users need both map views and non-map ways to inspect information.
- Downloadable data and transparent methodology create trust.

### From geospatial platforms
- Search, layer selection, legends and map controls must be understandable.
- Data discovery is often as important as the map itself.
- Complex tools need progressive disclosure: simple first, advanced options when needed.
- Licensing and attribution must be clear.

### From research libraries
- A good regional summary connects users to original publications.
- Search filters, topic tags, publication dates and source links help users navigate research.
- Explain what a paper actually establishes and what it does not establish.

### From commercial service providers
- Customers need a clear service process, not just a phone number.
- Trust depends on real evidence, transparent scope and accountable providers.
- Quote requests should gather enough information to be useful without overwhelming users.
- Claims about depth, yield, success and price must be carefully qualified.

### From modern AI products
- AI should make trustworthy information easier to use, not replace evidence.
- Answers should link to sources and explain uncertainty.
- The assistant should be grounded in reviewed data and should admit when it cannot answer.
- AI should be integrated into real workflows rather than added as a decorative chat widget.

## 6. Research outputs to produce before product design

The benchmarking phase should produce:
- A benchmark report with links, screenshots/notes and dated observations.
- A feature comparison matrix.
- A set of recurring UX patterns and anti-patterns.
- A map interaction reference.
- A data metadata and provenance reference.
- A service enquiry and provider-verification reference.
- A list of product opportunities specific to Nigerian users and data gaps.
- A prioritised set of user tasks for the first release.
- A list of features to deliberately postpone.

## 7. Research questions specific to Nigeria

- Which Nigerian agencies publish geological, hydrogeological and hydrological data?
- Which datasets can be accessed online, downloaded, reused or purchased?
- Which states and regions have meaningful published groundwater studies?
- What are the major gaps in borehole logs, groundwater-level data and water-quality data?
- How do customers currently find and evaluate surveyors and drilling contractors?
- What information do Nigerian contractors need before they can quote accurately?
- How do state-level rules, permits and water-sector responsibilities vary?
- What are the most common causes of customer dissatisfaction in borehole projects?
- Which local-language explanations would make groundwater information more accessible?
- Which user needs are not served well by existing agency portals or commercial websites?

## 8. Next research session

Recommended sequence:
1. Inspect NGSA, NIHSA and relevant Nigerian water-sector resources.
2. Inspect USGS NWIS and IGRAC/GGIS for groundwater data presentation.
3. Inspect BGS GeoIndex and OpenTopography for map and dataset discovery.
4. Inspect selected commercial Nigerian groundwater-service providers.
5. Complete the comparison matrix and extract patterns.
6. Only then begin detailed GeoPapi product architecture, user journeys, stack and infrastructure decisions.

The research should remain practical: learn how products work by completing real tasks, not merely collecting screenshots of attractive homepages.
