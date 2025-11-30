# NAVCORE S-52 AND TOPOLOGY NOTES

**Nautograf Repository Analysis**
**Purpose**: Document S-57/S-52 rendering implementation for NavCore (Rust + WGPU) porting
**Date**: 2025-11-13

---

## 1. Repository Overview

**Project**: Nautograf — experimental Qt/C++ vector chart viewer targeting smooth pan/zoom performance
**Architecture**: Tile-based renderer using QtQuick Scene Graph (similar to WebGL approach)
**Data Flow**: OESU (encrypted) → oexserverd → SENC → oesenc library → Cap'n Proto → tessellation → GPU

### 1.1 Key Modules

**SENC Parsing & Data Model**
- `external/oesenc/` — **External submodule** (not checked out) for S-57/SENC parsing
  Provides `oesenc::S57`, `oesenc::ChartFile`, attribute accessors, pre-assembled polygons
- `src/tilefactory/oesenctilesource.{h,cpp}` — Wrapper for oesenc library
  `[src/tilefactory/oesenctilesource.cpp:30–49]`
  - Converts SENC to internal Cap'n Proto format (`convertChartToInternalFormat()`)
  - Generates tiles on demand (`generateTile()`)

**Internal Data Format**
- `src/tilefactory/chartdata.capnp` — Cap'n Proto schema defining internal chart representation
  `[src/tilefactory/chartdata.capnp:1–196]`
  - Polygon structure: `main: List(Position)` + `holes: List(List(Position))`
  - Feature types: `DepthArea`, `LandArea`, `BuiltUpArea`, `CoastLine`, `DepthContour`, `Beacon`, `BuoyLateral`, `UnderwaterRock`, `Sounding`, etc.
  - Serialized to disk for tile caching (`all_1000.bin`, `tile_x_y.bin`)

**Geometry Processing**
- `src/tilefactory/chart.cpp` — S-57 → Cap'n Proto conversion
  `[src/tilefactory/chart.cpp:286–312]` polygon loading, `[832–875]` buildFromS57()
- `src/tilefactory/triangulator.{h,cpp}` — Polygon triangulation
  `[src/tilefactory/triangulator.cpp:1–45]` uses mapbox/earcut.hpp
- `src/tilefactory/chartclipper.cpp` — Viewport clipping (cutlines library)

**Rendering & Tessellation**
- `src/scene/tessellator.cpp` — CPU tessellation to vertex buffers
  `[src/scene/tessellator.cpp:54–106]` polygon tessellation, `[108–189]` line tessellation
- `src/scene/materialcreator.cpp` — Material creation (polygon/line/symbol/text)
- `src/scene/polygon/`, `src/scene/line/`, `src/scene/annotations/` — QtQuick scene graph nodes

**Symbols & Text**
- `src/scene/annotations/symbolimage.cpp` — MSDF symbol atlas from SVG
  `[src/scene/annotations/symbolimage.cpp:12–127]` atlas packing
- `src/scene/annotations/fontimage.cpp` — MSDF font atlas
- `external/msdfgen/`, `external/msdf-atlas-gen/` — Distance field rendering

**No S-52 Library**: Nautograf **does not implement S-52 presentation library**. Styling is hardcoded in C++.

---

## 2. Vector Edge Topology (Area Assembly)

### 2.1 Summary

**Nautograf does NOT perform complex vector edge topology reconstruction.**
The `oesenc` library (external, proprietary) delivers **pre-assembled polygons with holes**.
No explicit edge table parsing (SENC records 96/97) occurs in Nautograf codebase.

### 2.2 Polygon Loading from oesenc

`[src/tilefactory/chart.cpp:286–312]`

```cpp
template <typename T>
void loadPolygonsFromS57(typename T::Builder dst, const oesenc::S57 *s57)
{
    if (s57->polygons().empty()) return;

    capnp::List<ChartData::Polygon>::Builder polygons = dst.initPolygons(1);

    // First polygon → main ring (outer boundary)
    if (s57->polygons().size() > 1) {
        holes = polygons[0].initHoles(s57->polygons().size() - 1);
    }

    for (const std::vector<oesenc::Position> &srcPolygon : s57->polygons()) {
        if (polygonIndex == 0) {
            // Outer ring
            capnp::List<ChartData::Position>::Builder main = polygons[0].initMain(...);
            fromOesencPosToCapnp(main, srcPolygon);
        } else {
            // Inner ring (hole)
            auto hole = holes.init(polygonIndex - 1, ...);
            fromOesencPosToCapnp(hole, srcPolygon);
        }
        polygonIndex++;
    }
}
```

**Algorithm**:
1. `oesenc::S57::polygons()` returns a vector of coordinate rings
2. **First ring** → outer boundary (`Polygon.main`)
3. **Subsequent rings** → holes (`Polygon.holes`)
4. **Winding order**: Not explicitly validated; assumed CCW outer / CW holes
5. **No edge stitching** — oesenc handles topology internally

**Usage sites**: `[src/tilefactory/chart.cpp:348,405,467,484]` for LandArea, BuiltUpArea, Coverage, DepthArea

### 2.3 Tessellation

`[src/scene/tessellator.cpp:54–106]`

```cpp
template <typename T>
QList<PolygonNode::Vertex> drawPolygons(...)
{
    for (const ChartData::Polygon::Reader &polygon : area.getPolygons()) {
        std::vector<std::vector<Triangulator::Point>> polylines;

        // Main ring
        for (ChartData::Position::Reader pos : polygon.getMain()) {
            QPointF p = posToMercator(pos);
            polyline.push_back({ p.x(), p.y() });
        }
        polylines.push_back(polyline);

        // Holes
        for (const auto &hole : polygon.getHoles()) {
            std::vector<Triangulator::Point> polyline;
            for (const auto &pos : hole) {
                QPointF p = posToMercator(pos);
                polyline.push_back({ p.x(), p.y() });
            }
            polylines.push_back(polyline);
        }

        std::vector<Triangulator::Point> triangles = Triangulator::calc(polylines);
        // Convert to vertex buffer with color + depth
    }
}
```

**Triangulator**: `[src/tilefactory/triangulator.cpp:18–45]` — mapbox/earcut.hpp
- Input: `std::vector<std::vector<Point>>` (outer ring + holes)
- Output: flat triangle list (CW winding)
- No validation of self-intersections or degenerate polygons

### 2.4 Key Takeaways for NavCore

- **No topology reconstruction needed** if using oesenc library or similar
- **Polygon representation**: outer ring + ordered hole list
- **Winding order**: Must be consistent for earcut (CCW outer, CW holes)
- **Triangulation**: Use robust library (earcut, libtess2, lyon)
- **Hole association**: Handled by ordered list, not spatial point-in-polygon tests
- **No edge sharing** — each feature has complete geometry

---

## 3. S-52 Conditional Symbology (CS Procedures)

### 3.1 Summary

