# Project Fulcrum Baseline Manifest — FUL-BL-A

Baseline: **FUL-BL-A**  
Captured design state: **Rev AX pre-release carrier state**

## Purpose
This is the restart/configuration-control baseline for Project Fulcrum. It exists to prevent geometry drift, undocumented reversals and loss of design rationale.

## Authority order
If documents conflict, use:
1. `docs/decisions/FUL_DECISION_REGISTER.md`
2. `docs/requirements/FUL_REQUIREMENTS.md`
3. `docs/design/FUL_DESIGN_BASIS.md`
4. `docs/baseline/FUL_OPEN_ITEMS.md`
5. controlled drawing artefacts under `cad/baseline/`
6. superseded/intermediate studies and reference material

## Baseline design artefacts
- Rev AX carrier pre-release master PDF
- Rev AX editable DXF

Rev AX is **not** a CNC release. It is the controlled development state from which final release work proceeds.

## Restart sequence
Read:
1. this manifest;
2. decision register;
3. requirements;
4. design basis;
5. open-items register;
6. Rev AX PDF/DXF.

## Protected rules
- carrier and armboard share one nominal XY perimeter;
- only A/B 2 mm tabs may protrude;
- A/B are rear TD124 M5 thumbwheel axes;
- A–B = 255.0 mm;
- 9c spindle-to-pivot = 212.0 mm fixed;
- common U triangle = 156 / 166 / 304 mm;
- primary board uses same profile rotated 90° clockwise;
- A/B tabs register but are not the main structural support.

Any change requires an explicit decision-register entry and baseline revision.
