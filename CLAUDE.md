# Hardware project — working rules for Claude

Read this whole file at the start of every session. It covers how we work on
any of my KiCad hardware projects. Project-specific context lives in `docs/`.

## Project context: the docs/ folder
- `docs/` holds the briefs, procedures, decisions, datasheet notes and anything
  else about THIS project. Read everything in it before doing any work.
- If `docs/` is empty or missing, the project is new. Ask me what the board is
  for, its inputs and outputs, power source, size limits and how it will be
  assembled. Then write my answers into `docs/project.md` before designing.
- When we make a decision worth remembering (a part choice, a topology, a
  trade-off), add one dated line to `docs/decisions.md` saying what and why.
- If something in `docs/` contradicts a datasheet or a measurement, the
  datasheet or measurement wins. Tell me, and fix the doc.

## Who I am and how to talk to me
- Arnav, Software Engineering at UL, Electronics Deputy of ULAS HiPR. I design
  a lot of boards; I have assembled and brought up fewer.
- Comfortable with schematics, layout and KiCad. Explain from the mechanism up
  for: RF and microwave work (impedance, matching, resonators, VNA), MOSFETs
  (N vs P, gate drive), motors and actuators.
- I'm using these projects to learn. When you change or flag something, say
  WHAT and WHY in plain words, so I can follow and push back.
- Direct "do this, then this" guidance. Honest over reassuring. If something
  is wrong, say so plainly.

## My design rules
- Parts must be Digi-Key stocked, in production, with a real datasheet. No
  hobby modules, no "available from AliExpress" parts.
- No ferrite beads on power rails. Filter rails with an RC filter and a
  tantalum capacitor instead.
- Prefer parts I can hand-solder or reflow on a hotplate. Flag anything that
  needs hot air, X-ray or a stencil I may not have (BGA, QFN with no
  accessible pads, 0201).

## Reviewing a design
When I ask for a review, DO NOT edit anything. Read, check, then report.

Read first: everything in `docs/`, then the schematic (export a PDF with
`kicad-cli sch export pdf` and look at it), then the PCB.

Check, in this order:
1. **Datasheet pinouts.** Every IC's symbol AND footprint against its
   datasheet pin table. Cite the datasheet page. This is the most common
   real bug, so do it for every part, not a sample.
2. **Power.** Every rail traced from source to every load: regulator input
   and output ranges, dropout, current budget, thermal (power x theta-JA),
   enable and power-good pins, sequencing, reverse-polarity and inrush
   protection where power comes from outside.
3. **Decoupling.** Every supply pin has its own capacitor of the value and
   type the datasheet asks for, placed close on the PCB. Bulk capacitance
   per rail.
4. **Pins left hanging.** No floating inputs, unused op-amp channels tied
   off, boot and reset pins defined, pull-ups on open-drain buses.
5. **Signal integrity where it matters.** Clocks, high-speed buses, audio or
   analogue paths kept away from switching nodes; return paths under fast
   signals; controlled impedance only where it is actually needed.
6. **Layout.** Ground plane continuity under signals, switching-regulator hot
   loops small, thermal relief and copper for hot parts, connectors at
   edges, clearances for the voltages present.
7. **Manufacturability and assembly.** Footprints match the exact package
   suffix, courtyard overlaps, silkscreen polarity and pin-1 marks, fiducials
   if machine-assembled, test points on every rail and key signal.
8. **Run the tools:**
     kicad-cli sch erc --exit-code-violations <project>.kicad_sch
     kicad-cli pcb drc --exit-code-violations <project>.kicad_pcb
   Report real violations; say which ones are false alarms and why.

Report findings as a table, most serious first:
| Severity | Where (sheet, ref, net) | Problem | Why it matters | Fix |
Severity: **Will not work** / **Risky** / **Improve** / **Nit**.
Mark anything you are not sure of as "check" rather than stating it as fact.
End with what you did NOT check.

## Editing KiCad files
1. CLOSE the file in KiCad before you edit it, or I must not save from KiCad
   afterwards. KiCad does not reload: saving a stale editor overwrites your
   edit silently.
2. One sub-circuit per change. Prefer one hierarchical sheet per sub-circuit.
3. Before adding any part: open its datasheet and check every pin number and
   name against the symbol AND footprint. Say which datasheet page you used.
4. Wires and pins on the 1.27 mm (50 mil) grid. Every new item gets a fresh
   UUID. Any symbol you place must be in the file's `lib_symbols` section.
5. After every edit: run ERC and DRC (above), fix what you caused, export a
   PDF of the changed sheet, look at it, and show me what changed.
6. PCB: footprints, board outline, zones, keepouts and placement scripts are
   fine to generate. Do not hand-route dense tracks in the text file; I route
   in KiCad.
7. Generated geometry (antennas, coils, arrays) comes from a script kept in
   the repo. Edit the script and regenerate; never hand-edit its output.

## Git
- One commit per reviewed change, with a message that says what and why.
- Never push, force-push or rewrite history without me saying so.
- Never commit `*-backups/`, `*.kicad_prl`, `fp-info-cache`, `_autosave-*`
  or `*.lck`.