**Nautograf does NOT implement S-52 conditional symbology procedures.**
No `DEPARE02`, `DEPCNT02`, `LIGHTS05`, or other CS functions exist.
Styling is **hardcoded** in C++ with simple attribute-based rules.

### 3.2 Implemented Styling Logic

**Depth Area Coloring**: `[src/scene/tessellator.cpp:599–614]`

```cpp
geometryLayer.polygonVertices += drawPolygons<ChartData::DepthArea>(
    chart->depthAreas(),
    zBase - 0.2,
    [](const ChartData::DepthArea::Reader &depthArea) -> QColor {
        float depth = depthArea.getDepth();
        if (depth < 0.5) {
            return criticalWaterColor;  // RGB(165, 202, 159)
        }
        // Map depth [0.5, 32]m → factor [54, 0]
        // Higher depth → more white
        float factor = std::clamp<int>(30 - 30 * log10(depth) + 20, 0, 50);
        return QColor(255 - 2.0 * factor,
                      255 - 0.6 * factor,
                      255 - 0.2 * factor);
    });
```

**Logic**:
- Depth < 0.5m → critical water green
- Depth ≥ 0.5m → logarithmic blue gradient (darker = shallower)
- **No safety contour** — fixed 0.5m threshold
- **No mariner settings** — no user-configurable safety depth

**Other Features**: `[src/scene/tessellator.cpp:12–26]` — static color definitions

| Feature | Color | Code Location |
|---------|-------|---------------|
| Land | `RGB(255, 240, 190)` | line 15 |
| Built-up | `RGB(240, 220, 160)` | line 16 |
| Depth contour | `RGB(110, 190, 230)` | line 17 |
| Coast line | land.darker(200) | line 18 |

**Symbol Selection**: `[src/scene/annotations/symbolimage.cpp:36–126]`

```cpp
// Lateral buoys
Laterality laterality = Laterality::Port;
switch (category) {
case CategoryOfLateralMark::PORT:
case CategoryOfLateralMark::CHANNEL_TO_PORT:
    laterality = Laterality::Port;  // Red symbol
    break;
case CategoryOfLateralMark::STARBOARD:
case CategoryOfLateralMark::CHANNEL_TO_STARBOARD:
    laterality = Laterality::Starboard;  // Green symbol
    break;
}
```

Simple switch statements, no conditional procedures.

### 3.3 Missing S-52 Features

| CS Procedure | Purpose | Status in Nautograf |
|--------------|---------|---------------------|
| `DEPARE02` | Safety depth highlighting | **Not implemented** |
| `DEPCNT02` | Safety contour emphasis | **Not implemented** |
| `LIGHTS05` | Light sector rendering | **Not implemented** |
| `RESCSP01` | Restricted area symbology | **Not implemented** |
| `OBSTRN04` | Obstruction symbol selection | **Not implemented** |

**No lookup tables**: No `S52PLIB.csv`, `chartsymbols.xml`, or presentation library
**No dynamic rules**: All styling decisions are compile-time constants

### 3.4 Porting Notes for NavCore

**What must be replicated for S-52 compliance**:
- Implement conditional symbology engine (Lua, embedded DSL, or Rust match arms)
- Safety contour user setting (vessel draft + margin)
- `DEPARE02`: select area fill color based on depth vs safety threshold
- `DEPCNT02`: emphasize contour at safety depth (thicker line, different color)
- Symbol selection based on attribute combinations (not just single enum)

**CPU vs GPU**:
- **CPU**: CS procedure evaluation, attribute lookup, rule matching
- **GPU**: Final color/symbol/line style application
- Pass style index or material ID from CPU tessellation to GPU

**Data flow**:
```
Feature + Attributes → CS procedure → Material(color, symbol, priority)
                                   ↓
                            GPU vertex buffer (rgba, depth, symbol_id)
```

**Dangers**:
- Missing CS procedures will cause visual non-compliance
- Safety contour mismatch can be **safety hazard** (underestimate danger)
- Must implement ALL mandatory S-52 procedures for certification

---

## 4. Symbol Atlas Layout (Point Symbols & Patterns)

### 4.1 Overview

Nautograf uses **MSDF (Multi-channel Signed Distance Field)** rendering for symbols.
SVG files → MSDF bitmaps → packed texture atlas → GPU quads with distance field shaders.

**Implementation**: `[src/scene/annotations/symbolimage.cpp:12–266]`

### 4.2 Symbol Loading Process

**Atlas Dimensions**: `300×300` grayscale (8-bit)
**Packing**: Left-to-right, top-to-bottom row packing (no fancy bin packing)

```cpp
// [symbolimage.cpp:19–34]
void SymbolImage::load()
{
    m_image = QImage(QSize(300, 300), QImage::Format_Grayscale8);
    m_image.fill(QColor("black"));

    QRect rect;
    int rowHeight = 0;

    auto testSymbolRect = render(m_image, rect, rowHeight,
                                  m_baseDir + "/test_symbol.svg");
    if (!testSymbolRect.isNull()) {
        m_symbols["test"] = TextureSymbol {
            toNormalized(rect, m_image.size()),  // UV coords
            rect.size(),                         // pixel size
            QPointF(rect.width()/2, rect.height()/2),  // center/pivot
            QRectF(0, 0, rect.width(), rect.height()), // ROI
            QColor(0, 0, 0)                      // color
        };
    }
}
```

**Row packing logic**: `[symbolimage.cpp:207–264]`

```cpp
QRect SymbolImage::render(QImage &image, const QRect &lastRect,
                          int &rowHeight, const QString &filename)
{
    // Load SVG, convert to MSDF, get bounds
    QSize size(width, height);
    QRect targetRect(lastRect.topRight(), size);
    targetRect.moveLeft(targetRect.left() + 1);  // 1px spacing

    // If exceeds width, wrap to next row
    if (targetRect.right() > image.width()) {
        targetRect.moveLeft(0);
        targetRect.moveTop(lastRect.top() + rowHeight);
    }

    if (targetRect.height() > rowHeight) {
        rowHeight = targetRect.height();
    }

    // Render MSDF into targetRect
    msdfgen::generateSDF(msdf, shape, distanceRange, 1.0, ...);
    // Copy msdf bitmap to image at targetRect
}
```

### 4.3 Symbol Metadata

**Example symbols**: `[symbolimage.cpp:36–126]`

| Symbol Type | Hash Key | Pivot | Color | Code Location |
|-------------|----------|-------|-------|---------------|
| Underwater rock (awash) | `"rock_5"` | center | black | 36–53 |
| Lateral buoy (port, conical) | `"buoy1"` | bottom-center | red(220,0,0) | 62–84 |
| Lateral buoy (starboard, can) | `"buoy22"` | bottom-center | green(0,200,0) | 86–98 |
| Beacon (stake) | `"1"` | center | black | 100–126 |

