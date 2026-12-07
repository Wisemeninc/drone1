# DIY FPV Drone Build Guide

Complete reference for building a 5" FPV quadcopter from scratch, focused on outdoor flying under Danish and EU regulations.

Covers everything from component selection to soldering, budget planning, range optimization, and legal requirements — all in one place.

## Documentation

| Document | Description |
|----------|-------------|
| [BUILD-GUIDE.md](./BUILD-GUIDE.md) | Main guide — assembly sequence, simulator advice, build order |
| [COMPONENTS.md](./COMPONENTS.md) | Every component category with specific models, pros/cons, and recommendations |
| [BUDGET-TIERS.md](./BUDGET-TIERS.md) | Budget, mid-range and premium builds with itemized aircraft, packs and gear costs (budget in EUR, mid-range and premium in USD) |
| [SHOPPING-LIST.md](./SHOPPING-LIST.md) | Copy-paste shopping lists for each budget tier |
| [SHOPPING-LIST-ALIEXPRESS-QUAD.md](./SHOPPING-LIST-ALIEXPRESS-QUAD.md) | Quad-only (no batteries/support/soldering), direct AliExpress links per tier |
| [SHOPPING-LINKS-EU.md](./SHOPPING-LINKS-EU.md) | EU-based FPV shops, Amazon.de, and AliExpress links |
| [SOLDERING-GUIDE.md](./SOLDERING-GUIDE.md) | Tools, techniques, joint types, and beginner tips |
| [TRADE-OFFS.md](./TRADE-OFFS.md) | Distance vs Speed vs Flight Time decision matrix |
| [DISTANCE-RANGE.md](./DISTANCE-RANGE.md) | Range limits by build type, video system, and battery |
| [7-INCH-LONG-RANGE.md](./7-INCH-LONG-RANGE.md) | 7-inch Li-ion builds. Battery alone gives roughly 8–21 km one way on paper; video-link reach and legal VLOS are much shorter. |
| [BVLOS-RELAY-DRONE.md](./BVLOS-RELAY-DRONE.md) | Relay drone design — BVLOS via aerial signal repeater, mesh radios, regulatory |
| [REGULATIONS.md](./REGULATIONS.md) | Danish and EU EASA drone rules, registration, airspace |
| [VIDEOS.md](./VIDEOS.md) | Curated YouTube tutorials — soldering, building, flying, iNav |
| [TEENS.md](./TEENS.md) | Getting started for ages 12–15, with a staged path, a parent guide and Danish pilot-age rules |
| [2026-12-UPDATE.md](./2026-12-UPDATE.md) | **December 2026 update** — Danish Remote ID is law from 1 January 2027, Betaflight 2026.12.1, and the corrections found in the December review |
| [2026-UPDATES.md](./2026-UPDATES.md) | 2026 changes including Betaflight 2026.12.1 (2 December, previous stable 2026.6.2), ELRS 4.1, TX16S MK3 and Danish Remote ID |

## Quick Start

1. **Buy a radio** (RadioMaster Pocket or Zorro with ELRS)
2. **Fly a simulator** for 2–4 weeks (Velocidrone, Liftoff, or TRYP FPV)
3. **Pick a budget tier** from [BUDGET-TIERS.md](./BUDGET-TIERS.md)
4. **Order parts** using [SHOPPING-LINKS-EU.md](./SHOPPING-LINKS-EU.md)
5. **Build** following [BUILD-GUIDE.md](./BUILD-GUIDE.md) and [SOLDERING-GUIDE.md](./SOLDERING-GUIDE.md)
6. **Prepare for Open A3:** Get third-party liability insurance, [register the operator](https://www.droneregler.dk/fritidsdroneflyvning/registrer-dig-som-privat-droneoperatoer), mark the quad, obtain the A1/A3 certificate, prepare a five-year flight log and check [Dronezoner](https://www.droneregler.dk/dronezoner) before flying.

## Key Specs (Standard 5" Build)

| Spec | Value |
|------|-------|
| Prop size | 5 inch |
| Weight | 500–700g (requires registration) |
| Flight time | Estimated 3–8 min (LiPo), depending on the build and flying style |
| Video link reach | Analog reach varies by equipment and interference. DJI quotes 6 km CE for O4 and O4 Wide and 8 km CE for O4 Pro in unobstructed tests with Goggles 3/N3. Actual flight distance depends on unaided VLOS and local restrictions. [DJI specs](https://www.dji.com/o4-air-unit/specs) |
| Flight controller | Betaflight or iNav |
| Radio protocol | ExpressLRS (ELRS) |
| EU category | Open A3 for this privately built 5-inch quad |

## Regulations (Denmark / EU)

This guide follows Danish and EU EASA regulations:

- **Operator registration** in Open is required at 250 g MTOM or more, above 80 J of impact energy transferable to a person, or with a sensor capable of capturing personal data unless the drone complies with the Toy Safety Directive. [EU 2019/947 Article 14(5)](https://www.easa.europa.eu/en/document-library/easy-access-rules/online-publications/easy-access-rules-unmanned-aircraft-systems?erules-id=ERULES-1963177438-15489)
- **A1/A3 online exam** required for this build (40 questions, DKK 130 for three attempts in 2026). [Danish 2026 fees](https://www.en.droneregler.dk/fees-and-charges)
- **120 m from the closest point of the earth's surface** is the normal Open-category limit.
- **Unaided visual line of sight (VLOS)** at all times. With outdoor FPV goggles in Open, an observer beside you must keep the aircraft in unaided sight and communicate clearly with you. [Danish FPV rules](https://www.droneregler.dk/fpv-droneflyvning-med-kamerabriller)
- **Open A3 separation** is at least 150 m horizontally from residential, commercial, industrial and recreational areas, including on private land. Plan the flight so no uninvolved person is endangered. If someone enters, apply the 1:1 height-to-horizontal-distance rule and stop as needed, no later than 30 m. [Danish Open-category guidance](https://www.droneregler.dk/lister/publikationer/2024/den-aabne-kategori)
- **Danish liability insurance and logbook** are already required for this build outside the relevant exemptions. Minimum cover is 0.75 million SDR. Keep flight logs for five years and show them to Trafikstyrelsen on request. From 1 January 2027, show them to police on request too. [BEK 1649 §§4–5](https://www.retsinformation.dk/eli/lta/2023/1649) · [BEK 1025 §§6–7](https://www.retsinformation.dk/eli/lta/2026/1025)
- **Danish direct Remote ID** applies to this camera-equipped build from 1 January 2027, with approved-area exemptions. BEK 1649 applies through 31 December 2026. BEK 1025 applies from 1 January 2027. [BEK 1025 §4](https://www.retsinformation.dk/eli/lta/2026/1025)
- Check airspace before each flight. [Dronezoner](https://www.droneregler.dk/dronezoner)

See [REGULATIONS.md](./REGULATIONS.md) for full details.

## License

Personal reference. Use at your own risk — always verify current regulations with official sources.
