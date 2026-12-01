# Perceptual Color Systems, Dark Mode & Elevation Depth
> **Summary:** Perceptual color modeling (OKLCH, Display P3 vs. sRGB), semantic token architecture, WCAG 2.2 luminance contrast math, light-mode shadow elevation vs. dark-mode luminance-step elevation, and OLED halation prevention.
> **Load when:** Defining or auditing color palettes, dark mode surfaces, elevation/shadows, contrast ratios, semantic status colors, or theme tokens.

## 1. Evidence Labels

- **Accessibility standard:** WCAG 2.2 relative luminance and contrast ratios (`4.5:1` normal text, `3:1` large/bold text and UI components).
- **Color science:** OKLCH perceptual uniformity, CIE relative luminance, Display P3 wide-gamut color space.
- **Design-system convention:** Semantic role tokens and dark-mode luminance stepping.

---

## 2. Perceptual Color Architecture (Why HSL Fails)

Standard `HSL` treats yellow (`hsl(60, 100%, 50%)`) and blue (`hsl(240, 100%, 50%)`) as having identical `50%` lightness, even though human vision perceives yellow as dramatically brighter than blue. This causes broken contrast across semantic states.

- **Use OKLCH** (`oklch(L C H)`) when constructing color ramps so equal steps in $L$ produce equal perceived lightness and predictable contrast across hues.
- **Wide-Gamut Discipline:** On Apple/modern displays supporting **Display P3**, reserve wide-gamut chroma for imagery and intentional accent moments—keep UI chrome and neutral surfaces restrained so interfaces never look neon or oversaturated.
- **One Color Means One Thing:** Never reuse your destructive red as a decorative badge, or your primary accent color as an unclickable label.

---

## 3. WCAG 2.2 Contrast Math (Compute, Never Guess)

Never estimate contrast by eyeballing a screenshot. Compute exact relative luminance from linearized sRGB channels ($R, G, B \in [0, 1]$):

$$C_{lin} = \begin{cases} C / 12.92, & C \leq 0.04045 \\ \left(\dfrac{C + 0.055}{1.055}\right)^{2.4}, & C > 0.04045 \end{cases}$$

$$L = 0.2126\,R_{lin} + 0.7152\,G_{lin} + 0.0722\,B_{lin}$$

$$\text{Contrast Ratio} = \frac{L_{lighter} + 0.05}{L_{darker} + 0.05}$$

### Mandatory Contrast Floors (Failures are Critical)
- **Normal body text** (below 18 pt / 24 px regular, or below 14 pt / 18.67 px bold): **$\geq 4.5:1$** (aim for $\geq 7.0:1$ on long-form reading).
- **Large text** ($\geq 18\text{ pt}$ regular or $\geq 14\text{ pt}$ bold) and **non-text UI controls / focus rings / icons**: **$\geq 3.0:1$**.
- **Color Independence:** Never convey status, errors, active tabs, or selection by color alone—always pair with shape, icon, weight, or text label.

---

## 4. Semantic Token Architecture (Strict Role Separation)

Never hard-code raw hex values directly into components. Every color must map to a semantic role with verified light, dark, and increased-contrast variants:

| Role Family | Token Examples | Purpose |
| --- | --- | --- |
| **Surface** | `surface-0` (canvas), `surface-1` (card), `surface-2` (elevated/sheet), `surface-3` (popover) | Structural hierarchy and elevation |
| **Content / Ink** | `ink-primary`, `ink-secondary`, `ink-tertiary`, `ink-disabled` | Text and icon legibility tiers |
| **Brand / Accent** | `accent-primary`, `accent-on-primary`, `accent-subtle` | Primary actions and active focus only (spent in one place) |
| **Signal / Status** | `signal-success`, `signal-warning`, `signal-danger`, `signal-info` | System feedback; never decorative |
| **Scrim / Overlay** | `scrim-modal`, `scrim-media-bottom` | Protecting text over video/posters and dimming behind sheets |

---

## 5. Dark Mode & Elevation Physics

### 5.1 Light Mode vs. Dark Mode Depth
- **Light mode elevation:** Uses subtle, multi-layered ambient + directional shadows (low opacity, soft vertical offset) combined with crisp surface contrast.
- **Dark mode elevation:** Black drop shadows disappear against dark backgrounds. Express elevation in dark mode through **progressive surface luminance steps** (higher surfaces are subtly lighter than lower surfaces), NOT heavy black shadows and NOT bright neon borders.

### 5.2 OLED Halation & Pure Black/White Rules
- **Softened foreground whites:** On dark backgrounds (`#0B0B0F`–`#121216`), pure `#FFFFFF` body paragraphs cause optical halation (glowing bleed) for users with astigmatism. Use softened high-contrast off-white (e.g., `#EDEDEF` to `#F5F5F7`) for primary text while still keeping contrast well above `12:1`.
- **Intentional true black (`#000000`):** Acceptable for full-screen media/video canvases or OLED-optimized base canvases when elevated cards step up clearly (`#141418`, `#1C1C22`, `#24242C`), but never pair `#000000` cards on a `#000000` background with flat `1px` gray wireframe boxes everywhere.
- **Desaturated dark-mode accents:** Shift accent and signal colors slightly lighter and less saturated in dark mode so they vibrate less against dark surfaces while maintaining $\geq 4.5:1$ / $\geq 3.0:1$ contrast.

### 5.3 Media Scrims (Streaming / Poster UI)
When overlaying white text or metadata on top of bright/unpredictable artwork or video frames:
- Apply a **multi-stop eased gradient scrim** (e.g., `0% -> 0%`, `40% -> 12%`, `75% -> 48%`, `100% -> 78%` black) rather than a harsh linear 2-stop gradient, which creates a visible banding edge.
- Never place raw text directly over arbitrary user/poster photography without a verified contrast scrim.
