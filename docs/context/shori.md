# Shori — DSP Brain Board Context Document
*WaveForge Project — Rev 4 built (power section), Rev 5 in design*
*Last updated 30 November 2026 (corrected against the Rev 5 schematic and datasheets after design review)*

---

## 1. Purpose

Shori is the digital signal processing brain of WaveForge. Everything that makes the amp sound like an amp happens here in firmware.

It takes differential analog audio from Mae (the JFET preamp), converts it to digital with a CS4272 codec, runs the entire effects chain on an STM32H750 at 480MHz, converts back to analog, sums in an auxiliary input, and sends a differential line-level signal to Shoyu for power amplification.

**Position in the system:**

```
Guitar → Mae → [SHORI] → Shoyu → Celestion F12-X200
```

Shori lives inside Kao, the amp head enclosure. It is powered from Gen's 5.3V rail and controlled over UART by Gamen, the touchscreen UI board.

---

## 2. Specifications

| Spec | Value |
|---|---|
| Dimensions | 100mm × 44mm |
| Layer count | 4 |
| Stackup | Signal / GND / GND / Signal |
| Finish | Black ENIG |
| Main MCU | STM32H750VBT6, Cortex-M7 @ 480MHz |
| Codec | CS4272-CZZ, 24-bit / 192kHz, 114dB SNR |
| External flash | MX25L12845 (Macronix), 16MB QSPI NOR |
| Power in | 5.3V from Gen (JST XH 2-pin) |
| Audio in | Differential from Mae, ~200–800mV |
| Audio out | Differential to Shoyu, line level |
| Status | Rev 4 power section verified. Rev 5 in design. |

---

## 3. Key ICs

| Ref | Part | Function | Package |
|---|---|---|---|
| U2 | STM32H750VBT6 | Main MCU, DSP | LQFP-100 |
| U1 | CS4272-CZZ | Audio codec, ADC + DAC | TSSOP-28 (the -CZZ suffix is TSSOP; footprint carried over from Rev 2) |
| U6 | MX25L12845 | 16MB QSPI NOR flash | SOIC-8 |
| U5 | TPS73733DCQR | 3.3V LDO, 1A | SOT-223 |
| U3 | OPA1692IDGK | Differential input buffer | VSSOP-8 |
| U4 | OPA1692IDGK | Summing amp + differential driver | VSSOP-8 |
| U7 | TLV9001IDCK | DAC output filter (differential → single-ended, 2-pole low-pass) | SC70-5 |
| U9/U10 | ESDS452DBZR | TVS ESD protection, audio input (J4) | SOT-23-3 |
| U11/U12 | ESDS452DBZR | TVS ESD protection, aux input (J5) | SOT-23-3 |
| U13/U14 | ESDS452DBZR | TVS ESD protection, UART TX/RX | SOT-23-3 |
| U15 | ESDS452DBZR | TVS on the +5V input rail | SOT-23-3 |

**ESDS452:** 5.5V bidirectional TVS, breakdown 7–9V, ~3pF (TI SLVSHM5 p.4). Bidirectional means audio swinging below ground is not clipped. Its 5.5V working voltage sits just above Gen's 5.286V, so it does not conduct on the 5V rail.

**U7 ordering note:** order **TLV9001IDCKR**. TI's "TLV9001**T**" DCK variant has a different pinout (SBOS833 p.7).

**Note on U3/U4:** Rev 4 used NE5532. These were found to be unusable on a 5.3V single supply — the NE5532's input common-mode range needs roughly 3V of clearance from each rail, which leaves no valid operating window at 5.3V. Replaced with OPA1692. The OPA1692 output swings to within ~0.2V of the rails, but its **inputs** still need (V−)+1.5V to (V+)−0.5V (SBOS566 p.5) — so on a ~4.9V rail the inputs must sit between 1.5V and 4.4V. See §6 for what that means for the input buffer. Note the package change from SOIC-8 to VSSOP-8: same pin numbering, different land pattern.

---

## 4. Power Architecture

### Rails

| Rail | Source | Feeds |
|---|---|---|
| 5V input | Gen Buck A via J1, nominally 5.3V | Everything |
| 3.3V digital | U5 LDO from 5V input | STM32, QSPI flash, codec digital |
| 5VA analog | 5V input through RC filter | CS4272 VA, op-amps |
| 3.3VA analog | 3.3V through R39 10Ω + C1/C4/C31/C32 (RC filter, no LDO) | STM32 VDDA (pin 21) and VREF+ (pin 20) |

