# Project Fulcrum Mechanical Release Plan — FUL-MRP-A

Status: Development work package
Branch: `feature/fulcrum-mechanical-release`
Baseline authority: FUL-BL-A

## Protected geometry — do not move

- carrier and birch armboard share one nominal XY perimeter;
- only local A/B 2 mm tabs may protrude;
- A/B are rear TD124 M5 thumbwheel axes;
- A–B = 255.0 mm;
- 9c spindle-to-pivot = 212.0 mm fixed;
- common U triangle = 156 / 166 / 304 mm;
- primary armboard uses the common profile rotated 90° clockwise;
- A/B tabs register but are not the main structural load path.

## Release sequence

1. Measure plinth thickness beneath F1–F5.
2. Verify A/B casting-recess clearance.
3. Select 10 vs 11 mm carrier from cost, VTA, countersink residual thickness and wheel clearance.
4. Select exact F screw and pilot.
5. Re-run F1–F5 clearances without enlarging the carrier.
6. Finalise service-pocket XY against actual plinth, 9c underside, cabling and representative future arms.
7. Trim A/B local tab geometry to the real recess without moving A/B axes.
8. Perform 1:1 physical fit.
9. Issue supplier STEP/DXF/PDF, armboard drawing, pocket drawing, BOM and installation sequence.

Any conflict with a protected rule is a release failure, not permission to silently move the global geometry.
