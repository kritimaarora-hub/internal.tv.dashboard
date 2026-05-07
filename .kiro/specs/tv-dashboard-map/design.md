# Design Document: TV Dashboard MAP

## Overview

This design describes a full-screen TV dashboard built as a single-page web application using HTML, CSS, and vanilla JavaScript with inline SVG. The dashboard renders six panels in a CSS Grid layout. The MAP section — the primary focus — displays an abstract road-network visualization using SVG cubic Bézier curves in vibrant colors on a dark background, a delivery scooter icon positioned along one of the paths, and a prominent "Total KMs travelled today" metric. The remaining five panels are color-coded placeholders with centered label text.

The application is a static front-end with no server-side component. It targets 1920×1080 TV displays viewed from 2–5 meters and requires zero user interaction.

### Key Design Decisions

| Decision | Choice | Rationale |
|---|---|---|
| Framework | Vanilla HTML/CSS/JS | No interactivity or state management needed; minimal bundle size; instant load on TV hardware |
| Road paths | Inline SVG with `<path>` elements using cubic Bézier curves | Native browser rendering, resolution-independent, easy to style with vibrant stroke colors |
| Scooter icon | Inline SVG illustration | Keeps the app self-contained with no external asset dependencies |
| Layout | CSS Grid | Clean two-dimensional layout that maps directly to the six-panel grid spec |
| Scaling | `viewBox`-based SVG + relative CSS units | Ensures proportional scaling across display sizes |
| KM value | Hardcoded constant in JS | No data source specified in requirements; easy to replace with a live feed later |

## Architecture

The application is a single HTML file (or a small set of static files) served to a browser running in full-screen/kiosk mode on a TV.

```mermaid
graph TD
    A[index.html] --> B[CSS Grid Layout]
    B --> C[MAP Section]
    B --> D[Achievement Bar]
    B --> E[Story Telling Engine]
    B --> F[Real Time Counter]
    B --> G[Trend Panel]
    B --> H[Fixed Facts]
    C --> I[SVG Road Visualization]
    C --> J[SVG Delivery Scooter]
    C --> K[KM Metric Overlay]
    I --> L[Bézier Path 1..N]
    J --> M[Scooter positioned via SVG transform]
```

### Grid Layout Structure

```mermaid
graph LR
    subgraph Dashboard Grid
        direction TB
        subgraph Top Row ~65% height
            MAP["MAP Section\n~50% width\n2 rows"]
            ACH["Achievement Bar\nyellow"]
            RTC["Real Time Counter\ndark blue\n2 rows"]
        end
        subgraph Middle
            STE["Story Telling Engine\ngreen"]
        end
        subgraph Bottom Rows
            TRD["Trend Panel\npink/purple"]
        end
        subgraph Footer
            FF["Fixed Facts\norange\nfull width"]
        end
    end
```

The CSS Grid uses named areas:

```
"map    achievement  counter"
"map    story        counter"
"trend  trend        trend"
"facts  facts        facts"
```

With column template `1fr 1fr 1fr` (MAP spans 2 columns via `grid-column: 1 / 2` with wider first column) and row template proportioned roughly `1fr 1fr 0.6fr 0.2fr`.

## Components and Interfaces

### 1. Dashboard Shell (`index.html` + CSS)

Responsible for the full-viewport grid layout and cursor hiding.

**CSS Grid definition:**
- `display: grid`
- `grid-template-columns: 50% 25% 25%` (approximate; MAP gets ~50%, remaining split between middle and right)
- `grid-template-rows: 40% 25% 25% 10%` (approximate; top two rows ~65% for MAP, bottom rows for Trend and Facts)
- `grid-template-areas` as shown above
- `width: 100vw; height: 100vh; overflow: hidden`
- `cursor: none` on body

### 2. Placeholder Panels

Five `<div>` elements, each with:
- A `grid-area` assignment matching its named area
- A background color per requirements (yellow, green, dark blue, pink/purple, orange)
- Centered label text using flexbox (`display: flex; align-items: center; justify-content: center`)
- Font size: `2rem` minimum for TV readability
- Light text color for dark backgrounds (Real Time Counter)

