
# draw.io Style Reference for AI File Generation

This document is a companion to [`mxfile.xsd`](/assets/mxfile.xsd) and provides all information
needed to programmatically generate valid draw.io (.drawio) files. All data
was extracted from the draw.io source code.

## File Structure Overview

A minimal valid draw.io file:

```
<mxfile>
  <diagram id="page-1" name="Page-1">
    <mxGraphModel dx="0" dy="0" grid="1" gridSize="10" guides="1"
                  tooltips="1" connect="1" arrows="1" fold="1"
                  page="1" pageScale="1" pageWidth="850" pageHeight="1100"
                  math="0" shadow="0">
      <root>
        <!-- Root container (always required, always id="0") -->
        <mxCell id="0" />
        <!-- Default layer (always required, always id="1", parent="0") -->
        <mxCell id="1" parent="0" />
        <!-- Diagram elements go here with parent="1" -->
      </root>
    </mxGraphModel>
  </diagram>
</mxfile>

```

### Critical Rules

1. The first two mxCell elements are mandatory structural cells:
  - id="0" — root container, no parent attribute
  - id="1" with parent="0" — default layer
2. All diagram elements must have `parent="1"` (or the id of a group/layer).
3. IDs must be unique within the diagram. Use any string (e.g. “2”, “node-1”, “abc123”).
4. Vertices need `vertex="1"`, edges need edge="1"** — these are mutually exclusive.
5. Edges should reference source and target via cell IDs. Edges without connections need explicit mxPoint sourcePoint/targetPoint.
6. Always use uncompressed XML (no compressed="true"). AI should not generate compressed content.
7. Style strings end with semicolon. Example: "rounded=1;whiteSpace=wrap;html=1;"
8. Coordinates: origin (0,0) is top-left, x increases rightward, y increases downward.


---


## Style String Format

The `style` attribute on mxCell is a **semicolon-separated list of key=value pairs**:

```
key1=value1;key2=value2;key3=value3;

```

A **style class name** or **shape name** can appear as a bare token (without `=`):

```
ellipse;whiteSpace=wrap;html=1;fillColor=#DAE8FC;

```

Here `ellipse` sets the shape. Multiple bare tokens are possible for style class inheritance:

```
text;html=1;align=left;

```

### Rules

- Keys and values are case-sensitive
- No spaces around = or ;
- Boolean values use 0 and 1 (not true/false)
- Colors use #RRGGBB hex format (with #), none, or default
- The trailing ; is conventional but not strictly required
- Unknown keys are silently ignored


---

## Style Properties Reference


### 4.1 Fill and Stroke

| Property | Values | Default | Description |
|---|---|---|---|
| `fillColor` | `#RRGGBB`, `none`, `default` | `default` | Shape fill color |
| `gradientColor` | `#RRGGBB`, `none` | none | Gradient end color (gradient from fillColor to gradientColor) |
| `gradientDirection` | `north`, `south`, `east`, `west` | `south` | Gradient direction |
| `strokeColor` | `#RRGGBB`, `none`, `default` | `default` | Border/stroke color |
| `strokeWidth` | number | `1` | Border width in pixels |
| `dashed` | `0`, `1` | `0` | Dashed stroke |
| `dashPattern` | string | — | Dash pattern, e.g. `"1 3"` (1px dash, 3px gap), `"8 8"` |
| `opacity` | `0`–`100` | `100` | Overall opacity (0=transparent, 100=opaque) |
| `fillOpacity` | `0`–`100` | `100` | Fill opacity only |
| `strokeOpacity` | `0`–`100` | `100` | Stroke opacity only |
| `glass` | `0`, `1` | `0` | Glass/shine overlay effect |
| `shadow` | `0`, `1` | `0` | Drop shadow (also controlled globally on mxGraphModel) |

### Text and Labels

