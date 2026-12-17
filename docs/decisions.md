# Decisions log

One dated line per decision: what and why.

- 2026-11-30 — Shori: R46/C52 (U4B feedback) moved to pin 6; before this U4B had no feedback and AUDIO_OUT− would have jammed at a rail.
- 2026-11-30 — Shori: removed R16/R17 (1kΩ on AOUTB±) and R32/R33 (1kΩ on MUTEC); they loaded codec outputs beyond spec (3kΩ min load, 3mA MUTEC drive) and cost ~15mA on 5VA.
- 2026-11-30 — Shori: removed R31 (47kΩ on CODEC_DAC_OUT) so U4A's output sits centred on VBIAS for symmetric headroom.
- 2026-11-30 — Shori: added R52/R53 100kΩ to GND on AUDIO_OUT± to give the output cable a DC reference (no power-up thump).
- 2026-11-30 — Shori: VREF+ moved to 3.3VA because VREF+ must not exceed VDDA.
- 2026-11-30 — Shori: kept R50 at 4.7Ω; real 5VA load is ~48mA (CS4272 datasheet 45mA typ), giving VA ≈ 4.9V. Drop to 2.2–3.3Ω only if VA measures below 4.85V.
- 2026-11-30 — Shori: kept 22Ω I²S series resistors; 22–33Ω is the normal source-termination range for these short traces.
- 2026-11-30 — Shori: crystal load caps C13/C14 to be fitted as 15pF (crystal C_L = 12pF; 15pF/2 + ~3–5pF stray ≈ 12pF).
- 2026-11-30 — Shori: keeping X7R ceramics for signal coupling caps (no room for electrolytics); swap to leaded electrolytics on the pads only if distortion measurements call for it.
- 2026-11-30 — Shori: BOOT0 jumper on SW1 always fitted instead of adding a pull-down; bodge a 10kΩ to GND if it causes trouble.
- 2026-11-30 — Shori: DSP output ceiling −3dBFS, because U7/U4 clip within ~1–1.5dB of DAC full scale on the 4.9V rail.
- 2026-12-01 — Shori: R6/R7 aux summing resistors set to 20kΩ (aux gain 0.5) so a loud phone plus a hot DSP output can't clip U4.
- 2026-12-01 — Shori: ESD diodes U9–U12 moved directly onto the connector pins with the 100Ω in series after them, so the TVS clamps at the connector instead of behind a resistor.
- 2026-12-01 — Shori: first loopback milestone uses the UMC22 as both source (RCA out → J4) and recorder (J6 → instrument input), instead of plugging a passive guitar straight into J4's ~10kΩ input.
