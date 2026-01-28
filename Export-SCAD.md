# ExportSCAD

## Development Log

The initial commit unfortunately comprises a lot of changes at once, being:

Writer with indenting
Detect custom labels and add comments if so
Prefer transform/rotate to multimatrix
Number formatting and precision limits for legibility
Fix Placement of boolean operations
Fix Extrusion of RegularPolygon (I think...)
Refactors/formatting
### 28/01/26 
* Add support for missing Torus parameters
* Add support for missing Extrusion parameters
* For sketches:
* > Add support for extrusion of nested (solid-hole-solid-...) wires
* > Add discretization of non-circle, non-ellipse curves
* > Detect wires that form rotated rectangles and export them as such
Fix ellipse rotation