### 3. MAP Section Component

A `<div>` with `grid-area: map` containing:

#### 3a. Dark Background
- Background color: `#1a1a2e` (dark navy/charcoal)
- `position: relative` to allow absolute positioning of child layers

#### 3b. SVG Road Visualization
- An `<svg>` element with `viewBox="0 0 1000 800"` (aspect ratio matching the MAP section)
- `width: 100%; height: 100%` with `preserveAspectRatio="xMidYMid meet"`
- Contains 5–7 `<path>` elements using cubic Bézier curves (`C` commands)
- Each path has:
  - A distinct vibrant `stroke` color (e.g., `#ff3366`, `#00ccff`, `#66ff33`, `#ffcc00`, `#cc66ff`)
  - `stroke-width` between 4–8 (in viewBox units)
  - `fill: none`
  - `stroke-linecap: round; stroke-linejoin: round`
  - Optional glow effect via SVG `<filter>` with `feGaussianBlur`

#### 3c. Delivery Scooter
- An SVG group (`<g>`) containing a simplified scooter illustration (wheels, body, rider silhouette)
- Positioned using `transform="translate(x, y) rotate(angle)"` where:
  - `(x, y)` is a point sampled from one of the road paths
  - `angle` is derived from the path tangent at that point to orient the scooter along the road direction
- The position is computed in JavaScript using `SVGPathElement.getPointAtLength()` and tangent approximation via two nearby points

#### 3d. KM Metric Overlay
- A `<div>` absolutely positioned within the MAP section (bottom-left area)
- Contains:
  - Label: "Total KMs travelled today" in `1.2rem` light text
  - Value: A large numeric string (e.g., "1,248") in `3.5rem` bold white text
- Semi-transparent dark background behind the text for readability over the SVG paths

### 4. Scooter Positioning Logic (`script.js`)

```
function positionScooter(pathElement, t):
    // t is a fraction 0..1 along the path
    totalLength = pathElement.getTotalLength()
    point = pathElement.getPointAtLength(t * totalLength)
    
    // Tangent approximation
    delta = 0.01
    pointAhead = pathElement.getPointAtLength(min((t + delta), 1) * totalLength)
    angle = atan2(pointAhead.y - point.y, pointAhead.x - point.x) * (180 / PI)
    
    return { x: point.x, y: point.y, angle: angle }
```

This function is called once on page load to place the scooter at a fixed position (e.g., `t = 0.4`) on a chosen path.

## Data Models

This application has minimal data. The primary data is the KM metric value and the road path definitions.

### KM Metric

```typescript
interface KMMetric {
  label: string;    // "Total KMs travelled today"
  value: number;    // e.g., 1248
}
```

Currently hardcoded. The value is formatted with locale-appropriate thousand separators for display.

### Road Path Definition

```typescript
interface RoadPath {
  id: string;           // e.g., "path-1"
  d: string;            // SVG path data string (cubic Bézier curves)
  color: string;        // Stroke color hex value
  strokeWidth: number;  // Stroke width in viewBox units
}
```

Paths are defined as static data in the source. Each path's `d` attribute contains `M` (moveTo) and `C` (cubic Bézier curveTo) commands.

### Scooter Position

```typescript
interface ScooterPosition {
  pathId: string;   // Which road path the scooter sits on
  t: number;        // 0..1 fraction along the path length
  x: number;        // Computed x coordinate in SVG viewBox space
  y: number;        // Computed y coordinate in SVG viewBox space
  angle: number;    // Rotation angle in degrees, derived from path tangent
}
```

### Panel Definition

```typescript
interface PanelConfig {
  name: string;           // Display label
  gridArea: string;       // CSS grid-area value
  backgroundColor: string; // CSS color
  textColor: string;       // CSS color for label text
}
```


## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system — essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Road path configuration validity

*For any* set of road path definitions used in the Road Visualization, the set SHALL contain at least 4 paths, every path's `d` attribute SHALL contain at least one cubic Bézier curve command (`C`), and all path stroke colors SHALL be pairwise distinct.

