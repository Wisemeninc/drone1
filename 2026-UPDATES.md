# 2026 Updates — What Changed

> **Note (May 2026):** All corrections below have been inlined into the base documentation files (COMPONENTS.md, BUILD-GUIDE.md, BUDGET-TIERS.md, SHOPPING-LIST.md, TRADE-OFFS.md, REGULATIONS.md). This file now serves as a changelog explaining *why* things changed. Each base doc is accurate standalone — you don't need to cross-reference this file.

Last updated: **December 7, 2026** (corrections only). For what changed after September, see [2026-12-UPDATE.md](./2026-12-UPDATE.md).

---

## What Changed Since May 2026

Four months of drift, checked on 2026-09-05 against vendor release notes and authority pages where they exist; sourcing is noted per item, and items that rest on shop listings or buyer-guide roundups say so. The regulatory item is the one that should change what you buy.

### A. Denmark adopts direct Remote ID for sensor-equipped drones of at least 250 g

**This supersedes the "no major 2026 changes" line this file used to carry.**

[BEK 1025 of 20 November 2026](https://www.retsinformation.dk/eli/lta/2026/1025) was published on 23 November 2026. BEK 1649 applies through 31 December 2026. BEK 1025 applies from 1 January 2027 and repeals BEK 1649. From then, drones with one or more sensors, including FPV cameras, and a take-off mass of at least 250 g must fly with active direct Remote ID throughout Denmark (§4). That includes this 500–700 g DIY quad in Open A3, with no transition period for private pilots.

Model aircraft flown at model-flying sites, meets or competitions are exempt within geographically bounded areas approved by Trafikstyrelsen, as are test and practice flights in areas approved for that purpose (§4 stk. 2–3). Under §5, a sensor-equipped drone under 250 g otherwise exempt from Remote ID may fly in a flight-safety-critical or security-critical drone zone with active compliant direct Remote ID and a zone permit, or at an approved model-flying site.

This 5-inch build already requires a logbook outside the model-club exemption under [BEK 1649 §5](https://www.retsinformation.dk/eli/lta/2023/1649). Keep it for five years and show it to Trafikstyrelsen on request. From 1 January 2027, show it to police on request too (BEK 1025 §7). For manual logs, record date, start/end time, aircraft, area or route, maximum height above terrain, and pilot name and certificate.

Separately, **the DK-STS-03 droneerklæring expired 1 January 2026**. It was a Specific-category standard scenario. Open A3 hobby flights follow their own rules.

An earlier version of this section also claimed an **EASA "privately built drones framework"** was due in Q3 2026. No such EASA rulemaking could be found; the claim traced to a blog. The governing rule — `UAS.OPEN.040(4)(a)`, privately built under 25 kg in A3 — is permanent, and the Article 22 transition that did expire (31 Dec 2023) applied to commercial legacy drones, not home builds. Removed.

**Impact on builds:** Budget **€89** for the [Dronetag BS](https://www.dronetag.com/products/bs) (manufacturer list price, December 2026) and allow for its installed weight. External equipment must meet Part 6 of the Annex to Delegated Regulation (EU) 2019/945. Check any alternative's declaration of conformity and installation requirements. A bare ESP32 or flight-controller firmware broadcast is not an established compliance route. See [REGULATIONS.md](./REGULATIONS.md) and [droneregler.dk](https://www.droneregler.dk).

### B. Betaflight 2026.6 / 2026.6.1 (August 2026)

The June builds were release candidates. 2026.6.1 shipped on 2 August and 2026.6.2 followed on 16 September. The changes below are from the 2026.6 series.

- **GPS Rescue rebuilt** on a new 3D position estimator — noticeably more precise
- **Optical flow position hold** — holds position without GPS lock (needs a supported flow sensor)
- **Switchable battery profiles** with independent voltage and capacity settings
- **CAN bus support** and the first DroneCAN GPS implementation
- **Modernised app**, in-app Blackbox log viewer, native Android firmware flashing over USB, a dedicated iOS app, and the Betaflight Bridge companion
- **New platforms:** ESP32, STM32H5 / N6 / C5, STM32H757 dual-core, X32M7, RP2350 pixel OSD
- **Expanded MAVLink** telemetry for QGroundControl
- **Autopilot and waypoint missions — simulation only, not flight-ready.** Do not plan a build around them.

**Impact on builds:** GPS is useful for Rescue when the feature is configured and tested. On F4, start at 4 kHz and check the target, gyro rate, motor protocol and scheduler load before changing it. Betaflight applies loop restrictions conditionally. [Betaflight configuration source](https://raw.githubusercontent.com/betaflight/betaflight/2025.12.1/src/main/config/config.c)

[Betaflight 2026.12.1](https://github.com/betaflight/betaflight/releases/tag/2026.12.1), released 2 December 2026, is the current stable release after 2026.6.2. The [Betaflight App](https://github.com/betaflight/betaflight-app) now assigns UARTs per feature, with Ports serving as an overview. Waypoint missions remain experimental despite early field tests. [2026.12 release notes](https://betaflight.com/docs/wiki/release/Betaflight-2026-12-Release-Notes)

**This guide's advice for beginners:** Use 2026.12.1 or stay on 2026.6.2 for a few weeks while the new release settles. Back up your configuration either way and treat a cross-release upgrade as a fresh setup.

### C. ExpressLRS 4.1.0 (July 2026)

[4.1.0](https://github.com/ExpressLRS/ExpressLRS/releases/tag/4.1.0), released 17 July 2026, is the current stable release. Check the exact hardware target and keep your transmitter and receiver on the same compatible major version and RF mode.

- Smarter dynamic power (power-down threshold lowered from +1.5 SD to +0.5 SD, so it drops power more readily on a good link)
- Substantially fewer false "telemetry lost" callouts, via a linearly-scaled grace period
- **Bind phrases settable from the handset Lua script** — no WiFi needed
- **GPS time sync to the handset** from the flight controller or a serial GPS via a new CRSF message
- WebUI VBAT calibration, millivolt-precision voltage telemetry
- Groundwork for Semtech's **LR2021**. Upstream support landed after 4.1.0 and is outside the current stable release. [Upstream change](https://github.com/ExpressLRS/ExpressLRS/pull/3697)

**Impact on builds:** A matched 3.x setup can stay on 3.x. See the 4.0 upgrade checks below before moving either end of the link to 4.x.

### D. RadioMaster TX16S MK3 (January 2026)

The premium radio pick in this guide was the previous generation.

| Radio | Notes |
|-------|-------|
| **TX16S MK3** | **Current flagship** — STM32 H7, 5-inch screen, dual-band Gemini ELRS, [ELRS version $199.99](https://radiomasterrc.com/products/tx16s-mk3-radio-controller) |
| TX16S MKII | Previous generation, [manufacturer list price $219.99](https://radiomasterrc.com/products/tx16s-mark-ii-radio-controller) |

Prices are RadioMaster's December 2026 USD listings before Danish landed costs. Simultaneous 2.4 GHz and 900 MHz operation requires a [Gemini Xrossband (GemX) receiver](https://www.expresslrs.org/software/gemini/).

### E. Digital video: the field widened

The old "no major confirmed 2026 products" line for HDZero/Walksnail no longer holds.

- **Walksnail Avatar HD Pro** — 1080p/60 video, 1080p or 720p onboard recording and a manufacturer-quoted 22 ms average delay at high frame rate. Caddx lists 1080p/120 camera compatibility separately. The **Moonlight Kit** records 4K/60 onboard. [Avatar HD Pro](https://www.caddxfpv.com/products/walksnail-avatar-hd-pro-kit) · [Moonlight Kit](https://www.caddxfpv.com/products/walksnail-moonlight-kit)
- **OpenIPC and Ascent** now appear routinely in 2026 system comparisons alongside DJI, HDZero and Walksnail. OpenIPC is the open-source, no-lock-in option.

**Sourcing caveat:** the OpenIPC/Ascent entries come from 2026 buyer-guide roundups rather than hands-on testing — research before buying.

**DJI O4 remains the current generation.** The range includes O4, O4 Wide and O4 Pro. DJI's Danish download page lists release notes dated 2 July 2026. [DJI O4 release notes and downloads](https://www.dji.com/dk/downloads/products/o4-air-unit)

---

## Earlier in 2026 (May) — Major Changes

### 1. DJI O4 Replaces O3 as Current-Gen

The DJI O3 Air Unit is now previous-generation. **DJI O4** is the current system:

| System | Status | Notes |
|--------|--------|-------|
| DJI O3 | Previous gen | 7.4–26.4 V input |
| **DJI O4** | **Current gen** | 3.7–13.2 V input |
| **DJI O4 Wide** | **Current gen** | Wide variant, 3.7–13.2 V input |
| **DJI O4 Pro** | **Current gen** | Higher-end variant, 7.4–26.4 V input |
| **DJI FPV Remote Controller 3 (RC3)** | Introduced 11 April 2024 | DJI control with Goggles 3 or N3. Configure the FC for SBUS. |

**Impact on builds:**
- Consider DJI O4 for a premium build. On 4S or 6S, feed O4 or O4 Wide from a regulated rail within spec with sufficient current capacity. A full 4S pack is 16.8 V and a full 6S is 25.2 V, so keep either model off the raw battery feed, including when replacing an O3. [DJI O4 specs](https://www.dji.com/o4-air-unit/specs) · [DJI O3 manual](https://dl.djicdn.com/downloads/DJI_O3_Air_Unit/20230329/DJI_O3_Air_Unit_User_Manual_v1.0_EN.pdf)
- Goggles are required for video. For DJI control, pair Goggles 2 or Integra with DJI FPV Remote Controller 2, or Goggles 3 or N3 with DJI FPV Remote Controller 3. Use an FC with SBUS support and configure it for SBUS. [DJI compatibility](https://www.dji.com/o4-air-unit/faq) · [RC3 announcement](https://www.dji.com/dk/newsroom/news/dji-launch-avata-2-en)
- O3 is a previous-generation mid-range option. Compare current prices.

### 2. ExpressLRS 4.0.0 (Major Release — 6 February 2026)

**ELRS 4.0 is a breaking change. Not backward-compatible with ELRS 3.x/2.x/1.x.**

Key new features:
- **1000 Hz FSK mode (K1000)** on 2.4 GHz for LR1121 hardware, with module baud rate of at least 921k
- **Automatic Antenna Diversity** — switches between True Diversity and Gemini modes automatically
- **Statistical Adaptive Dynamic Power** — smarter power management replaces fixed thresholds
- **Double telemetry bandwidth** in Gemini mode
- **Direct GPS input on receiver** — RX can read GPS directly (NMEA, 115200 baud)
- **New WebUI** — complete rewrite, much cleaner

**Breaking changes:**
- **STM32-based hardware dropped** — R9M, ExpressLRS PP, Ghost hardware no longer supported
- **Flash filesystem changed** from SPIFFS to LittleFS — settings lost on upgrade
- TX and RX need the same compatible major version and RF mode. The arming channel changes in certain full-resolution modes.

**Impact on builds:**
- Verify support for the exact target before flashing. Betaflight SPI receiver support is built into the FC firmware and defaults to ELRS v3 unless built with `USE_ELRSV4`. [SPI receivers](https://www.expresslrs.org/hardware/spi-receivers/) · [Betaflight SPI source](https://raw.githubusercontent.com/betaflight/betaflight/2026.12.1/src/main/rx/expresslrs_common.h)
- Before moving from 3.x to 4.x, back up your settings. After flashing, verify binding, channel mappings, arming and failsafe with props off. [ExpressLRS 4.0.0 release notes](https://github.com/ExpressLRS/ExpressLRS/releases/tag/4.0.0)

### 3. Betaflight 2025.12 (New Versioning + Major Features)

Betaflight switched to **calendar-based versioning** (YYYY.M.PATCH) with releases every 6 months.

**New autonomous flight features:**
- **Altitude Hold** — maintains altitude via barometer/GPS
- **Position Hold** — GPS-based hold needs a usable heading from a calibrated compass or GPS-derived heading acquired in flight. A compass is recommended. [Betaflight 2026.6 release notes](https://betaflight.com/docs/wiki/release/Betaflight-2026-6-Release-Notes)
- **Collision Detection** — experimental
- **Auto-disarm on landing impact** — safety feature

**New hardware support:**
- H725 CPU (next-gen FC processor)
- Raspberry Pi RP2350 MCU
- APM32F40X series (Chinese STM32 alternative)
- New gyro support includes IIM42653, ICM456xx and LSM6DSV16X. The ICM-42688-P driver was already present in [Betaflight 4.5.0](https://raw.githubusercontent.com/betaflight/betaflight/4.5.0/src/main/drivers/accgyro/accgyro_spi_icm426xx.c).

**Other additions:**
- ELRS FLRC F-modes support
- Progressive Web App configurator (auto-updates, no desktop app needed)
- Board alignment simplified (separate gyro alignment removed)
- MAVLink improvements
- Caddx camera gimbal support

**Impact on builds:**
- GPS can support altitude and position hold with the relevant build options and sensors.
- H7 offers CPU headroom. On F4, 4 kHz is a conservative starting point and the usable rate depends on the target, enabled features and scheduler load.
- For GPS-based Position Hold, configure a suitable altitude source and verify that the aircraft has a usable heading. [Betaflight build options](https://betaflight.com/docs/wiki/guides/current/Build-Options)

### 4. RadioMaster TX15 / TX15 Max (New Radio)

| Radio | Manufacturer list price (USD, December 2026) | Notes |
|-------|----------------------------------------------|-------|
| **RadioMaster TX15** | [$153.99](https://radiomasterrc.com/products/tx15-radio-controller-elrs-m2) | Color touchscreen, full-size gimbals, ELRS built-in |
| **RadioMaster TX15 Max** | [$219.99](https://radiomasterrc.com/products/tx15-max-radio-controller-elrs-m2) | Premium version, hall sensors, same form factor |

**Where it fits:** A smaller alternative to the TX16S with full-size gimbals and a colour touchscreen. Listed prices exclude Danish landed costs.

**Updated radio recommendations:**
- Budget: RadioMaster Pocket ($65) — unchanged
- **Mid-range: RadioMaster TX15 Max ($219.99 manufacturer list price)**
- Premium: RadioMaster TX16S MKII was the May pick. This guide switched to the TX16S MK3 in September 2026 after its January launch.

### 5. ESC Firmware: AM32 Growing

**AM32** is the open-source successor to BLHeli_32 (which is closed-source and effectively abandoned):
- Active development
- Growing hardware support
- Free (vs BLHeli_32 license fees baked into ESC price)
- Not yet universal — check if your ESC supports it before flashing

**Current status:** BLHeli_32 ESCs still work fine. AM32 is the future direction. No action needed for new builds unless you specifically want cutting-edge firmware.

---

## Updated Recommendations Table

| Category | Old (2025) Pick | 2026 Pick | Change Reason |
|----------|----------------|-----------|---------------|
| DJI Video (premium) | DJI O3 + Goggles 2 | **DJI O4 + compatible goggles** | O4 is current gen. Base O4 and O4 Wide need a regulated supply on 4S/6S. |
| DJI Video (mid) | — | **DJI O3** | Previous generation |
| Mid-range radio | RadioMaster Zorro ($100) | **RadioMaster TX15 Max ($219.99 manufacturer list price)** | Colour touchscreen and full-size gimbals |
| Premium radio | RadioMaster TX16S MKII | **RadioMaster TX16S MK3 ELRS ($199.99 manufacturer list price)** | H7 CPU, 5-inch screen and Gemini Xrossband |
| Remote ID (DK) | DIY A3 build exempt through 31 December 2026 | **Dronetag BS (€89 manufacturer list price)** | Active direct Remote ID required from 1 January 2027 for sensor-equipped drones with take-off mass of at least 250 g (BEK 1025 §4) |
| ELRS firmware | ELRS 3.x | **ELRS 4.1.0 on a supported, matched TX/RX** | Verify exact hardware and compatibility before updating |
| Betaflight | 4.5 | **2026.12.1** (previous stable 2026.6.2) | December release updates navigation and UART setup. The 2026.6 series rebuilt GPS Rescue. |
| FC processor | F7 recommended | **H7 recommended** | More CPU headroom |
| GPS module | Optional | **Optional for a beginner build** | Enables GPS-based features with the required configuration and sensors |

---

## What DIDN'T Change

- **Frame recommendations** — same brands, same quality, same prices
- **Motor recommendations** — Emax Eco II, iFlight XING2, T-Motor Velox all still current
- **Battery tech** — standard LiPo, no solid-state yet for FPV, same brands
- **Propeller options** — Gemfan 51466, HQProp, Ethix all still standard
- **Soldering equipment** — Pinecil V2 still best value
- **Budget tier pricing** — see the itemized [budget tier](./BUDGET-TIERS.md). Its EUR subtotal covers listed aircraft parts, packs and gear. Check which power supplies, radio batteries and compliance costs you need to budget separately.
- **ExpressLRS dominance** — still the clear winner for radio protocol
- **Regulations** — the adopted Danish Remote ID requirement for sensor-equipped drones with a take-off mass of at least 250 g takes effect on 1 January 2027 (BEK 1025 §4). DK-STS-03 expired on 1 January 2026. See section A.

---

## Action Items for Your Build

If you're ordering parts now:

1. **FC:** Buy H7-based if available in your price range (SpeedyBee/Mamba H7 stacks)
2. **ELRS:** Check the exact TX/RX targets and RF mode. Use a matched 3.x setup or upgrade both ends to compatible 4.x firmware using the checks above.
3. **Video:** DJI O4 for premium, DJI O3 for mid-range, and analog for budget. For O4 or O4 Wide on 4S/6S, verify the regulated 3.7–13.2 V supply and its current capacity.
4. **Radio:** RadioMaster TX15 Max is the smaller full-size-gimbal option. **TX16S MK3** is the premium pick.
5. **Betaflight:** This guide recommends starting with 2026.12.1 or staying on 2026.6.2 for a few weeks. Back up first and configure from scratch when moving between release series.
6. **GPS:** Optional. For GPS-based Position Hold, verify the build options, altitude source and heading. For GPS Rescue, verify stable navigation, a valid home point and heading, and safe return settings. [Betaflight GPS Rescue](https://betaflight.com/docs/wiki/guides/current/GPS-Rescue)

7. **Remote ID:** Budget **€89 manufacturer list price** for the Dronetag BS and account for its installed weight. Under BEK 1025 §4, this guide's camera-equipped 5-inch build requires active direct Remote ID from 1 January 2027 outside the approved-area exemptions.

**Before your first flight:** Verify Betaflight's RC-loss behaviour on the bench with props off. Stage 2 Drop disarms. Select Stage 2 GPS Rescue if you want Rescue to handle RC loss, and test the Rescue switch separately in suitable conditions. [Betaflight Failsafe](https://betaflight.com/docs/wiki/guides/current/Failsafe)

**The biggest change to the parts list** is Denmark's adopted direct Remote ID requirement for this build from 1 January 2027.
