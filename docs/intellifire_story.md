# The IntelliFire Story

## Ancient History

### HP System — FOAM (90s–2000s)

- HP Terminal app
- Text only, very archaic
- Expensive to run; required special hardware
- Spent $$$$$$ to bring it back to life in 2017–2019
- Logistically difficult, eventually impossible, to extract the data

### NTFMS — Jaguar Solutions (until 2003)

- Proprietary CMS

## Modern History — 2003

- **SPARCS** — Spatial Precipitation And Risk Calculation System — flickered into life in 2003
- Started as a set of data management scripts and a web-based lightning display
- Built to augment, and ultimately replace, NTFMS
- 2023 would have marked the 20th anniversary of SPARCS
- 20 years working on this. Other than my kid, my life's work

## Modern History — 2004–2008

- Dramatic changes: old proprietary systems replaced with modern open source
- Drupal 6 chosen as the application development framework (SPARCS CMS)
- OpsDisplay (internal name) / OpsExplorer (external agencies) — groundbreaking in Canada
  - Non-Drupal geospatial display engine under heavy concurrent development
  - Real-time lightning (NRT Lightning)
  - Hourly weather and tri-daily weather integration
  - GIS data integration
  - Drupal CMS integration
  - Adoption of OGC standards and GeoServer
- FOAM → early revisions of the VAR system

## Modern History — 2009

- Up to this point, each part of SPARCS lived on a dedicated computer or server
- Upgraded the entire lightning system
- Began virtualizing the machines — the beginning of a completely virtual system
- Resulted in a hybrid enterprise (physical + virtual)
- VAR system rolled out

## Modern History — 2010

- A turning point in the history of SPARCS
- SPARCS Team awarded the prestigious Premier's Excellence Award for Teams
  - Publicly honoured by the Premier in Yellowknife
- Simplified the system down to four machines
  - Firewall computer
  - Two VM servers running 32-bit Windows and Linux VMs
  - Each VM purpose-built for a single job, adhering to Service Oriented Architecture (SOA)
- Paradigm shift: decision-makers began to see the value
- Political will for needed changes began to manifest

## Modern History — 2011

- SPARCS overhauled into a fully 64-bit optimized system
- 100% virtual-machine-powered Decision Support System
- 3-tier redundancy
- OpsDisplay rewritten from the ground up
  - Improved performance and expandability
  - Became the GeoEXT-powered SPARCSMap mapplication

## Modern History — 2012–2020: SPARCS VARs

- Down to a single developer (gained Chad, but lost multiple programmers)
- SPARCS VARs — the most difficult to modernize, but still usable — kept on Drupal 6
- Put off deliberately; remained on D6 technology until it failed in December 2019
- New IntelliFire microservice for VARs designed, developed, and deployed
  - Ready for the 2020 fire season operations theatre

## Modern History — 2012–2020: SPARCS TNG

- SPARCS rewritten from Drupal 6 to Drupal 7
- Became known as SPARCS TNG (The Next Generation)
- Modularized the codebase into Drupal modules
- Remained in use through 2025
- Shut down in 2026 — fully replaced by IntelliFire and EM3

## Modern History — 2021–2024: Failures → Modernization In Situ

- SPARCS VARs (D6) RIP 2019 → IntelliFire VARS 2020, VAR Explorer 2023
- SPARCS TNG (D7) Weather RIP 2021
  - Interim solution: IntelliFire File Weather 2021 — saved data to JSON text files for ease of future import
  - IntelliFire DB Weather 2022
  - IntelliFire Weather Explorer 2023
- IntelliFire Duty Logs Explorer 2023
- SPARCS TNG Services retired 2023
- 2022: IntelliFire gained steam — management took a hands-on approach, like they had with Ember
- As SPARCS began to fail, rushed to get IntelliFire off the ground
- 2023: extreme fire season plus 38 days of remote evacuation — little progress possible
- January 2024: IntelliFire backend services put on the front burner
- By December 2025: most IntelliFire services online and powering the old SPARCS EasyMap 2
- Still the only developer up to this point