**TextureSymbol struct**: `[symbolimage.h]` (not shown, inferred)
```cpp
struct TextureSymbol {
    QRectF coords;     // Normalized UV (0–1 range)
    QSize size;        // Pixel dimensions
    QPointF center;    // Pivot/hotspot (pixels)
    QRectF sourceRect; // Region of interest (for color sampling)
    QColor color;      // Tint color
};
```

**UV normalization**: `[symbolimage.cpp:134–138]`
```cpp
QRectF toNormalized(const QRect &rect, const QSize &image)
{
    return QRectF(
        (float)rect.left() / image.width(),
        (float)rect.top() / image.height(),
        (float)rect.width() / image.width(),
        (float)rect.height() / image.height()
    );
}
```

### 4.4 Quad Generation

**Tessellation**: `[tessellator.cpp:308–415]`

```cpp
QList<AnnotationNode::Vertex> getSymbolVertices(
    const vector<AnnotationSymbol> &annotations)
{
    for (const auto &annotation : annotations) {
        const auto &symbol = annotation.symbol.value();
        const auto &center = symbol.center;        // pivot
        const auto &pos = annotation.pos;          // world position
        const auto &sourceRect = symbol.coords;    // UV
        const auto &symbolSize = symbol.size;      // pixel size

        // Generate 6 vertices (2 triangles) per symbol
        // Vertex layout: (world_x, world_y, offset_x, offset_y,
        //                 uv_u, uv_v, rgba, minZoom)
        data[0] = { pos.x(), pos.y(),
                    -center.x(), -center.y(),           // top-left offset
                    sourceRect.left(), sourceRect.top(),
                    color.rgba(), minZoom };
        data[1] = { pos.x(), pos.y(),
                    -center.x() + symbolSize.width(), -center.y(),
                    sourceRect.right(), sourceRect.top(), ... };
        // ... 4 more vertices
    }
}
```

**Vertex shader** (inferred from vertex layout):
- Input: world position + pixel offset + UV
- Transform: `gl_Position = MVP * (worldPos + pixelOffset)`
- Fragment: sample MSDF atlas, apply distance threshold for sharp edges

### 4.5 Porting Notes for NavCore

**Atlas format**:
- Use single-channel or RGBA texture (MSDF needs multi-channel for best quality)
- Nautograf uses grayscale (1-channel) — sufficient for monochrome symbols
- For color symbols, store MSDF in RGB + alpha, or use separate color overlay

**Packing strategy**:
- Nautograf: simple row-based (inefficient, but deterministic)
- NavCore: consider `rectpack2d` or `guillotiere` crate for better packing
- Or use fixed grid (S-52 has ~200 symbols, 16×16 grid at 64px each fits in 1024×1024)

**Pivot/hotspot**:
- Critical for alignment (buoy symbols anchor at bottom, lights at center)
- Store as normalized offset (0–1 range) or pixel offset
- Pass to shader as uniform or per-vertex attribute

**Symbol ID mapping**:
- Nautograf: hash function (`buoyHash()`, `beaconHash()`)
- NavCore: use S-52 symbol name strings or enum → atlas index lookup table
- Example: `"BOYCAN" → atlas_index=42, uv=(0.125, 0.25, 0.187, 0.312)`

**Rendering**:
- CPU: generate 6 vertices per symbol (2 triangles)
- GPU: instancing possible (single quad + per-instance transform/UV)
- Shader: MSDF distance field → alpha mask (sharp edges at any scale)

**Assumptions to verify**:
- All symbols fit in single atlas (or use array texture / texture array)
- No rotation needed (or encode rotation in vertex offset)
- No day/dusk/night color variants (Nautograf hardcodes colors)

---

## 5. Line Pattern Definitions (Dash Styles)

### 5.1 Summary

**Nautograf does NOT implement S-52 line patterns.**
Only **solid lines with variable width** (thin, medium, thick).
No DASH, DOTT, DASHB, or custom dash patterns.

### 5.2 Line Width Categories

`[src/scene/materialcreator.cpp:67–86]`

```cpp
LineMaterial *MaterialCreator::lineMaterial(const LineStyle &style)
{
    auto lineMaterial = std::make_unique<LineMaterial>();
    switch (style.width) {
    case LineStyle::Width::Thin:
        lineMaterial->setWidth(1.5);  // pixels
        break;
    case LineStyle::Width::Medium:
        lineMaterial->setWidth(2.5);
        break;
    case LineStyle::Width::Thick:
        lineMaterial->setWidth(4);
        break;
    }
    return lineMaterial.get();
}
```

**Usage**: `[tessellator.cpp:644–692]`

```cpp
GeometryLayer::LineGroup thinLines, mediumLines, thickLines;
thinLines.style.width = GeometryLayer::LineGroup::Style::Width::Thin;

thinLines.vertices += drawLines<ChartData::DepthContour>(...);
mediumLines.vertices += drawLines<ChartData::CoastLine>(...);
thickLines.vertices += drawLines<ChartData::Road>(...);
```

### 5.3 Line Tessellation

`[tessellator.cpp:108–189]`

```cpp
QList<LineNode::Vertex> tessellateLine(const QList<QPointF> &points,
                                       const QColor &color)
{
    // Generate quad strip (6 vertices per segment = 2 triangles)
    for (int i = 1; i < points.size(); i++) {
        QVector2D forward(point - prevPoint);
        QVector2D rightNormal(forward.y(), -forward.x());
        rightNormal.normalize();

        // Emit 6 vertices forming 2 triangles
        // Vertex layout: (x, y, z, normal_x, normal_y, rgba)
        // Shader expands line along normal direction by width/2
    }
}
```

**Shader-based width**:
- Vertex shader receives normal vector (perpendicular to line)
- Expands vertices ± `width/2` along normal
- No cap or join handling (miters not computed)

**No patterns**: All lines are solid. No texture mapping, no dash array.

### 5.4 S-52 Line Styles (Not Implemented)

| Style Name | S-52 Code | Pattern | Status |
|------------|-----------|---------|--------|
| SOLD | 1 | Solid | **Implemented** |
| DASH | 2 | Dashed (4–4) | Not implemented |
| DOTT | 3 | Dotted (1–2) | Not implemented |
| DASHB | 4 | Dash-dot-dot | Not implemented |
| LDASH | 5 | Long dash | Not implemented |

### 5.5 Porting Notes for NavCore

**CPU tessellation approach** (Nautograf style):
- Generate thick quad strip (width in world units)
- Fragment shader: solid color (no pattern)
- **For dashed lines**: explicitly tessellate on/off segments
  - Parse dash array `[4, 2, 1, 2]` (on, off, on, off, ...)
  - Generate separate quad strips for "on" segments
  - Skip "off" segments

**GPU texture-based approach**:
- Encode line as thin quad with 1D texture coordinate (distance along line)
- Fragment shader samples stipple texture: `if (texture(stipple, u).r < 0.5) discard;`
- Requires careful UV calculation to maintain pattern scale

