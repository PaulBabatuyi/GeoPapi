# Technology Stack and Architecture Direction

**Status:** Provisional direction agreed for planning. This is not a deployment record. Validate compatibility, current quotas, commercial terms and pricing before implementation.

## 1. Current technology decision

The direction is **Next.js + TypeScript**, with **Cloudflare as the preferred initial deployment target**, subject to a working compatibility test. Vercel remains the fallback if Cloudflare's supported Next.js deployment path creates material blockers.

Keep the distinction clear:
- Next.js is the application framework.
- TypeScript is the primary language.
- Cloudflare Workers is the preferred initial runtime to evaluate.
- Vercel is the alternative deployment platform.
- MapLibre GL JS is the preferred map-renderer candidate.
- QGIS is the desktop GIS preparation and inspection tool.

The goal is to build a useful product without committing the business to unnecessary recurring costs. The starting cash is approximately ₦3,000, so free allowances and open-source tools matter, but free tiers are not permanent guarantees.

## 2. Why Next.js

The platform is expected to combine search-indexable public pages, local research pages, interactive maps, data visualisations, enquiries, provider workflows, user accounts later, and a source-grounded AI assistant. Next.js gives one application framework for public content and interactive product features. TypeScript helps maintainability as the application grows.

This is a framework decision, not a commitment to build every proposed module immediately.

## 3. Hosting and runtime

### Preferred evaluation: Cloudflare

Evaluate the currently supported Next.js deployment path on Cloudflare Workers. Cloudflare's adapter/runtime recommendations can change. The vinext route has been discussed as a promising option but should be treated as an option requiring compatibility testing, not an unconditional production guarantee. OpenNext-based deployment may be another route depending on current support.

Before selecting an adapter, build a small proof covering:
- Server rendering and static pages.
- Route handlers and API endpoints.
- Authentication/session requirements.
- Environment variables and secrets.
- Database and object-storage access.
- Map/data asset delivery.
- File uploads and downloads.
- Background tasks and scheduled work.
- Logging, error reporting and deployment workflow.

Cloudflare is attractive because of its free allowances, but check CPU/runtime limits, request quotas, storage, bandwidth, external API costs and overage pricing. Heavy raster/GIS processing, large conversions and long-running scientific jobs should not run inside ordinary request handlers.

### Fallback: Vercel

Vercel is the natural alternative if native Next.js support materially reduces development risk. Verify current plan terms, commercial-use restrictions and pricing before launch. Do not assume a personal/free plan is suitable for a commercial business.

Choose one primary production host after testing; do not maintain two production stacks without a real reason.

## 4. Provisional architecture

The logical architecture is:

- Visitors, customers, professionals and researchers use a Next.js + TypeScript application.
- Public pages provide SEO, explainers and location research.
- The map and data explorer reads documented map layers and catalogue records.
- Enquiry and provider workflows use structured application records.
- A later AI assistant retrieves from reviewed research and approved data.
- D1 is an early candidate for ordinary structured application metadata.
- R2 is an early candidate for permitted documents, reports and data assets.
- Queues/workflows may handle asynchronous ingestion or exports when required.
- PostgreSQL + PostGIS may be added later for advanced spatial operations.
- QGIS and scripts prepare, validate and version datasets outside the live web request path.

These are logical components, not a claim that they have been provisioned.

## 5. Storage choices

### Cloudflare D1 — initial application database candidate

Potential records:
- Provider profiles, service categories and verification status.
- Service coverage and enquiry/lead status.
- User/account metadata if accounts are introduced.
- Research catalogue metadata.
- Dataset catalogue metadata.
- Content references and audit events.

D1 is not a full GIS database. Do not design complex spatial analysis around it.

### Cloudflare R2 — file and object storage candidate

Potential uses:
- Research documents where redistribution is permitted.
- Reports and generated exports.
- Original and processed datasets where rights allow.
- Raster/vector assets and map files.
- Private uploads only with access controls, retention rules and privacy protections.

Keep original source files separate from transformed derivatives. Store checksums, version and processing history where practical.

### PostgreSQL + PostGIS — later spatial database

Introduce this when actual requirements include spatial joins, point-in-polygon queries, proximity searches, intersections between boreholes and geological layers, or larger spatial indexes. Do not pay for or operate it before those requirements justify it. Keep data models portable enough to migrate later.