| Property | Values | Default | Description |
|---|---|---|---|
| `html` | `0`, `1` | `1` | Enable HTML label rendering |
| `whiteSpace` | `wrap`, `nowrap` | — | Text wrapping mode. Use `wrap` for most shapes |
| `fontSize` | number | `12` | Font size in pixels |
| `fontFamily` | string | `Helvetica` | Font family name |
| `fontColor` | `#RRGGBB`, `default` | `default` | Text color |
| `fontStyle` | bitmask | `0` | Font style: 0=normal, 1=bold, 2=italic, 4=underline (combine by adding: 3=bold+italic) |
| `align` | `left`, `center`, `right` | `center` | Horizontal text alignment |
| `verticalAlign` | `top`, `middle`, `bottom` | `middle` | Vertical text alignment |
| `labelPosition` | `left`, `center`, `right` | `center` | Horizontal label position relative to shape |
| `verticalLabelPosition` | `top`, `middle`, `bottom` | `middle` | Vertical label position relative to shape |
| `overflow` | `visible`, `hidden`, `fill`, `width` | — | Text overflow handling |
| `spacing` | number | `2` | General padding in pixels |
| `spacingTop` | number | `0` | Top padding |
| `spacingBottom` | number | `0` | Bottom padding |
| `spacingLeft` | number | `0` | Left padding |
| `spacingRight` | number | `0` | Right padding |
| `textOpacity` | `0`–`100` | `100` | Text opacity |
| `labelBackgroundColor` | `#RRGGBB`, `none`, `default` | — | Background behind text (useful for edge labels) |
| `labelBorderColor` | `#RRGGBB`, `none` | — | Border around label |
| `labelWidth` | number | — | Fixed label width |
| `textDirection` | `default`, `ltr`, `rtl` | `default` | Text direction |
| `horizontal` | `0`, `1` | `1` | `0` for vertical text |


### Edge / Connector Properties

| Property | Values | Default | Description |
|---|---|---|---|
| `edgeStyle` | see Edge Styles below | — | Routing algorithm |
| `curved` | `0`, `1` | `0` | Curved edge path |
| `rounded` | `0`, `1` | `1` | Round edge corners (for orthogonal) |
| `jettySize` | `auto`, number | `auto` | Spacing from port for orthogonal edges |
| `sourceJettySize` | number | — | Source-side jetty override |
| `targetJettySize` | number | — | Target-side jetty override |
| `orthogonalLoop` | `0`, `1` | `1` | Self-loop routing style |
| `elbow` | `horizontal`, `vertical` | — | Elbow edge direction |
| `jumpStyle` | `arc`, `gap`, `sharp` | — | Line crossing visualization |
| `jumpSize` | number | `6` | Jump width at crossings |


### Arrow Markers

| Property | Values | Default | Description |
|---|---|---|---|
| `startArrow` | arrow type | `none` | Marker at edge start |
| `endArrow` | arrow type | `classic` | Marker at edge end |
| `startSize` | number | — | Start marker size |
| `endSize` | number | — | End marker size |
| `startFill` | `0`, `1` | `1` | Fill start marker |
| `endFill` | `0`, `1` | `1` | Fill end marker |

**Arrow type values:**

| Value | Description |
|---|---|
| `none` | No arrow |
| `classic` | Standard filled triangle |
| `classicThin` | Thin triangle |
| `block` | Filled block |
| `blockThin` | Thin block |
| `open` | Open (unfilled) triangle |
| `openThin` | Thin open triangle |
| `oval` | Circle/oval |
| `diamond` | Diamond |
| `diamondThin` | Thin diamond |
| `box` | Square box |
| `halfCircle` | Half circle |
| `circle` | Circle |
| `circlePlus` | Circle with plus |
| `cross` | Cross mark |
| `baseDash` | Perpendicular dash |
| `doubleBlock` | Double filled block |
| `dash` | Short dash |
| `async` | Asynchronous (half-arrow) |
| `openAsync` | Open asynchronous arrow |
| `manyOptional` | ER many-optional (crow’s foot) |

**Fill behavior:** `startFill=0`/`endFill=0` renders the marker as an outline only. This is important for UML and ER diagram conventions (e.g., open diamond = aggregation, filled diamond = composition).


### Connection Points

| Property | Values | Default | Description |
|---|---|---|---|
| `exitX` | `0.0`–`1.0` | — | Relative x of exit point (0=left, 0.5=center, 1=right) |
| `exitY` | `0.0`–`1.0` | — | Relative y of exit point (0=top, 0.5=middle, 1=bottom) |
| `exitDx` | number | — | Absolute x offset from exit point |
| `exitDy` | number | — | Absolute y offset from exit point |
| `exitPerimeter` | `0`, `1` | `1` | Use perimeter for exit point |
| `entryX` | `0.0`–`1.0` | — | Relative x of entry point |
| `entryY` | `0.0`–`1.0` | — | Relative y of entry point |
| `entryDx` | number | — | Absolute x offset from entry point |
| `entryDy` | number | — | Absolute y offset from entry point |
| `entryPerimeter` | `0`, `1` | `1` | Use perimeter for entry point |
| `portConstraint` | `eastwest`, `northsouth`, `perimeter`, `fixed` | — | Port constraint |


