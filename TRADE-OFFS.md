# Trade-Offs — Distance vs Speed vs Flight Time

The fundamental physics of quadcopter design means you cannot maximize distance, speed, AND flight time simultaneously. This document explains the relationships and helps you choose.

---

## The Iron Triangle

```
            SPEED
           /     \
          /       \
         /   YOU   \
        /   PICK    \
       /    TWO      \
      /               \
   RANGE ──────── FLIGHT TIME
```

- **Optimize for speed** → high KV, small battery, light frame → kills range and time
- **Optimize for range** → an efficient cruise setup, enough usable energy for the return, and reliable links within local limits
- **Optimize for flight time** → low KV, medium battery, light frame → moderate speed, moderate range
- **You cannot max all three.** Every component choice is a trade-off.

---

## How Each Component Affects the Triangle

### Motor KV

| KV Rating | Speed | Efficiency | Flight Time | Range |
|-----------|-------|-----------|-------------|-------|
| 1700-1800 (6S) | Cruise-oriented | Depends on the prop and load | Measure on the build | Measure battery and links separately |
| 1900-2100 (6S) | Freestyle-oriented | Depends on the prop and load | Measure on the build | Measure battery and links separately |
| 2400-2550 (4S) | Freestyle-oriented | Depends on the prop and load | Measure on the build | Measure battery and links separately |
| 2700+ (4S) | Race-oriented | Depends on the prop and load | Measure on the build | Measure battery and links separately |

**The physics:** KV is approximately no-load RPM per volt. Actual RPM, current and cruise efficiency depend on voltage, the motor, prop load, airframe and flight conditions.

**Quantified:** At equal voltage, going from 2700 KV to 1900 KV reduces nominal no-load RPM by 29.6%. At nominal pack voltage, 1900 KV on 6S gives 5.6% more no-load RPM than 2700 KV on 4S. Measure speed and endurance separately.

### Battery Size (Capacity)

| Battery (6S) | Example Weight | Illustrative Flight Time | Agility | Battery-Limited Range |
|--------------|--------|-------------|---------|-------|
| 1050mAh | 165g | 3-4 min | Best | Short |
| 1300mAh | 195g | 4-5 min | Great | Medium |
| **1500mAh** | 225g | **5-6 min** | Good | **Good** |
| 1800mAh | 270g | 5.5-6.5 min | Moderate | Longer |
| 2200mAh | 320g | 5.5-6 min | Poor | Diminishing |

**The diminishing returns curve:**
```
Flight time
    |        ___________
    |       /
    |      /    ← Diminishing returns start here (~1500mAh for 5")
    |     /
    |    /
    |   /
    |  /
    | /
    |/__________________ Battery capacity (mAh)
```

**Hover power:** At fixed rotor disk area, ideal induced power scales with weight to the 3/2 power. Going from 650 g to 750 g increases that part of hover power by about **24%**. Measure total power on the actual build.

**Sweet spots:**
- 5" freestyle: 1300-1500mAh (4S or 6S)
- 5" long range: 1500-1800mAh (6S)
- 7" long range: 1800-2500mAh (6S)

### Propeller Choice

| Prop Type | Speed | Efficiency | Thrust | Noise |
|-----------|-------|-----------|--------|-------|
| Bi-blade, low pitch (5030) | Low | **Best** | Low | Quiet |
| Bi-blade, high pitch (5045) | High | Good | Medium | Moderate |
| **Tri-blade, medium pitch (5043)** | **Good** | **Good** | **Good** | Moderate |
| Tri-blade, high pitch (5051) | High | Poor | High | Loud |
| Quad-blade (5040x4) | Moderate | Worst | Maximum | Loudest |

**For maximum range:** Bi-blade, low pitch (5030 or 5035) — moves most air per watt
**For maximum speed:** Tri-blade, high pitch (5051) — maximum acceleration and top speed
**For best balance:** Tri-blade, medium pitch (5040-5045) — the default choice

### Frame Weight

| Frame Weight Change | Speed Impact | Flight Time Impact | Battery-Limited Range Impact |
|--------------------|--------------|--------------------|--------------|
| Save 30g | Depends on the build | May improve | May improve |
| Save 50g | Depends on the build | May improve | May improve |

**Reality check:** Compare frame weight with the rest of the ready-to-fly build.
- Example budget frame: ~110g → AUW 650g
- Example lighter frame: ~75g → AUW 615g
- Difference: 35 g. Measure current and flight time on the same pack and prop setup.

Compare replacement-arm cost and durability as well as mass.

### Radio System (Maximum Control Range)

