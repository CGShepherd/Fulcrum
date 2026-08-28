# Project Fulcrum

Project Fulcrum is the mechanical interface system for adding an interchangeable secondary tonearm installation to a Thorens TD124 Mk II plinth while preserving the existing primary FT-3 installation.

The project comprises a permanent aluminium carrier, interchangeable birch-plywood armboards, registration to the two rear TD124 M5 adjustment/thumbwheel axes, a generic left-side service aperture and CNC plinth pocket, permanent carrier-to-plinth fixing, and tonearm-specific removable armboards beginning with the Pro-Ject 9c.

## Baseline

The initial configuration-controlled baseline is **FUL-BL-A**. It captures the design state at the end of Rev AX development and separates protected/controlled geometry from working geometry and open release items.

## Repository structure

- `docs/baseline/` — baseline manifest and restart information
- `docs/decisions/` — engineering decision register
- `docs/design/` — design basis
- `docs/requirements/` — requirements and constraints
- `cad/baseline/` — controlled baseline drawing artefacts
- `reference/` — non-authoritative source/reference material

## Change control

Protected geometry shall not be changed merely to improve a drawing or accommodate a downstream feature. Any change to a protected design rule requires an explicit decision-register entry and baseline revision.

In particular, a drawing showing the full-thickness aluminium carrier outside the birch armboard nominal XY perimeter is a drawing error unless an explicit superseding decision has been recorded.