## 2024: SPARCS EasyMap 2

- Already using many IntelliFire services, but 2025 saw a major changeover in preparation for 2026
- SPARCS login / user system replaced with IntelliFire
  - Logins, roles, permissions — previously baked into Drupal core for SPARCS
  - IntelliFire User Service: professionally built, open-source OAuth login service with user/role database
- Winter 2024: multiple security breaches of SPARCS infrastructure
  - Security folks put their foot down — demanded accountability and monitoring
  - Rethought everything from the standpoint of rock-solid security
  - Single developer — nearly impossible — burned out hard by year end
- Fall 2025: Scott became an active IntelliFire contributor — everything changed
  - No longer holding the weight alone
  - Scott brought modern Drupal developer expertise
  - Began morphing away from many 2024/2025 architectural and design choices
  - Security at the top of priorities
  - Started thinking about a serious upgrade of everything and all the technologies involved
- 2026: loss of key management staff and principal visionaries of the system
  - Scott and Franco left to design and redesign everything
  - January–May 2026: did the impossible — redesigned everything from the ground up
  - Went live for the 2026 fire season

## IntelliFire Today (2026)

### The first fire season fully on IntelliFire

2026 is the year IntelliFire became the operational system, not the next system. SPARCS TNG (Drupal 7) — the modular service stack that carried weather, duty logs, and other operations for over a decade — was shut down. EasyMap 3 (EM3) became the front door. The Drupal lineage continues: SPARCS adopted Drupal 6 as its CMS in 2004, ran on Drupal 7 from roughly 2012 to 2025, and IntelliFire now runs on Drupal 11 — but Drupal's role has narrowed. The brittle TNG service modules (weather, duty logs, VARs) that kept failing are gone, replaced by dedicated TypeScript microservices. Drupal 11 stays in its proper lane as the CMS — public content, document management, roster — rather than acting as the carrier of time-critical operational data.

Two developers carried this through: Franco Nogarin (system architecture, EM3, geospatial, the long arc) and Scott Jordison (modern Drupal/CMS, deployment hardening, the security posture push). The two-person model is honest about what this is — a twenty-plus-year Decision Support System modernized in the open by the people who use it.

### The shape of the system

EM3 is a TypeScript / Node application. React 18 + Vite 6 on the frontend, Express 4 on the backend, with a microservices ring around it. The whole stack is containerized; production runs on a single Docker host coordinated via `docker-compose`. Roughly 22 containers in production today, of which about a dozen are in-house IntelliFire services and the rest are best-in-class open-source infrastructure.

#### Operational application stack

- EM3 frontend + backend (`easymap3-frontend`, `easymap3-backend`) — the field user interface and its API
- IntelliFire CMS — Drupal 11 (the modern successor to the Drupal 6/7 lineage), with `nginx`, `php`, `redis`, and `solr` companions
- FusionAuth 1.62 — the identity provider that replaced SPARCS' built-in Drupal auth, backed by its own Postgres instance

#### Data and geospatial backbone

- PostgreSQL 18 + PostGIS 18-3.6 — the operational system of record
- GeoServer (Java WAR) — OGC services (WFS / WMS) for spatial layers, consumed by EM3 and positioned as the surface from which other agencies pull NWT data
- Redis 7 — cache and session
- OpenSearch 2.11 — search and analytics

#### Real-time data ingest and product services

- Weather API (Hapi 21 + tsoa, hosting CFFDRS calculations)
- Weather Collection (Express + Postgres, the ingest side)
- Lightning Service — real-time NRT lightning, the modernization of the SPARCS lightning system that traces back to 2003
- RFBF (Regional Fire Behaviour Forecast)
- Bulletins (public bulletins API)
- Map Generator (server-side reports and PDFs, with Jimp / proj4 / jsdom / node-schedule)
- Purple Air (air-quality ingestion)
- Wildfire Harvester (fire data ingestion)
- Hotspots (VIIRS satellite hotspot pipeline)
- Spot Wx (point-forecast service)
- Duty Logs (Koa 2 + TypeORM)
- VARs (Values At Risk — the lineage that runs back to FOAM, the earliest NWT wildfire decision-support system)
- AFF (Automated Flight Following — Selkirk aircraft tracking)

