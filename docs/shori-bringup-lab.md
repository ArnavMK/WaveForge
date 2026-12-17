# Shori — bring-up as a lab course

This is a learning-oriented layer on top of the assembly sessions in
`context/shori.md` §10. The sessions say *what to solder and what must work*.
This guide adds *what to measure and what it teaches you* at each step.

How to use it:
- Do one stage at a time. Do not move on until every "Expect" line matches or
  is explained.
- Write every number into `bringup-log.md` (date, stage, what, value). Bring the
  log back to Claude and we work through anything odd together.
- A wrong number is not a failure. It is the most useful thing that can happen.
  Stop, write it down, and work out why before changing anything.

## Tools

| Where | Tool | Used for |
|---|---|---|
| Home | Multimeter | Shorts check, DC voltages, rail currents via resistor drops |
| Lab | Bench supply **with current limit** | First power-up of every stage. Single most important safety tool |
| Lab | Oscilloscope, 2+ channels, 10× probes | Waveforms, clocks, I²C/UART decode, clipping, FFT |
| Lab | Function generator | Test signal into the ADC path |
| Lab | Frequency counter (if available) | Crystal accuracy in ppm |
| Any | ST-Link | SWD programming and debugging |

Probe tip: for anything above ~1MHz (MCLK, I²S, edges) use the short ground
spring on the probe, not the long crocodile lead. The long lead adds fake
ringing that is not on the board.

## Probe points

| Signal | Where to probe |
|---|---|
| +5V (raw input) | TP1 (TP_5V) |
| +3.3V | TP2 (TP_3V3) |
| +5VA | TP4 (TP_5VA) |
| +3.3VA | C4 pad 1 (no test point) |
| MCLK | TP5 (TP_MCLK) — codec side of R34 |
| UART TX | TP6 (TP_UARTTX) |
| I²C SCL / SDA | R2 pad 1 / R3 pad 2 (2.2kΩ pull-ups) |
| Codec reset | R51 pad 1 |
| VCOM | C39 / C19 pad 1 |
| VBIAS | C25 pad 1 |
| ADC inputs AINA+ / AINA− | R18 pad 1 / R19 pad 1 (U1 pins 17 / 16) |
| DAC outputs AOUTA+ / AOUTA− | R25 pad 1 / R26 pad 1 (U1 pins 25 / 24) |
| U3 input buffer | + inputs pins 3 / 5, outputs pins 1 / 7 |
| U7 output | U7 pin 4 (C43 pad 1) |
| U4 summing node | U4 pin 2 (AUX_MIX) |
| U4 outputs | U4 pin 1 (SUMMED_OUT+), pin 7 (SUMMED_OUT−) |

---

## Stage 0 — Before power (home, multimeter)

**Teaches:** what a short looks like; how capacitors behave on an ohmmeter.

1. Look at every IC under magnification: pin 1 orientation, bridges between
   pins, tantalum C15 polarity (the band is **+**).
2. Resistance from each rail to GND: +5V, +5VA, +3.3V, +3.3VA.
   - **Expect:** the reading starts low and climbs as the meter charges the
     capacitors, ending in kΩ or more. That climb is the capacitance charging.
   - **Problem:** a steady reading under ~10Ω is a short. Find it before
     powering up.
3. Repeat after every soldering session.

## Stage 1 — Power (lab, bench supply)

**Teaches:** regulators, dropout, Ohm's law as a current meter, ripple.

1. Set the supply to 5.3V with a **100mA current limit**. Connect J1 (pin 1 GND,
   pin 2 +5V). Watch the current display for the first second.
2. Measure TP_5V, TP_3V3, TP_5VA and +3.3VA.
3. **Dropout experiment (LDO U5, TPS737):** turn the supply slowly from 3.0V up
   to 5.3V and log TP_3V3 against the input every 0.2V. Plot it. Below a
   certain input the output just follows the input minus a small drop; above
   it the output stays flat at 3.3V. That knee is the dropout voltage.
   **Never go above 5.5V**: that is U5's recommended maximum.
