# Platform Vision and Product Scope

## 1. Product ambition

GeoPapi should grow beyond a conventional borehole company website into a useful earth and geospatial information platform. Groundwater is the first domain because it connects the information opportunity to a practical commercial service.

Audiences include homeowners, landlords, developers, farmers, schools, estates, commercial facilities, borehole contractors, geophysicists, pump professionals, hydrogeologists, environmental consultants, researchers, students and organisations that need location intelligence.

Do not try to serve every audience equally on day one. Focus the first release on a few useful tasks and expand based on demand and evidence.

## 2. Proposed product areas

### A. Groundwater and Earth Explorer
Location search by state, LGA, town or map; documented geology, terrain, rainfall and soil layers; groundwater observations only where credible records exist; source details, dates, coverage, resolution and limitations; regional comparison without implying plot-level certainty.

### B. Groundwater knowledge assistant
A source-grounded assistant for groundwater concepts, geology, survey methods, project preparation, research interpretation and questions to ask professionals. It must cite sources, disclose uncertainty, never invent exact depth/yield/success probability and never certify water safety from a map.

### C. Borehole project planner
Collect general location, intended use, water needs, site access, existing borehole status and survey status. Produce a checklist, questions for professionals and a shareable summary. Do not claim to calculate guaranteed depth or success.

### D. Research library
Curated agency publications, geological/hydrogeological maps where permitted, peer-reviewed papers, theses, explainers, regional summaries and methodology notes. Value comes from useful synthesis, not copying documents.

### E. Borehole services and professional network
Discovery/enquiries for geophysical survey, drilling, rehabilitation, pump installation/repair and water-quality testing. Later features may include provider profiles, coverage, verification, lead routing, quotes and project status. Paid placement must not be confused with technical verification.

### F. Borehole and groundwater data observatory
Long-term structured records of borehole locations at privacy-safe precision, drilling logs, measured water levels, pumping tests, lab results, dates, methods, sources and verification status. Protect private property details and exact customer locations.

## 3. Research and data are core product infrastructure

GeoPapi's differentiator should be the ability to gather, evaluate, organise and explain Nigerian groundwater evidence—not simply put generic map layers behind a chat interface.

The Nigeria Groundwater Research and Data Acquisition Programme will catalogue Nigerian papers, theses, agency reports, maps and datasets; prioritise Ogun/Southwest before nationwide expansion; use African/international sources for context; extract structured observations with page/table/figure references; record licences, methods, units, dates, CRS, coverage and limitations; distinguish individual measurements from averages, interpretations and modelled maps; and produce research summaries, data-gap reports, map-ready layers and reviewed knowledge sources.

See [Nigeria Groundwater Research and Data Acquisition Programme](nigeria-groundwater-research-programme.md).

## 4. Initial data layers to investigate

- Base map and settlements.
- Geological mapping where available and legally reusable.
- Elevation, terrain and slope.
- Rainfall history and patterns.
- Soil properties, with caveats.
- Drainage and hydrological context.
- Groundwater records only where credible data can be obtained.

Candidate sources include NGSA, NIHSA, Nigerian university research, Africa Groundwater Atlas, SoilGrids/ISRIC, Copernicus DEM, CHIRPS and OpenStreetMap. These are candidates for investigation, not a claim that all data is free, complete or redistributable. Check access, licence, coverage and quality.

## 5. Geography

Ogun State is the first operational focus, with Abeokuta a practical starting point. Expand across Ogun, Oyo, Osun, Ondo, Ekiti and Lagos as evidence and qualified provider coverage justify it. The platform and research catalogue should support nationwide coverage, but do not publish empty location pages.

## 6. Website information architecture

Potential sections: Home, Explore, Groundwater, Data and Maps, Research, Tools, Services, Professionals, About and Contact/Request an assessment.

Potential URL patterns:
- /groundwater/nigeria/
- /groundwater/southwest/
- /groundwater/southwest/ogun/
- /groundwater/southwest/ogun/abeokuta/
- /groundwater/southwest/oyo/ibadan/
- /services/borehole-drilling/
- /services/geophysical-survey/
- /services/water-quality-testing/
- /tools/groundwater-explorer/
- /tools/borehole-planner/
- /research/groundwater-abeokuta/

Publish a location page only when it has original, useful, properly sourced local information, meaningful service coverage or verified project evidence.

## 7. SEO direction

Three content pillars:
1. **Commercial:** drilling, geophysical survey, water testing, pump repair and services in actual coverage areas.
2. **Educational:** groundwater concepts, geology, survey methods, water quality, project preparation and maintenance.
3. **Research/data:** regional geology, groundwater studies, maps, rainfall and terrain context with transparent source documentation.

Plan indexing, useful titles/descriptions, crawlable content, internal links, sitemap, canonical URLs, mobile performance and accurate structured data. Avoid thin AI-generated location pages and unsupported claims.

## 8. Provisional technical direction

The current direction is **Next.js + TypeScript**, with **Cloudflare as preferred initial deployment target**, subject to compatibility testing. Vercel is the fallback if material blockers arise.

Supporting candidates:
- Cloudflare Workers for application runtime.
- Cloudflare D1 for early structured application/catalogue metadata.
- Cloudflare R2 for permitted documents, reports and dataset assets.
- MapLibre GL JS for interactive maps; Leaflet for simpler maps.
- QGIS for desktop GIS inspection and preparation.
- GeoJSON for small vectors, GeoPackage for GIS exchange, GeoTIFF/COG for raster, vector tiles when scale justifies them.
- PostgreSQL + PostGIS later when spatial queries require a proper spatial database.

Do not put heavy raster/GIS processing into ordinary web requests. Do not add paid AI before reviewed data and a real use case. See [Technology Stack and Architecture Direction](technology-architecture.md).

## 9. Product principles

Useful before impressive; evidence-led; accessible; locally relevant; professionally accountable; privacy-aware; and modular. Explain what a dataset can and cannot establish. A geological, soil, rainfall or terrain layer is not a guaranteed borehole-success map.

## 10. Staged evolution

1. Foundation: identity, useful information, contact/enquiry and trustworthy service coordination.
2. Research: source register, Nigeria research inventory, regional summaries and explainers.
3. Explorer: maps of selected, documented datasets.
4. Planning tools: borehole preparation workflow and printable summaries.
5. Professional network: verified profiles, coverage and lead management.
6. Knowledge assistant: reviewed knowledge base and source-grounded answers.
7. Data products: verified project records, professional tools and possible APIs/subscriptions.

AI and the full platform are long-term ambitions, not reasons to spend before data quality and user needs are understood.
