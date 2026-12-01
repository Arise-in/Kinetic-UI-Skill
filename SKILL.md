---
name: kinetic-ui
description: Mandatory Precision UI/UX Design, Spatial Geometry, Optical Materials, 58 UX/Motion Principles, Computational Motion Physics, High-Velocity Scroll, Breathing Skeleton, and Low-Memory Engineering Skill. MUST be loaded and consulted BEFORE designing, critiquing, architecting, or implementing any UI, surface, animation, gesture, scrolling list, video player interaction, or loading state.
---

# Kinetic UI Skill (Mandatory Gatekeeper)
> **Summary:** Master gatekeeper, strict enforcement law, conflict-precedence contract, and low-token lazy-loading router for all 18 `theory/` modules, 31 Apple HIG `references/`, and companion tooling.
> **Load when:** ALWAYS load this file first on any UI design, UI review, animation, gesture, scrolling, loading/skeleton, video player interaction, or frontend performance task.

## 1. Non-Negotiable Law (Zero-Violation Gatekeeper)

**If this skill is installed, designing, critiquing, architecting, or writing UI, surface, motion, gesture, scroll, or loading code without first reading the applicable files in `theory/` and `references/` is a critical violation.**

1. **No Design From Memory:** Never rely on generic AI defaults, arbitrary easing curves, flat `1px` borders on glass, shimmer skeletons, unverified contrast guesses, or unmeasured performance assumptions.
2. **Token-Efficient Lazy Loading (3-Line Rule):** Never dump the entire repository into context. Every `.md` file in `theory/` starts with a 3-line header:
   - Line 1: `# <Topic Title>`
   - Line 2: `> **Summary:** <One-sentence scope>`
   - Line 3: `> **Load when:** <Exact trigger conditions>`
   Read the **Fast Routing Table** below (or inspect only the first 3 lines of candidate files) and load only the **4 to 8 files** needed for the active task.
3. **Always-Load Baseline:** Before starting work, always load:
   - **Any UI/Visual Design or Review:** `theory/09-spatial-design-and-layout.md`, `theory/14-anti-slop-and-design-donts.md`, `theory/08-validation-benchmarks-and-grades.md`, plus `references/core/design-principles.md`, `references/core/accessibility.md`, `references/core/layout.md`, `references/core/typography.md`, `references/core/color.md` (and `references/core/cross-platform.md` for Flutter/RN/Tauri/Electron/Web).
   - **Any Engineering / Performance / Motion / Scroll Task:** `theory/00-architectural-laws-and-audit.md`, `theory/08-validation-benchmarks-and-grades.md`, `theory/14-anti-slop-and-design-donts.md`, plus the matching `theory/01`–`07` modules.
4. **Conflict-Precedence Law:** If any general heuristic conflicts with a hard `kinetic-ui` law, precedence is strict:
   - **Accessibility & Hard DON'Ts** (`references/core/accessibility.md`, `theory/14-anti-slop-and-design-donts.md`, **NO SHIMMER** in `theory/07`) > **Continuous-Time Engineering Physics** (`theory/01`–`06`) > **UX & Motion Principles** (`theory/15`–`17`) > **External Companion Tools** (`COMPANION-TOOLS.md`).
5. **Cite What You Read & Prove With Real Code:** Cite exact file and heading names. Never stop at pseudocode when asked to implement, profile exclusively in Release/Profile builds, never invent benchmarks, and clearly separate real-device measurements from simulations and unverified targets.

---

## 2. Fast Routing Table (Load Only What Applies)

### A. Engineering, Physics & Modern Design Theory (`theory/` — 18 Modules)

