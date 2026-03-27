### Core mxGraph Shapes

These shapes are defined in the mxGraph core library:

| shape= value | Description | Notes |
|---|---|---|
| `rectangle` | Rectangle (default) | Also the default if no shape specified |
| `ellipse` | Oval / ellipse | Use `aspect=fixed` for circle |
| `rhombus` | Diamond | Use `perimeter=rhombusPerimeter` |
| `triangle` | Triangle | Use `perimeter=trianglePerimeter` |
| `hexagon` | Hexagon | Use `perimeter=hexagonPerimeter2` |
| `cloud` | Cloud |  |
| `cylinder` | 3D Cylinder |  |
| `line` | Horizontal line |  |
| `arrow` | Block arrow |  |
| `arrowConnector` | Arrow-shaped connector |  |
| `doubleEllipse` | Double-bordered ellipse |  |
| `image` | Image container | Requires `image=<url>` |
| `label` | Rectangle with icon area | Default vertex shape |
| `swimlane` | Container with header bar | Use `startSize` for header height |
| `actor` | Actor (stick figure outline) |  |
| `connector` | Edge connector | Default edge shape |


### Extended Shapes (draw.io Shapes.js)

These are registered via `mxCellRenderer.registerShape()`:

| shape= value | Description |
|---|---|
| `cube` | 3D cube |
| `isoCube` | Isometric cube |
| `isoCube2` | Isometric cube (variant 2) |
| `isoRectangle` | Isometric rectangle |
| `cylinder2` | Cylinder (variant 2, configurable) |
| `cylinder3` | Cylinder (variant 3) |
| `datastore` | Cylindrical data store |
| `note` | Sticky note |
| `note2` | Note (variant 2) |
| `document` | Document page with curled bottom |
| `folder` | Folder icon |
| `card` | Card with cut corner |
| `tape` | Punched tape |
| `tapeData` | Tape data storage |
| `process` | Process box (double-sided borders) |
| `process2` | Same as process |
| `step` | Step/chevron arrow |
| `plus` | Plus sign |
| `ext` | Extended rectangle (supports `double=1`) |
| `callout` | Speech bubble |
| `parallelogram` | Parallelogram (use `perimeter=parallelogramPerimeter`) |
| `trapezoid` | Trapezoid (use `perimeter=trapezoidPerimeter`) |
| `curlyBracket` | Curly bracket |
| `switch` | Networking switch shape |
| `transparent` | Invisible shape |
| `message` | Envelope/message |
| `corner` | L-shaped corner |
| `crossbar` | Cross bar |
| `tee` | T-shaped connector |
| `singleArrow` | Single arrow |
| `doubleArrow` | Double-headed arrow |
| `flexArrow` | Flexible arrow |
| `wire` | Wire connector |
| `waypoint` | Waypoint marker |
| `manualInput` | Manual input (flowchart) |
| `internalStorage` | Internal storage (flowchart) |
| `dataStorage` | Data storage (flowchart) |
| `loopLimit` | Loop limit (flowchart) |
| `offPageConnector` | Off-page connector |
| `delay` | Delay shape |
| `display` | Display device |
| `or` | OR gate |
| `orEllipse` | OR ellipse |
| `xor` | XOR gate |
| `sumEllipse` | Sum/sigma ellipse |
| `sortShape` | Sort shape |
| `collate` | Collate shape |
| `cross` | Cross / X shape |
| `dimension` | Dimension line |
| `partialRectangle` | Rectangle with configurable borders |
| `lineEllipse` | Line with ellipse |
| `link` | Link / chain shape |
| `pipe` | Pipe connector |
| `zigzag` | Zigzag connector |
| `filledEdge` | Filled edge connector |
| `table` | Table container |
| `tableRow` | Table row |
| `tableLine` | Table line |
| `rect2` | Alternative rectangle |


### UML Shapes

| shape= value | Description |
|---|---|
| `umlActor` | UML stick figure |
| `umlBoundary` | UML boundary |
| `umlEntity` | UML entity |
| `umlDestroy` | UML destruction mark |
| `umlControl` | UML control |
| `umlLifeline` | UML lifeline |
| `umlFrame` | UML frame |
| `umlState` | UML state (use `perimeter=mxPerimeter.StatePerimeter`) |
| `lollipop` | UML provided interface |
| `requires` | UML required interface |
| `requiredInterface` | UML required interface (arc) |
| `providedRequiredInterface` | UML assembly connector |
| `module` | UML module |
| `component` | UML component |
| `associativeEntity` | ER associative entity |
| `endState` | State diagram end state |
| `startState` | State diagram start state |


### Shape Geometry

| Property | Values | Default | Description |
|---|---|---|---|
| `shape` | see Shape Types above | `label` | Shape type |
| `perimeter` | see Perimeters below | `rectanglePerimeter` | Connection point calculation |
| `rounded` | `0`, `1` | `0` | Round rectangle corners |
| `arcSize` | number | — | Corner radius for rounded shapes (0–50, as percentage) |
| `aspect` | `variable`, `fixed` | `variable` | `fixed` preserves width/height ratio |
| `direction` | `north`, `south`, `east`, `west` | — | Rotate shape by 90° increments |
| `flipH` | `0`, `1` | `0` | Flip horizontally |
| `flipV` | `0`, `1` | `0` | Flip vertically |
| `rotation` | number (degrees) | `0` | Free rotation angle (0–360) |
| `fixedSize` | `0`, `1` | `0` | Shape keeps size independent of label |