VREF+ must never exceed VDDA (STM32 DS12556 p.156), which is why both now sit on 3.3VA. Before the review VREF+ was on unfiltered 3.3V.

### Why 5.3V and not 5V

The CS4272's minimum VA is 4.75V. Gen's Buck A is deliberately set to 5.286V rather than 5.0V so that after cable and connector losses of roughly 150mV across the full amp assembly, Shori still receives about 5.15V. Every analog IC stays inside spec.

This is why Gen's feedback divider uses 107kΩ rather than the 100kΩ WEBENCH suggested.

### The 5VA filter — history

Rev 3 had a 10Ω series resistor in the 5VA RC filter. At the 27mA analog load this dropped 0.27V, putting 5VA at 4.73V — below the CS4272's 4.75V minimum. The resistor was *causing* the problem it was meant to solve.

Rev 4 removed it entirely, leaving capacitors only.

Rev 5 reinstates it at **4.7Ω** (R50).

**Correction (review, Nov 2026): the 27mA figure was wrong.** The CS4272 datasheet gives VA current of **45mA typical, 53mA max** at VA = 5V (CS4272 p.17). The 5VA rail load is:

| Load | Current |
|---|---|
| CS4272 VA | 45mA typ / 53mA max |
| U3 + U4 (OPA1692, 4 channels × 0.65mA) | ~2.6mA |
| U7 TLV9001 | < 0.2mA |
| VBIAS divider R4/R5 | 0.25mA |
| **Total** | **~48mA typ / ~57mA max** |

R50 drop: 0.23V typ, 0.27V max. With ~5.14V arriving at J1, VA ≈ **4.87–4.91V** — about 120mV above the 4.75V minimum (CS4272 p.9). Before the review, R32/R33 (1kΩ on the MUTEC pins) and R16/R17 (1kΩ on AOUTB) added another ~15mA and pulled VA to ~4.84V; they have been removed.

The upper limit matters too: VA max is **5.25V**. With a light cable drop, 5.286V − 0.23V ≈ 5.05V, still inside. R50 is what keeps VA below 5.25V, so do not short it out. If bring-up measures VA below ~4.85V, drop R50 to 2.2–3.3Ω.

**Filter attenuation (corrected):** the old "60dB at 400kHz" ignored the tantalum's ESR. T495C107K016ATE**200** has 200mΩ ESR, so above a few kHz the tantalum looks like a 0.2Ω resistor, not a capacitor. The ceramic caps on the rail (C50 10µF, C24/C33/C49/C54 100nF) set the high-frequency attenuation instead. Expect roughly 30–40dB at 400kHz, on top of the CS4272's ~60dB PSRR. That is fine.

**Deferred option:** a dedicated LDO for 5VA, fed from the 9V rail that already enters Kao for Mae. 4V drop at ~50mA is ~200mW in SOT-223 — fine — and it would decouple the codec's analog supply from the rail feeding the DSP. Not implemented in Rev 5; revisit if noise measurements justify it.

**Ceilings to remember on the 5V input:** TPS73733 VIN recommended max 5.5V (abs max 6V, TPS737 p.4). CS4272 VA max 5.25V. Gen's 5.286V sits under both, but do not turn Gen's Buck A up.

### Tantalum C15

KEMET T495C107K016ATE200, 100µF 16V, case C (EIA 6032), on the 5VA rail. Derating ratio is 5.3/16 = 33%, comfortably inside the 50% rule for tantalums.

The schematic symbol and footprint are still AVX F930J107MAA (6.3V, 6.3×3.2mm land). The fitted part is the 16V KEMET, which solders onto that land. **Polarity:** on a tantalum the band marks **+**, the opposite of an aluminium electrolytic. Match the band to the + mark on the silkscreen.

### 3.3V distribution

Rev 4 routed 3.3V as a ring. Rev 5 splits it into two branches directly at the LDO output pad — one to the codec, one to the MCU — so neither device's switching current flows through the other's supply node. The rail is also routed further from the analog/digital boundary.

---

## 5. Clock Architecture

**Y1: 12.288MHz crystal. This value is non-negotiable.**