## 6. Mapping and GIS

**MapLibre GL JS** is the preferred candidate for interactive web maps. It can support vector/raster layers and custom interactions. **Leaflet** is a simpler alternative for a modest initial map.

A map renderer is not a data source or tile-hosting service. Base maps and thematic layers need separate providers, licensing checks and delivery decisions. OpenStreetMap data licensing is distinct from the terms of public tile servers; do not assume free public tiles can be used for unlimited commercial traffic.

Use **QGIS** for desktop inspection, clipping, styling, coordinate-reference checks, validation and export.

Candidate formats:
| Purpose | Format | Guidance |
|---|---|---|
| Small web vectors | GeoJSON | Easy to inspect and integrate; not ideal for very large datasets |
| GIS exchange | GeoPackage | Portable GIS container |
| Raster layers | GeoTIFF / Cloud Optimized GeoTIFF | Preserve CRS, resolution, units and nodata |
| Large map delivery | Vector/raster tiles | Introduce when size and performance justify it |
| Tabular observations | CSV initially | Document schema, units, dates and identifiers |
| Geospatial asset catalogue | STAC-inspired metadata | Consider as dataset volume grows |

Preserve the source CRS and transform deliberately for web display. Never silently discard coordinate-reference information.

## 7. Data ingestion and publishing pipeline

1. Discover the source and register provenance.
2. Check access terms, licence and redistribution rights.
3. Preserve the original file or source reference.
4. Extract metadata and document methodology.
5. Validate schema, units, dates, coordinates, duplicates and missing values.
6. Review scientific meaning and limitations.
7. Transform only as required, preserving the original.
8. Produce a versioned derivative with processing notes.
9. Publish a map layer, catalogue record or research summary only after review.
10. Record the update date, known gaps and correction history.

For research-paper data, retain the exact page, table, figure, appendix or supplementary-file reference for every extracted value.

## 8. AI assistant — later phase

Do not begin with an expensive always-on chatbot. First create a curated, structured knowledge base and reliable source catalogue.

A later retrieval-augmented generation system can:
- Search approved papers, agency documents, reviewed explainers and dataset metadata.
- Retrieve relevant passages and structured records.
- Generate answers with source citations and dates.
- Explain conflicting evidence and uncertainty.
- Keep private customer data separate from public research.
- Capture feedback and review answer failures.

The assistant must not infer a property's exact borehole depth, yield, drilling success probability or water potability from broad regional layers. Field decisions remain with qualified professionals and appropriate testing.

## 9. Explicitly defer

Given the small starting budget, defer paid AI APIs, model hosting, native mobile apps, complex multi-tenant SaaS, heavy GIS processing in Workers, a custom tile server, PostGIS before need, paid proprietary datasets before rights/demand are established, payment escrow before operational readiness, microservices/Kubernetes, and a separate Go backend without measured need.

## 10. Phased implementation

**Phase 0 — validation**
- Verify current Next.js-on-Cloudflare route and maturity.
- Build a deployment proof of compatibility.
- Confirm commercial terms, quotas and likely costs.
- Test map renderer and base-map licensing.
- Take one small dataset from source to map.

**Phase 1 — lean public platform**
- Next.js + TypeScript.
- Responsive public pages and research articles.
- Contact/enquiry workflow.
- Basic provider/service records.
- Search indexing and basic analytics.
- No paid AI dependency.

**Phase 2 — research catalogue and first explorer**
- Structured research and dataset catalogue.
- First reviewed Ogun/Abeokuta records.
- MapLibre map with a small number of documented layers.
- R2/static data delivery where appropriate.
- D1 for application and catalogue metadata.

**Phase 3 — workflows and network**
- Provider onboarding and verification.
- Enquiry tracking.
- Borehole project planner.
- Secure file intake and controlled access where required.

**Phase 4 — advanced data and AI**
- PostGIS when spatial needs justify it.
- Background processing for ingestion and exports.
- Grounded AI assistant after knowledge quality is sufficient.
- Advanced analytics and professional tools only after demand validation.

## 11. Decision record discipline

For each material technology decision, record the date, user/business need, alternatives, compatibility evidence, costs, operational burden, security/privacy/licensing implications and conditions for revisiting it. Change direction when evidence supports it, not because a new framework or cloud product is fashionable.
