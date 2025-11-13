# NavCore Renderer Architecture Fixes & Improvements

**Status**: Action Items for Implementation
**Date**: 2025-11-13
**Priority**: Apply before starting implementation

---

## Critical Fixes (Apply Immediately)

### 1. Name Collisions

**Problem**: `style::priority::RenderPass` (enum) vs. `render::pass::RenderPass` (trait)

**Fix**:
```rust
// style/priority.rs
#[derive(Debug, Clone, Copy, PartialEq, Eq, PartialOrd, Ord)]
#[repr(u8)]
pub enum RenderStage {  // Renamed from RenderPass
    Geometry = 1,
    Symbols = 2,
    Text = 3,
    Overlay = 4,
}

// Update RenderOrder to use RenderStage
pub struct RenderOrder {
    pub stage: RenderStage,  // Renamed from pass
    pub priority: DisplayPriority,
}
```

### 2. Type Import Mismatches

**Problem**: `ColorAlpha` defined in `types.rs` but imported from `crate::style`

**Fix**: All modules must import consistently:
```rust
// Correct imports
use crate::types::{ColorAlpha, Color, GeoCoord, ProjectedCoord, ScreenCoord, Scale, ZoomLevel};

// Remove from style re-exports
```

### 3. Duplicate Viewport

**Problem**: `interaction::Viewport` and `render::state::Viewport` both defined

**Fix**:
- Keep only `interaction::Viewport`
- Remove from `render::state`
- Update `render::state::PipelineState` to use `interaction::Viewport`

```rust
// render/state.rs
use crate::interaction::Viewport;  // Use existing type

pub struct PipelineState {
    viewport: Viewport,  // No longer duplicate
    // ...
}
```

### 4. Missing Type Imports

**Problem**: Many modules reference `Scale`, `ZoomLevel`, `GeoCoord` without importing

**Fix**: Add explicit imports in every module header:
```rust
// Standard imports for coordinate types
use crate::types::{
    GeoCoord, ProjectedCoord, ScreenCoord,
    GeoBounds, ProjectedBounds,
    Scale, ZoomLevel, FeatureId, TileId,
    Color, ColorAlpha,
};
```

### 5. Public Re-exports Hygiene

**Fix in `lib.rs`**:
```rust
// Update re-exports after RenderPass rename
pub use style::priority::{DisplayPriority, RenderStage, RenderOrder};  // Not RenderPass
pub use render::pass::RenderPass;  // Keep trait name
```

---

## Architecture Improvements (High Value)

### 6. Attributes Performance

**Current**: `HashMap<AttributeKey, AttributeValue>` with string keys

**Problem**: String hashing is slow; S-57 uses numeric codes

**Fix**: Make `AttributeKey` a numeric newtype
```rust
// feature/attributes.rs
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
pub struct AttributeKey(u16);  // Numeric S-57 code

impl AttributeKey {
    // Standard S-57 codes
    pub const DRVAL1: Self = Self(131);  // Depth range value 1
    pub const DRVAL2: Self = Self(132);
    pub const VALSOU: Self = Self(191);
    pub const COLOUR: Self = Self(75);
    // ...

    /// Parse from S-57 code
    pub fn from_code(code: u16) -> Self {
        Self(code)
    }

    /// Parse from acronym (debug/tests only)
    pub fn from_str(s: &str) -> Option<Self> {
        ATTRIBUTE_NAMES.get(s).copied()
    }

    pub fn to_str(self) -> &'static str {
        ATTRIBUTE_CODES.get(&self.0).copied().unwrap_or("UNKNOWN")
    }
}

// Fast lookup tables (static)
static ATTRIBUTE_NAMES: LazyLock<HashMap<&str, AttributeKey>> = ...;
static ATTRIBUTE_CODES: LazyLock<HashMap<u16, &str>> = ...;
```

**Benefit**: ~3x faster attribute lookup, 50% less memory per feature

### 7. Use Lyon for Tessellation

**Current**: Custom earcut + line quad strips

**Problem**: Reimplementing robust tessellation is hard (joins, caps, winding, holes)

**Fix**: Adopt `lyon_tessellation` crate
```rust
// Cargo.toml
[dependencies]
lyon_tessellation = "1.0"

// tessellation/polygon.rs
use lyon_tessellation::{FillTessellator, FillOptions};
use lyon_tessellation::geometry_builder::simple_builder;

pub struct PolygonTessellator {
    tessellator: FillTessellator,
}

impl PolygonTessellator {
    pub fn tessellate(&mut self, geometry: &AreaGeometry, ...) -> Result<TessellationResult> {
        let mut geometry_builder = simple_builder(&mut output);
        self.tessellator.tessellate_polygon(
            polygon,
            &FillOptions::default(),
            &mut geometry_builder,
        )?;
        Ok(output)
    }
}

// tessellation/line.rs
use lyon_tessellation::{StrokeTessellator, StrokeOptions};

pub struct LineTessellator {
    tessellator: StrokeTessellator,
    options: StrokeOptions,
}
```

**Benefit**: Robust, tested, handles edge cases (self-intersections, joins, caps)