### Container / Swimlane Properties

| Property | Values | Default | Description |
|---|---|---|---|
| `container` | `0`, `1` | `0` | Cell is a container (children can be placed inside) |
| `collapsible` | `0`, `1` | `1` | Container can be collapsed |
| `recursiveResize` | `0`, `1` | `1` | Resize children when container resizes |
| `swimlaneFillColor` | `#RRGGBB` | — | Swimlane header fill color |
| `startSize` | number | `23` | Swimlane header height in pixels |
| `horizontal` | `0`, `1` | `1` | Swimlane orientation (1=header on top, 0=header on left) |
| `childLayout` | `stackLayout`, `treeLayout`, `flowLayout` | — | Auto-layout for children |
| `resizeParent` | `0`, `1` | — | Parent resizes to fit children |
| `resizeParentMax` | `0`, `1` | — | Limit parent resize |
| `resizeLast` | `0`, `1` | — | Last child fills remaining space |
| `horizontalStack` | `0`, `1` | — | Stack direction (1=horizontal, 0=vertical) |
| `marginBottom` | number | — | Bottom margin for stack layout |


### Image Properties

| Property | Values | Default | Description |
|---|---|---|---|
| `image` | URL string | — | Image URL (data: URIs also supported) |
| `imageWidth` | number | `42` | Image width |
| `imageHeight` | number | `42` | Image height |
| `imageAlign` | `left`, `center`, `right` | — | Image horizontal alignment |
| `imageVerticalAlign` | `top`, `middle`, `bottom` | — | Image vertical alignment |
| `imageAspect` | `0`, `1` | `1` | Preserve image aspect ratio |


### Sketch / Hand-Drawn Style

| Property | Values | Default | Description |
|---|---|---|---|
| `sketch` | `0`, `1` | `0` | Enable hand-drawn/sketch style (uses rough.js) |
| `comic` | `0`, `1` | `0` | Comic book style |
| `fillStyle` | `solid`, `hachure`, `cross-hatch`, `dots` | — | Fill pattern for sketch mode |
| `fillWeight` | number | — | Hatch line weight (negative = thinner) |
| `hachureGap` | number | — | Gap between hatch lines in pixels |
| `hachureAngle` | number (degrees) | — | Angle of hatch lines |
| `jiggle` | number | — | Hand-drawn jiggle amount |
| `curveFitting` | `0`–`1` | — | Curve fitting quality |
| `simplification` | `0`–`1` | — | Path simplification |
| `disableMultiStroke` | `0`, `1` | — | Disable double-stroke effect |
| `disableMultiStrokeFill` | `0`, `1` | — | Disable double-stroke fill |


### Behavior Properties

| Property | Values | Default | Description |
|---|---|---|---|
| `movable` | `0`, `1` | `1` | Allow moving |
| `resizable` | `0`, `1` | `1` | Allow resizing |
| `rotatable` | `0`, `1` | `1` | Allow rotation |
| `bendable` | `0`, `1` | `1` | Allow bending edges |
| `editable` | `0`, `1` | `1` | Allow label editing |
| `deletable` | `0`, `1` | `1` | Allow deletion |
| `cloneable` | `0`, `1` | `1` | Allow cloning |
| `foldable` | `0`, `1` | — | Allow fold/collapse |
| `connectable` | `0`, `1` | `1` | Allow connections |
| `pointerEvents` | `0`, `1` | `1` | Enable mouse events |
| `autosize` | `0`, `1` | `0` | Auto-size to fit content |


---


## Edge Styles (Routing Algorithms)

| edgeStyle= value | Description |
|---|---|
| `orthogonalEdgeStyle` | Routes with right-angle turns (most common) |
| `segmentEdgeStyle` | Manual segments with horizontal/vertical segments |
| `elbowEdgeStyle` | Single elbow (one bend). Combine with `elbow=horizontal` or `elbow=vertical` |
| `entityRelationEdgeStyle` | Entity-relationship style (perpendicular exits) |
| `isometricEdgeStyle` | Isometric diagram routing |
| `loopEdgeStyle` | Self-referencing loop |
| `sideToSideEdgeStyle` | Side-to-side connection |
| `topToBottomEdgeStyle` | Top-to-bottom connection |
| (empty/none) | Straight line, no routing |

