# Drone Components — Detailed Reference

Complete breakdown of every component category with specific models, pros/cons, and beginner recommendations.

---

## 1. Frame

The frame holds everything together. For outdoor 5" quads, carbon fiber is the only serious option.

### Carbon Fiber vs Alternatives

| Material | Weight | Durability | Vibration | Price | Verdict |
|----------|--------|-----------|-----------|-------|---------|
| **Carbon Fiber** | 80-120g | Shatters on extreme impact, very stiff | Excellent dampening | $25-100 | **Standard — use this** |
| Aluminum | 150-250g | Bends, doesn't shatter | Poor (resonates) | $15-40 | Avoid for quads |
| 3D Printed (TPU/PETG) | Varies | Flexible but weak | Moderate | $5-15 filament | Frame mounts/accessories only |

### Frame Geometry

| Layout | Description | Best For |
|--------|-------------|----------|
| **True-X** | Arms at 90 degrees, symmetric | General purpose, clean builds |
| **Stretched-X** | Front arms spread wider | Freestyle (smoother pitch) |
| **Deadcat** | Rear arms angled in | Keep props out of camera view |
| **H-frame** | Rectangular | Durability, heavy payloads |

### Arm Thickness

- **4mm arms** — lightweight, racing, breaks easier
- **5mm arms** — sweet spot for freestyle
- **6mm arms** — tank mode, heavy but nearly indestructible

### Recommended Frames

| Frame | Weight | Arm Thickness | Price | Pros | Cons |
|-------|--------|---------------|-------|------|------|
| **TBS Source One V5** | ~110g | 6 mm | $30-40 | Open-source, cheap spare arms, huge community, true-X | Basic design |
| **TBS Source One V6** | 136.5 g | 6 mm | — | Updated Source One frame | Match spares to V6 |
| **TBS Source Two V0.2** | ~125g | 5mm | $40-50 | Stretched-X, great for freestyle, thick arms | Slightly heavy |
| **ImpulseRC Apex 5" HD** | 115–125 g | 5.5 mm | $80-100 | Premium quality, HD camera mounting | Expensive, arms specific to frame |
| **Armattan Badger** | ~130g | 5mm | $55-75 | **Lifetime warranty on arms** — they replace free | Heavy, older design |
| **GEPRC Mark5** | 130 g | 5 mm | $45-60 | Clean design, HD mounting parts vary by version | Arms can be hard to find |
| **Diatone Roma F5 V2** | ~100g | 4mm | $35-50 | Lightweight, smooth, good value | 4mm arms break faster |

### Beginner Pick: Source One V5

- Arms cost $3-5 to replace (you WILL break arms learning)
- Thousands of build videos available
- Fits any standard 20x20 or 30.5x30.5 stack
- True-X layout is easiest to set up
- Match spare arms and printed mounts to the exact frame revision

---

## 2. Flight Controller (FC)

The brain of the drone. Runs Betaflight or iNav firmware, reads gyroscope data, and sends commands to the ESC.

### Processor Comparison

| Spec | F4 (STM32F405) | F7 (STM32F722) | **H7 (STM32H743)** |
|------|----------------|----------------|-----------------|
| Clock Speed | 168 MHz | 216 MHz | **480 MHz** |
| Flash Storage | 1 MB | Up to 512 KB | 2 MB |
| Blackbox Logging | Limited | Good | Excellent (high-rate) |
| PID Loop Rate | Depends on board, gyro, output protocol and firmware | Same dependencies | Same dependencies |
| UART Count | 3-5 | 4-6 | 6-8 |
| Future-proofing | **Legacy — CPU-limited, still supported** | Good | **Best — buy this in 2026** |
| Price Range | $25-40 | $35-60 | $45-80 |
| Betaflight Support | Check board target and build options | Check board target and build options | Check board target and build options |
| INAV Support | Check board target | Check board target | Check board target |

### Key FC Features to Look For

- **Barometer** — one altitude source for INAV. Check target and multirotor navigation requirements.
- **Bluetooth/WiFi** — configure from phone without USB cable (SpeedyBee)
- **SD card slot or onboard flash** — Blackbox logging for PID tuning
- **Current sensor** — tracks battery usage (mAh consumed)
- **Sufficient UARTs** — one for receiver, one for GPS, one for VTX smart audio, one for ESC telemetry if supported

### Recommended Flight Controllers

| FC | Processor | UARTs | Price | Pros | Cons |
|----|-----------|-------|-------|------|------|
| **SpeedyBee F405 V4** | F4 | 6 | $30-35 | Bluetooth config from phone, cheapest | Less CPU headroom for optional features |
| **SpeedyBee F7 V3** | F7 | 6 | $40-50 | WiFi blackbox download, solid | Manufacturer lists it as discontinued |
| **Mamba F722 MK4** | F7 | 5 | $35-45 | Proven reliable, Diatone support | No wireless config |
| **GEPRC TAKER H743 MINI FC** | H7 | 7 | — | Bluetooth and onboard barometer | 20×20 mm mounting |
| **GEPRC Span F722-BT-HD** | F7 | 6 | $45-55 | DJI connector built-in, Bluetooth | Proprietary connectors |