### 8. Split Symbol & Text Handling

**Current**: `PointTessellator` handles both symbols and text

**Problem**: Will entangle glyph metrics with sprite UVs

**Fix**: Separate concerns
```rust
// tessellation/symbol.rs
pub struct SymbolTessellator {
    atlas: SymbolAtlas,
}

impl SymbolTessellator {
    pub fn tessellate(&self, geometry: &PointGeometry, symbol_id: SymbolId)
        -> Result<TessellationResult>;
}

// tessellation/text.rs (new module)
pub trait TextLayout: Send + Sync {
    fn layout_text(&self, text: &str, font_size: f32) -> TextMesh;
}

pub struct TextTessellator {
    layout: Box<dyn TextLayout>,
}

// Stub implementation for MVP
pub struct SimpleTextLayout;  // Bitmap font atlas

// Future: HarfBuzz/ab_glyph
pub struct ShapedTextLayout {
    font: Font,
    shaper: HarfBuzzShaper,
}
```

### 9. Single GPU Backend for MVP

**Current**: GPU layer designed for both QtQuick and WGPU

**Problem**: Dual backend is 2x complexity upfront

**Fix**: Feature-gate backends
```rust
// Cargo.toml
[features]
default = ["backend_wgpu"]
backend_wgpu = ["wgpu", "raw-window-handle"]
backend_qtquick = []  # Future

# gpu/mod.rs
#[cfg(feature = "backend_wgpu")]
mod wgpu_backend;
#[cfg(feature = "backend_wgpu")]
pub use wgpu_backend::*;

#[cfg(feature = "backend_qtquick")]
mod qtquick_backend;
#[cfg(feature = "backend_qtquick")]
pub use qtquick_backend::*;
```

**Decision**: Start with WGPU (portable), add QtQuick later if needed

### 10. Simpler Cache Serialization

**Current**: Cap'n Proto for cache format

**Problem**: Extra toolchain step, schema churn during development

**Fix**: Start with `bincode`
```rust
// Cargo.toml
[dependencies]
bincode = "1.3"
serde = { version = "1.0", features = ["derive"] }

// cache/serialization.rs
use bincode::{serialize, deserialize};

impl SerializeCache for ChartCacheEntry {
    fn serialize<W: Write>(&self, writer: W) -> Result<()> {
        bincode::serialize_into(writer, self)?;
        Ok(())
    }
}

impl DeserializeCache for ChartCacheEntry {
    fn deserialize<R: Read>(reader: R) -> Result<Self> {
        Ok(bincode::deserialize_from(reader)?)
    }
}
```

**Migration path**: Profile later; if perf demands it, swap to Cap'n Proto v2

### 11. Gate Topology Reconstruction

**Current**: Always parse vector edge tables

**Problem**: Many SENC files don't need topology reconstruction

**Fix**: Make it optional
```rust
// senc/parser.rs
#[derive(Debug, Clone)]
pub struct ParseOptions {
    pub parse_geometry: bool,
    pub parse_attributes: bool,
    pub max_features: usize,
    pub reconstruct_topology: bool,  // NEW: default false
}

impl SencParser {
    pub fn parse_file(&self, path: P) -> Result<ParsedChart> {
        // ...
        let edge_table = if self.options.reconstruct_topology {
            Some(self.parse_edge_table(reader)?)
        } else {
            None
        };
        // ...
    }
}
```

---

## API Ergonomics

### 12. Memory Model Optimizations

```rust
// Use Arc<[T]> for immutable data
pub struct TileCacheEntry {
    pub features: Arc<[S57Feature]>,  // Shareable
    pub geometry: Vec<TessellationResult>,
    // ...
}

// Use SmallVec for short coordinate lists
use smallvec::SmallVec;

pub struct LineGeometry {
    pub coordinates: SmallVec<[GeoCoord; 8]>,  // Inline for <8 points
}

pub struct AreaGeometry {
    pub outer_ring: SmallVec<[GeoCoord; 16]>,
    pub inner_rings: Vec<SmallVec<[GeoCoord; 8]>>,
}
```

### 13. Local Origin Threshold

```rust
// projection/local_origin.rs
pub struct LocalOrigin {
    projection: Box<dyn GeoProjection>,
    reference: GeoCoord,
    reference_projected: ProjectedCoord,
    recentering_threshold: f64,  // NEW: meters
}

impl LocalOrigin {
    pub fn new(projection: Box<dyn GeoProjection>, reference: GeoCoord) -> Self {
        Self {
            projection,
            reference,
            reference_projected: projection.from_wgs84(reference),
            recentering_threshold: 5000.0,  // 5 km default
        }
    }

    pub fn set_recentering_threshold(&mut self, meters: f64) {
        self.recentering_threshold = meters;
    }

    pub fn needs_recentering(&self, viewport_center: GeoCoord) -> bool {
        let delta = self.projection.from_wgs84(viewport_center);
        let dx = delta.x - self.reference_projected.x;
        let dy = delta.y - self.reference_projected.y;
        (dx * dx + dy * dy).sqrt() > self.recentering_threshold
    }
}
```

