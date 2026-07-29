# Research: A Paid, Privacy-Protecting Alternative to Google Maps

*Research compiled July 2026.*

The idea: a maps product with the Google Maps experience, funded by subscriptions instead of
advertising and data collection. This document covers (1) whether it has already been done,
(2) what datasets exist and what they cost, (3) the challenges a small team would face
replicating the Google Maps experience, and (4) a recommended order for tackling them.

---

## 1. Has this already been done?

**Partially. The exact positioning — full Google Maps breadth, paid, private — is still open.**

| Product | Model | Privacy stance | Gap vs. Google Maps |
|---|---|---|---|
| [Kagi Maps](https://kagi.com/maps/) | Bundled with paid Kagi search subscription | No tracking or location-history storage | Web-only; no turn-by-turn navigation app |
| [Magic Earth / Magic Lane](https://europeanpurpose.com/tool/magic-earth) | Went freemium/paid in early 2026 | No personal data collection, no profiles | Smaller POI/search depth; brand awareness |
| [OsmAnd](https://tuta.com/blog/google-maps-alternatives-foss) | Freemium + paid subscription | Non-personalized data only; no ad funding | Power-user UX; search quality; no traffic |
| Sygic | Paid premium navigation | Deletes data on app removal | Navigation-only, not a general maps product |
| [Organic Maps / CoMaps](https://privacysavvy.com/security/safe-browsing/google-maps-alternatives/) | Free, donations, open source | No tracking, fully offline capable | No revenue to fund traffic/imagery/search investment |
| Apple Maps | Free (hardware-subsidized) | Heavily privacy-marketed | Not available cross-platform; sets "privacy is free" expectation |

Takeaways:

- **Kagi Maps proves the business model** (users pay for privacy-respecting search) but hasn't
  built the navigation experience.
- **Magic Earth's 2026 move to paid** shows others see the same opportunity.
- **Organic Maps / CoMaps prove the offline, on-device privacy architecture** works and is loved,
  but donations can't fund the expensive layers (traffic, imagery, POI freshness).
- Nobody has combined all three: breadth, paid, private. The gap is not the base map — it is
  **live traffic, rich/fresh POIs with reviews, and imagery**.

## 2. Datasets: availability, licensing, costs, limits

The base mapping stack that cost hundreds of millions to build a decade ago is now free or
nearly free. The genuinely expensive layers are traffic, high-resolution imagery, and POI
freshness.

| Layer | Best options | License / cost | Limits & catches |
|---|---|---|---|
| **Base map** | [OpenStreetMap](https://www.geopostcodes.com/blog/open-street-map-alternative/) | ODbL, free | Share-alike applies to derived *databases* (care needed when mixing proprietary data); quality varies by region |
| **Base map (alt)** | [Overture Maps](https://wiki.openstreetmap.org/wiki/Overture_Maps) (Meta, Microsoft, AWS, TomTom consortium) | CDLA-Permissive 2.0, free | Periodic releases rather than live edits; built for commercial reuse |
| **POIs** | [Foursquare Open Source Places](https://opensource.foursquare.com/os-places/) — 100M+ places, [also merged into Overture](https://docs.overturemaps.org/blog/2025/09/24/release-notes/) | Apache 2.0, free, commercial use OK | 22 core attributes, monthly updates; **no photos, reviews, or verified live hours** |
| **Geocoding / search** | OSM + OpenAddresses via Nominatim, [Pelias, or Photon](https://wcedmisten.fyi/post/self-hosting-osm/) | Open source, free | Planet-scale Nominatim needs ~1.3–1.6 TB PostGIS; Photon ~80 GB; quality well below Google for fuzzy/intent queries |
| **Routing** | [OSRM, Valhalla, GraphHopper](https://www.pistack.xyz/posts/2026-04-25-graphhopper-vs-osrm-vs-valhalla-self-hosted-routing-engines-guide-2026/) | Open source, free | Planet OSRM: ~55 GB RAM; Valhalla: ~100 GB disk; thousands of queries/sec on one server; **no live traffic** |
| **Live traffic** | TomTom, HERE, INRIX | Commercial, custom quotes; [TomTom's APIs are usage-priced](https://docs.tomtom.com/pricing) | Expensive at consumer scale; building your own probe-based traffic contradicts the privacy promise |
| **Satellite imagery** | Free: Sentinel-2 (10 m global), NAIP (US aerial). Commercial: Bing basemap, Maxar Vivid (30 cm global), Airbus | [Basemap licenses from ~€5k/yr; premium subscriptions ~$30k+/yr; VHR archive $15–30/km²](https://geoawesome.com/demystifying-satellite-data-pricing-a-comprehensive-guide/) | A consumer-grade global 30 cm layer is a real recurring cost |
| **Street-level imagery** | [Mapillary](https://www.mapillary.com/open-data) (CC-BY-SA, Meta-hosted), [Panoramax](https://tzovar.as/open-source-streetview/) (fully open stack, IGN-backed), KartaView | Open | Coverage sparse and non-panoramic compared to Street View |
| **Transit** | GTFS / GTFS-RT feeds from agencies; Transitland / MobilityData registries | Mostly open | Per-agency wrangling; realtime coverage gaps |
| **Tile hosting** | Self-host: [Protomaps PMTiles](https://protomaps.com/about) — the whole planet is one ~120 GB file on object storage + CDN. Hosted: [Stadia Maps from $25/mo](https://stadiamaps.com/pricing/), MapTiler (free ≤100k loads), Mapbox (~$2/1k map loads past free tier), Geoapify (dedicated ~€700/mo) | Cheap | — |

Benchmark: Google Maps Platform's free tier is roughly 28,500 map loads/month, with steep
per-1,000 pricing beyond it — one reason an OSM-based stack is attractive economically as
well as for privacy.

## 3. Challenges for a small team, ranked by pain

1. **Search quality.** Google's typo-tolerant, multilingual, intent-aware search ("pizza near
   me open now") is its deepest moat. Open geocoders are noticeably worse, and this is where
   users judge a maps app in the first 30 seconds.
2. **POI freshness, hours, photos, reviews.** Google gets this data free from businesses and
   users at billion-user scale. Open datasets give names and coordinates, not "closes at 9pm"
   reliability or photos of the menu.
3. **Traffic and accurate ETAs without surveillance.** The core paradox: Google's traffic *is*
   mass location tracking. Options: (a) license TomTom/HERE data through an anonymizing proxy so
   the provider never sees user identity, (b) anonymized/differentially-private on-device
   aggregation, (c) launch without traffic and be honest about it.
4. **Turn-by-turn navigation UX.** Rerouting, lane guidance, speed limits, voice. Engineering-
   heavy but tractable — Valhalla/GraphHopper provide the engine, and Organic Maps demonstrates
   fully on-device navigation (a privacy *feature*: the route never leaves the phone).
5. **Imagery.** Satellite is expensive at high resolution; street-level open data is sparse.
   Likely a "later or never" feature for a small team.
6. **Infrastructure cost and scale.** Now genuinely the easy part: a planet vector map is one
   PMTiles file behind a CDN; planet routing runs on a single large server.
7. **Business reality.** Converting users from an excellent free product; earning trust that the
   privacy claims are real (open-source clients, audits, and anonymous payment options help —
   see Mullvad's playbook); the "privacy is free" expectation set by Apple Maps.

## 4. Recommended build order

**Phase 1 — MVP (validate that anyone will pay).**
Vector base map from Overture/OSM (Protomaps self-hosted, or Stadia/MapTiler while small);
search via Photon/Pelias plus Foursquare OS Places POIs; offline map downloads; zero telemetry;
privacy-respecting billing (Kagi/Mullvad model). Achievable by 2–3 engineers. Web + one mobile
platform.

**Phase 2 — Navigation.**
On-device turn-by-turn routing (privacy win and offline win), then voice guidance and
rerouting polish. This is the point where the product becomes a Google Maps *replacement*
rather than a map viewer.

**Phase 3 — Differentiators.**
Transit directions via GTFS for launch cities; curated/enriched POI data (hours verification,
menus) for a small set of launch metros rather than shallow global coverage; no-account mode.

**Phase 4 — Traffic.**
License a commercial feed (TomTom/HERE) behind a privacy proxy once subscriber revenue can
carry the cost. Re-evaluate on-device anonymized aggregation as the user base grows.

**Phase 5 — Imagery.**
Free Sentinel-2/NAIP satellite layer first; Panoramax/Mapillary integration for street-level.
Defer global 30 cm imagery until revenue justifies it.

**Strategic logic:** build the cheap-but-good base first, spend scarce engineering on search
quality (the make-or-break), solve traffic with money rather than user data, and treat imagery
as a luxury. Depth-first in a few launch cities beats shallow global parity — Google wins any
breadth contest, but a paid product can win on being *better where its users actually live*.

---

## Sources

- Google Maps alternatives roundups: [Tuta](https://tuta.com/blog/google-maps-alternatives-foss), [PrivacySavvy](https://privacysavvy.com/security/safe-browsing/google-maps-alternatives/), [ExtremeVPN](https://extremevpn.com/blog/google-maps-alternatives/), [ExpressVPN](https://www.expressvpn.com/blog/google-maps-alternatives/)
- [Kagi Maps](https://kagi.com/maps/) and [Kagi Maps docs](https://help.kagi.com/kagi/maps/)
- [Magic Earth review / 2026 pricing change](https://europeanpurpose.com/tool/magic-earth), [Magic Earth knowledge base](https://kb.above.im/magic-earth/)
- [Overture Maps Foundation](https://en.wikipedia.org/wiki/Overture_Maps_Foundation), [OSM wiki on Overture](https://wiki.openstreetmap.org/wiki/Overture_Maps), [OSM vs Overture comparison](https://giscarta.com/blog/openstreetmap-vs-overture-maps-which-is-right-for-your-project)
- [Foursquare Open Source Places](https://opensource.foursquare.com/os-places/), [announcement](https://foursquare.com/resources/blog/products/foursquare-open-source-places-a-new-foundational-dataset-for-the-geospatial-community/), [Overture 2025-09-24 release notes (FSQ merge)](https://docs.overturemaps.org/blog/2025/09/24/release-notes/), [analysis by Simon Willison](https://simonwillison.net/2024/Nov/20/foursquare-open-source-places/)
- Self-hosting the stack: [wcedmisten's self-hosted OSM writeup](https://wcedmisten.fyi/post/self-hosting-osm/), [routing engine comparison (Pi Stack)](https://www.pistack.xyz/posts/2026-04-25-graphhopper-vs-osrm-vs-valhalla-self-hosted-routing-engines-guide-2026/), [OSRM vs Valhalla vs GraphHopper](https://sumguy.com/osrm-vs-valhalla-vs-graphhopper/), [Protomaps](https://protomaps.com/about)
- Traffic: [TomTom pricing docs](https://docs.tomtom.com/pricing), [TomTom traffic data handling](https://developer.tomtom.com/blog/spotlight/understanding-how-tomtom-handles-data-used-traffic-api/), [INRIX–TomTom partnership](https://inrix.com/press-releases/inrix-tomtom-partnership-comprehensive-traffic-enabled-content-services/)
- Satellite imagery pricing: [Geoawesome pricing guide](https://geoawesome.com/demystifying-satellite-data-pricing-a-comprehensive-guide/), [OnGeo pricing guide](https://ongeo-intelligence.com/blog/satellite-imagery-pricing-guide), [LAND INFO pricing](https://landinfo.com/satellite-imagery-pricing/), [SkyWatch](https://skywatch.com/satellite-imagery-pricing-what-you-need-to-know/)
- Street-level imagery: [Mapillary open data](https://www.mapillary.com/open-data), [Panoramax overview](https://tzovar.as/open-source-streetview/), [Mapillary US public imagery](https://blog.mapillary.com/update/2024/07/08/expanding-public-street-level-imagery-access.html)
- Hosted map API pricing: [Stadia Maps](https://stadiamaps.com/pricing/), [Mapbox](https://www.mapbox.com/pricing), [Geoapify](https://www.geoapify.com/pricing/), [Mapbox pricing analysis](https://apicostcalc.com/mapbox.html)
