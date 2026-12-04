# Track Awesome Transit Updates Daily

Community list of transit APIs, apps, datasets, research, and software :bus::star2::train::star2::steam_locomotive:

[🏠 Home](/README.md) · [🔍 Search](https://www.trackawesomelist.com/search/) · [🔥 Feed](https://www.trackawesomelist.com/CUTR-at-USF/awesome-transit/rss.xml) · [📮 Subscribe](https://trackawesomelist.us17.list-manage.com/subscribe?u=d2f0117aa829c83a63ec63c2f&id=36a103854c) · [❤️  Sponsor](https://github.com/sponsors/theowenyoung) · [😺 CUTR-at-USF/awesome-transit](https://github.com/MobilityData/awesome-transit) · ⭐ 1.9K · 🏷️ Miscellaneous

[ Daily / [Weekly](/content/CUTR-at-USF/awesome-transit/week/README.md) / [Overview](/content/CUTR-at-USF/awesome-transit/readme/README.md) ]

## [Dec 04, 2026](/content/2026/12/04/README.md)

### GTFS Timetable Publishing Tools / Rust

*   [PTD GTFS Schedules](https://wordpress.org/plugins/ptd-gtfs-schedules/) - Open source WordPress plugin that imports a GTFS feed and publishes line lists and line pages with simplified route diagrams, stop times and departure boards.

### GTFS Realtime Libraries & Demo Apps / Rust

*   [subwaytop (⭐2)](https://github.com/ArkaKhorchidian/subwaytop) - Python terminal app that decodes the NYC Subway GTFS-realtime feeds to show every train live on a map, with station departure boards and service alerts.

### Web Apps (open source) / Rust

*   [Netnou (⭐2)](https://github.com/xiidoz/netnou) - Live map for realtime feeds without vehicle positions: places every vehicle by its timetable and GTFS-RT delay, on routes it computes from OpenStreetMap. One container runs all of Germany (1.9 million trips, 250,000 stations) at [öpnv.live](https://xn--pnv-rna.live).

### Web Apps (closed source) / Rust

*   [WoW Train (glosx.app)](https://glosx.app/) - Free train trip planner for Europe and Japan in 5 languages. Publishes open-data timetable tables (first/last train, direct trains per day, fastest journey, CSV download) built from official GTFS feeds: [Switzerland](https://glosx.app/swiss-trains/) (SBB), [Austria](https://glosx.app/austria-trains/) (ÖBB), [Norway](https://glosx.app/norway-trains/) (Entur), [Sweden](https://glosx.app/sweden-trains/) (Trafiklab) and [Finland](https://glosx.app/finland-trains/) (Digitraffic), plus live Swiss departures via OJP 2.0.
*   [sametrain.eu](https://sametrain.eu/en/index.html) - Daily comparison of the fares different European railway ticket sellers (DB, ÖBB, SBB, ČD, PKP Intercity, Trenitalia, Eurostar, Omio, …) charge for the same train, per route and booking lead time. Raw data as CSV under CC BY 4.0 ([Zenodo](https://doi.org/10.5281/zenodo.23669337)).
*   [Robotaxis](https://robotaxis.fyi) - Directory of robotaxi services by city: operating status, service area, airports and booking apps, with every fact cited to a public source. Also offers a free REST API and MCP endpoint.

### GTFS Based Visualizations / Rust

*   [Atlas](https://www.transitatlas.fyi/?utm_source=awesome-transit) - Web map of scheduled transit frequency across US and Canadian agencies on one map, built from GTFS.

### Agency Tools / General GIS Applications for making transit visualizations

*   [commute-corridor-matcher (⭐0)](https://github.com/Mitvia/commute-corridor-matcher) - Pure TypeScript corridor matching, route detour calculation, and Scope 3 employee commute emissions analyzer. ([Website](https://mitvia.com))

### Research and Commentary / General GIS Applications for making transit visualizations

*   [Airport-to-City-Centre Access Index](https://mubboo.flights/research/airport-city-access-index) - Source-linked CSV and methodology for published public transport times and fares in a 60-city panel (September 2026 snapshot), with CC BY 4.0 data, documented missing values and fixed city-centre endpoints.

## [Dec 03, 2026](/content/2026/12/03/README.md)

### GTFS Analysis Tools / Rust

*   [GOAT (⭐183)](https://github.com/plan4better/goat) - Open-source WebGIS that computes public transport quality classes (ÖV-Güteklassen), transit catchment areas and other accessibility indicators from GTFS, alongside walking and cycling accessibility. It also has a GTFS data explorer, for viewing feed statistics and editing GTFS data for transport planning. Hosted version at [goat.plan4better.de](https://goat.plan4better.de/).

### Web Apps (open source) / Rust

*   [DoveBus](https://dovebus.it) - Realtime map of every Autolinee Toscane bus in Tuscany, Italy, built on Regione Toscana's GTFS and GTFS-Realtime feeds. Shows each trip's delay and how old each position is. Open-source (AGPL-3.0) [on GitHub (⭐0)](https://github.com/Kin39/DoveBus), including the API behind the map.

### Web Apps (closed source) / Rust

*   [Punkto](https://punkto.sk/) - Timetables and journey planner for public transport in Slovakia: city transit in 51 towns, ŽSR trains and regional buses, with departure boards for every stop and station, direct connections between towns and fares. Web app and iOS app.

### SDKs / Rust

*   [tfl-ts (⭐4)](https://github.com/ghcpuman902/tfl-ts) - Typed TypeScript client for the Transport for London (TfL) Unified API, with zero runtime dependencies, offline station sequences and a CLI.

### Related lists / General GIS Applications for making transit visualizations

*   [Awesome NAPCORE Tools](https://awesome.napcore.eu/) - Curated tools for European mobility data standards (DATEX II, NeTEx, SIRI, Transmodel, mobilityDCAT-AP), maintained by NAPCORE for National Access Points. Overlaps this list for NeTEx, SIRI and GTFS tools such as MOTIS, Transitous and OpenTripPlanner.

## [Nov 26, 2026](/content/2026/11/26/README.md)

### GTFS Converters / Rust

*   [GTFS to KML Converter](https://www.getroutepress.com/free-tools/gtfs-to-kml) - Free browser tool that converts GTFS shapes and stops into an organized KML for use in Google Earth.

### Proprietary (non-standard) vendor APIs / Rust

*   [TransCAPI](https://www.transcapi.com/) - REST API for Great Britain bus and rail: departures and arrivals with live running (National Rail Darwin, BODS), live vehicles, disruptions matched to a route, and journey planning. Free tier.

### GTFS Based Visualizations / Rust

*   [À portée de tram](https://tram.camilleroux.com/) - Interactive travel-time maps for 25 cities in France, Belgium and Canada: pick a departure and the city is colored by travel time by tram and metro (optionally bus), with isochrones and a detailed itinerary. Times are computed from GTFS timetables (median ride times, waits from headways, branch-aware waits, published transfer times). Open-source [on GitHub (⭐16)](https://github.com/camilleroux/montpellier-temps-transport).

### Agency Tools / General GIS Applications for making transit visualizations

*   [Veodyn (⭐13)](https://github.com/veodyn/veodyn-ce) - An open-source, self-hosted data platform for transit agencies: connectors for GTFS, GTFS Realtime, GBFS, TMDD and NTCIP 1203 feeds, historical capture into ClickHouse, a SQL editor, dashboards, a data catalog, and publishing of GBFS and GTFS Realtime feeds. [Documentation](https://docs.veodyn.com) and [live demo](https://demo.veodyn.com).

## [Nov 19, 2026](/content/2026/11/19/README.md)

### GTFS Realtime Libraries & Demo Apps / Rust

*   [gtfs-realtime-php (⭐0)](https://github.com/FivePaths/gtfs-realtime-php) - PHP bindings generated from the official [GTFS-realtime protocol buffer specification (⭐1.1k)](https://github.com/google/transit/blob/master/gtfs-realtime/proto/gtfs-realtime.proto), kept current with the spec and on a supported `google/protobuf` runtime. Available on [Packagist](https://packagist.org/packages/gtfs-media/gtfs-realtime-php) as a drop-in replacement for `lowa/gtfs-realtime-php`.

## [Nov 12, 2026](/content/2026/11/12/README.md)

### Proprietary (non-standard) vendor APIs / Rust

*   [InfraNode](https://infranode.dev) - Keyless REST (and MCP) API for 84+ German cities. Includes public-transport stops and live departures with real-time delays (DELFI/GTFS, HVV, VGN), alongside weather, air quality, traffic and roadworks. No API key.

## [Nov 11, 2026](/content/2026/11/11/README.md)

### GTFS Realtime Utilities / Rust

*   [GTFS Zone RT Visualizer](https://viz.rt.gtfs.zone) - Static web application to analyze GTFS Realtime feeds. No login needed, fast, and transparent to the specification. Open-source (AGPL-3.0) on [GitHub (⭐1)](https://github.com/gtfs-zone/gtfs-zone-rt-viewer).

### Agency Tools / General GIS Applications for making transit visualizations

*   [GTFS·X](https://www.gtfsx.com/editor) - Fast, free, web-based GTFS editor. GNU licensed ([GitHub (⭐3)](https://github.com/markegge/gtfsx)).

## [Sep 21, 2026](/content/2026/09/21/README.md)

### GTFS Converters / Rust

*   [gtfs-osm-import (⭐30)](https://github.com/Gabboxl/gtfs-osm-import) - Java tool for importing GTFS data into OpenStreetMap, with conflict checks against existing OSM elements.
*   [RoutePress GTFS to GeoJSON Converter](https://www.getroutepress.com/free-tools/gtfs-to-geojson) - Free, easy-to-use browser tool that converts GTFS shapes and stops into GeoJSON for use in ArcGIS, QGIS, and other GIS software. No installation required.

### GTFS Validators / Rust

*   [GTFS.guru](https://gtfs.guru/) - Rust-core GTFS validator that compiles to WebAssembly so feeds can be validated locally in the browser. Also ships desktop apps, a CLI, and Python bindings.

### Web Apps (closed source) / Rust

*   [El Tracker](https://www.el-tracker.com/home) - Realtime tracker for Chicago Transit Authority (CTA) Loop trains.
*   [WMATA Exit Optimizer](https://wmata-exit-optimizer.com/) - Suggests which train car to board for the shortest walk to your destination station's exit on the WMATA Metro.
*   [Transfer Hero](https://transferhero.app/) - Realtime metro trip planning for WMATA that surfaces useful transfers.

## [Sep 18, 2026](/content/2026/09/18/README.md)

### GTFS Data Collection and Maintenance Tools / Rust

*   [Croquis (⭐24)](https://github.com/julian-city/croquis) - An open-source R package and Shiny web application for transit sketch planning and GTFS production and editing. Users can upload an existing GTFS file or rapidly create one from scratch on an interactive map interface.

### GTFS Validators / Rust

*   [GTFS Analyzer (⭐8)](https://github.com/ttezer/gtfs-analyzer) - An open-source, local-first GTFS Schedule validator and quality analyzer written in Rust, available as a browser-based WebAssembly app, a Cargo-installable CLI, a Rust library, an npm SDK, and a CI/CD integration. It supports multilingual reports in Turkish, English, and Japanese, GTFS-JP v3/v4 profile validation, local browser processing without feed uploads, and additional specification, interoperability, accessibility, geographic, service, and operational quality analysis. [Web app](https://ttezer.github.io/gtfs-analyzer/).
*   [tods-validate (⭐6)](https://github.com/ChelseaKR/tods-validate) - A Python validator and GitHub Action for [TODS](https://tods-transit.org/) feeds, the operational overlay to GTFS covering crew runs, deadheads and vehicle assignments. Checks a feed against TODS v2.1.0, cross-checks the companion GTFS, and cites the spec section behind each finding. Also runs entirely in the browser via WebAssembly, so non-public operational data is not uploaded.

### Web Apps (closed source) / Rust

*   [Bus RT Insights](https://busrtinsights.com) - Web-based transit analytics platform that turns GTFS and GTFS-Realtime data into automated KPIs, service delivery analysis, load profiles, and interactive maps and dashboards for any agency that has GTFS and GTFS-RT publicly available.
*   [haltestelle.net](https://haltestelle.net) - Live departure boards for every stop in Germany's VRR and VRS transit networks (Rhine-Ruhr / Rhine-Sieg, NRW), powered by the TRIAS realtime interface. Also shows live vehicle positions along each line and real-time elevator/escalator status — runs entirely in the browser, no app needed.

## [Jul 25, 2026](/content/2026/07/25/README.md)

### Hardware / Rust

*   [CharlieBoard (⭐44)](https://github.com/tomunderwood99/CharlieBoard) - Open-source MBTA display using WS2812B LEDs on a Raspberry Pi Zero 2W, with real-time vehicle positions, geographically accurate PCB map, and a web control interface.

### Related lists / General GIS Applications for making transit visualizations

*   [awesome-europe (⭐158)](https://github.com/GeiserX/awesome-europe#transport-and-mobility) - Curated list of open source projects for the EU / EEA, with a transport and mobility section that overlaps this list (HAFAS, NeTEx, ETCS, SIRI, Transitous, OpenTripPlanner EU deployments).

## [Jul 24, 2026](/content/2026/07/24/README.md)

### GTFS Analysis Tools / Rust

*   [GTFS Scorecard (⭐1)](https://github.com/ChelseaKR/gtfs-scorecard) - Daily, open-source GTFS and GTFS-Realtime quality scoring, built on the MobilityData validator, for a curated registry of 2,400+ feed records, virtually all with a published scorecard. Rider-focused fix guidance, agency/program/state-NTD-readiness views, trend history, a read API, pre-publish checks via a GitHub Action, and a paid report bundle for programs supporting many agencies.

### Web Apps (open source) / Rust

*   [Instabus (⭐75)](https://github.com/luqmaan/instabus) - Realtime map of Austin's (CapMetro) public transit. Has no server/backend dependency at all and runs completely on GitHub pages. No longer maintained; the instabus.org domain no longer points at the project.
*   [Is SEPTA Fucked?](https://www.isseptafucked.com/) - Status dashboard for SEPTA (Philadelphia) showing whether Regional Rail, Metro, and bus service is currently disrupted.
*   [Is Metro Burning?](https://ismetroburning.com/) - Similar at-a-glance status board for WMATA (D.C. Metro).
*   Dede - An independent and universal passenger information system (PIS) mapping realtime movement. A [message feed with Vehicle Position entities](https://codeberg.org/dancingCycle/dede-obc-adapter) in the GTFS-Realtime format or the Dede app can be used as data source/ as provider to the [Dede server](https://codeberg.org/dancingCycle/dede-server). The result is presented either on the [Dede web front end](https://codeberg.org/dancingCycle/dede-front-end) or [Dede display](https://codeberg.org/dancingCycle/dede-display).

## [Jul 21, 2026](/content/2026/07/21/README.md)

### GTFS Data Collection and Maintenance Tools / Rust

*   [Ohtli](https://ohtli.codeandomexico.org/). Free-access tool for creating and managing GTFS transit data, especially for cities where public transport information still exists mostly as operational knowledge instead of structured digital systems. Built around OpenStreetMap, it helps map routes, stops, and service patterns quickly, turning fragmented information into standardized transit feeds that can be used by maps, trip planners, and rider information systems.

### Crowdsourced transit data / Rust

*   [Hub de Datos de Transporte Público en México](https://github.com/MobilityData/awesome-transit/blob/master/README.md/hdtp.codeandomexico.org/). An open platform created by Codeando México to help Mexican and Latin America cities publish standardized public transport data. Through GTFS feeds, mapping workflows, and open methodologies, the project turns fragmented transit information into reusable digital infrastructure that can power trip planners, accessibility tools, research, and mobility analysis.

### Web Apps (open source) / Rust

*   [BUS DATA](https://pinniped.page/projects/bus-data) - Visual bus tracker for London Transit (London, Ontario, Canada) with extra facts and figures. Source [on GitHub (⭐9)](https://github.com/ObsidianSeal/pinniped.page).

### Web Apps (closed source) / Rust

*   [Amtraker](https://amtraker.com/) - Live tracker for Amtrak trains across the US, with route maps and station ETAs.

### Transit Map Aggregation / General GIS Applications for making transit visualizations

*   [TrainRouter](https://trainrouter.com/) - Interactive world atlas of 744 notable train routes (high-speed, scenic and night trains) with facts and photos for each route; the underlying data is open (CC BY 4.0).

## [May 12, 2026](/content/2026/05/12/README.md)

### GTFS Analysis Tools / Rust

*   [Trak.Tools (⭐0)](https://github.com/SparksTheFolf/trak.tools) - Alows viewing raw GTFS data on a select scale to further enhance visual data editing and easier viewing.

### Native Apps (open source) / Rust

*   [Home Assistant (⭐93k)](https://github.com/home-assistant/core/tree/dev/homeassistant/components/gtfs) The General Transit Feed Specification (GTFS) integration was introduced in Home Assistant 0.17, and it's used by 70 active installations.

## [May 09, 2026](/content/2026/05/09/README.md)

### GTFS Realtime Utilities / Rust

*   [gtfs-mcp (⭐4)](https://github.com/jdamcd/gtfs-mcp) - Experimental MCP (Model Context Protocol) server enabling LLMs to query GTFS schedule and GTFS-RT data, for answering transit questions or running analysis.

### Native Apps (open source) / Rust

*   [Arrivals KMP (⭐18)](https://github.com/jdamcd/arrivals-kmp) - Kotlin Multiplatform live transit arrivals app with macOS toolbar, CLI, and desktop targets. Supports e.g. MTA, TfL, UK National Rail, or any GTFS-RT feed.

### Hardware / Rust

*   [Arrivals LED (⭐2)](https://github.com/jdamcd/arrivals-led) - Python renderer that drives a 128×32 HUB75 LED matrix on a Raspberry Pi to display live transit arrivals.

### GTFS Based Visualizations / Rust

*   [Pantograph](https://pantographapp.com) - A way to explore a transit system in real time.

## [May 08, 2026](/content/2026/05/08/README.md)

### GTFS Validators / Rust

*   [gtfs-validator-metrics-service (⭐2)](https://github.com/mobidata-bw/gtfs-validator-metrics-service) - Validates GTFS Schedule datasets using MobilityData's GTFS-Validator and exposes the results as Prometheus/OpenTelemetry metrics.

### GTFS Based Visualizations / Rust

*   [GTFS City (⭐11)](https://github.com/ttezer/gtfs-city) - Open-source GTFS visualization and analysis tool with trip simulation, isochrone analysis, heatmaps, stop connectivity, and route planning.

## [May 07, 2026](/content/2026/05/07/README.md)

### GTFS Data Collection and Maintenance Tools / Rust

*   [GTFS Express](https://gtfsexpress.com) - Browser app to validate, fix and re-export GTFS feeds end to end. Validate with [MobilityData's canonical validator (⭐435)](https://github.com/MobilityData/gtfs-validator), then fix findings in place: edit every table (point edits in the UI, bulk edits via a SQL console or a natural-language AI), reshape route geometry on a map with Shape Studio (OSRM snap-to-road), and have the AI repair assistant draft a fix, preview the rows it changes, apply it transactionally and re-validate. Full Schedule spec plus Fares v1/v2 and GTFS-Flex, feed-to-feed diff, 8 languages. Open source, AGPL-3.0: [source (⭐0)](https://github.com/Weyland-Binary/gtfs-express).

## [May 05, 2026](/content/2026/05/05/README.md)

### GTFS Courses

*   [MobilityData - "Understanding GTFS: An intro and overview"](https://www.youtube.com/watch?v=SDz2460AjNo) - Video provides an overview of of the General Transit Feed Specification (GTFS) and why it is useful for transit agencies, riders, and policymakers.

### Pilot or development stage / Rust

*   [NCHRP 08-119](http://apps.trb.org/cmsfeed/TRBNetProjectDisplay.asp?ProjectID=4543) - The objective of this research is to develop standards and/or guidance to be used and adopted by the transportation community in collecting, managing, and sharing static and real-time data for transportation planning and operations.
*   [TCRP G-16](http://apps.trb.org/cmsfeed/TRBNetProjectDisplay.asp?ProjectID=4120) - The objective of this research is to develop technical specifications for transactional data for entities involved in the provision of demand-responsive transportation.  Expected completion date is late 2018.

### Transit Map Aggregation / General GIS Applications for making transit visualizations

*   [gbfs R package (⭐37)](https://github.com/simonpcouch/gbfs) - Functions to interface with GBFS feeds in R, allowing users to save and accumulate tidy .rds datasets for specified cities/bikeshare programs.

## [May 01, 2026](/content/2026/05/01/README.md)

### GTFS Libraries / DuckDB

*   [gtfs-via-duckdb (⭐9)](https://github.com/public-transport/gtfs-via-duckdb) – Analyse GTFS Schedule data by importing it into a DuckDB database.

### GTFS Analysis Tools / Rust

*   [City2Graph (⭐2.1k)](https://github.com/c2g-dev/city2graph) - A Python library for converting GTFS data into graph representations for network analysis and Graph Neural Networks (GNNs). Supports loading GTFS feeds, constructing transit graphs, network centrality analysis, and isochrone-based accessibility analysis on multimodal (street + transit) networks. [See resource](https://city2graph.net/latest/examples/gtfs.html)

### Web Apps (open source) / Rust

*   [MOTIS](https://motis-project.org) - Web UI for the MOTIS mobility platform (routing, geocoding, live transit map, etc.).

### SDKs / Rust

*   [motis-client](https://www.npmjs.com/package/@motis-project/motis-client) - MOTIS API TypeScript client
*   [motis-java-client (⭐3)](https://github.com/bileto/motis-java-client) - MOTIS API Java client
*   [motis-fptf-client](https://www.npmjs.com/package/@motis-project/motis-fptf-client) - A [Friendly Public Transport Format (FPTF) (⭐142)](https://github.com/public-transport/friendly-public-transport-format) client for [MOTIS (⭐636)](https://github.com/motis-project/motis) that is a drop-in replacement for [hafas-client (⭐372)](https://github.com/public-transport/hafas-client/) and/or [db-vendo-client (⭐209)](https://github.com/public-transport/db-vendo-client/).

### GTFS Based Visualizations / Rust

*   [MOTIS](https://motis-project.org/) - Intermodal Mobility Information System, global server run by [Transitous.org community](https://transitous.org)

## [Apr 02, 2026](/content/2026/04/02/README.md)

### GTFS Based Visualizations / Rust

*   [TransitLens](https://transit-lens.com/gtfs-map-viewer/) - Browser-based GTFS viewer for visualizing routes, stops, and shapes on an interactive map. Includes service calendar analysis, structured data tables, and GeoJSON/KML overlay support. No setup required.

## [Feb 08, 2026](/content/2026/02/08/README.md)

### GTFS Libraries / R

*   [mobdb (⭐9)](https://github.com/jasonad123/mobdb) - R functions to search, discover, and access transit feed data from the [Mobility Database](https://mobilitydatabase.org/).

## [Jan 06, 2026](/content/2026/01/06/README.md)

### GTFS Data Collection and Maintenance Tools / Rust

*   [Data-Tools Server (⭐53)](https://github.com/ibi-group/datatools-server) - Server for IBI's GTFS data management platform.
*   [Uttu (⭐7)](https://github.com/entur/uttu) - Back-end for Nplan, a simple timetable editor.

### Agency Tools / General GIS Applications for making transit visualizations

*   [Remix by Via](https://ridewithvia.com/solutions/remix) - A webapp that lets transit agencies easily plan routes.

## [Dec 02, 2025](/content/2025/12/02/README.md)

### GTFS Data Collection and Maintenance Tools / Rust

*   [GTFS Studio](https://gtfs.studio) - Online editor for GTFS feeds

## [Nov 24, 2025](/content/2025/11/24/README.md)

### GTFS Converters / Rust

*   [OSMTracker](https://wiki.openstreetmap.org/wiki/OSMTracker_\(Android\)) - OSMTracker is an offline GPS tracking app designed for collecting Points of Interest (POIs) and recording GPX tracks for collaborative use.

### Pilot or development stage / Rust

*   [OpenStop](https://wiki.openstreetmap.org/wiki/OpenStop) - OpenStop is a free app to add information about barriers and other accessibility properties of public transport stops to OpenStreetMap.
*   [JOSM Plugins - PT Assistant](https://wiki.openstreetmap.org/wiki/JOSM/Plugins/PT_Assistant) - The plugin validates public transport routes against a set of criteria and, where possible, suggests ways to fix them.
*   [JOSM Validator Rules](https://josm.openstreetmap.de/wiki/Rules) - The JOSM validator (Tag checker) can be customized with different rules based on MapCSS.
*   [OSM Relatify](https://wiki.openstreetmap.org/wiki/Relatify) - OSM Relatify is a tool that simplifies the process of maintaining public transport relations.
*   [OpenStreetMap Route Editor](https://osm-simple-route-editor.kyle.kiwi/) - A tool for efficiently editing Route Relations in OpenStreetMap - OSM
*   [Prism (⭐8)](https://github.com/Jungle-Bus/prism) - Prism is a tool to extract public transport data from OpenStreetMap.
*   [Open Street Map Public Transport Parser (⭐9)](https://github.com/cualbondi/osmptparser) - Open Street Map Public Transport Parser
*   [Sketch Line](http://www.overpass-api.de/public_transport.html) - A tool to create transport diagram out of OSM data.

### Software for Creating APIs / Rust

*   [Iran Railway-Trains (⭐16)](https://github.com/keyone2693/IRTrainDotNet) - Iran Railway-Trains (Raja-Fadak-Safir) all in one package for DotNet (Api-WebService)

### Web Apps (open source) / Rust

*   [OsmAnd](https://wiki.openstreetmap.org/wiki/OsmAnd) - OsmAnd is a GPS Navigation and map application that runs on many Android and iOS smartphones and tablets, featuring optional offline maps and turn by...

### GTFS Based Visualizations / Rust

*   [Local Transit](https://www.localtransit.app) - Map visualization of public transit frequency, created using QGIS.
*   [QGIS - GTFS plugins](https://plugins.qgis.org/search/?q=gtfs) - List of plugins for GTFS in QGIS

### Transit Map Aggregation / General GIS Applications for making transit visualizations

*   [Openptmap](https://wiki.openstreetmap.org/wiki/Openptmap) - openptmap shows public transport lines.
*   [OSMTransportViewer](https://gileri.github.io/OSMTransportViewer/) - Use OSM Overpass API to get network data
*   [PTMap](https://ptmap.plepe.at/#lat=48.20200\&lon=16.33800\&zoom=15) - The PTMap shows public transport routes as they are entered to the OpenStreetMap.
*   [Unroll](https://jungle-bus.github.io/unroll/) - Public transport routes
*   [Jungle Bus Map](https://jungle-bus.github.io/map/#15/48.8584/2.34846) - A webmap for viewing transport stop deails in OpenStreetMap.
*   [AccraMobile3](https://wiki.openstreetmap.org/wiki/AccraMobile3) - Accra Mobile 3 is a project launched in July 2017 to map all the Tro tro lines of Accra, Ghana for the Department of Transport (DoT) of Accra...
*   [OpenStationMap](https://openstationmap.org/#17/52.51022/13.43477/8.8/55) - Displays indoors of public transport stations (including rails and platforms).

### Local and regional groups / General GIS Applications for making transit visualizations

*   [Open Train Community (⭐25)](https://github.com/hasadna/OpenTrainCommunity) - Opentrain repository for community data analysis of Israel Railways train delay data.

## [Jul 14, 2025](/content/2025/07/14/README.md)

### Proprietary (non-standard) vendor APIs / Rust

*   [TripGo API](https://developer.tripgo.com) - REST API for multi-modal journey planning and real-time data by [SkedGo](https://skedgo.com).

### Native Apps (open source) / Rust

*   [KDE Itinerary](https://apps.kde.org/itinerary/) - App (Desktop and Android) for planning trips. It can find public transport routes, store them offline, add events to your trips, see the floor plan of train stations, and much more. [Souce Code](https://invent.kde.org/pim/itinerary), [GitHub (⭐69)](https://github.com/KDE/itinerary)

### Native Apps (closed source) / Rust

*   [TripGo](https://tripgo.com/)

### SDKs / Rust

*   [SkedGo's TripKit SDKs](https://developer.tripgo.com) - Open source SDKs for Android, iOS and React for accessing [SkedGo](https://skedgo.com)'s TripGo API, including trip planning UI components.

### Transit Map Creation / Rust

*   [loom (⭐319)](https://github.com/ad-freiburg/loom) - Software suite for the automated generation of geographically correct or schematic transit maps.

### Agency Tools / General GIS Applications for making transit visualizations

*   [RideSheet](https://docs.ridesheet.org) – A simple, spreadsheet-based tool for small demand-responsive transportation (DRT) services.

## [May 22, 2025](/content/2025/05/22/README.md)

### SDKs / Rust

*   [KPublicTransport](https://invent.kde.org/libraries/kpublictransport) - A C++ library for accessing realtime public transport data and for performing public transport journey queries.

## [May 16, 2025](/content/2025/05/16/README.md)

### Native Apps (closed source) / Rust

*   [ÖPNV Navigator](https://navigatorapp.net/)

### SDKs / Rust

*   [TripKit (⭐110)](https://github.com/alexander-albers/tripkit) - TripKit is a Swift-library to get data from public transport providers.

## [Apr 08, 2025](/content/2025/04/08/README.md)

### GTFS Validators / Rust

*   [gtfsclean (⭐20)](https://github.com/public-transport/gtfsclean) - A tool for checking, sanitizing, and minimizing GTFS feeds. Fork of gtfstidy, with some additional fixes that haven't been merged upstream yet.

### GTFS Realtime Convertors / Rust

*   [SIRI to GTFS-realtime (⭐13)](https://github.com/OneBusAway/onebusaway-gtfs-realtime-from-siri-cli) - A Java-based command-line utility to convert from the [SIRI format](https://www.siri.org.uk/) to GTFS-realtime

## [Jan 31, 2025](/content/2025/01/31/README.md)

### GTFS Libraries / Rust

*   [gtfs-structure (⭐78)](https://github.com/rust-transit/gtfs-structure) - This crates provides GTFS structures and helpers to read GTFS archives.

### GTFS Realtime Libraries & Demo Apps / Rust

*   [gtfs-rt](https://crates.io/crates/gtfs-rt) - Rust crate to read, write, and manipulate GTFS-Realtime data

## [Jan 22, 2025](/content/2025/01/22/README.md)

### GTFS Libraries / Python

*   [TransitGPT (⭐38)](https://github.com/UTEL-UIUC/TransitGPT) - TransitGPT is a Generative AI-powered chatbot that enables transit enthusiasts to access and analyze General Transit Feed Specification (GTFS) data through natural language instructions.

### GTFS Converters / Rust

*   [Chouette](https://enroute.atlassian.net/wiki/spaces/PUBLIC/pages/539426886/Chouette+Convert) - Converts between French-Transmodel [NeTEX](https://transmodel-cen.eu/index.php/netex/) and GTFS.

### GTFS Data Collection and Maintenance Tools / Rust

*   [Chouette SaaS](https://bitbucket.org/enroute-mobi/chouette-core) - Tool to generate GTFS Schedule data
*   [Ara SaaS](https://bitbucket.org/enroute-mobi/ara) - Tool to generate GTFS Realtime data.
*   [Amarillo (⭐11)](https://github.com/mfdz/amarillo) - Aggregates and enhances carpooling-offers and publishes them as GTFS(-RT)

### GTFS Realtime (and Other Real-time API) Archival Tools / Rust

*   [Transi](https://gitlab.com/cutr-at-usf/transi) - A Cloud-native GTFS-RT/GTFS archiving system.
*   [GTFS-Realtime-Capsule (⭐16)](https://github.com/tsdataclinic/gtfs-realtime-capsule) - A command-line tool that scrapes, normalizes, and archives real-time public transit data.
*   [gtfsdb\_realtime (⭐13)](https://github.com/OpenTransitTools/gtfsdb_realtime) - Real-time GTFS database loader and ORM library

### Transit agency data archives / Rust

*   [Bus Observatory API](https://api.busobservatory.org/) - Public archive of real-time data on vehicle movements and status, collected from transit systems around the world.

### GTFS Based Visualizations / Rust

*   [BusGraphs Access Analyzer](https://gitlab.com/publictransitanalytics-pub/readme) - Web application for measuring the access provided by real and hypothetical fixed-route public transit networks, and visualizing and decomposing this access in variety of ways.
*   [GTFS Viz 🚉 (⭐56)](https://github.com/gabrielAHN/gtfs-viz) - A web app that visualizes GTFS Data on the browser at scale without a backend on the client side using [duckdb-wasm 🦆](https://duckdb.org/docs/api/wasm/overview.html).

## [Oct 16, 2024](/content/2024/10/16/README.md)

### GTFS Data Collection and Maintenance Tools / Rust

*   [AddTransit](https://addtransit.com/gtfs-transit-file.php) - SaaS (Software as a Service) platform to create, edit and publish schedules in GTFS format.

## [Oct 02, 2024](/content/2024/10/02/README.md)

### GTFS Data Collection and Maintenance Tools / Rust

*   [GTFS Diff](https://transport.data.gouv.fr/tools/gtfs_diff) - GTFS Diff is a specification created by transport.data.gouv.fr and aims at providing a simple and unified way to express differences between GTFS files.
*   [Swiftly](https://goswift.ly/) - Tool generate realtime transit data.

### SIRI / Rust

*   [BISON](https://bison.dova.nu/standaarden/nederlands-siri-profiel) - Netherlands implementation of SIRI.

### Widely adopted / Rust

*   [APDS](https://www.allianceforparkingdatastandards.org/) - Alliance for Parking Data Standards: formed by the [International Parking Institute (IPI)](https://www.parking.org/), the [British Parking Association (BPA)](http://www.britishparking.co.uk/), and the [European Parking Association (EPA)](http://www.europeanparking.eu/). APDS is a not-for-profit organization with the mission to develop, promote, manage, and maintain a uniform global standard that will allow organizations to share parking data across platforms worldwide.
*   [DATEX](https://datex2.eu/) - EU data standard for road traffic and travel information.
*   [GBFS](https://gbfs.org/) - General Bikeshare Feed Specification: open data standard for real-time information about bikeshare, scootershare, mopedshare, and carshare.
*   [MDS (⭐754)](https://github.com/openmobilityfoundation/mobility-data-specification) - Mobility Data Specification: A format to implement realtime data sharing, measurement and regulation for municipalities and mobility as a service providers. It is meant to ensure that governments have the ability to enforce, evaluate and manage providers. Maintained by the [Open Mobility Foundation](https://www.openmobilityfoundation.org/).
*   [TODS](https://ods.calitp.org/) - Transit Operational Data Standard: standard format for representing transit schedules used by drivers, dispatchers, and planners to carry out transit operations.
*   [TOMP (⭐113)](https://github.com/TOMP-WG/TOMP-API) - Transport Operator Mobility-as-a-service Provider API: API standard for use by transport operators and mobility-as-a-service providers for operator discovery, trip planning, end user interaction, booking, and payment.

### Pilot or development stage / Rust

*   [GMNS (⭐136)](https://github.com/zephyr-data-specs/GMNS) - General Modeling Network Specification: A format for sharing routable road network files designed to be used in multi-modal static and dynamic transportation planning and operations models. Volpe/FHWA partnership with Zephyr Foundation.
*   [GTNS](https://zephyrtransport.org/trb17projects/7-general-travel-network-specification/) - General Travel Network Specification: A planned data specification for sharing travel demand model networks.
*   [IXSI (⭐2)](https://github.com/RWTH-i5-IDSG/ixsi) -  interface for exchanging information between a travel information system and a sharing system (carshare, bikeshare).
*   [MTLFS (⭐10)](https://github.com/vta/Managed-and-Tolled-Lanes-Feed-Specification) - Managed and Tolled Lanes Feed Specification: Proposal for a schema that comprise the Managed and Tolled Lanes Tolling Feed Specification (MTLFS) and defines the fields used in all of those files developed by [Santa Clara Valley Transportation Authority](http://www.vta.org/).
*   [MaaS API (⭐17)](https://github.com/maasglobal/maas-tsp-api/blob/master/specs/Booking.md) - A set of open documents and test suite that defines a MaaS-compatible API.
*   [OJP (⭐41)](https://github.com/VDVde/OJP) - Open Journey Planner.
*   [OSDM (⭐95)](https://github.com/UnionInternationalCheminsdeFer/OSDM) - Open Sales and Distribution Model: Aims to substantially simplify the booking process for customers of rail trips and to lower complexity and distribution costs for distributors and railway carriers. Contains a specification of an offline model and on-line API. Maintained by the [International Union of Railways (UIC)](https://github.com/UnionInternationalCheminsdeFer).
*   [TIDES (⭐67)](https://github.com/TIDES-transit/TIDES) -  Transit ITS Data Exchange Specification (TIDES) is a proposed effort to create standard data structures, APIs, and data management tools for historical transit ITS data including AVL, APC and AFC Data.

### Native Apps (open source) / Rust

*   [Next Train - Connecticut (⭐1)](https://github.com/data-creative/NextTrainCT) - A React-native mobile app for searching train schedules published by the Shore Line East transit agency in Connecticut. Relies on a deployment of the [Next Train API (⭐6)](https://github.com/data-creative/next-train-api).

### Agency Tools / General GIS Applications for making transit visualizations

*   [Next Train API (⭐6)](https://github.com/data-creative/next-train-api) - Serves any GTFS feed as a JSON API. Transit agencies and developers alike can deploy the open source code to their own Heroku server.

## [Oct 01, 2024](/content/2024/10/01/README.md)

### Web Apps (open source) / Rust

*   [1-Click](\[http://camsys.software/products/1-click]\(https://github.com/camsys/oneclick\)) - A virtual “trip aggregator” that assembles information on a wide variety of available modes: public transit, private, rail, rideshare, carpool, volunteer, paratransit, and walking and biking.

### Web Apps (closed source) / Rust

*   [DC MetroHero](https://dcmetrohero.net) - Realtime vehicle position and arrivals and departure information for the Washington, D.C. region's WMATA Metrorail and Metrobus systems. WebApp, Android, and iOS apps avaliable.

### GTFS Based Visualizations / Rust

*   [Simple Transit Map](\[https://transit.chat/simple-transit-map]\(https://github.com/ioTransit/simple-transit-map\)) - An online example of how to host and update a webmap.

### Agency Tools / General GIS Applications for making transit visualizations

*   [TransAM](\[http://camsys.software/products/transam]\(https://github.com/camsys/transam_core\)) - An open-source asset management platform for public transportation agencies.

### Community / General GIS Applications for making transit visualizations

*   OneBusAway
    *   [OneBusAway Developers mailing list](http://groups.google.com/group/onebusaway-developers)
    *   [OneBusAway API mailing list](http://groups.google.com/group/onebusaway-api)

### Academic papers / General GIS Applications for making transit visualizations

*   [Kay et al. - "When(ish) is my bus? User-centered Visualizations of Uncertainty in Everyday, Mobile Predictive Systems"](https://www.mjskay.com/papers/chi_2016_uncertain_bus.pdf) - Paper attempts to answr the question of "how do we communicate uncertainty in transit predictions?" Explains the problem, existing solutions and designs a [better interface for letting users know when to arrive at the bus stop (⭐45)](https://github.com/mjskay/when-ish-is-my-bus/blob/master/quantile-dotplots.md#quantile-dotplots).

## [Sep 27, 2024](/content/2024/09/27/README.md)

### GTFS Courses

*   [ArcGIS - Introduction to GTFS](https://www.youtube.com/watch?v=8OQKHhu1VgQ\&t=148s)

### GTFS Consumer App Guidance

*   [Transit app Guidelines for Producing GTFS Static Data](https://resources.transitapp.com/article/458-guidelines-for-producing-gtfs-static-data-for-transit) - Additional Transit app-specific documentation of GTFS.
*   [Bing Maps Transit - Add your transit data to Bing Maps](https://www.bing.com/maps/transitcontentproviders) - Additional Bing-specific documentation of GTFS.
*   [Yandex Maps - Transport integration](https://yandex.ru/support/m-maps/transport.html?lang=en#connect-display) - Additional Yandex-specific documentation of GTFS.

### GTFS Converters / Rust

*   [Transporter-Project transxchange-to-gtfs (⭐3)](https://github.com/Transporter-Project/transxchange-to-gtfs) TransXChange to GTFS converter written in Objective-C.
*   [TXC TransXChange publisher (UK Department for Transport)](https://www.gov.uk/government/publications/transxchange-publisher) - The TXC TransXChange publisher is a standalone software tool that can be used to publish TransXChange compliant XML documents in a format that’s easy to read and print.

## [Sep 26, 2024](/content/2024/09/26/README.md)

### GTFS Analysis Tools / Rust

*   [GTFS Display](https://codeberg.org/dancingCycle/gtfs-display) - Analyse, monitor and maintain GTFS data ([Example instances](https://www.swingbe.de/activity/gtfs-display/)).

### GTFS Validators / Rust

*   [gtfs-accessiblity-validator (⭐2)](https://github.com/BlinkTagInc/gtfs-accessibility-validator) - Validates the presence of accessiblity-related fields and files in a GTFS file. Can be a command line tool or node.js package.

### GTFS Realtime Utilities / Rust

*   [GTFS Realtime Display](https://codeberg.org/dancingCycle/gtfs-rt-display) - Analyse, monitor and maintain GTFS Realtime data. [Example instances](https://www.swingbe.de/activity/gtfs-rt-display/)

### Software for Creating APIs / Rust

*   [Transitous](https://transitous.org) - Community-run free and open public transport routing service.

### Web Apps (open source) / Rust

*   [Catenary Maps](https://catenarymaps.org) - Realtime and Schedule global public transport map and navigation software, written in Rust and Svelte.

### Web Apps (closed source) / Rust

*   [TransSee](https://www.transsee.ca/) - Real-time transit predictions based on actual travel times, vehicle locations, schedules and maps. Premium gives you access to a detailed history of schedules, vehicle locations, stop arrivals, schedule adherance, charts and graphs. For an additional fee custom queries can be run on this data.

### Transit Map Creation / Rust

*   [MetroDreamin'](https://metrodreamin.com/explore) - A modern, open source software that allows users to create, save, like, and share interactive transit maps with agents.

### Agency Tools / General GIS Applications for making transit visualizations

*   [PTV Lines](https://www.ptvgroup.com/en/products/ptv-lines) - A cloud-based public transport software for line planning and public transport service optimisation

## [Jul 07, 2024](/content/2024/07/07/README.md)

### GTFS Data Collection and Maintenance Tools / Rust

*   [Spare GTFS-Flex Builder](https://sparelabs.com/en/spare-gtfs-flex-builder) - A free tool that helps transit agencies easily create, manage, and export their transportation data in GTFS-Flex format.

## [May 10, 2024](/content/2024/05/10/README.md)

### GTFS Converters / Rust

*   [gtfs-parser (⭐6)](https://github.com/ioTransit/gtfs-parser) - The GTFS-PARSER library is a library to allow javascript to parse gtfs and create geojson on client or server.

### GTFS Analysis Tools / Rust

*   [transit-intensity (⭐3)](https://github.com/ioTransit/transit-intensity) - A simple project for measuring transit intensity written in Go.

### Software for Creating APIs / Rust

*   [Simple Transit Api (⭐10)](https://github.com/ioTransit/simple-transit-api) - A simple way to get started with a GTFS api in Golang.

### GTFS Based Visualizations / Rust

*   [gtfs-to-geojson](https://www.transit.chat/gtfs-to-geojson) - A simple online converter for gtfs to geojson with a list of feeds.
*   [Simple Transit Site](https://transit.chat/simple-transit-site) - An online example of how to create a transit website all from your gtfs [on Github (⭐6)](https://github.com/ioTransit/simple-transit-site)

## [Apr 12, 2024](/content/2024/04/12/README.md)

### GTFS Realtime Utilities / Rust

*   [GTFS Realtime Prediction Accuracy metrics](https://docs.google.com/document/d/1-AOtPaEViMcY6B5uTAYj7oVkwry3LfAQJg3ihSRTVoU/edit#heading=h.j27shba7rlk6) - Useful Performance Metrics for GTFS-Realtime.

## [Apr 06, 2024](/content/2024/04/06/README.md)

### GTFS Data Collection and Maintenance Tools / Rust

*   [IBI Data Tools Infra (⭐5)](https://github.com/cal-itp/ibi-datatools-infra) - A tool to quickly setup and run a local instance of the above IBI Data Tools project.

## [Mar 22, 2024](/content/2024/03/22/README.md)

### GTFS

*   [GTFS.org](https://gtfs.org) official documentation site for the General Transit Feed Specification.

### GTFS Consumer App Guidance

*   [Google Transit Developers](https://developers.google.com/transit/gtfs/) - Additional Google-specific documentation of GTFS.

### 3rd party GTFS URL directories / Rust

*   [The Mobility Database](https://mobilitydatabase.org/) - JSON and CSV files [on GitHub (⭐355)](https://github.com/MobilityData/mobility-database-catalogs) that is a repository of 2000+ mobility datasets across the world. Contains contents of OpenMobilityData/TransitFeeds.com.

### Local and regional groups / General GIS Applications for making transit visualizations

*   [German Open Transport Data Quality Meetup (⭐54)](https://github.com/transportkollektiv/meetup/wiki) - Bimonthly online meetup of the German-speaking open transport community dedicated to data quality.

## [Mar 06, 2024](/content/2024/03/06/README.md)

### GTFS Libraries / R

*   [r-transit](https://github.com/r-transit) - Collection of tools for GTFS in R.

### Software for Creating APIs / Rust

*   [Mobroute](http://sr.ht/~mil/mobroute) - Mobroute is a general purpose FOSS public transportation router (e.g. trip planner) Go library and CLI that works by directly ingesting timetable (GTFS) data from transit agencies themselves (sourced from the [Mobility Database](https://database.mobilitydata.org/)). It can be used to quickly run & test routing requests based on GTFS data on your device (via its CLI) or it can be embedded as a library to add GTFS routing to existing navigation apps.

### Web Apps (open source) / Rust

*   [Cadê Meu Busão](https://tarifazerobh.org/cade-meu-busao/) - Realtime tracking transit buses from Belo Horizonte, Brazil. Open-source on [GitHub (⭐9)](https://github.com/tarifazero/monitoramento).

### Native Apps (open source) / Rust

*   [Transito](http://git.sr.ht/~mil/transito) - FOSS data-provider-agnostic public transportation app that let's you route between locations using openly available public GTFS feeds (sourced from the [Mobility Database](https://database.mobilitydata.org/)). Utilizing the [Mobroute Go API](http://sr.ht/~mil/mobroute), the Transito app lets you performs routing calculations right on your phone. Cross-platform app currently supporting Android & Linux.

## [Feb 10, 2024](/content/2024/02/10/README.md)

### GTFS Realtime Convertors / Rust

*   [TransitClock](https://thetransitclock.github.io/) - Java application that can consume raw vehicle positions and generate prediction times in formats such as GTFS-realtime.  Formerly known as "Transitime".

## [Jan 18, 2024](/content/2024/01/18/README.md)

### GTFS Analysis Tools / Rust

*   [PTNA](https://wiki.openstreetmap.org/wiki/Public_Transport_Network_Analysis) - Public Transit Nework Analysis is a open source system for finding and aggregating information about public transportation lines mapped in OSM.

## [Jan 16, 2024](/content/2024/01/16/README.md)

### Hardware / Rust

*   [Train departure Display (⭐344)](https://github.com/chrisys/train-departure-display) - A replica, near real-time, miniature UK railway station train departure sign based upon a Raspberry Pi Zer0.

### Transit Map Creation / Rust

*   [Brand New Subway](https://jpwright.github.io/subway/) - An interactive transportation planning game that lets players alter the NYC subway system to their heart's content.
*   [BENO Metro Mapm Creator](https://beno.uk/metromapcreator/#) - A very old fashioned but classic transit map creator.
*   [Tennessine Metro Designer](https://tennessine.co.uk/metro/) - A modern and aesthetically pleasing transit map designer.
*   [Metro Map Maker](https://metromapmaker.com/)   - An open source and simple metro map maker software.
*   [Rail Map Generators](https://wongchito.github.io/RailMapGenerator) - Tool for generating railway maps and information panels in the styles of various cities' public transportation systems.
*   [MetroSets](https://metrosets.ac.tuwien.ac.at/) - A flexible web tool to visualize set systems using the metro map metaphor. Based on this [paper](https://www.computer.org/csdl/journal/tg/2021/02/09224192/1nV7Me0F3Lq)

### Transit Map Creation / General Drawing Applications for making transit visualizations

*   [Adobe illustrator](https://www.adobe.com/ca/products/illustrator.html) - The industry-leading vector graphics software (requres membership plan).
*   [Inkscape](https://inkscape.org/) - A free desgn tool similar to Adobe Illustrator.

### Transit Map Creation / General GIS Applications for making transit visualizations

*   [Felt](https://felt.com/) - An aestically pleasing Modern GIS software.
*   [Google Mymaps](https://www.google.ca/maps/about/mymaps/) - Create and share custom maps with Google My Maps.
*   [Google Earth](https://www.google.com/earth/about/) - Create and share custom maps with one of the the world's most detailed statelite applications.

### Transit Map Aggregation / General GIS Applications for making transit visualizations

*   [UrbanRail.Net](http://www.urbanrail.net/) - Worldwide reference map of urban rail transport (metros,trams,commuter rail) with detailed and up-to-date information.
*   [OpenRailwayMap](https://www.openrailwaymap.org/) - Worldwide map of railways using OpenStreetMap data.
*   [AllRailMap](https://www.allrailmap.com/) - Another worldwide map of railways using OpenStreetMap data.
*   [European Railway Atlas](https://europeanrailwayatlas.com/) -  A reference book of European railway maps that is available for purchase.
*   [Rail Transit Maps](http://www-personal.umich.edu/~yopopov/rrt/railroadmaps/) - A collection of railway maps covering Europe (especially Russia).
*   [Tramscale](https://alexander.co.tz/tramscale/) - Website outlining maps showing the scales of tram systems around the world.
*   [Timelines](https://alexander.co.tz/timelines/) - Compare the timelines of Rapid Transit Projects around the world.
*   [Metrolinemap](https://www.metrolinemap.com/) - Interactive Maps of the world's Metro systems.
*   [Metrocyclopaedia](https://blog.csaladen.es/metro/ ) - 3d maps of metro systems across the world (uses data from Metrolinemap).
*   [RailFansCanada](https://map.railfans.ca/) - Interactive System Map detailing the  the present and future of different urban rail systems in Canada.
*   [North American Transit](https://www.google.com/maps/d/u/0/viewer?mid=1GAXiiEp8a62LvZNDueYN76NPTCoUxvdx\&ll=43.71257881237152%2C-79.385523993394\&z=11) - Map of all Passenger Rail in North America including (intercity rail, metros, trams and tourist lines)
*   [Intercity Rail map](https://asm.transitdocs.com/) - Map of the real time location and schedule information for  Amtrak and Via trains
*   [Indian Railways Map](https://indiarailinfo.com/atlas) - Interactive Maps of the Indian Main rail network.
*   [National Rail Network Map](https://www.arcgis.com/apps/mapviewer/index.html?webmap=96ec03e4fc8546bd8a864e39a2c3fc41) - This map shows the extent and ownership of rail lines in the United States, including passenger and freight lines.
*   [Ferrocarta](https://ferrocarta.net/) - A series of maps covering all of the passenger rail networks in Brazil, Canada and France.
*   [Train Lookout](https://trainlookout.com/) - A tool to easily Log, map and share your journeys by train.
*   [Australian Rail Maps](http://www.railmaps.com.au/) -   Detailed Australian railway maps from the national, state and city levels.
*   [Steam Engine "IS"](https://parovoz.com/maps/supermap/) - Maps of railways in the USSR.
*   [Carto.Metro](https://cartometro.com/) - Detailed maps of metro and tram networks of global cities (especially in France).
*   [Railway Stations](https://map.railway-stations.org/) - Photos of Railway Stations across the world.
*   [INAT](https://www.inat.fr/maps/) - Aesthetically pleasing static maps of worldwide metros systems.
*   [Transit Maps](https://transitmap.net/) - Critiques and reviews of the design of transit maps from across the world.
*   [Transit Explorer](https://www.thetransportpolitic.com/transitexplorer/) - A map containing fixed-guideway transit around the world.
*   [Britsh Railways](https://www.merrittcartographic.co.uk/british_railways.html) An interactive map of Great Britain's rail network.
*   [TransitLand Map](https://www.transit.land/map)  - Worldwide map of transit services (which have a GTFS Feed).
*   [DB InfraGO](https://geovdbn.deutschebahn.com/pgv/public/map/isr.xhtml)  - Interactive Map of German Rail infrastructure.
*   [SNCF Carte interactive](https://www.sncf-reseau.com/fr/carte/carte-interactive-reseau-ferre-francais-0) - Interactive Map of French Rail infrastructure.
*   [Project Mapping](https://www.projectmapping.co.uk/index.html) - Schematic maps of UK and worldwide rail networks.
*   [China Railway Map](http://cnrail.geogv.org/enus/about) - An online Interactive map for the passenger railway transportation system of China, presenting station and rail information.
*   [Canadian Rail Atlas](https://rac.jmaponline.net/canadianrailatlas/) - a user-friendly, interactive map of Canada’s nearly 43,000-kilometre railway network.
*   [The Rail Map](https://www.therailmap.com/) - An Interactive Map with Train lines in North America using data from OpenStreetMap.
*   [JR pass](https://www.jrpass.com/map#) - Interactive Map of Mainline Rail in Japan.

## [Nov 10, 2023](/content/2023/11/10/README.md)

### GTFS Libraries / Python

*   [gtfs\_functions (⭐141)](https://github.com/Bondify/gtfs_functions) - Python package with useful functions to create geo-spatial visualizations from GTFS feeds.

## [Nov 03, 2023](/content/2023/11/03/README.md)

### GTFS Merge Tools / Rust

*   [gtfsmerge (⭐2)](https://github.com/now8-org/gtfsmerge) - A Python Script to merge GTFS ZIP archives into one.

## [Aug 17, 2023](/content/2023/08/17/README.md)

### GTFS Converters / Rust

*   [UK2GTFS](https://itsleeds.github.io/UK2GTFS/) - R package that converts UK format TransXchange (bus, metro, tram, ferry) and CIF (rail) timetables to GTFS.

## [Jun 07, 2023](/content/2023/06/07/README.md)

### GTFS Libraries / Python

*   [gtfs-segments (⭐48)](https://github.com/UTEL-UIUC/gtfs_segments) - Python package that represents GTFS data for buses in a concise tabular manner using segments.

### GTFS Timetable Publishing Tools / Rust

*   [Timetable Kit (⭐54)](https://github.com/neroden/timetable_kit) - An open source Python 3.10 module and scripts depending on [GTFS Kit (⭐122)](https://github.com/mrcagney/gtfs_kit), designed to create complex printed/PDF timetables with flexible layouts. Currently only working out of the box for Amtrak's GTFS, but under active development.

## [Apr 18, 2023](/content/2023/04/18/README.md)

### GTFS Merge Tools / Rust

*   [Transitfeed merge function (⭐684)](https://github.com/google/transitfeed/wiki/Merge) - A Python library with a function to merge two different GTFS feeds.

## [Apr 06, 2023](/content/2023/04/06/README.md)

### GTFS Libraries / C++

*   [just\_gtfs (⭐28)](https://github.com/mesozoic-drones/just_gtfs) - C++17 header-only library for reading and writing GTFS (used in [Valhalla (⭐6.5k)](https://github.com/valhalla/valhalla)). Main features: fast reading and writing of GTFS feeds, support for [extended GTFS route types](https://developers.google.com/transit/gtfs/reference/extended-route-types), simple working with GTFS Date and Time formats.

### GTFS Libraries / R

*   [gtfsio (⭐19)](https://github.com/r-transit/gtfsio) - Fast and flexible functions to read and write GTFS in R.

### GTFS Analysis Tools / Rust

*   [gtfstools (⭐56)](https://github.com/ipeaGIT/gtfstools) - A set of convenient tools for editing and analysing transit feeds in GTFS format in R.

## [Mar 03, 2023](/content/2023/03/03/README.md)

### GTFS Converters / Rust

*   [gtfs2emis (⭐38)](https://github.com/ipeaGIT/gtfs2emis) - An R package to estimate the emission levels of public transport vehicles based on General Transit Feed Specification (GTFS) data.

## [Mar 02, 2023](/content/2023/03/02/README.md)

### National government datasets / Rust

*   [transport.data.gouv (France)](https://transport.data.gouv.fr/) - Data platform for the French transport ecosystem.

## [Feb 03, 2023](/content/2023/02/03/README.md)

### 3rd party GTFS URL directories / Rust

*   [TransitData.io](https://transitdata.io/) - A list of GTFS data in parts of Latin America. Must contact website maintainers directly to access feeds, as they're not publicly available.

## [Sep 30, 2022](/content/2022/09/30/README.md)

### GTFS Courses

*   [GTFS-books (⭐25)](https://github.com/MobilityData/GTFS-books) - Comprehensive guides to GTFS and GTFS Realtime. These books were written by [Quentin Zervaas](https://github.com/HendX), and have been donated to [MobilityData](https://mobilitydata.org/) and made open access.

## [Jun 27, 2022](/content/2022/06/27/README.md)

### GTFS Analysis Tools / Rust

*   [tidytransit (⭐173)](https://github.com/r-transit/tidytransit) - An R package to read GTFS data into tibbles and simple features dataframes to map transit stops and routes, calculate travel times and transit frequencies, and validate transit feeds.

## [Jun 02, 2022](/content/2022/06/02/README.md)

### GTFS Converters / Rust

*   [NeTEx-to-GTFS Converter Java (⭐13)](https://github.com/entur/netex-gtfs-converter-java) - Converts NeTEX datasets into GTFS datasets. The input NeTEx datasets are required to follow the Nordic NeTEx Profile.

### Community / General GIS Applications for making transit visualizations

*   [MobilityData Slack chat](https://share.mobilitydata.org/slack) - Chatroom that includes channels #gtfs, #gtfs-validators #mobility-database  #gtfs-realtime #gtfs\_best-practices #gtfs-pathways #gtfs-fares #gtfs-flex #trb-transit-data.

## [May 21, 2022](/content/2022/05/21/README.md)

### Web Apps (open source) / Rust

*   [Bustime](https://busti.me) - Public transport real-time monitoring with WebSocket updates. Open-source [on GitHub (⭐100)](https://github.com/norn/bustime).

## [May 03, 2022](/content/2022/05/03/README.md)

### GTFS Analysis Tools / Rust

*   [transit\_service\_analyst (⭐15)](https://github.com/psrc/transit_service_analyst) - A Python library to support transit service analysis.

## [Apr 20, 2022](/content/2022/04/20/README.md)

### GTFS Realtime Validators / Rust

*   [gtfs-realtime-validator (⭐67)](https://github.com/MobilityData/gtfs-realtime-validator) - A GTFS Realtime validation tool originally developed by the [Center for Urban Transportation Research](https://www.cutr.usf.edu/) at the University of South Florida and now maintained by [MobilityData](https://mobilitydata.org/).

## [Apr 13, 2022](/content/2022/04/13/README.md)

### GTFS Converters / Rust

*   [transit\_model (⭐74)](https://github.com/hove-io/transit_model) - A Rust library to convert to/from the following formats: GTFS, NTFS (for Navitia, see [Software for Creating APIs](#software-for-creating-apis)), TransXChange (UK specification), KV1 (NL specification), NeTEx (EU specification).

### Software for Creating APIs / Rust

*   [Navitia (⭐456)](https://github.com/hove-io/navitia) is the opensource engine behind the [Navitia.io](http://www.navitia.io/) live API.

### Proprietary (non-standard) vendor APIs / Rust

*   [Navitia.io](http://www.navitia.io/) - REST API for journey planning, stop schedules, isochrones and lot more on US and EU. [Navitia (⭐456)](https://github.com/hove-io/navitia) is the opensource engine behind the live API.

## [Apr 06, 2022](/content/2022/04/06/README.md)

### 3rd party GTFS URL directories / Rust

*   [Transitland](https://transit.land/) - Community editable list of many transit agency GTFS datasets. Also provides an API to access the data as JSON/GeoJSON and a playground to try out the data.
*   [~~OpenMobilityData~~ (Deprecated)](https://openmobilitydata.org/) - List of GTFS and [GTFS-RT](https://openmobilitydata.org/search?q=gtfsrt) feeds. [Archives and validates](https://openmobilitydata.org/p/capital-metro/24) the GTFS feeds and allows you to preview both [GTFS](https://openmobilitydata.org/p/capital-metro/24/latest) and [GTFS-RT](https://openmobilitydata.org/p/capital-metro/495) through the browser. Formerly TransitFeeds.com. [MobilityData announced](https://database.mobilitydata.org/#h.u71vp6xgkckf) it is end-of-life as of early 2022 with a shutdown date to be determined.

## [Apr 05, 2022](/content/2022/04/05/README.md)

### Web Apps (open source) / Rust

*   [Tiramisu Transit (⭐5)](https://github.com/CMU-RERC-APT/tiramisu3-pr) - An adaptive mobile transit app that shows real-time bus arrival information developed and deployed by Carnegie Mellon University. No longer maintained.

### Native Apps (open source) / Rust

*   [Tiramisu Transit (⭐5)](https://github.com/CMU-RERC-APT/tiramisu3-pr#mobile-app-client) - An adaptive mobile transit app that shows real-time bus arrival information developed and deployed by Carnegie Mellon University. Written using Ionic framework. No longer maintained.

## [Mar 29, 2022](/content/2022/03/29/README.md)

### GTFS Realtime Utilities / Rust

*   [GTFS Data Pipeline for TfNSW Bus Datasets (⭐8)](https://github.com/teckkean/GTFS-Data-Pipeline-TfNSW-Bus) - A data pipeline developed for the TfNSW's GTFS Static and Realtime datasets. The datasets generated using the pipeline have been used to validate the performance of TfNSW's Transit Signal Priority Request via Public Transport Information and Priority System (PTIPS).

## [Mar 23, 2022](/content/2022/03/23/README.md)

### GTFS Data Collection and Maintenance Tools / Rust

*   [gtfs-blocks-to-transfers (⭐10)](https://github.com/TransitApp/GTFS-blocks-to-transfers) - A Python tool to convert GTFS blocks, defined by setting [trip.block\_id (⭐1.1k)](https://github.com/google/transit/blob/master/gtfs/spec/en/reference.md#example-blocks-and-service-day) into a series of [trip-to-trip transfers (proposal) (⭐1.1k)](https://github.com/google/transit/pull/303).
*   [GTFS Editor (⭐136)](https://github.com/conveyal/gtfs-editor) and [Gtfs Data Manager (⭐24)](https://github.com/conveyal/gtfs-data-manager) - A (self-hosted) web-based GTFS editing framework. (Note: this project has been deprecated in favor of [IBI Data Tools (⭐147)](https://github.com/ibi-group/datatools-ui).)
*   [GTFS Editor for Vagrant (⭐7)](https://github.com/laidig/vagrant-gtfs-editor) - Quickly set up the GTFS editor (above) using [Vagrant](https://www.vagrantup.com/)

## [Mar 22, 2022](/content/2022/03/22/README.md)

### Sample GTFS and GTFS Realtime datasets used for software testing / Rust

*   [Transitland GTFS and GTFS Realtime unit tests (⭐53)](https://github.com/interline-io/transitland-lib) - For testing the [transitland-lib (⭐53)](https://github.com/interline-io/transitland-lib) library that handles GTFS and GTFS Realtime parsing and validation for Transitland:

## [Mar 21, 2022](/content/2022/03/21/README.md)

### GTFS Based Visualizations / Rust

*   [Transit Vis (⭐16)](https://github.com/zackAemmer/transit_vis) - A visualization tool to display performance metrics derived from the King County Metro GTFS-RT feed (OneBusAway API). Viewable [here](https://www.transitvis.com/). Used for [this paper](https://link.springer.com/article/10.1007/s12469-022-00291-7).

### Academic papers / General GIS Applications for making transit visualizations

*   [Aemmer et al. - "Measurement and classification of transit delays using GTFS-RT data"](https://link.springer.com/article/10.1007/s12469-022-00291-7) - Presents a method for extracting transit performance metrics from a General Transit Feed Specification’s Real-Time (GTFS-RT) component and aggregating them to roadway segments. Used with [Transit Vis (⭐16)](https://github.com/zackAemmer/transit_vis), viewable [here](https://www.transitvis.com/).

## [Mar 16, 2022](/content/2022/03/16/README.md)

### GTFS Realtime Libraries & Demo Apps / Rust

*   [GTFS-realtime Vehicle Positions Consumer/Visualizer Demo (⭐67)](https://github.com/OneBusAway/onebusaway-gtfs-realtime-visualizer) - A Java-based demo project for consuming a GTFS-realtime Vehicle Positions feed and displaying this info on a map.

## [Mar 03, 2022](/content/2022/03/03/README.md)

### GTFS Converters / Rust

*   [GTFS-route-shapes (⭐20)](https://github.com/kotrc/GTFS-route-shapes) - A Python script to generate a single geoJSON shape for each transit route in a GTFS archive.
*   [hafas-generate-gtfs (⭐6)](https://github.com/derhuerst/hafas-generate-gtfs) *(work-in-progress)* – A Javascript tool to generate GTFS dumps from HAFAS endpoints.

## [Mar 02, 2022](/content/2022/03/02/README.md)

### Sample GTFS and GTFS Realtime datasets used for software testing / Rust

*   [sample-gtfs-feed (⭐13)](https://github.com/public-transport/sample-gtfs-feed) - An imaginary GTFS data set used for testing.

## [Feb 24, 2022](/content/2022/02/24/README.md)

### GTFS Based Visualizations / Rust

*   [fastest-bus-analysis-in-the-west (⭐25)](https://github.com/vta/fastest-bus-analysis-in-the-west) - A python Pandas script that combines Ridership/APC, Swiftly speed and dwell data, bus stop inventory, GTFS, and geospatial shapes to create a stop by stop, route by route, time grouping filterable dataset for cross-analyses.  The dataset is then visualized in [Tableau](https://public.tableau.com/profile/vivek7797#!/vizhome/stopsandspeedanalyses/Story1) to help VTA Planners find places to make bus and rail network faster and more reliable through speedups methods like stop consolidation and dedicated lanes.
*   [gtfs-visualizations (⭐142)](https://github.com/cmichi/gtfs-visualizations) - Open-source NodeJS application for visualizing the routes of GTFS datasets.
*   [MIT COAXS](http://mittransportanalyst.github.io/) - Co-creative Planning of Transit Corridors using Accessibility-Based Stakeholder Engagement (shows route scenarios using [OpenTripPlanner Analyst](http://www.opentripplanner.org/analyst/)).
*   [MTA Frequency](http://www.tyleragreen.com/maps/new_york/) - Frequency visualization of subways and buses in New York City built using [Transitland](https://transit.land/).
*   [SEPTA Rail OTP Report](https://apps.phor.net/septa/) - An online on-time performance reporing & drill down tool using GTFS.
*   [Toronto Transit Explorer (⭐36)](https://github.com/sidewalklabs/totx) - A Java application that visualizes transit, biking and walking accessibility across the city of Toronto. Uses a modified version of [R5 (⭐409)](https://github.com/conveyal/r5) for routing.
*   [TransitFlow (⭐292)](https://github.com/transitland/transitland-processing-animation) Animate GTFS data around the world using Processing and Transitland.
*   [TRAVIC Transit Visualization Client](http://tracker.geops.ch/) - Visualizes vehicles moving based on static GTFS data (and sometimes realtime data). Supports over 260 cities.  Github account for geOps organization is [here](https://github.com/geops).
*   [Traze](https://traze.app/) by [Veridict](https://www.veridict.com) - Visualization of public transport vehicles from all over the world. Collaborate with other users to get real-time updates even when it is not available from the agency. Based on a number of sources, including GTFS and GTFS-RT. (Previously known as Livemap24).
*   [Visualizing MBTA Data](http://mbtaviz.github.io/) - Interactive graphs that show how people use Boston's subway system.

## [Feb 22, 2022](/content/2022/02/22/README.md)

### GTFS Realtime Utilities / Rust

*   [Concentrate (⭐32)](https://github.com/mbta/concentrate) - Combines realtime transit information from multiple sources into single output files. Maintained by [
    Massachusetts Bay Transportation Authority (MBTA)](https://github.com/mbta).

## [Feb 16, 2022](/content/2022/02/16/README.md)

### GTFS Analysis Tools / Rust

*   [R5: Rapid Realistic Routing on Real-world and Reimagined networks (⭐409)](https://github.com/conveyal/r5) - A Java-based routing engine developed by Conveyal for multimodal (transit/bike/walk/car) networks. It currently plans many trips over a time window for scenario planning and analytics purposes. A related R wrapper package ([r5r (⭐248)](https://github.com/ipeaGIT/r5r/)) is developed independently by IPEA. See also the performance comparison from Higgins et al. (2022), linked below.

### Academic papers / General GIS Applications for making transit visualizations

*   [Higgins et al. - "Calculating place-based transit accessibility: Methods, tools and algorithmic dependence" (2022)](https://doi.org/10.5198/jtlu.2022.2012) - Compares software tools for calculating accessibility by walking and public transit including ArcGIS Pro, Emme, R5R, and OpenTripPlanner.

## [Jan 13, 2022](/content/2022/01/13/README.md)

### Pilot or development stage / Rust

*   [Dyno-Demand (⭐3)](https://github.com/osplanning-data-standards/dyno-demand) - A GTFS-based travel demand data format focusing on individual passenger *demand* suitable for dynamic network modeling developed by San Francisco County Transportation Authority, LMZ LLC, and UrbanLabs LLC.

### Community / General GIS Applications for making transit visualizations

*   [OpenTripPlanner (⭐2.8k)](https://github.com/opentripplanner/OpenTripPlanner) Community
    *   [OpenTripPlanner User mailing list](https://groups.google.com/forum/#!forum/opentripplanner-users)
    *   [OpenTripPlanner Developers mailing list](https://groups.google.com/forum/#!forum/opentripplanner-dev)

## [Jan 10, 2022](/content/2022/01/10/README.md)

### Software for Creating APIs / Rust

*   [GraphHopper Routing Engine (⭐6.8k)](https://github.com/graphhopper/graphhopper/#public-transit) Open source routing engine for OpenStreetMap. Use it as Java library or server.
*   [gtfs-server (⭐38)](https://github.com/denysvitali/gtfs-server) - A web server, written in Rust that uses PostGIS as a backend to serve GTFS data via a HTTP endpoint
*   [hafas-rest-api (⭐25)](https://github.com/public-transport/hafas-rest-api) – Expose a [HAFAS](https://de.wikipedia.org/wiki/HAFAS) endpoint as a REST API.
*   [Linked Connections](http://linkedconnections.org/) - An open-source, scalable intermodal route planning engine, which allows clients to execute the route planning algorithm (as opposed to the server). Uses GTFS data.
*   [pyBikes (⭐609)](https://github.com/eskerda/pybikes) - Software powering [CityBikes](http://api.citybik.es) for worldwide bikeshare system info

## [Jan 04, 2022](/content/2022/01/04/README.md)

### GTFS Merge Tools / Rust

*   [combine\_gtfs\_feeds (⭐11)](https://github.com/psrc/combine_gtfs_feeds) - A Python tool to combine multiple gtfs feeds into one feed/dataset.

### Proprietary (non-standard) vendor APIs / Rust

*   [Citymapper API](https://docs.external.citymapper.com/api/) - REST API for transit journey planning, realtime transit data and walk, cycle, scooter travel times.

## [Dec 09, 2021](/content/2021/12/09/README.md)

### GTFS Realtime Utilities / Rust

*   [bus\_kalman (⭐32)](https://github.com/cmoscardi/bus_kalman) - A Kalman Filter used to interpolate bus travel times using NYC MTA real-time data.
*   [gtfs-realtime-test-service (⭐3)](https://github.com/CUTR-at-USF/gtfs-realtime-test-service) - A tool for mocking GTFS-realtime feed content (e.g., for use in testing a GTFS-realtime consuming application).
*   [GTFS-realtime Printer (⭐9)](https://github.com/laidig/gtfs-rt-printer) - Java-based utility to print out information from a GTFS-realtime file or URL.
*   [gtfs-rt-differential-to-full-dataset (⭐5)](https://github.com/derhuerst/gtfs-rt-differential-to-full-dataset) – Javascript tool to transform a continuous GTFS Realtime stream of `DIFFERENTIAL` incrementality data into a `FULL_DATASET` dump.
*   [gtfs-rt-dump (⭐25)](https://github.com/kurtraschke/gtfs-rt-dump) - Converts protocol buffer format to plain text for easy viewing of a GTFS-realtime feed in plain text (for debugging purposes)
*   [gtfs-rt-inspector](https://public-transport.github.io/gtfs-rt-inspector/) – Web app to inspect & analyze any (CORS-enabled) GTFS Realtime feed. Open-source on [GitHub (⭐60)](https://github.com/public-transport/gtfs-rt-inspector).
*   [print-gtfs-rt-cli (⭐25)](https://github.com/derhuerst/print-gtfs-rt-cli) – Javascript tool to read a GTFS Realtime feed from stdin, print human-readable or as JSON.
*   [transit-feed-quality-calculator (⭐7)](https://github.com/CUTR-at-USF/transit-feed-quality-calculator) - A Java project that uses the [gtfs-realtime-validator (⭐99)](https://github.com/CUTR-at-USF/gtfs-realtime-validator) to assess the quality of a large number of transit feeds, fetching the feed URLs from a global directory ([TransitFeeds.com/OpenMobilityData.org](https://openmobilitydata.org/)).
*   [Transit Network Model (⭐14)](https://github.com/tmelliott/TransitNetworkModel) - A tool to generate predictions using GTFS-realtime VehiclePositions, a particle filter, and a Kalman Filter.

## [Nov 08, 2021](/content/2021/11/08/README.md)

### Academic papers / General GIS Applications for making transit visualizations

*   [Gramacki et al. - "gtfs2vec - Learning GTFS Embeddings for comparing Public Transport Offer in Microregions"](https://github.com/MobilityData/awesome-transit/blob/master/README.md/2021) - Methology using Uber's H3 spatial index and machine learning to identify areas of "similar" public transit service quality in cities. Source code available [on GitHub (⭐6)](https://github.com/pwr-inf/gtfs2vec).

## [Nov 05, 2021](/content/2021/11/05/README.md)

### Local and regional groups / General GIS Applications for making transit visualizations

*   [German Open Transport Meetup (⭐54)](https://github.com/transportkollektiv/meetup/wiki) - [Biweekly](https://hackmd.okfn.de/opentransportmeetup#) online meetup of the German-speaking open transport community.

## [Oct 28, 2021](/content/2021/10/28/README.md)

### Native Apps (open source) / Rust

*   [MACS Transit Android App (⭐9)](https://github.com/yeSpud/MACSTransitApp) - A bus tracker app for Android devices for the MACS Transit system in Fairbanks, Alaska. Uses RouteMatch APIs.
*   OneBusAway Apps - [Android](https://play.google.com/store/apps/details?id=com.joulespersecond.seattlebusbot) [*(source code)*](https://github.com/OneBusAway/onebusaway-android), [Fire Phone](http://www.amazon.com/gp/mas/dl/android?p=com.joulespersecond.seattlebusbot) [*(source code)*](https://github.com/OneBusAway/onebusaway-android), [iOS](https://itunes.apple.com/us/app/onebusaway/id329380089)  [*(source code)*](https://github.com/OneBusAway/onebusaway-ios), [Windows Phone](https://www.microsoft.com/en-us/store/apps/onebusaway/9nblggh0cbd9) [*(source code)*](https://github.com/OneBusAway/onebusaway-windows-phone), [Google Glass GDK (⭐582)](https://github.com/OneBusAway/onebusaway-android/pull/219) [*(source code)*](https://github.com/OneBusAway/onebusaway-android/pull/219), [Alexa skill](https://www.amazon.com/OneBusAway/dp/B01ELVUYCW/) [*(source code)*](https://github.com/OneBusAway/onebusaway-alexa)
*   [Trufi App (⭐21)](https://github.com/trufi-association/trufi-app) - A cross-platform Flutter app that uses [OpenTripPlanner](http://www.opentripplanner.org/)

## [Oct 27, 2021](/content/2021/10/27/README.md)

### GTFS Data Collection and Maintenance Tools / Rust

*   [GTFS Text-to-Speech Tester (⭐6)](https://github.com/BlinkTagInc/node-gtfs-tts) - A command-line tool that reads GTFS stop names out loud using Text-to-Speech to determine which need Text-to-Speech values for tts\_stop\_name in stops.txt.

### GTFS Timetable Publishing Tools / Rust

*   [GTFS-to-HTML](https://gtfstohtml.com) - Generate human-readable timetables in HTML or PDF format directly from GTFS.

## [Oct 04, 2021](/content/2021/10/04/README.md)

### GTFS Analysis Tools / Rust

*   [GTFS-to-Chart (⭐42)](https://github.com/BlinkTagInc/gtfs-to-chart) - Creates stringline charts showing all vehicles on a transit route from GTFS data.

## [Sep 10, 2021](/content/2021/09/10/README.md)

### SIRI / Rust

*   [SIRI API (⭐369)](https://github.com/OneBusAway/onebusaway/wiki/SIRI-Resources) - Java classes generated from the v1.0 and v1.3 [SIRI](https://www.siri.org.uk/) schemas.
*   [SIRI 2.0 API (⭐6)](https://github.com/laidig/siri-20-java) - Java classes generated from the v2.0 [SIRI](https://www.siri.org.uk/) schemas.
*   [SIRI to GTFS-realtime (⭐13)](https://github.com/OneBusAway/onebusaway-gtfs-realtime-from-siri-cli/wiki) - A Java-based command-line utility to convert from the [SIRI format](https://www.siri.org.uk/) to GTFS-realtime.

## [Aug 25, 2021](/content/2021/08/25/README.md)

### GTFS Converters / Rust

*   [gtfs2gps (⭐83)](https://github.com/ipeaGIT/gtfs2gps) - An R package that converts public transportation data in GTFS format to GPS-like records in a `data.table`, where each row represents the timestamp of each vehicle at a given spatial resolution.

## [Aug 24, 2021](/content/2021/08/24/README.md)

### GTFS Data Collection and Maintenance Tools / Rust

*   [TransitWand (⭐45)](https://github.com/conveyal/transit-wand) - An open source web and mobile application for collecting transit data. Use it to create GTFS feeds, capture passenger counts or generate GIS datasets.

## [Aug 17, 2021](/content/2021/08/17/README.md)

### GTFS Realtime Utilities / Rust

*   [transitcast](https://github.com/OpenTransitTools/transitcast) - Uses GTFS and GTFS-RT vehicle position feed generating an estimated transition time it takes for each vehicle to move from scheduled stop to scheduled stop recording these an "observed\_stop\_time" table. These records can later be used to train a machine learning model to make vehicle travel predictions. Created by TriMet as part of [an FTA IMI project](https://trimet.org/imi/program.htm).

## [Aug 11, 2021](/content/2021/08/11/README.md)

### GTFS Validators / Rust

*   [gtfstidy (⭐151)](https://github.com/patrickbr/gtfstidy) - A Go-based tool to tidy and validate GTFS feeds.

## [Aug 10, 2021](/content/2021/08/10/README.md)

### GTFS Validators / Rust

*   [Transit App's gtfs-fares-v2-validator (⭐7)](https://github.com/TransitApp/gtfs-fares-v2-validator) - A Python tool that validators GTFS-Fares-v2 data based on the [draft specification](https://docs.google.com/document/d/19j-f-wZ5C_kYXmkLBye1g42U-kvfSVgYLkkG5oyBauY/edit#).

## [Jun 14, 2021](/content/2021/06/14/README.md)

### Crowdsourced transit data / Rust

*   [GTFS-Hub (⭐34)](https://github.com/mfdz/gtfs-hub) - Community tested, probably quality/content enhanced, partially merged or filtered GTFS-feeds of (currently German) transport agencies. Maintained by [MITFAHR|DE|ZENTRALE](https://github.com/mfdz).

## [Jun 10, 2021](/content/2021/06/10/README.md)

### GTFS Validators / Rust

*   [Conveyal's gtfs-validator (⭐39)](https://github.com/conveyal/gtfs-validator) - A Java-based GTFS validator based on the OneBusAway GTFS Modules, runs in Java and is faster than the Google provided one.
*   [Conveyal's gtfs-lib (⭐82)](https://github.com/conveyal/gtfs-lib/) - Conveyal's successor to their own [gtfs-validator (⭐39)](https://github.com/conveyal/gtfs-validator), a Java-based library for loading and saving GTFS feeds of arbitrary size with disk-backed storage.
*   [Google's feedValidator (⭐684)](https://github.com/google/transitfeed/wiki/FeedValidator) - Google-supported Python-based GTFS validator.
*   [gtfs-validator-api (⭐3)](https://github.com/cal-itp/gtfs-validator-api) - This Python package is a thin wrapper around [MobilityData/gtfs-validator (⭐435)](https://github.com/MobilityData/gtfs-validator) that handles intermediate files produced and finds gtfs-validator's output file so it can be given a specific name or returned as a string.
*   [MobilityData's gtfs-validator (⭐435)](https://github.com/MobilityData/gtfs-validator) - A open-source GTFS validator canonically following the GTFS spec implemented in Java licensed under Apache v2.0 maintained by [MobilityData](https://mobilitydata.org/).
*   [Reflect GTFS Validator (hosted by Foursquare ITP)](https://reflect.foursquareitp.com) - Transit schedule and GTFS validation platform by [Foursquare ITP](https://www.foursquareitp.com) that includes a free, web-based GTFS validator based on [gtfs-lib (⭐82)](https://github.com/conveyal/gtfs-lib/).

## [Jun 01, 2021](/content/2021/06/01/README.md)

### Native Apps (open source) / Rust

*   [opentripplanner-client-library (⭐2)](https://github.com/CUTR-at-USF/opentripplanner-client-library) - A Kotlin Multiplatform library for making API requests and parsing responses from an OpenTripPlanner v2 server for trip plans, bike rental info, and server metadata for Android, iOS, and web.

## [May 19, 2021](/content/2021/05/19/README.md)

### Native Apps (closed source) / Rust

*   [Ualabee](https://ualabee.com/company/) - Community driven trip planner with focus on user interaction, users can report anomalies, upload pictures, edit transit data and chat with other passengers.

## [May 18, 2021](/content/2021/05/18/README.md)

### GTFS Converters / Rust

*   [extract-gtfs-pathways (⭐4)](https://github.com/derhuerst/extract-gtfs-pathways) – Command-line tool to extract pathways as GeoJSON from a GTFS dataset.
*   [extract-gtfs-shapes (⭐6)](https://github.com/derhuerst/extract-gtfs-shapes) – Command-line tool to extract shapes as GeoJSON from a GTFS dataset.
*   [gtfs-service-area (⭐4)](https://github.com/cal-itp/gtfs-service-area) - Compute a transit service area from static GTFS. Results are output as single-layer .geojson files. Dockerized version of [gtfs-to-geojson (⭐158)](https://github.com/BlinkTagInc/gtfs-to-geojson).
*   [gtfs-to-geojson (⭐158)](https://github.com/BlinkTagInc/gtfs-to-geojson) - Javascript tool that converts transit data in GTFS shapes and stops into geoJSON. This is useful for creating maps of transit routes.
*   [Hafas2GTFS (⭐13)](https://github.com/geops/hafas2gtfs) - Hafas2GTFS converter written in Python, optimized for SBB HAFAS feeds.
*   [kml-to-gtfs-shapes (⭐10)](https://github.com/bdferris/kml-to-gtfs-shapes/tree/gh-pages) - Javascript tool to convert polylines from a KML file into a GTFS shapes.txt file. Hosted on GitHub [here](http://bdferris.github.io/kml-to-gtfs-shapes/).
*   [o2g (⭐13)](https://github.com/hiposfer/o2g) - A simple tool to extract GTFS feed from OpenStreetMap.
*   [Open-Transport SYNTHESE Convertors (⭐24)](https://github.com/Open-Transport/synthese/wiki) - Converts French-Transmodel, SIRI, NETeX, HAFAS, HASTUS, VDV452, and more.
*   [onebusaway-gtfs-to-barefoot (⭐1)](https://github.com/OneBusAway/onebusaway-gtfs-to-barefoot) - A Java tool to create a [Barefoot (⭐692)](https://github.com/bmwcarit/barefoot) mapfile from a GTFS file.
*   [osm2gtfs (⭐103)](https://github.com/grote/osm2gtfs) - Turn OpenStreetMap data and schedule information into GTFS.
*   [Transmodel and IFF to GTFS (⭐5)](https://github.com/bliksemlabs/bliksemintegration) - Imports and syncs (Transmodel) BISON Koppelvlak1, IFF (a format written by HP/EDS, somewhat similiar to ATCO CIF) to import timetables of the railway networks. The internal pseudo-NETeX datastructure allows to export to GTFS and there are proof-of-concepts to export to other formats such as NETeX, GTFS and IFF.

## [Apr 13, 2021](/content/2021/04/13/README.md)

### Academic papers / General GIS Applications for making transit visualizations

*   [Brakewood and Watkins - "A literature review of the passenger benefits of real-time transit information"](https://www.tandfonline.com/doi/full/10.1080/01441647.2018.1472147?scroll=top\&needAccess=true) (2018) - An overview of many different research studies looking at the benefits of real-time transit information.

### Government reports / General GIS Applications for making transit visualizations

*   [TCRP Synthesis 115 - Open Data: Challenges and Opportunities for Transit Agencies](http://onlinepubs.trb.org/Onlinepubs/tcrp/tcrp_syn_115.pdf) (2015) - A comprehensive report looking at the benefits and challenges of open transit data.
*   [TCRP Research Report 213: Data Sharing Guidance for Public Transit Agencies – Now and in the Future](http://www.trb.org/Main/Blurbs/180188.aspx) (2020) - A report designed to help agencies make decisions about sharing their data, including how to evaluate benefits, costs, and risks.

## [Apr 07, 2021](/content/2021/04/07/README.md)

### Widely adopted / Rust

*   [NeTex](http://netex-cen.eu/) - A general purpose XML format designed for the exchange of complex static transport data among distributed systems managed by the [CEN standards process](https://www.cencenelec.eu/european-standardization/european-standards/).

### Pilot or development stage / Rust

*   [CurbLR (⭐75)](https://github.com/curblr/curblr-spec) - A specification for curb regulations.
*   [Dyno-Path (⭐2)](https://github.com/osplanning-data-standards/dyno-path) - (Under development - see [this post (⭐23)](https://github.com/osplanning-data-standards/GTFS-PLUS/pull/52#issuecomment-331231000)) Data for individual passenger *trajectories*.
*   [GTFS-ride (⭐52)](https://github.com/ODOT-PTS/GTFS-ride) - An open, fixed-route transit ridership data standard developed through a partnership between the Oregon Department of Transportation and Oregon State University.
*   [SAE Shared and Digital Mobility Committee](http://articles.sae.org/15799/) - Appears to be working on a data standard for car share and transportation network companies (TNCs) / rideshare.

## [Mar 30, 2021](/content/2021/03/30/README.md)

### Web Apps (closed source) / Rust

*   [Citylines.co](https://www.citylines.co) - A collaborative platform for mapping transit systems, with an emphasis on their historical evolution.
*   [TransitScreen](http://transitscreen.com/) - Custom realtime displays of all local transportation choices
*   [Bikeshare Map](http://bikes.oobrien.com/) - Status of all worldwide bikeshare stations
*   [Bongo](http://ebongo.org) - Real-time Transit Tracking for Iowa City, Coralville and the University of Iowa. Combines three disparate transit systems into one UI.
*   [CityMapper Webapp](https://citymapper.com/nyc) - Really polished webapp with trip planner and route status for over 30 of cities.
*   [YourStop](http://yourstop.info) - Mobile friendly web app which consumes GTFS feeds and displays both live and scheduled trips for stops. Launched with MBTA, YRT/Viva and Maryland MTA.

### Web Apps (open source) / Rust

*   [MBTA tile-server (⭐10)](https://github.com/mbta/tile-server) - Scripts to create a Docker container that encapsulates all the elements necessary to develop map tiles for use on MBTA.com

## [Mar 22, 2021](/content/2021/03/22/README.md)

### GTFS Libraries / PostgreSQL

*   [gtfs-via-postgres (⭐147)](https://github.com/derhuerst/gtfs-via-postgres) – Yet another tool to process GTFS using PostgreSQL.

## [Mar 16, 2021](/content/2021/03/16/README.md)

### GTFS Analysis Tools / Rust

*   [ESRI ArcGIS Public Transit Tools (GTFS) (⭐199)](https://github.com/Esri/public-transit-tools) - Tools for working with public transit data in ArcGIS

## [Mar 04, 2021](/content/2021/03/04/README.md)

### Pilot or development stage / Rust

*   [shared-row (⭐19)](https://github.com/d-wasserman/shared-row) - A specification for right-of-way (ROW) for a SharedStreets Reference.

## [Feb 21, 2021](/content/2021/02/21/README.md)

### GTFS Courses

*   [Planetizen "Building a Transit Map Web App" course](https://courses.planetizen.com/course/building-transit-map-app) - A video tutorial on setting up your own web-based mapping application, with no coding experience required.

## [Jan 04, 2021](/content/2021/01/04/README.md)

### GTFS Data Collection and Maintenance Tools / Rust

*   [gtfs-station-builder (⭐19)](https://github.com/kostjerry/gtfs-station-builder) - UI tool to help build the internal structure of stations (including pathways.txt)

### GTFS Validators / Rust

*   [Transport Validator (⭐50)](https://github.com/etalab/transport-validator/) - An open-source validator implemented in [Rust](https://www.rust-lang.org/). Used by the [French National Access Point](https://transport.data.gouv.fr/validation/).

### GTFS Realtime Convertors / Rust

*   [GTFS-realtime to SIRI-Lite (⭐24)](https://github.com/etalab/transpo-rt/) - A [Rust](https://www.rust-lang.org/) webserver to convert multiple GTFS-RT feeds to a SIRI-Lite API.

## [Dec 10, 2020](/content/2020/12/10/README.md)

### Blog posts / General GIS Applications for making transit visualizations

*   ["How to use GTFS data to track transit vehicles in realtime" by Tom Camp](https://www.ably.io/blog/gtfs-data-track-transit-vehicles-realtime) - Using GTFS and GTFS Realtime to provide continuous realtime updates.

## [Dec 01, 2020](/content/2020/12/01/README.md)

### GTFS Libraries / JavaScript

*   [Node-GTFS (⭐506)](https://github.com/BlinkTagInc/node-gtfs) - Loads transit data from GTFS files, unzips it and stores it to a SQLite database. Provides some methods to query for agencies, routes, stops and times.

## [Nov 23, 2020](/content/2020/11/23/README.md)

### GTFS Courses

*   [MBTA GTFS Onboarding](https://mybinder.org/v2/gh/mbta/gtfs_onboarding/main?urlpath=lab/tree/GTFS_Onboarding.ipynb) - An interactive tutorial created by MBTA for GTFS static. A [stand-alone Docker image (⭐9)](https://github.com/mbta/gtfs_onboarding) is available on GitHub as well as a [hosted/no-install version](https://mybinder.org/v2/gh/mbta/gtfs_onboarding/main?urlpath=lab/tree/GTFS_Onboarding.ipynb) of the Jupyter notebook.

## [Aug 05, 2020](/content/2020/08/05/README.md)

### Crowdsourced transit data / Rust

*   [OpenStreetMap (OSM)](https://www.openstreetmap.org) - The collaborative platform for mapping the world, including transport, transit, and routing data.

## [Jun 24, 2020](/content/2020/06/24/README.md)

### GTFS Realtime Utilities / Rust

*   [manual-gtfsrt (⭐5)](https://github.com/pailakka/manual-gtfsrt) - A Go-based tool that serves a GTFS-RT feed created from editable JSON.

## [Jun 16, 2020](/content/2020/06/16/README.md)

### Pilot or development stage / Rust

*   [OMX: The Open Matrix data file format (⭐56)](https://github.com/osPlanning/omx) - A structured collection of two-dimensional array objects and associated metadata, for possible use in the transportation modeling industry.

## [Jun 09, 2020](/content/2020/06/09/README.md)

### GTFS Analysis Tools / Rust

*   [GTFS Kit (⭐122)](https://github.com/mrcagney/gtfs_kit) - A Python 3.6+ tool kit for analyzing General Transit Feed Specification (GTFS) data. Supersedes [GTFSTK](https://github.com/araichev/gtfstk).
*   [Busbuzzard (⭐10)](https://github.com/bmander/busbuzzard) - Inference of probabilistic schedules from empirical data about transit vehicles.

### GTFS Realtime Utilities / Rust

*   [gtfs-rt-admin (⭐6)](https://github.com/conveyal/gtfs-rt-admin) - An admin tool for managing GTFS-RT service alerts (JavaScript and Java).

## [Jun 04, 2020](/content/2020/06/04/README.md)

### GTFS Libraries / JavaScript

*   [gtfs-utils (⭐47)](https://github.com/public-transport/gtfs-utils) – Utilities to process GTFS data sets (e.g., "flattening" `calendar.txt` & `calendar_dates.txt`, computing arrival/departure times of trips).

### GTFS Realtime Convertors / Rust

*   [hafas-gtfs-rt-feed (⭐21)](https://github.com/derhuerst/hafas-gtfs-rt-feed) – A Javascript tool to generate a GTFS Realtime feed from a HAFAS endpoint.

### National government datasets / Rust

*   [European long-distance transport operators (EU) *(Unofficial)* (⭐51)](https://github.com/public-transport/european-transport-operators) - Unofficial list of available API endpoints, GTFS feeds and client libraries

### Proprietary (non-standard) vendor APIs / Rust

*   [HAFAS](https://de.wikipedia.org/wiki/HAFAS) – Propriety public transport management software by [HaCon](https://www.hacon.de) ([list of endpoints](https://gist.github.com/derhuerst/2b7ed83bfa5f115125a5))

## [May 28, 2020](/content/2020/05/28/README.md)

### GTFS Validators / Rust

*   [GTFSVTOR (⭐31)](https://github.com/mecatran/gtfsvtor) - An open-source GTFS validator implemented in Java licensed under GPLv3 maintained by [Mecatran](https://www.mecatran.com/).

## [May 21, 2020](/content/2020/05/21/README.md)

### Web Apps (open source) / Rust

*   [GTFS Builder](http://nationalrtap.org/Web-Apps/GTFS-Builder) - A free web-based application to help you create GTFS files. Maintained by the National Rural Transit Assistance Program (RTAP).

## [May 18, 2020](/content/2020/05/18/README.md)

### GTFS Libraries / C

*   [CGTFS (⭐10)](https://github.com/rakhack/cgtfs) - C library for reading static GTFS feeds. Supports reading unpacked feeds into application memory or into SQLite databases.
*   [RRRR Rapid Real-time Routing (⭐175)](https://github.com/bliksemlabs/rrrr) - RRRR (usually pronounced R4) is a C-language implementation of the RAPTOR public transit routing algorithm.

### GTFS Libraries / C#

*   [GTFS Feed Parser (⭐73)](https://github.com/OsmSharp/GTFS) - .Net/Mono implementation of a GTFS parser.

### GTFS Libraries / Go

*   [Go GTFS Parser (⭐49)](https://github.com/geops/gtfsparser) - A GTFS parsing library for Go.

### GTFS Libraries / PostgreSQL

*   [gtfs-schema (⭐38)](https://github.com/tyleragreen/gtfs-schema) - PostgreSQL schema for GTFS feeds.

### GTFS Libraries / Python

*   [gtfsdb (⭐180)](https://github.com/OpenTransitTools/gtfsdb) - Python library for converting GTFS files into a relational database.
*   [gtfsman (⭐22)](https://github.com/geops/gtfsman) - Repository-like tool in Python to manage and update a huge number of GTFS feeds.
*   [gtfspy (⭐168)](https://github.com/CxAalto/gtfspy) - Public transport network analysis and travel time computations using Python3. Compatible with Postgres/PostGIS, Oracle, MySQL, and SQLite. Used by [gtfspy-webviz (⭐67)](https://github.com/CxAalto/gtfspy-webviz).
*   [Make GTFS (⭐14)](https://github.com/mrcagney/make_gtfs) - A Python library to make GTFS feeds from basic route information.
*   [Mapzen GTFS (⭐29)](https://github.com/transitland/mapzen-gtfs) - A Python GTFS library that supports reading individual GTFS tables, or constructing a graph to represent each agency in a feed.
*   [multigtfs (⭐55)](https://github.com/tulsawebdevs/django-multi-gtfs) - A Django application to import and export GTFS.

### GTFS Libraries / Ruby

*   [GTFS-viz (⭐94)](https://github.com/vasile/GTFS-viz) - Ruby script that converts a set of GTFS files into a SQLite database + GeoJSONs (needed by the [Transit Map (⭐369)](https://github.com/vasile/transit-map) web application)

## [May 05, 2020](/content/2020/05/05/README.md)

### GTFS Data Collection and Maintenance Tools / Rust

*   [GTFS shape mapfit (⭐8)](https://github.com/HSLdevcom/gtfs_shape_mapfit) - Python tool that fits GTFS shape files and stops to a given OSM map file. Uses [pymapmatch (⭐4)](https://github.com/tru-hy/pymapmatch) for the matching.

## [Apr 14, 2020](/content/2020/04/14/README.md)

### Web Apps (open source) / Rust

*   [Transit Tracker](https://transittracker.ca/#/) - Realtime vehicle position for Greater Montreal & Toronto, Canada

## [Mar 11, 2020](/content/2020/03/11/README.md)

### GTFS Data Collection and Maintenance Tools / Rust

*   [IBI Data Tools (⭐147)](https://github.com/ibi-group/datatools-ui) - A web application that handles GTFS editing, validating, quality checking, and deploying to OpenTripPlanner. (Combines and builds upon the functionality of the deprecated

### National government datasets / Rust

*   [National Transit Database (USA)](https://www.transit.dot.gov/ntd) - Information and statistics on the transit systems of the United States, run by the Federal Transit Administration.

## [Mar 09, 2020](/content/2020/03/09/README.md)

### GTFS Based Visualizations / Rust

*   [All Transit](https://all-transit.com) - Interactive GTFS route and schedule animation (for U.S. cities) using Mapbox GL JS, Deck.gl and Transitland. Github repository [here (⭐27)](https://github.com/kylebarron/all-transit).

## [Mar 06, 2020](/content/2020/03/06/README.md)

### Blog posts / General GIS Applications for making transit visualizations

*   ["Visualizing Better Transportation: Data & Tools" by Steve Pepple](https://medium.com/@stevepepple/visualizing-better-transportation-data-tools-e48b8317a21c) - A collection of transportation-related data and tools for the San Francisco Bay Area and other cities in North America, originally collected and discussed at a 2018 Transit Week Event at ARUP in San Francisco.

## [Mar 05, 2020](/content/2020/03/05/README.md)

### Web Apps (open source) / Rust

*   [OpenTripPlanner.js (⭐19)](https://github.com/conveyal/otp.js) - A Javascript-based client for OpenTripPlanner (no longer under development)
*   [OTP-UI React Component Library (⭐74)](https://github.com/opentripplanner/otp-ui) - React Javascript component library, which can be used to build trip planner webapps. See the [Storybook](http://www.opentripplanner.org/otp-ui) for a demo.

## [Jan 23, 2020](/content/2020/01/23/README.md)

### GTFS Converters / Rust

*   [onebusaway-vdv-modules (⭐15)](https://github.com/OneBusAway/onebusaway-vdv-modules) - A Java library for working with transit data in the VDV format, including converting VDV-452 schedule data into GTFS.

## [Nov 18, 2019](/content/2019/11/18/README.md)

### GTFS Converters / Rust

*   [gtsf (⭐3)](https://github.com/r-gtfs/gtsf) - general transit (GTFS) simple (geographic) features (sf) in R. can be used to convert from GTFS to Shapefile, GeoJSON, and other formats through GDAL.

## [Oct 07, 2019](/content/2019/10/07/README.md)

### Agency Tools / General GIS Applications for making transit visualizations

*   [TBEST](https://tbest.org/) - TBEST (Transit Boardings Estimation and Simulation Tool) is an effort to develop a multi-faceted GIS-based modeling, planning and analysis tool which integrates socio-economic, land use, and transit network data into a platform for scenario-based transit ridership estimation and analysis. Funded by the Florida Department of Transportation. Free to use but not open-source.

## [Jul 18, 2019](/content/2019/07/18/README.md)

### SIRI / Rust

*   [Edwig (⭐22)](https://github.com/af83/edwig) - A golang server for real-time public transport data exchange, using the SIRI protocol.

## [Jul 08, 2019](/content/2019/07/08/README.md)

### GTFS Realtime Convertors / Rust

*   [gtfs-realtime-translators (⭐21)](https://github.com/Intersection/gtfs-realtime-translators) - A Python-based tool to translate custom arrival API formats to GTFS-realtime.  As of July 2019 it supports LA Metro and SEPTA.

## [Jun 05, 2019](/content/2019/06/05/README.md)

### Agency Tools / General GIS Applications for making transit visualizations

*   Route Trends ([webapp](https://metrotransitmn.shinyapps.io/route-trends/), [GitHub (⭐16)](https://github.com/metrotransit/route-trends)) - An R Shiny app to ingest ridership time series, and return seasonal, trend, and residual components according to [STL methodology](https://otexts.com/fpp2/stl.html) and forecasts including uncertainty based on those components.  Sponsored by [Metro Transit](https://www.metrotransit.org/) (Minneapolis-St. Paul).

## [May 30, 2019](/content/2019/05/30/README.md)

### GTFS Data Collection and Maintenance Tools / Rust

*   [static-GTFS-manager (⭐159)](https://github.com/WRI-Cities/static-GTFS-manager) - A (self-hosted) browser-based user interface for creating, editing, exporting static GTFS (see [related post](https://groups.google.com/forum/#!topic/transit-developers/GFz5rTJTB0I)).

## [Mar 18, 2019](/content/2019/03/18/README.md)

### Local and regional groups / General GIS Applications for making transit visualizations

*   [Transit Techies NYC](https://transittechies.nyc/) - NYC-based in-person/online hybrid meetup. [Speaker list](https://transittechies.nyc/past) includes many contributors to this repo.

## [Feb 10, 2019](/content/2019/02/10/README.md)

### GTFS Data Collection and Maintenance Tools / Rust

*   [pfaedle (⭐300)](https://github.com/ad-freiburg/pfaedle) - Precise map-matching for GTFS using OpenStreetMap data

## [Jan 17, 2019](/content/2019/01/17/README.md)

### Native Apps (open source) / Rust

*   [Offi Directions](https://gitlab.com/oeffi/oeffi) - An Android app that provides trip planning, schedules, live departure times, and disruption information for transport authorities in Europe and beyond.

## [Jan 12, 2019](/content/2019/01/12/README.md)

### GTFS Courses

*   [Open Transit Data Toolkit](http://transitdatatoolkit.com/) - A series of lessons to help people utilize open transit data.

## [Nov 15, 2018](/content/2018/11/15/README.md)

### Agency Tools / General GIS Applications for making transit visualizations

*   [TNExT (⭐17)](https://github.com/ODOT-PTS/TNExT) - Transit Network Explorer Tool (TNExT) is a web-based software tool developed for the visualization, analysis, and reporting of regional and statewide transit networks in the state of Oregon.

## [Oct 18, 2018](/content/2018/10/18/README.md)

### GTFS Analysis Tools / Rust

*   [Peartree (⭐207)](https://github.com/kuanb/peartree) - A Python library for converting transit data into a directed graph for network analysis.
*   [transitr (⭐23)](https://github.com/tmelliott/transitr) - An R package for constructing and modelling a transit network in real time to obtain vehicle ETAs

## [Oct 04, 2018](/content/2018/10/04/README.md)

### GTFS Timetable Publishing Tools / Rust

*   [TimeTablePublisher (TTPUB) (⭐27)](https://github.com/OpenTransitTools/ttpub) - A web publishing system developed by TriMet that allows a transit agency to examine, modify, and transform raw scheduling data into easy-to-read timetables for customer information purposes

## [Sep 08, 2018](/content/2018/09/08/README.md)

### GTFS Realtime / Rust

*   [GTFS-realtime Autodoc](https://laidig.github.io/gtfs-rt-autodoc/index.html) - Automatically generated documentation for GTFS-realtime, generated from the official [GTFS-realtime protocol buffer specification (⭐1.1k)](https://github.com/google/transit/blob/master/gtfs-realtime/proto/gtfs-realtime.proto) and including some extensions.

## [Aug 29, 2018](/content/2018/08/29/README.md)

### Government reports / General GIS Applications for making transit visualizations

*   [TCRP G-16 Development of Transactional Data Specifications for Demand-Responsive Transportation (In progress)](http://apps.trb.org/cmsfeed/TRBNetProjectDisplay.asp?ProjectID=4120) - The objective of this research is to develop technical specifications for transactional data for entities involved in the provision of demand-responsive transportation.  Expected completion date is late 2018.

## [Jul 02, 2018](/content/2018/07/02/README.md)

### SIRI / Rust

*   [SIRI 2.0 Autodoc](https://laidig.github.io/siri-20-java/doc/) - Automatically generated documentation from the (incredibly well) annotated SIRI 2.0 Schema Definition.

## [Jun 20, 2018](/content/2018/06/20/README.md)

### GTFS Based Visualizations / Rust

*   [gtfspy-webviz (⭐67)](https://github.com/CxAalto/gtfspy-webviz) - Web application for animation and visualization of GTFS data using [gtfspy (⭐168)](https://github.com/CxAalto/gtfspy).

## [Jun 14, 2018](/content/2018/06/14/README.md)

### GTFS Realtime / Rust

*   [GTFS-realtime documentation (⭐1.1k)](https://github.com/google/transit/tree/master/gtfs-realtime).

## [May 04, 2018](/content/2018/05/04/README.md)

### Agency Tools / General GIS Applications for making transit visualizations

*   [RidePilot (⭐26)](https://github.com/camsys/ridepilot) - An open-source Computer Aided Scheduling and Dispatch (CASD) software system to meet the needs of small scale human service transportation agencies.

## [May 02, 2018](/content/2018/05/02/README.md)

### GTFS Realtime Convertors / Rust

*   [OrbCAD SQL Server to GTFS-realtime (⭐17)](https://github.com/CUTR-at-USF/HART-GTFS-realtimeGenerator/) - A Java-based command-line utility that extracts vehicle positions and trip updates information from an OrbCAD SQL Server and exports them to the GTFS-realtime TripUpdates and VehiclePositions formats.

## [Apr 25, 2018](/content/2018/04/25/README.md)

### GTFS Based Visualizations / Rust

*   [Mapnificent](https://www.mapnificent.net/) - Shows areas you can reach with public transport in a given time. Open-source [on GitHub (⭐407)](https://github.com/mapnificent/mapnificent), live at <https://www.mapnificent.net/>.

## [Apr 18, 2018](/content/2018/04/18/README.md)

### Agency Tools / General GIS Applications for making transit visualizations

*   [AC Transit RestroomFinder (⭐1)](https://github.com/actransitorg/ACTransit.RestroomFinder) - Pinpoints the nearest authorized restroom for bus operator and field staff, using GPS and on-screen map.
*   [AC Transit Training and Education Department (TED) application (⭐9)](https://github.com/actransitorg/ACTransit.Training) - This application supports the District's training operations for transportation and maintenance employees, primarily in the positions of Bus Operators and Heavy Duty Coach Mechanics (Apprentice and Journey), although the system supports new courses and apprenticeship programs.
*   [AC Transit Customer Relations application (CusRel) (⭐8)](https://github.com/actransitorg/ACTransit.CusRel) - Public transit ticketing system for customer issues and feedback with: inter-departmental routing with notifications, department/person assigments, simple workflow, ticket searching, pre-canned reports, daily reminders and more.

## [Apr 09, 2018](/content/2018/04/09/README.md)

### Community-maintained lists / General GIS Applications for making transit visualizations

*   [Vendors Providing GTFS Creation/Maintenance services](https://docs.google.com/spreadsheets/u/1/d/1Gc9mu4BIYC8ORpv2IbbVnT3q8VQ3xkeY7Hz068vT_GQ/pubhtml) - Add new vendors [here](http://goo.gl/forms/YDbPSPmufS).
*   [Entities Providing Transportation Software Development Consulting Services](https://docs.google.com/spreadsheets/u/1/d/1n44CNMCK1vt1nyrsdYz-KD_hYxUMNIm6Me69M6ROBIg/pubhtml) - Add new entities [here](http://goo.gl/forms/cc6kcVERuP).

## [Apr 02, 2018](/content/2018/04/02/README.md)

### GTFS Courses

*   [World Bank - "Intro. to GTFS" online course](https://olc.worldbank.org/content/introduction-general-transit-feed-specification-gtfs-and-informal-transit-system-mapping) - A free, online, self-paced course for learning about GTFS and GTFS-realtime.

### Transit agency data archives / Rust

*   [CapMetrics (⭐16)](https://github.com/scascketta/CapMetrics) - Historical vehicle locations for Austin's transit agency (CapMetro). Data is collected by [capmetricsd (⭐10)](https://github.com/scascketta/capmetricsd), a Go daemon.

### Proprietary (non-standard) vendor APIs / Rust

*   [Transport API](https://www.transportapi.com/) - REST API for aggregated transit data for the United Kingdom.  Fee-based access.
*   [NextBus API](http://www.nextbus.com/xmlFeedDocs/NextBusXMLFeed.pdf) - REST API for real-time vehicle, route, stop, and arrival data for agencies that have puchased NextBus's hardware and/or software.
*   [CityBikes](http://api.citybik.es) - REST API for aggregated bikeshare data from around the world. Powered by [pyBikes (⭐609)](https://github.com/eskerda/pybikes).

### Blog posts / General GIS Applications for making transit visualizations

*   [When(ish) is my bus? Data and code (⭐45)](https://github.com/mjskay/when-ish-is-my-bus) - The data and code (R) behind Whenish is my bus? Data includes three days of historical vehicle positions and the survey results.
*   ["Legacy AVL system? It's okay, join the club." by Kurt Raschke](https://kurtraschke.com/2015/01/legacy-avl-export) - Discussion of options for transforming legacy AVL system data into the GTFS-realtime format.
*   ["GTFS Best Practices now available!" by Sean Barbeau](https://medium.com/@sjbarbeau/gtfs-best-practices-now-available-88ac67194233) - Discusses some of the challenges of an open data format like GTFS and the GTFS Best Practices that were launched in early 2017 to help address data quality.
*   ["What's new in GTFS-realtime v2.0" by Sean Barbeau](https://medium.com/@sjbarbeau/whats-new-in-gtfs-realtime-v2-0-cd45e6a861e9) - Discuss the shortfalls in GTFS-realtime v1.0 and the improvements in v2.0.
*   ["AVL, CAD, and Real-Time Passenger Info for Beginners" by Tony Laidig](http://transitdata.net/avl-cad-and-real-time-passenger-info-for-beginners/) - Provides a general introduction to technology used to track vehicles.

### Academic papers / General GIS Applications for making transit visualizations

*   [Tang et al. - "Ridership effects of real-time bus information system: A case study in the City of Chicago"](https://www.sciencedirect.com/science/article/pii/S0968090X12000022) - Experiment in Chicago, IL showed modest increase in ridership when riders had access to real-time info via text message or email.
*   [Watkins et al. - "Where Is My Bus? Impact of mobile real-time information on the perceived and actual wait time of transit riders"](https://www.sciencedirect.com/science/article/pii/S0965856411001030) - Experiments in Seattl,e WA showed that riders perceived shorter bus wait times when they had access to real-time info via mobile apps.
*   [Brakewood et al. - “An experiment evaluating the impacts of real-time transit information on bus riders in Tampa, Florida”](https://www.sciencedirect.com/science/article/pii/S0965856414002146) - Controlled experiment in Tampa, FL showed that riders with access to real-time info via mobile apps perceived nearly 2 minute reduction in wait times compared to riders without real-time info.  Riders with real-time info also had decreases in anxiety and frustration and better reception of agency.
*   [Brakewood et al. - "The impact of real-time information on bus ridership in New York City"](https://www.sciencedirect.com/science/article/pii/S0968090X15000297) - Experiment in NYC showed that ridership increased on long routes when real-time info was made available to riders.

### Government reports / General GIS Applications for making transit visualizations

*   [APTA Policy Development and Research - Public Transportation Embracing Open Data](http://www.apta.com/resources/reportsandpublications/Documents/APTA-Embracing-Open-Data.pdf) - APTA's discussion of the benefits and challenges of open transit data (a short summary of the below TCRP report).

## [Mar 27, 2018](/content/2018/03/27/README.md)

### SIRI / Rust

*   [pysiri2validator (⭐1)](https://github.com/laidig/pysiri2validator) - Simple validator for SIRI 2.0 written in Python 3.

## [Jan 19, 2018](/content/2018/01/19/README.md)

### GTFS Realtime (and Other Real-time API) Archival Tools / Rust

*   [retro-gtfs (⭐59)](https://github.com/SAUSy-Lab/retro-gtfs) - A Python application that collects real-time data from the Nextbus API and archives it into the GTFS format (i.e., retrospective GTFS).

## [Jan 04, 2018](/content/2018/01/04/README.md)

### Pilot or development stage / Rust

*   [GTFS-plus (⭐23)](https://github.com/osplanning-data-standards/GTFS-PLUS) - A GTFS-based transit network format for *vehicle and capacity data* suitable for dynamic transit modeling developed by Puget Sound Regional Council, UrbanLabs LLC, LMZ LLC, and San Francisco County Transportation Authority.
*   [GTFS-stat (⭐4)](https://github.com/osplanning-data-standards/GTFS-STAT) - An extension to a GTFS transit network with additional files that contain performance data developed by UrbanLabs LLC and San Francisco County Transportation Authority.

## [Nov 29, 2017](/content/2017/11/29/README.md)

### GTFS Converters / Rust

*   [GTFS-OSM-Sync (⭐97)](https://github.com/CUTR-at-USF/gtfs-osm-sync) - A Java tool for synchronizing data in GTFS format with [OpenStreetMap.org](http://www.openstreetmap.org/).

## [Oct 06, 2017](/content/2017/10/06/README.md)

### GTFS Validators / Rust

*   [GTFS Data Package Specification (⭐18)](https://github.com/Stephen-Gates/GTFS) - A Data Package specification with validation accomplished with Good Tables. Includes a data package, schemas, tests, and uses South East Queensland GTFS data as an example.

## [Sep 23, 2017](/content/2017/09/23/README.md)

### GTFS Libraries / Python

*   [partridge (⭐185)](https://github.com/remix/partridge) - A fast, forgiving Python GTFS reader built on pandas DataFrames.

## [Jul 10, 2017](/content/2017/07/10/README.md)

### GTFS Data Collection and Maintenance Tools / Rust

*   [GTFS.html](https://gtfs.pleasantprogrammer.com) - An entirely browser-based tool to view GTFS feeds. Use it to view routes, stops, timetables, etc.

## [Jun 16, 2017](/content/2017/06/16/README.md)

### Web Apps (open source) / Rust

*   [Google I/O Transport Tracker (⭐584)](https://github.com/googlemaps/transport-tracker) - Shows shuttle arrival times for Google I/O conference, based on the open-source [transport-tracker project (⭐584)](https://github.com/googlemaps/transport-tracker).  Note: To implement this yourself, you need a [Google Maps APIs Premium Plan license](https://developers.google.com/maps/pricing-and-plans/).

## [Apr 07, 2017](/content/2017/04/07/README.md)

### GTFS Realtime Libraries & Demo Apps / Rust

*   [gtfs-realtime-bindings (⭐445)](https://github.com/google/gtfs-realtime-bindings) - The official bindings for Java, .NET, Node.js, Python, and Ruby generated from the official [GTFS-realtime protocol buffer specification (⭐1.1k)](https://github.com/google/transit/blob/master/gtfs-realtime/proto/gtfs-realtime.proto).

### GTFS Realtime (and Other Real-time API) Archival Tools / Rust

*   [gtfsrdb (⭐42)](https://github.com/CUTR-at-USF/gtfsrdb) - A Python tool that supports reading and archiving GTFS-realtime feeds into a database

### SIRI / Rust

*   [King County Metro Legacy AVL to SIRI (⭐2)](https://github.com/bdferris/onebusaway-king-county-metro/tree/master/onebusaway-king-county-metro-legacy-avl-to-siri) - Java-based tool to convert [King County Metro's](http://metro.kingcounty.gov/) Legacy AVL format to SIRI.
*   [SIRI REST Client (⭐26)](https://github.com/CUTR-at-USF/SiriRestClient/wiki) - An open-source Android library for interacting with the RESTful SIRI interface for real-time transit data, such as that currently being used by the [MTA Bus Time API](http://bustime.mta.info/wiki/Developers/SIRIIntro).
*   [SIRI 1.3 POJOs (Android-compatible) (⭐4)](https://github.com/CUTR-at-USF/onebusaway-siri-api-v13-pojos/wiki) - Android-compatible Plain Old Java Objects (POJOSs) used for data binding (deserliazing XML/JSON) responses for SIRI v1.3 APIs.  Used by the [SIRI REST Client (⭐26)](https://github.com/CUTR-at-USF/SiriRestClient/wiki).

## [Mar 03, 2017](/content/2017/03/03/README.md)

### Native Apps (closed source) / Rust

*   [Transit Display](http://transitdisplay.com/) - Multimodal and real-time transit display software.

## [Jan 28, 2017](/content/2017/01/28/README.md)

### Native Apps (open source) / Rust

*   [Transportr (⭐1.2k)](https://github.com/grote/Transportr) An Android app that uses [public-transport-enabler (⭐456)](https://github.com/schildbach/public-transport-enabler) in order to connect to many different transport networks worldwide.

## [Jan 03, 2017](/content/2017/01/03/README.md)

### GTFS Realtime Convertors / Rust

*   [NextBus API to GTFS-realtime (⭐16)](https://github.com/OneBusAway/onebusaway-gtfs-realtime-from-nextbus-cli/wiki) - A Java-based command-line utility to convert from the [NextBus API format](http://www.nextbus.com/xmlFeedDocs/NextBusXMLFeed.pdf) to GTFS-realtime.  Note that NextBus now directly offers a GTFS-realtime API for their products.  See [Cubic site](http://nextbus.cubic.com/Products/Real-Time-Rider-Information) and [this FAQ](https://medium.com/omnimodal/want-more-riders-open-up-your-nextbus-api-with-gtfs-realtime-7387c80f31e1#.pkuzizhl5).

## [Sep 21, 2016](/content/2016/09/21/README.md)

### Native Apps (closed source) / Rust

*   [Transit](http://transitapp.com/)

## [Sep 20, 2016](/content/2016/09/20/README.md)

### GTFS Libraries / JavaScript

*   [gtfs-sequelize (⭐20)](https://github.com/evansiroky/gtfs-sequelize) - Node.js library modeling the static GTFS using sequelize.js.

### GTFS Libraries / Python

*   [gtfslib-python (⭐44)](https://github.com/afimb/gtfslib-python) -  An open source library in python for reading GTFS files and computing various stats and indicators about Public Transport networks.

## [Jun 12, 2016](/content/2016/06/12/README.md)

### Web Apps (open source) / Rust

*   [Transitive.js (⭐701)](https://github.com/conveyal/transitive.js) - Creates a customizable web map layer of transit routes using Leaflet or D3.

## [May 19, 2016](/content/2016/05/19/README.md)

### Community / General GIS Applications for making transit visualizations

*   [Transit Developers mailing list](https://groups.google.com/forum/#!forum/transit-developers)

## [Mar 18, 2016](/content/2016/03/18/README.md)

### Hardware / Rust

*   [Bus Tracking GPS (⭐34)](https://github.com/herrdragon/busTrackingGps) - Code for Miami prototype of a cheap open-source solution to track transit buses.

## [Feb 17, 2016](/content/2016/02/17/README.md)

### Software for Creating APIs / Rust

*   [OpenTripPlanner](http://www.opentripplanner.org/) - An open source platform for multi-modal and multi-agency journey planning, as well as returning information about a multi-modal graph (using data sources such as GTFS and [OpenStreetMap](http://www.openstreetmap.org/)).

## [Jan 20, 2016](/content/2016/01/20/README.md)

### GTFS Realtime Utilities / Rust

*   [GTFS-realtime Nagio Plugin (⭐1)](https://github.com/OneBusAway/onebusaway-gtfs-realtime-nagios-plugin) - Provides a [Nagios](https://www.nagios.org/) plugin for monitoring a GTFS-realtime feed

### Native Apps (closed source) / Rust

*   [CityMapper](https://citymapper.com/)

## [Aug 31, 2015](/content/2015/08/31/README.md)

### GTFS Data Collection and Maintenance Tools / Rust

*   [bus-router (⭐42)](https://github.com/atlregional/bus-router) - Python script that generates missing shapes.txt for GTFS using routing from [Google Maps Directions API](https://developers.google.com/maps/documentation/directions/) or [OSRM (⭐8.3k)](https://github.com/Project-OSRM/osrm-backend/wiki/Server-api).

## [Aug 20, 2015](/content/2015/08/20/README.md)

### Native Apps (open source) / Rust

*   [OpenTripPlanner Android (⭐131)](https://github.com/CUTR-at-USF/OpenTripPlanner-for-Android/wiki) - An Android app for [OpenTripPlanner](http://www.opentripplanner.org/)
*   [OpenTripPlanner iOS (⭐67)](https://github.com/opentripplanner/OpenTripPlanner-iOS) - An iOS app for [OpenTripPlanner](http://www.opentripplanner.org/)

### Native Apps (closed source) / Rust

*   [Moovit](http://moovitapp.com/)

## [Aug 14, 2015](/content/2015/08/14/README.md)

### GTFS Libraries / Java

*   [OneBusAway GTFS Modules (⭐149)](https://github.com/OneBusAway/onebusaway-gtfs-modules/wiki) - A Java-based library for reading, writing, and transforming public transit data in the GTFS format, including database support.

### GTFS Realtime Libraries & Demo Apps / Rust

*   [GTFS-realtime Exporter (⭐21)](https://github.com/OneBusAway/onebusaway-gtfs-realtime-exporter/wiki) - A Java-based tool that assists in producing and sharing a GTFS-relatime feed.
*   [GTFS-realtime Alerts Producer Demo (⭐8)](https://github.com/OneBusAway/onebusaway-gtfs-realtime-alerts-producer-demo/wiki) - A Java-based demo project for producing GTFS-realtime Service Alerts.
*   [GTFS-realtime TripUpdates & VehiclePositions Producer Demo (⭐11)](https://github.com/OneBusAway/onebusaway-gtfs-realtime-trip-updates-producer-demo/wiki) - A Java-based demo project for producing GTFS-realtime TripUpdates (estimated arrivals) and Vehicle Positions.

### Web Apps (open source) / Rust

*   [GTFS-realtime Alerts Producer Web Application (⭐2)](https://github.com/OneBusAway/onebusaway-service-alerts) - A Java-based web application for producing GTFS-realtime Service Alerts.
*   [OpenTripPlanner Client GWT (⭐12)](https://github.com/mecatran/OpenTripPlanner-client-gwt) - A Google Web Toolkit-based web interface for OpenTripPlanner
*   [HRT BUS Web app (⭐18)](https://github.com/Code4HR/hrt-bus-api) - HRT Bus API publishes real time bus data from Hampton Roads Transit through an application programming interface for developers to make apps from it.
*   [Transit-Map (⭐369)](https://github.com/vasile/transit-map) - Web app that animates vehicles (markers) on a map using the public transport timetables to interpolate their positions along the routes (polylines).

### GTFS Realtime Convertors / Rust

*   [Syncromatics API to GTFS-realtime (⭐3)](https://github.com/CUTR-at-USF/bullrunner-gtfs-realtime-generator) - A Java-based command-line utility to convert from the [Syncromatics API](http://www.syncromatics.com/) format to GTFS-realtime TripUpdates and VehiclePositons.
*   [KV6,15,17, and ARNU to GTFS-realtime (⭐1)](https://github.com/bliksemlabs/bliksemintegration-realtime) - Java-based tool to process incoming KV6,15,17 and ARNU and match them to static transit data present in a RID integration database. It then proceeds to export this data as ARNU RITinfo, GTFS(realtime) and KV78turbo
*   [WMATA BusPositions API to GTFS-realtime (⭐12)](https://github.com/kurtraschke/wmata-gtfsrealtime) - Java-based tool to convert from WMATA's [BusPositions API](https://developer.wmata.com/docs/services/54763629281d83086473f231/operations/5476362a281d830c946a3d68) and Alert RSS feeds from [MetroAlerts](http://www.wmata.com/rider_tools/metro_service_status/rail_bus.cfm?) to GTFS-realtime TripUpdates, VehiclePositions, and Alerts feeds.
*   [SEPTA API to GTFS-realtime (⭐2)](https://github.com/kurtraschke/septa-gtfsrealtime) - Java-based tool to convert [SEPTA's](http://www.septa.org/) [real-time bus and rail data](http://www3.septa.org/hackathon/) to GTFS-realtime
*   [CTA API to GTFS-realtime (⭐4)](https://github.com/kurtraschke/ctatt-gtfsrealtime) - Java-based tool to convert [CTA's](http://www.transitchicago.com/) [Train Tracker data](http://www.transitchicago.com/developers/traintracker.aspx) to GTFS-realtime.
*   [Detroit DOT to GTFS-realtime (⭐2)](https://github.com/prashtx/ddot-avl) - Extract real-time info from [DDOT's](http://www.detroitmi.gov/How-Do-I/Locate-Transportation/Bus-Schedules) TransitMaster installation (database) and convert to GTFS-realtime
*   [Live Transit Event Trigger (⭐4)](https://github.com/ipublic/live_transit_event_trigger) - Extracts data from [Ride On's](http://www.montgomerycountymd.gov/dot-transit/) OrbCAD database and export as GTFS-realtime.
*   [SoundTransit to GTFS-realtime (⭐3)](https://github.com/bdferris/onebusaway-sound-transit-realtime) - Convert text file feed from [Sound Transit](http://www.soundtransit.org/) to GTFS-realtime
*   [Civic Transit (⭐4)](https://github.com/jestin/CivicTransit) - Screen-scrapes [KCATA’s](http://www.kcata.org/) TransitMaster WebWatch installation to produce a GTFS-realtime feed.

### GTFS Realtime Utilities / Rust

*   [GTFS-realtime Munin Plugin (⭐1)](https://github.com/OneBusAway/onebusaway-gtfs-realtime-munin-plugin) - Provides a [Munin](http://munin-monitoring.org/) plugin for logging information about a GTFS-realtime feed.

## [Aug 13, 2015](/content/2015/08/13/README.md)

### Software for Creating APIs / Rust

*   [OneBusAway](http://onebusaway.org/) - A Java app that consumes GTFS and GTFS-Realtime (along with [other formats (⭐243)](https://github.com/OneBusAway/onebusaway-application-modules/wiki/Real-Time-Data-Configuration-Guide)) and turns them into an easy to use REST API.