# 7" Long Range Drones — The Distance Machine

A 7-inch long-range FPV build can trade agility for longer cruise endurance. The 25–40 minute Li-ion examples at 50–80 km/h give an illustrative **8.3–21.3 km battery-limited one-way radius**. The sample DJI O4 has a **6 km CE video test reach**. In the Open category the flight stays within actual unaided VLOS. See [DISTANCE-RANGE.md](./DISTANCE-RANGE.md).

---

## Why 7" for Long Range?

The physics are simple: larger prop disc area = more efficient lift at lower RPMs.

| Factor | 5" | 7" | Advantage |
|--------|----|----|-----------|
| Hover efficiency | Build-dependent | Larger disk area can reduce induced power at equal weight | Measure with the intended payload |
| Flight time (LiPo) | 4-8 min | 12-20+ min | 2-3x longer |
| Flight time (Li-Ion, illustrative) | 12–20 min | 25–40 min | Longer in these examples |
| Cruising speed sweet spot | 50-70 km/h | 50-80 km/h | Better range per Wh |
| Prop disc area | ~127 cm² | ~249 cm² | ~2x area = less work per revolution |
| Wind handling | Light, blown around | More inertia, stable | Better in wind |
| Battery-limited one-way radius | 4.0–9.3 km | **8.3–21.3 km** | Still-air estimates using cruise time and speed above |

**Bottom line:** 7" is the sweet spot — large enough for real efficiency gains, small enough to remain portable and fly aggressively.

---

## PlatyFPV — Mountain Surfing on 7"