12.288MHz ÷ 256 = 48kHz exactly. That 256× oversampling ratio is what the CS4272 expects, and hitting it exactly means no fractional PLL anywhere in the audio clock path. A fractional PLL would introduce jitter, and MCLK jitter translates directly into converter noise.

- Part: ABM8AIG-12.288MHZ-12-2Z-T3 — the `-12-` field is the load capacitance, so C_L = 12pF
- Load caps C13/C14: schematic says 12pF; 12, 15 and 18pF are all in stock. **Fit 15pF.** Use 18pF if 15pF misbehaves. 12pF is the least accurate choice (runs a few ppm fast); it still works.
- Clock tree: HSE 12.288MHz → PLL1 → ~480MHz system clock; PLL3 → exactly 12.288MHz → I²S peripheral → MCLK to CS4272
- Use CubeMX for the H7 clock tree. Do not hand-calculate PLL values.

### Load capacitance

C_L = (C1 × C2)/(C1 + C2) + C_stray

With equal caps that's C/2 + stray (~4pF). For a 12pF crystal the ideal cap value is 2 × (12 − 4) = 16pF, so 15pF or 18pF are both close. **12pF caps would be the worst choice** — they'd give C_L of only 10pF.

### I²S series termination

R11, R15, R12, R13, R34 on the I²S lines. Rev 4 used 220Ω, which is high — with ~15pF of trace and pin capacitance that gives roughly 7ns edges against MCLK's 81ns period.

Rev 5 uses **22Ω** (schematic and parts in hand). 22–33Ω is the normal range for series termination on an STM32 output: together with the pin's own output resistance it damps ringing on the trace without slowing edges much. The traces here are short (~25mm), so termination only has to stop overshoot. The resistors sit next to the STM32 pins (the driving end), which is where they must be. Set these GPIOs to **medium** speed in CubeMX, not "very high". Slow edges are more susceptible to noise-induced jitter, and MCLK jitter is one of the few things on this board that audibly degrades audio.

Verify by scoping TP5 (TP_MCLK) during bring-up. TP5 is on B.Cu.

---

## 6. Audio Signal Chain

### Input path: Mae → Codec

```
Mae AUDIO_OUT+ / AUDIO_OUT−  (differential, ~200–800mV)
  → J4 PicoBlade 3-pin (AUDIO_IN+ / AUDIO_IN−)
       side branch: R43/R42 100Ω → U9/U10 ESDS452 to GND   (see "ESD" below)
  → C40/C41 10µF AC coupling
  → U3A/U3B OPA1692 + inputs, biased to VCOM through R22/R23 10kΩ
  → U3 outputs → R18/R19 91Ω → CS4272 AINA+ / AINA−
       R20/R21 634Ω feedback from AIN± back to U3 − inputs
       C37/C38 470pF C0G from − input to op-amp output
       C36 2700pF C0G across AINA+ / AINA−
```

The buffer network is the CS4272 datasheet's recommended input buffer (Fig. 12, p.32), value for value. It filters out noise near the modulator's 6.144MHz sample rate and gives the ADC the source impedance it wants. **It is unity gain** — whatever Mae outputs is what reaches the ADC. Buy the 470pF and 2700pF caps as **C0G**; the datasheet warns that ordinary ceramics in this path add distortion.

Unused channel B **inputs** (AINB+/AINB−) are tied to VCOM. Unused channel B **outputs** (AOUTB±) and both MUTEC pins are left open. Before the review, R16/R17 1kΩ loaded AOUTB below the 3kΩ minimum (p.10), and R32/R33 1kΩ loaded MUTEC beyond its 3mA drive (p.17). All four were removed in Rev 5. Mute channel B in firmware.

**Mae → Shori polarity:** Mae's J3 is pin 1 = AUDIO_OUT−, pin 2 = AUDIO_OUT+. Shori's J4 is pin 1 = AUDIO_IN+. A 1:1 cable therefore inverts the signal. This is inaudible on its own; fix it in the cable or with a ×(−1) in firmware.

**ESD on the inputs — current layout and the fix:** U9/U10 (and U11/U12 on the aux jack) hang off the signal line through 100Ω, while the signal goes straight on to C40/C41. During a zap the 100Ω drops most of the voltage, so the clamp barely limits what reaches the op-amp. The fix is to swap the order. Put the TVS **directly on the connector pin net**, and put the 100Ω **in series in the signal path**, between the TVS node and C40/C41 (or C26/C27). The TVS then clamps the line at the connector, and the resistor limits how much of the remaining spike current gets into the op-amp. J4 is an internal cable from Mae, so it is low risk. The aux jack is on the panel, so do the fix there first.