| System | Link Reach / Danish Equipment Conditions | Latency | Cost |
|--------|---------------------|---------|------|
| FrSky ACCESS (2.4GHz) | Configuration- and site-dependent | 9-18ms | Built into radio |
| ELRS 2.4 GHz (250 mW) | Rated setting exceeds the EU 100 mW e.i.r.p. limit with unity antenna gain | Mode-dependent | $12 RX |
| ELRS 2.4 GHz (1 W) | Rated setting exceeds the EU 100 mW e.i.r.p. limit with unity antenna gain | Mode-dependent | $30-50 TX module |
| **ELRS FCC915 (1 W)** | Outside Danish licence-free FPV conditions | Mode-dependent | $20-30 RX |
| TBS Crossfire (868/915 MHz) | Use the applicable EU variant and verify the sub-band and access conditions | Mode-dependent | $180 TX + $30 RX |

**Check both links.** [ExpressLRS distance records](https://www.expresslrs.org/info/long-range/) are packet-rate-specific and give no Danish/EU range guarantee. Match the transmitter and receiver domains and verify the exact equipment’s Danish power and channel-access conditions.

### Video System (Maximum Video Range)

| System | Video Link Reach | Danish/EU Equipment Conditions | Notes |
|--------|-------------------|-----------|-------|
| **Analog 5.8 GHz at compliant power** | Setup-dependent | Use **25 mW e.i.r.p.** as the conservative EU ceiling in **5725–5875 MHz** | Check occupied emissions, antenna gain, feed losses and equipment conditions. See the conservative channel shortlist in [REGULATIONS.md](./REGULATIONS.md). |
| Analog 200mW | 500 m–1.5 km illustrative at rated output | Rated output exceeds the guide’s licence-free ceiling with unity antenna gain | Check the compliant configuration before use |
| Analog 800mW | 1–3 km illustrative at rated output | Rated output exceeds the guide’s licence-free ceiling with unity antenna gain | Check the compliant configuration before use |
| **Analog 1.6W** | **2–5 km illustrative at rated output** | Rated output is outside Danish licence-free FPV conditions | Nominal conducted power is 64× 25 mW, before antenna gain and losses |
| [DJI O4 / O4 Wide / O4 Pro](https://www.dji.com/o4-air-unit/specs) | O4 and Wide 10 km FCC / 6 km CE. Pro 15 km FCC / 8 km CE. | Use the CE configuration | DJI range tests used Goggles 3/N3 in unobstructed, interference-free conditions. |
| HDZero | 3–5 km illustrative link estimate | CE configuration. No verified CE reach. | Lower power digital |
| Walksnail | 5–8 km illustrative link estimate | CE configuration. No verified CE reach. | Mid-range digital |

**Check radiated power.** A menu setting of 25 mW conducted plus 2 dBi net antenna gain gives about 40 mW e.i.r.p. DJI lists 5.1 and 5.8 GHz separately and does not identify a band for its CE range result.

**Check link reach and endurance separately.** Video reception, RC reliability and the energy needed to return all constrain usable distance.

**Stay within actual unaided VLOS in Open.** Danish guidance uses the smaller of the size and visibility estimates. A measured 0.35 m diagonal prop-tip span gives 134.45 m before visibility can reduce it. Open-category goggle FPV requires an observer alongside the pilot. See [DISTANCE-RANGE.md](./DISTANCE-RANGE.md) for calculation and Danish operating rules.

---

## Build Profiles

### Profile 1: Maximum Speed (Racing)

| Component | Choice | Why |
|-----------|--------|-----|
| Motors | 2207 2700KV (4S) | Highest RPM, lightest |
| Battery | 1050-1300mAh 4S | Minimum weight |
| Props | Tri-blade 5045-5051 | Maximum thrust |
| Frame | <100g, 4mm arms | Minimum weight |
| VTX | Analog (lightest) | Weight savings |

**Result:** 160+ km/h capable, 2-3 min flights, very agile

### Profile 2: Freestyle (Balanced — Most Common)

| Component | Choice | Why |
|-----------|--------|-----|
| Motors | 2306 2400KV (4S) or 1900KV (6S) | Balance of power and efficiency |
| Battery | 1300-1500mAh | Good flight time without sluggishness |
| Props | Tri-blade 5040-5046 | Good grip, responsive |
| Frame | 100-120g, 5mm arms | Durable enough for crashes |
| VTX | Digital in CE mode or analog in a compliant configuration | Match link and latency to the site |

**Result:** 120-140 km/h capable, 4-6 min flights, responsive and durable

### Profile 3: Long Range / Cruising

| Component | Choice | Why |
|-----------|--------|-----|
| Motors | 2306 1700-1800KV (6S) | Maximum efficiency |
| Battery | 1500-2000mAh 6S | Extended flight time |
| Props | Bi-blade 5030-5035 | Most efficient |
| Frame | Lightweight, GPS mount | Every gram counts |
| Radio | EU-compliant ELRS 2.4 GHz or verified EU868 equipment | Match transmitter and receiver domains |
| VTX | DJI O4 in CE mode (6 km test reach) or analog in a compliant configuration | Check the video link independently of battery endurance |
| Firmware | INAV | Configurable GPS return-to-home with valid home and navigation |

**Result:** Using 80–100 km/h and 8–15 min as example inputs, the still-air battery radius is **4.3–10.0 km one way** ((8 ÷ 60 × 80) ÷ 2.5 to (15 ÷ 60 × 100) ÷ 2.5). Link reach and Open-category VLOS impose separate limits.

### Profile 4: Cinematic / Camera Drone

| Component | Choice | Why |
|-----------|--------|-----|
| Motors | 2306 1900KV (6S) | Smooth, enough power for payload |
| Battery | 1500-1800mAh 6S | Compensate for extra weight |
| Props | Tri or quad-blade, low pitch | Smooth, stable |
| Frame | Deadcat (props out of camera view) | Clean footage |
| VTX | DJI O4 (4K recording) | Onboard 4K. Base O4 and Wide need a regulated 3.7–13.2 V supply. Fully charged 4S and 6S exceed that range. |
| Camera | GoPro or naked GoPro (additional) | Better footage than DJI O4 camera |

**Result:** Smooth, stable filming with an illustrative 4–6 min of flight time. Check battery endurance and usable video reach with the actual payload.

---

## Decision Flowchart

```
What do you primarily want to do?
│
├── Race competitively
│   └── 4S, 2700KV, 1050mAh, tri-blade 5051, analog, light frame
│
├── Freestyle (flips, rolls, proximity flying)
│   └── 4S/6S, 2400/1900KV, 1300mAh, tri-blade 5043, digital or analog
│
├── Long range exploration
│   └── 6S, 1700KV, 1500-2000mAh, bi-blade, region-compliant ELRS, GPS + INAV
│
├── Cinematic filming
│   └── 6S, 1900KV, 1500mAh, tri/quad-blade low pitch, DJI O3, GoPro
│
└── I don't know yet (beginner)
    └── 4S, 2400KV, 1300mAh, tri-blade 5043, analog → upgrade later
```

---

## Quantified Trade-Off Table

| Change | Speed Impact | Flight Time Impact | Range Impact | Cost Impact |
|--------|-------------|-------------------|--------------|-------------|
| 4S → 6S | Depends on the motor and prop | Depends on usable Wh and power draw | Depends on endurance and links | +$10-15/pack |
| 2700KV → 1900KV | 29.6% lower no-load RPM at equal voltage | Measure on the build | Measure on the build | Same |
| 1300mAh → 1800mAh | -5% (weight) | +20-30% | +20-30% | +$8-12/pack |
| Tri-blade → Bi-blade | -10% acceleration | +15-20% | +15-20% | Same |
| Analog → DJI O4 | Depends on installed mass | Depends on mass and power draw | Video reach depends on both setups and conditions | +$350-450 |
| High-pitch → Low-pitch | -15% top speed | +10-15% | +10-15% | Same |
| Add GPS + INAV | Depends on installed mass | Depends on mass and power draw | Configured RTH adds zero battery, link or legal range | +$12-20 |
| ELRS 2.4 GHz → EU868 | Little direct effect | Depends on hardware | Control-link reach depends on rate, antennas and local RF conditions | +$15-25 |

---

## Summary: What Matters Most

**Factors affecting flight time:**
1. Motor and prop efficiency at cruise
2. Usable battery energy and added pack mass
3. Prop pitch and blade count
4. Series cell count, motor pairing and current draw. At equal input power and nominal per-cell voltage, 6S draws two-thirds the current of 4S. The cell count does not specify battery chemistry.
5. Frame and payload weight
6. VTX system weight and power draw

**Factors affecting usable range:**
1. Actual VLOS and the applicable operating conditions
2. Video and RC link reach in compliant settings
3. Usable battery energy for the route and reserve
4. Motor efficiency at cruise
5. Prop efficiency at the intended speed

**Ranked by impact on speed:**
1. Motor KV and pack voltage (no-load RPM), plus motor response under load
2. Prop pitch (direct thrust angle)
3. AUW / power-to-weight ratio
4. Frame aerodynamics (minimal at hobby speeds)