**Validates: Requirements 4.1, 4.2**

### Property 2: Scooter positioning correctness

*For any* valid SVG path and *for any* parameter `t` in the range [0, 1], the `positionScooter` function SHALL return coordinates `(x, y)` that lie within the SVG viewBox bounds, and a rotation `angle` equal to the arctangent (in degrees) of the direction vector between two points sampled at `t` and `t + delta` along the path.

**Validates: Requirements 5.1, 5.3**

### Property 3: KM formatting round-trip

*For any* non-negative integer value, formatting it for the KM metric display and then stripping all non-digit characters SHALL yield a numeric string whose integer value equals the original input.

**Validates: Requirements 6.2**

## Error Handling

This application is a static display dashboard with no user input and no network requests (in the current scope). Error handling is minimal by design.

| Scenario | Handling |
|---|---|
| SVG path data is malformed | Paths are hardcoded and validated at build time. If a path fails to render, the browser silently skips it — no crash. |
| KM value is not a valid number | The formatting function falls back to displaying "0" if the input is `NaN`, `undefined`, or negative. |
| Browser does not support SVG | All target TV browsers (Chromium-based) support SVG. No fallback is provided for non-SVG browsers. |
| `getPointAtLength` unavailable | This is a standard SVG DOM API available in all modern browsers. If unavailable, the scooter is placed at a hardcoded default position. |
| Viewport smaller than 1920×1080 | The CSS Grid uses relative units (`%`, `vw`, `vh`) so the layout degrades gracefully, though it is not optimized below 1080p. |

## Testing Strategy

### Unit Tests (Example-Based)

Unit tests verify specific, concrete behaviors using a lightweight test runner (e.g., Vitest or Jest with jsdom).

**Panel configuration tests:**
- Each of the 5 placeholder panels has the correct background color and label text (Requirements 2.1–2.5)
- MAP section has a dark background color (Requirement 3.1)
- MAP section displays "MAP" label (Requirement 3.2)

**Road visualization structure tests:**
- SVG element has a `viewBox` attribute and `preserveAspectRatio` set (Requirement 4.5)
- Each path element has `fill: none`, a `stroke` color, and `stroke-linecap: round` (Requirement 4.3)

**KM metric tests:**
- Label text is "Total KMs travelled today" (Requirement 6.1)
- Formatted value for `1248` produces `"1,248"` (Requirement 6.2)
- Text color has sufficient contrast against dark background (Requirement 6.4)

**TV optimization tests:**
- Body element has `cursor: none` style (Requirement 7.2)
- No interactive event listeners are registered (Requirement 7.1)
- Font sizes meet minimum threshold for TV readability (Requirement 7.3)

### Property-Based Tests

Property-based tests use **fast-check** (JavaScript PBT library) to verify universal properties across randomly generated inputs. Each property test runs a minimum of 100 iterations.

| Property | What is generated | What is verified |
|---|---|---|
| Property 1: Road path config validity | Arrays of `RoadPath` objects with random `d` strings, colors, and stroke widths | Path count >= 4, each `d` contains `C` command, all colors unique |
| Property 2: Scooter positioning | Random `t` values in [0, 1] applied to real SVG path elements | Returned `(x, y)` within viewBox bounds; angle matches tangent approximation |
| Property 3: KM formatting round-trip | Random non-negative integers (0 to 999,999,999) | Stripping formatted output to digits yields original value |

**Test configuration:**
- Library: `fast-check`
- Minimum iterations: 100 per property
- Tag format: `Feature: tv-dashboard-map, Property {N}: {title}`

### Visual / Manual Tests

Some requirements are inherently visual and cannot be verified programmatically:
- Scooter is "visually recognizable" (Requirement 5.2)
- Road paths create an "interconnected road-network appearance" (Requirement 4.3)
- Font sizes are "readable from at least 3 meters" (Requirement 6.2)
- Dashboard looks correct at 1920×1080 (Requirement 1.3)

These are verified by visual inspection during development and optionally with screenshot-based regression tests.