**Common edge style combinations:**

```
edgeStyle=orthogonalEdgeStyle;rounded=1;         # Rounded orthogonal (default-like)
edgeStyle=orthogonalEdgeStyle;curved=1;           # Curved orthogonal
edgeStyle=elbowEdgeStyle;elbow=horizontal;        # Horizontal elbow
edgeStyle=entityRelationEdgeStyle;                # ER-style connections
edgeStyle=none;                                    # Straight line

```

---


## Perimeter Types

The perimeter determines how connection points are calculated on a shape’s border:

| perimeter= value | Use with |
|---|---|
| `rectanglePerimeter` | Rectangles (default) |
| `ellipsePerimeter` | Ellipses, circles |
| `rhombusPerimeter` | Diamond shapes |
| `trianglePerimeter` | Triangles |
| `hexagonPerimeter2` | Hexagons |
| `parallelogramPerimeter` | Parallelograms |
| `trapezoidPerimeter` | Trapezoids |
| `calloutPerimeter` | Callout/speech bubbles |
| `backbonePerimeter` | Backbone/bus shapes |
| `centerPerimeter` | Single center point |
| `stepPerimeter` | Step/chevron shapes |

**Important:** When using non-rectangular shapes, always set the matching perimeter. Otherwise edges will connect to the rectangular bounding box instead of the visible shape border.


---


## Predefined Style Classes

These class names can be used as bare tokens in the style string. They set multiple style properties at once:

| Class | Sets |
|---|---|
| `text` | No fill, no stroke, left-aligned, top-aligned |
| `edgeLabel` | Extends text, adds label background, font size 11 |
| `label` | Bold, left-aligned, with image area (42x42), rounded |
| `icon` | Extends label, centered image above text |
| `swimlane` | Swimlane shape, bold, header size 23 |
| `group` | No fill, no stroke, transparent container |
| `ellipse` | Ellipse shape with ellipsePerimeter |
| `rhombus` | Diamond shape with rhombusPerimeter |
| `triangle` | Triangle shape with trianglePerimeter |
| `line` | Line shape, strokeWidth=4 |
| `image` | Image shape with label below |
| `arrow` | Arrow shape, no edge routing |


### Color Theme Classes

Each sets `fillColor`, `gradientColor`, `strokeColor`, plus `shadow=1` and `glass=1`:

| Class | fillColor | gradientColor | strokeColor |
|---|---|---|---|
| `blue` | #DAE8FC | #7EA6E0 | #6C8EBF |
| `green` | #D5E8D4 | #97D077 | #82B366 |
| `yellow` | #FFF2CC | #FFD966 | #D6B656 |
| `orange` | #FFCD28 | #FFA500 | #D79B00 |
| `red` | #F8CECC | #EA6B66 | #B85450 |
| `pink` | #E6D0DE | #B5739D | #996185 |
| `purple` | #E1D5E7 | #8C6C9C | #9673A6 |
| `gray` | #F5F5F5 | #B3B3B3 | #666666 |
| `turquoise` | #D5E8D4 | #67AB9F | #6A9153 |

`plain-*` variants (e.g. `plain-blue`) set the same colors without shadow and glass.


## 9. HTML Labels

When `html=1` is set in the style, the cell’s `value` attribute can contain HTML:


### Supported HTML Elements

- <br> / <br/> — line break
- <p>, <div>, <span> — block/inline containers
- <font> — font attributes (face, size, color)
- <table>, <tr>, <td>, <th> — tables
- <ul>, <ol>, <li> — lists
- <hr> — horizontal rule
- <img> — inline images (with src attribute)
- <a> — links (href attribute)
- <sub>, <sup> — subscript/superscript


### HTML in Attributes

HTML in the `value` attribute must be **XML-escaped**:

- < → &lt;
- > → &gt;
- & → &amp;
- " → &quot;

Example:

```
<mxCell value="<b>Title</b><br>Description"
        style="rounded=1;whiteSpace=wrap;html=1;" vertex="1" parent="1">

```

