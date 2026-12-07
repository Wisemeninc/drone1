# Distance & Range Guide

How far can you fly a drone? It depends on your build, video system, battery, and radio link.

---

> ## ⚠️ Read this before the tables below
>
> **Link reach and battery endurance describe hardware capability. In Denmark, the Open-category flight distance is limited by actual visual line of sight (VLOS).**
>
> For licence-free 5.8 GHz video this guide uses the conservative EU limit of **25 mW e.i.r.p.** in **5725–5875 MHz**. Check the occupied emission, antenna gain, feed losses and equipment conditions. A “25 mW” VTX menu setting gives conducted power. With 2 dBi net antenna gain it is about **40 mW e.i.r.p.** See the conservative channel shortlist in [REGULATIONS.md](./REGULATIONS.md).
>
> [DJI rates](https://www.dji.com/o4-air-unit/specs) the O4 and O4 Wide at **6 km CE** and the O4 Pro at **8 km CE** with Goggles 3/N3 in unobstructed, interference-free tests. DJI lists 5.1 and 5.8 GHz specifications separately and does not identify the band used for the CE-distance figures.
>
> A high-power analog VTX's rated output is outside the licence-free Danish FPV configuration. An amateur licence does not by itself permit airborne FPV transmission.
>
> The tables identify link reach or battery-limited distance. Use the Danish operating conditions below and in [REGULATIONS.md](./REGULATIONS.md) to plan the flight.

## What Limits Your Range

Usable distance is bounded by the operating rules, both links and the energy needed to return.

1. **Video link** — you can't fly what you can't see (biggest limiter for most builds)
2. **Battery capacity** — you need enough juice to get there AND back
3. **Efficiency** — the motor, props and weight determine how much energy cruise takes
4. **Firmware** — INAV can run a configured return-to-home (RTH) on RC loss with a valid home position and navigation state. Independent video loss does not trigger RC failsafe.
5. **Control link** — check the link in the applicable regional mode and test the setup

---

## Range by Limiting Factor

| Limiting Factor | Illustrative hardware reach or distance | Danish/EU equipment conditions | What Happens |
|----------------|---------------------|--------------------------|--------------|
| Video link (analog 800 mW) | 1–3 km estimated at rated power | At compliant radiated power, reach depends on the setup and site | Screen goes to static |
| Video link (analog 1.6 W) | 2–5 km estimated at rated power | At compliant radiated power, reach depends on the setup and site | Fades and breaks up |
| Video link (Walksnail) | 5–8 km illustrative link estimate | CE configuration. No verified CE reach. | Digital feed cuts |
| Video link (DJI O3) | 10 km FCC | 2 km CE in DJI testing | Digital feed drops |
| **Video link (DJI O4 / Wide / Pro)** | **10 km FCC** (O4 and Wide), **15 km FCC** (Pro) | **6 km CE** (O4 and Wide), **8 km CE** (Pro) in DJI testing | Digital feed drops |
| Video link (HDZero) | 3–5 km illustrative link estimate | CE configuration. No verified CE reach. | Digital feed drops |
| Control link (ELRS 2.4 GHz, 250 mW) | Configuration-dependent | Above the 100 mW e.i.r.p. ceiling at rated output with unity antenna gain | Link loss triggers the configured failsafe |
| Control link (ELRS 2.4 GHz, 1 W) | Configuration-dependent | Above the 100 mW e.i.r.p. ceiling at rated output with unity antenna gain | Link loss triggers the configured failsafe |
| **Control link (ELRS FCC915, 1 W)** | Packet-rate-specific distance records | Outside Danish licence-free FPV conditions | Link loss triggers the configured failsafe |
| Control link (TBS Crossfire) | Configuration-dependent | Use the applicable EU variant and verify its sub-band conditions | Link loss triggers the configured failsafe |
| Battery (5" freestyle, 1300mAh 4S) | 2–4 km illustrative round trip | — | Need to return before voltage sag |
| Battery (5" efficient, 1500mAh 6S) | 5–8 km illustrative round trip | — | Cruise efficiency affects distance |
| Battery (5" long-range, 1800mAh 6S) | 8–12 km illustrative round trip | — | Purpose-built for distance |
| Battery (7" long-range, 2500mAh 6S) | 15–30 km illustrative round trip | — | Cruise efficiency affects distance |

> **On “900 MHz”:** FCC915 at 1 W is a US configuration. Use the appropriate regional firmware and verify the exact equipment, sub-band, power and channel-access conditions for Denmark. EU868 spans multiple sub-bands with different duty-cycle or access provisions. [ExpressLRS range records](https://www.expresslrs.org/info/long-range/) are packet-rate-specific and give no Danish/EU range guarantee. See the [Danish frequency order](https://www.retsinformation.dk/eli/lta/2025/1423/dan/pdf) and [CEPT SRD tables](https://docdb.cept.org/download/5013).

---

## Real-World Range by Build Type

| Build Type | Hardware reference | Danish/EU link reach | Open-category constraint | Illustrative Budget (USD) |
|------------|------------------------|------------------------------------------------|-----------------|-------------|
| **Budget 5" (analog video)** | 1–2 km illustrative high-power video reach | Setup-dependent at compliant power | Actual unaided VLOS and usable link | $500-600 |
| **Mid-range 5" (Walksnail)** | 4–6 km illustrative video reach | No verified CE figure | Actual unaided VLOS and usable link | $900-1,100 |
| **Mid-range 5" (DJI O4)** | 10 km FCC video test reach | 6 km CE video test reach | Actual unaided VLOS | $1,000-1,300 |
| **Dedicated 5" long-range** | 8–12 km illustrative battery-limited round trip | 6 km CE video test reach with base O4 | Actual unaided VLOS | $800-1,200 |
| **7" long-range build** | 8.3–21.3 km illustrative battery-limited one-way radius on 6S 21700 | 6 km CE video test reach with base O4 | Actual unaided VLOS | $1,000-1,500 |
| **Extreme long-range (custom)** | Build-dependent | Depends on equipment and applicable spectrum conditions | BVLOS is outside Open | $1,500+ |

> **VLOS binds regardless of link reach.** [Trafikstyrelsen’s guidance](https://www.en.droneregler.dk/vlos-drone-operations-within-visual-line-of-sight) uses the smaller of **327 × measured diagonal prop-tip span in metres + 20 m** and **0.3 × visibility in metres**. A measured 0.35 m span gives 134.45 m and a 0.50 m span gives 183.5 m before visibility can reduce either figure. Maintain actual unaided sight throughout the flight.

---

## How to Build for Maximum Distance

### The Long-Range Recipe

| Component | Choice | Why |
|-----------|--------|-----|
| Motors | 2306 1700-1800KV (6S) | Starting point for an efficient cruise setup |
| Battery | 1800-2200mAh 6S | Extended flight time without excessive weight |
| Props | Bi-blade 5030 or 5035 | Most efficient, least current draw |
| Frame | Lightweight 5" (<100g) or 7" | Every gram costs range |
| Radio | EU-compliant ELRS 2.4 GHz or verified EU868 equipment | Match transmitter and receiver domains and check radiated power |
| Video | DJI O4 (CE configuration) | 6 km manufacturer video test reach with Goggles 3/N3 |
| Firmware | **INAV** | GPS waypoints, configured return-to-home, cruise mode |
| GPS | Compatible GNSS module, with compass if required by the setup | INAV 9.x requires u-blox protocol 15.00 or newer. Check the exact module. |
| Antenna | Directional patch (goggles) + omni (drone) | Focused signal = more range |

### Range Gains by Change

| Modification | Range Improvement | Cost |
|--------------|------------------|------|
| Analog → DJI O4 video | Video reach depends on the analog baseline and test conditions | +$400 |
| 2400KV → 1700KV motors | Depends on voltage, prop load and cruise efficiency | Same cost |
| Tri-blade → Bi-blade props | Potential cruise efficiency gain. Compare on the same build. | Same cost |
| 1300mAh → 1800mAh battery | More charge with added weight. Measure usable energy and flight time. | +$10/pack |
| ELRS 2.4 GHz → EU868 | Depends on packet rate, antennas and applicable power and access limits | +$15-25 |
| Betaflight → INAV | Cruise mode and configurable RTH. Betaflight offers GPS Rescue. | Free |
| Add GPS module | Supports configured RTH with valid navigation and home position | +$12-18 |
| Directional antenna on goggles | May improve video reception when aimed at the aircraft | +$20-40 |

---

## Flight Time vs Distance Relationship

For an illustrative battery-limited out-and-back in still air, use flight time in hours and cruise speed in km/h.

```
Illustrative one-way radius (km) = flight time (h) × cruise speed (km/h) ÷ 2.5
```

Dividing by 2.5 budgets **80% of the stated time** for both legs at equal ground speed. Allow separately for a slower return, detours and pack-specific reserve based on measured usable energy, voltage sag and conditions. A loaded voltage of 3.5 V/cell does not establish remaining charge.

### Example Calculations

| Flight Time | Cruise Speed | Battery-Limited One-Way Radius | Round Trip |
|-------------|-------------|-------------|------------|
| 4 min | 60 km/h | 1.6 km | 3.2 km |
| 6 min | 60 km/h | 2.4 km | 4.8 km |
| 8 min | 70 km/h | 3.7 km | 7.5 km |
| 12 min | 80 km/h | 6.4 km | 12.8 km |
| 15 min | 80 km/h | 8.0 km | 16.0 km |
| 20 min | 80 km/h | 10.7 km | 21.3 km |

---

## Long-Range Safety Requirements

Test the configured failsafe before relying on it. BVLOS also requires the applicable operating approval.

### Mandatory for Long-Range

| Feature | Why | Cost |
|---------|-----|------|
| **GPS + INAV** | Provides RTH when correctly configured and navigation is valid | $12-18 (GPS module) |
| **Failsafe: RTH** | Can trigger on RC loss. Loss of GNSS during RTH can lead to emergency landing. | Free (firmware setting) |
| **Battery telemetry** | A calibrated current sensor estimates mAh consumed. Usable remainder depends on starting charge, pack condition and load. | Current sensor required |
| **Low-voltage alarm** | Warning before battery dies | Free (OSD setting) |
| **RSSI / link quality on OSD** | Monitor the RC link independently of video | Free (OSD setting) |

### Strongly Recommended

| Feature | Why | Cost |
|---------|-----|------|
| Buzzer | Find drone after crash in tall grass/trees | $3 |
| GPS coordinates on OSD | Know exact position if you need to walk to it | Free (iNav) |
| Directional antenna (goggle side) | Can improve reception in the direction it is aimed | $20-40 |
| Regional Crossfire or ELRS equipment | Check the band's power and access conditions for the exact configuration | $15-25 |
| Pre-planned route (INAV waypoints) | Plan the path and check terrain and obstacles separately | Free (INAV mission planner) |

---

## Legal Considerations for Distance Flying (Denmark / EU)

| Jurisdiction | VLOS Rule | Open-Category Distance |
|--------------|-----------|-------------------------------------|
| **EU (EASA) / Denmark** | Actual unaided VLOS required in Open category | Apply the smaller of the size and visibility distances above and maintain actual sight |

**Reality:** Measure the aircraft’s diagonal prop-tip span and account for visibility at the site. Prop diameter alone does not determine VLOS.

**Legal long-range options:**
- **EU Specific category:** Apply to Trafikstyrelsen for an operational authorisation unless an applicable declaration or LUC privilege covers the operation. Denmark uses [SORA 2.5](https://www.droneregler.dk/erhvervsdroneflyvning/overblik-over-den-specifikke-kategori/sora-ansoegningsside) for full assessments and stopped accepting new SORA 2.0 applications after 31 March 2026.
- **PDRA (Pre-Defined Risk Assessment):** A matching PDRA supports the application. [ED Decision 2026/010/R](https://www.easa.europa.eu/en/document-library/agency-decisions/ed-decision-2026010r) revised G01, G02 and S01 from 21 November 2026. The listed legacy Article 11 means of compliance cease to apply from 1 January 2027.
- **FPV with an observer:** In Open-category goggle flight, the observer stands alongside the pilot, keeps the aircraft in unaided sight and communicates clearly and effectively with the pilot. The observer does not extend VLOS. See [UAS.OPEN.060(4)](https://www.easa.europa.eu/en/document-library/easy-access-rules/online-publications/easy-access-rules-unmanned-aircraft-systems?erules-id=ERULES-1963177438-15519).

**Danish Remote ID:** Until 31 December 2026, [BEK 1649](https://www.retsinformation.dk/eli/lta/2023/1649) applies. From 1 January 2027, [BEK 1025 of 20 November 2026](https://www.retsinformation.dk/eli/lta/2026/1025) applies. Section 4 requires active direct Remote ID nationwide for sensor-equipped drones, including FPV camera builds, with a take-off mass of at least 250 g. Exemptions cover model-aircraft flights at sites, meets or competitions within a geographically bounded area approved by Trafikstyrelsen, and tests or practice in areas it approved for that purpose. External modules must meet Part 6 of the Annex to Delegated Regulation (EU) 2019/945. The EU Specific-category Remote ID requirement already applies under UAS.SPEC.050(1)(l)(ii). Under the new §5, sensor-equipped drones below 250 g that are otherwise exempt from Remote ID need both active direct Remote ID and a zone permit to enter flight-safety-critical or security-critical drone zones, unless flown at an approved model-flying site. See [droneregler.dk](https://www.droneregler.dk/) and [REGULATIONS.md](./REGULATIONS.md).

---

## Quick Reference: Range by Budget

These are the illustrative USD budgets from the build table above. The original estimates have no itemised cost basis. Open-category flights still require actual VLOS.

| Illustrative Budget (USD) | Danish/EU Equipment Reach or Battery Radius | How |
|--------|----------------|-----|
| **$500-600** | Analog video reach depends on compliant output, equipment and site | Budget 5", analog video |
| **$1,000-1,300** | 6 km CE video test reach | 5" with base DJI O4 |
| **$800-1,200** | 6 km CE video test reach with base O4, 8–12 km illustrative battery-limited round trip | Dedicated 5" with INAV and region-compliant ELRS |
| **$1,000-1,500** | 6 km CE video test reach with base O4, 8.3–21.3 km illustrative battery-limited one-way radius | 7" long-range with 6S 21700 and GPS navigation |
| **$1,500+** | Depends on build and applicable spectrum conditions | Custom builds. BVLOS needs an applicable approval route. |