### 14. Style Context

```rust
// style/lookup.rs
pub struct StyleContext {
    pub scale: Scale,
    pub palette_mode: PaletteMode,
    pub safety_contour: Option<f32>,  // Depth in meters
    pub display_category: DisplayCategory,
}

pub struct StyleResolver {
    lookup_table: Box<dyn LookUpTable>,
    palette: ColorPalette,
}

impl StyleResolver {
    /// Resolve style with evaluation context
    pub fn resolve(
        &self,
        feature: &S57Feature,
        ctx: &StyleContext,  // NEW: explicit context
    ) -> Result<LookUpPresentation>;
}
```

### 15. Tile Traversal Helpers

```rust
// types.rs
impl TileId {
    /// Get parent tile (zoom - 1)
    pub fn parent(self) -> Option<Self> {
        if self.zoom == 0 {
            None
        } else {
            Some(Self {
                x: self.x / 2,
                y: self.y / 2,
                zoom: self.zoom - 1,
            })
        }
    }

    /// Get four child tiles (zoom + 1)
    pub fn children(self) -> [Self; 4] {
        let zoom = self.zoom + 1;
        let x = self.x * 2;
        let y = self.y * 2;
        [
            Self { x, y, zoom },
            Self { x: x + 1, y, zoom },
            Self { x, y: y + 1, zoom },
            Self { x: x + 1, y: y + 1, zoom },
        ]
    }
}
```

### 16. Use `bitflags` for MaterialFlags

```rust
// Cargo.toml
[dependencies]
bitflags = "2.4"

// style/material.rs
use bitflags::bitflags;

bitflags! {
    #[derive(Debug, Clone, Copy, Default)]
    pub struct MaterialFlags: u8 {
        const DEPTH_TEST = 0b0001;
        const ALPHA_BLEND = 0b0010;
        const BACKFACE_CULL = 0b0100;
    }
}
```

### 17. UniformData Bytes Fix

```rust
// gpu/uniform.rs
pub trait UniformData: Copy + Send + Sync {
    fn size() -> usize;

    /// Write bytes to buffer
    fn write_bytes(&self, dst: &mut [u8]);  // Changed from as_bytes()
}

impl UniformData for FrameUniforms {
    fn size() -> usize {
        std::mem::size_of::<Self>()
    }

    fn write_bytes(&self, dst: &mut [u8]) {
        assert!(dst.len() >= Self::size());
        unsafe {
            std::ptr::copy_nonoverlapping(
                self as *const Self as *const u8,
                dst.as_mut_ptr(),
                Self::size(),
            );
        }
    }
}
```

### 18. ChartId for Multi-Chart

```rust
// types.rs
/// Chart identifier (for multi-chart systems)
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
pub struct ChartId(u32);

/// Feature identifier (unique within a chart)
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
pub struct FeatureId(u32);

/// Global feature reference
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
pub struct GlobalFeatureId {
    pub chart: ChartId,
    pub feature: FeatureId,
}
```

---

## Walking Skeleton (MVP Implementation Order)

Implement in this order for fastest "pixels on screen":

### Phase 1: Foundation (Week 1)
1. **Core types** (`types.rs`, `error.rs`)
2. **Basic geometry** (`feature/geometry.rs` - Point/Line/Area with bounds)
3. **SimpleMercator** (`projection/mercator.rs`)
4. **LocalOrigin** (`projection/local_origin.rs`)

### Phase 2: Rendering (Week 1-2)
5. **Camera/Viewport** (`interaction/camera.rs`, `interaction/viewport.rs` - ortho only)
6. **Lyon tessellation** (`tessellation/polygon.rs`, `tessellation/line.rs`)
7. **Hardcoded styles** (3-4 rules: DEPARE, LNDARE fills + lines)
8. **Single GeometryPass** (`render/pass.rs` - draw filled areas only)

### Phase 3: Demo (Week 2)
9. **In-memory tile cache** (skip serialization)
10. **Load one chart** (minimal SENC parser stub)
11. **Render DEPARE/LNDARE** at 60 FPS
12. **Test on Mac, then RPi**

---

## Implementation Risks

1. **GPU abstraction leakage**: Keep handles truly opaque; avoid "just one more method"
2. **Line/area bugs**: Don't reimplement tessellation—use lyon from day 1
3. **Attribute performance**: Profile early; numeric keys matter at scale
4. **Cache complexity**: Start simple (in-memory), add persistence later
5. **Multi-backend pain**: Resist temptation to support both QtQuick + WGPU early

---

## Proposed PR Scope

A small PR that:
1. Fixes all name/import conflicts (RenderPass → RenderStage, Viewport dedup)
2. Adds Cargo features (`backend_wgpu` default)
3. Scaffolds minimal `Cargo.toml` with lyon, bitflags, bincode
4. Adds numeric `AttributeKey` implementation
5. Drops in lyon-based tessellator stubs
6. Creates `examples/hello_depare.rs` with hardcoded render

**Estimated size**: 500-800 lines changed (mostly additions)

**Result**: Compiles, runs, shows blue DEPARE polygon → validates architecture