[PlatyFPV](https://www.youtube.com/channel/UCqOLDBE34WiqytAgCRManAg) (@platy_fpv on Instagram) is a European FPV pilot specializing in high-speed mountain surfing through the Alps, Dolomites, and Slovenia. He defines "Platy Style" — analog video, no stabilization, 7-inch long range quads flown aggressively through mountain terrain at multi-kilometer distances.

### What Makes Platy's Approach Notable

- **Analog video** — no DJI digital, pure analog for lowest latency and lighter weight
- **No stabilization** — raw acro/nostab for full control at speed
- **7-inch props** — efficiency for sustained mountain runs covering 5-15+ km per flight
- **ELRS 868 MHz** — Platy's reported control setup. Check the regional equipment and operating conditions before use.
- **Aggressive flying at range** — not slow cruising; full-speed proximity through ridgelines

### Platy's Gear (Known Components)

#### Ground Station

| Component | Specific Gear |
|-----------|--------------|
| Radio | **Radiomaster Boxer Crush** |
| ELRS Module | **Bandit Micro ELRS 868MHz** |
| Goggles | **Orqa FPV One.Pilot** |
| Receiver Module | **IRC Rapidfire** |
| Antenna | **TrueRC X2 Air Patch** (directional) |

#### Long Range Quad

| Component | Specific Part |
|-----------|--------------|
| Frame | **Kayouloin 7"** |
| Props | 7-inch (bi-blade for efficiency) |
| Video | Analog VTX (rated 1 W or more, outside the Danish licence-free FPV configuration at full output) |
| Control Link | ELRS 868MHz |
| Firmware | iNav (GPS + RTH safety) |

> **Full gear breakdown:** Watch [PLATY LONG RANGE SETUP TOUR](https://www.youtube.com/watch?v=IkLi6TvG_Ac) for the complete walkthrough of every component, tips for safe long-range flying, and his reasoning behind each choice.

### PlatyFPV Videos — Best Picks

| # | Title | Why Watch |
|---|-------|-----------|
| 1 | [PLATY LONG RANGE SETUP TOUR](https://www.youtube.com/watch?v=IkLi6TvG_Ac) | **Start here** — complete gear and setup breakdown for LR mountain surfing |
| 2 | [EPIC FPV Long Range Rescue Mission](https://www.youtube.com/watch?v=beGM6D8SqNc) | Full gear list in description, demonstrates range capability |
| 3 | [Platy Style / FPV Mountain Surfing](https://www.youtube.com/watch?v=GsZHVOmzoYQ) | Defines "Platy Style" — analog, nostab, 7-inch through the French Alps |
| 4 | [DOLOMITES FPV DRONE HIGH SPEED MOUNTAIN SURFING (UNCUT)](https://www.youtube.com/watch?v=ubFStwMYCOM) | Full uncut mountain run — see what 7" LR flying actually looks like |
| 5 | [3 EPIC DIVES ACROSS THE ALPS](https://www.youtube.com/watch?v=-yfnZ17V8QM) | France, Italy, Slovenia — commented flights explaining decisions |
| 6 | [Flowing with the Mountains](https://www.youtube.com/watch?v=0pvl8mfTkyk) | Cinematic mountain surfing, Feb 2026 |
| 7 | [CRAZY FPV DRONE HIGH SPEED MOUNTAIN RUN (4K)](https://www.youtube.com/watch?v=YPNtouPtkJY) | 4K quality, shows what aggressive LR looks like |

---

## Components for a 7" Long Range Build

### Frames

| Frame | Weight | Price | Geometry | Notes |
|-------|--------|-------|----------|-------|
| **Kayouloin 7"** | ~140-160g | $50-70 | True-X | Platy's choice — proven for mountain LR |
| **iFlight Chimera7** | ~150-170g | $60-80 | Deadcat | Popular, good HD camera mounting |
| **GEPRC Crocodile7 / Mark4-7** | ~160-180g | $50-70 | True-X | Check arm thickness and mounting against the exact frame revision |
| **[AOS 7 V5](https://shop.iflight.com/product-cat123/AOS-7-V5-Frame-Kit-Pro2311)** | 325 g listed | $119.99 | True-X | 8 mm arms. iFlight US list price, Dec 2026. |
| **Flywoo Explorer LR 4** | — | — | — | Flywoo lists the [Explorer LR 4](https://flywoo.net/products/explorer-lr-4-v2-frame-kit-parts) as a 4-inch platform. Verify an exact 7-inch SKU before buying. |
| **TBS Source One 7"** | ~145g | $25-35 | True-X | Open source, cheapest, replaceable arms |
| **Diatone Roma L7** | ~155g | $55-70 | True-X | Good arm stiffness, clean design |
| **Mode 2 Shredder 7"** | ~112g | $70-90 | True-X | Ultra-light with replaceable arms |

**Typical specs:** Dimensions, arm thickness and mounting vary by frame revision. Check the frame drawing for prop clearance and stack, camera and VTX fit.

### Motors

For 7" long range on 6S, you want 2806.5 or 2807 stators at 1300-1500KV.

| Motor | Size | KV (6S) | Price (x4) | Notes |
|-------|------|---------|-----------|-------|
| **[T-Motor/T-HOBBY F90](https://www.ligpower.com/product/f90-fpv-motor.html)** | 2806.5 | 1300KV | $119.60 | Manufacturer list price for four, Dec 2026. The F60 Pro IV is a 2207.5 racing motor. |
| **BrotherHobby Avenger V3 2806.5** | 2806.5 | 1300KV | $88-112 | Excellent efficiency |
| **iFlight [XING 2806.5](https://shop.iflight.com/product-cat123/xing-x2806-5-fpv-nextgen-motor-pro1001) / [XING2 2806.5](https://shop.iflight.com/X2-2806.5-FPV-Cinelifiter-Motor-Pro2372)** | 2806.5 | 1300KV (XING) / 1400KV (XING2) | $135.96 each set | iFlight US list price for four, Dec 2026 |
| **Emax ECO II 2807** | 2807 | 1300KV | $60-72 | Budget king, proven |
| **FlyFishRC Flash 2806.5** | 2806.5 | 1350KV | $72-88 | Good balance of price/performance |
| **T-Motor Velox V2 2806.5** | 2806.5 | 1350KV | $80-100 | Smooth, durable |

**Stator sizing explained:**
- **2806.5** — sweet spot for 7" LR (wide stator = torque for big props)
- **2807** — slightly taller, more RPM potential
- **2808** — maximum efficiency, heavier builds, 1150-1400KV

**Rule:** Match KV to pack voltage and prop load. Compare measured cruise power for the intended build.

### Propellers

| Prop | Blades | Pitch | Best For |
|------|--------|-------|----------|
| **HQProp 7x3 (bi-blade)** | 2 | 3.0" | **Maximum efficiency — LR king** |
| **Gemfan 7035 (bi-blade)** | 2 | 3.5" | Efficient with slightly more thrust |
| **HQProp 7x3.5x3** | 3 | 3.5" | Balance of efficiency and handling |
| **Gemfan 7040 (bi-blade)** | 2 | 4.0" | More thrust, slightly less efficient |
| **HQProp 7x4x3** | 3 | 4.0" | Aggressive, freestyle-capable |

**For pure long range:** Bi-blade 7x3 or 7x3.5. Less thrust, but 15-25% more efficient than tri-blade equivalents.

**For mixed flying (like Platy's aggressive mountain surfing):** Tri-blade 7x3.5 — responsive enough for proximity flying while maintaining good efficiency.

### Batteries — Li-Ion vs LiPo

The biggest decision for 7" LR. Li-Ion wins for range; LiPo wins for aggressive flying.

#### Li-Ion 21700 Cells (Recommended for LR)

| Cell | Capacity | Cell Discharge Rating | Cell Weight | Notes |
|------|----------|---------------|--------|----------|
| **Molicel P42A** | 4200mAh | 45 A continuous | 70 g max | Manufacturer cell rating |
| **Samsung 40T** | 4000mAh | 35 A | 67g | Check the exact cell revision and discharge conditions |
| **Molicel P45B** | 4500mAh | 45 A continuous with 80°C cutoff | 70 g max | Higher capacity than P42A. Molicel also lists the succeeding P50B. |
| **Samsung 50E** | 5000mAh | 10 A | 69g | Check pack current and temperature under the intended load |

**6S1P pack (6× 21700 P42A):** Up to 420 g in cells alone, 4200 mAh and **90.72 Wh nominal** (6 × 3.6 V × 4.2 Ah). The 25–40 minute cruise figure is an estimate. Every cell carries full pack current, and the assembled pack’s wiring, connections and thermal limits determine its safe current regardless of ESC rating. See the [P42A](https://www.molicel.com/wp-content/uploads/INR21700P42A-V4-80092.pdf) and [P45B](https://www.molicel.com/wp-content/uploads/INR21700P45B_1.2_Product-Data-Sheet-of-INR-21700-P45B-80109.pdf) datasheets.

#### Li-Ion 18650 Cells (Lighter, Less Capacity)

| Cell | Capacity | Max Continuous | Weight | Best For |
|------|----------|---------------|--------|----------|
| **Sony/Murata VTC6** | 3000mAh | 15A | 46g | Balanced capacity/current |
| **Samsung 30Q** | 3000mAh | 15A | 46g | Budget alternative to VTC6 |
| **Samsung 35E** | 3500mAh | 8A | 50g | Max range, very gentle flying |

**6S1P pack (6× 18650 VTC6):** About 276 g in cells alone, 3000 mAh and **64.8 Wh nominal** (6 × 3.6 V × 3 Ah). The 20–30 minute cruise figure is an estimate.

#### LiPo (For Aggressive LR Flying)

| Battery | Config | Weight | Flight Time | Best For |
|---------|--------|--------|-------------|----------|
| 1800mAh 6S | 6S/100C | ~270g | 12-16 min | Mixed LR + freestyle (Platy style) |
| 2200mAh 6S | 6S/100C | ~320g | 15-20 min | Moderate range, punchy |
| 1500mAh 6S | 6S/100C | ~225g | 10-14 min | Lighter, more agile |

**Decision guide:**
- Want longer cruise endurance? → **Li-Ion 21700 (P42A or P45B)**
- Want a pack for higher transient loads? → **LiPo 1800-2200mAh 6S**, sized for measured current
- Budget / lighter build? → **Li-Ion 18650 (VTC6)**

### Flight Controller & ESC

Same principles as 5-inch builds. Check the exact flight controller target in the intended INAV release before buying.

| Stack | FC + ESC | Price | Notes |
|-------|----------|-------|-------|
| **[SpeedyBee F405 V4 BLS 55A](https://www.speedybee.com/speedybee-f405-v4-bls-55a-30x30-fc-esc-stack/)** | F4 + BLHeli_S 55 A (Bluejay-flashable) | $65-80 | INAV 9.1.0 target. SpeedyBee lists it as discontinued. Retailers may still have stock. |
| ~~**Mamba F722 + F50 Pro**~~ | F7 + BL32 50A | — | F50 Pro stock note from Sept 2026. The Mamba F722 MK4 + T-Motor F55A Pro II pairing is listed in [COMPONENTS.md](./COMPONENTS.md). Confirm retailer availability and exact firmware before buying. |
| **[GEPRC TAKER H743 MINI 32Bit 60A](https://geprc.com/product/geprc-taker-h743-mini-32bit-60a-stack/)** | H743 + TAKER H60 MINI 60 A (AM32) | — | 20×20 mm mounting and integrated barometer. Confirm INAV target support before choosing it for an INAV build. |
| **[Matek F722-SE](https://www.mateksys.com/?portfolio=f722-se)** | F7 (standalone) | — | End-of-life. INAV 9.1.0 target for existing boards. One 5 V BEC and a 3.3 V LDO. |

**Key requirements for LR:**
- Barometer (altitude hold)
- Sufficient UARTs (RX, GPS, VTX smart audio minimum)
- Calibrated battery-current sensor (estimates mAh consumed)
- SD card slot (blackbox for tuning efficiency)

### GPS Module

A compatible, configured GNSS module supports position tracking and RTH. INAV 9.x requires u-blox protocol 15.00 or newer. Check the exact module.

| GPS Module | Price | Notes |
|-----------|-------|-------|
| **BN-880** | $12-18 | GPS + compass. Verify GNSS protocol support on the exact revision. |
| **Beitian BN-220** | $10-15 | GPS only, no compass (lighter) |
| **[Matek M10-5883](https://www.mateksys.com/?portfolio=m10-5883)** | — | End-of-life. M10 GNSS and compass for existing builds. |
| **[Flywoo GOKU GM10 Mini V3 with compass](https://flywoo.net/products/goku-gm10-mini-v3-gps-w-compass)** | $19.99 | Flywoo US list price, Dec 2026. Verify protocol for the intended INAV release. |

### Radio System

For Denmark choose region-compliant ELRS 2.4 GHz or verified EU868 equipment. FCC915 at 1 W is outside Danish licence-free FPV conditions. Published [ExpressLRS distance records](https://www.expresslrs.org/info/long-range/) do not establish reach in the Danish configuration.

| Component | Recommendation | Price | Compatibility |
|-----------|---------------|-------|-------|
| TX Module | **Bandit Micro ELRS 868/915 MHz** | $30-45 | Select the appropriate regional version and verify its permitted operating conditions |
| RX | **HappyModel ES900RX** | $18-25 | Match the transmitter’s band, regulatory domain and ELRS major version |
| Alternative TX | **BetaFPV Micro 900 MHz** | $25-35 | Verify the exact EU variant and configuration before buying |
| Radio | **Radiomaster Boxer** or **TX16S** | $90-200 | — |

**Platy's choice:** Radiomaster Boxer Crush + Bandit Micro ELRS 868MHz module.

### Video System

| System | Video Link Reach | Latency | Weight | Notes |
|--------|-------|---------|--------|-------|
| **Analog 1.6 W** | Setup-dependent at compliant power | ~10ms | 5-10g | Rated output is outside Danish licence-free FPV conditions. Use the guide’s conservative **25 mW e.i.r.p.** ceiling and keep the occupied emission within **5725–5875 MHz**. A menu setting of 25 mW conducted plus 2 dBi net antenna gain gives about 40 mW e.i.r.p. |
| **[DJI O4](https://www.dji.com/o4-air-unit/specs) / O4 Wide / O4 Pro** | O4 and Wide 6 km CE / 10 km FCC, Pro 8 km CE / 15 km FCC | 20 ms best-case (O4 and Wide), 15 ms (Pro) | O4 8.2 g before mount and antenna, Wide 13.3 g plus antenna, Pro 32 g plus two antennas | DJI range tests used Goggles 3/N3 in unobstructed, interference-free conditions. |
| **[DJI O3](https://www.dji.com/support/product/o3-air-unit)** | 2 km CE / 10 km FCC in DJI testing | Mode and goggles dependent | 36.4 g plus antenna | Onboard 4K recording |
| **Walksnail Avatar** | 5-8 km | 22-35ms | ~30g | Middle ground |

**For weight and latency:** Analog can be a good fit. A directional receive antenna on your goggles can improve reception in the direction it is aimed.

**For recording:** DJI O4 gives you 4K onboard without carrying a GoPro.

---

## Distance & Flight Time Reference

### Flight Time by Battery (illustrative 7" build, ~700–900 g dry)

| Battery | AUW | Cruise Time | Aggressive Time |
|---------|-----|-------------|-----------------|
| 6S 1300mAh LiPo | ~900g | 8-12 min | 6-8 min |
| 6S 1800mAh LiPo | ~1000g | 12-16 min | 8-12 min |
| 6S 2200mAh LiPo | ~1100g | 15-20 min | 10-14 min |
| 6S 18650 Li-Ion (VTC6) | ~1000g | 20-30 min | 14-20 min |
| **6S 21700 Li-Ion (P42A)** | **~1150g** | **25-40 min** | **18-25 min** |

### Range by Setup

| Setup | Battery-Limited One-Way Radius | Battery-Limited Round Trip | Link and Operating Limits |
|-------|---------------|------------|-----------------|
| 7" + 1800mAh LiPo + Analog | 4.0–8.5 km | 8.0–17.1 km | Analog link reach at compliant power is unverified. Open-category VLOS applies. |
| 7" + Li-Ion 18650 + Analog | 6.7–16.0 km | 13.3–32.0 km | Analog link reach at compliant power is unverified. Open-category VLOS applies. |
| 7" + Li-Ion 21700 + DJI O4 | **8.3–21.3 km** | **16.7–42.7 km** | Base O4 video test reach is 6 km CE / 10 km FCC. Open-category VLOS applies. |
| 7" + Li-Ion 21700 + Analog + Patch | 8.3–21.3 km | 16.7–42.7 km | A receive patch changes the link budget. The battery estimate is the same. |
| **Extreme (optimized)** | Build-dependent | Build-dependent | BVLOS requires the applicable approval. |

### The Distance Formula

```
Illustrative one-way radius (km) = flight time (h) × cruise speed (km/h) ÷ 2.5
```

In still air at equal outbound and return ground speeds, the 2.5 factor assigns **80% of the stated time** to the two legs. The setup table uses 50–80 km/h and the matching cruise times above, so the 21700 case runs from (25 ÷ 60 × 50) ÷ 2.5 to (40 ÷ 60 × 80) ÷ 2.5. Allow separately for wind, detours and a pack-specific reserve based on measured usable energy, voltage sag and conditions.

| Flight Time | Cruise Speed | Battery-Limited One-Way Radius | Round Trip |
|-------------|-------------|-------------|------------|
| 12 min | 70 km/h | 5.6 km | 11.2 km |
| 20 min | 70 km/h | 9.3 km | 18.7 km |
| 25 min | 75 km/h | 12.5 km | 25.0 km |
| 30 min | 80 km/h | 16.0 km | 32.0 km |
| 40 min | 80 km/h | 21.3 km | 42.7 km |

---

## Firmware for 7" Long Range

### iNav (Recommended for Most LR Builds)

- GPS waypoint missions
- Configurable RC failsafe RTH with a valid home position and navigation state
- Position hold, altitude hold
- Multirotor Cruise mode combines Course Hold and Altitude Hold. Pilot input governs movement. See [INAV navigation modes](https://github.com/iNavFlight/inav/wiki/Navigation-modes).
- Efficient power management
- Mission planner for pre-planned routes

### Ardupilot (For Extreme Range / Full Autonomy)

- Complex waypoint missions with actions
- Geofencing
- Advanced failsafes (multiple layers)
- Terrain following
- Companion computer integration
- Useful when the operation calls for more autonomy or layered contingencies

### Which to Choose

| Use Case | Firmware |
|----------|----------|
| Mountain surfing (Platy style) | **iNav** — RTH safety, position hold for recovery |
| Distance cruising | **INAV** — Cruise mode and configurable RTH |
| Waypoint mapping missions | **Ardupilot** — full mission planning |
| Mixed freestyle + LR safety | **Betaflight with configured GPS Rescue** — supports landing and disarm |

---

## Safety for Long Range Flying

In Denmark, carry mandatory liability insurance with at least **0.75 million SDR** of cover ([current order §4](https://www.retsinformation.dk/eli/lta/2023/1649) and [new order §6](https://www.retsinformation.dk/eli/lta/2026/1025)). Open-category flights stay within actual VLOS. Obtain the applicable approval before flying BVLOS.

**Danish Remote ID:** Until 31 December 2026, BEK 1649 applies. From 1 January 2027, [BEK 1025 of 20 November 2026](https://www.retsinformation.dk/eli/lta/2026/1025) applies. Section 4 covers sensor-equipped builds such as these camera quads with a take-off mass of at least 250 g. Exemptions cover model-aircraft flights at sites, meets or competitions within a geographically bounded area approved by Trafikstyrelsen, and tests or practice in areas it approved for that purpose. Fly with direct Remote ID active. Any add-on must meet Part 6 of the Annex to Delegated Regulation (EU) 2019/945. The EU Specific-category Remote ID requirement already applies under UAS.SPEC.050(1)(l)(ii). See [droneregler.dk](https://www.droneregler.dk/).

### Mandatory

| Feature | Why |
|---------|-----|
| Observer for Open-category goggle FPV | Stands alongside the pilot, keeps the aircraft in unaided sight and communicates effectively. VLOS does not extend. [Danish FPV rules](https://www.droneregler.dk/fpv-droneflyvning-med-kamerabriller) |
| Configured and tested RC failsafe | For [INAV RTH](https://github.com/iNavFlight/inav/wiki/Failsafe), verify valid home and navigation. Independent video loss does not trigger RC failsafe. GNSS loss during RTH can cause an emergency landing. |
| Battery telemetry on OSD | Estimate mAh consumed with a calibrated current sensor. Usable remainder depends on starting charge, condition and load. The F405 V4 BLS 55 A has a current-sensor output without ESC telemetry. |
| Low-voltage alarm | Warning before critical battery |
| RSSI + link quality on OSD | Monitor the ELRS RC link. Check video reception separately. |

### Strongly Recommended

| Feature | Why |
|---------|-----|
| Directional patch antenna (goggles) | Can improve reception in the direction it is aimed |
| Buzzer + GPS coordinates on OSD | Helps locate the drone after a crash |
| Pre-planned route (INAV mission) | Check the path for terrain and obstacles. Waypoints provide no obstacle detection. |
| Second battery for goggles | Goggles dying = lost drone |

---

## Sample Builds

Quad-only USD subtotals cover the rows shown. Where §4 requires an add-on from 1 January 2027, the [Dronetag BS](https://www.dronetag.com/products/bs) reference price is **EUR 89** (manufacturer list price, Dec 2026), separate from these subtotals. Any alternative needs a declaration of conformity with Part 6 of Regulation (EU) 2019/945.

### Platy-Style Mountain Surfer (Aggressive LR)

LiPo for higher transient loads and analog for low latency. The sample gives a battery-based estimate only.

| Component | Choice | Price |
|-----------|--------|-------|
| Frame | Kayouloin 7" | ~$60 |
| Motors | 2806.5 1300KV (x4) | ~$80 |
| FC + ESC | SpeedyBee F7 V3 BL32 50 A (legacy stack, if already available) | ~$85 |
| Props | Tri-blade 7x3.5 | ~$5/set |
| Battery | 6S 1800mAh LiPo | ~$35 |
| GPS | BN-880 (check the exact module’s INAV protocol support) | ~$15 |
| VTX | Analog 5.8 GHz with verified Danish-compliant configuration. See Video System above. | ~$35 |
| RX | ELRS matched to the transmitter’s EU band and domain | ~$20 |
| Firmware | iNav | Free |
| **Total (quad only)** | | **~$335** |

*Cruise estimate 12–16 min. At 50–80 km/h, battery alone gives a 4.0–8.5 km one-way radius on paper. Video reach at compliant power is unverified. Open-category VLOS applies.*

### Maximum Distance Explorer (Li-Ion LR)

Li-Ion for cruise endurance and DJI for digital video. Confirm the base O4 camera and VTX mount fit before buying.

| Component | Choice | Price |
|-----------|--------|-------|
| Frame | AOS 7 V5 Frame Kit (iFlight US list price, Dec 2026) | $119.99 |
| Motors | T-Motor/T-HOBBY F90 2806.5 1300KV (×4, manufacturer list price, Dec 2026) | $119.60 |
| FC + ESC | SpeedyBee F405 V4 BLS 55 A (if available). Verify mounting and connector clearance. | ~$70 |
| Props | Bi-blade 7x3 | ~$5/set |
| Battery | 6S 21700 Li-Ion (P42A) | ~$60 |
| GPS | Flywoo GOKU GM10 Mini V3 with compass. Flywoo US list price, Dec 2026. Verify protocol support before purchase. | $19.99 |
| VTX | Base DJI O4 Air Unit, 3.7–13.2 V. Use the F405 V4’s regulated 9 V rail (3 A shared rating). Verify pinout, actual voltage and spare current capacity before connecting. Raw 6S reaches 25.2 V and exceeds the O4 limit. O4 Pro is rated 7.4–26.4 V. | ~$120 |
| RX | ELRS 2.4 GHz in a compliant EU configuration, matched to the transmitter | ~$20 |
| Firmware | iNav | Free |
| **Total (quad only)** | | **~$535** |

*Cruise estimate 25–40 min. Battery-limited one-way radius 8.3–21.3 km at the speeds above. Base O4 video test reach 6 km CE. Open-category VLOS applies.*

### Budget Distance Flyer

Budget example for cruise endurance with analog video.

| Component | Choice | Price |
|-----------|--------|-------|
| Frame | TBS Source One 7" | ~$30 |
| Motors | Emax ECO II 2807 1300KV (x4) | ~$65 |
| FC + ESC | SpeedyBee F405 V4 BLS 55 A (BLHeli_S, if available) | ~$70 |
| Props | Bi-blade 7x3.5 | ~$5/set |
| Battery | 6S 18650 Li-Ion (VTC6) | ~$35 |
| GPS | BN-880 (check the exact module’s INAV protocol support) | ~$15 |
| VTX | Analog 5.8 GHz with verified Danish-compliant configuration. See Video System above. | ~$35 |
| RX | ELRS 2.4 GHz in a compliant EU configuration, matched to the transmitter | ~$20 |
| Firmware | iNav | Free |
| **Total (quad only)** | | **~$275** |

*Cruise estimate 20–30 min. At 50–80 km/h, battery alone gives a 6.7–16.0 km one-way radius on paper. Video reach at compliant power is unverified. Open-category VLOS applies.*

---

## YouTube Resources — 7" Long Range

### PlatyFPV (Mountain Surfing Specialist)

| # | Title | Why Watch |
|---|-------|-----------|
| 1 | [PLATY LONG RANGE SETUP TOUR](https://www.youtube.com/watch?v=IkLi6TvG_Ac) | **Complete gear breakdown** — every component explained |
| 2 | [EPIC FPV Long Range Rescue Mission](https://www.youtube.com/watch?v=beGM6D8SqNc) | Full gear in description, demonstrates range capability |
| 3 | [Platy Style / FPV Mountain Surfing](https://www.youtube.com/watch?v=GsZHVOmzoYQ) | Defines "Platy Style" — analog, nostab, 7-inch, French Alps |
| 4 | [DOLOMITES HIGH SPEED MOUNTAIN SURFING (UNCUT)](https://www.youtube.com/watch?v=ubFStwMYCOM) | Full uncut run — real 7" LR flying |
| 5 | [3 EPIC DIVES ACROSS THE ALPS](https://www.youtube.com/watch?v=-yfnZ17V8QM) | Commented flights with decisions explained |
| 6 | [Flowing with the Mountains](https://www.youtube.com/watch?v=0pvl8mfTkyk) | Cinematic mountain surfing (Feb 2026) |
| 7 | [CRAZY FPV DRONE HIGH SPEED MOUNTAIN RUN (4K)](https://www.youtube.com/watch?v=YPNtouPtkJY) | 4K quality aggressive LR |

### Other 7" Long Range Channels

| Channel | Focus |
|---------|-------|
| **Painless360** | iNav setup for LR builds |
| **Pawel Spychalski** | iNav developer, deep technical LR content |
| **Mads Tech** | Long range builds with detailed component selection |
| **Oscar Liang** (written) | Best written guides at oscarliang.com |
| **Gal Kremer** | Long range FPV flying, distance records |

---

## Notes

- All PlatyFPV URLs verified as of May 2026.
- Li-Ion cells require spot welding or pre-built packs — you cannot solder directly to cells safely.
- INAV and ArduPilot support configured RTH. Betaflight GPS Rescue also supports landing and disarm when configured and tested for the build.
- Danish VLOS depends on actual unaided sight, measured diagonal prop-tip span and visibility. A measured 0.50 m span gives **183.5 m** before visibility can reduce it. See [Trafikstyrelsen’s VLOS guidance](https://www.en.droneregler.dk/vlos-drone-operations-within-visual-line-of-sight).
- Start with a LiPo build if you're coming from 5" — learn the handling before committing to Li-Ion distance flights.
