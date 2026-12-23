---
name: car-replica
description: "Build an accurate, photorealistic 3D replica of a real car from photographs: solve the cameras, build parametric geometry from shared character curves, and regress every view each round until it holds up side by side. Use when asked to model, replicate, reconstruct or 3D-print a specific car (year, make, model, trim), or when a car GLB, autometrology or photo-matched car modeling comes up."
---

# Car Replica

The geometry carries the likeness. Every claim about shape has to survive a render from the photo's own solved camera, set next to that photo.

**Why:** A car looks right from one angle long before it is right. Silhouettes hide flat doors, dropped creases and missing wheels; a single good view hides a broken neighbor. Only the same model, in every calibrated camera at once, exposes those errors.

This skill runs the campaign. The **autometrology** skill holds the measuring method; load it first. If it is not installed, read `SKILL.md` from https://github.com/JuanQuenga/autometrology and install the CLI (`python -m pip install -e '.[ray]'` in a clone). Blender is required for renders.

## Pin the specimen before collecting anything

- Name one physical car: year, make, model, trim, paint. Use the user's photos if they have any (one walkaround of one car beats any web gallery).
- Look up the factory dimensions: length, width, height, wheelbase, both tracks, tire sizes, rim diameter. These anchor the scale.
- Cover every angle (front, rear, both profiles, all four 3/4 views) plus close-ups of lamps, grille, arches and wheels.
- Gather photos of loose factory parts (a bare fascia, a fender on a shelf). They show sections and returns that an assembled car hides.
- Keep other cars in separate galleries, used only as checks. Trim and model years differ (another car's badge sat 240 mm further forward than ours; moving the camera to match it would have broken the door).
- Never use AI-generated or rendered images as metric references. They invent seams and drift proportions between angles.

## Freeze the cameras before any geometry

1. Fit cameras with autometrology `board` → `calibrate` → `overlay`, anchored to wheelbase, track and rim radius.
2. Hold out at least five clicked points from the fit, and check them after it.
3. Show the user the projected rims on the photos and get a yes before building panels (a bad camera makes every later surface wrong in a way that looks like a modeling error).
4. Version the calibration. If it changes, re-run everything derived from it.

## Build from curves, not corrections

- Write the body as code (Python, exported to GLB) so proportions move with numbers. Don't ship raw photogrammetry meshes or image-to-3D output; a CAD app is optional.
- Order: stance and main volumes → roof and glass → hood and fenders → bumpers and lamps → wheels and brakes → trim. Don't polish detail while proportions are wrong.
- Trace each character line (shoulder, arch crowns, hood seams) as one continuous 3D curve across several calibrated views, then loft surfaces from it. Follow each line to its real end: a door shoulder line often runs past the arch into the bumper.
- When a surface reflects wrong, rebuild it from curves. Never stack a correction layer fitted to glints or depth on top (those layers wrinkle, and every layer above inherits the wrinkle).
- Depth estimators give broad crown and taper only. They flatten creases and moldings.

## Regress every view, every round

1. Render every solved camera in Blender under matched lighting. Write side-by-sides and 50% overlays to `compare/roundN/`.
2. Critique like a car designer: the five worst mismatches, ranked proportions → silhouette → surfaces → details → materials. Circle them on the image.
3. Fix the worst first. Revert any change that improves one view by breaking another.
4. Check reflections in a black studio with zebra stripes. Smooth flow is the bar for surface quality; a good silhouette is not.
5. Append scores and the change to `compare/scores.md` (format in `references/round-review.md`).

Keep a full rebuild plus one render under a minute or so. A slow loop gets fewer rounds, and the number of rounds is what drives quality.

## Finish with artifacts, not a summary

Stop when every view holds up side by side, and say which areas remain inferred rather than observed. Deliver the `.glb` and source scripts, the comparison gallery, the `autometrology verify` report and the offline `viewer` HTML.

Keep reference photos local unless their license allows redistribution. Credit autometrology as its `CREDITS.md` requires.

Failure modes from the 2010 Chrysler 300C SRT8 build, with numbers: `references/lessons.md`. Worked example: https://github.com/JuanQuenga/chrysler-300c-srt8
