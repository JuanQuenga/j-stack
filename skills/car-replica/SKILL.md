---
name: car-replica
description: Builds an accurate, photorealistic 3D replica of a real car from photographs using the autometrology toolkit, with solved cameras, parametric geometry and side-by-side comparison rounds. Use when the user asks to model, replicate or reconstruct a specific car (year, make, model, trim) in 3D, or mentions autometrology, car photogrammetry or a car GLB.
---

# Car replica

Build editable geometry that matches real photos when rendered from the same cameras. The likeness has to come from the geometry. Never paste photos onto the model as textures or billboards.

## Setup

1. Confirm the car (year, make, model, trim) and where the photos come from: a folder the user gives, or real photos you find.
2. Clone and install the toolkit, then read its `SKILL.md` and `docs/your-car.md` in full. Follow that workflow.
   ```sh
   git clone https://github.com/JuanQuenga/autometrology.git
   cd autometrology && python -m venv .venv && . .venv/bin/activate
   python -m pip install -e '.[ray]'
   ```
3. Run the README's Chrysler example once to prove the commands work here. Blender is needed for renders and Python 3.10+ for the CLI.

## References

- One stock, unmodified car is the main reference. Keep other cars' galleries separate and use them only as checks: trim and model years differ.
- Cover every angle: front, rear, profile, all four 3/4 views, and close-ups of lamps, grille, wheels and arches.
- Photos of loose factory parts (a bare bumper, a fender) are the best evidence for surface shape.
- Record the factory dimensions: length, width, height, wheelbase, front and rear track, tire sizes, wheel diameter.

## Order of work

- [ ] **Cameras first.** Fit them with `board` and `calibrate`, anchored to wheelbase, track and rim size. Keep five clicked points out of the fit as checks. Show the user the projected rims on the photos before building any panels.
- [ ] **Parametric geometry.** Build it as code (Python, exported to GLB) so proportions change with numbers. No raw photogrammetry meshes.
- [ ] **One area at a time:** stance and overall body, roof and glass, hood and fenders, bumpers and lamps, wheels and brakes, then trim. Don't polish details while proportions are wrong.
- [ ] **Character lines as continuous 3D curves.** Trace the shoulder line, arch edges and hood seams across several photos, then build surfaces from those curves. A line along the door often runs past the wheel arch into the bumper, so follow it to its end.

## Every round

1. Render from every solved camera in Blender. Save side-by-side and overlay images to `./compare/roundN/`.
2. List the five biggest mismatches like a car designer, in this order: proportions, silhouette, surfaces, details, materials. Fix the biggest first.
3. Check reflections under studio and zebra-stripe lighting. Wavy reflections mean a bad surface: rebuild it instead of stacking correction layers on top.
4. Use depth estimates (Depth Pro and similar) only for broad shape. They smooth out creases and moldings.
5. Log scores and what changed to `./compare/scores.md`.

Areas that usually fail: the rear end, wheel arches and stance, glass shape, the fender-to-headlamp corner, and light signatures.

## Finish

Stop when the model holds up side by side from every angle. Deliver:

- the `.glb` and the source scripts
- the comparison gallery
- the `autometrology verify` report
- the offline viewer (`autometrology viewer`)

Keep reference photos local unless their license allows sharing. Credit autometrology as its `CREDITS.md` requires.

## Worked example

The 2010 Chrysler 300C SRT8 built this way: https://github.com/JuanQuenga/chrysler-300c-srt8
