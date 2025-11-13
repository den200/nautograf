# NavCore Renderer Architecture

**Module-Level Rust Architecture Plan**

This document defines the complete module hierarchy, public types, traits, and function signatures for NavCore's renderer implementation, based on the unified SENC rendering blueprint.

> **Note**: Critical naming fixes applied:
> - Renamed `style::priority::RenderPass` → `RenderStage` to avoid collision with `render::pass::RenderPass` trait
> - Unified `Viewport` type (use `interaction::Viewport` everywhere)
> - Fixed import paths for `ColorAlpha` and other types to use `crate::types`
>
> See `NAVCORE_RENDERER_FIXES.md` for complete list of improvements and implementation guidance.

---

## Table of Contents

1. [Module Hierarchy](#module-hierarchy)
2. [Core Types](#core-types)
3. [SENC Parsing Layer](#senc-parsing-layer)
4. [Feature Model](#feature-model)
5. [Styling & Portrayal](#styling--portrayal)
6. [Projection System](#projection-system)
7. [Tessellation Pipeline](#tessellation-pipeline)
8. [GPU Resource Management](#gpu-resource-management)
9. [Render Pipeline](#render-pipeline)
10. [Caching & Tiling](#caching--tiling)
11. [Interaction Layer](#interaction-layer)
12. [Error Handling](#error-handling)

---

## Module Hierarchy

```
navcore/src/
├── lib.rs                       # Public API re-exports
├── error.rs                     # Error types
├── types.rs                     # Common types
│
├── senc/                        # SENC parsing subsystem
│   ├── mod.rs
│   ├── parser.rs                # Main SENC parser
│   ├── records.rs               # Record type definitions
│   ├── decryption.rs            # OESU decryption interface
│   └── builder.rs               # SENC file builder
│
├── feature/                     # Feature model subsystem
│   ├── mod.rs
│   ├── model.rs                 # S57 feature representation
│   ├── attributes.rs            # Attribute types and values
│   ├── geometry.rs              # Geometry primitives
│   └── class.rs                 # S57 object class enumeration
│
├── style/                       # S-52 styling subsystem
│   ├── mod.rs
│   ├── lookup.rs                # Look-Up Presentation (LUP) tables
│   ├── material.rs              # Material definitions
│   ├── priority.rs              # Display priority system
│   ├── symbols.rs               # Symbol atlas management
│   └── palette.rs               # Color palette definitions
│
├── projection/                  # Coordinate transform subsystem
│   ├── mod.rs
│   ├── traits.rs                # Projection trait definitions
│   ├── mercator.rs              # Mercator projection variants
│   ├── cm93.rs                  # CM93 projection
│   ├── transverse.rs            # Transverse Mercator (UTM)
│   └── local_origin.rs          # Local origin management
│
├── tessellation/                # Geometry tessellation subsystem
│   ├── mod.rs
│   ├── polygon.rs               # Polygon triangulation
│   ├── line.rs                  # Line to quad strip conversion
│   ├── point.rs                 # Point symbol quads
│   └── vertex.rs                # Vertex format definitions
│
├── gpu/                         # GPU resource subsystem
│   ├── mod.rs
│   ├── buffer.rs                # VBO/IBO management
│   ├── texture.rs               # Texture atlas management
│   ├── uniform.rs               # Uniform buffer objects
│   └── handles.rs               # GPU resource handles
│
├── render/                      # Render pipeline subsystem
│   ├── mod.rs
│   ├── pipeline.rs              # Render pipeline orchestration
│   ├── pass.rs                  # Render pass definitions
│   ├── batch.rs                 # Draw call batching
│   ├── state.rs                 # Pipeline state management
│   └── frame.rs                 # Per-frame data
│
├── cache/                       # Caching & tiling subsystem
│   ├── mod.rs
│   ├── chart.rs                 # Chart-level cache
│   ├── tile.rs                  # Tile cache management
│   ├── eviction.rs              # Cache eviction policies
│   └── serialization.rs         # Cap'n Proto serialization
│
└── interaction/                 # Interaction subsystem
    ├── mod.rs
    ├── camera.rs                # Camera abstraction
    ├── viewport.rs              # Viewport management
    ├── query.rs                 # Spatial query interface
    └── transform.rs             # Screen-to-world transforms
```

---

## Core Types

### `types.rs`

```rust
/// Geographic coordinate in WGS84 (decimal degrees)
#[derive(Debug, Clone, Copy, PartialEq)]
pub struct GeoCoord {
    pub lat: f64,
    pub lon: f64,
}

/// Projected coordinate in meters (local origin)
#[derive(Debug, Clone, Copy, PartialEq)]
pub struct ProjectedCoord {
    pub x: f64,
    pub y: f64,
}

/// Screen coordinate in pixels
#[derive(Debug, Clone, Copy, PartialEq)]
pub struct ScreenCoord {
    pub x: f32,
    pub y: f32,
}

/// Axis-aligned bounding box (geographic)
#[derive(Debug, Clone, Copy, PartialEq)]
pub struct GeoBounds {
    pub min_lat: f64,
    pub max_lat: f64,
    pub min_lon: f64,
    pub max_lon: f64,
}

/// Axis-aligned bounding box (projected)
#[derive(Debug, Clone, Copy, PartialEq)]
pub struct ProjectedBounds {
    pub min_x: f64,
    pub max_x: f64,
    pub min_y: f64,
    pub max_y: f64,
}

/// RGB color (0-255)
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub struct Color {
    pub r: u8,
    pub g: u8,
    pub b: u8,
}

/// RGBA color (0-255)
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub struct ColorAlpha {
    pub r: u8,
    pub g: u8,
    pub b: u8,
    pub a: u8,
}

/// Chart scale (pixels per meter)
pub type Scale = f64;

/// Zoom level (logarithmic scale)
pub type ZoomLevel = f32;

/// Feature identifier
pub type FeatureId = u32;

/// Tile identifier
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
pub struct TileId {
    pub x: i32,
    pub y: i32,
    pub zoom: u8,
}
```

---

## SENC Parsing Layer

### `senc/mod.rs`

```rust
pub mod parser;
pub mod records;
pub mod decryption;
pub mod builder;

pub use parser::{SencParser, ParseOptions};
pub use records::{SencRecord, RecordType};
pub use decryption::DecryptionService;
```

### `senc/records.rs`

```rust
use crate::feature::{FeatureClass, GeometryType};
use crate::types::{FeatureId, GeoBounds};
use std::collections::HashMap;

/// SENC record type identifier (from blueprint)
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
#[repr(u8)]
pub enum RecordType {
    Header = 1,
    Metadata = 2,
    FeatureId = 64,
    FeatureAttribute = 65,
    GeometryPoint = 80,
    GeometryLine = 81,
    GeometryArea = 82,
    GeometryMulti = 83,
    VectorEdgeTable = 96,
    VectorConnectivityTable = 97,
}

/// Generic SENC record envelope
#[derive(Debug, Clone)]
pub enum SencRecord {
    Header(HeaderRecord),
    Metadata(MetadataRecord),
    FeatureId(FeatureIdRecord),
    FeatureAttribute(FeatureAttributeRecord),
    Geometry(GeometryRecord),
    VectorEdge(VectorEdgeRecord),
    Connectivity(ConnectivityRecord),
}

/// Header record (global chart metadata)
#[derive(Debug, Clone)]
pub struct HeaderRecord {
    pub version: u32,
    pub bounds: GeoBounds,
    pub native_scale: u32,
    pub sounding_datum: String,
    pub creation_date: String,
}

/// Metadata record
#[derive(Debug, Clone)]
pub struct MetadataRecord {
    pub key: String,
    pub value: String,
}

/// Feature ID record (starts new feature)
#[derive(Debug, Clone)]
pub struct FeatureIdRecord {
    pub id: FeatureId,
    pub class: FeatureClass,
    pub geometry_type: GeometryType,
    pub primitive_count: u32,
}

/// Feature attribute record
#[derive(Debug, Clone)]
pub struct FeatureAttributeRecord {
    pub feature_id: FeatureId,
    pub attributes: HashMap<String, AttributeValue>,
}

/// Attribute value (various S-57 types)
#[derive(Debug, Clone, PartialEq)]
pub enum AttributeValue {
    Integer(i32),
    Float(f64),
    String(String),
    List(Vec<String>),
}

/// Geometry record (unified for all types)
#[derive(Debug, Clone)]
pub struct GeometryRecord {
    pub feature_id: FeatureId,
    pub geometry_type: GeometryType,
    pub coordinates: Vec<GeoCoord>,
    pub rings: Vec<usize>, // Ring boundary indices for polygons
}

/// Vector edge table record
#[derive(Debug, Clone)]
pub struct VectorEdgeRecord {
    pub edge_id: u32,
    pub coordinates: Vec<GeoCoord>,
    pub connected_features: Vec<FeatureId>,
}

/// Connectivity table record
#[derive(Debug, Clone)]
pub struct ConnectivityRecord {
    pub node_id: u32,
    pub position: GeoCoord,
    pub connected_edges: Vec<u32>,
}
```

### `senc/parser.rs`

```rust
use crate::error::Result;
use crate::feature::S57Feature;
use crate::senc::records::{SencRecord, HeaderRecord};
use std::io::Read;
use std::path::Path;

/// Main SENC parser interface
pub struct SencParser {
    options: ParseOptions,
}

/// Parser configuration options
#[derive(Debug, Clone)]
pub struct ParseOptions {
    /// Parse full geometry or just bounding boxes
    pub parse_geometry: bool,
    /// Parse attributes or skip
    pub parse_attributes: bool,
    /// Maximum features to parse (0 = unlimited)
    pub max_features: usize,
    /// Enable vector edge reconstruction
    pub reconstruct_topology: bool,
}

impl SencParser {
    /// Create a new parser with default options
    pub fn new() -> Self;

    /// Create a parser with custom options
    pub fn with_options(options: ParseOptions) -> Self;

    /// Parse a SENC file from disk
    pub fn parse_file<P: AsRef<Path>>(&self, path: P) -> Result<ParsedChart>;

    /// Parse SENC data from a byte stream
    pub fn parse_stream<R: Read>(&self, reader: R) -> Result<ParsedChart>;

    /// Parse only the header (fast metadata retrieval)
    pub fn parse_header<R: Read>(&self, reader: R) -> Result<HeaderRecord>;

    /// Iterator-based streaming parse (low memory)
    pub fn parse_streaming<R: Read>(&self, reader: R) -> Result<RecordIterator<R>>;
}

/// Complete parsed chart
#[derive(Debug)]
pub struct ParsedChart {
    pub header: HeaderRecord,
    pub features: Vec<S57Feature>,
    pub edge_table: Option<EdgeTable>,
}

/// Edge table for topology reconstruction
#[derive(Debug)]
pub struct EdgeTable {
    pub edges: HashMap<u32, VectorEdgeRecord>,
    pub nodes: HashMap<u32, ConnectivityRecord>,
}

/// Streaming record iterator
pub struct RecordIterator<R: Read> {
    reader: R,
    options: ParseOptions,
}

impl<R: Read> Iterator for RecordIterator<R> {
    type Item = Result<SencRecord>;
    fn next(&mut self) -> Option<Self::Item>;
}
```

### `senc/decryption.rs`

```rust
use crate::error::Result;
use std::path::Path;
use std::process::Child;

/// Interface to oexserverd decryption service
pub trait DecryptionService {
    /// Decrypt an OESU file to SENC format
    fn decrypt<P: AsRef<Path>>(&self, oesu_path: P) -> Result<Vec<u8>>;

    /// Decrypt and stream SENC data
    fn decrypt_stream<P: AsRef<Path>>(&self, oesu_path: P) -> Result<DecryptionStream>;
}

/// External process-based decryption (calls oexserverd)
pub struct ExternalDecryption {
    binary_path: String,
}

impl ExternalDecryption {
    /// Create new external decryption service
    pub fn new<S: Into<String>>(binary_path: S) -> Self;

    /// Spawn oexserverd process
    fn spawn_process<P: AsRef<Path>>(&self, oesu_path: P) -> Result<Child>;
}

/// Streaming decryption output
pub struct DecryptionStream {
    process: Child,
}

impl DecryptionStream {
    /// Read decrypted SENC data
    pub fn read(&mut self, buf: &mut [u8]) -> Result<usize>;

    /// Check if decryption is complete
    pub fn is_complete(&self) -> bool;
}
```

---

## Feature Model

### `feature/mod.rs`

```rust
pub mod model;
pub mod attributes;
pub mod geometry;
pub mod class;

pub use model::S57Feature;
pub use attributes::{Attributes, AttributeKey};
pub use geometry::{Geometry, GeometryType};
pub use class::FeatureClass;
```

### `feature/model.rs`

```rust
use crate::feature::{FeatureClass, Geometry, Attributes};
use crate::style::LookUpPresentation;
use crate::types::{FeatureId, GeoBounds};

/// S-57 feature (unified representation)
#[derive(Debug, Clone)]
pub struct S57Feature {
    /// Unique feature identifier
    pub id: FeatureId,

    /// S-57 object class (DEPARE, LNDARE, etc.)
    pub class: FeatureClass,

    /// Geometry primitive
    pub geometry: Geometry,

    /// Feature attributes (key-value pairs)
    pub attributes: Attributes,

    /// Cached bounding box
    pub bounds: GeoBounds,

    /// Associated style reference (resolved at load time)
    pub style_ref: Option<LookUpPresentation>,
}

impl S57Feature {
    /// Create a new feature
    pub fn new(
        id: FeatureId,
        class: FeatureClass,
        geometry: Geometry,
    ) -> Self;

    /// Add an attribute
    pub fn add_attribute<K, V>(&mut self, key: K, value: V)
    where
        K: Into<String>,
        V: Into<AttributeValue>;

    /// Get an attribute by key
    pub fn get_attribute(&self, key: &str) -> Option<&AttributeValue>;

    /// Check if feature is visible at given scale
    pub fn is_visible_at_scale(&self, scale: Scale) -> bool;

    /// Compute bounding box from geometry
    pub fn compute_bounds(&self) -> GeoBounds;

    /// Check if feature intersects bounds
    pub fn intersects(&self, bounds: &GeoBounds) -> bool;
}
```

### `feature/geometry.rs`

```rust
use crate::types::{GeoCoord, GeoBounds};

/// Geometry primitive type
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
pub enum GeometryType {
    Point,
    Line,
    Area,
    Multi,
}

/// Unified geometry container
#[derive(Debug, Clone)]
pub enum Geometry {
    Point(PointGeometry),
    Line(LineGeometry),
    Area(AreaGeometry),
    Multi(MultiGeometry),
}

/// Point geometry (single coordinate)
#[derive(Debug, Clone)]
pub struct PointGeometry {
    pub position: GeoCoord,
}

/// Line geometry (open polyline)
#[derive(Debug, Clone)]
pub struct LineGeometry {
    pub coordinates: Vec<GeoCoord>,
}

/// Area geometry (polygon with optional holes)
#[derive(Debug, Clone)]
pub struct AreaGeometry {
    /// Outer ring (counter-clockwise winding)
    pub outer_ring: Vec<GeoCoord>,

    /// Inner rings / holes (clockwise winding)
    pub inner_rings: Vec<Vec<GeoCoord>>,
}

/// Multi-part geometry
#[derive(Debug, Clone)]
pub struct MultiGeometry {
    pub parts: Vec<Geometry>,
}

impl Geometry {
    /// Get geometry type
    pub fn geometry_type(&self) -> GeometryType;

    /// Compute bounding box
    pub fn bounds(&self) -> GeoBounds;

    /// Get total vertex count
    pub fn vertex_count(&self) -> usize;

    /// Simplify geometry (Douglas-Peucker)
    pub fn simplify(&self, tolerance: f64) -> Self;

    /// Check if geometry is valid
    pub fn is_valid(&self) -> bool;
}
```

### `feature/class.rs`

```rust
/// S-57 object class enumeration
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
#[repr(u16)]
pub enum FeatureClass {
    // Water features
    Depare = 42,      // Depth area
    Drgare = 46,      // Dredged area
    Lndare = 71,      // Land area
    Unsare = 154,     // Unsurveyed area

    // Navigation aids
    Boyspp = 14,      // Buoy, special purpose
    Boysaw = 13,      // Buoy, safe water
    Bcnlat = 8,       // Beacon, lateral
    Lights = 75,      // Light

    // Obstructions
    Obstrn = 86,      // Obstruction
    Wrecks = 159,     // Wreck
    Uwtroc = 153,     // Underwater rock

    // Aids to navigation
    Topmar = 144,     // Top mark
    Daymar = 39,      // Daymark

    // Administrative
    Resare = 112,     // Restricted area
    Achare = 1,       // Anchorage area
    Fairwy = 51,      // Fairway

    // Placeholder for unknown types
    Unknown = 0,
}

impl FeatureClass {
    /// Parse from S-57 integer code
    pub fn from_code(code: u16) -> Self;

    /// Get S-57 integer code
    pub fn to_code(self) -> u16;

    /// Get human-readable name
    pub fn name(self) -> &'static str;

    /// Get feature category
    pub fn category(self) -> FeatureCategory;
}

/// High-level feature category
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum FeatureCategory {
    Water,
    Land,
    NavigationAid,
    Obstruction,
    Administrative,
    Other,
}
```

### `feature/attributes.rs`

```rust
use std::collections::HashMap;

/// Feature attributes container
pub type Attributes = HashMap<AttributeKey, AttributeValue>;

/// Standard S-57 attribute keys
#[derive(Debug, Clone, PartialEq, Eq, Hash)]
pub enum AttributeKey {
    // Depth/height
    Drval1,    // Depth range value 1
    Drval2,    // Depth range value 2
    Valsou,    // Value of sounding

    // Color
    Colour,

    // Category
    Catlit,    // Category of light
    Catlam,    // Category of landmark
    Catobs,    // Category of obstruction

    // Names
    Objnam,    // Object name
    Nobjnm,    // National object name

    // Status
    Status,

    // Custom key
    Custom(String),
}

/// Attribute value (multiple types)
#[derive(Debug, Clone, PartialEq)]
pub enum AttributeValue {
    Integer(i32),
    Float(f64),
    String(String),
    List(Vec<String>),
}

impl AttributeKey {
    /// Parse from S-57 attribute code
    pub fn from_str(s: &str) -> Self;

    /// Get attribute code string
    pub fn as_str(&self) -> &str;
}

impl AttributeValue {
    /// Try to get as integer
    pub fn as_integer(&self) -> Option<i32>;

    /// Try to get as float
    pub fn as_float(&self) -> Option<f64>;

    /// Try to get as string
    pub fn as_string(&self) -> Option<&str>;

    /// Try to get as list
    pub fn as_list(&self) -> Option<&[String]>;
}
```

---

## Styling & Portrayal

### `style/mod.rs`

```rust
pub mod lookup;
pub mod material;
pub mod priority;
pub mod symbols;
pub mod palette;

pub use lookup::{LookUpPresentation, StyleResolver};
pub use material::{Material, MaterialType};
pub use priority::{DisplayPriority, RenderOrder, RenderStage};
pub use symbols::{SymbolAtlas, SymbolId};
pub use palette::{ColorPalette, PaletteColor};
```

### `style/lookup.rs`

```rust
use crate::feature::{FeatureClass, GeometryType, Attributes};
use crate::style::{Material, DisplayPriority};
use crate::error::Result;

/// Look-Up Presentation (LUP) table interface
pub trait LookUpTable {
    /// Look up style rules for a feature
    fn lookup(
        &self,
        class: FeatureClass,
        geometry_type: GeometryType,
        attributes: &Attributes,
    ) -> Option<LookUpPresentation>;
}

/// Look-Up Presentation (style reference)
#[derive(Debug, Clone)]
pub struct LookUpPresentation {
    /// Display priority (0-9)
    pub priority: DisplayPriority,

    /// Material definition
    pub material: Material,

    /// Visibility range (min/max scale)
    pub scale_min: Option<Scale>,
    pub scale_max: Option<Scale>,

    /// Rule type
    pub rule_type: RuleType,
}

/// S-52 rule type
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum RuleType {
    /// Simple point symbol
    Simplified,

    /// Paper chart symbol
    PaperChart,

    /// Complex conditional rule
    Conditional,
}

/// Style resolver (S-52 implementation)
pub struct StyleResolver {
    lookup_table: Box<dyn LookUpTable>,
    palette: ColorPalette,
}

impl StyleResolver {
    /// Create new resolver with built-in S-52 tables
    pub fn new() -> Self;

    /// Create resolver with custom lookup table
    pub fn with_lookup_table(table: Box<dyn LookUpTable>) -> Self;

    /// Resolve style for a feature
    pub fn resolve(&self, feature: &S57Feature) -> Result<LookUpPresentation>;

    /// Load symbols from XML file
    pub fn load_symbols<P: AsRef<Path>>(&mut self, path: P) -> Result<()>;

    /// Set color palette
    pub fn set_palette(&mut self, palette: ColorPalette);
}

/// Built-in S-52 lookup table
pub struct S52LookUpTable {
    rules: HashMap<(FeatureClass, GeometryType), Vec<Rule>>,
}

impl S52LookUpTable {
    /// Load from embedded resources
    pub fn load_embedded() -> Result<Self>;

    /// Load from external file
    pub fn load_from_file<P: AsRef<Path>>(path: P) -> Result<Self>;
}

/// S-52 presentation rule
#[derive(Debug, Clone)]
struct Rule {
    pattern: RulePattern,
    presentation: LookUpPresentation,
}

/// Rule matching pattern
#[derive(Debug, Clone)]
struct RulePattern {
    class: FeatureClass,
    geometry_type: GeometryType,
    attribute_filter: Option<AttributeFilter>,
}

/// Attribute filter for conditional rules
#[derive(Debug, Clone)]
pub struct AttributeFilter {
    key: AttributeKey,
    value: AttributeValue,
}
```

### `style/material.rs`

```rust
use crate::types::{Color, ColorAlpha};
use crate::style::SymbolId;

/// Material definition (how to render a feature)
#[derive(Debug, Clone)]
pub struct Material {
    /// Material type
    pub material_type: MaterialType,

    /// Base color
    pub color: ColorAlpha,

    /// Line width (for lines)
    pub line_width: Option<f32>,

    /// Symbol reference (for points)
    pub symbol: Option<SymbolId>,

    /// Pattern reference (for areas)
    pub pattern: Option<PatternId>,

    /// Render state flags
    pub flags: MaterialFlags,
}

/// Material type category
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum MaterialType {
    /// Solid fill
    SolidFill,

    /// Textured fill
    PatternFill,

    /// Solid line
    SolidLine,

    /// Dashed line
    DashedLine,

    /// Point symbol
    Symbol,

    /// Text label
    Text,
}

/// Pattern identifier
pub type PatternId = u32;

/// Material render flags
#[derive(Debug, Clone, Copy, Default)]
pub struct MaterialFlags {
    pub depth_test: bool,
    pub alpha_blend: bool,
    pub backface_cull: bool,
}

impl Material {
    /// Create solid fill material
    pub fn solid_fill(color: ColorAlpha) -> Self;

    /// Create line material
    pub fn line(color: ColorAlpha, width: f32) -> Self;

    /// Create symbol material
    pub fn symbol(symbol_id: SymbolId) -> Self;

    /// Create text material
    pub fn text(color: ColorAlpha, font_size: f32) -> Self;
}
```

### `style/priority.rs`

```rust
/// Display priority (S-52 standard)
#[derive(Debug, Clone, Copy, PartialEq, Eq, PartialOrd, Ord, Hash)]
#[repr(u8)]
pub enum DisplayPriority {
    NoData = 0,
    Group1 = 1,
    Area1 = 2,
    Area2 = 3,
    PointSimple = 4,
    LineSimple = 5,
    Area3 = 6,
    PointPaper = 7,
    LinePaper = 8,
    Mariners = 9,
}

/// Render order (stage + priority)
#[derive(Debug, Clone, Copy, PartialEq, Eq, PartialOrd, Ord)]
pub struct RenderOrder {
    pub stage: RenderStage,
    pub priority: DisplayPriority,
}

/// Render stage (geometry type category)
/// Note: Renamed from RenderPass to avoid collision with render::pass::RenderPass trait
#[derive(Debug, Clone, Copy, PartialEq, Eq, PartialOrd, Ord)]
#[repr(u8)]
pub enum RenderStage {
    Geometry = 1,
    Symbols = 2,
    Text = 3,
    Overlay = 4,
}
```

### `style/symbols.rs`

```rust
use crate::error::Result;
use crate::gpu::TextureHandle;
use crate::types::ScreenCoord;

/// Symbol identifier
pub type SymbolId = u32;

/// Symbol atlas (texture atlas for icons)
pub struct SymbolAtlas {
    texture: TextureHandle,
    symbols: HashMap<SymbolId, SymbolMetadata>,
}

/// Symbol metadata
#[derive(Debug, Clone)]
pub struct SymbolMetadata {
    pub id: SymbolId,
    pub name: String,
    pub uv_rect: UvRect,
    pub size: ScreenCoord,
    pub pivot: ScreenCoord,
}

/// UV texture coordinates
#[derive(Debug, Clone, Copy)]
pub struct UvRect {
    pub u_min: f32,
    pub v_min: f32,
    pub u_max: f32,
    pub v_max: f32,
}

impl SymbolAtlas {
    /// Create empty atlas
    pub fn new() -> Self;

    /// Load symbols from PNG sprite sheet
    pub fn load_sprite_sheet<P: AsRef<Path>>(
        &mut self,
        path: P,
        metadata: Vec<SymbolMetadata>,
    ) -> Result<()>;

    /// Get symbol metadata by ID
    pub fn get_symbol(&self, id: SymbolId) -> Option<&SymbolMetadata>;

    /// Get texture handle
    pub fn texture(&self) -> &TextureHandle;
}
```

### `style/palette.rs`

```rust
use crate::types::Color;

/// Color palette (S-52 day/dusk/night modes)
#[derive(Debug, Clone)]
pub struct ColorPalette {
    mode: PaletteMode,
    colors: HashMap<PaletteColor, Color>,
}

/// Palette mode
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum PaletteMode {
    Day,
    Dusk,
    Night,
}

/// Named palette colors (S-52 standard)
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
pub enum PaletteColor {
    DepthShallow,
    DepthSafety,
    DepthDeep,
    DepthDanger,
    Land,
    Water,
    SndgContour,
    Chblk,  // Chart black
    Chgrd,  // Chart gray dark
    // ... (full S-52 palette)
}

impl ColorPalette {
    /// Load default S-52 palette
    pub fn default() -> Self;

    /// Load palette from file
    pub fn load<P: AsRef<Path>>(path: P) -> Result<Self>;

    /// Set palette mode
    pub fn set_mode(&mut self, mode: PaletteMode);

    /// Get color by name
    pub fn get_color(&self, color: PaletteColor) -> Color;
}
```

---

## Projection System

### `projection/mod.rs`

```rust
pub mod traits;
pub mod mercator;
pub mod cm93;
pub mod transverse;
pub mod local_origin;

pub use traits::{GeoProjection, InverseProjection};
pub use mercator::{SimpleMercator, WebMercator};
pub use cm93::Cm93Mercator;
pub use transverse::TransverseMercator;
pub use local_origin::LocalOrigin;
```

### `projection/traits.rs`

```rust
use crate::types::{GeoCoord, ProjectedCoord, GeoBounds, ProjectedBounds};
use crate::error::Result;

/// Geographic projection trait
pub trait GeoProjection: Send + Sync {
    /// Project from WGS84 to planar coordinates
    fn from_wgs84(&self, coord: GeoCoord) -> ProjectedCoord;

    /// Project multiple coordinates (batch operation)
    fn from_wgs84_batch(&self, coords: &[GeoCoord]) -> Vec<ProjectedCoord> {
        coords.iter().map(|&c| self.from_wgs84(c)).collect()
    }

    /// Project bounding box
    fn project_bounds(&self, bounds: GeoBounds) -> ProjectedBounds;

    /// Get projection name
    fn name(&self) -> &str;
}

/// Inverse projection trait
pub trait InverseProjection: GeoProjection {
    /// Inverse project from planar to WGS84
    fn to_wgs84(&self, coord: ProjectedCoord) -> Result<GeoCoord>;

    /// Inverse project multiple coordinates
    fn to_wgs84_batch(&self, coords: &[ProjectedCoord]) -> Result<Vec<GeoCoord>> {
        coords.iter().map(|&c| self.to_wgs84(c)).collect()
    }
}
```

### `projection/mercator.rs`

```rust
use crate::projection::{GeoProjection, InverseProjection};
use crate::types::{GeoCoord, ProjectedCoord};
use crate::error::Result;

/// Constants for WGS84 ellipsoid
pub const WGS84_RADIUS: f64 = 6378137.0;
pub const MERCATOR_K0: f64 = 0.9996;
pub const DEGREE: f64 = std::f64::consts::PI / 180.0;

/// Simple Mercator projection (standard)
pub struct SimpleMercator {
    radius: f64,
    scale_factor: f64,
}

impl SimpleMercator {
    /// Create new Mercator projection
    pub fn new() -> Self;

    /// Create with custom ellipsoid radius
    pub fn with_radius(radius: f64) -> Self;

    /// Forward projection (lat/lon → x/y)
    fn project_lat(&self, lat: f64) -> f64;

    /// Inverse projection (y → lat)
    fn unproject_lat(&self, y: f64) -> f64;
}

impl GeoProjection for SimpleMercator {
    fn from_wgs84(&self, coord: GeoCoord) -> ProjectedCoord;
    fn project_bounds(&self, bounds: GeoBounds) -> ProjectedBounds;
    fn name(&self) -> &str;
}

impl InverseProjection for SimpleMercator {
    fn to_wgs84(&self, coord: ProjectedCoord) -> Result<GeoCoord>;
}

/// Web Mercator (EPSG:3857) - alternative variant
pub struct WebMercator;

impl WebMercator {
    pub fn new() -> Self;
}

impl GeoProjection for WebMercator {
    fn from_wgs84(&self, coord: GeoCoord) -> ProjectedCoord;
    fn project_bounds(&self, bounds: GeoBounds) -> ProjectedBounds;
    fn name(&self) -> &str;
}
```

### `projection/cm93.rs`

```rust
use crate::projection::{GeoProjection, InverseProjection};
use crate::types::{GeoCoord, ProjectedCoord};

/// CM93 chart projection (non-uniform scaling)
pub struct Cm93Mercator {
    base_projection: SimpleMercator,
    scale_x: f64,
    scale_y: f64,
}

impl Cm93Mercator {
    /// Create CM93 projection with scale factors
    pub fn new(scale_x: f64, scale_y: f64) -> Self;
}

impl GeoProjection for Cm93Mercator {
    fn from_wgs84(&self, coord: GeoCoord) -> ProjectedCoord;
    fn project_bounds(&self, bounds: GeoBounds) -> ProjectedBounds;
    fn name(&self) -> &str;
}
```

### `projection/transverse.rs`

```rust
use crate::projection::{GeoProjection, InverseProjection};
use crate::types::{GeoCoord, ProjectedCoord};

/// Transverse Mercator (UTM zones)
pub struct TransverseMercator {
    central_meridian: f64,
    false_easting: f64,
    false_northing: f64,
    scale_factor: f64,
}

impl TransverseMercator {
    /// Create UTM projection for given zone
    pub fn utm_zone(zone: u8, northern: bool) -> Self;

    /// Create with custom parameters
    pub fn new(
        central_meridian: f64,
        false_easting: f64,
        false_northing: f64,
        scale_factor: f64,
    ) -> Self;
}

impl GeoProjection for TransverseMercator {
    fn from_wgs84(&self, coord: GeoCoord) -> ProjectedCoord;
    fn project_bounds(&self, bounds: GeoBounds) -> ProjectedBounds;
    fn name(&self) -> &str;
}
```

### `projection/local_origin.rs`

```rust
use crate::projection::GeoProjection;
use crate::types::{GeoCoord, ProjectedCoord};

/// Local origin manager (minimizes floating-point error)
pub struct LocalOrigin {
    /// Base projection
    projection: Box<dyn GeoProjection>,

    /// Current reference point (center of viewport)
    reference: GeoCoord,

    /// Reference point in projected space
    reference_projected: ProjectedCoord,
}

impl LocalOrigin {
    /// Create local origin around reference point
    pub fn new(projection: Box<dyn GeoProjection>, reference: GeoCoord) -> Self;

    /// Update reference point (when panning far)
    pub fn set_reference(&mut self, reference: GeoCoord);

    /// Get current reference
    pub fn reference(&self) -> GeoCoord;

    /// Project relative to local origin
    pub fn project_local(&self, coord: GeoCoord) -> ProjectedCoord;

    /// Check if re-centering is needed (drift threshold)
    pub fn needs_recentering(&self, viewport_center: GeoCoord) -> bool;
}
```

---

## Tessellation Pipeline

### `tessellation/mod.rs`

```rust
pub mod polygon;
pub mod line;
pub mod point;
pub mod vertex;

pub use polygon::PolygonTessellator;
pub use line::LineTessellator;
pub use point::PointTessellator;
pub use vertex::{Vertex, VertexFormat};
```

### `tessellation/vertex.rs`

```rust
use crate::types::{ProjectedCoord, ColorAlpha};

/// Standard vertex format
#[repr(C)]
#[derive(Debug, Clone, Copy)]
pub struct Vertex {
    pub position: [f32; 3],  // x, y, z (depth)
    pub color: [u8; 4],       // RGBA
    pub uv: [f32; 2],         // Texture coordinates
}

/// Vertex format trait
pub trait VertexFormat: Copy + Send + Sync {
    /// Get byte size of vertex
    fn size() -> usize;

    /// Get vertex attribute layout
    fn layout() -> Vec<VertexAttribute>;
}

/// Vertex attribute descriptor
#[derive(Debug, Clone)]
pub struct VertexAttribute {
    pub location: u32,
    pub format: AttributeFormat,
    pub offset: usize,
}

/// Attribute data format
#[derive(Debug, Clone, Copy)]
pub enum AttributeFormat {
    Float32x2,
    Float32x3,
    Float32x4,
    Uint8x4Norm,
}

impl VertexFormat for Vertex {
    fn size() -> usize;
    fn layout() -> Vec<VertexAttribute>;
}
```

### `tessellation/polygon.rs`

```rust
use crate::feature::AreaGeometry;
use crate::tessellation::Vertex;
use crate::types::ColorAlpha;
use crate::error::Result;

/// Polygon tessellator (triangulation)
pub struct PolygonTessellator {
    /// Use earcut algorithm
    use_earcut: bool,
}

impl PolygonTessellator {
    /// Create new tessellator
    pub fn new() -> Self;

    /// Tessellate area geometry into triangles
    pub fn tessellate(
        &self,
        geometry: &AreaGeometry,
        color: ColorAlpha,
        depth: f32,
    ) -> Result<TessellationResult>;

    /// Tessellate with projection
    pub fn tessellate_projected<P: GeoProjection>(
        &self,
        geometry: &AreaGeometry,
        projection: &P,
        color: ColorAlpha,
        depth: f32,
    ) -> Result<TessellationResult>;
}

/// Tessellation output
#[derive(Debug)]
pub struct TessellationResult {
    pub vertices: Vec<Vertex>,
    pub indices: Vec<u32>,
}

impl TessellationResult {
    /// Get vertex count
    pub fn vertex_count(&self) -> usize;

    /// Get triangle count
    pub fn triangle_count(&self) -> usize;

    /// Get memory size (bytes)
    pub fn memory_size(&self) -> usize;
}
```

### `tessellation/line.rs`

```rust
use crate::feature::LineGeometry;
use crate::tessellation::{Vertex, TessellationResult};
use crate::types::ColorAlpha;
use crate::error::Result;

/// Line tessellator (quad strip with joins)
pub struct LineTessellator {
    /// Line width in pixels
    width: f32,

    /// Join style
    join_style: JoinStyle,

    /// Cap style
    cap_style: CapStyle,
}

/// Line join style
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum JoinStyle {
    Miter,
    Bevel,
    Round,
}

/// Line cap style
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum CapStyle {
    Butt,
    Square,
    Round,
}

impl LineTessellator {
    /// Create tessellator with default settings
    pub fn new(width: f32) -> Self;

    /// Set join style
    pub fn with_join_style(mut self, style: JoinStyle) -> Self;

    /// Set cap style
    pub fn with_cap_style(mut self, style: CapStyle) -> Self;

    /// Tessellate line geometry into quad strip
    pub fn tessellate(
        &self,
        geometry: &LineGeometry,
        color: ColorAlpha,
        depth: f32,
    ) -> Result<TessellationResult>;

    /// Tessellate with projection
    pub fn tessellate_projected<P: GeoProjection>(
        &self,
        geometry: &LineGeometry,
        projection: &P,
        color: ColorAlpha,
        depth: f32,
    ) -> Result<TessellationResult>;
}
```

### `tessellation/point.rs`

```rust
use crate::feature::PointGeometry;
use crate::style::SymbolId;
use crate::tessellation::{Vertex, TessellationResult};
use crate::types::{ColorAlpha, ScreenCoord};
use crate::error::Result;

/// Point tessellator (symbol quads)
pub struct PointTessellator;

impl PointTessellator {
    /// Create new tessellator
    pub fn new() -> Self;

    /// Tessellate point as symbol quad
    pub fn tessellate_symbol(
        &self,
        geometry: &PointGeometry,
        symbol_id: SymbolId,
        size: ScreenCoord,
        color: ColorAlpha,
        depth: f32,
    ) -> Result<TessellationResult>;

    /// Tessellate point as text quad
    pub fn tessellate_text(
        &self,
        geometry: &PointGeometry,
        text: &str,
        font_size: f32,
        color: ColorAlpha,
        depth: f32,
    ) -> Result<TessellationResult>;
}
```

---

## GPU Resource Management

### `gpu/mod.rs`

```rust
pub mod buffer;
pub mod texture;
pub mod uniform;
pub mod handles;

pub use buffer::{VertexBuffer, IndexBuffer, BufferUsage};
pub use texture::{Texture, TextureHandle, TextureFormat};
pub use uniform::{UniformBuffer, UniformData};
pub use handles::{GpuHandle, ResourcePool};
```

### `gpu/buffer.rs`

```rust
use crate::error::Result;
use crate::gpu::GpuHandle;

/// Vertex buffer object
pub struct VertexBuffer {
    handle: GpuHandle,
    size: usize,
    usage: BufferUsage,
}

/// Index buffer object
pub struct IndexBuffer {
    handle: GpuHandle,
    size: usize,
    index_type: IndexType,
    usage: BufferUsage,
}

/// Buffer usage hint
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum BufferUsage {
    Static,   // Written once, read many times
    Dynamic,  // Written occasionally, read many times
    Stream,   // Written every frame
}

/// Index type
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum IndexType {
    U16,
    U32,
}

impl VertexBuffer {
    /// Create empty vertex buffer
    pub fn new(size: usize, usage: BufferUsage) -> Result<Self>;

    /// Create and upload data
    pub fn with_data<T: Copy>(data: &[T], usage: BufferUsage) -> Result<Self>;

    /// Upload data to buffer
    pub fn upload<T: Copy>(&mut self, data: &[T]) -> Result<()>;

    /// Get buffer size
    pub fn size(&self) -> usize;

    /// Get GPU handle
    pub fn handle(&self) -> &GpuHandle;
}

impl IndexBuffer {
    /// Create empty index buffer
    pub fn new(size: usize, index_type: IndexType, usage: BufferUsage) -> Result<Self>;

    /// Create with U16 indices
    pub fn with_u16(data: &[u16], usage: BufferUsage) -> Result<Self>;

    /// Create with U32 indices
    pub fn with_u32(data: &[u32], usage: BufferUsage) -> Result<Self>;

    /// Upload indices
    pub fn upload_u16(&mut self, data: &[u16]) -> Result<()>;
    pub fn upload_u32(&mut self, data: &[u32]) -> Result<()>;

    /// Get index count
    pub fn index_count(&self) -> usize;

    /// Get GPU handle
    pub fn handle(&self) -> &GpuHandle;
}
```

### `gpu/texture.rs`

```rust
use crate::error::Result;
use crate::gpu::GpuHandle;
use std::path::Path;

/// Texture handle (opaque reference)
pub type TextureHandle = GpuHandle;

/// Texture object
pub struct Texture {
    handle: TextureHandle,
    width: u32,
    height: u32,
    format: TextureFormat,
}

/// Texture format
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum TextureFormat {
    Rgba8,
    Rgb8,
    R8,
    RgbaF32,
}

/// Texture sampling parameters
#[derive(Debug, Clone, Copy)]
pub struct SamplerParams {
    pub min_filter: FilterMode,
    pub mag_filter: FilterMode,
    pub wrap_u: WrapMode,
    pub wrap_v: WrapMode,
}

/// Filter mode
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum FilterMode {
    Nearest,
    Linear,
}

/// Wrap mode
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum WrapMode {
    Clamp,
    Repeat,
    Mirror,
}

impl Texture {
    /// Create empty texture
    pub fn new(
        width: u32,
        height: u32,
        format: TextureFormat,
    ) -> Result<Self>;

    /// Create and upload pixel data
    pub fn with_data(
        width: u32,
        height: u32,
        format: TextureFormat,
        data: &[u8],
    ) -> Result<Self>;

    /// Load from image file
    pub fn from_file<P: AsRef<Path>>(path: P) -> Result<Self>;

    /// Upload pixel data
    pub fn upload(&mut self, data: &[u8]) -> Result<()>;

    /// Get dimensions
    pub fn dimensions(&self) -> (u32, u32);

    /// Get handle
    pub fn handle(&self) -> &TextureHandle;
}
```

### `gpu/uniform.rs`

```rust
use crate::error::Result;
use crate::gpu::GpuHandle;

/// Uniform buffer object
pub struct UniformBuffer {
    handle: GpuHandle,
    size: usize,
}

/// Uniform data trait
pub trait UniformData: Copy + Send + Sync {
    /// Get byte size
    fn size() -> usize;

    /// Convert to bytes
    fn as_bytes(&self) -> &[u8];
}

impl UniformBuffer {
    /// Create new uniform buffer
    pub fn new<T: UniformData>() -> Result<Self>;

    /// Upload uniform data
    pub fn upload<T: UniformData>(&mut self, data: &T) -> Result<()>;

    /// Get GPU handle
    pub fn handle(&self) -> &GpuHandle;
}

/// Per-frame uniform data
#[repr(C, align(16))]
#[derive(Debug, Clone, Copy)]
pub struct FrameUniforms {
    pub projection_matrix: [[f32; 4]; 4],
    pub view_matrix: [[f32; 4]; 4],
    pub viewport_size: [f32; 2],
    pub zoom_level: f32,
    pub _padding: f32,
}

impl UniformData for FrameUniforms {
    fn size() -> usize;
    fn as_bytes(&self) -> &[u8];
}

/// Per-draw uniform data
#[repr(C, align(16))]
#[derive(Debug, Clone, Copy)]
pub struct DrawUniforms {
    pub model_matrix: [[f32; 4]; 4],
    pub color_override: [f32; 4],
    pub depth: f32,
    pub _padding: [f32; 3],
}

impl UniformData for DrawUniforms {
    fn size() -> usize;
    fn as_bytes(&self) -> &[u8];
}
```

### `gpu/handles.rs`

```rust
use std::sync::Arc;

/// Opaque GPU resource handle
#[derive(Debug, Clone, PartialEq, Eq, Hash)]
pub struct GpuHandle(Arc<GpuHandleInner>);

#[derive(Debug, PartialEq, Eq, Hash)]
struct GpuHandleInner {
    id: u64,
    resource_type: ResourceType,
}

/// GPU resource type
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
enum ResourceType {
    Buffer,
    Texture,
    Sampler,
}

/// GPU resource pool (manages lifetime)
pub struct ResourcePool {
    buffers: HashMap<u64, BufferResource>,
    textures: HashMap<u64, TextureResource>,
    next_id: u64,
}

impl ResourcePool {
    /// Create new resource pool
    pub fn new() -> Self;

    /// Allocate buffer handle
    pub fn allocate_buffer(&mut self) -> GpuHandle;

    /// Allocate texture handle
    pub fn allocate_texture(&mut self) -> GpuHandle;

    /// Release resource
    pub fn release(&mut self, handle: GpuHandle);

    /// Collect unused resources
    pub fn collect_garbage(&mut self);
}
```

---

## Render Pipeline

### `render/mod.rs`

```rust
pub mod pipeline;
pub mod pass;
pub mod batch;
pub mod state;
pub mod frame;

pub use pipeline::RenderPipeline;
pub use pass::{RenderPass, PassDescriptor};
pub use batch::{DrawBatch, DrawCall};
pub use state::PipelineState;
pub use frame::FrameData;
```

### `render/pipeline.rs`

```rust
use crate::error::Result;
use crate::render::{RenderPass, FrameData, PipelineState};
use crate::feature::S57Feature;
use crate::projection::GeoProjection;
use crate::style::StyleResolver;
use crate::cache::TileCache;

/// Main render pipeline orchestrator
pub struct RenderPipeline {
    /// Style resolver
    style_resolver: StyleResolver,

    /// Render passes (ordered)
    passes: Vec<Box<dyn RenderPass>>,

    /// Pipeline state
    state: PipelineState,
}

impl RenderPipeline {
    /// Create new render pipeline
    pub fn new(style_resolver: StyleResolver) -> Self;

    /// Add render pass
    pub fn add_pass<P: RenderPass + 'static>(&mut self, pass: P);

    /// Render features for current viewport
    pub fn render(
        &mut self,
        features: &[S57Feature],
        projection: &dyn GeoProjection,
        frame_data: &FrameData,
    ) -> Result<()>;

    /// Render from tile cache (optimized path)
    pub fn render_cached(
        &mut self,
        cache: &TileCache,
        frame_data: &FrameData,
    ) -> Result<()>;

    /// Clear render state
    pub fn clear(&mut self);
}
```

### `render/pass.rs`

```rust
use crate::error::Result;
use crate::render::{DrawBatch, FrameData};
use crate::style::RenderOrder;

/// Render pass trait
pub trait RenderPass: Send + Sync {
    /// Get pass name
    fn name(&self) -> &str;

    /// Get render order
    fn order(&self) -> RenderOrder;

    /// Execute render pass
    fn execute(
        &mut self,
        batch: &DrawBatch,
        frame_data: &FrameData,
    ) -> Result<()>;

    /// Setup pass state (called once per frame)
    fn setup(&mut self, frame_data: &FrameData) -> Result<()>;

    /// Cleanup pass state
    fn cleanup(&mut self) -> Result<()>;
}

/// Pass descriptor (configuration)
#[derive(Debug, Clone)]
pub struct PassDescriptor {
    pub name: String,
    pub order: RenderOrder,
    pub clear_color: Option<ColorAlpha>,
    pub clear_depth: bool,
    pub depth_test: bool,
    pub blend: bool,
}

/// Geometry pass (areas and lines)
pub struct GeometryPass {
    descriptor: PassDescriptor,
}

impl GeometryPass {
    pub fn new() -> Self;
}

impl RenderPass for GeometryPass {
    fn name(&self) -> &str;
    fn order(&self) -> RenderOrder;
    fn execute(&mut self, batch: &DrawBatch, frame_data: &FrameData) -> Result<()>;
    fn setup(&mut self, frame_data: &FrameData) -> Result<()>;
    fn cleanup(&mut self) -> Result<()>;
}

/// Symbol pass (buoys, lights, etc.)
pub struct SymbolPass {
    descriptor: PassDescriptor,
}

impl SymbolPass {
    pub fn new() -> Self;
}

impl RenderPass for SymbolPass {
    fn name(&self) -> &str;
    fn order(&self) -> RenderOrder;
    fn execute(&mut self, batch: &DrawBatch, frame_data: &FrameData) -> Result<()>;
    fn setup(&mut self, frame_data: &FrameData) -> Result<()>;
    fn cleanup(&mut self) -> Result<()>;
}

/// Text pass (labels and annotations)
pub struct TextPass {
    descriptor: PassDescriptor,
}

impl TextPass {
    pub fn new() -> Self;
}

impl RenderPass for TextPass {
    fn name(&self) -> &str;
    fn order(&self) -> RenderOrder;
    fn execute(&mut self, batch: &DrawBatch, frame_data: &FrameData) -> Result<()>;
    fn setup(&mut self, frame_data: &FrameData) -> Result<()>;
    fn cleanup(&mut self) -> Result<()>;
}
```

### `render/batch.rs`

```rust
use crate::style::{Material, DisplayPriority};
use crate::gpu::{VertexBuffer, IndexBuffer};
use crate::types::ProjectedBounds;

/// Draw call batch (collects geometry by material)
pub struct DrawBatch {
    calls: Vec<DrawCall>,
}

/// Single draw call
#[derive(Debug)]
pub struct DrawCall {
    /// Vertex buffer
    pub vertices: VertexBuffer,

    /// Index buffer (optional)
    pub indices: Option<IndexBuffer>,

    /// Material
    pub material: Material,

    /// Display priority
    pub priority: DisplayPriority,

    /// Bounding box (for culling)
    pub bounds: ProjectedBounds,

    /// Draw parameters
    pub params: DrawParams,
}

/// Draw parameters
#[derive(Debug, Clone, Copy)]
pub struct DrawParams {
    pub vertex_offset: u32,
    pub vertex_count: u32,
    pub index_offset: u32,
    pub index_count: u32,
}

impl DrawBatch {
    /// Create empty batch
    pub fn new() -> Self;

    /// Add draw call
    pub fn add(&mut self, call: DrawCall);

    /// Sort calls by priority and material (minimize state changes)
    pub fn sort(&mut self);

    /// Get draw calls
    pub fn calls(&self) -> &[DrawCall];

    /// Clear batch
    pub fn clear(&mut self);
}
```

### `render/state.rs`

```rust
use crate::interaction::Viewport;
use crate::gpu::GpuHandle;

/// Pipeline state (tracks current GPU state)
pub struct PipelineState {
    /// Current viewport
    viewport: Viewport,

    /// Depth test enabled
    depth_test: bool,

    /// Blending enabled
    blend: bool,

    /// Backface culling
    cull_face: bool,

    /// Bound vertex buffer
    bound_vbo: Option<GpuHandle>,

    /// Bound index buffer
    bound_ibo: Option<GpuHandle>,
}

impl PipelineState {
    /// Create default state
    pub fn new() -> Self;

    /// Set viewport
    pub fn set_viewport(&mut self, viewport: Viewport);

    /// Enable/disable depth test
    pub fn set_depth_test(&mut self, enabled: bool);

    /// Enable/disable blending
    pub fn set_blend(&mut self, enabled: bool);

    /// Bind vertex buffer (no-op if already bound)
    pub fn bind_vertex_buffer(&mut self, handle: &GpuHandle);

    /// Bind index buffer
    pub fn bind_index_buffer(&mut self, handle: &GpuHandle);

    /// Reset to default state
    pub fn reset(&mut self);
}
```

### `render/frame.rs`

```rust
use crate::interaction::{Camera, Viewport};
use crate::types::{GeoBounds, Scale};
use crate::projection::GeoProjection;

/// Per-frame rendering data
pub struct FrameData {
    /// Frame number (monotonic counter)
    pub frame_number: u64,

    /// Camera state
    pub camera: Camera,

    /// Viewport
    pub viewport: Viewport,

    /// Visible bounds (geographic)
    pub visible_bounds: GeoBounds,

    /// Current scale (pixels per meter)
    pub scale: Scale,

    /// Current zoom level
    pub zoom_level: ZoomLevel,

    /// Projection
    pub projection: Box<dyn GeoProjection>,

    /// Time delta (seconds)
    pub delta_time: f32,
}

impl FrameData {
    /// Create new frame data
    pub fn new(
        frame_number: u64,
        camera: Camera,
        viewport: Viewport,
        projection: Box<dyn GeoProjection>,
    ) -> Self;

    /// Update visible bounds from camera
    pub fn update_visible_bounds(&mut self);

    /// Check if point is visible
    pub fn is_visible(&self, coord: GeoCoord) -> bool;

    /// Check if bounds intersect viewport
    pub fn intersects(&self, bounds: &GeoBounds) -> bool;
}
```

---

## Caching & Tiling

### `cache/mod.rs`

```rust
pub mod chart;
pub mod tile;
pub mod eviction;
pub mod serialization;

pub use chart::{ChartCache, ChartCacheEntry};
pub use tile::{TileCache, TileKey};
pub use eviction::{EvictionPolicy, LruPolicy};
pub use serialization::{SerializeCache, DeserializeCache};
```

### `cache/chart.rs`

```rust
use crate::feature::S57Feature;
use crate::senc::ParsedChart;
use crate::error::Result;
use std::path::{Path, PathBuf};

/// Chart-level cache (full parsed SENC)
pub struct ChartCache {
    cache_dir: PathBuf,
    entries: HashMap<String, ChartCacheEntry>,
}

/// Cached chart entry
#[derive(Debug)]
pub struct ChartCacheEntry {
    /// Chart identifier (path hash)
    pub id: String,

    /// Cached data
    pub data: ParsedChart,

    /// Cache timestamp
    pub cached_at: SystemTime,

    /// Memory size (bytes)
    pub memory_size: usize,
}

impl ChartCache {
    /// Create new chart cache
    pub fn new<P: AsRef<Path>>(cache_dir: P) -> Self;

    /// Load chart from cache or parse
    pub fn get_or_parse<P: AsRef<Path>>(
        &mut self,
        chart_path: P,
        parser: &SencParser,
    ) -> Result<&ParsedChart>;

    /// Get cached chart
    pub fn get(&self, id: &str) -> Option<&ParsedChart>;

    /// Insert chart into cache
    pub fn insert(&mut self, id: String, data: ParsedChart);

    /// Save cache to disk (Cap'n Proto binary)
    pub fn save(&self) -> Result<()>;

    /// Load cache from disk
    pub fn load(&mut self) -> Result<()>;

    /// Clear cache
    pub fn clear(&mut self);

    /// Get cache statistics
    pub fn stats(&self) -> CacheStats;
}

/// Cache statistics
#[derive(Debug, Clone)]
pub struct CacheStats {
    pub entry_count: usize,
    pub total_memory: usize,
    pub hit_count: u64,
    pub miss_count: u64,
}
```

### `cache/tile.rs`

```rust
use crate::feature::S57Feature;
use crate::types::{TileId, GeoBounds};
use crate::gpu::{VertexBuffer, IndexBuffer};
use crate::tessellation::TessellationResult;
use crate::error::Result;

/// Tile-level cache (viewport-specific geometry)
pub struct TileCache {
    tiles: HashMap<TileId, TileCacheEntry>,
    max_tiles: usize,
    eviction_policy: Box<dyn EvictionPolicy>,
}

/// Tile cache key
pub type TileKey = TileId;

/// Cached tile entry
#[derive(Debug)]
pub struct TileCacheEntry {
    /// Tile identifier
    pub id: TileId,

    /// Geographic bounds
    pub bounds: GeoBounds,

    /// Features in tile
    pub features: Vec<S57Feature>,

    /// Tessellated geometry (GPU-ready)
    pub geometry: Vec<TessellationResult>,

    /// GPU buffers (uploaded)
    pub vertex_buffer: Option<VertexBuffer>,
    pub index_buffer: Option<IndexBuffer>,

    /// Last access time
    pub last_accessed: Instant,

    /// Memory size
    pub memory_size: usize,
}

impl TileCache {
    /// Create new tile cache
    pub fn new(max_tiles: usize) -> Self;

    /// Get tile from cache
    pub fn get(&mut self, tile_id: TileId) -> Option<&TileCacheEntry>;

    /// Insert tile into cache
    pub fn insert(&mut self, entry: TileCacheEntry);

    /// Remove tile from cache
    pub fn remove(&mut self, tile_id: TileId);

    /// Get tiles intersecting bounds
    pub fn get_visible_tiles(&self, bounds: &GeoBounds) -> Vec<&TileCacheEntry>;

    /// Evict least recently used tiles
    pub fn evict(&mut self, count: usize);

    /// Clear all tiles
    pub fn clear(&mut self);

    /// Get cache statistics
    pub fn stats(&self) -> CacheStats;
}

impl TileCacheEntry {
    /// Create new tile entry
    pub fn new(id: TileId, bounds: GeoBounds, features: Vec<S57Feature>) -> Self;

    /// Tessellate geometry
    pub fn tessellate(&mut self, tessellators: &Tessellators) -> Result<()>;

    /// Upload to GPU
    pub fn upload_gpu(&mut self) -> Result<()>;

    /// Check if GPU resources are uploaded
    pub fn is_uploaded(&self) -> bool;
}
```

### `cache/eviction.rs`

```rust
use crate::cache::TileCacheEntry;
use std::time::Instant;

/// Cache eviction policy trait
pub trait EvictionPolicy: Send + Sync {
    /// Select entries to evict
    fn select_eviction(&self, entries: &[&TileCacheEntry], count: usize) -> Vec<TileId>;
}

/// Least Recently Used (LRU) eviction
pub struct LruPolicy;

impl EvictionPolicy for LruPolicy {
    fn select_eviction(&self, entries: &[&TileCacheEntry], count: usize) -> Vec<TileId>;
}

/// Least Frequently Used (LFU) eviction
pub struct LfuPolicy;

impl EvictionPolicy for LfuPolicy {
    fn select_eviction(&self, entries: &[&TileCacheEntry], count: usize) -> Vec<TileId>;
}

/// Size-based eviction (largest first)
pub struct SizeBasedPolicy;

impl EvictionPolicy for SizeBasedPolicy {
    fn select_eviction(&self, entries: &[&TileCacheEntry], count: usize) -> Vec<TileId>;
}
```

### `cache/serialization.rs`

```rust
use crate::error::Result;
use std::io::{Read, Write};

/// Serialize to Cap'n Proto binary
pub trait SerializeCache {
    /// Serialize to writer
    fn serialize<W: Write>(&self, writer: W) -> Result<()>;

    /// Serialize to byte vector
    fn serialize_to_vec(&self) -> Result<Vec<u8>>;
}

/// Deserialize from Cap'n Proto binary
pub trait DeserializeCache: Sized {
    /// Deserialize from reader
    fn deserialize<R: Read>(reader: R) -> Result<Self>;

    /// Deserialize from byte slice
    fn deserialize_from_slice(data: &[u8]) -> Result<Self>;
}
```

---

## Interaction Layer

### `interaction/mod.rs`

```rust
pub mod camera;
pub mod viewport;
pub mod query;
pub mod transform;

pub use camera::{Camera, CameraMode};
pub use viewport::{Viewport, ViewportManager};
pub use query::{SpatialQuery, QueryResult};
pub use transform::{Transform, CoordinateTransform};
```

### `interaction/camera.rs`

```rust
use crate::types::{GeoCoord, ProjectedCoord, ScreenCoord, Scale};
use crate::projection::LocalOrigin;

/// Camera abstraction (orthographic or perspective)
pub struct Camera {
    /// Camera mode
    mode: CameraMode,

    /// Center position (geographic)
    center: GeoCoord,

    /// Scale (pixels per meter)
    scale: Scale,

    /// Rotation (radians, clockwise from north)
    rotation: f32,

    /// Local origin for projection
    local_origin: LocalOrigin,
}

/// Camera mode
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum CameraMode {
    /// Orthographic (top-down, no perspective)
    Orthographic,

    /// Perspective (3D view)
    Perspective { fov: f32 },
}

impl Camera {
    /// Create orthographic camera
    pub fn orthographic(center: GeoCoord, scale: Scale) -> Self;

    /// Create perspective camera
    pub fn perspective(center: GeoCoord, scale: Scale, fov: f32) -> Self;

    /// Pan camera (relative movement in meters)
    pub fn pan(&mut self, delta: ProjectedCoord);

    /// Zoom camera (multiplicative factor)
    pub fn zoom(&mut self, factor: f32);

    /// Rotate camera (radians)
    pub fn rotate(&mut self, angle: f32);

    /// Set center position
    pub fn set_center(&mut self, center: GeoCoord);

    /// Set scale
    pub fn set_scale(&mut self, scale: Scale);

    /// Get center position
    pub fn center(&self) -> GeoCoord;

    /// Get scale
    pub fn scale(&self) -> Scale;

    /// Get rotation
    pub fn rotation(&self) -> f32;

    /// Get view matrix (4x4)
    pub fn view_matrix(&self) -> [[f32; 4]; 4];

    /// Get projection matrix (4x4)
    pub fn projection_matrix(&self, viewport_size: (u32, u32)) -> [[f32; 4]; 4];
}
```

### `interaction/viewport.rs`

```rust
use crate::types::{GeoBounds, ScreenCoord};
use crate::interaction::Camera;
use crate::projection::GeoProjection;

/// Viewport (screen region)
#[derive(Debug, Clone, Copy, PartialEq)]
pub struct Viewport {
    pub x: u32,
    pub y: u32,
    pub width: u32,
    pub height: u32,
}

/// Viewport manager
pub struct ViewportManager {
    viewport: Viewport,
}

impl ViewportManager {
    /// Create new viewport manager
    pub fn new(width: u32, height: u32) -> Self;

    /// Set viewport size
    pub fn set_size(&mut self, width: u32, height: u32);

    /// Get viewport
    pub fn viewport(&self) -> Viewport;

    /// Compute visible geographic bounds
    pub fn visible_bounds(
        &self,
        camera: &Camera,
        projection: &dyn GeoProjection,
    ) -> GeoBounds;

    /// Get aspect ratio
    pub fn aspect_ratio(&self) -> f32;
}

impl Viewport {
    /// Create new viewport
    pub fn new(x: u32, y: u32, width: u32, height: u32) -> Self;

    /// Check if screen coordinate is inside viewport
    pub fn contains(&self, coord: ScreenCoord) -> bool;

    /// Get center point
    pub fn center(&self) -> ScreenCoord;
}
```

### `interaction/query.rs`

```rust
use crate::types::{GeoCoord, ScreenCoord, GeoBounds};
use crate::feature::S57Feature;
use crate::interaction::Camera;
use crate::projection::GeoProjection;
use crate::error::Result;

/// Spatial query interface (pick features at point/region)
pub trait SpatialQuery {
    /// Query features at screen point
    fn query_point(
        &self,
        screen_pos: ScreenCoord,
        camera: &Camera,
        projection: &dyn GeoProjection,
    ) -> Result<Vec<QueryResult>>;

    /// Query features in geographic bounds
    fn query_bounds(&self, bounds: GeoBounds) -> Result<Vec<QueryResult>>;

    /// Query nearest feature to point (within radius)
    fn query_nearest(
        &self,
        screen_pos: ScreenCoord,
        max_distance: f32,
        camera: &Camera,
        projection: &dyn GeoProjection,
    ) -> Result<Option<QueryResult>>;
}

/// Query result
#[derive(Debug, Clone)]
pub struct QueryResult {
    /// Matched feature
    pub feature: S57Feature,

    /// Distance from query point (if applicable)
    pub distance: Option<f64>,

    /// Hit point (geographic coordinate)
    pub hit_point: Option<GeoCoord>,
}
```

### `interaction/transform.rs`

```rust
use crate::types::{GeoCoord, ProjectedCoord, ScreenCoord};
use crate::interaction::{Camera, Viewport};
use crate::projection::GeoProjection;
use crate::error::Result;

/// Coordinate transformation utilities
pub struct CoordinateTransform;

impl CoordinateTransform {
    /// Convert screen to geographic coordinates
    pub fn screen_to_geo(
        screen: ScreenCoord,
        viewport: &Viewport,
        camera: &Camera,
        projection: &dyn GeoProjection,
    ) -> Result<GeoCoord>;

    /// Convert geographic to screen coordinates
    pub fn geo_to_screen(
        geo: GeoCoord,
        viewport: &Viewport,
        camera: &Camera,
        projection: &dyn GeoProjection,
    ) -> ScreenCoord;

    /// Convert screen to projected coordinates
    pub fn screen_to_projected(
        screen: ScreenCoord,
        viewport: &Viewport,
        camera: &Camera,
    ) -> ProjectedCoord;

    /// Convert projected to screen coordinates
    pub fn projected_to_screen(
        projected: ProjectedCoord,
        viewport: &Viewport,
        camera: &Camera,
    ) -> ScreenCoord;
}

/// Transform matrix builder
pub struct Transform;

impl Transform {
    /// Build view matrix from camera
    pub fn view_matrix(camera: &Camera) -> [[f32; 4]; 4];

    /// Build orthographic projection matrix
    pub fn ortho_matrix(
        left: f32,
        right: f32,
        bottom: f32,
        top: f32,
        near: f32,
        far: f32,
    ) -> [[f32; 4]; 4];

    /// Build perspective projection matrix
    pub fn perspective_matrix(
        fov: f32,
        aspect: f32,
        near: f32,
        far: f32,
    ) -> [[f32; 4]; 4];

    /// Build model matrix (translation + rotation + scale)
    pub fn model_matrix(
        translation: [f32; 3],
        rotation: f32,
        scale: f32,
    ) -> [[f32; 4]; 4];
}
```

---

## Error Handling

### `error.rs`

```rust
use std::error::Error as StdError;
use std::fmt;
use std::io;

/// Result type alias
pub type Result<T> = std::result::Result<T, Error>;

/// NavCore renderer error
#[derive(Debug)]
pub enum Error {
    /// I/O error
    Io(io::Error),

    /// SENC parsing error
    ParseError(String),

    /// Projection error
    ProjectionError(String),

    /// Tessellation error
    TessellationError(String),

    /// GPU resource error
    GpuError(String),

    /// Render pipeline error
    RenderError(String),

    /// Cache error
    CacheError(String),

    /// Invalid parameter
    InvalidParameter(String),

    /// Feature not found
    NotFound(String),

    /// Unsupported operation
    Unsupported(String),
}

impl fmt::Display for Error {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result;
}

impl StdError for Error {
    fn source(&self) -> Option<&(dyn StdError + 'static)>;
}

impl From<io::Error> for Error {
    fn from(err: io::Error) -> Self;
}

// Convenience constructors
impl Error {
    pub fn parse<S: Into<String>>(msg: S) -> Self;
    pub fn projection<S: Into<String>>(msg: S) -> Self;
    pub fn tessellation<S: Into<String>>(msg: S) -> Self;
    pub fn gpu<S: Into<String>>(msg: S) -> Self;
    pub fn render<S: Into<String>>(msg: S) -> Self;
    pub fn cache<S: Into<String>>(msg: S) -> Self;
    pub fn invalid_param<S: Into<String>>(msg: S) -> Self;
    pub fn not_found<S: Into<String>>(msg: S) -> Self;
    pub fn unsupported<S: Into<String>>(msg: S) -> Self;
}
```

---

## Public API Surface

### `lib.rs`

```rust
//! # NavCore Renderer
//!
//! Complete SENC chart rendering pipeline for nautical navigation.
//!
//! ## Architecture
//!
//! The renderer follows a multi-stage pipeline:
//!
//! 1. **SENC Parsing** - Load and parse encrypted chart files
//! 2. **Feature Model** - Represent S-57 objects with geometry
//! 3. **Styling** - Apply S-52 presentation rules
//! 4. **Projection** - Transform WGS84 to screen space
//! 5. **Tessellation** - Convert geometry to GPU-ready meshes
//! 6. **Rendering** - Execute multi-pass draw pipeline
//! 7. **Caching** - Persist parsed and tessellated data
//!
//! ## Example
//!
//! ```rust,no_run
//! use navcore::{SencParser, RenderPipeline, SimpleMercator, Camera};
//!
//! // Parse chart
//! let parser = SencParser::new();
//! let chart = parser.parse_file("chart.senc")?;
//!
//! // Setup renderer
//! let projection = SimpleMercator::new();
//! let camera = Camera::orthographic(center, scale);
//! let mut pipeline = RenderPipeline::new(StyleResolver::new());
//!
//! // Render
//! pipeline.render(&chart.features, &projection, &frame_data)?;
//! ```

// Core types
pub mod error;
pub mod types;

// Subsystems
pub mod senc;
pub mod feature;
pub mod style;
pub mod projection;
pub mod tessellation;
pub mod gpu;
pub mod render;
pub mod cache;
pub mod interaction;

// Re-exports for convenience
pub use error::{Error, Result};

pub use senc::{SencParser, ParseOptions, ParsedChart};
pub use feature::{S57Feature, FeatureClass, Geometry, GeometryType};
pub use style::{StyleResolver, LookUpPresentation, Material, DisplayPriority, RenderStage};
pub use projection::{GeoProjection, SimpleMercator, LocalOrigin};
pub use tessellation::{PolygonTessellator, LineTessellator, PointTessellator};
pub use render::{RenderPipeline, RenderPass, FrameData};  // RenderPass is the trait
pub use cache::{ChartCache, TileCache};
pub use interaction::{Camera, Viewport, CoordinateTransform};

pub use types::{GeoCoord, ProjectedCoord, ScreenCoord, GeoBounds, TileId, Scale, ZoomLevel};
```

---

## Implementation Notes

### Async Considerations

Several modules are designed for async/parallel execution:

- **SENC Parsing**: `RecordIterator` supports streaming parse in background thread
- **Tessellation**: Each tile can tessellate independently (rayon parallel iterator)
- **Cache Loading**: Chart cache deserialization can happen async
- **GPU Upload**: Buffer uploads can be queued and executed async

### Platform Support

The architecture is GPU-backend agnostic. Concrete implementations can target:

- **QtQuick**: QSGGeometryNode + QSGMaterial (current Nautograf)
- **WGPU**: Portable GPU API (planned)
- **OpenGL**: Direct GL calls (OpenCPN compat)

### Memory Management

- Use `Arc` for shared resources (textures, buffers)
- GPU handles use reference counting for automatic cleanup
- Cache eviction prevents unbounded memory growth
- Tile-based rendering keeps memory footprint constant

### Performance Targets

- **Parse**: 1M features/sec (streaming, parallel)
- **Tessellation**: 100K triangles/frame (RPi 4)
- **Render**: 60 FPS at 1080p (RPi 4, 10K draw calls)
- **Cache Hit Rate**: >95% for typical navigation patterns

---

## Next Steps

1. **Implement Core Types** (`types.rs`, `error.rs`)
2. **SENC Parser** (records, streaming iterator)
3. **Projection System** (Mercator variants, local origin)
4. **Tessellation** (earcut, line strips, symbol quads)
5. **GPU Backend** (QtQuick first, then WGPU)
6. **Render Pipeline** (passes, batching, state management)
7. **Caching** (Cap'n Proto serialization, LRU eviction)
8. **Integration Tests** (end-to-end rendering validation)

---

**Document Version**: 1.0
**Date**: 2025-11-12
**Status**: Architecture Specification (Pre-Implementation)