#### Fire modeling

- Nomad / WISE — `project_nomad:0.8.2.1` integrated via `WISE_JS_API`, with the `@nomad/frontend` UI bundle wired into EM3 as the in-app fire-modeling dashboard

#### Observability and operations

- Grafana 12 + Loki 3.3 — dashboards and centralized logs
- Portainer CE — container ops UI
- Gotenberg 8 — server-side PDF / Office rendering
- MailHog — email capture for non-production

### The deep changes that made 2026 possible

The transition from SPARCS to IntelliFire was not a rewrite of a single app. It was the parallel rebuild of every service that had accumulated under the SPARCS roof over twenty years, on a modern foundation:

- **Identity and access** moved out of Drupal core and into FusionAuth, with OAuth / OIDC, roles, permissions, and audit logging as first-class infrastructure. EM3 talks to FusionAuth through the official `@fusionauth/react-sdk` and `@fusionauth/typescript-client`.
- **The MongoDB retirement is complete.** All operational services have been migrated to PostgreSQL + PostGIS — a single operational database for the system. The legacy doc-store dependencies that once spanned the weather, fire, aircraft, lightning, bulletins, and duty-log services are gone.
- **The CFFDRS port** (Canadian Forest Fire Danger Rating System) is now a TypeScript dependency imported directly by the weather API rather than a black-box external call.
- **Fire danger classification** was unified across all services in March 2026 to the national 5-class FWI scheme (Low / Medium / High / Very High / Extreme), with one source of truth (`fwiClassification.ts`) and matching map styling, badges, and PDF report output.
- **GeoServer hardening.** GeoServer is now secured (no anonymous access to operational layers). It serves operational layers inward to EM3, and is the surface from which other agencies — CIFFC for the DIP, the Canadian Forest Service for CWFIS — consume NWT data via standard OGC services. The forthcoming Data Feeds module will formalize that contract on top of GeoServer with per-consumer API-key gating and dataset-specific output formats.
- **Observability** moved from ad-hoc stderr to Loki-aggregated structured logs with Grafana dashboards and a custom `intellifire_system_status` board on top.

### What this architecture buys the program

- **Single sign-on across the ecosystem.** A user authenticates once with FusionAuth and gets the right view of EM3, the CMS, and the operational tools.
- **Real-time situational awareness.** Lightning, weather, hotspots, aircraft positions, and reported fires all flow into the same spatial substrate (PostgreSQL + PostGIS), surfaced through the same map.
- **Open standards at the boundary.** External agencies consume NWT data via standard OGC services (WFS / WMS) directly off GeoServer, without bespoke per-agency plumbing — and the forthcoming Data Feeds module will formalize the per-consumer contract on top of that surface.
- **In-app fire modeling.** The Nomad / WISE integration means scenario growth modeling happens inside the field tool, not as an external workflow.
- **A documented, auditable identity model.** Roles, permissions, and access decisions are visible in their own service rather than buried in a CMS that was never designed to be the system of record for them.

### Where it stands

By May 2026, the system is in production, the 2026 fire season is being run on it, and the active work has shifted from "build the replacement" to "harden, extend, and document what's now operational." The Data Feeds module — a new service that will expose datasets to CIFFC and CFS through API-key-gated endpoints — is in design as of this writing. Twenty-three years after the first SPARCS scripts flickered to life, the system has been rebuilt end to end, in the open, by the people who carry it on shift.

The Government of the Northwest Territories' Wildfire Decision Support System is now a first-class DSS with integrated everything.
