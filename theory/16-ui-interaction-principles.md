# UI Interaction Principles: 19 Tactile, Feedback & Loading Laws
> **Summary:** 19 concrete UI interaction principles covering visual stability (CLS), shared-element transitions, direct manipulation, undo freedom, odometer numbers, menu aim, breathing skeletons (NO SHIMMER), elevation, scrims, inline validation, inertial scrolling, and toast stacking.
> **Load when:** Designing or auditing interactive flows, forms, drag-and-drop, menus, modals, scrims, toasts, carousels, numeric counters, or loading/waiting states.

## Precedence Rule
This file is harmonized with `premium` core laws: **NO SHIMMER** (`theory/07-breathing-skeleton-system.md`) and **continuous-time fling math** (`theory/02-fling-physics-and-rubberbanding.md`) take strict precedence over generic web defaults. Most screens need 4–5 principles, never all 19.

---

## 1. Visual Stability (Zero Layout Shift)
Never let elements jump while users aim. Reserve exact final bounds for late-loading media, banners, and embeds using fixed dimensions, `aspect-ratio`, or `min-height`. Never inject content above an interactive target. Animate exclusively with `transform` and `opacity` (never `top`, `height`, or `margin`). Target Google's **CLS $\leq 0.1$** (above `0.25` is poor).

## 2. Shared Element Transition
The tapped card should morph continuously into the destination view so only one copy of the image exists throughout. Animate bounds and corner radius smoothly while re-cropping with `object-fit: cover` (never stretching). Full-screen zooms run **400–500 ms** with strong ease-out (`cubic-bezier(0.32, 0.72, 0, 1)`) and reverse back into the exact source card on close (View Transitions API `view-transition-name`, Motion `layoutId`, or iOS zoom transition). Crossfade under `prefers-reduced-motion`.

## 3. Chunking
Break long numeric strings into scannable groups: cards (`4-4-4-4`, Amex `4-6-5`), local phone formats, and 3–4 digit verification codes. Auto-insert spaces as users type without displacing the caret, accept pasted values with or without spaces, strip spaces before validation, and enforce `font-variant-numeric: tabular-nums` (`theory/12`).

## 4. Direct Manipulation
Dragged objects must stay locked **1:1 under the pointer** while the pointer is down—zero easing, spring, or lerp lag during active touch (`theory/01`). Preserve the exact grab offset rather than snapping center to pointer. Use `setPointerCapture` and GPU `transform`. Handoff to analytical springs/momentum only on release using actual release velocity. Always provide a single-tap or keyboard alternative (WCAG 2.2 SC 2.5.7).

## 5. User Control and Freedom (Undo Over Confirm)
Never ask *"Are you sure?"* for reversible actions. Execute immediately and present a single-action **Undo** snackbar for **4–10 seconds** (Material), keeping the destructive commit pending until timeout. Reserve confirmation dialogs strictly for irreversible high-stakes actions (deleting an account, sending money) and name the exact verb on the button (`"Delete 3 Files"`, never `"OK"`).

## 6. Odometer Effect
Roll changing digits vertically so users perceive direction (roll up on increase, down on decrease). Give each digit a fixed-width `overflow: hidden` column with `tabular-nums`, animating only changed digits (~**300 ms** per digit with slight spring overshoot, staggered ~**30 ms** right-to-left). Skip on rapidly refreshing tables and swap immediately under `prefers-reduced-motion`.

## 7. Menu Aim
When moving diagonally from a parent menu item toward its open submenu, hold the submenu open while the pointer travels inside the safe triangle connecting the pointer tip to the submenu's near corners (e.g., Floating UI `safePolygon`; Ben Kamens' menu-aim **300 ms** switch delay when stopped or outside). On touch devices, open submenus on tap.

## 8. Skeleton Screens (Harmonized: Breathing Only, Strictly NO SHIMMER)
When a page or media grid is loading, render content-matched placeholders preserving exact geometry so zero layout shift occurs, then crossfade real content in over **120–180 ms** (approx. **160 ms** ease-out).
- **Timing thresholds (Nielsen Norman):** Under **~1 s** (or ~120 ms fast-cache threshold in `theory/07`) avoid flashing skeletons; **1–10 s** use a breathing skeleton for full views or spinner for one small module; **>10 s** show a determinate progress bar.
- **HARD PREMIUM LAW (`theory/07-breathing-skeleton-system.md`):** **NEVER use shimmer bands, sweeping gradients, or traveling highlights.** Use strictly stationary cosine opacity breathing ($\alpha \in [0.92, 1.00]$, $T_{cycle} = 2.8\text{ s}$) on one shared animation clock, and freeze static under aggressive scrolling, low memory/thermal pressure, or `prefers-reduced-motion`.