**Level matching:** see §6a for the full headroom picture. In short, U3's inputs clip if a leg swings more than about **0.85V below VCOM**. Mae's "600mV–1V peak when digging in" is fine if it is differential, but marginal if it is per leg. Measure Mae per leg on a scope before deciding. The "DNP divider footprints" listed in the Rev 5 changes are **not in the schematic**. If Mae is too hot, add a shunt resistor to GND after R42/R43, which makes a divider with them.

### DSP chain (firmware)

```
CS4272 ADC → I²S → STM32 DMA buffer
  1. Noise gate
  2. Overdrive / waveshaping (oversampled — see §9)
  3. 5-band parametric EQ
  4. Cabinet IR convolution (from QSPI)
  5. Volume multiply (value from Gamen over UART)
  6. Reverb, delay, chorus
STM32 DMA buffer → I²S → CS4272 DAC
```

### Output path: Codec → Shoyu

```
CS4272 AOUTA+ / AOUTA− (differential, 4.7Vpp diff at 0dBFS)
  → U7 TLV9001: differential-to-single-ended 2-pole low-pass, gain ≈ 1.13
     (CS4272 Fig. 14, p.33: R24–R30, C22/C42/C44/C45, C46 22µF AC-grounds the
      AOUT+ load leg)
  → C43 22µF AC coupling → R30 560Ω → CODEC_DAC_OUT
  → R8 10kΩ → U4A inverting input
  (R31 47kΩ to GND was removed in Rev 5 — it made U4A's output sit 0.4V
   above VBIAS. CODEC_DAC_OUT now takes its DC level from VBIAS through R8.)

Aux input (phone / laptop):
  → panel 3.5mm jack → cable → J5 JST PH 3-pin (1: JACKR, 2: GND, 3: JACKT)
  → C26/C27 1µF AC coupling
  → R6/R7 10kΩ summing resistors → AUX_MIX → U4A inverting input
  (side branch R44/R45 100Ω → U11/U12 ESD, same ordering problem as J4)

U4A OPA1692 — inverting summing amp:
  Inputs: CODEC_DAC_OUT (R8) + AUX_MIX (R6/R7), all 10kΩ
  Feedback: R9 10kΩ → unity gain
  VBIAS on non-inverting input
  C28 100pF stability cap
  Output: SUMMED_OUT+

U4B OPA1692 — unity gain inverter:
  Input: SUMMED_OUT+ via R40 10kΩ → pin 6
  Feedback: R46 10kΩ, pin 7 → pin 6
  C52 100pF, pin 7 → pin 6
  VBIAS on pin 5
  Output: SUMMED_OUT−

Both outputs:
  → R49 / R48 50Ω series resistors (at the op-amp pins)
  → C29 / C53 10µF AC coupling
  → R52 / R53 100kΩ to GND (connector side — gives the cable a DC reference
    so it does not float and thump at power-up)
  → J6 PicoBlade 3-pin → XLR 3-pin balanced cable → Shoyu J6 (2-pin PH, no ground pin)
```

**Review fix (Nov 2026):** in the first Rev 5 schematic, R46 and C52 were wired from SUMMED_OUT+ to SUMMED_OUT− instead of to pin 6. That left U4B with no feedback, so its output would have jammed at a rail. The schematic is now correct. **The PCB still had the old tracks** at R46/C52 pad 1, shorting pin 6 to SUMMED_OUT+. Reroute these before ordering (DRC: shorting_items).

### 6a. Signal levels and headroom

All numbers assume 5VA ≈ 4.9V.

| Point | What sets the limit | Max clean swing | In dBFS |
|---|---|---|---|
| ADC input (AINA±) | CS4272 full scale = 1.13 × VA (p.10) | 5.5Vpp differential = 1.38V peak per leg | 0dBFS |
| U3 inputs (input buffer) | OPA1692 input range: ≥ 1.5V above GND (p.5). VCOM = 0.48 × VA ≈ 2.35V | 0.85V peak per leg downward | ≈ −4dBFS |
| DAC output | CS4272 full scale = 0.96 × VA = 4.7Vpp diff | — | 0dBFS |
| U7 output | gain 1.13 → 5.3Vpp = 2.66V peak, centred ~2.45V, on a 4.9V rail | ~2.4V peak | ≈ −1dBFS |
| U4A / U4B outputs | OPA1692 swings to ~0.2V from each rail, centred on VBIAS 2.45V | ~2.25V peak per leg | ≈ −1.5dBFS (DAC alone) |
| J6 differential | two legs in anti-phase | ~4.5V peak diff ≈ 3.2Vrms | — far above pro line level (1.23Vrms) |