4. **Using a resistor as an ammeter:** R50 (4.7Ω) feeds 5VA. Current =
   (TP_5V − TP_5VA) / 4.7Ω. Before the codec and op-amps are fitted this is
   close to 0. Repeat this measurement after Stage 3 and Stage 4.
5. **Ripple:** scope on TP_3V3, AC coupling, 10mV/div. You should see a few mV
   of noise. Now look at TP_5V the same way and compare: the LDO is removing
   noise. Later (Stage 2) look again with the MCU running hard and see how the
   noise changes.

## Stage 2 — MCU (Session 2 parts fitted)

**Teaches:** SWD, clocks and PLLs, crystal accuracy, UART framing, how much
power a CPU uses.

1. Current limit 200mA. Connect the ST-Link to J2. CubeProgrammer must detect
   the STM32H750. Flash the blink program.
2. **Supply current vs CPU speed:** note the supply current with the MCU idle
   at 64MHz, then running a busy loop at 480MHz. The difference is what the
   core costs.
3. **Clock chain:** set up MCLK output and scope TP5. **Expect 12.288MHz.** The
   path is crystal → PLL → divider → pin, so an exact 12.288MHz proves the
   crystal and the PLL settings at once.
4. **Crystal accuracy (optional, great lesson):** measure MCLK with a frequency
   counter and compute the error in ppm:
   (measured − 12.288MHz) / 12.288MHz × 10⁶. The load caps (C13/C14) "pull"
   the crystal frequency. Fitted with 15pF it should be within roughly ±30ppm.
   If you want to see the pulling yourself, swap to 12pF or 18pF and measure
   again.
5. **UART:** send "U" repeatedly over UART7 and scope TP6. "U" is 0x55, which
   gives alternating bits. Find the start bit, the 8 data bits sent LSB
   first, and the stop bit. Measure one bit's width: at 115200 baud it is
   8.68µs. Then switch on the scope's UART decoder and check it agrees.

## Stage 3 — Codec digital side (Session 3 parts fitted)

**Teaches:** I²C and open-drain buses, the codec's reset rules, I²S, what
series termination does, how a codec builds its own reference voltages.

1. **Power first.** With a current limit of 200mA, repeat the R50 measurement.
   - Expect about 48mA on 5VA once the codec is running (CS4272 datasheet:
     45mA typ, p.17), plus the op-amps.
   - TP_5VA should read about 4.87–4.91V. Below 4.85V, swap R50 (see §10).
2. **I²C on the scope.** Probe SCL and SDA and trigger on SDA falling while SCL
   is high (the start condition). Write to address 0x10.
   - The first byte on the wire is 0x20: the address shifted left, plus a
     write bit of 0.
   - On the 9th clock the codec pulls SDA low. That is the ACK.
   - No ACK means the codec is not alive, not powered, or still held in reset.
3. **Open-drain lesson.** Zoom into an SDA edge.
   - The fall is sharp because a transistor pulls the line down.
   - The rise is a slow curve because only the 2.2kΩ pull-up pulls it back up.
   - Measure the 30%→70% rise time t. Bus capacitance C ≈ t / (0.85 × 2.2kΩ).
     Expect tens of pF.
4. **Reset rule.** Put channel 1 on codec NRST (R51) and channel 2 on SDA.
   - Confirm the write of 0x03 to register 0x07 lands **within 10ms** of NRST
     going high (datasheet p.27).
   - Miss that window and the codec starts in standalone mode and ignores I²C.
5. **I²S clocks.**
   - LRCK should be 48.000kHz. SCLK should be a fixed multiple of LRCK
     (64 × 48k = 3.072MHz with 32-bit slots).
   - Put LRCK and SDIN on the scope together and see where the data word
     starts relative to the LRCK edge: in I²S format it starts one SCLK
     later.
6. **Series termination.** Look at an MCLK edge at TP5 using the ground spring.
   Small overshoot or ringing is normal. The 22Ω resistors are there to keep
   it small. Compare with an edge at the STM32 end of R34 (pad 1).
7. **Reference voltages, multimeter.**
   - VCOM should be 0.48 × VA. Measure VA and VCOM and compute the ratio.
   - VBIAS should be VA / 2, set by the R4/R5 divider.
   - These two are the "fake grounds" that the audio swings around.

