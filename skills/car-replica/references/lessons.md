# Lessons from the Chrysler 300C SRT8 build

Each entry is a mistake the build actually made or nearly made, what exposed it, and the rule it left behind.

| Symptom | Cause | Rule |
|---|---|---|
| Pure Three.js body read boxy; Blender loft had gaps at the bumper joins | Neither carried proportions as numbers | Build parametrically in code. It won by round 2; use Three.js only as the viewer |
| SolidCraft file held 798 bodies, 794 of them imported meshes | The CAD app added nothing the Python pipeline lacked | A CAD tool is optional. Don't let the user's tool choice dictate the method |
| Silver car's badge 65.5 px from the model's | A different car, with different trim and an unconfirmed year | Keep other specimens as checks only. Never move a camera to fit a trim difference |
| Depth Pro turned the front door inward 19.1 mm; rays through the mesh gave 53.4 mm | Monocular depth smooths sections and moldings (median error about 38 mm on the profile) | Use depth for broad crown and taper; take sections from triangulated curves |
| Front fender looked like crumpled foil | A correction layer fitted to specular glints rippled the surface, and every later layer inherited it | Replace the surface; don't smooth or stack fixes on it |
| No crease ran ahead of the front wheel | The master shoulder curve stopped at the headlamp | Trace each character line to its true end, through the arch and into the bumper |
| Visible seam where fender met hood | Sampling grid was too coarse where the fender runs nearly flat | Sample by square root of depth near flat seams, and invert lofts exactly |
| Ribs pinched beside the lamp | A rib fan was converging at too shallow an angle | Build tight corners directly and blend into ribs further back |
| Silhouette agreed 96.8% while the roof and nose were wrong | A global score averages thin errors away | Read signed per-zone errors and the overlays, not one number |
| 46 of 51 photo comparisons couldn't be published | Redistribution rights were unknown | Keep unlicensed photos local from day one; publish only licensed views |

## Speed

The full rebuild took about 19 s and one matched render about 12 s. That speed is what made 9+ rounds of 130+ matched views practical. If the loop slows, profile it before modeling more.