### FC+ESC Stacks (Buy Together)

| Stack | FC + ESC | Price | Pros |
|-------|----------|-------|------|
| **SpeedyBee F405 V4 BLS 55A** | F405 + 55 A BLHeli_S (Bluejay-flashable) | $65-80 | Matched 30.5×30.5 mm stack. Discontinued by SpeedyBee, with possible retailer stock |
| ~~**Mamba F722 + F50 Pro**~~ | F7 + BL32 50A | — | ⚠️ F50 Pro has no EU stock — see note below |
| **GEPRC TAKER H743 MINI 32Bit 60A** | H743 + TAKER H60 MINI 60 A AM32 | — | Matched 20×20 mm stack. Verify frame mounting before ordering |

### Beginner Pick: SpeedyBee F405 V4 Stack (budget) or H7 stack (recommended)

- **If budget is tight:** F405 V4 BLS 55A stack ($65–80 estimate) if a retailer still has it. Check the exact ESC and mounting before substituting a stack.
- **If you want more headroom:** Consider an F7 or H7 stack. Altitude Hold, Position Hold and GPS Rescue need a supported target, firmware options, sensors and configuration. GPS Position Hold needs a valid heading from a compass or acquired GPS heading.

Betaflight **2026.12.1** (2 Dec 2026) is current stable, following **2026.6.2**. The December release adds per-feature UART assignment in the Betaflight App and updates the position estimator. This guide recommends backing up the configuration and treating cross-release upgrades as a fresh setup. A beginner can use 2026.12.1 or stay on 2026.6.2 for a few weeks. The rebuilt GPS Rescue was introduced in 2026.6.

---

## 3. Motors

Motors convert electrical energy into thrust. The two key specs are **stator size** and **KV rating**.

### Understanding Motor Naming: 2306

- **23** = stator diameter in mm
- **06** = stator height in mm
- Wider stator = more torque
- Taller stator = higher RPM potential

### Stator Size Comparison

| Size | Torque | RPM | Weight | Best For |
|------|--------|-----|--------|----------|
| **2207** | Moderate | Higher (taller stator) | 30-34g | Racing, lighter builds |
| **2306** | Higher (wider stator) | Moderate | 33-36g | **Freestyle, carrying weight, all-around** |
| **2407** | High | High | 36-40g | Heavy rigs, 6S power |

### KV Rating Explained

KV = RPM per volt (unloaded). Higher KV gives a higher unloaded speed at the same voltage. Loaded current depends on the motor, voltage and propeller.

| KV | Battery | Character | Efficiency | Use Case |
|----|---------|-----------|-----------|----------|
| **1700-1800** | 6S | Smooth, efficient, long flights | Best | Long-range, cinematic, cruising |
| **1900-2100** | 6S | Balanced power and efficiency | Good | Freestyle on 6S |
| **2400-2555** | 4S | Balanced, responsive | Good | **Freestyle on 4S (most common beginner)** |
| **2700-2900** | 4S | Aggressive, power-hungry | Poor | Racing |

### The KV Decision

| If you want... | Choose | Why |
|----------------|--------|-----|
| Lower-KV 6S option | 1755KV XING2 2306 + 6S | Compare current with the intended propeller |
| 6S freestyle option | 1950KV Velox V2306 V2 + 6S | Use the 5–6S variant |
| Easiest beginner setup | 2400KV + 4S | 4S batteries cheaper, lighter crashes |
| Maximum speed | 2700KV + 4S | Highest RPM, racing class |

### Recommended Motors

| Motor | Size | KV | Price (×4) | Pros | Cons |
|-------|------|-----|-----------|------|------|
| **Emax Eco II 2306** | 2306 | 2400 | $40-50 | Best budget, widely available, proven | Basic bearings |
| **iFlight XING2 2306** | 2306 | 1755 (6S), 2555 (4S) | $55-65 | All-rounder, NSK bearings | Mid-price |
| **T-Motor Velox V2306 V2** | 2306 | 1950 (5–6S), 2400 (4S) | $70-90 (1950KV tier estimate) | Smooth, durable | Higher parts cost |
| **BrotherHobby Avenger V3 2306** | 2306 | 1900 | $60-75 | Excellent for 6S freestyle | Only makes sense on 6S |
| **Emax Eco II 2207** | 2207 | 1700 | $40-50 | Budget 6S long-range | Lower torque than 2306 |
| **T-Motor F60 Pro V 2207** | 2207 | 1750 | $80-100 | Premium 6S, tight tolerances | Expensive |