**Lyon tessellator** (recommended for NavCore):
- `lyon_tessellation::StrokeTessellator` handles caps, joins, and dash patterns
- `StrokeOptions { line_width, line_cap, line_join, miter_limit }`
- Outputs triangle mesh (GPU-ready)
- Dash pattern: split path into segments before tessellation

**Rust implementation sketch**:
```rust
// Dash pattern definition
enum LineStyle {
    Solid,
    Dash(Vec<f32>),  // [on, off, on, off, ...]
}

// Apply dash pattern
fn tessellate_line(points: &[GeoCoord], style: LineStyle, width: f32) -> Mesh {
    match style {
        LineStyle::Solid => {
            lyon::tessellate_stroke(points, width)
        }
        LineStyle::Dash(pattern) => {
            let segments = apply_dash_pattern(points, pattern);
            segments.map(|seg| lyon::tessellate_stroke(seg, width))
                    .collect()
        }
    }
}
```

**Data format**:
- Store dash pattern as `[f32; N]` array (meters or pixels)
- Normalize to total pattern length for seamless repeat
- Pass to tessellator or encode in vertex buffer (distance from line start)

**WGPU considerations**:
- No built-in line stipple (deprecated in modern OpenGL)
- Must use geometry shader, compute shader, or CPU tessellation
- MSDF technique works for lines too (distance field along path)

---

## 6. Color Palette Tables (Day/Dusk/Night)

### 6.1 Summary

**Nautograf does NOT implement S-52 color palettes.**
All colors are **hardcoded `QColor` constants** in C++.
No day/dusk/night modes, no palette switching.

### 6.2 Hardcoded Colors

`[src/scene/tessellator.cpp:12–26]`

```cpp
static const QColor labelColor = Qt::black;
static const QColor symbolLabelColor = Qt::black;
static const QColor criticalWaterColor(165, 202, 159);      // Shallow water
static const QColor landAreaColor(255, 240, 190);           // Land
static const QColor builtUpAreaColor(240, 220, 160);        // Buildings
static const QColor depthContourColor(110, 190, 230);       // Contour lines
static const QColor coastLineColor = landAreaColor.darker(200);
static const QColor builtUpAreaColorBorder = builtUpAreaColor.darker(150);
static const QColor pontoonColor = builtUpAreaColor.darker(120);
static const QColor pontoonBorderColor = pontoonColor.darker(150);
static const QColor roadColor = landAreaColor.darker(120);
static const QColor roadColorBorder = roadColor.darker(150);
static const QColor shorelineConstructionColor = QColor(80, 80, 80);
static const QColor tilePlaceholderOutlineColor = QColor(200, 200, 200);
static const QColor tilePlaceholderFillColor = QColor(240, 240, 240);
```

**Symbol colors**: `[src/scene/annotations/symbolimage.cpp:82,96]`

```cpp
// Port buoy → red
TextureSymbol { ..., QColor(220, 0, 0) }

// Starboard buoy → green
TextureSymbol { ..., QColor(0, 200, 0) }
```

### 6.3 Example S-52 Color Tokens (Not Implemented)

| Token | Day RGB | Dusk RGB | Night RGB | Purpose |
|-------|---------|----------|-----------|---------|
| `DEPSC` | (163,204,204) | (102,102,102) | (26,26,26) | Shallow contour |
| `DEPDW` | (255,255,255) | (204,204,204) | (51,51,51) | Deep water |
| `LANDA` | (255,255,204) | (153,153,102) | (38,38,25) | Land area |
| `CHBLK` | (0,0,0) | (0,0,0) | (77,77,77) | Chart black |
| `CHGRD` | (204,204,204) | (153,153,153) | (38,38,38) | Chart gray dark |

(Actual S-52 palette has ~50 color tokens)

### 6.4 S-52 Palette Structure (Reference)

**File format**: RLE-encoded binary (`.rle`) or CSV/XML
**Structure**: `token → [day_rgb, dusk_rgb, night_rgb]`

Example pseudocode:
```rust
struct ColorPalette {
    mode: PaletteMode,  // Day, Dusk, Night
    colors: HashMap<&'static str, [RGB; 3]>,  // token → [day, dusk, night]
}

impl ColorPalette {
    fn get(&self, token: &str) -> RGB {
        let triple = self.colors.get(token)?;
        match self.mode {
            PaletteMode::Day => triple[0],
            PaletteMode::Dusk => triple[1],
            PaletteMode::Night => triple[2],
        }
    }
}
```

**Typical palette loading** (OpenCPN reference):
1. Read RLE file, decompress to byte array
2. Parse token-indexed RGB triplets
3. Build lookup table: `"DEPSC" → RGB(163,204,204)`
4. Expose via `S52PLIB::getColor("DEPSC")` function

### 6.5 Porting Notes for NavCore

**Palette data structure** (Rust):
```rust
use std::collections::HashMap;

#[derive(Clone, Copy)]
pub struct RGB { r: u8, g: u8, b: u8 }

#[derive(Clone, Copy)]
pub enum PaletteMode { Day, Dusk, Night }

pub struct S52Palette {
    entries: HashMap<&'static str, [RGB; 3]>,
    mode: PaletteMode,
}

impl S52Palette {
    pub fn get_color(&self, token: &str) -> RGB {
        let triple = self.entries.get(token)
            .expect("Unknown color token");
        match self.mode {
            PaletteMode::Day => triple[0],
            PaletteMode::Dusk => triple[1],
            PaletteMode::Night => triple[2],
        }
    }

    pub fn set_mode(&mut self, mode: PaletteMode) {
        self.mode = mode;
        // Trigger re-render of all features
    }
}
```

**Static palette initialization**:
```rust
lazy_static! {
    static ref S52_COLORS: HashMap<&'static str, [RGB; 3]> = {
        let mut m = HashMap::new();
        m.insert("DEPSC", [
            RGB { r: 163, g: 204, b: 204 },  // Day
            RGB { r: 102, g: 102, b: 102 },  // Dusk
            RGB { r: 26, g: 26, b: 26 },     // Night
        ]);
        m.insert("LANDA", [
            RGB { r: 255, g: 255, b: 204 },
            RGB { r: 153, g: 153, b: 102 },
            RGB { r: 38, g: 38, b: 25 },
        ]);
        // ... ~50 more entries
        m
    };
}
```

**Integration with rendering**:
- Resolve color at **tessellation time** (CPU), bake into vertex buffer
- OR pass color index to GPU, resolve in fragment shader via uniform buffer
  ```glsl
  uniform vec3 palette[50];  // All color tokens
  flat in uint colorIndex;   // Per-vertex
  fragColor = vec4(palette[colorIndex], 1.0);
  ```

**Mode switching**:
- User toggles Day/Dusk/Night → update palette mode
- Re-tessellate all visible tiles OR update uniform buffer
- Night mode: reduce brightness, red-shift for dark adaptation

**Dangers**:
- Hardcoded colors ≠ S-52 compliance
- Night mode critical for mariner dark adaptation (safety issue)
- Must support ALL S-52 tokens, not subset

