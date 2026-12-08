# Business Foundation and Decisions

## 1. Venture concept

GeoPapi is an independent earth and geospatial intelligence venture with groundwater as its first major domain and borehole services as its initial commercial entry point. The ambition is a trusted platform that makes earth, geospatial and groundwater information easier to find, understand and apply.

> An independent earth and geospatial intelligence platform providing accessible location-based information, research, practical planning resources and connections to qualified groundwater professionals across Nigeria.

This is a working positioning statement, not final marketing copy.

## 2. Decisions and current direction

| Area | Current direction |
|---|---|
| Business | Groundwater technology platform plus borehole services |
| Brand | New independent brand |
| Initial commercial activity | Borehole-service enquiries and professional referrals/coordination |
| Platform ambition | Broad platform with AI/knowledge assistant and data tools over time |
| Geography | Southwest first; nationwide architecture |
| Operational priority | Ogun State, especially Abeokuta |
| Starting cash | Approximately ₦3,000 |
| Framework | Next.js + TypeScript |
| Initial deployment target | Cloudflare, subject to compatibility proof |
| Fallback deployment | Vercel if material blockers arise |
| Map renderer | MapLibre GL JS candidate; Leaflet alternative |
| GIS preparation | QGIS |
| Early application data | Cloudflare D1 candidate |
| File/data storage | Cloudflare R2 candidate |
| Spatial database | PostgreSQL + PostGIS later, when needed |
| AI | Defer paid AI until reviewed data and a real use case are ready |

See [Technology Stack and Architecture Direction](technology-architecture.md). Verify current compatibility, quotas, commercial terms and pricing before deployment.

## 3. Brand scope

The concern is that “Hydro” may make the company sound limited to water. The intended scope is wider: geology, geospatial information, mapping, soil, terrain, rainfall, groundwater and environmental context. “Geo” is a more flexible direction.

Names discussed as ideas: GeoPapi, GeoSabi, GroundSabi, IleGeo, IleSabi, AyeGeo, SabiEarth, GeoKnow, AyeAtlas, IleAtlas, IleVista and GeoWa. None has been confirmed legally available, registrable, trademark-safe or available as a domain. GeoPapi remains the working repository name pending validation.

## 4. Geographic strategy

Start in Ogun State where relationships and service delivery can realistically be verified. Abeokuta is the first research and operating focus. Expand into Oyo, Osun, Ondo, Ekiti and Lagos as evidence and qualified provider coverage grow.

The platform and research inventory should support all Nigerian states and the FCT, but do not publish empty or low-value location pages merely to claim national coverage.

## 5. Initial business model: service coordination and referrals

The founder does not currently have drilling equipment or capital to operate as a full drilling contractor. The practical first model is to generate and qualify enquiries, then connect customers with vetted independent professionals.

Potential services: geophysical survey, borehole drilling, rehabilitation/repairs, pump installation/maintenance, water-quality testing and later groundwater/geospatial consulting.

Early transaction flow:
1. GeoPapi receives an enquiry.
2. Gather general location, intended use, access details and requirements.
3. Match the enquiry to a suitable vetted professional.
4. Provider scopes and quotes the work.
5. Customer pays provider directly initially.
6. Provider pays GeoPapi an agreed referral fee under written terms.

Verify qualifications/registrations/permits where applicable, work evidence, references, coverage, equipment, quote process, testing arrangements, warranties, rework and complaint terms. Written agreements should cover lead attribution, payment trigger, non-circumvention, customer data, technical responsibility, liability and complaints. Obtain local legal/regulatory review before scaling.

Do not imply GeoPapi itself performs technical work unless it has the qualifications, personnel and authorisations to do so.

## 6. Trust and technical responsibility

A borehole may be dry or low-yielding; depth and costs may differ from early estimates; water may need treatment; pumps can fail; local rules may apply; poor contractors create safety and reputational risks. Published/modelled data may not represent a specific plot.

Never claim that a map guarantees water, exact depth, sustainable yield, drilling success or water safety. Distinguish GeoPapi's information/referral role from the field professional's responsibilities.

## 7. Budget and capital discipline

Available starting cash is approximately ₦3,000. This is not enough to launch a full technical groundwater operation. It is enough to begin disciplined research, planning, partner discovery and a very lean online presence using free resources.

- Do not spend the money simply because it is available.
- Prefer free development and publishing resources.
- Use a free subdomain initially if necessary.
- Avoid paid datasets, paid AI APIs, paid SEO tools and advertising at this stage.
- Preserve money for connectivity and essential communication.
- Buy a domain only when name and project readiness justify it.
- Recheck cloud quotas and pricing; free allowances are not permanent guarantees.

## 8. Research and data strategy

Research is a core product workstream, not later content marketing. Build a Nigeria Groundwater Research and Data Acquisition Programme, prioritising Ogun/Southwest, then nationwide. Include peer-reviewed papers, theses, agency reports, maps, borehole logs, monitoring records and water-quality datasets.

For every source capture identity, geography, date, method, sample size, coordinates/CRS, units, source location within document, access rights, limitations and review status. Distinguish individual measurements from group averages, interpreted geophysical outputs and modelled suitability maps.

See [Nigeria Groundwater Research and Data Acquisition Programme](nigeria-groundwater-research-programme.md).

## 9. Data quality

Every dataset should record source URL, publication/collection date, geographic coverage, resolution/scale, CRS, units, methodology, licence, processing history, gaps and limitations.

Suggested evidence classes:
- **A — Directly measured:** field/lab observation with traceable method and provenance.
- **B — Official/published:** official dataset/report or credible scientific publication.
- **C — Modelled/remote sensing:** model output or remotely sensed information.
- **D — Unverified:** user/community/third-party submission not independently confirmed.

Keep evidence class separate from verification status. Geology is not a groundwater measurement; soil, elevation and rainfall layers describe their own variables and must not be relabelled as borehole-success maps.

## 10. Revenue opportunities

Near-term: qualified borehole, survey, pump and water-testing referrals. Later, if demand and trust support them: verified professional listings, paid research/location reports, advanced planning tools, professional data access/APIs, subscriptions and specialist geospatial services. Advertising is not the initial business model.

## 11. Open questions

- What final public brand should be adopted?
- Which customer segment and service area should be served first?
- Which providers can be vetted before the first lead?
- What referral fee and agreement are realistic?
- Which Nigerian agency datasets can be accessed and reused?
- Which research papers contain extractable individual records or underlying data?
- What evidence is sufficient before publishing location-specific guidance?
- Which regulations and permits apply to each service?
- Which features create value before advanced AI and analytics are built?
