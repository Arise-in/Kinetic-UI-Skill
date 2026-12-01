# Anti-Slop Blacklist & Hard Design "DON'Ts"
> **Summary:** Strict, opinionated blacklist of forbidden AI UI clichés, glass/border mistakes, motion/skeleton violations, and dishonest claims that must be audited and rejected before finalizing any design or code.
> **Load when:** ALWAYS check before finalizing any UI design, visual critique, component implementation, or frontend code generation.

## Purpose of This Blacklist
AI models naturally drift toward generic, over-decorated "AI slop" templates when given only positive adjectives ("make it clean and modern"). Every rule below is a **hard negative constraint**. Violating a Critical item automatically drops the build to **Grade F** (`theory/08-validation-benchmarks-and-grades.md`).

---

## 1. Surface, Border & Glass DON'Ts

- **DON'T put flat `1px solid` hairline borders on frosted glass or Liquid Glass.** Real glass separates via optical refraction, directional specular highlights, or luminance contrast—never a uniform 4-sided wireframe stroke (`10-materials-frosted-vs-liquid-glass.md`).
- **DON'T confuse Frosted Glass with Apple Liquid Glass.** A flat CSS `backdrop-filter: blur()` is isotropic frosted glass, not refractive Liquid Glass. Never pretend they are mathematically or visually identical.
- **DON'T stack glass-on-glass** (translucent blur over translucent blur).
- **DON'T apply Liquid Glass or heavy backdrop blur to scrolling content cards, list rows, or dense tables.** Reserve glass strictly for the floating functional/navigation layer.
- **DON'T draw borders around every card, row, and group by default.** Let spacing (`09-spatial-design-and-layout.md`) and subtle surface luminance carry grouping first.
- **DON'T use black drop shadows in dark mode** or pure `#000000` cards on `#000000` backgrounds—step surface luminance instead (`11-color-elevation-and-dark-mode.md`).

---

## 2. Motion, Skeleton & Performance DON'Ts

- **DON'T ever build a shimmer skeleton.** No sweeping highlights, no diagonal gradients, no moving gloss, no shimmer libraries. Skeletons must use **stationary cosine opacity breathing (`0.92–1.00`, `2.8s`)** on one shared clock (`07-breathing-skeleton-system.md`).
- **DON'T create one animation controller per card/skeleton.**
- **DON'T use frame-dependent Euler integration (`x += v * dt`) or arbitrary cubic-bezier curves** for specified springs and flings (`01-precision-motion-engine.md`, `02-fling-physics-and-rubberbanding.md`).
- **DON'T let predicted touch coordinates trigger irreversible actions** (navigation, seek, dismiss)—prediction (`h <= 8ms`) is strictly visual-only (`03-hysteresis-predictive-touch.md`).
- **DON'T allow scrub gear changes to teleport the video timeline**—always re-anchor `x` while preserving `t_target` (`04-video-player-gesture-suite.md`).
- **DON'T benchmark Debug builds, invent FPS numbers, or claim 120 FPS on 60 Hz hardware** (`08-validation-benchmarks-and-grades.md`).
- **DON'T fix scroll jank by setting list overscan to zero** or adding more spring equations (`05-high-velocity-scroll-and-images.md`).

---

## 3. Anti-Template & Visual Craft DON'Ts

- **DON'T ship unmotivated "AI Default" themes:**
  - Generic purple-to-indigo SaaS gradients with glowing cards
  - Pitch-black `#000000` with neon cyan/acid-green/vermilion accents for no product reason
  - Warm cream + high-contrast serif + terracotta accent template slapped onto unrelated apps
  - Decorative `01 / 02 / 03` numbering on content that is not an actual sequence
  - Giant vanity KPI number + tiny label + gradient accent hero without product meaning
- **DON'T make every control a pill (`999px`).** Reserve capsules for compact chips, pills, and isolated short actions—not multi-line cards or every form control (`09-spatial-design-and-layout.md`).
- **DON'T repeat the brand logo on every screen, header, and empty state.** Branding defers to content (`references/craft/branding.md`).
- **DON'T add decorative gradients, glowing borders, or particles** just to look "impressive." Spend boldness in **one signature element** and keep everything around it quiet.

---

## 4. Typography, Copy & Layout DON'Ts

- **DON'T use proportional figures for live timers, video scrubbers, or numeric columns**—always enforce `tabular-nums` (`12-typography-optical-hierarchy.md`).
- **DON'T use Thin/Light weights (`100`–`300`) at small sizes** or hard-coded fixed heights on text containers.
- **DON'T treat heuristics as laws** (never call `8px`, `radius = height * 0.25`, or the golden ratio a "universal law" or "Apple rule").
- **DON'T confuse units** (`CSS px` vs. `Android dp` vs. `Apple pt` vs. physical pixels) or hard-code notch/TV safe-area offsets instead of reading OS insets (`09-spatial-design-and-layout.md`).
- **DON'T mix Title Case and Sentence case randomly** across sibling buttons, and **DON'T use vague labels** ("Submit", "OK", "Oops! Something went wrong") (`13-ui-states-and-microcopy.md`).
- **DON'T ship happy-path-only screens** missing Loading, Empty, Error, Focus, or Reduced-Motion/Reduced-Transparency states.

---

## 5. Pre-Ship "Remove One Accessory" Test
Before finalizing any screen or component, ask:
> *"What single border, badge, shadow, divider, gradient, or wrapper can I remove right now without losing clarity or function?"*

If removing it makes the screen calmer and clearer, remove it. If nothing can be removed without loss, the design is lean.
