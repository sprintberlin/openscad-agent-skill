---
name: openscad-agent-skill
description: "Model, modify and verify 2D and 3D parts with OpenSCAD; export STL, SVG, DXF or PNG."
---

# OpenSCAD modeling

## Constants rules (mandatory for every design)

- Every dimension, angle, radius, clearance, count and switch is a named constant. No magic numbers in the geometry code; only structural numbers (0, 1, 2 for halves, 90/180 for axes) may stay inline.
- All constants sit at the top of the file, before any module, grouped in Customizer sections `/* [Name] */` in this order: output (`part`), measured inputs, printer, design, features, construction limits, test, then `/* [Hidden] */` for derived values.
- Names and comments are in English. Name by meaning, not by value (`notch_flank`, not `angle2`).
- Every constant has a comment with purpose and unit in the form `// what it does [unit]`. Mark the origin of the value in the comment when it is not obvious: `measured`, `ESTIMATED` (needs verification), or `derived`. Add the reason for non-obvious values and the changed default of a version (`v5: 9`).
- Derived values are expressions of other constants under `/* [Hidden] */`, never retyped numbers. Printer-based values come from `nozzle`, `layer`, `*_lines`, `*_layers`: a 1.2 mm wall is `wall_lines * nozzle`, not `1.2`.
- Features that can be dropped get an enable switch (`notch_enable`, `roof_slope`) so older versions stay reproducible; note the command line to get back to the previous version in the header.
- Each invalid combination has an `assert()` with a readable message. Test at least one limit by overriding with `-D`.
- After a refactor to constants the geometry must stay identical: export the STL before and after and compare bounding box and volume.
- Document every constant group in the design `README.md` only by reference to the file header; do not copy tables that can go stale.

## Workflow

1. Write a parametric `.scad` model. Check OpenSCAD output for errors and relevant warnings. Parametrize as much as sensible: every dimension that may change (tilt angle, wall thickness, bend and corner radii, clearances, slot sizes, lengths) is a named variable with a default and a unit comment at the top (Customizer sections `/* [Name] */`). Derive dependent values from them. Changing a variable alone must be enough to adapt the part. Add `assert()` for invalid combinations. Round all corners and edges by default (rectangles via hull of circles, free plate corners and outer edges), with the radii as variables so they can be tuned or set small; avoid sharp corners. For printed parts offer a `part` switch (print orientation vs. use orientation).
2. Export with `openscad -o part.stl part.scad` (3D), `openscad -o part.svg part.scad` or `openscad -o part.dxf part.scad` (2D). Overrides: `-D name=value`.
3. Render and visually inspect views appropriate to the geometry; correct and repeat. Example:
   ```sh
   openscad -o iso.png --imgsize=1200,900 --viewall --autocenter --camera=0,0,0,55,0,25,300 part.scad
   ```
   Camera rotations: top `0,0,0`, front `90,0,0`, side `90,0,90`, iso `55,0,25`; seven values are translation, rotation in degrees, distance.
4. Check dimensions against the requirements. On versions supporting it, use `--summary=bounding-box` on export. For an optional STL edge, bounding-box and volume check, run `python <skill-dir>/scripts/check_stl.py part.stl`; add `--expect-size X,Y,Z` when known. An edge check alone does not prove a mesh valid.
5. Document and push after every iteration, not only at the end. Each design lives in its own folder with `part.scad`, `export/`, `views/`, user `photos/` and a `README.md` holding the concept, a measurement table (each value marked measured, estimated or derived), files, checks, print settings, version history and open items. Commit and push after each change.
6. Report what was checked and any limitations. When a user measurement is ambiguous (which gap, which direction), re-read the photos and state the assignment; ask only if the photos do not settle it.

References, relative to the skill directory: `references/install.md`, `references/syntax.md`, `references/patterns-2d.md`, `references/patterns-3d.md`, `references/libraries.md`, `references/pitfalls.md`.