What this means:
- **Output:** keep the firmware's final output at or below **−3dBFS**. The aux signal adds on top of the DAC in U4A, so a loud phone plus a loud preset can clip U4 even when the DSP is under 0dBFS. If that happens, raise R6/R7 to 20kΩ, which halves the aux gain. Plenty of level still reaches Shoyu; set loudness with Shoyu's gain.
- **Input:** U3 is the bottleneck, not the ADC. It clips about 4dB before the ADC's full scale. Watch for this in firmware: if the peak meter tops out around −4dBFS with flat-topped waveforms, U3 is clipping.
- **Op-amp choice:** the OPA1692 is a good audio part for U4. U4 runs inverting, so its inputs sit still at VBIAS and the input-range limit never bites. For U3 it works as long as Mae stays under ~0.85V peak per leg. Otherwise attenuate the input, or move to an op-amp whose inputs work down to the rail. Candidates: OPA2365 (rail-to-rail input with no crossover distortion, 2.2–5.5V) or OPA2350. **Check** that a VSSOP-8 (DGK) version is stocked at Digi-Key, since U3's footprint is VSSOP-8, and check the pinout against the datasheet. Using less of the ADC's range costs only a few dB of a ~114dB dynamic range, far below the guitar and Mae noise floor, so do not swap just to get it back. The TLV9001 (U7) is a general-purpose CMOS part, not an audio part. At line level after the DAC its noise is unlikely to matter. Upgrade it only if bring-up shows hiss that follows the DAC path.

### How the summing amp works

U4A is an inverting summing amplifier. Its non-inverting input sits at VBIAS (half the 5VA rail), so feedback holds the inverting node at VBIAS too — a virtual ground.

Each 10kΩ input resistor converts its input voltage into a current. Those currents add at the node, and all of them flow out through R9. Because every resistor is 10kΩ, the result is unity-gain inverting summation of the DAC output and both aux channels.

**This is why the input resistors are essential.** They are what converts voltage into current. Without one, there is no defined gain — see §8.

### Why the 50Ω series resistors

A capacitive load adds phase shift inside the op-amp's feedback loop, eroding stability margin. The XLR cable to Shoyu is 150–300pF, right at the OPA1692's 200pF rating, at unity gain — the worst case.

The resistors sit **at the op-amp output pins, before the coupling caps**, so they are outside the feedback loop. The loop sees only the resistor; the cable capacitance is isolated behind it. Placing them at the connector instead would do nothing.

---

## 7. Connectors

