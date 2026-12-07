# DIY Drone Build Guide — Outdoor 5" Quadcopter

A complete reference for building your own FPV drone from scratch, optimized for outdoor use.

## Documentation Index

| Document | Contents |
|----------|----------|
| [COMPONENTS.md](./COMPONENTS.md) | Every component category with specific models, pros/cons, and recommendations |
| [SOLDERING-GUIDE.md](./SOLDERING-GUIDE.md) | Tools, techniques, joint types, and beginner tips |
| [BUDGET-TIERS.md](./BUDGET-TIERS.md) | Budget / Mid-Range / Premium complete build breakdowns |
| [TRADE-OFFS.md](./TRADE-OFFS.md) | Distance vs Speed vs Flight Time analysis and decision matrix |
| [DISTANCE-RANGE.md](./DISTANCE-RANGE.md) | How far you can fly — range limits by build type, video system, and battery |
| [REGULATIONS.md](./REGULATIONS.md) | Danish and EU EASA rules for outdoor flying |
| [SHOPPING-LIST.md](./SHOPPING-LIST.md) | Copy-paste shopping lists for each budget tier |
| [VIDEOS.md](./VIDEOS.md) | Curated YouTube tutorials — soldering, building, flying, iNav, Ardupilot, inspiration |
| [2026-12-UPDATE.md](./2026-12-UPDATE.md) | December 2026 update — Remote ID law, Betaflight 2026.12.1, corrections |
| [2026-UPDATES.md](./2026-UPDATES.md) | Latest 2026 changes — Betaflight 2026.12.1, ELRS 4.1.0, TX16S MK3, Danish Remote ID from 1 January 2027 |

---

## Why a 5" Quad?

The 5-inch propeller quadcopter is the standard first DIY build because:

- **Best community support** — most tutorials, parts, and firmware targets
- **Balanced performance** — fast enough for racing, stable enough for filming
- **Repairable** — cheap replacement parts, standardized mounting (20x20mm and 30.5x30.5mm stacks)
- **Outdoor capable** — handles wind, has enough power for altitude, 3-8 min flight times
- **Learning platform** — skills transfer to all other sizes (3", 7", long-range)

## IMPORTANT: Simulator First

**Before you build, buy your radio and practice in a simulator.**