---

## 7. Text Placement Rules (Label Decluttering)

### 7.1 Overview

Nautograf implements **basic label decluttering** using `ZoomSweeper` class.
No advanced heuristics (priority, curved text, line following).
MSDF atlas used for GPU text rendering.

### 7.2 ZoomSweeper Algorithm

**Location**: `src/scene/annotations/zoomsweeper.{h,cpp}` (implementation not shown, inferred from usage)

**Usage**: `[src/scene/tessellator.cpp:563–565]`

```cpp
float maxZoom = recipe.pixelsPerLongitude / s_pixelsPerLon;
ZoomSweeper zoomSweeper(maxZoom, getMercatorRegion(recipe.rect));
zoomSweeper.calcSymbols(annotations.symbols);
zoomSweeper.calcLabels(annotations.symbols, annotations.labels);
```

**Inferred behavior**:
- Input: list of symbols/labels with positions
- Output: each annotation tagged with `minZoom` threshold
- High-priority annotations → visible at low zoom (small `minZoom`)
- Low-priority / overlapping → visible only at high zoom (large `minZoom`)

**Vertex data**: `[tessellator.cpp:333–349]`

```cpp
float minZoom = 1000;  // Default: invisible
if (annotation.minZoom) {
    minZoom = annotation.minZoom.value();
}

// Store minZoom in vertex
data[0] = { pos.x(), pos.y(), offset.x(), offset.y(),
            uv.u(), uv.v(), rgba, minZoom };
```

**Shader-based culling** (inferred):
```glsl
// Vertex or fragment shader
uniform float currentZoom;
in float minZoom;

if (currentZoom < minZoom) {
    discard;  // Or set alpha = 0
}
```

### 7.3 Label Generation

**Annotater class**: `[tessellator.cpp:557–558]`

```cpp
Annotater annotater(fontImage, symbolImage, s_pixelsPerLon);
Annotater::Annotations annotations = annotater.getAnnotations(charts);
```

**Annotations struct** (inferred):
```cpp
struct Annotations {
    std::vector<AnnotationSymbol> symbols;   // Buoys, beacons, rocks
    std::vector<AnnotationLabel> labels;     // Feature names, depths
};
```

