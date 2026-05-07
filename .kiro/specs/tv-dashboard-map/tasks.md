# Implementation Plan: TV Dashboard MAP

## Overview

Build a static single-page TV dashboard using vanilla HTML, CSS, and JavaScript with inline SVG. The implementation starts with the grid layout shell and placeholder panels, then builds the MAP section with its road visualization, delivery scooter, and KM metric. Testing uses Vitest with jsdom and fast-check for property-based tests.

## Tasks

- [x] 1. Set up project structure and dashboard grid shell
  - Create `index.html` with full-viewport CSS Grid layout using named grid areas (`map`, `achievement`, `story`, `counter`, `trend`, `facts`)
  - Define `grid-template-columns: 50% 25% 25%` and `grid-template-rows: 40% 25% 25% 10%`
  - Set `width: 100vw; height: 100vh; overflow: hidden; margin: 0` on body
  - Set `cursor: none` on body for TV display
  - Add six `<div>` elements with corresponding `grid-area` assignments
  - _Requirements: 1.1, 1.2, 7.1, 7.2_

- [x] 2. Implement placeholder panels
  - [x] 2.1 Add color-coded backgrounds and centered labels for all five placeholder panels
    - Achievement Bar: yellow background, label "Achievement Bar"
    - Story Telling Engine: green background, label "Story Telling Engine"
    - Real Time Counter: dark blue background, label "Real Time Counter" in light text
    - Trend Panel: pink/purple background, label "Trend Panel"
    - Fixed Facts: orange background, label "Fixed Facts"
    - Use flexbox centering (`display: flex; align-items: center; justify-content: center`) for labels
    - Use minimum `2rem` font size for TV readability
    - _Requirements: 2.1, 2.2, 2.3, 2.4, 2.5, 7.3_

  - [x] 2.2 Style the MAP section container
    - Set dark background color (`#1a1a2e`) on the MAP section div
    - Set `position: relative` for child layering
    - Add "MAP" label in the top-left corner in light-colored text
    - _Requirements: 3.1, 3.2_

- [x] 3. Implement SVG road visualization
  - [x] 3.1 Create inline SVG element with road paths inside the MAP section
    - Add `<svg>` with `viewBox="0 0 1000 800"`, `width: 100%`, `height: 100%`, `preserveAspectRatio="xMidYMid meet"`
    - Define 5–7 `<path>` elements using cubic Bézier curves (`M` and `C` commands) to create flowing, interconnected road-network curves
    - Assign each path a distinct vibrant stroke color (e.g., `#ff3366`, `#00ccff`, `#66ff33`, `#ffcc00`, `#cc66ff`)
    - Set `stroke-width` between 4–8, `fill: none`, `stroke-linecap: round`, `stroke-linejoin: round`
    - Optionally add glow effect via SVG `<filter>` with `feGaussianBlur`
    - _Requirements: 4.1, 4.2, 4.3, 4.4, 4.5_

- [x] 4. Implement delivery scooter and positioning logic
  - [x] 4.1 Create the scooter SVG illustration
    - Add an SVG `<g>` group containing a simplified scooter with wheels, body, and rider silhouette
    - Size the scooter proportionally to the road path stroke widths
    - _Requirements: 5.1, 5.2, 5.4_

  - [x] 4.2 Implement scooter positioning with `positionScooter` function in a `<script>` block or `script.js`
    - Use `SVGPathElement.getPointAtLength()` to compute `(x, y)` at a fraction `t` along a chosen path
    - Approximate the tangent angle using two nearby points at `t` and `t + delta`
    - Apply `transform="translate(x, y) rotate(angle)"` to the scooter `<g>` element
    - Call the function once on `DOMContentLoaded` with a fixed `t` value (e.g., `0.4`)
    - _Requirements: 5.1, 5.3_

- [x] 5. Implement KM metric overlay
  - Add an absolutely positioned `<div>` inside the MAP section (bottom-left area)
  - Display label "Total KMs travelled today" in `1.2rem` light text
  - Display a hardcoded numeric value (e.g., `1248`) formatted with thousand separators in `3.5rem` bold white text
  - Implement `formatKM(value)` function using `Number.toLocaleString()` or manual formatting
  - Add semi-transparent dark background behind the text for readability
  - Position so it does not obscure the road visualization
  - _Requirements: 6.1, 6.2, 6.3, 6.4_

- [ ] 6. Checkpoint — Verify visual output
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 7. Set up test framework and write unit tests
  - [ ] 7.1 Initialize test environment with Vitest, jsdom, and fast-check
    - Create `package.json` with `vitest`, `jsdom`, and `fast-check` as dev dependencies
    - Configure Vitest with jsdom environment in `vitest.config.js`
    - _Requirements: (testing infrastructure)_

  - [ ] 7.2 Write unit tests for dashboard structure and panels
    - Test that the body has `cursor: none` style (Requirement 7.2)
    - Test that each placeholder panel has the correct background color and label text (Requirements 2.1–2.5)
    - Test that the MAP section has a dark background color (Requirement 3.1)
    - Test that the MAP section displays "MAP" label (Requirement 3.2)
    - Test that the SVG element has `viewBox` and `preserveAspectRatio` attributes (Requirement 4.5)
    - Test that each path has `fill: none`, a `stroke` color, and `stroke-linecap: round` (Requirement 4.3)
    - Test that the KM label text is "Total KMs travelled today" (Requirement 6.1)
    - Test that font sizes meet minimum threshold for TV readability (Requirement 7.3)
    - _Requirements: 2.1–2.5, 3.1, 3.2, 4.3, 4.5, 6.1, 7.2, 7.3_

  - [ ]* 7.3 Write property test — Road path configuration validity (Property 1)
    - **Property 1: Road path configuration validity**
    - Generate arrays of road path objects with random `d` strings, colors, and stroke widths
    - Verify: path count >= 4, each `d` contains a `C` command, all stroke colors are pairwise distinct
    - **Validates: Requirements 4.1, 4.2**

  - [ ]* 7.4 Write property test — Scooter positioning correctness (Property 2)
    - **Property 2: Scooter positioning correctness**
    - Generate random `t` values in [0, 1] and apply `positionScooter` to a real SVG path element
    - Verify: returned `(x, y)` lies within SVG viewBox bounds, angle matches tangent approximation
    - **Validates: Requirements 5.1, 5.3**

  - [ ]* 7.5 Write property test — KM formatting round-trip (Property 3)
    - **Property 3: KM formatting round-trip**
    - Generate random non-negative integers (0 to 999,999,999)
    - Verify: stripping all non-digit characters from the formatted output yields the original value
    - **Validates: Requirements 6.2**

- [ ] 8. Final checkpoint — Ensure all tests pass
  - Ensure all tests pass, ask the user if questions arise.

## Notes

- Tasks marked with `*` are optional and can be skipped for faster MVP
- Each task references specific requirements for traceability
- Checkpoints ensure incremental validation
- Property tests validate universal correctness properties from the design document
- Unit tests validate specific examples and edge cases
- The application is vanilla HTML/CSS/JS with no build step required for the dashboard itself; the test framework (Vitest) is development-only
