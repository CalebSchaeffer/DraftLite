# DraftLite

A lightweight 2D engineering sketchbook: easier than conventional CAD, more accurate than paper.

## Run it

Download `index.html` and open it in a modern web browser. No server, dependencies, build step, sign-in or internet connection is required. Alternatively, serve the file from any static web host.

## Sketch a part

1. Choose a drawing tool and click to place the geometry.
2. Select a shape and edit its exact measurements in the Inspector. Dimensions are in millimeters by default; inches and centimeters are available.
3. Double-click a displayed dimension to edit its value. Use Grid, Endpoint and Orthogonal snapping for accurate placement.
4. Save as JSON to reopen the editable project later. The last sketch is also automatically saved locally when the browser permits local storage.

### Tools

- Select, drag/move, line, rectangle (with rounded corners), circle, polyline, regular polygon and text notes.
- Edit lengths, angles, width, height, diameters, radii, positions, individual polyline vertices and segment lengths after drawing.
- Undo/redo, duplicate, delete, pan, zoom and fit.
- Shift-click to add/remove objects from a selection; drag from blank canvas to box-select; Ctrl+A or Select all selects the entire sketch. Drag any selected object to move all selected geometry together or enter the selection X/Y position. Multi-selection is temporary, not a persistent group.
- Lines and polyline segments support horizontal, vertical, orthogonal and exact-angle drawing modes. Angles can be measured counterclockwise from +X or +Y. Near-axis drawing snaps automatically; locked directions can intersect existing edges exactly. After drawing, edit each segment length or angle, or click Horizontal/Vertical. Changing a segment's angle preserves its length and shifts downstream vertices; a closed polyline's closing geometry can change.
- Moving objects snaps matching edges or centers independently on each axis, with temporary alignment guides. Hold Alt while dragging to bypass snapping.
- Select an object and expand **Align to another object** to choose a reference, inspect signed clearances, center the object, or position its edges with exact gaps. These are one-time alignments, not persistent parametric constraints.
- Per-object outline colors, custom colors and optional translucent fills for closed shapes.
- Attached shape labels with editable position and text size; labels follow geometry when moved or resized.
- Light and dark modes; the moon/sun control switches themes and remembers the preference locally.

### Exports

- **JSON:** editable DraftLite project.
- **DXF:** millimeter geometry for CAD exchange (lines, circles, polylines, arcs and text), with true-color outlines and text labels. Translucent fills are not exported to DXF.
- **SVG:** millimeter-sized vector geometry with colors, fills and labels.
- **PNG:** raster illustration of the colored geometry and labels.
- **PDF / Print:** dimensioned drawing through the browser’s print dialog. The print output is fit to page, not guaranteed 1:1.

DraftLite is intentionally not a full parametric CAD system. Dimensions directly edit the selected geometry; separate objects do not maintain persistent constraints between each other. Editing an open polyline segment moves downstream vertices to preserve subsequent segment geometry; editing the final closing segment moves its first vertex.

## Shortcuts

V select · L line · R rectangle · C circle · P polyline · G polygon · T text · H pan · Enter finish polyline · Esc cancel · Space + drag pan · scroll zoom · Shift angle snapping · Ctrl+Z undo · Ctrl+Shift+Z redo · Ctrl+D duplicate · Delete delete · Ctrl+S save project.

## Implementation

A single dependency-free HTML file with SVG rendering and a millimeter-based JavaScript geometry model.
