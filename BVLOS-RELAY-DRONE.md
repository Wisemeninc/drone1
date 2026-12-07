# BVLOS Relay Drone — Design Reference

How to build a drone that **relays video and control signals** to another drone operating **Beyond Visual Line Of Sight (BVLOS)**.

A relay drone is a flying signal repeater. It loiters at altitude between the operator and the mission drone, bypassing terrain, buildings, and the curvature of the Earth that would otherwise block direct RF.

> **Heads up — legal reality first.** EU BVLOS operations fall outside Open and require the applicable Specific-category authorisation, standard-scenario declaration or LUC privilege, or the Certified-category route. See [REGULATIONS.md](./REGULATIONS.md) and [Regulatory](#regulatory) before planning flight tests.

---

## Table of Contents

1. [Concept and Physics](#concept-and-physics)
2. [System Architecture](#system-architecture)
3. [Airframe Selection](#airframe-selection)
4. [RF Relay Payload](#rf-relay-payload)
5. [Onboard Compute](#onboard-compute)
6. [Antenna Design](#antenna-design)
7. [Software Stack](#software-stack)
8. [Power and Endurance](#power-and-endurance)
9. [Regulatory](#regulatory)
10. [Build Roadmap](#build-roadmap)
11. [References](#references)

---

## Concept and Physics

### Why a relay is needed

Standard FPV/control links (2.4 GHz, 5.8 GHz, 900 MHz) are **line-of-sight** RF. As soon as terrain, buildings, foliage, or the Earth itself obstructs the path, signal collapses. The radio horizon at ground level is roughly:

```
d_km ≈ 3.57 × (√h1 + √h2)        where h is antenna height in meters
```

| Operator height | Drone height | Horizon distance |
|----------------:|-------------:|-----------------:|
| 2 m | 50 m | ~30 km |
| 2 m | 120 m | ~44 km |
| 2 m | 400 m | ~76 km |
| 2 m | 500 m (relay) | ~85 km |

The 300–500 m examples illustrate geometric radio horizon. A test at those heights needs the applicable approval in advance. Even a lower test must meet the local geo-zone limits and the conditions for the operation.

### The two legs

```
Operator ────leg A────► Relay ────leg B────► Mission Drone
         (uplink)              (downlink)
```

- **Leg A** (operator ↔ relay): typically longer, optimised with directional/high-gain antennas
- **Leg B** (relay ↔ mission): omnidirectional, the mission drone can move freely

The two legs **must use different frequencies** or be time-division multiplexed; otherwise the relay receiver desensitises against its own transmitter (self-interference).

---

## System Architecture

```
┌──────────────────┐       RF leg A      ┌──────────────────┐
│   Ground Station │ ◄───────────────────► │   Relay Drone    │
│   (operator)     │     MAVLink + video   │  approved height │
│   - Mission      │                       │   - SBC          │
│     Planner      │                       │   - 2× radios    │
│   - QGC          │                       │   - Loiter loop  │
└──────────────────┘                       └────────┬─────────┘
                                                    │
                                                 RF leg B
                                                    │
                                           ┌────────▼─────────┐
                                           │  Mission Drone   │
                                           │  - Cargo / cam / │
                                           │    survey        │
                                           └──────────────────┘
```

Components:

| Block | Function | Typical Hardware |
|-------|----------|------------------|
| Ground Station | Operator UI, mission planning | Laptop + telemetry radio |
| Long-range uplink | Operator ↔ relay link | Region-appropriate IP radio or serial telemetry modem |
| Relay airframe | Carry payload, loiter high | Fixed-wing or large multirotor |
| Relay SBC | IP forwarding / MAVLink routing | Raspberry Pi CM4, Jetson Orin Nano |
| Short-range downlink | Relay ↔ mission link | 5.8 GHz mesh or P2P radio |
| Mission drone | Actual payload carrier | Any ArduPilot/PX4 platform |

---

## Airframe Selection

### Why fixed-wing is preferred for the relay

Fixed-wings generally draw less propulsion power in slow cruise than multirotors draw in hover. Using the figures below, 216 Wh supplies **37–65 min** at 200–350 W for multirotor propulsion alone, before payload draw and reserve. The fixed-wing estimate includes relay electronics.

**Recommended fixed-wing platforms:**

| Platform | Wingspan | Endurance | Why |
|----------|---------:|----------:|-----|
| [Skywalker X8](https://www.banggood.com/Skywalker-X8-2120mm-Wingspan-EPO-FPV-RC-Airplane-Flying-Wing-KIT-p-1104501.html) | 2.12 m | 60–120 min | Cheap, huge payload bay, proven UAV platform. See [RCGroups build thread](https://www.rcgroups.com/forums/showthread.php?1840543-Skywalker-X8-FPV) for tuning. |
| [Reptile S800 V2 / Sky Shadow](https://www.banggood.com/Reptile-S800-SKY-SHADOW-820mm-Wingspan-FPV-EPP-Flying-Wing-Racer-RC-Airplane-KIT-p-1108279.html) | 0.82 m | 30–60 min | Compact, easy hand-launch. See [RCGroups build thread](https://www.rcgroups.com/forums/showthread.php?3426643-Reptile-skyshadow-S800-build). |
| [Foxtech Nimbus VTOL](https://www.foxtechfpv.com/) | 1.8 m | 60–90 min | VTOL — no runway needed (search "Nimbus" on foxtechfpv.com) |
| [Believer 1960mm](https://www.aliexpress.com/wholesale?SearchText=Believer+1960mm+UAV) | 1.96 m | 90+ min | Designed for aerial survey, big payload bay. MakeFlyEasy original airframe — listings rotate often; see [RCGroups build thread](https://www.rcgroups.com/forums/showthread.php?2984973-Believer-Twin-tractor-1960mm-Mapping-FPV-Plane-full-review-mods-owner-s-thread) for setup. |

### When to use a multirotor

- Operator needs the relay to **stay over a fixed point** without orbiting (legal restriction, obstacle, antenna alignment)
- No runway or launch space available and VTOL fixed-wing is out of budget
- Short missions (< 30 min)

Recommended: heavy-lift hex or octo (Tarot T18, Tarot X6) with high-capacity Li-Ion pack for max hover time.

### Tether option

For permanent operations, a **tethered multirotor** with power-over-cable eliminates battery life concerns entirely. Vendors: [Elistair](https://elistair.com/), [Hoverfly](https://hoverflytech.com/).

---

## RF Relay Payload

This is the heart of the system. Two architectural approaches:

### Option A — Mesh Radio (recommended)

A single product family handles both legs of the link via mesh routing. Cleanest, fewest moving parts.

| Vendor / Product | Band | Range per hop | Notes |
|------------------|------|--------------:|-------|
| [Doodle Labs](https://doodlelabs.com/) Helix Mesh Rider | 2.2 / 2.4 / 5.1–5.9 GHz | 5–20 km | Industry standard for UAV mesh, MIMO |
| [Doodle Labs](https://doodlelabs.com/) Mesh Rider Radio | Multiple bands | 5–50 km | Proven on Skydio, Teal, Parrot UAVs |
| [Microhard](https://www.microhardcorp.com/) pDDL series | 2.4 / 900 MHz | 20–80 km | IP mesh, ruggedised |
| [Silvus StreamCaster](https://silvustechnologies.com/products/) | L/S/C-band | 50+ km | Military MANET, expensive |
| [Rajant](https://rajant.com/) Kinetic Mesh (BreadCrumb) | Multiple | Variable | Industrial multi-radio mesh |
| [Persistent Systems Wave Relay MPU5](https://www.persistentsystems.com/mpu5/) | Multiple | 10+ km | Military MANET |

### Option B — Dual-Radio Bridge (DIY-friendly)

Two independent radios bridged by an SBC. Use the interface appropriate to the radios and verify spectrum conditions for each leg.

```
[Operator] ── RF leg A ── [Radio A] ── [SBC] ── [Radio B] ── RF leg B ── [Mission]
                                        │
                              IP or serial telemetry
```

Common radio choices for the legs. RFDesign’s SiK modems carry serial telemetry. Use IP radios for native IP forwarding. Radio range figures are link estimates and depend on the exact hardware, settings and conditions.

| Radio | Band | Range | Use case |
|-------|------|------:|----------|
| [RFD900x / RFD900x-US](https://rfdesign.com.au/modems/) | 902–928 MHz | Manufacturer line-of-sight figure depends on settings | US-band serial SiK telemetry. Outside Danish licence-free FPV conditions at the reference settings. |
| [RFD868x-EU](https://rfdesign.com.au/modems/) | EU-locked 869 MHz channels | Depends on settings and conditions | Region-specific certified serial SiK modem. The unlocked RFD868x is a separate variant. |
| [TBS Crossfire](https://www.team-blacksheep.com/products/prod:crossfire_tx) | 868/915 MHz | Configuration-dependent | Control link. Match the exact regional variant to local conditions. |
| [ExpressLRS (ELRS)](https://www.expresslrs.org/) | 868/915 MHz or 2.4 GHz, hardware-dependent | Packet-rate-specific distance records | Control link. Use compatible hardware and verify the regional domain and spectrum conditions. |
| Dragon Link Advanced ([RCGroups thread](https://www.rcgroups.com/forums/showthread.php?2557039-Dragon-Link-Advanced-Bi-Directional-Long-Range-UHF)) | 433/915 MHz | 40+ km | Long-range UHF control |
| [Ubiquiti Bullet AC / Rocket M](https://store.ui.com/us/en/category/wireless-airmax-5ghz) | 2.4/5 GHz | Variable | Cheap IP backhaul, repurposed |

For video specifically:

| Product | Use | Notes |
|---------|-----|-------|
| [DJI O4 Air Unit Pro](https://www.dji.com/o4-air-unit/specs) | Digital FPV video | DJI quotes 8 km CE / 15 km FCC with Goggles 3/N3 in unobstructed, interference-free tests. |
| [Walksnail Avatar HD](https://caddxfpv.com/) | Digital FPV video | Open-ish, repeater-friendly (search "Walksnail" on caddxfpv.com) |
| [HDZero](https://www.hd-zero.com/) | Digital FPV video | Low latency, line-of-sight |
| Analog 5.8 GHz VTX + RX | Legacy video | Easy to repeat, very tolerant |

---

## Onboard Compute

The SBC's job: **route packets between the two radios**, optionally do MAVLink rewriting, compress video, log telemetry, and run failsafe logic.

| Board | Power | Use case |
|-------|------:|----------|
| [Raspberry Pi CM4](https://www.raspberrypi.com/products/compute-module-4/) | 3–7 W | Best general-purpose, mature ecosystem |
| [Raspberry Pi Zero 2 W](https://www.raspberrypi.com/products/raspberry-pi-zero-2-w/) | 1–2 W | Minimum viable, light builds |
| [NVIDIA Jetson Orin Nano](https://developer.nvidia.com/embedded-computing) | 7–15 W | Video transcoding, onboard AI |
| [Khadas VIM4](https://www.khadas.com/vim4) | 5–10 W | Powerful, good video HW accel |
| [BeagleBone Blue](https://www.beagleboard.org/boards/beaglebone-blue) | 2–4 W | Designed for robotics, has IMU built in |
| [Holybro Pixhawk RPi CM4 Baseboard](https://holybro.com/) | n/a | Integrates CM4 directly with Pixhawk (search "CM4 baseboard" on holybro.com) |
| [ModalAI VOXL 2](https://www.modalai.com/products/voxl-2) | 5–10 W | Purpose-built autonomy SBC |

**OS:** Raspberry Pi OS Lite, Ubuntu Server, or Armbian. Disable everything you don't need (desktop, audio, Bluetooth) to reduce RF noise and power draw.

---

## Antenna Design

This is where most amateur relay projects fail. Two physically-close transceivers on different bands still interfere; antenna design is non-optional.

### Principles

1. **Frequency separation** — minimum 1 GHz between leg-A and leg-B bands if possible
2. **Spatial separation** — antennas ≥ 1 m apart on the airframe, or ≥ 30 cm with shielding
3. **Polarisation separation** — leg A vertical, leg B circular (RHCP) for additional isolation
4. **Filtering** — band-pass filters on each radio to suppress out-of-band noise

### Antenna types

| Antenna | Pattern | Use |
|---------|---------|-----|
| Dipole / monopole | Omnidirectional, 2–3 dBi | Mission-leg downlink (drone roams freely) |
| Circular polarised (cloverleaf / Pagoda) | Omni, 1–2 dBi, multipath resistant | Video links, FPV downlink |
| Patch antenna | Directional, 8–14 dBi | Operator-side high-gain dish |
| Yagi | Highly directional, 12–18 dBi | Long-range operator uplink, point at relay |
| Helical | Directional, circular pol, 10–15 dBi | Long-range with multipath rejection |
| MIMO / sector | Multi-beam | Mesh radios with diversity |

**Vendors:**

- [TrueRC](https://www.truerc.com/) — circular polarised FPV antennas (Singularity, AXII)
- Menace RC — fold-over patch and helical (search "Menace RC" via AliExpress / Banggood)
- [VAS / VideoAerialSystems](https://videoaerialsystems.com/) — IBCrazy designs, long-range
- Maple RF / Maple Wireless — IBCrazy / Andrew Newton designs (often sold via VAS resellers)
- Pulse Larsen — industrial UAV antennas (search "Pulse Larsen UAV" — vendor consolidated under [Yageo Group (Pulse Electronics)](https://yageogroup.com/products/Antennas,%20RF%20&%20Microwave))
- [PCTEL](https://www.pctel.com/) — UAV omnis and patches

### Practical layout for a fixed-wing relay

```
       ╔═══ Fuselage top ════════════════════════════════╗
       ║                                                  ║
       ║   [Uplink yagi/patch]              [Downlink omni]
       ║   pointed back                     vertical, on
       ║   toward operator                  tail boom
       ║                                                  ║
       ╚══════════════════════════════════════════════════╝
                          ≥ 1 m separation
```

---

## Software Stack

### MAVLink routing

The relay needs to forward MAVLink between operator and mission drone, possibly while injecting its own telemetry stream.

**[mavlink-router](https://github.com/mavlink-router/mavlink-router)** — the canonical relay. Example config:

```ini
[General]
TcpServerPort=5760
ReportStats=false

[UartEndpoint to-mission]
Device = /dev/ttyUSB0
Baud = 57600

[UdpEndpoint to-operator]
Mode = Normal
Address = 192.168.1.10
Port = 14550
```

Alternative: **[MAVProxy](https://ardupilot.org/mavproxy/)** with `--out` flags to fan out streams.

### Video pipeline

[**GStreamer**](https://gstreamer.freedesktop.org/) handles low-latency RTP forwarding:

```bash
# On relay: receive video from mission drone, forward to operator
gst-launch-1.0 -v \
  udpsrc port=5600 caps='application/x-rtp,encoding-name=H264' ! \
  udpsink host=192.168.1.10 port=5600
```

For transcoding (e.g. downsize H.265→H.264 for bandwidth):

```bash
gst-launch-1.0 -v \
  udpsrc port=5600 ! rtph265depay ! avdec_h265 ! \
  videoscale ! video/x-raw,width=1280,height=720 ! \
  x264enc tune=zerolatency bitrate=2000 ! \
  rtph264pay ! udpsink host=192.168.1.10 port=5601
```

### Mesh networking

If using IP-based mesh radios, the relay is just an IP router — but you need a mesh routing protocol:

| Protocol | Layer | Notes |
|----------|-------|-------|
| [B.A.T.M.A.N.-adv](https://www.open-mesh.org/projects/batman-adv/wiki/Wiki) | L2 | Transparent Ethernet, simplest |
| [OLSRv2](https://www.olsr.org/) | L3 | Mature, IP-based |
| [Babel](https://www.irif.fr/~jch/software/babel/) | L3 | Robust, good for lossy links |
| [802.11s](https://en.wikipedia.org/wiki/IEEE_802.11s) | MAC | Built into Wi-Fi, limited |

For mesh radios from Doodle Labs, Microhard, etc., the routing is built into the radio firmware — you treat it as a black-box Ethernet bridge.

### Failsafe logic

Validate loss-of-link detection for each command-and-control (C2) path and the procedure for losing both paths:

- Loss of leg A: verify how both aircraft enter the approved contingency and stay within the operating volume.
- Loss of leg B: verify detection and how the failure is reported when the operator link is available.
- Loss of both legs: use the operation’s approved procedure, with any return or altitude change kept within containment, terrain and airspace limits.

A [MAVLink heartbeat](https://mavlink.io/en/services/heartbeat.html) indicates component presence. Validate actual C2 availability separately and derive thresholds and actions from the operation’s safety assessment.

### Ground station software

| Software | Use |
|----------|-----|
| [Mission Planner](https://ardupilot.org/planner/) | Windows, the original ArduPilot GCS |
| [QGroundControl](https://qgroundcontrol.com/) | Cross-platform, PX4 default |
| [UgCS](https://www.sphengineering.com/flight-planning/ugcs) | Commercial, advanced mission planning |
| [Auterion Mission Control](https://auterion.com/product/mission-control/) | PX4-enterprise GCS |

---

## Power and Endurance

| Component | Typical draw |
|-----------|-------------:|
| SBC (RPi CM4) | 3–5 W |
| Mesh radio | 5–10 W |
| Dual radios + amp | 10–20 W |
| Propulsion (fixed-wing cruise) | 80–150 W |
| Propulsion (multirotor hover, 2 kg) | 200–350 W |

A 6S 10 Ah Li-ion pack is **216 Wh nominal** (6 × 3.6 V × 10 Ah). The fixed-wing example draws **88–175 W** with one radio option and the SBC, giving **74–147 min** on paper before reserve. A 90-minute target needs an average of at most **144 W** before reserve or about **115 W** with 20% of nominal energy reserved. Use the actual pack mass and measured usable energy for the flight test.

**Solar augmentation** is feasible on > 2 m wingspan platforms — see [Skydweller Aero](https://www.skydweller.aero/) (persistent solar UAV) and DIY projects on [DIY Drones](https://diydrones.com/).

**Tethering** (for stationary persistent relay) — pure mains power via a thin conductor cable, weights covered by ground winch. See [Elistair](https://elistair.com/) Safe-T product line.

---

## Regulatory

> **Critical:** Confirm the operating category, geo-zone limits, permissions and liability cover for both aircraft before flight. Discuss the proposed operation with the national aviation authority.

### EU / EASA (covers Denmark, Germany, France, etc.)

| Category | BVLOS allowed? | Notes |
|----------|----------------|-------|
| [Open](https://www.easa.europa.eu/en/domains/drones-air-mobility/operating-drone/open-category-low-risk-civil-drones) | **No** | VLOS only. Normally within 120 m of the closest point of the earth’s surface, subject to defined exceptions and local restrictions. |
| [Specific](https://www.easa.europa.eu/en/domains/civil-drones-rpas/specific-category-civil-drones) | **Yes**, under the applicable operating conditions | Operational authorisation, an eligible standard-scenario declaration or applicable LUC privileges |
| [Certified](https://www.easa.europa.eu/en/domains/civil-drones-rpas/certified-category-civil-drones) | **Yes** | Manned-aviation-like certification, for heavy/passenger |

Key EASA docs:

- [EASA Drone Regulations Hub](https://www.easa.europa.eu/en/domains/civil-drones-rpas)
- [EASA Easy Access Rules for UAS](https://www.easa.europa.eu/en/downloads/110913/en) — operating conditions and authorisation, declaration and LUC routes. For a full risk assessment, Denmark uses [SORA 2.5](https://www.droneregler.dk/erhvervsdroneflyvning/overblik-over-den-specifikke-kategori/sora-ansoegningsside) and stopped accepting new SORA 2.0 applications after 31 March 2026.
- [Predefined Risk Assessment (PDRA)](https://www.easa.europa.eu/en/domains/drones-air-mobility/operating-drone/specific-category-civil-drones/predefined-risk-assessment-pdra) — supports an authorisation application if the operation fits. [ED Decision 2026/010/R](https://www.easa.europa.eu/en/document-library/agency-decisions/ed-decision-2026010r) revised G01, G02 and S01 from 21 November 2026. The listed legacy Article 11 means of compliance cease to apply from 1 January 2027. The revised annex omits PDRAs S02 and G03.
- [Standard Scenarios (STS)](https://www.droneregler.dk/erhvervsdroneflyvning/overblik-over-den-specifikke-kategori/standardscenarier-sts-ansoegningsside) — STS-02 remains a declaration route for eligible BVLOS operations with a C6 aircraft, a controlled ground area and the scenario’s altitude and distance limits. The unclass-marked DIY relay described here does not qualify.

**For Denmark specifically:** Apply via [droneregler.dk](https://www.droneregler.dk/). Until 31 December 2026, [BEK 1649](https://www.retsinformation.dk/eli/lta/2023/1649) applies. From 1 January 2027, [BEK 1025 of 20 November 2026](https://www.retsinformation.dk/eli/lta/2026/1025) applies. Section 4 requires active direct Remote ID nationwide for sensor-equipped drones with a take-off mass of at least 250 g. Exemptions cover model-aircraft flights at sites, meets or competitions within a geographically bounded area approved by Trafikstyrelsen, and tests or practice in areas it approved for that purpose. External modules must meet Part 6 of the Annex to Delegated Regulation (EU) 2019/945.

Specific operations already require active, up-to-date direct Remote ID under [UAS.SPEC.050(1)(l)(ii)](https://www.easa.europa.eu/en/document-library/easy-access-rules/online-publications/easy-access-rules-unmanned-aircraft-systems?erules-id=ERULES-1963177438-15525). Danish liability insurance for this relay is mandatory, with at least 0.75 million SDR of cover (current order §4 and new order §6).

### USA / FAA

- [FAA UAS hub](https://www.faa.gov/uas) — Part 107, waivers, Remote ID, BVLOS resources
- [FAA Remote ID rule](https://www.faa.gov/uas/getting_started/remote_id) — applies to drones that are registered or required to be registered, including registered sub-250 g drones. A designated FAA-recognized identification area (FRIA) permits operation without broadcasting if its conditions are met.
- [FAA BVLOS ARC report (2022)](https://www.faa.gov/regulations_policies/rulemaking/committees/documents/index.cfm/document/information/documentID/5424) — background for the [Part 108 proposed rule published in August 2025](https://www.govinfo.gov/content/pkg/FR-2025-08-07/html/2025-14992.htm).

### Frequency / spectrum

| Region | Bands and conditions to check for licence-free use |
|--------|-----------------------------------|
| EU | 433 MHz and sub-GHz 868 MHz equipment are subject to sub-band, power and access requirements. EU868 spans sub-bands with different duty-cycle or access provisions. 2.4 GHz wideband data equipment is subject to a 100 mW e.i.r.p. limit and applicable equipment conditions. For 5.8 GHz video this guide uses **25 mW e.i.r.p. in 5725–5875 MHz** as its conservative EU ceiling. Check occupied emissions, antenna gain, feed losses and equipment conditions. A 25 mW conducted setting with 2 dBi net gain gives about 40 mW e.i.r.p. See [REGULATIONS.md](./REGULATIONS.md). |
| US | 902–928 MHz (1 W), 2.4 GHz (1 W EIRP DSSS), 5.8 GHz (variable) |

Check the [Danish licence-exempt frequency order](https://www.retsinformation.dk/eli/lta/2025/1423/dan/pdf) and [CEPT SRD tables](https://docdb.cept.org/download/5013) for the actual sub-band and access method. [ETSI EN 300 220](https://www.etsi.org/deliver/etsi_en/300200_300299/30022001/) and [EN 300 328](https://www.etsi.org/deliver/etsi_en/300300_300399/300328/) are equipment standards. An amateur licence does not by itself permit airborne relay operation.

---

## Build Roadmap

Before each outdoor phase, determine which category covers the actual test for both aircraft. Check local geo-zone limits and have the required flight and spectrum permissions, insurance and Remote ID in place. A test within Open may proceed under Open conditions. Get the applicable approval before any BVLOS or above-limit test.

### Phase 1 — Bench prototype (1–2 weekends)

- Use IP radios for IP tests or region-appropriate serial modems for telemetry tests.
- Bench-test IP forwarding between laptops only with IP-capable radios. For RFD SiK modems, test serial telemetry instead.
- Measure throughput, latency and packet loss. Use `iperf3` on IP links.
- Verify MAVLink passes through with a SITL ([ArduPilot SITL](https://ardupilot.org/dev/docs/sitl-simulator-software-in-the-loop.html)) on one side, Mission Planner on the other

### Phase 2 — Static ground relay (1 weekend)

- Put the relay payload on a 10 m mast
- For the airborne portion, keep the mission drone within the operating envelope cleared for this phase.
- Measure achievable range vs. direct
- This proves the architecture without flying the relay

### Phase 3 — Multirotor relay flight (2–4 weekends)

- Mount the payload on a heavy hex (Tarot 680 or similar)
- Hover-test within the altitude, visibility and site limits applicable to this phase.
- Validate antenna isolation in-flight
- Measure achievable range at altitude

### Phase 4 — Fixed-wing migration (4–8 weekends)

- Build/buy a Skywalker X8 or Believer
- Add the relay payload + autopilot loiter mission
- Test loiter endurance within the permitted operating envelope while preserving the measured battery reserve.
- Validate failsafe behaviour

### Phase 5 — Operational deployment

- Confirm the applicable Specific-category route covers the deployment before flight. Use a matching PDRA or SORA 2.5 for an authorisation application as applicable.
- Confirm that liability insurance covers the deployment ([Coverdrone](https://www.coverdrone.com/), [Skywatch.AI](https://skywatch.ai/), national equivalents).
- Train two operators (one flying mission, one minding relay)
- Build go/no-go checklists

---

## References

### Hardware vendors — mesh radios

- [Doodle Labs](https://doodlelabs.com/) — UAV mesh radios (Helix, Mesh Rider)
- [Microhard Systems](https://www.microhardcorp.com/) — pDDL, pMDDL ruggedised IP radios
- [Silvus Technologies](https://silvustechnologies.com/) — MANET StreamCaster, military-grade
- [Persistent Systems](https://www.persistentsystems.com/) — Wave Relay MPU5
- [Rajant Corporation](https://rajant.com/) — Kinetic Mesh
- [Trellisware](https://www.trellisware.com/) — TSM MANET radios
- [DTC, a Codan Company (formerly Domo Tactical)](https://www.dtccodan.com/sectors/unmanned-uxv) — Solo7 IP mesh

### Hardware vendors — P2P long-range radios

- [RFDesign (RFD900x, RFD868x)](https://store.rfdesign.com.au/)
- [Team BlackSheep (Crossfire, Tracer)](https://www.team-blacksheep.com/)
- [ExpressLRS open-source project](https://www.expresslrs.org/)
- Dragon Link — see [RCGroups thread](https://www.rcgroups.com/forums/showthread.php?2557039-Dragon-Link-Advanced-Bi-Directional-Long-Range-UHF) (vendor site intermittent)
- [Ubiquiti airMAX](https://store.ui.com/us/en/category/wireless-airmax-5ghz) — Bullet, Rocket, NanoStation
- [MikroTik](https://mikrotik.com/) — wAP, LHG, SXTsq cheap IP backhaul

### Hardware — flight controllers and SBCs

- [Holybro](https://holybro.com/) — Pixhawk, Durandal, Kakute, RPi CM4 baseboards
- [CubePilot](https://www.cubepilot.com/) — Cube Orange, Cube Black
- [Matek Systems](http://www.mateksys.com/) — H743 series, mini autopilots
- [mRo Robotics](https://store.mrobotics.io/) — Pixracer Pro, Control Zero
- [Auterion Skynode X](https://auterion.com/product/skynode-x/) — integrated autopilot + companion computer
- [ModalAI VOXL 2](https://www.modalai.com/products/voxl-2) — autonomy SBC + flight controller
- [Raspberry Pi](https://www.raspberrypi.com/) — Pi 4, Pi 5, CM4
- [NVIDIA Embedded](https://developer.nvidia.com/embedded-computing) — Jetson Orin Nano, Orin NX
- [Khadas](https://www.khadas.com/) — VIM4, Edge2
- [BeagleBoard](https://www.beagleboard.org/) — BeagleBone Blue

### Hardware — airframes

- [Skywalker X8](https://www.banggood.com/Skywalker-X8-2120mm-Wingspan-EPO-FPV-RC-Airplane-Flying-Wing-KIT-p-1104501.html) — also see [RCGroups build thread](https://www.rcgroups.com/forums/showthread.php?1840543-Skywalker-X8-FPV); many clones on AliExpress
- [Foxtech](https://www.foxtechfpv.com/) — Nimbus VTOL, Hover series
- [Quantum Systems](https://quantum-systems.com/) — Trinity Pro (commercial VTOL)
- [Wingtra](https://wingtra.com/) — WingtraOne (commercial)
- Tarot RC — multirotor frames (vendor site intermittent — buy via [GetFPV](https://www.getfpv.com/) or AliExpress resellers)
- [Holybro X500 V2](https://holybro.com/) — pre-built quad development platform (search "X500" on holybro.com)
- [Reptile S800 V2 / Sky Shadow](https://www.banggood.com/Reptile-S800-SKY-SHADOW-820mm-Wingspan-FPV-EPP-Flying-Wing-Racer-RC-Airplane-KIT-p-1108279.html) and [Believer 1960mm](https://www.aliexpress.com/wholesale?SearchText=Believer+1960mm+UAV) — see [RCGroups Reptile build thread](https://www.rcgroups.com/forums/showthread.php?3426643-Reptile-skyshadow-S800-build) and [Believer build thread](https://www.rcgroups.com/forums/showthread.php?2984973-Believer-Twin-tractor-1960mm-Mapping-FPV-Plane-full-review-mods-owner-s-thread); Believer listings rotate frequently across AliExpress sellers

### Hardware — antennas

- [TrueRC Canada](https://www.truerc.com/) — circular polarised FPV, Singularity, AXII
- Menace RC — search via [AliExpress](https://www.aliexpress.com/wholesale?SearchText=menace+rc+antenna) (direct site intermittent)
- [Video Aerial Systems (IBCrazy)](https://videoaerialsystems.com/)
- Maple Wireless — distributed via [VAS](https://videoaerialsystems.com/) and resellers
- Pulse / Pulse Larsen — now under [Yageo Group (Pulse Electronics)](https://yageogroup.com/products/Antennas,%20RF%20&%20Microwave) — industrial UAV antennas
- [PCTEL](https://www.pctel.com/) — UAV omnis and patches
- [Mobile Mark](https://www.mobilemark.com/) — broadband UAV antennas

### Software — autopilots and middleware

- [ArduPilot project](https://ardupilot.org/) — Copter, Plane, Rover firmware
- [PX4 Autopilot](https://px4.io/) — alternative open-source autopilot
- [DronecodePX4 Foundation](https://dronecode.org/)
- [mavlink-router (Intel)](https://github.com/mavlink-router/mavlink-router)
- [MAVProxy](https://ardupilot.org/mavproxy/)
- [pymavlink](https://github.com/ArduPilot/pymavlink) — Python MAVLink library
- [MAVSDK](https://mavsdk.mavlink.io/) — modern MAVLink SDK
- [MAVLink protocol spec](https://mavlink.io/)
- [ROS 2](https://docs.ros.org/) — robot middleware for advanced autonomy
- [PX4 ROS 2 bridge (uXRCE-DDS)](https://docs.px4.io/main/en/ros2/user_guide)

### Software — video and streaming

- [GStreamer](https://gstreamer.freedesktop.org/)
- [FFmpeg](https://ffmpeg.org/)
- [OpenHD project](https://openhdfpv.org/) — open-source long-range digital FPV
- [OpenHD on GitHub](https://github.com/OpenHD) — full source repos including PixelPilot
- [WFB-NG](https://github.com/svpcom/wfb-ng) — Wi-Fi broadcast for video links (OpenHD predecessor)

### Software — mesh networking

- [B.A.T.M.A.N.-adv](https://www.open-mesh.org/projects/batman-adv/wiki/Wiki)
- [OLSR](https://www.olsr.org/) / [OLSRv2](https://datatracker.ietf.org/doc/html/rfc7181)
- [Babel routing protocol](https://www.irif.fr/~jch/software/babel/)
- [LibreMesh](https://libremesh.github.io/) — community mesh OS

### Software — ground stations

- [Mission Planner (ArduPilot)](https://ardupilot.org/planner/)
- [QGroundControl](https://qgroundcontrol.com/)
- [UgCS](https://www.sphengineering.com/flight-planning/ugcs)
- [Auterion Mission Control](https://auterion.com/product/mission-control/)
- [DroneDeploy](https://www.dronedeploy.com/) — survey-focused commercial
- [Skydio](https://www.skydio.com/) — enterprise drones + cloud

### Regulatory

- [EASA Civil Drones Hub](https://www.easa.europa.eu/en/domains/civil-drones-rpas)
- [EASA Easy Access Rules (UAS Regulation)](https://www.easa.europa.eu/en/document-library/easy-access-rules/easy-access-rules-unmanned-aircraft-systems-regulation-eu) — full SORA / PDRA / STS guidance
- [Regulation (EU) 2019/947 in EASA’s June 2026 consolidated UAS rulebook](https://www.easa.europa.eu/en/downloads/110913/en). See the November ED Decision above for later AMC changes.
- [Danish droneregler.dk](https://www.droneregler.dk/)
- [Trafikstyrelsen (Danish CAA)](https://www.trafikstyrelsen.dk/)
- [German LBA](https://www.lba.de/) — search "UAS" for current drone rules
- [UK CAA drones](https://www.caa.co.uk/drones/)
- [FAA UAS](https://www.faa.gov/uas) — hub for Part 107, Remote ID, BVLOS
- [FAA Remote ID](https://www.faa.gov/uas/getting_started/remote_id)
- [ETSI EN 300 220 (sub-GHz ISM)](https://www.etsi.org/deliver/etsi_en/300200_300299/30022001/)
- [ETSI EN 300 328 (2.4 GHz)](https://www.etsi.org/deliver/etsi_en/300300_300399/300328/)

### Reference designs and academic resources

- [Auterion documentation hub](https://docs.auterion.com/) — Skynode reference architecture
- [PX4 system architecture](https://docs.px4.io/main/en/concept/architecture)
- [ArduPilot developer wiki](https://ardupilot.org/dev/)
- [DARPA OFFSET program](https://www.darpa.mil/research/programs/offensive-swarm-enabled-tactics) — multi-drone swarm research
- [DARPA Subterranean Challenge](https://www.darpa.mil/research/challenges/subterranean) — comms-denied autonomy lessons
- [IEEE Xplore (search "BVLOS UAV relay")](https://ieeexplore.ieee.org/Xplore/home.jsp)
- [Google Scholar (BVLOS UAV relay)](https://scholar.google.com/scholar?q=BVLOS+UAV+relay+drone)
- [arXiv robotics section](https://arxiv.org/list/cs.RO/recent)

### Communities and forums

- [ArduPilot forum (Discourse)](https://discuss.ardupilot.org/)
- [PX4 forum](https://discuss.px4.io/)
- [RC Groups](https://www.rcgroups.com/)
- [DIY Drones](https://diydrones.com/)
- [r/diydrones](https://www.reddit.com/r/diydrones/)
- [r/Multicopter](https://www.reddit.com/r/Multicopter/)
- [r/UAVmapping](https://www.reddit.com/r/UAVmapping/)
- [r/AmateurRadio](https://www.reddit.com/r/amateurradio/) — amateur radio community

### Insurance and operations

- [Coverdrone (EU)](https://www.coverdrone.com/)
- [Skywatch.AI (US/global)](https://skywatch.ai/)
- [Thimble (US, formerly Verifly)](https://www.thimble.com/) — note: Thimble retired drone-specific coverage in 2023; use SkyWatch.AI for hourly drone policies

### Related documents in this repo

- [BUILD-GUIDE.md](./BUILD-GUIDE.md) — main 5" build guide
- [COMPONENTS.md](./COMPONENTS.md) — component reference
- [REGULATIONS.md](./REGULATIONS.md) — Danish/EU rules baseline
- [DISTANCE-RANGE.md](./DISTANCE-RANGE.md) — range theory for FPV builds
- [7-INCH-LONG-RANGE.md](./7-INCH-LONG-RANGE.md) — long-range FPV (shorter-range cousin of BVLOS)

---

*Original design reference dated 2026-06-08. See [Regulatory](#regulatory) before planning outdoor tests.*

*Link policy: vendor homepages and project sites are preferred over specific SKU/product pages, which rot quickly in the hobby drone space. Where a product page is critical (e.g. EU regulatory documents), it's linked directly. When a vendor goes dark, search RCGroups, AliExpress, or the [Wayback Machine](https://web.archive.org/) for current stock and clones.*
