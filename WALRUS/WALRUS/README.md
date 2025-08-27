# 8×8 Rover Chassis — Box Frame with Coilover Trailing Arms

An 8‑wheel rover chassis concept: welded box‑section spaceframe with a compact trailing‑arm suspension and coilover dampers on each wheel.

![Render](docs/images/rover_render.png)

> **What to review quickly**
> 1) Open `cad/neutral/Rover_8x8_Frame.step`.  
> 2) Check `cad/drawings/` for frame cut list & brackets (when added).

## Overview
The layout explores a rigid rectangular spaceframe, a sloped front for approach angle, and per‑wheel trailing arms with a single coilover for simplicity and easy tuning. Intended as a clean base for drivetrain, battery and sensor packaging.

## What’s in this repo
```
/cad/native/      Rover_8x8_Frame_v1.f3z   # Fusion archive
/cad/neutral/     Rover_8x8_Frame.step     # Neutral format
/cad/drawings/    *.pdf                     # Frame drawings (optional)
/docs/images/     rover_render.png
```

## Highlights
- **Spaceframe**: box‑section members with diagonal bracing for torsional stiffness.
- **Suspension concept**: short **trailing‑arm** per wheel with a single coilover.
- **Serviceability**: outboard damper mounts and clear interior bays.
- **Manufacturable**: tab‑and‑slot or cut‑and‑weld friendly.

## Roadmap
- Wheel hubs & steering knuckle study
- Parametric spring length & motion ratio
- FEA pass on frame rails
- Packaging study for drivetrain & battery

## License
Add a LICENSE file (MIT or CERN OHL‑P are common).