| Ref | Part | Function | Pinout |
|---|---|---|---|
| J1 | JST XH 2-pin | 5V power input | 1: GND, 2: +5V (matches Gen J5 and Shoyu J3) |
| J2 | 5-pin 2.54mm header | SWD debug | 1: GND, 2: NRST, 3: SWCLK, 4: SWDIO, 5: 3.3V |
| J3 | PicoBlade 3-pin | UART7 to Gamen | 1: GND, 2: UART_RX (→ PE7), 3: UART_TX (← PE8). Named from Shori's side: cross TX/RX in the cable. The symbol has a 4th pin, unconnected; the footprint has 3. |
| J4 | PicoBlade 3-pin | Audio in from Mae | 1: AUDIO_IN+, 2: AUDIO_IN−, 3: GND (Mae's pins 1/2 are the other way round — see §6) |
| J5 | JST PH 3-pin | Aux input, cable to panel 3.5mm jack | 1: JACKR (ring), 2: GND (sleeve), 3: JACKT (tip) |
| J6 | PicoBlade 3-pin | Audio out to Shoyu | 1: AUDIO_OUT+, 2: AUDIO_OUT−, 3: GND |
| SW1 | 3-pin 2.54mm header + jumper | BOOT0 select | Jumper must always be fitted: BOOT0 has no pull-down without it. |

---

## 8. Rev 4 → Rev 5 Changes

| # | Change | Reason |
|---|---|---|
| 1 | 10kΩ input resistor (R40) between SUMMED_OUT+ and U4B pin 6 | **Critical.** Rev 4 connected SUMMED_OUT+ directly to the inverting input, so U4B had feedback but no input resistor and therefore no defined gain. The output would park at a rail and AUDIO_OUT− would not work. |
| 2 | U3, U4: NE5532 → OPA1692 (VSSOP-8) | NE5532 input common-mode range leaves no valid window on a 5.3V rail |
| 3 | 4.7Ω series resistor back into the 5VA filter | Restores HF filtering. Real drop ≈ 0.23V at ~48mA (see §4), not 127mV |
| 4 | CS4272 RST moved from STM32 NRST to a dedicated GPIO, with a 10kΩ pulldown | Rev 4 tied them together, so the codec left reset before MCLK was running and firmware could not reset it independently. The pulldown is essential — GPIOs default to high-impedance at MCU reset, so without it the line floats. |
| 5 | 50Ω series resistors (R49, R48) on both AUDIO_OUT legs | Cable capacitance stability |
| 6 | 3.3V distribution changed from ring to star at the LDO output | Stops MCU switching current flowing through the codec's supply node |
| 7 | U6 corrected to Macronix MX25L12845 in the schematic | Rev 4 schematic showed a Winbond W25Q128JVS; the board and the firmware's external loader expect Macronix |
| 8 | Two vias per bottom-side decoupling cap, one per pad | Minimises loop inductance |
| 9 | DNP divider footprints on the audio input | Planned level-matching escape hatch. **Not yet in the schematic.** |
| 10 | I²S series resistors 220Ω → 22Ω | Faster edges, less jitter susceptibility |
| 11 | U4B feedback: R46/C52 moved to pin 6 | Review fix. They had been wired across the two outputs, so U4B had no feedback. **PCB tracks still need rerouting.** |
| 12 | R16/R17 (AOUTB load) and R32/R33 (MUTEC load) removed | Both loaded CS4272 outputs beyond spec and cost ~15mA on 5VA |
| 13 | R31 47kΩ removed | It shifted U4A's output DC 0.4V off-centre, costing headroom |
| 14 | R52/R53 100kΩ to GND on AUDIO_OUT± | DC reference for the output cable; avoids power-up thump |
| 15 | VREF+ moved from 3.3V to 3.3VA | VREF+ must not exceed VDDA |
| 16 | C33, C54 100nF added at U3 and U7 V+ | Local op-amp decoupling |
| 17 | R41 33Ω → 330Ω (D1) | 33Ω from 3.3V could drive a red LED at ~40mA |

### Earlier: Rev 3 → Rev 4

| Item | Rev 3 | Rev 4 | Reason |
|---|---|---|---|
| 10µF caps | 0603 X5R | 0805 X7R | DC bias derating |
| 2.2µF caps | 0402 | 0603 | Same |
| 5VA resistor | 10Ω | Removed | Dropped below CS4272 minimum |
| Audio output | Single-ended | Differential | Noise rejection, Shoyu compatibility |
| J6 | 2-pin PicoBlade | 3-pin PicoBlade | Carries both legs |
| J3 UART | 4-pin (with 3.3V) | 3-pin | Both boards self-powered |
| J2 SWD | 4-pin PicoBlade | 5-pin 2.54mm | NRST added |
| U4B | Unused | Active differential driver | New role |
| ESD diodes U9/U10 | B.Cu | F.Cu | TI layout guideline |
| MAX40200 ideal diode | Present | Removed | JST housing prevents reverse polarity |

---

## 9. Firmware Architecture

### Memory map

```
Internal flash (128KB @ 0x08000000):
  Bootloader only — ~20KB used

QSPI flash (16MB @ 0x90000000):
  0x90000000 – 0x900FFFFF   Application firmware (~1MB)
  0x90100000 – 0x901FFFFF   Reserved / OTA slot
  0x90200000 – 0x902FFFFF   Preset storage (~2600 presets)
  0x90300000 – 0x90FFFFFF   IR file storage (~800 files at 16KB)
```

### Bootloader (internal flash)

```c
void main(void) {
    SystemClock_Config_Bootloader();  // minimal clock init
    QSPI_MemoryMapped_Init();         // QSPI into memory-mapped mode
    SCB_EnableICache();

    uint32_t app_stack = *(uint32_t*)0x90000000;
    uint32_t app_entry = *(uint32_t*)0x90000004;
    __set_MSP(app_stack);
    void (*app_reset)(void) = (void*)app_entry;
    app_reset();
}
```

### Application startup

```c
SCB->VTOR = 0x90000000;   // MUST be first — redirect vector table to QSPI
SCB_EnableICache();
```

### DMA cache coherency

The single most common H7 bug. The Cortex-M7 has a data cache; DMA writes to RAM bypass it.

```c
// Before DMA reads from a buffer the CPU wrote:
SCB_CleanDCache_by_Addr((uint32_t*)buffer, buffer_size);

// After DMA has written into a buffer the CPU will read:
SCB_InvalidateDCache_by_Addr((uint32_t*)buffer, buffer_size);
```

Forgetting this produces corrupted audio buffers — a silent failure, very hard to debug.

### Codec reset sequence

From CS4272 §5.2.1, p.27 (control-port mode):

1. Hold RST (PB12) low from power-on (guaranteed by the R51 pulldown)
2. Bring up clocks; MCLK, LRCK and SCLK must be running and stable (MCLK exactly 12.288MHz)
3. Drive RST high
4. **Within 10ms**, write `0x03` to register `0x07` (sets CPEN + PDN: control-port mode, held in power-down). The I²C address is 0x10 (7-bit), because AD0 is tied to GND.
5. Load the remaining registers while PDN is still set (mode, I²S format, ratio bits, mute channel B)
6. Clear PDN; the codec powers up in ~85µs

The codec defaults to slave mode, so the STM32 generates LRCK and SCLK. If step 4 misses the 10ms window, the codec starts up in stand-alone mode and may pop. Keep SDIN low until it is configured.

### Flashing

Requires the **MX25L12845 external loader** in STM32CubeProgrammer. Download from Macronix or the ST community and place it in the CubeProgrammer Drivers folder. Without it, QSPI cannot be programmed.

### CPU load measurement

Toggle a GPIO high on entry to the audio callback and low on exit. Scope the duty cycle — that's live CPU load with no instrumentation overhead. Set this up early and keep it. Rev 5 has no dedicated test pad for this. Use PB3, which drives the D2 LED through R36: probe the LED's anode.

### Aliasing in the overdrive stage

Distortion generates harmonics. Any harmonic above Nyquist (24kHz at a 48kHz sample rate) folds back into the audible band as inharmonic content — the metallic fizz that makes cheap digital distortion sound cheap, and it moves the wrong way as you play higher notes.

The fix is to upsample 4–8× around the waveshaper, apply the nonlinearity at the higher rate, low-pass, then downsample. This costs roughly 8× the CPU for that block and is the main reason good plugin distortion sounds better than budget modellers. Budget for it from the start.

---

## 10. Assembly Sequence

### Session 1 — Power only ✅ (completed on Rev 4)

Populate: U5 LDO, power decoupling, D1 LED + resistor. Leave everything else off.

Test: power via USB-C breakout → JST XH → J1. Measure TP_3V3 (TP2), TP_5VA (TP4), and +3.3VA at C4 pad 1 (there is no TP_3V3A test point).

**Rev 4 result: 3.31V at TP_3V3, power LED lit.**

### Session 2 — Digital

Populate: U2 STM32H750, Y1 + load caps, U6 QSPI flash, J2 SWD header, GPIO LED.

Test:
- ST-Link to J2, CubeProgrammer should detect the STM32H750
- Flash LED blink to internal flash → GPIO LED blinks = MCU alive
- QSPI read/write test, verify integrity at 120MHz
- **Scope TP_MCLK and confirm exactly 12.288MHz before going further**

### Session 3 — Analog

Populate: U1 CS4272, U3/U4 OPA1692, U7 TLV9001, C15 tantalum, all analog passives.

Test:
- I²C ACK from the CS4272 address
- Configure 48kHz, I²S format, release RST after the sequence in §9
- Measure TP_5VA: expect ~4.87–4.91V. Below 4.85V → swap R50 to 2.2–3.3Ω
- Generate 1kHz sine in firmware → I²S TX → DAC → J6 → UMC22 → headphones

### Session 4 — First guitar tone

Guitar → Mae → J4 → ADC → DSP → DAC → J6 → UMC22. Load a cab IR from QSPI, apply convolution.

---

## 11. Firmware Bring-Up Ladder

Build order is **not** signal-chain order.

| Step | Proves |
|---|---|
| 1. Sine out | Clocks, I²S format, DAC path |
| 2. Bit-perfect loopback | Noise floor, DMA coherency, latency |
| 3. Volume multiply | Float maths inside the audio callback |
| 4. Cab IR convolution | Biggest single tone jump — everything else is judged through it |
| 5. Parametric EQ | Cheap, and it becomes a diagnostic tool |
| 6. Oversampled overdrive | Only meaningful once there's a cab |
| 7. Noise gate | Only necessary once there's gain |
| 8. Time effects | Most memory, least effect on core tone |

### What to listen for at step 2

The loopback is a stethoscope, not a tone test. Expect Mae's raw output — thin and bright with no cab. Listen for:

- **Silence between notes.** Any hiss or whine is analog-domain and won't be fixed later.
- **Clicks or pops** → almost always DMA cache coherency.
- **Periodic crackle** → buffer boundary problem; the period tells you the buffer size.
- **Harsh distortion on a clean signal** → bit alignment, wrong word width or justification.
- **Latency.** Under ~10ms round trip or it feels wrong under the fingers.

---

## 12. Known Pitfalls

1. **CS4272 power-up:** RST held low through power-up, released only after supplies and clocks are stable, then write 0x03 to register 0x07 **within 10ms** (§9).
2. **DMA cache coherency:** clean before, invalidate after. Every time.
3. **VTOR:** `SCB->VTOR = 0x90000000` at the very start of the application.
4. **5VA resistor:** 4.7Ω by design (2.2–3.3Ω if VA measures low). Do not remove it: it also keeps VA under the 5.25V maximum. Do not go back to 10Ω.
8. **BOOT0 jumper:** always fitted on SW1.
9. **Output level:** keep the DSP output at or below −3dBFS (§6a).
10. **Zone refill:** press B (refill all zones) in KiCad before plotting Gerbers. The saved board's ground fill was stale after the Rev 5 edits, and DRC only came clean after a refill.
5. **QSPI external loader:** required in CubeProgrammer, and it must be the Macronix one.
6. **MCLK:** verify exactly 12.288MHz on the scope before codec init.
7. **Codec RST pulldown:** without it the line floats between power-on and GPIO configuration.

---

## 13. Component Supply

- **STM32H750VBT6:** one chip in hand, out of stock at Digi-Key, Mouser and RS as of September 2026. Stock alerts set. Active production part — will return.
- Assemble the power section first and verify rails before risking the MCU.
- ESD wrist strap at all times; store in the ESD bag until the moment of soldering.

---

## 14. Open Items

- **Shoyu review** — flagged as needing rework, not yet reviewed. Should be ordered alongside Shori Rev 5 if possible.
- **ERC pass** across every Shori sheet before ordering. ERC is clean apart from false alarms (library-table warnings, PWR_FLAG pin types) and tidy-ups (stray no-connect on PA9, two dangling no-connects, one off-grid power symbol).
- **U3 verification** — done in the Nov 2026 review. The topology and values match CS4272 Fig. 12; DC bias comes from VCOM through R22/R23. The input range limit is in §6a.
- **PCB, before ordering** (from the 30 Nov 2026 DRC):
  - Reroute R46/C52 pad 1: the old SUMMED_OUT+ tracks short U4B pin 6.
  - Delete R31 from the PCB (removed from the schematic, still on the board).
  - U5 thermal vias: give them pad number 6 (GND) and a ≥0.1mm annular ring. They currently connect to nothing.
  - **CS4272 VA (pin 20) still has no local decoupling.** The nearest cap is 14mm away. Add 100nF + 1µF at pins 20/21 (CS4272 Fig. 8, §5.7).
  - Input ESD reorder (§6): aux jack first.
  - Refill zones before plotting.
- **5VA LDO** — deferred. Revisit if bring-up shows supply noise in the audio path.
- **Level calibration** — measure Mae per leg on a scope and in dBFS once firmware can report it. If a leg goes beyond ~0.85V peak, attenuate (§6a).
- **Gamen UART** — Gamen's J3 is still 4-pin (3.3V, TX, RX, GND). Match it to Shori's 3-pin (GND, RX, TX) before Gamen is ordered.
- **Shoyu input** — Shoyu's J6 is a 2-pin PH (IN+, IN−) with no ground pin. Decide where the cable's ground and shield go.