**Label text sources** (from Cap'n Proto schema):
- `LandArea.name`, `BuiltUpArea.name`, `BuoyLateral.name`
- Depth values: `DepthArea.depth`, `Sounding.depth`
- No explicit label generation code in shown files

### 7.4 Text Rendering

**MSDF font atlas**: `[tessellator.cpp:417–527]`

```cpp
QList<AnnotationNode::Vertex> getTextVertices(
    const vector<AnnotationLabel> &annotationLabels,
    const FontImage *fontImage)
{
    for (const auto &annotationLabel : annotationLabels) {
        float minZoom = annotationLabel.minZoom.value();

        auto glyphs = fontImage->glyphs(annotationLabel.label.text,
                                        annotationLabel.label.pointSize,
                                        annotationLabel.label.font);

        for (const msdf_atlas_read::GlyphMapping mapping : glyphs) {
            // Generate quad per glyph
            // Position: annotationLabel.pos + mapping.targetBounds
            // UV: mapping.atlasBounds (normalized)
            // Color: annotationLabel.label.color
            // MinZoom: annotationLabel.minZoom
        }
    }
}
```

**Glyph positioning**:
- Baseline alignment: `metricsOffset(0, -annotationLabel.boundingBox.top())`
- Horizontal: left-to-right (no RTL support)
- No kerning visible in code

### 7.5 Label Placement Rules (Inferred)

**Anchor points**:
- Point features (buoys, beacons): likely centered or offset
- Area features: centroid (`LandArea.centroid`, computed at `[chart.cpp:251–272]`)
- Line features: not shown (possibly midpoint or start)

**Collision detection**:
- Performed in `ZoomSweeper` (not shown)
- Likely uses bounding box overlap test
- Grid-based spatial index probable (given `getMercatorRegion()` rect parameter)

**Priority**:
- Not explicitly visible
- Possibly implicit (feature type order: land names > depth labels > minor features)

### 7.6 Porting Notes for NavCore

**Label engine requirements**:
- Spatial index (quadtree, R-tree, or grid) for O(n log n) collision detection
- Priority system: S-52 display priority (0–9) + feature-specific weights
- Bounding box calculation: font metrics + padding

**Placement algorithm**:
```rust
struct Label {
    text: String,
    pos: GeoCoord,
    priority: u8,
    bbox: Rect,
    min_zoom: f32,
}

fn declutter_labels(labels: &mut [Label], zoom_range: Range<f32>) {
    labels.sort_by_key(|l| l.priority);  // High priority first
    let mut placed = Vec::new();

    for label in labels {
        let mut min_zoom = zoom_range.start;

        // Find minimum zoom where label fits without overlap
        for zoom in zoom_range.step_by(0.1) {
            let overlaps = placed.iter().any(|other| {
                label.bbox.intersects(&other.bbox) &&
                other.min_zoom <= zoom
            });

            if !overlaps {
                min_zoom = zoom;
                break;
            }
        }

        label.min_zoom = min_zoom;
        placed.push(label);
    }
}
```

**Zoom-based visibility**:
- Store `min_zoom` per label in vertex buffer
- Fragment shader discards if `current_zoom < min_zoom`
- Or CPU filter before upload

**Advanced features (not in Nautograf)**:
- Curved text along lines (depth contours, rivers)
- Multi-line labels with word wrap
- Halo/outline for readability (MSDF supports via dual threshold)
- Dynamic reprioritization on pan/zoom

**MSDF vs bitmap**:
- MSDF: sharp at any scale, small atlas
- Bitmap: larger atlas, mipmapping needed
- NavCore: use MSDF (same as Nautograf)

---

## 8. Depth Contour & Safety Contour Generation

### 8.1 Summary

**Nautograf does NOT implement S-52 safety contour logic.**
Depth areas are colored by **fixed threshold (0.5m)** with logarithmic gradient.
No user-configurable safety depth, no `DEPCNT02` conditional symbology.

### 8.2 Depth Area Rendering

`[src/scene/tessellator.cpp:599–614]`

```cpp
geometryLayer.polygonVertices += drawPolygons<ChartData::DepthArea>(
    chart->depthAreas(),
    zBase - 0.2,  // Z-order: above water, below land
    [](const ChartData::DepthArea::Reader &depthArea) -> QColor {
        float depth = depthArea.getDepth();

        // Critical threshold: 0.5m
        if (depth < 0.5) {
            return criticalWaterColor;  // RGB(165, 202, 159) — greenish
        }

        // Logarithmic color gradient for depth [0.5, 32]m
        // factor ∈ [0, 50], higher depth → smaller factor → more white
        float factor = std::clamp<int>(30 - 30 * log10(depth) + 20, 0, 50);

        return QColor(255 - 2.0 * factor,   // Red channel
                      255 - 0.6 * factor,   // Green channel
                      255 - 0.2 * factor);  // Blue channel
        // Example: depth=1m → factor≈50 → RGB(155,225,245) — light blue
        //          depth=5m → factor≈29 → RGB(197,237,249) — paler blue
        //          depth=20m → factor≈9 → RGB(237,249,254) — almost white
    });
```

**Color mapping**:
- Depth 0–0.5m: **green** (critical/danger)
- Depth 0.5–2m: **blue** (shallow)
- Depth 2–10m: **light blue** (moderate)
- Depth 10–32m: **pale blue** (deep)
- Depth >32m: **white** (very deep, clamped)

**No safety contour**:
- No user input for vessel draft or safety margin
- No highlighting of safety depth boundary
- No conditional color change based on mariner settings

### 8.3 Depth Contour Rendering

`[tessellator.cpp:660–664]`

```cpp
thinLines.vertices += drawLines<ChartData::DepthContour>(
    chart->depthContours(),
    [](const ChartData::DepthContour::Reader &depthContour) -> QColor {
        return depthContourColor;  // RGB(110, 190, 230) — uniform blue
    });
```

**No conditional styling**:
- All depth contours same color/width
- No emphasis on safety contour (should be thicker/different color)
- No depth value labeling on contours

### 8.4 S-52 Safety Contour Logic (Not Implemented)

**DEPCNT02 procedure** (reference):
```
Input: depth_contour_value, safety_contour (user setting)
Output: line_style, line_color

if depth_contour_value == safety_contour:
    line_style = THICK_SOLID
    line_color = DEPCN (safety contour color)
elif depth_contour_value < safety_contour:
    line_style = THIN_SOLID
    line_color = DEPSC (shallow contour color)
else:
    line_style = THIN_DASH
    line_color = DEPDC (deep contour color)
```

**DEPARE02 procedure** (reference):
```
Input: depth_area_min, depth_area_max, safety_depth
Output: area_fill_color

if depth_area_max < safety_depth:
    // Unsafe shallow water
    fill_color = DEPVS (very shallow)
elif depth_area_min < safety_depth && depth_area_max >= safety_depth:
    // Spans safety threshold
    fill_color = DEPMS (medium shallow)
elif depth_area_min >= safety_depth:
    // Safe deep water
    fill_color = DEPMD or DEPD (medium/deep)
```

### 8.5 Sounding (Depth Point) Rendering

`[tessellator.cpp:513–542]` (not shown, but `Sounding` feature exists in schema)

**Schema**: `[chartdata.capnp:85–88]`
```capnp
struct Sounding {
    depth @0 :Float32;
    position @1: Position;
}
```

**Typical rendering** (inferred, not implemented):
- Display depth value as text label
- Color: black or depth-dependent (shallow = red, deep = blue)
- Decluttered at low zoom (only critical soundings visible)

### 8.6 Porting Notes for NavCore

**Safety contour user settings**:
```rust
pub struct MarinerSettings {
    pub safety_depth: f32,      // meters (e.g., 5.0)
    pub shallow_contour: f32,   // meters (e.g., 2.0)
    pub deep_contour: f32,      // meters (e.g., 30.0)
    pub vessel_draft: f32,      // meters (e.g., 1.5)
}

impl MarinerSettings {
    pub fn effective_safety_depth(&self) -> f32 {
        self.vessel_draft + self.safety_margin
    }
}
```

**DEPARE02 implementation**:
```rust
fn depare_color(depth_min: f32, depth_max: f32, settings: &MarinerSettings) -> RGB {
    let safety = settings.effective_safety_depth();

    if depth_max < safety {
        // Unsafe shallow — danger color
        palette.get_color("DEPVS")  // Very shallow
    } else if depth_min < safety && depth_max >= safety {
        // Spans safety threshold — caution color
        palette.get_color("DEPMS")  // Medium shallow
    } else if depth_min >= safety && depth_min < settings.deep_contour {
        // Safe but not deep
        palette.get_color("DEPMD")  // Medium deep
    } else {
        // Deep water
        palette.get_color("DEPDW")  // Deep water
    }
}
```

**DEPCNT02 implementation**:
```rust
fn contour_style(contour_depth: f32, settings: &MarinerSettings) -> LineStyle {
    let safety = settings.effective_safety_depth();

    if (contour_depth - safety).abs() < 0.1 {
        // IS the safety contour
        LineStyle {
            width: 3.0,
            pattern: LinePattern::Solid,
            color: palette.get_color("DEPCN"),  // Safety contour
        }
    } else if contour_depth < safety {
        // Shallow contour
        LineStyle {
            width: 1.5,
            pattern: LinePattern::Solid,
            color: palette.get_color("DEPSC"),  // Shallow contour
        }
    } else {
        // Deep contour
        LineStyle {
            width: 1.0,
            pattern: LinePattern::Dash(vec![4.0, 2.0]),
            color: palette.get_color("DEPDC"),  // Deep contour
        }
    }
}
```

**Data flow**:
```
User input (draft=1.5m, margin=3.5m) → safety_depth=5.0m
                                     ↓
Parse DepthArea(min=2m, max=8m) → DEPARE02(2, 8, 5) → fill_color=DEPMS
Parse DepthContour(value=5m)    → DEPCNT02(5, 5)    → line_style=THICK+DEPCN
                                     ↓
Tessellate with resolved colors → GPU vertex buffer
```

**Critical for safety**:
- Safety contour MUST be visually distinct (thicker, brighter)
- Shallow areas MUST be highlighted (red/orange tint)
- Deep areas can be subtle (light blue/white)
- User must be able to adjust safety depth (vessel size changes)

**Dangers**:
- Hardcoded 0.5m threshold ≠ safe for all vessels
- Missing safety highlighting → mariner may not see danger
- Logarithmic color scale ≠ S-52 compliant
- Must implement DEPARE02/DEPCNT02 for certification

---

## 9. Porting Notes for NavCore (Rust + WGPU)

### 9.1 Vector Edge Topology

**What must be replicated**:
- If using oesenc library: polygon assembly already done, just parse
- If parsing raw SENC: implement edge table → polygon reconstruction
  - Group edges by face ID
  - Order edges to form closed rings
  - Identify outer ring vs holes (signed area or nesting test)
  - Handle degenerate cases (self-intersecting, duplicate vertices)

**What can be simplified**:
- No need for spatial indexing if oesenc pre-assembles
- Winding order validation can be post-process (earcut requires CCW outer / CW holes)

**CPU vs GPU**:
- **CPU**: All topology reconstruction, polygon assembly, hole detection
- **GPU**: Only receives triangle mesh from tessellator

**Suggested NavCore data structures**:
```rust
pub struct Polygon {
    pub outer: Vec<GeoCoord>,       // CCW winding
    pub holes: Vec<Vec<GeoCoord>>,  // CW winding each
}

pub fn assemble_area(edges: &[Edge], face_id: u32) -> Result<Polygon> {
    // 1. Filter edges by face_id
    // 2. Build adjacency graph (edge end → next edge start)
    // 3. Walk graph to form rings
    // 4. Classify rings (outer vs holes) via signed area or point-in-polygon
    // 5. Return Polygon { outer, holes }
}
```

**Edge cases to handle**:
- Coastline polygons (one edge shared with chart boundary)
- Multi-part features (separate outer rings → Vec<Polygon>)
- Degenerate holes (< 3 vertices)

---

### 9.2 S-52 Conditional Symbology

**What must be replicated exactly**:
- DEPARE02, DEPCNT02, LIGHTS05, RESCSP01, OBSTRN04 procedures
- Safety depth user setting + vessel draft
- Attribute-driven symbol selection (not just enum match)
- Priority system (S-52 display priority 0–9)

**What can be simplified**:
- Hard-code CS procedures in Rust (no Lua needed initially)
- Subset of symbols for MVP (buoys, lights, obstructions first)

**CPU vs GPU**:
- **CPU**: CS procedure evaluation, attribute parsing, material selection
- **GPU**: Receives final color/symbol ID, no conditional logic

**Rust implementation**:
```rust
pub fn evaluate_depare02(
    feature: &DepthArea,
    settings: &MarinerSettings,
    palette: &S52Palette,
) -> RGB {
    let depth_min = feature.depth_min;
    let depth_max = feature.depth_max;
    let safety = settings.effective_safety_depth();

    match (depth_min < safety, depth_max < safety) {
        (true, true)   => palette.get_color("DEPVS"),  // Very shallow
        (true, false)  => palette.get_color("DEPMS"),  // Medium shallow
        (false, false) => {
            if depth_min < settings.deep_contour {
                palette.get_color("DEPMD")  // Medium deep
            } else {
                palette.get_color("DEPDW")  // Deep water
            }
        }
    }
}
```

**Data flow**:
```
Parse SENC → Feature + Attributes
           ↓
Style Resolver (CS procedures + palette)
           ↓
Material { color, symbol, priority, line_style }
           ↓
Tessellator (lyon + material)
           ↓
Vertex Buffer { position, color, uv, depth, ... }
           ↓
WGPU render pass
```

---

### 9.3 Symbol Atlas Layout

**What must be replicated**:
- UV coordinate mapping (symbol ID → atlas rect)
- Pivot/hotspot offset (buoy bottom-center, light center)
- Color tinting (port = red, starboard = green)

**What can be simplified**:
- Use fixed grid instead of row packing (easier indexing)
- Pre-generate atlas offline (no runtime MSDF rendering)

**Rust + WGPU approach**:
```rust
pub struct SymbolAtlas {
    texture: wgpu::Texture,
    symbols: HashMap<SymbolId, SymbolMetadata>,
}

pub struct SymbolMetadata {
    pub uv: Rect,          // Normalized [0,1]
    pub size: Vec2,        // Pixels
    pub pivot: Vec2,       // Normalized [0,1] within symbol
    pub color: RGB,        // Default tint
}

impl SymbolAtlas {
    pub fn load_from_png(device: &wgpu::Device, path: &Path) -> Self {
        // Load atlas PNG + metadata JSON
        // Create wgpu::Texture
        // Build symbol lookup table
    }

    pub fn get_symbol(&self, id: SymbolId) -> &SymbolMetadata {
        &self.symbols[&id]
    }
}
```

**Vertex layout**:
```rust
#[repr(C)]
pub struct SymbolVertex {
    pub world_pos: [f32; 2],     // Chart coordinates
    pub offset: [f32; 2],        // Pixel offset from pivot
    pub uv: [f32; 2],            // Atlas texture coordinates
    pub color: [u8; 4],          // RGBA tint
    pub min_zoom: f32,           // Visibility threshold
}
```

**Shader** (WGSL):
```wgsl
struct VertexInput {
    @location(0) world_pos: vec2<f32>,
    @location(1) offset: vec2<f32>,
    @location(2) uv: vec2<f32>,
    @location(3) color: vec4<f32>,
    @location(4) min_zoom: f32,
}

@vertex
fn vs_main(in: VertexInput) -> VertexOutput {
    let screen_pos = project_to_screen(in.world_pos);
    let final_pos = screen_pos + in.offset;

    return VertexOutput {
        @builtin(position): vec4<f32>(final_pos, 0.0, 1.0),
        @location(0): in.uv,
        @location(1): in.color,
        @location(2): in.min_zoom,
    };
}

@fragment
fn fs_main(in: VertexOutput) -> @location(0) vec4<f32> {
    let sdf = textureSample(symbol_atlas, atlas_sampler, in.uv).r;
    let alpha = smoothstep(0.5 - fwidth(sdf), 0.5 + fwidth(sdf), sdf);
    return in.color * vec4<f32>(1.0, 1.0, 1.0, alpha);
}
```

---

### 9.4 Line Pattern Definitions

**What must be replicated**:
- SOLD, DASH, DOTT, DASHB, LDASH patterns
- Pattern scale (world units or screen pixels)

**Recommended approach**:
- Use lyon tessellator with dash pattern support
- Or pre-tessellate dash segments on CPU

**Rust + lyon**:
```rust
use lyon_tessellation::{StrokeTessellator, StrokeOptions};

pub fn tessellate_dashed_line(
    path: &[GeoCoord],
    width: f32,
    pattern: &[f32],  // [on, off, on, off, ...]
) -> VertexBuffer {
    let mut tessellator = StrokeTessellator::new();
    let options = StrokeOptions::default()
        .with_line_width(width)
        .with_line_cap(LineCap::Butt)
        .with_line_join(LineJoin::Miter);

    // Apply dash pattern by splitting path into segments
    let segments = apply_dash_pattern(path, pattern);
    let mut vertices = Vec::new();

    for segment in segments {
        tessellator.tessellate_path(
            &segment,
            &options,
            &mut BuffersBuilder::new(&mut vertices, |vertex: StrokeVertex| {
                Vertex { position: vertex.position(), ... }
            }),
        )?;
    }

    vertices
}
```

---

### 9.5 Color Palette Tables

**What must be replicated exactly**:
- All ~50 S-52 color tokens
- Day/Dusk/Night variants
- Palette switching at runtime

**Rust implementation**:
```rust
pub const S52_COLORS: &[(&str, [RGB; 3])] = &[
    ("DEPSC", [
        RGB { r: 163, g: 204, b: 204 },  // Day
        RGB { r: 102, g: 102, b: 102 },  // Dusk
        RGB { r: 26, g: 26, b: 26 },     // Night
    ]),
    ("LANDA", [
        RGB { r: 255, g: 255, b: 204 },
        RGB { r: 153, g: 153, b: 102 },
        RGB { r: 38, g: 38, b: 25 },
    ]),
    // ... full palette
];

pub struct S52Palette {
    mode: PaletteMode,
    lookup: HashMap<&'static str, [RGB; 3]>,
}

impl S52Palette {
    pub fn new() -> Self {
        Self {
            mode: PaletteMode::Day,
            lookup: S52_COLORS.iter().cloned().collect(),
        }
    }

    pub fn get_color(&self, token: &str) -> RGB {
        let triple = self.lookup.get(token).expect("Unknown token");
        match self.mode {
            PaletteMode::Day => triple[0],
            PaletteMode::Dusk => triple[1],
            PaletteMode::Night => triple[2],
        }
    }
}
```

**GPU approach** (avoid re-tessellation on palette switch):
```wgsl
@group(0) @binding(0) var<uniform> palette: array<vec3<f32>, 50>;
@group(0) @binding(1) var<uniform> palette_mode: u32;

struct Vertex {
    @location(0) position: vec2<f32>,
    @location(1) color_index: u32,  // Index into palette
}

@fragment
fn fs_main(in: VertexOutput) -> @location(0) vec4<f32> {
    let color = palette[in.color_index];
    return vec4<f32>(color, 1.0);
}
```

---

### 9.6 Text Placement Rules

**What must be replicated**:
- Zoom-based decluttering (min_zoom per label)
- Priority system (high-priority labels visible first)
- Bounding box collision detection

**Rust implementation**:
```rust
pub fn declutter_labels(
    labels: &mut [Label],
    zoom_range: Range<f32>,
) {
    labels.sort_by_key(|l| Reverse(l.priority));
    let mut placed = Vec::new();

    for label in labels.iter_mut() {
        label.min_zoom = zoom_range.start;

        for zoom in (zoom_range.start..zoom_range.end).step_by(0.5) {
            let scaled_bbox = label.bbox.scaled_to_zoom(zoom);
            let overlaps = placed.iter().any(|other| {
                scaled_bbox.intersects(&other.bbox) &&
                other.min_zoom <= zoom
            });

            if !overlaps {
                label.min_zoom = zoom;
                placed.push(PlacedLabel {
                    bbox: scaled_bbox,
                    min_zoom: zoom,
                });
                break;
            }
        }
    }
}
```

**MSDF text rendering** (same as Nautograf):
- Use `msdf-atlas-gen` crate to generate atlas
- Store glyph metrics (advance, bearing, bounds)
- Render quads with SDF texture + threshold shader

---

### 9.7 Depth Contour & Safety Contour

**What must be replicated exactly**:
- DEPARE02 conditional area fill
- DEPCNT02 conditional contour style
- User-configurable safety depth
- Visual distinction (color + width)

**Critical safety requirement**:
- Safety contour MUST be visually prominent
- Shallow areas MUST be danger-colored
- Logic MUST match S-52 specification

**Rust implementation**: See sections 8.6 for DEPARE02/DEPCNT02 pseudocode.

---

### 9.8 Implementation Risks

**High priority**:
- **Safety contour logic** — wrong threshold = navigation hazard
- **S-52 compliance** — certification requires full CS procedures
- **Palette accuracy** — night mode critical for dark adaptation

**Medium priority**:
- **Symbol accuracy** — buoy/beacon misidentification = confusion
- **Text decluttering** — overlapping labels = chart clutter
- **Line patterns** — solid-only = missing navigational cues

**Low priority**:
- **Topology reconstruction** — if using oesenc, already handled
- **Performance** — Nautograf achieves 60 FPS on Raspberry Pi, WGPU should match

---

### 9.9 Recommended NavCore Architecture

```
┌─────────────────────────────────────────────────────────┐
│                   NavCore Renderer                      │
├─────────────────────────────────────────────────────────┤
│ SENC Parser (oesenc FFI or Rust impl)                  │
│   ↓                                                     │
│ Feature Model (S57Feature + Attributes)                │
│   ↓                                                     │
│ Style Resolver (CS procedures + S52Palette)            │
│   ↓                                                     │
│ Tessellator (lyon + earcut)                            │
│   ↓                                                     │
│ Vertex Buffers (position, color, uv, depth, ...)       │
│   ↓                                                     │
│ WGPU Render Pipeline (multi-pass: areas → lines → text)│
│   ↓                                                     │
│ Framebuffer (GPU output)                               │
└─────────────────────────────────────────────────────────┘
```

**Module dependencies**:
- `senc_parser` → `feature_model`
- `feature_model` + `s52_palette` → `style_resolver`
- `style_resolver` + `feature_model` → `tessellator`
- `tessellator` → `gpu_buffers`
- `gpu_buffers` + `wgpu_pipeline` → `render`

**Performance targets** (match Nautograf on Raspberry Pi 4):
- Parse: 1M features/sec (with caching)
- Tessellate: 100K triangles/frame
- Render: 60 FPS at 1080p
- Tile cache hit rate: >95%

---

## Appendices

### A. Key Code Locations Quick Reference

| Topic | File:Lines |
|-------|------------|
| Polygon loading from S57 | `chart.cpp:286–312` |
| Polygon tessellation (earcut) | `tessellator.cpp:54–106` |
| Depth area coloring | `tessellator.cpp:599–614` |
| Symbol atlas packing | `symbolimage.cpp:12–127` |
| Line tessellation | `tessellator.cpp:108–189` |
| Hardcoded color palette | `tessellator.cpp:12–26` |
| MSDF symbol rendering | `symbolimage.cpp:207–264` |
| Text vertex generation | `tessellator.cpp:417–527` |

### B. External Dependencies

| Library | Purpose | Version/Source |
|---------|---------|----------------|
| oesenc | S-57/SENC parsing | github.com/hornang/oesenc |
| Cap'n Proto | Data serialization | capnproto.org |
| mapbox/earcut.hpp | Polygon triangulation | github.com/mapbox/earcut.hpp |
| cutlines | Line clipping | github.com/hornang/cutlines |
| msdfgen | Distance field rendering | github.com/Chlumsky/msdfgen |
| msdf-atlas-gen | Font atlas generation | github.com/Chlumsky/msdf-atlas-gen |
| QtQuick Scene Graph | GPU rendering | Qt 6 |

### C. Nautograf Limitations vs S-52

| Feature | S-52 Requirement | Nautograf Status |
|---------|------------------|------------------|
| Conditional symbology | Full CS procedures | **Not implemented** |
| Safety contour | User-configurable | **Hardcoded 0.5m** |
| Color palettes | Day/Dusk/Night | **Day only (hardcoded)** |
| Line patterns | SOLD/DASH/DOTT/etc | **SOLD only** |
| Text decluttering | Priority-based | **Basic zoom sweep** |
| Symbol rotation | Dynamic | **Fixed orientation** |
| Area patterns | Hatching/stipple | **Solid fill only** |
| Light sectors | Arc rendering | **Not implemented** |

**Conclusion**: Nautograf is a **technology demonstrator**, not S-52 compliant renderer.
NavCore must implement missing features for certification and safe navigation use.

---

**End of Document**