## Stage 4 — DAC → output (the op-amp course)

**Teaches:** differential signals, DC bias vs AC signal, AC coupling,
the virtual ground, inverting gain, headroom and clipping, frequency response.

Firmware: a 1kHz sine on channel A at **−20dBFS**. Scope DC-coupled unless
told otherwise.

Walk the signal from the codec to the connector. At each point note the DC level, the peak-to-peak amplitude and the phase:

| # | Probe | Expect | Lesson |
|---|---|---|---|
| a | AOUTA+ and AOUTA− | Each leg ≈ 2.35V DC with a sine on top. The two legs are mirror images (antiphase) | A differential signal is two copies, one flipped. Scope math A−B doubles the signal and cancels noise common to both |
| b | U7 pin 4 | One sine, about 1.13 × the A−B amplitude, sitting on a DC level | U7 turns two legs into one (differential → single-ended) and filters it |
| c | After C43 (R30 pad 1) | Same sine, but now centred on VBIAS (~2.45V) | A capacitor passes AC and blocks DC, so each side picks its own DC level |
| d | U4 pin 2 and pin 3 | **Both sit at VBIAS. Pin 2 shows almost no sine** | The virtual ground. Feedback drives the output until the − input equals the + input. This is the single most important op-amp idea |
| e | U4 pin 1 and pin 7 | Equal sines in antiphase, both centred on VBIAS | U4A inverts, U4B inverts again, so you get a balanced pair |
| f | J6 pins | Same sines, now centred on 0V | The output caps strip the DC; R52/R53 hold the DC at 0V |

**Headroom experiment (the clipping I keep mentioning).** Step the sine up through −20, −10, −6, −3, −2, −1 and 0dBFS. At each step log the peak voltage at U7 pin 4 and at U4 pin 1.
- With the scope's FFT on U4 pin 1, watch the 2nd and 3rd harmonics (2kHz and 3kHz). Note the level where they jump. That is the start of clipping, usually before you can see the flat tops.
- Compare with `context/shori.md` §6a: U7 should clip near −1dBFS and U4 near −1.5dBFS.
- The jump you see in the harmonics is the reason the firmware ceiling is −3dBFS.

**Frequency response.** At −10dBFS, sweep 20Hz, 50Hz, 100Hz, 1k, 5k, 10k, 15k
and 20kHz, and log the amplitude at J6. Plot in dB. The low end is set by
the coupling caps, the high end by U7's filter. This is your first Bode
plot.

**Stability.** Output a 1kHz square wave at −10dBFS. Look at U4 pin 1 with
and without the XLR cable plugged in. Overshoot or ringing on the edges is
the op-amp's stability margin made visible. The 50Ω resistors R48/R49 are
there to keep it small with the cable attached.

## Stage 5 — Input → ADC

**Teaches:** an op-amp's input common-mode range (measured, not taken on
trust), ADC calibration, noise floor and dynamic range, latency.

Set-up: function generator into AUDIO_IN+ at J4, and AUDIO_IN− at J4 tied to
GND. C41 blocks the DC, so this is safe. Firmware: send the ADC peak level
in dBFS over UART about 10 times a second.

1. **Bias.** Probe U3 pin 3, DC-coupled. You should see about 2.35V (VCOM
   through R22) with the generator's sine riding on it.
2. **Find the input limit yourself.**
   - Raise the generator amplitude slowly while watching U3 pin 1.
   - The **bottom** of the wave goes flat first, when pin 3 dips below about
     1.5V. That 1.5V is the OPA1692 datasheet limit, (V−) + 1.5V on p.5.
   - The top survives longer, because the upper limit is (V+) − 0.5V ≈ 4.4V.
   - Log the generator amplitude at which clipping starts. Expect about
     0.85V peak.
3. **Calibrate the ADC.** At a clean level, log the generator's volts and the
   dBFS the firmware reports. Work out what voltage 0dBFS would be. Compare
   with the datasheet's full scale of 1.13 × VA Vpp differential.
