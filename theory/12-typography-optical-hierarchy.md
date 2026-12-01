# Typography Craft, Optical Sizing & Dynamic Scaling
> **Summary:** Optical sizing, display vs. caption tracking, mandatory tabular numerals (`tabular-nums`) for live counters/timers, weight-driven hierarchy, and Dynamic Type / 200% zoom survival rules.
> **Load when:** Choosing typefaces, building a type scale, formatting timestamps/metrics/video scrubbers, setting tracking/line-height, or auditing text truncation and accessibility scaling.

## 1. Core Typographic Principles

1. **Size and Weight Carry Hierarchy — Not Decoration:** Use clear contrast in font size, weight, and opacity/ink tier (`ink-primary` vs. `ink-secondary`). Never rely on colored text rainbows, underlines, or boxes around every label.
2. **Restrained Type Pairing:** Use at most **two type families** per product (or one variable system font with optical sizing). System UI fonts (`SF Pro`, `Roboto`, `Segoe UI`, `system-ui`) are the right default for navigation, controls, and dense metadata; brand personality belongs in display headlines and editorial moments.
3. **Platform Minimum Floors (From `references/core/typography.md` & `09-spatial-design-and-layout.md`):**
   - **iOS / iPadOS:** 17 pt default body, **11 pt** minimum.
   - **macOS:** 13 pt default body, **10 pt** minimum.
   - **tvOS:** 29 pt default, **23 pt** minimum (10-foot viewing distance).
   - **Web:** 16 px (`1rem`) default body; avoid sub-12 px text for readable content.
4. **Ban Thin/Light Weights at Small Sizes:** Never use `100`–`300` (Thin/UltraLight/Light) font weights for body copy, captions, or labels under 20 px—subpixel rendering makes them faint and illegible on non-Retina and low-end displays.

---

## 2. Optical Sizing & Tracking Mechanics

Letterforms designed for 14 px body text look loose and awkward when scaled to 48 px; display letterforms become clogged when shrunk to 12 px.
- **Optical Sizing:** Enable `font-optical-sizing: auto` (CSS) or platform variable optical axes (`opsz`) whenever the typeface supports it.
- **Tracking (Letter-Spacing) Direction (Design Heuristic):**
  - **Large display headlines ($\geq 32\text{ px}$):** Slightly **tighter** tracking (approx. `-0.02em` to `-0.03em`) so words cohere as unified visual shapes.
  - **Body text ($14\text{–}18\text{ px}$):** Neutral tracking (`0em` or typeface default).
  - **Small uppercase eyebrows / metadata ($\leq 12\text{ px}$):** Slightly **open** tracking (`+0.04em` to `+0.08em`) to improve character recognition.
- **Never** apply positive letter-spacing to lowercase body paragraphs or tight negative tracking to small captions.

---

## 3. Mandatory Tabular Numerals (`tabular-nums`)

Proportional figures have different widths (`1` is narrow, `8` is wide). In any dynamic numeric display, proportional figures cause **horizontal layout jitter** every tick.

**Mandatory Rule:** Apply `font-variant-numeric: tabular-nums` (CSS) / `FontFeature.tabularFigures()` (Flutter) / `monospacedDigit()` (SwiftUI) / `tnum` (Android/Compose) on ALL:
- Video player timestamps and scrub HUDs (`01:24 / 24:00`, `+10s`, `2.0x`)
- Progress percentages, download speeds, and timers
- Prices, ratings, counts, and aligned data-table columns

---

## 4. Truncation, Line Clamping & Dynamic Scaling Survival

- **Never use fixed pixel heights** on containers holding dynamic or localized text.
- **Survive 200% zoom and Accessibility Dynamic Type:** Layouts must reflow cleanly (e.g., horizontal row switching to vertical stack when text scales up) without clipping, overlapping adjacent controls, or truncating critical action labels.
- **Intentional Clamping Only:** When card grids require uniform rhythm (e.g., 2-line poster titles), clamp cleanly with ellipsis (`line-clamp: 2`) while ensuring the full title is reachable on the detail screen or via accessible semantics.
- **Balanced Headlines:** Use `text-wrap: balance` (web) on short 1–3 line headings and `text-wrap: pretty` on body paragraphs where supported to prevent awkward single-word orphans.