| Simulator | Price | Platform | Notes |
|-----------|-------|----------|-------|
| **VelociDrone** | £16.99 | PC | Realistic physics, competitive community. [Publisher base license, Dec 2026](https://velocidrone.com/shop) |
| **Liftoff** | €19.99 (PC) | PC/Console | Good graphics, beginner friendly. [Danish Steam price, Dec 2026](https://store.steampowered.com/api/appdetails?appids=410340&cc=dk&filters=price_overview) |
| **TRYP FPV** | €16.49 | PC | Modern, good freestyle feel. [Danish Steam price, Dec 2026](https://store.steampowered.com/api/appdetails?appids=1881200&cc=dk&filters=price_overview) |

**Why this matters:**
- 10-20 hours in a simulator teaches you to fly without breaking anything
- Your RadioMaster radio connects via USB as a game controller
- Muscle memory transfers directly to real flying
- **Saves $200-500+ in crashed parts** during your first month

Buy your radio first, fly the sim for 2-4 weeks while the rest of your parts ship.

## Build Order (Recommended Assembly Sequence)

1. Mount motors to frame arms
2. Solder motor wires to ESC pads (or connect via plugs)
3. Mount FC+ESC stack to frame with standoffs
4. With the battery disconnected, solder the XT60 lead and low-ESR capacitor to the matching ESC power pads. Choose a capacitor rated for the supply and expected transients (a fully charged 6S pack is 25.2 V).
5. Solder receiver to FC UART pads
6. Mount the VTX and connect its antenna. Check the exact VTX supply rating before soldering power. Base DJI O4 and O4 Wide need a regulated 3.7–13.2 V rail on 4S or 6S. O4 Pro accepts 7.4–26.4 V. [DJI O4 specs](https://www.dji.com/o4-air-unit/specs)
7. Mount and connect camera
8. Flash firmware (Betaflight / iNav)
9. Configure radio link (bind TX to RX)
10. Set up PID tuning (start with defaults)
11. Mount props (LAST — never power up with props until ready to fly)

## Key Decisions Before You Buy

| Decision | Impact |
|----------|--------|
| **4S vs 6S battery** | At the same electrical input power, 6S has 1.5× the nominal voltage and draws two-thirds the current of 4S. Weight, cost, efficiency and available power depend on the complete powertrain. |
| **Analog vs Digital FPV** | Analog = cheap entry ($80-150). Digital = expensive ($350-500) but far better image. |
| **Freestyle vs Long-range** | Determines motor KV, battery size, prop pitch, and radio frequency. |
| **BetaFlight vs iNav** | BetaFlight = acro/freestyle (now with altitude/position hold). iNav = GPS waypoints, return-to-home, long-range. |

## Firmware Quick Reference

| Firmware | Best For | GPS Support | Waypoints |
|----------|----------|-------------|-----------|
| **Betaflight 2026.12.1** | Freestyle, racing | **Altitude Hold, Position Hold, GPS Rescue, optical-flow hold** | Experimental (use simulation) |
| **INAV 9.1.0** | Long-range, autonomous | Full (RTH, position hold, cruise) | Yes |
| **Ardupilot** | Mapping, commercial, complex | Full | Yes |

**Note:** Betaflight **2026.12.1**, released 2 December 2026, is the current stable release. The previous stable was **2026.6.2** (16 September), following 2026.6.1 (2 August) and June release candidates. The [Betaflight App](https://github.com/betaflight/betaflight-app) now assigns UARTs on each feature's tab and uses the Ports tab as an overview. The December firmware adds a Kalman-filter position estimator that fuses GPS, barometer, rangefinder, optical flow and accelerometer data. It improves GPS Rescue near home, disarms by default on touchdown in Rescue and failsafe landings, stops motors if USB drops during a motor test, and adds fixed-wing navigation and pitot support. [December release notes](https://betaflight.com/docs/wiki/release/Betaflight-2026-12-Release-Notes)

Betaflight 2025.12 added Altitude Hold and Position Hold. The 2026.6 release rebuilt GPS Rescue and added optical-flow hold, switchable battery profiles, DroneCAN GPS, an in-app Blackbox viewer and native USB flashing on Android. For hold or Rescue modes, select the relevant [firmware build options](https://betaflight.com/docs/wiki/guides/current/Build-Options) and configure the required sensors and altitude source. GPS Position Hold needs valid heading from a calibrated compass or learned GPS heading. Optical-flow hold needs a supported flow sensor.

**This guide's advice:** Beginners can use 2026.12.1 now or stay on 2026.6.2 for a few weeks. Back up your configuration either way and treat a cross-release upgrade as a fresh setup. Practice experimental waypoint missions in simulation.

---

## Safety Essentials

- **Keep props off for bench work** and fit them only when ready for outdoor flight.
- **Before first power**, keep the battery disconnected while you verify XT60 and capacitor polarity and check for a persistent short across the supply pads. Before flight, check that props are tight, the battery is secure and the antenna is attached.
- **Verify failsafe before your first flight** with a props-off bench test. Betaflight Stage 2 Drop disarms and works on a build without GPS. If you choose GPS Rescue for RC loss, select it for Stage 2, verify a valid home position and safe return settings, then test Rescue on the switch in a controlled short-range flight within visual line of sight (VLOS). [Betaflight GPS Rescue](https://betaflight.com/docs/wiki/guides/current/GPS-Rescue)
- **Use a smoke stopper** on first power-up to limit fault current. Check polarity and supply voltage separately.
- **Fly the privately built 5-inch quad in Open A3** with A1/A3 competency, at least 150 m horizontally from residential, commercial, industrial and recreational areas, and with no uninvolved people endangered. With outdoor FPV goggles, keep an observer alongside you who maintains unaided visual contact and can communicate with you. [EASA Open category](https://www.easa.europa.eu/en/domains/drones-air-mobility/operating-drone/open-category-low-risk-civil-drones), [Danish FPV rules](https://www.droneregler.dk/fpv-droneflyvning-med-kamerabriller)
- **Carry Danish third-party liability insurance** with at least 0.75 million SDR of cover for this build. Order 1649 applies through 31 December 2026 (§ 4 for insurance). From 1 January 2027, adopted Order 1025 of 20 November 2026 applies (§ 6 for insurance). Its § 4 requires drones with a sensor such as an FPV camera and a take-off mass of at least 250 g to fly with active direct Remote ID throughout Denmark, subject to exemptions for approved model-flying and test or practice areas. Add-on equipment must meet Part 6 of the Annex to Delegated Regulation (EU) 2019/945. [Order 1649](https://www.retsinformation.dk/eli/lta/2023/1649), [Order 1025](https://www.retsinformation.dk/eli/lta/2026/1025)
- **Set a battery voltage alarm** (typically 3.5–3.6 V/cell for the landing warning and 3.3 V/cell for the critical threshold). Betaflight estimates per-cell voltage from pack voltage, so an individual weak cell can go undetected. [Betaflight Power & Battery](https://betaflight.com/docs/wiki/app/power-tab)
- **Carry a LiPo-safe bag** for battery transport and storage

---

## Optional: Indoor Training Drone (Tiny Whoop)

A **Tiny Whoop** is a small ducted quad, commonly 65–75 mm and around 25–35 g. Prop guards reduce contact risk during indoor practice. Get venue permission and keep clear of people and pets.

### Why Get One

- **Real physics** — simulators are good but nothing replaces actual flight feel
- **Indoor practice** — EU aviation rules exclude flight in enclosed spaces where escape into outside airspace is very unlikely, regardless of weight. Outdoor use of a camera-equipped non-toy whoop generally requires operator registration even below 250 g. [EASA applicability guidance](https://www.easa.europa.eu/en/document-library/easy-access-rules/online-publications/easy-access-rules-unmanned-aircraft-systems?erules-id=ERULES-1963177438-19500), [Danish operator registration](https://www.droneregler.dk/fritidsdroneflyvning/registrer-dig-som-privat-droneoperatoer)
- **Prop guards** — ducts protect the props in minor bumps, and replacement parts are inexpensive.
- **Same radio** — with the ELRS version of the RadioMaster Pocket, choose a whoop with a compatible ELRS receiver and matching major firmware version. The Pocket also comes in a CC2500 version.
- **Rainy day drone** — you'll use it forever, even after your 5" is built
- **Teaches repairs** — good intro to motor swaps, prop changes, and Betaflight config on a cheap platform

### What to Buy

**If you already have (or are buying) a RadioMaster radio:**

| Drone | Price | Size | Battery | Notes |
|-------|-------|------|---------|-------|
| **BetaFPV Meteor75 (ELRS)** | $109.99 (BETAFPV list) | 75mm | 1S 450 mAh BT2.0 | Original ELRS model unavailable direct in Dec 2026. [BETAFPV Meteor75](https://betafpv.com/products/meteor75-brushless-whoop-quadcopter-1s) |
| **Happymodel Mobula7 (analog ELRS)** | $80–100 (estimate) | 75mm | 1S | Some ship with SPI ELRS 2.x. For a 4.x radio, use a matching Betaflight target built with 4.x SPI support (introduced in 2026.6), since the FC firmware includes the receiver protocol. |
| **BetaFPV Meteor65 (ELRS)** | $109.99 (BETAFPV list) | 65mm | 1S 300 mAh BT2.0 | Original ELRS model unavailable direct in Dec 2026. [BETAFPV Meteor65](https://betafpv.com/products/meteor65-brushless-whoop-quadcopter-1s) |
| **EMAX Tinyhawk III (original BNF)** | $163.59 (EMAX direct, Dec 2026) | 76mm | 1S | FrSky D8/D16 receiver. [EMAX Tinyhawk III](https://shop.emax-usa.com/products/tinyhawk-3-fpv-racing-drone-bnf) |

**For the analog whoops above, use analog FPV goggles.** For DJI goggles, see the DJI-equipped whoop below.

| Goggles | Price | Notes |
|---------|-------|-------|
| **Eachine EV800D** | $50-60 | Box-style, cheap, works great for whoops |
| **Skyzone Cobra Lite** | $70-90 | Better optics, same purpose |

**Whoop and goggles subtotal:** about $130–254 using the prices above, or $130–200 for the ELRS models. An original Meteor75 with either pair comes to about $160–200 at its listed price.

### DJI-Compatible Option (One Pair of Goggles)

If you want to use your DJI Goggles 2 for everything:

| Drone | Price | Notes |
|-------|-------|-------|
| **BetaFPV Meteor75 Pro II O4** | $238.99 (O4 Wide/ELRS), $79.99 (without air unit) | BETAFPV direct prices, Dec 2026. O4 Wide works with DJI Goggles 2/3. The Aquila20 HD uses BETAFPV's P1 system and VR04 HD goggles. [BETAFPV variants](https://betafpv.com/products/meteor75-pro-ii-o4-brushless-whoop-quadcopter) |

More expensive, but means you only buy one set of goggles total.

### All-In-One Starter Kit (No Existing Radio)

If you want a ready-to-fly package with a radio and goggles:

| Kit | Price | Includes | Limitation |
|-----|-------|----------|-----------|
| **BetaFPV Cetus Pro RTF** | $189.99 (BETAFPV list, unavailable direct in Dec 2026) | Drone + radio + goggles | Limited reuse on a 5-inch build. [BETAFPV Cetus Pro](https://betafpv.com/products/cetus-pro-fpv-kit) |

**My recommendation:** Buy the RadioMaster Pocket ELRS LBT ($71.50) for both builds, the BETAFPV Air75 II Freestyle ($99.99), and analog goggles (budget $55). That's **$226.49**, or **$303.46** with the battery and charger example below, before the Pocket's two separately sold 18650 cells and any charger power supply you need. The Pocket and whoop prices are manufacturer listings from Dec 2026. BETAFPV lists the Air65 II and Air75 II from $99.99 direct. [RadioMaster Pocket](https://radiomasterrc.com/products/pocket-radio-controller-m2), [BETAFPV Air65 II](https://betafpv.com/products/air65-ii-brushless-whoop-quadcopter), [BETAFPV Air75 II](https://betafpv.com/products/air75-ii-brushless-whoop-quadcopter)

### Indoor Training Batteries

Match the 1S pack size and connector to your whoop. Use a charger with independent channels, stay nearby while charging, and select the termination voltage on the pack label (4.20 V for standard LiPo or 4.35 V for LiHV). The WhoopStor 3 needs a compatible supply rated for at least 40 W. The example uses manufacturer list prices checked in Dec 2026 and assumes you already have that supply.

| Item | Qty | Price |
|------|-----|-------|
| [BETAFPV LAVA 1S 450 mAh LiHV, BT2.0](https://betafpv.com/collections/batt-1s/products/lava-1s-450mah-75c-battery-4pcs) | 8 (two four-packs) | $43.98 |
| [VIFLY WhoopStor 3](https://viflydrone.com/products/vifly-whoopstor-6-ports-1s-battery-storage-charger-discharger) (six independent 1S channels) | 1 | $32.99 |
| **Total** | | **$76.97** |