### Beginner Pick: Emax Eco II 2306 2400KV

- $10-12 per motor — cheap to replace when you crash
- Pairs with readily available 4S batteries
- Proven in thousands of builds
- Good enough performance for years of flying

---

## 4. ESC (Electronic Speed Controller)

The ESC converts the FC's digital commands into the 3-phase AC that spins brushless motors.

### 4-in-1 vs Individual ESCs

| Factor | 4-in-1 (Single Board) | Individual (4 Separate) |
|--------|----------------------|------------------------|
| Weight | Lighter (one PCB) | Heavier (4 PCBs + wiring) |
| Wiring | Clean, minimal | Complex, more solder joints |
| Failure Mode | One failed channel can require board replacement | Replace only the failed ESC |
| Price | $30-60 | $60-100 total |
| Build Complexity | Easy | Hard |
| **Verdict** | **Simplest choice for most quads** | Easier individual replacement. Either setup loses controlled flight if a motor or ESC fails |

### Amp Rating Selection

Size the ESC for the motor, battery voltage and propeller together. Check the manufacturer's continuous and burst ratings, peak duration and cooling conditions.

| Rating | Handles | Use Case |
|--------|---------|----------|
| 30 A | Check the exact ESC's ratings | Light builds with current within spec |
| 45 A | Check the exact ESC's ratings | Choose using motor and prop data |
| 50 A | SpeedyBee BLS 50A example: 50 A continuous, 55 A for 5 seconds | Compare with tests for your motor and prop |
| 60 A+ | Check the exact ESC's ratings | Higher-draw combinations with adequate cooling |

The 2555KV XING2 reached 51.3 A in one manufacturer test. Allow headroom for your actual propeller, voltage and cooling.

### Firmware Comparison

| Feature | BLHeli_S | BLHeli_S + Bluejay | BLHeli_32 |
|---------|----------|-------------------|-----------|
| Price range | $25-35 | Same (free flash) | $40-65 |
| RPM telemetry | No | **Yes (bidirectional DShot)** | Yes (native) |
| RPM filtering | No | **Yes** | Yes |
| Configurability | Basic | Good | Maximum |
| Startup tune | No | Yes | Yes |
| Motor direction | Software reverse | **Software reverse** | Software reverse |
| **Recommendation** | Works as shipped | **Flash Bluejay for RPM filtering** | Legacy preloaded ESCs can still work |

**Bluejay firmware:** Free and open source for compatible BLHeli_S ESCs. It adds bidirectional DShot for RPM filtering. BLHeli_32 shut down in May 2024 and stopped issuing licences. Verify the exact firmware variant before buying.

### Recommended ESCs

| ESC | Amps | Firmware | Price | Pros | Cons |
|-----|------|----------|-------|------|------|
| **SpeedyBee BLS 50A** | 50A | BLHeli_S (flash Bluejay) | $30-35 | Cheapest good ESC, flash Bluejay day 1 | Need to flash firmware |
| **SpeedyBee F405 V4 BLS 55A** | 55 A | BLHeli_S (Bluejay-flashable) | $65-80 | Matched 30.5×30.5 mm FC+ESC stack | Discontinued by SpeedyBee |
| ~~**Mamba F50 Pro**~~ | 50A | BL32 | — | Was reliable, good thermals | ⚠️ **No EU stock (Sept 2026)** — AliExpress only |
| **T-Motor F55A Pro II** | 55 A | Legacy BLHeli_32 | $70–80 (multi-vendor estimate) | Base 30.5×30.5 mm variant | Listed out of stock at FlyingMachines |
| **Aikon AK32 Pin 35A** | 35A | BL32 | $50-60 | Ultra-clean power, racing focused | Only 35A |