### Common HTML Patterns

**Bold title with description:**

```
<b>Title</b><br>Description text

```

**UML class box (within table container):**

```
<p style="margin:0px;margin-top:4px;text-align:center;"><b>ClassName</b></p>
<hr size="1"/>
<p style="margin:0px;margin-left:4px;">+ field: Type</p>
<hr size="1"/>
<p style="margin:0px;margin-left:4px;">+ method(): ReturnType</p>

```

**Colored text:**

```
<font color="#FF0000">Red text</font>

```

---


## Layers

Layers are additional mxCell elements with `parent="0"`:

```
<root>
  <mxCell id="0" />
  <mxCell id="1" parent="0" />               <!-- Default layer -->
  <mxCell id="layer2" value="Background" parent="0" />  <!-- Additional layer -->

  <!-- Elements on default layer -->
  <mxCell id="2" ... parent="1" />

  <!-- Elements on "Background" layer -->
  <mxCell id="3" ... parent="layer2" />
</root>

```

To hide a layer: add `visible="0"` to the layer cell.


---


## Groups and Containers

A group/container is a vertex that other cells reference as their parent:

```
<!-- Group container -->
<mxCell id="group1" value="Group" style="group;" vertex="1" parent="1">
  <mxGeometry x="100" y="100" width="300" height="200" as="geometry" />
</mxCell>

<!-- Children reference the group as parent -->
<mxCell id="child1" value="Inside" style="rounded=1;html=1;" vertex="1" parent="group1">
  <mxGeometry x="10" y="10" width="100" height="40" as="geometry" />
</mxCell>

```

**Key points:**

- Child coordinates are relative to the parent container
- Use style="group;" for invisible containers
- Use style="swimlane;startSize=30;" for containers with a visible header
- Add container=1; to any style to make it act as a container
- collapsible=0; prevents the collapse/expand button


### Collapsible Containers and Alternate Bounds

When a container (e.g. swimlane) is collapsible, draw.io stores alternate bounds
in an `mxRectangle` child element inside `mxGeometry`. When the container is
collapsed/expanded, the geometry swaps between the normal and alternate bounds:

```
<mxCell id="class1" value="ClassName" style="swimlane;fontStyle=1;childLayout=stackLayout;startSize=26;collapsible=1;" vertex="1" parent="1">
  <mxGeometry x="100" y="100" width="200" height="150" as="geometry">
    <mxRectangle x="100" y="100" width="200" height="26" as="alternateBounds" />
  </mxGeometry>
</mxCell>

```

The `alternateBounds` typically has the same x/y but a smaller height (just the header).
AI generators generally do not need to produce `mxRectangle` elements — draw.io adds
them automatically when the user collapses a container.


---


## Edge Geometry and Labels


### Basic Connected Edge

```
<mxCell id="e1" value="" style="endArrow=classic;html=1;"
        edge="1" parent="1" source="v1" target="v2">
  <mxGeometry relative="1" as="geometry" />
</mxCell>

```

### Edge with Waypoints

```
<mxCell id="e2" value="" style="edgeStyle=orthogonalEdgeStyle;html=1;"
        edge="1" parent="1" source="v1" target="v2">
  <mxGeometry relative="1" as="geometry">
    <Array as="points">
      <mxPoint x="300" y="150" />
      <mxPoint x="300" y="250" />
    </Array>
  </mxGeometry>
</mxCell>

```

### Edge with Label

Edge labels are usually encoded in the edge cell’s `value`. The label position is controlled by the geometry:

```
<mxCell id="e3" value="label text" style="endArrow=classic;html=1;"
        edge="1" parent="1" source="v1" target="v2">
  <mxGeometry x="-0.5" y="0" relative="1" as="geometry">
    <mxPoint as="offset" />
  </mxGeometry>
</mxCell>

```

- x on geometry: position along edge (-1 to 1, where 0 = center, -1 = near source, 1 = near target)
- y on geometry: perpendicular offset in pixels


### Unconnected Edge (Floating)

```
<mxCell id="e4" value="" style="endArrow=classic;html=1;"
        edge="1" parent="1">
  <mxGeometry relative="1" as="geometry">
    <mxPoint x="100" y="200" as="sourcePoint" />
    <mxPoint x="300" y="100" as="targetPoint" />
  </mxGeometry>
</mxCell>

```

---

