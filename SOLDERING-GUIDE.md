# Soldering Guide for Drone Builds

Everything you need to know about soldering your own FPV drone — tools, materials, techniques, and joint-specific tips.

---

## Essential Soldering Kit

### Soldering Iron

| Iron | Type | Wattage | Heat-up | Price | Pros | Cons |
|------|------|---------|---------|-------|------|------|
| **Pinecil V2** | Portable | Up to 88 W at 24 V | Depends on supply | $26 + $25 PD adapter | USB-C powered, portable, open firmware, field repairs | 65 W USB-C PD recommended. Lower-power compatible supplies also work. [PINE64 specifications](https://wiki.pine64.org/wiki/Pinecil) |
| **FNIRSI HS-02** | Portable | Up to 100 W | 8 seconds | $35-45 | Good alternative to Pinecil, built-in display. [FNIRSI specifications](https://www.fnirsi.com/products/hs-02) | Newer brand |
| **TS100/TS101** | Portable | 65W | 10 seconds | $50-70 | Well-established, huge tip library, barrel jack | No USB-C native (TS100), pricier |
| **Hakko FX-888DX** | Station | 65 W handpiece | — | Check retailer | Stable temperature control and a wide tip selection. Replaced the FX-888D in March 2024. [Hakko discontinuation notice](https://www.hakko.com/english/products/hakko_fx888d.html) | Bench use |

**Recommendation:** [Pinecil V2](https://eleshop.eu/pinecil-smart-mini-portable-soldering-iron.html) — good value and portable for field repairs.

**Recommended tip upgrade:** [Pinecil Short Tip Set (fine)](https://eleshop.eu/pinecil-short-soldering-tip-set-fine.html) — includes ST-BC2 (2.1mm bevel for FC pads), ST-C1 (1mm conical for detail), ST-ILS (ultra-fine), and ST-KU (knife for drag soldering). The V2 comes with a short tip, so choose the set for its tip shapes.

### Soldering Iron Tips

| Tip Type | When to Use | Drone Application |
|----------|-------------|-------------------|
| **Chisel (D24, 2-3mm)** | General purpose, most drone pads | ESC pads, motor wires, battery XT60 |
| **Conical/Fine** | Tiny pads, precision work | VTX pads, receiver pads, signal wires |
| **Knife/Hoof** | Drag soldering | Not common in drone builds |

**Buy at minimum:** One 2mm chisel tip (primary) and one fine conical tip (for receiver/VTX work).

### Solder Wire

| Type | Melting Point | Behavior | Recommendation |
|------|-------------|----------|----------------|
| **63/37 Leaded (Eutectic)** | 183°C (single point) | Sets sharply at one temperature | Easy to work with where available |
| **60/40 Leaded** | 183-190°C (range) | Brief pasty stage while cooling | Hold the joint still until solid |
| **Lead-free (SAC305)** | 217–220°C | Higher melting temperature and joints can cool to a matte finish | Electronics-grade flux-core wire is a good beginner option |

**Wire gauge:**
- **0.8mm (0.031")** — Standard for most drone pads (ESC, motor, battery)
- **0.5mm (0.020")** — Fine work (VTX pads, receiver, camera)
- **1.0mm (0.040")** — Large joints only (XT60 connector cups)

**Brand recommendations** include MG Chemicals 4900 (lead-free SAC305, no-clean flux core). MG's 4880–4888 series is Sn63/Pb37 with rosin-activated flux, includes 0.81 mm sizes and is listed by MG as unavailable in the EU/UK. [MG 4900](https://mgchemicals.com/products/soldering-supplies/solder-wire/lead-free-solder/), [MG 4880–4888](https://mgchemicals.com/products/soldering-supplies/solder-wire/63-37-solder/)

### Flux

| Type | When to Use | Recommended Product |
|------|-------------|---------------------|
| **Rosin paste (no-clean)** | Pre-tinning pads, reflowing old joints | Amtech NC-559-V2 ($8-12) |
| **Flux pen** | Quick touch-up, convenient | Kester 951 or MG Chemicals 835 ($8-10) |
| **Rosin core (in solder)** | Built into the solder wire | Already there if you buy rosin-core |

**Key insight:** Flux is the single biggest difference between frustrating soldering and easy soldering. Use it liberally.

### Essential Accessories

| Item | Purpose | Price | Notes |
|------|---------|-------|-------|
| **Solder wick (2.5mm)** | Remove excess solder, fix bridges | $4-6 | Chemtronics brand recommended |
| **Brass wool tip cleaner** | Clean tip without cooling it | $5-8 | Better than wet sponge |
| **Helping hands / PCB holder** | Hold boards and wires steady | $15-30 | Get one with heavy base or magnetic |
| **Silicone soldering mat** | Protect desk, heat-resistant, organize parts | $10-15 | Get one with compartments |
| **Kapton tape** | Mask adjacent pads, insulate | $5 | Essential for tight PCB work |
| **Isopropyl alcohol 99%** | Clean flux residue after soldering | $5 | Use with brush or cotton swab |
| **Wire strippers (30-20 AWG)** | Strip silicone motor/signal wires | $8-15 | Adjustable type recommended |
| **Flush cutters** | Trim wire ends, cut zip ties | $5-10 | Get a pair just for electronics |
| **Multimeter** | Verify connections, check shorts | $15-30 | Essential for debugging |
| **Smoke stopper** | Limit fault current on first power-up | $10-15 (or DIY with bulb) | Verify polarity and supply voltage separately |

### Total Soldering Kit Cost

| Tier | Contents | Total |
|------|----------|-------|
| **Minimum** | Pinecil + PD adapter + solder + flux + wick + brass cleaner | $68–77 plus solder ($43–52 plus solder with a suitable supply already on hand) |
| **Comfortable** | Above + helping hands + mat + kapton + IPA + strippers | $111–147 plus solder ($86–122 plus solder with a suitable supply already on hand) |
| **Full setup** | Above + multimeter + smoke stopper + extra tips | $136–192 plus solder and extra tips ($111–167 plus solder and extra tips with a suitable supply already on hand) |

---

## Soldering Temperature Guide

| Joint Type | Starting Tip Temperature | Stop Heating When | Notes |
|------------|-------------|-----------|-------|
| Pre-tinning wire tips | 350°C | Solder wets the exposed strands | Tin all wires before assembly |
| Pre-tinning PCB pads | 360°C | Solder spreads across the pad | Add a small dome of solder to each pad |
| Motor wires to ESC | 370°C | Solder wets the wire and pad | Use a chisel tip with good contact |
| Signal wires (RX, VTX) | 340-350°C | Solder wets the wire and pad | Small pads are easily damaged |
| XT60 battery connector | 380-400°C | Solder wets the wire and cup | Use a broad tip for the large thermal mass |
| Capacitor (low ESR) | 350°C | Solder wets the lead and pad | Solder across battery pads |

**General rule** — follow the temperature and dwell limits for your components and board. Use a tip with enough contact area for the joint, lift it as soon as both surfaces are wetted, and let the pad cool before retrying. [Hakko joint-quality guidance](https://hakko.co.uk/maintenance/dereks-tech-tips/issue15)

---

## Drone-Specific Soldering Joints

### Build Order for Soldering

Solder in this order (easiest to hardest, biggest pads first):

1. **Battery XT60 connector** → ESC battery pads (biggest pads, most forgiving)
2. **Low-ESR capacitor** → across matching positive and negative battery pads to reduce voltage spikes. Use a capacitor rated for the supply and expected transients (a fully charged 6S pack is 25.2 V).
3. **Motor wires** → ESC motor pads (4 motors × 3 wires = 12 joints)
4. **ESC signal ribbon** → FC (if not a stack with pin headers)
5. **Receiver** → FC UART pads (small pads, 4-5 wires)
6. **VTX** → FC video/power pads (small pads, 4-5 wires)
7. **Camera** → VTX or FC (easiest last joints — low current, forgiving)

### Joint-by-Joint Guide

#### Battery Lead (XT60 to ESC)

```
Difficulty: ★★★☆☆ (hard due to thermal mass, but pads are large)
Wire gauge: 12-14 AWG (thick!)
Temp: 380-400°C
Tip: Large chisel (3mm+)
```

**Steps:**
1. Disconnect the battery, identify the XT60 and ESC positive and negative terminals, then tin the XT60 cups
2. Tin the ESC battery pads — add generous dome
3. Tin wire ends (~5mm of exposed wire)
4. Hold wire against pad, press iron on wire AND pad simultaneously
5. Wait until solder wets both the wire and the pad
6. Remove the iron and hold the joint still until solid. Before first power, verify XT60 and capacitor polarity and check for a persistent short across the supply pads with the battery still disconnected.

**Common mistakes:**
- Not enough heat (cold joint — wire pulls free)
- Heating too long (PCB delaminates)
- Insufficient tinning (solder won't bridge the gap)

#### Motor Wires (to ESC)

```
Difficulty: ★★☆☆☆ (medium — multiple joints but pads are decent size)
Wire gauge: 18-20 AWG
Temp: 360-370°C
Tip: Chisel (2mm)
```

**Steps:**
1. Strip 3-4mm of silicone insulation from each motor wire
2. Tin each wire end
3. Tin each ESC motor pad
4. Place wire on pad, touch iron to junction, solder flows
5. Remove the iron as soon as solder wets both surfaces

**Notes:**
- Motor direction is set by any two wires being swapped (or in software with BLHeli_32/Bluejay)
- Label which motor is which before connecting
- Consistent wire routing prevents confusion

#### Receiver (ELRS/Crossfire to FC)

```
Difficulty: ★★★★☆ (small pads, thin wires, easily damaged)
Wire gauge: 26-30 AWG (very thin)
Temp: 340-350°C
Tip: Fine conical or small chisel (1-1.5mm)
```

**Steps:**
1. Check both pinouts and the receiver supply rating. For serial ELRS/CRSF, connect receiver TX to FC RX and receiver RX to FC TX on the same UART, plus the specified power and ground.
2. Pre-tin EACH pad with a tiny amount of solder
3. Strip 2mm of insulation from each RX wire
4. Tin wire ends
5. Hold the wire to the pad with tweezers and lift the iron when solder wets both surfaces
6. Wire adheres to pad

**Critical:** 
- Use flux on pre-tinned pads before reflowing
- Do NOT apply pressure — just let heat do the work
- If pad lifts, you can sometimes scrape the trace and solder to it

#### VTX (Video Transmitter to FC)

```
Difficulty: ★★★★☆ (same as receiver — tiny pads)
Wire gauge: 26-28 AWG
Temp: 340-350°C
Tip: Fine conical
```

**Connections for an analog VTX**
- Check the VTX's input range first. The **TBS Unify Pro32 Nano 5G8 V1.1** accepts **5–13 V**, so a regulated FC 5 V or 9 V pad is suitable. Feed it regulated power only on a 4S or 6S build. Either pack exceeds 13 V when charged. [TBS product specs](https://www.team-blacksheep.com/products/prod:unifypro32_nano)
- GND
- Video signal (from FC video out pad)
- Smart Audio / IRC Tramp (for OSD power control) — optional but recommended

#### Camera

```
Difficulty: ★☆☆☆☆ (easy — only 3 wires, forgiving)
Wire gauge: 26-28 AWG
Temp: 340°C
Tip: Any
```

**Analog camera connections** are power at the camera's rated voltage, ground, and video to the FC's camera input (or directly to the analog VTX if wired that way). Digital air units use their own camera harness and FC wiring, typically with a UART for MSP/OSD. Check the exact unit's pinout and supply. Base DJI O4 and O4 Wide need a regulated 3.7–13.2 V rail on 4S or 6S. O4 Pro accepts 7.4–26.4 V. [DJI installation FAQ](https://www.dji.com/o4-air-unit/faq), [DJI O4 specs](https://www.dji.com/o4-air-unit/specs)

---

## Technique Reference

### The Perfect Solder Joint

```
GOOD joint:              BAD joint (cold):       BAD joint (too much):
   _____                    _____                    _____ 
  / wire \                 / wire \                 / wire \
 /________\               |________|               (________) 
 |  pad   |               |  pad   |               |  pad   |
 
 - Smooth                 - Poor wetting          - Blobby
 - Concave fillet         - Round/balled           - Overflow to adjacent
 - Wets both surfaces     - Sits on top            - Risk of bridges
```

A sound lead-free joint can be matte. Look for a smooth fillet that wets both surfaces and holds the wire firmly.

### Pre-Tinning (Do This for Every Joint)

Pre-tinning both surfaces lets you reflow the solder already on the joint and reduces heating time.

**How to pre-tin a pad:**
1. Apply flux to the bare pad
2. Touch the iron to the pad to heat it
3. Feed solder into the junction of iron tip and pad
4. Remove iron — pad now has a dome of solder
5. Repeat for all pads

**How to pre-tin a wire:**
1. Strip insulation (3-5mm depending on joint)
2. Hold iron against bare wire
3. Feed solder until wire absorbs it (wicks into strands)
4. Wire is now silver/shiny instead of copper

### The Reflow Technique (Joining Pre-Tinned Surfaces)

1. Both surfaces already have solder on them
2. Apply a touch of flux to the pad (helps old solder reflow)
3. Hold wire against pad (use tweezers or helping hands)
4. Touch iron to the wire (on top of the joint)
5. Let the solder melt and wet both surfaces
6. Remove iron, hold steady until solid

### Fixing Mistakes

| Problem | Fix |
|---------|-----|
| **Solder bridge** (two pads connected) | Drag solder wick across bridge with flux + heat |
| **Cold joint** (poor wetting or loose wire) | Add flux and reflow until solder wets the pad and wire |
| **Too much solder** (blob) | Solder wick to remove excess, then reflow |
| **Lifted pad** (copper peeled from PCB) | Scrape trace, solder directly to trace. Or use bodge wire to next via. |
| **Wire won't tin** (solder rolls off) | Apply flux, try again. Wire may have enamel coating — sand lightly first. |

---

## Common Beginner Mistakes

1. **Not using flux** — This is the #1 cause of bad joints. Flux cleans oxidation and helps solder flow. Use it on every joint.

2. **Heating too long** — Prolonged heating can lift PCB pads. Match the tip to the joint, follow the board and component limits, and remove heat as soon as the solder wets both surfaces.

3. **Heating the solder instead of the pad** — The iron must touch the PAD (and wire), then solder flows into the hot junction. Never melt solder onto the iron tip and try to transfer it.

4. **Oxidized tip** — A black/crusty tip transfers no heat. Keep it tinned (coated in fresh solder) at all times. Clean with brass wool, re-tin immediately.

5. **Moving the joint while cooling** — Movement can weaken the joint. Hold it still until the solder solidifies.

6. **Wrong tip size** — Too small a tip on a battery pad means you hold longer (bad). Too large on a signal pad means you bridge adjacent pads (bad). Match tip to joint size.

7. **Insufficient stripping** — Not enough exposed wire means weak mechanical bond. Strip 3-5mm for most joints.

8. **No practice** — Buy a $5-10 practice PCB from Amazon before touching your $70 flight controller. Practice pre-tinning, reflowing, and desoldering.

---

## Safety

- **Capture fumes at the joint** with source extraction, ventilate the room, and keep your face out of the plume. Rosin flux fumes can irritate the lungs, cause respiratory sensitization and lead to occupational asthma. [HSE solder flux guidance](https://www.hse.gov.uk/pubns/indg249.htm)
- **Wash hands after handling leaded solder** — Don't eat/drink while soldering.
- **Iron is 350°C+** — Will burn instantly. Always return to holder when not in active use.
- **Never leave iron on unattended** — Pinecil/TS100 have auto-sleep; station irons may not.
- **LiPo batteries** — Never solder directly to LiPo cells. Use XT60/XT30 connectors with pre-made pigtails.

---

## Practice Kits & Training Boards

Practice on cheap kits before touching your flight controller. These build real muscle memory for pad sizes, wire gauges, and thermal management you'll encounter in a drone build.

### Recommended Practice Kits

| Kit | What It Is | Why It's Useful | Price | Where |
|-----|-----------|-----------------|-------|-------|
| **Rotorama Soldering Practice Board** | PCB with drone-size pads (UART, motor, battery) | Simulates real FC pad layout — practice on identical pad sizes before the real thing | ~€5 | [Rotorama](https://www.rotorama.de) |
| **Generic SMD Practice PCB** | Board with various pad sizes (SOT-23, 0805, SOIC) | Teaches fine work; good prep for receiver/VTX pads | €2-5 | [AliExpress](https://www.aliexpress.com/w/wholesale-SMD-soldering-practice-board.html) / [Amazon.de](https://www.amazon.de/s?k=SMD+L%C3%B6t%C3%BCbungsplatine) |
| **LED Practice Kit** | Through-hole LED circuit you assemble | Easiest intro — learn how solder flows, tin wires, make joints | €3-8 | [AliExpress](https://www.aliexpress.com/w/wholesale-LED-soldering-practice-kit.html) / [Amazon.de](https://www.amazon.de/s?k=L%C3%B6t%C3%BCbungsset+LED) |
| **Clock / Radio DIY Kit** | Through-hole electronics kit (FM radio, digital clock) | More joints = more reps; teaches component orientation | €5-12 | [AliExpress](https://www.aliexpress.com/w/wholesale-DIY-soldering-kit-clock.html) / [Amazon.de](https://www.amazon.de/s?k=L%C3%B6tbausatz+Uhr+DIY) |
| **XT60 Connector Practice Set** | 5-10 pairs of XT60 connectors + silicone wire | Practice the hardest drone joint (high thermal mass) before doing it for real | €8-12 | [AliExpress](https://www.aliexpress.com/w/wholesale-XT60-connector-male-female-set.html) / [Amazon.de](https://www.amazon.de/s?k=XT60+Stecker+Set+Silikon+Kabel) |

### Training Progression (Recommended Order)

| Stage | Kit / Exercise | What You Learn | Time |
|-------|---------------|----------------|------|
| 1 | LED or clock kit | Through-hole basics: heating pads, feeding solder, component placement | 30 min |
| 2 | Tin 20 wire ends (various AWG) | Wire prep, solder wicking into strands, temperature feel | 15 min |
| 3 | SMD practice board | Small-pad technique, flux usage, avoiding bridges, wick desoldering | 30 min |
| 4 | **Rotorama / drone practice PCB** | FC-specific pads — UART wires, motor pads, battery pads at real scale | 45 min |
| 5 | XT60 connector set | High thermal mass joints, filling cups, heat management | 20 min |
| 6 | Desolder & redo stages 3-4 | Rework skills, solder wick, dealing with old solder | 30 min |
| 7 | **Build your drone** | All skills combined | — |

### What Makes Drone Soldering Different

Practice kits help, but drone soldering has specific challenges to prepare for:

- **Mixed pad sizes in one build** — You go from 12AWG battery pads to 28AWG signal wires on the same board. Practice switching between tip sizes and temperatures.
- **Vertical soldering** — Some joints (motor wires, antenna) are done with the board mounted in the frame. Practice soldering at angles with helping hands.
- **Space constraints** — Real FPV stacks are cramped. Practice in tight quarters (tape two PCBs close together and solder between them).
- **Desoldering under pressure** — You WILL swap motor wires or fix a receiver. Practice clean removal without pad lift.

### DIY Practice Board (Free)

If you don't want to buy a kit, make your own:

1. Use a purpose-made practice board or a known low-voltage board isolated from every power source, with batteries removed.
2. Desolder components on that board for wick practice. Mains supplies, CRTs, microwave boards and other high-voltage assemblies can retain hazardous charge after unplugging. Leave those out of your practice pile. [OSHA stored-energy guidance](https://osha.gov/laws-regs/regulations/standardnumber/1910/1910.333)
3. Re-tin the empty pads
4. Solder short wire segments to pads (simulates signal wires)
5. Practice desoldering them again
6. Repeat until joints wet both surfaces, form a smooth fillet and hold the wire firmly

> **Budget tip:** Ask your local electronics repair shop for scrap boards it can identify as low voltage.

---

## Practice Progression (Summary)

| Stage | Exercise | What You Learn |
|-------|----------|----------------|
| 1 | Tin 20 wire ends | Basic technique |
| 2 | Tin pads on practice PCB | Pad heating, solder flow |
| 3 | Solder wires to practice PCB pads | Reflow joining |
| 4 | Desolder and resolder same joints | Wick technique |
| 5 | Solder XT60 connector (practice lead) | High-thermal-mass joints |
| 6 | **Build your drone** | All skills combined |

**Time to proficiency:** 2-3 hours of practice before your first real build. Watch 2-3 YouTube drone soldering tutorials (Joshua Bardwell, Oscar Liang).