> **⚠️ Availability note (September 2026):** No EU FPV shop checked stocked the Mamba F50 Pro. The substitute is the base **T-Motor F55A Pro II** (55 A, 30.5×30.5 mm, legacy BLHeli_32 preloaded). FlyingMachines listed it out of stock in September 2026. The base variant was still listed out of stock at **€69.95 incl. VAT** when rechecked. Ask the retailer about backorder. The Ultra is a 20×20 mm variant. Verify the pinout of any mixed-brand FC–ESC harness before powering up. [FlyingMachines listing](https://www.flyingmachines.de/products/t-motor-esc-f55a-proii-4in1-blheli32)
>
> The **SpeedyBee BLS 50A** below is still an excellent ESC and the cheapest route if you are happy to flash Bluejay — but source it carefully. EU specialty shops do not carry it standalone, and an Amazon search for it mostly returns third-party "kompatibel mit Speedybee" clone stacks rather than the genuine part.

### Beginner Pick: SpeedyBee Stack (FC+ESC combo)

- Guaranteed compatibility between FC and ESC
- One purchase decision instead of two
- BLHeli_S J-H-40 out of the box. Confirm the ESC target before flashing Bluejay.
- Check current data for the exact motor, prop and cell count

---

## 5. Battery (LiPo)

The battery is the heaviest single component and most impacts flight time, weight, and performance.

### LiPo Basics

- **Cell count (S):** 1S = 3.7V nominal, 4S = 14.8V, 6S = 22.2V
- **Capacity (mAh):** How much charge it stores. Nominal energy in Wh is Ah × nominal voltage.
- **C rating:** A label discharge-rate multiplier in h⁻¹
- **Example:** 1300 mAh at 100C gives 1.3 Ah × 100 h⁻¹ = 130 A on the label. Verify usable current with pack-specific data.

### 4S vs 6S for 5" Outdoor Quad

| Spec | 4S (14.8V nominal) | 6S (22.2V nominal) |
|------|--------------------|--------------------|
| Current Draw | Higher (compensates for lower voltage) | Lower for same power output |
| Heat Generation | More (I²R losses) | Less |
| Example pack weight (CNHL Black Series) | 163 ± 5 g (1300 mAh) | 211 ± 5 g (1100 mAh) |
| Motor KV Needed | 2400–2700 KV | 1700–2100 KV |
| Cost per Pack | $20-35 | $25-45 |
| Wire Gauge | Thicker (higher current) | Can be thinner |
| Efficiency | Good | **Better** (lower I²R losses) |
| Crash Damage | Less energy = less damage | More voltage = more potential damage |
| **Beginner?** | **Recommended — cheaper, lighter, more forgiving** | Better long-term, steeper learning curve |

### Capacity vs Flight Time (5" quad, ~600-700g AUW)

Flight times are estimates. Measure them on the finished build.

| Battery | Weight | Freestyle Time | Cruise Time | Sweet Spot? |
|---------|--------|---------------|-------------|-------------|
| 1050mAh 6S | ~165g | 3-4 min | 5-7 min | Racing only |
| 1300mAh 4S (CNHL Black Series) | 163 ± 5 g | 3-5 min | 6-8 min | Good beginner 4S |
| **1300mAh 6S** | Varies by pack | 4-5 min | 7-9 min | **Freestyle sweet spot** |
| **1500mAh 4S** | ~210g | 4-6 min | 7-9 min | **Best all-around 4S** |
| 1500mAh 6S | ~225g | 5-6 min | 8-10 min | Good all-around 6S |
| 1800mAh 6S | ~270g | 5.5-6.5 min | 9-11 min | Diminishing returns |
| 2200mAh 6S | ~320g | 5.5-6 min | 9-10 min | Too heavy — kills handling |

**The diminishing returns curve:** Adding 100 g to a 600–700 g quad at fixed rotor area raises ideal induced hover power by about 22–26%. Measure actual power and flight time. A 1300 mAh 4S pack holds 19.24 Wh nominal, equivalent to about 867 mAh on 6S.

### C Rating Reality Check

Use pack-specific discharge data, voltage sag and temperature for your build. A 1300 mAh pack rated at 50C works out to 65 A on the label. Determine burst capability from the pack's own data.

### Recommended Batteries

| Battery | Config | Weight | Price | Pros | Cons |
|---------|--------|--------|-------|------|------|
| **CNHL Black Series 1300mAh 4S** | 4S/100C | 163 ± 5 g | $20-25 | Budget workhorse, good punch | Degrades after ~100 cycles |
| **CNHL Black Series 1100mAh 6S** | 6S/100C | 211 ± 5 g | $25-30 | Cheap 6S entry | Lower capacity |
| **GNB 1500mAh 4S** | 4S/120C | ~210g | $22-28 | Good flight time, decent price | Heavier |
| **CNHL 1500mAh 6S** | 6S/100C | ~240g | $30-38 | Longer flights | Heavy for aggressive flying |
| **Tattu R-Line V4 1300mAh 4S** | 4S/130C | ~175g | $30-35 | Premium cells, better voltage under load | 50% more expensive |
| **Tattu R-Line V4 1050mAh 6S** | 6S/130C | ~180g | $35-40 | Light, punchy, premium | Short flight times |

### Battery Care (Critical for Safety)

- **Storage voltage:** 3.80-3.85V per cell when not flying for >2 days
- **Never discharge below:** 3.5V per cell under load (3.3V absolute minimum)
- **Never charge above:** 4.20V per cell (4.35V for HV packs only)
- **Charge rate:** Balance-charge at the pack maker's specified rate (1C on 1300 mAh is 1.3 A). Use 2C only when explicitly permitted.
- **Never charge unattended** — LiPo fires are real
- **Use a LiPo bag** for charging and transport
- **Dented or swollen pack:** Retire it without recharging. Follow local damaged-battery collection instructions.

### Beginner Pick: CNHL Black Series 1300mAh 4S (buy 4-6 packs)

- Cheap enough to buy a full rotation set
- Good performance for learning
- Take any crash-damaged pack out of service
- Upgrade to Tattu or 6S once you're comfortable

---

## 6. Radio System (Transmitter + Receiver)

The radio link is your control connection to the drone. Range, latency, and reliability are critical.

### Protocol Comparison

| Feature | ExpressLRS (ELRS 4.x) | TBS Crossfire | FrSky ACCESS |
|---------|-------------------|---------------|--------------|
| Frequency | 2.4GHz or 900MHz | 900MHz | 2.4GHz |
| 2.4 GHz link reach | Setup and conditions dependent | — | Setup and conditions dependent |
| EU radio rules | 2.4 GHz: up to 100 mW e.i.r.p. under applicable equipment rules. EU868: check sub-band and access rules | EU868: check sub-band and access rules | 2.4 GHz: up to 100 mW e.i.r.p. under applicable equipment rules |
| Sub-GHz link reach | Depends on equipment, region and conditions | Depends on equipment, region and conditions | — |
| Packet interval | 1 ms in K1000 with compatible hardware | Varies by mode | Varies by mode |
| Refresh Rate | Up to **1000 Hz (K1000, LR1121 hardware)** | 150Hz | 50-100Hz |
| Open Source | **Yes** | No (proprietary) | No |
| TX Module Price | $25-40 (or built into radio) | $150-200 | Built into radio |
| RX Price | $10-20 | $50-70 | $20-40 |
| Community | Massive, rapidly growing | Established, loyal | Declining |
| Telemetry | Yes (CRSF protocol) | Yes (CRSF) | Yes |
| **2026 Verdict** | **Clear winner — use this** | Still excellent, expensive | Avoid for new builds |

### Why ExpressLRS Wins in 2026

1. **High packet rates** — K1000 requires LR1121 hardware and sends at 1 ms intervals. End-to-end latency depends on the full setup.
2. **Rate and sensitivity trade-off** — at 2.4 GHz, ELRS lists −115 dBm at 50 Hz and −104 dBm at F1000 (11 dB, about 3.55× theoretical free-space distance at equal power). Use compliant equipment and regional settings for Denmark.
3. **Cheapest** — $12 receivers vs $50-70 for Crossfire
4. **Open source** — community-driven updates, no vendor lock-in
5. **Built into modern radios** — no external module needed
6. **ELRS 4.x features** — automatic antenna diversity, adaptive power, direct GPS input on RX; **4.1** adds smarter dynamic power, far fewer false "telemetry lost" callouts, bind phrases settable from the handset Lua script (no WiFi), and handset clock sync from the FC or a serial GPS
7. **Massive community** — any problem has a solution online

**Note:** **ELRS 4.1.0 (17 July 2026)** is current stable and compatible with hardware already on 4.x. **4.0.0** shipped 6 February 2026. Match TX and RX major versions and RF modes. Check exact targets before an upgrade, especially integrated SPI receivers whose protocol is built into the FC firmware.

**On the horizon:** LR2021 support is in development and absent from stable 4.1.0.

### Radio Transmitters (TX)

| Radio | Style | ELRS Built-in | Gimbals | Price | Pros | Cons |
|-------|-------|---------------|---------|-------|------|------|
| **BetaFPV LiteRadio 3 Pro** | Gamepad | Yes | Hall sensor | $89.99 (manufacturer list) | Compact entry radio | Small for larger hands |
| **RadioMaster Pocket** | Compact | ELRS version | Hall sensor | $60-80 | Great value, portable, good gimbals | Two 18650 cells sold separately |
| **RadioMaster Zorro** | Gamepad | Yes | Hall sensor | $90-110 | Ergonomic, hall gimbals, EdgeTX | Mid-price |
| **RadioMaster TX16S MK3** | Full-size | ELRS version (Gemini Xrossband) | Hall sensor (AG optional) | $199.99 (manufacturer list) | H7 CPU, 5" screen | Transmitter battery sold separately |
| **RadioMaster TX16S MKII** | Full-size | ELRS version | Hall sensor (AG optional) | $219.99 (manufacturer list) | Previous generation | Superseded by MK3 |
| **RadioMaster MT12** | Pistol grip | Yes | — | $70-90 | Unique form factor | Unusual ergonomics |

### Receivers (RX)

| Receiver | Frequency | Price | Pros | Cons |
|----------|-----------|-------|------|------|
| **HappyModel EP1** | 2.4GHz | $12-16 | Cheap ELRS RX, external dipole antenna | Tiny, basic build quality |
| **HappyModel EP2** | 2.4GHz | $10-15 | Cheapest, ultra-light (0.44g) | **Onboard antenna only — short range** |
| **BetaFPV SuperD** | 2.4GHz | $12-18 | Diversity antenna, reliable | Slightly bigger |
| **RadioMaster RP1 V2** | 2.4GHz | $15-18 | External dipole antenna, clean mount | Single antenna |
| **RadioMaster RP3 V2** | 2.4GHz | $18-22 | True antenna diversity, T-antenna | Slightly more expensive |
| **HappyModel ES900RX** | 900MHz | $18-25 | Long range (900MHz) | Larger, needs 900MHz TX |
| **BetaFPV Nano 900** | 900MHz | $20-28 | Small 900MHz | Need 900MHz TX module |

### Beginner Pick: RadioMaster Pocket ELRS + RadioMaster RP3 V2

- Radio: $70 (shopping-list estimate) with Hall gimbals and EdgeTX. Add two compatible 18650 cells.
- Receiver: $20 — true antenna diversity with two external T-antennas
- **Total: $90** for radio and receiver on the shopping-list estimate, plus the 18650 cells. This Pocket/RP3 V2 pair does not support K1000.
- The TX16S MK3 adds a larger screen and Gemini Xrossband, which needs a compatible GemX receiver for simultaneous 2.4 GHz and sub-GHz operation.
- For a 5" build, prefer a receiver with external antennas for flexible placement.

---

## 7. FPV Video System

The video system is what you see through while flying. This is the biggest cost decision in the build.

### System Comparison

| Feature | Analog | **DJI O4** | DJI O3 (prev gen) | HDZero | Walksnail Avatar |
|---------|--------|-----------|-------------------|--------|-----------------|
| Latency | **~10ms (best)** | 25-38ms | 28-40ms | **~15ms** | 22-35ms |
| Resolution | 480-720p (noisy) | 1080p/100fps | 1080p/100fps | 720p/90fps | 1080p/60fps |
| Range (hardware) | Setup dependent | 10 km FCC (O4 and O4 Wide), 15 km FCC (O4 Pro) | 10 km FCC | Setup dependent | Setup dependent |
| **Range (EU, CE mode)** | Setup dependent | 6 km (O4 and O4 Wide), 8 km (O4 Pro) | 2 km | No figure cited | No figure cited |
| VTX Weight | 3-8g | 8.2 g (O4, excl. antenna and lens mount), 13.3 g (Wide, excl. antenna), 32 g (Pro, plus two 2.1 g antennas) | ~36g | ~25g | ~30g |
| VTX Price | $15-30 | $100-130 | $80-100 (discounted) | $80-100 | $70-90 |
| Goggle Price | $50-150 | $250-350 (Goggles 2/3) | $230-300 (Goggles 2) | $350-530 | $280-400 |
| **Total System** | **$65-180 before camera** | **$350-480** | **$310-400** | **$430-630** | **$350-490** |
| Onboard Recording | No (external DVR) | **4K onboard** | 4K onboard | No (external DVR) | 1080p onboard |
| Ecosystem | Open (any brand) | Closed (DJI only) | Closed (DJI only) | Open (multiple VRX) | Semi-open |

DJI quotes O4-series link distances with Goggles 3 or N3 in unobstructed, interference-free tests. Apply the Open-category unaided visual line-of-sight limit when flying.

### Decision Matrix

| If you want... | Choose | Why |
|----------------|--------|-----|
| Cheapest entry to learn | **Analog** | $65–180 before camera at the prices above |
| Best image + recording | **DJI O4** | 4K onboard recording, best range, current gen |
| Good digital on a budget | **DJI O3 (discounted)** | Previous gen, still excellent, cheaper now |
| Lowest latency digital | **HDZero** | 15ms, closest to analog feel |
| Best value digital | **Walksnail** | Cheaper than DJI, good image |
| Widest VTX choice | **Walksnail** | 1S Lite (7g) through full Pro kit (35g, dual antenna) — fits any airframe |
| Published CE link reach | **DJI O4 series** | 6 km O4/Wide, 8 km Pro in DJI tests |
| Open ecosystem | **HDZero** | No vendor lock-in |

### Analog Components

| Component | Recommended | Price | Notes |
|-----------|-------------|-------|-------|
| VTX | TBS Unify Pro32 Nano 5G8 V1.1 | $35-38 | SmartAudio, 15×13 mm, u.FL. Use the FC's regulated 5 V or 9 V pad within the **5–13 V** input range. Never use raw 4S/6S. |
| VTX (budget) | SpeedyBee TX800 | $18-22 | 800 mW rated, **3.7–5 V regulated input**, MMCX. Includes an MMCX antenna and MMCX-to-SMA pigtail for an SMA replacement such as the TBS Triumph RHCP. Never use raw 4S. |
| ~~VTX~~ | ~~Rush Tank Ultimate Plus (800 mW)~~ | — | ⚠️ **No EU stock (Sept 2026)** — AliExpress only |
| Camera | Foxeer Razer Mini | $18-22 | Good low-light, sharp image |
| Camera (upgrade) | Caddx Ratel 2 | $25-35 | Excellent dynamic range |
| Goggles (box) | Eachine EV800D | $60-80 | Diversity receiver, DVR built-in |
| Goggles (compact) | Skyzone Cobra X V2 | $160-200 | 1280×720 LCD, compact. Match firmware to the exact hardware revision. |

> **⚠️ For licence-exempt 5.8 GHz video, this guide uses 25 mW e.i.r.p. in 5725–5875 MHz.** Verify equipment conformity, radiated power and occupied bandwidth. A 25 mW menu setting with 2 dBi net antenna gain is about 40 mW e.i.r.p. R4–R6, A2–A7, B2–B7 and F1–F6 are a conservative shortlist. See [REGULATIONS.md](./REGULATIONS.md).

### Digital Systems

| System | VTX + Camera | Goggles | Total | Notes |
|--------|-------------|---------|-------|-------|
| **DJI O4 Air Unit** | $100-130 | $250-350 (Goggles 2/3) | $350-480 | O4 and O4 Wide: regulated **3.7–13.2 V** with adequate current capacity. Raw 4S (16.8 V full) and 6S (25.2 V full) exceed spec. O4 Pro: **7.4–26.4 V**. |
| **DJI O3 Air Unit** | $80-100 | $230-300 (Goggles 2) | $310-400 | Previous gen, discounted, still excellent |
| **HDZero Freestyle** | $80-100 | $350-530 (Goggles) | $430-630 | Best latency, most expensive |
| **Walksnail Avatar HD** | $70-90 | $280-400 (Goggles X) | $350-490 | Good balance of price/quality |
| **Walksnail Avatar HD Pro** | $90-120 | $280-400 (Goggles X) | $370-520 | 1080p/720p onboard recording. Moonlight is the 4K60 kit. |

### The Field Widened in 2026

The three-way DJI / HDZero / Walksnail split is now a five-way one. Two additions worth knowing about before you commit:

- **Walksnail Avatar HD Pro** — 1080p/720p onboard recording. Choose the Moonlight kit for 4K60 recording.
- **OpenIPC and Ascent** — both now appear routinely in 2026 system comparisons alongside the big three. OpenIPC in particular is the open-source option for people who dislike every vendor's lock-in.

**Caveat:** the OpenIPC and Ascent entries here come from 2026 buyer-guide roundups, not from hands-on testing or primary vendor documentation. Treat them as "worth researching", not as a recommendation.

**DJI O4** remains current-generation, with O4, O4 Wide and O4 Pro variants.

### Beginner Strategy

**Option A — Budget start:** Buy analog ($65–180 plus camera), learn to fly, and upgrade to digital later.

**Option B — Invest once:** Buy DJI Goggles 2 + O4 Air Unit ($350–480) and check goggles compatibility before later upgrades.

**Option C — Value digital:** Buy DJI O3 (now discounted as previous gen) + Goggles 2 ($310-400). Nearly as good as O4 for less money.

---

## 8. Propellers

Props are the cheapest, most frequently replaced component. They directly control thrust, efficiency, and noise.

### Blade Count

| Blades | Thrust | Efficiency | Noise | Responsiveness | Best For |
|--------|--------|-----------|-------|----------------|----------|
| **Bi-blade (2)** | Lower | **Best** | Quietest | Moderate | Long range, efficiency |
| **Tri-blade (3)** | **Good** | Good | Moderate | **Best** | **Freestyle (90% of pilots)** |
| **Quad-blade (4)** | Maximum | Poor | Loud | Very high | Cinematic, heavy rigs |

### Pitch Explained

Pitch = how far forward the prop moves in one revolution (in inches). Higher pitch = more aggressive.

| Pitch | Character | Example Prop | Use Case |
|-------|-----------|-------------|----------|
| 3.0-3.8" | Mild, smooth, efficient | 5030, 5035 | Long range, cruising |
| **4.0-4.5"** | Balanced, responsive | **5040, 5043** | **All-around** |
| 4.5-5.1" | Aggressive, fast, current-hungry | 5045, 5051 | Racing, punch-outs |

### Reading Prop Names

There are two common naming conventions:

**Convention 1 — Combined number (e.g., "51466"):**
- **5** = 5 inch diameter
- **14** = design series identifier
- **66** = variant/revision number
- The pitch is NOT directly encoded — check the spec sheet

**Convention 2 — Explicit notation (e.g., "5x4.3x3"):**
- **5** = diameter in inches
- **4.3** = pitch in inches
- **3** = number of blades
- This is the clearest notation — always check this when comparing

**Example:** Gemfan Hurricane MCK 51466 V2 is a three-blade prop. Gemfan specifies a 131.8 mm prop disk and 3.6" pitch. FPV24 now also lists 3.6" pitch and one quad set (two CW and two CCW) for its V2 SKU. Check pack quantity before ordering. [Gemfan specifications](https://www.gemfanhobby.com/hurricane-51466-v2-pc-3-blade.html) (site did not respond when checked Dec 2026) · [FPV24 listing](https://www.fpv24.com/en/gemfan/gemfan-hurricane-mck-51466-3-3-blade-propeller-51-inch-pink)

### Material

| Material | Stiffness | Durability | Efficiency | Price |
|----------|-----------|-----------|-----------|-------|
| Polycarbonate (PC) | Flexible | **Best** (bends, doesn't break) | Lower | Cheapest |
| **PC + Glass Fiber** | Good | Good | **Good** | Standard |
| PC + Carbon Fiber | High | Moderate (shatters) | Best | Expensive |

### Recommended Props

| Prop | Blades | Pitch | Price (10 sets) | Pros | Cons |
|------|--------|-------|-----------------|------|------|
| **Gemfan 51466 V2** | 3 | 3.6" | $22-25 | Gold standard freestyle, great grip | Slightly power-hungry |
| **HQProp 5x4.3x3 V2S** | 3 | 4.3" | $20-25 | Smooth, efficient, great all-around | Less aggressive |
| **Ethix S5 (5x4x3)** | 3 | 4.0" | $25-30 | Smooth, great for freestyle | Premium price |
| **Gemfan Hurricane 5136** | 3 | 3.6" | $18-22 | Light, efficient, smooth | Less punch |
| ~~**DAL Cyclone T5040C**~~ | 3 | 4.0" | — | Was the budget pick | ⚠️ **No EU stock (Sept 2026)** — AliExpress only |
| **Gemfan 5125** | 2 | 2.5" | $15-20 | Long range, maximum efficiency | Low thrust |
| **HQProp 5x4.5** | 2 | 4.5" | $18-22 | Racing bi-blade, fast | Inefficient |

> **⚠️ Availability note (September 2026):** the DAL Cyclone T5040C is no longer stocked by any EU FPV shop checked (Rotorama, FlyingMachines, CopterFarm, FPV24) — it remains available on AliExpress. **Gemfan 51466 V2 is the substitute** used throughout this guide: verified in stock at FPV24 (sold as *Gemfan Hurricane MCK 51466-3*) and on Amazon.de shipping to Denmark.

### Beginner Pick: Gemfan 51466 V2

- Buy 20+ sets (you'll go through them)
- Great all-around performance
- Check each seller’s price and pack quantity

### Prop Direction (Critical!)

- Motors spin in alternating directions (CW and CCW)
- Props must match their motor direction
- Incorrect prop direction = instant flip on takeoff
- Mark your CW and CCW motors before mounting props

---

## Remote ID Module (Denmark 2027 Requirement)

**Plan for this now for the camera-equipped 5" builds (500–700 g).**

Until 31 Dec 2026 the old order applies. From 1 Jan 2027, [Danish Order 1025 of 20 Nov 2026, § 4](https://www.retsinformation.dk/eli/lta/2026/1025) (published 23 Nov 2026) requires active direct Remote ID nationwide for drones with one or more sensors and take-off mass of at least 250 g. §§ 4(2)–(3) exempt qualifying operations at approved model-flying sites, meets or competitions, and in approved test and practice areas. Under § 5, sensor-equipped drones under 250 g that are otherwise exempt need active direct Remote ID and a zone permit to fly in flight-safety-critical or security-critical drone zones, unless flown at an approved model-flying site.

| Module | Weight | Price | Notes |
|--------|--------|-------|-------|
| **Dronetag BS** | ~1 g bare board, excluding antennas | €89 | 3.3–17 V input, Bluetooth direct Remote ID, [Part 6 declaration](https://help.dronetag.com/pdf/Dronetag_BS_DoC.pdf) |
| **Dronetag Mini** | 32 g | €299 | Internal battery, network and direct Remote ID |

**Integration:**
- Verify the input and current requirements against the regulated rail
- Mount the unit and antennas as specified, then weigh the complete aircraft
- Configure the operator number and verify broadcasting before flight
- Check any alternative's declaration of conformity with Part 6 of the Annex to Delegated Regulation (EU) 2019/945. A bare ESP32 or firmware broadcast is not an established compliance route.

See [REGULATIONS.md](./REGULATIONS.md) and [droneregler.dk](https://www.droneregler.dk) for operating rules.

---

## Component Interaction Summary

| Component | Affects |
|-----------|---------|
| Frame weight | Flight time, handling, crash resistance |
| Motor KV | Speed, efficiency, battery compatibility |
| Battery voltage (S) | Motor KV choice, weight, efficiency |
| Battery capacity (mAh) | Flight time, weight, handling |
| ESC amps | Motor compatibility, reliability headroom |
| Prop pitch | Thrust, current draw, noise, response |
| Prop blades | Thrust vs efficiency trade-off |
| Radio system | Control-link reach. Legal flight distance still depends on unaided VLOS. |
| VTX power | Video range (usually the limiting factor) |
