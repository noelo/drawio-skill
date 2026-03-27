## Common Color Palettes


### Standard draw.io Colors

These are commonly used in the draw.io UI:

**Fill colors (light):**

- #DAE8FC (light blue)
- #D5E8D4 (light green)
- #FFF2CC (light yellow)
- #F8CECC (light red)
- #E1D5E7 (light purple)
- #E6D0DE (light pink)
- #F5F5F5 (light gray)
- #FFCD28 (orange)
- #FFE6CC (light orange)

**Stroke colors (matching):**

- #6C8EBF (blue)
- #82B366 (green)
- #D6B656 (yellow/gold)
- #B85450 (red)
- #9673A6 (purple)
- #996185 (pink)
- #666666 (gray)
- #D79B00 (orange)

**Font/accent colors:**

- #000000 (black)
- #FFFFFF (white)
- #333333 (dark gray)
- #0000EE (link blue)


### Special Color Values

- none — transparent / no color (removes fill or stroke)
- default — uses the current theme’s default (resolves at render time)

## Dark Mode Colors

draw.io supports automatic dark mode rendering. How colors behave depends on the property:

- **`strokeColor`, `fillColor`, `fontColor`** default to `"default"`, which renders as black (or the system default dark color) in light theme and white (or the system default light color) in dark theme. When no explicit color is set, colors adapt automatically.
- **Explicit colors** (e.g. `fillColor=#DAE8FC`) specify the light-mode color. The dark-mode color is computed automatically by inverting the RGB values (blending toward the inverse at 93%) and rotating the hue by 180°. This is done by `mxUtils.getInverseColor` in the draw.io source code.
- **`light-dark()` function** — To specify both light and dark colors explicitly, use `light-dark(lightColor,darkColor)` in the style string. The first argument is used in light mode, the second in dark mode. Example:
  ```
  fontColor=light-dark(#7EA6E0,#FF0000)
  ```
  This renders the text in blue (`#7EA6E0`) in light mode and red (`#FF0000`) in dark mode.

To enable dark mode color adaptation, the `mxGraphModel` element must include `adaptiveColors="auto"`:
```xml
<mxGraphModel adaptiveColors="auto">
  <root>
    ...
  </root>
</mxGraphModel>
```

When generating diagrams, you generally do not need to specify dark-mode colors — the automatic inversion handles most cases. Use `light-dark()` only when the automatic inverse color is unsatisfactory and you need precise control over both appearances.