| Task / Subsystem | Load File(s) |
| --- | --- |
| **Any codebase modification, audit, or scope check** | `theory/00-architectural-laws-and-audit.md` |
| **Springs, transitions, retargeting, velocity handoff, modal/sheet/nav motion** | `theory/01-precision-motion-engine.md` |
| **Scrolling decay, fling projection, pagination snap, overscroll rubber-banding** | `theory/02-fling-physics-and-rubberbanding.md` |
| **Touch tracking, WLS velocity, <=8ms prediction, hysteresis, perceptual brightness/volume** | `theory/03-hysteresis-predictive-touch.md` |
| **Video player gestures, scrub gears, ±10s double-tap, 2x long-press, swipe dismiss, HUD** | `theory/04-video-player-gesture-suite.md`, `theory/03-hysteresis-predictive-touch.md` |
| **High-velocity scroll jank, virtualization, P0–P3 image pipeline, zero rebuilds, A/B/C tests** | `theory/05-high-velocity-scroll-and-images.md` |
| **60/90/120 Hz budgets, GPU/blur hysteresis, thermal state, 1 GB RAM cache, playback suspension** | `theory/06-gpu-thermal-and-low-memory.md` |
| **Breathing skeleton loaders (STRICTLY NO SHIMMER), shared clock, zero-CLS loading** | `theory/07-breathing-skeleton-system.md` |
| **Math tests, noisy gesture sims, Release/Profile benchmarks, Grades A–F, 4-bullet report** | `theory/08-validation-benchmarks-and-grades.md` |
| **Screen padding, safe areas, 4pt/8pt spacing, corner radii, touch targets, grids, aspect ratios** | `theory/09-spatial-design-and-layout.md` |
| **Frosted glass vs. Apple Liquid Glass, refraction/Fresnel math, glass DON'Ts, GPU fallbacks** | `theory/10-materials-frosted-vs-liquid-glass.md` |
| **Color ramps (OKLCH/P3), WCAG 2.2 contrast math, semantic tokens, dark mode elevation, scrims** | `theory/11-color-elevation-and-dark-mode.md` |
| **Typography craft, optical sizing, display/caption tracking, `tabular-nums`, Dynamic Type** | `theory/12-typography-optical-hierarchy.md` |
| **6 mandatory UI states, verb-specific microcopy, capitalization, empty/error states** | `theory/13-ui-states-and-microcopy.md` |
| **Hard DON'Ts & Anti-AI-Slop pre-ship audit (Always Check)** | `theory/14-anti-slop-and-design-donts.md` |
| **20 UX motion & choreography principles (squash/stretch, stagger, arcs, origin, fast close)** | `theory/15-ux-motion-20-principles.md` |
| **19 UI interaction laws (CLS, shared-element, direct manipulation, undo, menu aim, toasts)** | `theory/16-ui-interaction-principles.md` |
| **19 UX psychology & flow patterns (scroll snap, Jakob, FLIP, poka-yoke, hover delay, Postel)** | `theory/17-ux-psychology-and-flow-patterns.md` |

### B. Visual & Platform Design References (`references/` — 31 Curated Apple HIG Files)

| Screen Element / Design Focus | Load File(s) |
| --- | --- |
| **Always-load visual baseline** | `references/core/design-principles.md`, `references/core/accessibility.md`, `references/core/layout.md`, `references/core/typography.md`, `references/core/color.md`, `references/core/cross-platform.md` |
| **Dark mode, surfaces, blur, Liquid Glass** | `references/core/dark-mode.md`, `references/craft/materials.md`, `references/craft/liquid-glass.md` |
| **Motion feel, brand restraint, anti-template craft** | `references/craft/motion.md`, `references/craft/branding.md`, `references/craft/heritage.md` |
| **Icons, symbols, app icons** | `references/craft/icons.md`, `references/craft/app-icons.md` |
| **Microcopy, empty states, errors, loading, feedback, onboarding** | `references/craft/writing.md`, `references/craft/feedback.md`, `references/craft/loading.md`, `references/craft/modality.md`, `references/craft/onboarding.md` |
| **Navigation chrome (tabs, sidebars, toolbars, search)** | `references/components/tab-bars.md`, `references/components/sidebars.md`, `references/components/toolbars.md`, `references/components/search-fields.md` |
| **Buttons, menus, sheets, alerts, popovers** | `references/components/buttons.md`, `references/components/menus.md`, `references/components/sheets.md`, `references/components/alerts.md`, `references/components/popovers.md` |
| **Forms, text inputs, lists, tables, cards** | `references/components/entering-data.md`, `references/components/text-fields.md`, `references/components/lists-and-tables.md` |

---

## 3. Standard Execution Workflow

1. **Route & Load:** Match the request against Section 2. Open only the 4–8 relevant files.
2. **Phase Zero Audit:** Inspect the actual codebase, screens, or artifacts before proposing or changing anything (`theory/00-architectural-laws-and-audit.md`).
3. **Execute & Anti-Slop Audit:** Implement real code or design specs while auditing every output against `theory/14-anti-slop-and-design-donts.md` and `theory/08-validation-benchmarks-and-grades.md`.
4. **Deliver Clean Output:** For engineering implementation missions, conclude with the **exact four-bullet report** defined in `theory/08-validation-benchmarks-and-grades.md`.
