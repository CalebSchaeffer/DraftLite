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

### Export workspace

Click Export for a live preview and global toggles for all labels and notes, dimensions, segment angles, object colors, fills, and grid. Export is independent of the canvas zoom and selection.

- **PDF:** directly generated vector PDF, with Letter/A4/A3, portrait or landscape, margins, optional title and scale, fit-to-page or actual 1:1. Oversized 1:1 drawings are flagged rather than clipped. For physical 1:1 output, print the resulting PDF at actual size. PDF uses built-in Helvetica/WinAnsi; characters outside that character set are substituted.
- **SVG:** true millimeter-sized vector geometry and optional annotations.
- **DXF:** native millimeter geometry, true-color outlines, optional text labels and dimension/angle annotations as line and text entities on LABELS and DIMENSIONS layers. Fills and grid are not exported to DXF.
- **PNG:** raster illustration, with 1600/3000/4500 px longest-side settings.
- **JSON:** complete editable project, always retains every object and its settings.

On devices with native file sharing support, the export dialog also offers Share for PDF, SVG, DXF and JSON.

### iPad / Apple Pencil

Use the same HTML file served over HTTPS in Safari (opening downloaded HTML from the Files preview is not guaranteed to execute JavaScript). The layout detects touch devices; use Drawing settings → Interface to switch between Automatic, Desktop and Touch/iPad manually.

- Large tool buttons, collapsible inspector, touch-accessible Finish, Close shape, Cancel, Files and Multi-select controls.
- **Auto input:** finger drawing until a Pencil is detected, after which finger gestures navigate. Choose Pencil draws or Finger draws to override.
- Apple Pencil: tap corners or drag to make lines, rectangles, circles and regular polygons. Polylines are precise point-by-point taps. Pen pressure is not used to change CAD geometry.
- Two fingers pan and pinch to zoom; in Pencil mode a single finger pans. Touch input is ignored while the Pencil is active to reduce accidental palm input.
- Tap Multi-select, then tap objects; tap Done selecting, then drag with the Pencil or with a finger in Finger draws mode. The inspector allows exact editing of selected geometry.
- Touch/Pencil handlers have been tested with simulated pointer sequences; physical iPad/Safari testing remains necessary.

DraftLite is intentionally not a full parametric CAD system. Dimensions directly edit the selected geometry; separate objects do not maintain persistent constraints between each other. Editing an open polyline segment moves downstream vertices to preserve subsequent segment geometry; editing the final closing segment moves its first vertex.

## Shortcuts

V select · L line · R rectangle · C circle · P polyline · G polygon · T text · H pan · Enter finish polyline · Esc cancel · Space + drag pan · scroll zoom · Shift angle snapping · Ctrl+Z undo · Ctrl+Shift+Z redo · Ctrl+D duplicate · Delete delete · Ctrl+S save project.

## Implementation

A single dependency-free HTML file with SVG rendering and a millimeter-based JavaScript geometry model.