4. **Noise floor.**
   - Disconnect the generator and short both inputs to GND at J4.
   - Have the firmware compute the RMS of 48000 samples in dBFS.
   - The gap between 0dBFS and that number is the dynamic range of your whole
     input chain. Expect roughly 100dB or more.
   - The board is measuring itself.
5. **Latency.** Run the firmware loopback (ADC → DAC). Feed a 10Hz square
   wave in. Put the generator on scope channel 1 and J6 on channel 2. The
   time shift between the edges is your round-trip latency. Compare it with
   the buffer size: latency ≈ samples buffered / 48000.

## Stage 5b — Milestone: clean loopback through the UMC22

**Teaches:** a full measurement loop with a computer as the analyser.
Concepts: gain, THD, noise floor and latency, plus ground loops.

The UMC22 does two jobs here:
- **Source:** it plays test files out of its RCA outputs into J4.
- **Recorder:** it records J6 through its instrument input.

Every test is repeatable, and you can compare input and output in a DAW
(Audacity, REAPER).

```
PC ──USB── UMC22 RCA out (L) ──► J4  pin 1 (AUDIO_IN+)  = RCA centre
                                     pin 2 (AUDIO_IN−)  ─┐ link at the plug
                                     pin 3 (GND)        ─┴ = RCA shield
Shori J6 pin 1 (AUDIO_OUT+) ──► 1/4" TS tip    ─► UMC22 instrument input
Shori J6 pin 3 (GND)        ──► 1/4" TS sleeve
Shori J6 pin 2 (AUDIO_OUT−)     leave unconnected
```

Rules:
- **Phantom power (+48V) OFF.** Use the instrument input, not the XLR.
  Phantom would put 48V across C29/C53.
- UMC22 input gain at minimum. Start the PC output at −20dBFS.
- Scope J4 pin 1 first. Keep it **under 0.85V peak** (see Stage 5).

Firmware: copy ADC samples straight to the DAC. No processing, gain 1.

Tests:
1. **1kHz sine at −20dBFS.**
   - Record 10s. Compare the recorded level with the played level; that is
     the loop gain.
   - Run Audacity's *Analyze → Plot Spectrum*. Harmonics at 2k and 3k should
     be more than 80dB below the tone.
2. **Silence.** Play nothing and record 10s. Look at the noise floor and any
   lines at 50Hz, 100Hz, 150Hz…
   - Those lines are mains hum, usually a **ground loop**. The UMC22, the PC
     and Shori's power supply all share ground through several paths.
   - Try powering Shori from a battery or a floating bench supply and compare.
3. **Sweep 20Hz–20kHz.** Plot the spectrum of the recording; you should see a
   flat response with a gentle roll-off at the ends.
4. **Click track.** Record a click and measure the delay of the recorded
   click in samples. That is the round-trip latency of the UMC22 and Shori
   together. Measure the UMC22 alone with an RCA-to-instrument cable and
   subtract it.
5. **Real guitar.** Play a DI guitar track you recorded earlier through the
   UMC22. Record the loopback and listen for clicks, crackle and distortion.
   `context/shori.md` §11 lists what each sound means.

Guitar straight into J4 works electrically. The tip goes to pin 1, and the
sleeve to pins 2 and 3. But J4's input is about 10kΩ (R22/R23 to VCOM), and
a passive pickup wants about 1MΩ. The pickup will sound dull and quiet. That
loss is real, not a fault, and hearing it once is a good lesson. For usable
"raw data", put something with a buffered (low-impedance) output in front of
J4, such as a buffered pedal, a tuner, or Mae.

## Stage 6 — Mae and the guitar

1. Scope each leg of Mae's output separately (AUDIO_OUT+ and AUDIO_OUT− to GND)
   while playing as hard as you ever will. Log the peak.
   - Under ~0.85V peak per leg: nothing to do.
   - Over: add a shunt resistor to GND after R42/R43, or swap U3 for a
     rail-to-rail input op-amp (see `context/shori.md` §6a).
2. Mae's cable inverts polarity (§6). Check it on the scope with a pluck: the
   first swing should go the same way at Mae and at the ADC.
3. Then Session 4 in `context/shori.md`: the first guitar tone.