## 9. Elevation on Grab
Lifted draggable items should visibly detach from the surface: scale to **1.03–1.06** (past `1.08` looks like zoom), tilt **2–4°**, deepen shadow in light mode (and lighten surface luminance in dark mode per `theory/11`) on a ~**150 ms** spring, and reveal a drop-slot placeholder. Ease back into place over ~**160 ms** on release.

## 10. Scrim
Dim everything behind blocking modals so focus is unmistakable: **~32% black** in light mode (Material), **60–75% black** in dark mode (where 32% is barely visible). Fade in with the modal (~**200 ms**) and out faster. Allow scrim tap to dismiss only when there is no unsaved work, and lock background scroll. Never put scrims behind non-blocking menus, popovers, or toasts.

## 11. Shape Morphing
Let an action button morph smoothly into its spinner and then into its confirmation check while keeping its center fixed: fade label out, contract width to height (`border-radius: 50%`) over ~**200 ms** ease-in-out, block double submits with `aria-busy="true"`, then spring back to full width and draw the checkmark (`stroke-dashoffset`, ~**180 ms** ease-out). If work finishes in under **~1 s**, skip the spinner and go straight to confirmation.

## 12. Illusion of Completeness
If a horizontal carousel terminates cleanly at the screen edge, users assume there are no more items. Size cards so the last visible card peeks cleanly off-edge (e.g., **3.5 cards** across instead of 3)—let the cropped edge be the signifier rather than adding a muddy fade. Pair with `scroll-snap-type: x mandatory` and `scroll-snap-align: start`.

## 13. Inline Validation
Show password/field requirements up front and tick each rule live as it is satisfied (small spring pop `0.6 -> 1.15 -> 1` over ~**260 ms**). **Never show red errors while a user is typing in a field for the first time.** Validate errors on blur, then re-validate live so errors clear the instant they are fixed. Reserve layout space for error text so nothing shifts, never wipe user input, and bind with `aria-describedby`.

## 14. Inertial Scrolling (Harmonized with Continuous-Time Physics)
Preserve release velocity (measured over the final 50–100 ms via WLS in `theory/03`) and decay exponentially with zero ease-in: Apple normal rate $d = 0.998/\text{ms}$, fast $d = 0.990/\text{ms}$.
- **Canonical physics (`theory/02-fling-physics-and-rubberbanding.md`):** Use continuous-time $\lambda = -1000\ln(d)$ and exact continuous projection $x_{projected} = x_0 + v_0/\lambda$ rather than mixing discrete geometric-series formulas with continuous integration. Native scroll views handle this automatically—build custom inertia only for maps, canvases, and custom carousels, paired with hyperbolic rubber-banding.

## 15. Change Blindness
Users miss updates happening outside their gaze (such as a corner cart badge). Guide attention with a brief flying proxy (~**400 ms**, accelerating and shrinking to `0.4`) followed by a single target pop (`1 -> 1.16 -> 1` over ~**200 ms**), or display feedback right at the tap point. Announce the update via `aria-live`.

## 16. Progressive Disclosure
Expose the ~3 essential settings most users need and tuck the rest behind one clearly labeled row (`"Advanced · 11 more"`). Keep disclosure depth to **at most 2 levels** (Nielsen Norman)—never hide everyday controls.

## 17. Common Fate
Elements moving together read as a unified group. When dragging a multi-selection, move every selected item on the exact same path, speed, and frame with **zero stagger and zero lag** while non-selected items remain completely still.

## 18. Visibility of System Status
Honor Nielsen's response thresholds: **0.1 s** feels instant, **1 s** maintains flow, **10 s** is the attention limit. Past **~10 s**, show a determinate progress bar with percent, amount completed, a rounded time estimate (updated in steps, not every frame), and a Cancel action. Progress must never move backwards.

## 19. Toast Stacking
Stack concurrent toasts behind the newest so they never blanket the UI (Sonner defaults: max **3 visible**, older items offset **14 px** up and scaled down **5%** per step with text hidden; expand with **14 px** gaps on hover and pause timers). Default duration **~4 s**, width **~356 px**, `aria-live="polite"`, and never positioned over primary CTAs.

---

## Pre-Ship Quick Checks
- [ ] Is CLS $\leq 0.1$ with zero post-load jumping?
- [ ] Does every drag track 1:1 under the pointer with a tap/keyboard alternative?
- [ ] Do reversible actions use Undo instead of "Are you sure?" modals?
- [ ] Do waits >10 s show determinate progress and Cancel?
- [ ] Are form errors shown on blur (never on first keystroke) and cleared live?
- [ ] Do skeletons strictly breathe with **zero shimmer** and pause under `prefers-reduced-motion`?
