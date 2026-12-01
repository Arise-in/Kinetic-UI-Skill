# UX Psychology, Spatial Navigation & Flow Patterns (19 Principles)
> **Summary:** 19 UX psychology and flow principles covering scroll snap, Jakob's law, FLIP object constancy, labor illusion, poka-yoke, hover delay, goal gradient, spatial navigation, Tesler's law, sticky headers, feedforward, sheet fling, spinner delay, common region, recognition, signifiers, proximity, Postel's law, and aesthetic-usability.
> **Load when:** Designing or reviewing carousels, sortable/filterable lists, onboarding checklists, delete flows, tooltips, forms, bottom sheets, navigation hierarchies, or complex multi-step user flows.

## Usage Rule
Pick the 4–5 principles that fit the active screen—never force all 19 onto one view. Cite the exact principle name and threshold when reviewing or auditing a flow.

---

## 1. Scroll Snap
Flicked carousels should land cleanly on whole cards: `scroll-snap-type: x mandatory` on the track and `scroll-snap-align: start` (or `center`) on cards. Add `scroll-snap-stop: always` when each item is a discrete step users must not skip (e.g., photo galleries). For tall vertical sections, use `proximity` rather than `mandatory` so content never becomes unreachable.

## 2. Jakob's Law
Users spend most of their time in other apps and bring those spatial expectations with them. Keep standard landmarks where expected (logo top-left -> home, search top/primary tab, account/cart top-right, back top-left on iOS, settings in app menu). Break conventions only when the UX gain is massive, and explicitly teach the new pattern once.

## 3. Object Constancy (FLIP Reordering)
When a list sorts, filters, or reorders, slide items smoothly from old coordinates to new coordinates—never let rows teleport. Use **FLIP** (First, Last, Invert with `transform`, Play to zero over **250–400 ms** ease-out; Motion `layout`) with **stable item keys**. Crossfade under `prefers-reduced-motion`.

## 4. Labor Illusion
Showing genuine real-time steps while users wait increases perceived value (Buell & Norton, 2011). Surface real backend steps as they execute (~1 per second, streaming results in as they arrive). **Never** fabricate fake steps or add artificial delays to fast operations.

## 5. Poka-Yoke (Error Proofing)
Make catastrophic mistakes physically difficult to trigger. For irreversible destructive actions (deleting a repo or account), require typing the exact resource name and keep the verb-named delete button disabled until it matches. For routine inputs, prevent mistakes via constraints (disabled invalid states, correct input types) instead of scolding warnings. Use Undo instead of poka-yoke for reversible actions.

## 6. Hover Delay (Tooltip Warm-Up)
Delay the first tooltip by **500–700 ms** (Radix `700 ms`, VS Code `500 ms`) so casual pointer traversal never causes visual noise. Once open, show neighboring tooltips **instantly** if the pointer moves between them within **~300 ms** (`skipDelayDuration`). Close immediately on leave. Never hide essential information exclusively inside tooltips (touch screens have no hover).

## 7. Goal Gradient
People accelerate as they approach completion (Kivetz et al., 2006). In onboarding or setup checklists, credit steps already completed (account created, email verified) so progress begins partially filled, show percentage + remaining count, and surface the shortest remaining task next.

## 8. Spatial Model
Screens must occupy consistent mental coordinates: pushing forward slides in from the right; popping back slides out to the right (platform push/pop ~**350 ms** on iOS with left-edge swipe-back). Sheets rise from the bottom and dismiss downward. Switching top-level tabs does **not** move through space—never slide horizontally between sibling tabs. Mirror horizontal directions in RTL locales.

## 9. Tesler's Law (Conservation of Complexity)
Irreducible complexity must be borne by either the system or the user—shift it onto the app. Auto-fill city/state from postal code, detect card network from leading digits, default country from locale, and accept pasted addresses while always letting users edit pre-filled values.

## 10. Sticky Headers
Pin section headers (`position: sticky; top: 0`) so users retain context in long lists, letting the next section header push the previous one away. Give stuck headers a solid/legible background so scrolling rows never bleed through, keep them compact on mobile, and add an alphabetical index rail on very long sorted lists.

## 11. Feedforward
Preview the outcome *before* the user commits: highlight valid drop zones during drag, show live slider values, name exact button outcomes (`"Delete 3 Files"`), and show live hover previews where appropriate—reverting cleanly the moment the pointer leaves.

## 12. Fling-to-Dismiss (Sheets)
A brisk downward flick should dismiss a sheet even across a short distance: commit dismissal on **distance OR velocity** (e.g., past **~25%** of sheet height or downward velocity **> 0.4 px/ms**; for full video player dismissal, use the hysteresis phase-plane equation $\Phi = \operatorname{clamp}(p + \kappa q, 0, 1)$ with $T_{high}=0.45, T_{low}=0.30$ in `theory/04-video-player-gesture-suite.md`). Preserve release velocity on close, spring back smoothly if cancelled, and always keep a visible close button for non-swipe users.

## 13. Spinner Delay
Prevent fast loads from flashing noisy spinners: wait **~300 ms** before showing a spinner (or ~120 ms for breathing skeletons per `theory/07`). Once a spinner appears, keep it visible for at least **~500 ms** so it never flickers on/off, and keep existing content visible while refreshing instead of blanking the screen.

## 14. Common Region
Elements inside a shared bounded container read as one group (Palmer, 1992). Keep internal container padding larger than or balanced against sibling gaps, and cap nested box depth at **1–2 levels maximum**—boxes inside boxes inside boxes destroy hierarchy.

## 15. Recognition Over Recall
Surface options visually instead of forcing users to memorize commands or syntax (Nielsen's 6th heuristic): show recent searches, frequent reactions, autocomplete, and visible menus. Keep keyboard shortcuts and command palettes as accelerators, never the only path.

## 16. Signifiers
Provide clear, quiet cues showing what is interactive (Don Norman): sheet grabber pills, list disclosure chevrons, cropped edge cards on scrollable rows. If a user taps a swipe-only element, respond with a subtle **300–500 ms** non-blocking nudge hint showing the valid gesture direction.

## 17. Proximity
Keep related items close and push unrelated groups apart: internal group spacing should be at most half the space between distinct groups (e.g., `4–8 px` inside a search result vs. `24–32 px` between results, `theory/09-spatial-design-and-layout.md`). A label must always sit closer to its own input than to the field above it.

## 18. Postel's Law (Forgiving Input)
Be liberal in what you accept and strict in what you store/display. Accept phone numbers with dots, spaces, dashes, or parentheses (`613.555 0199`, `(613) 555-0199`, `+1 613 555 0199`), strip formatting to validate, and store/display one canonical normalized format. Reject input only when semantic meaning is invalid—never because of whitespace or punctuation.

## 19. Aesthetic-Usability Effect
Interfaces perceived as refined and cohesive are experienced as easier to use (Kurosu & Kashimura, 1995). Invest craft into high-frequency signature moments while remembering that visual polish can mask usability flaws—always validate flows by observing real user behavior, not just visual approval.

---

## Pre-Ship Quick Checks
- [ ] Do carousels snap cleanly to whole cards and reordered lists animate via FLIP?
- [ ] Are core navigation landmarks in conventional locations (Jakob's law)?
- [ ] Do irreversible destructive actions require exact confirmation (poka-yoke)?
- [ ] Do fast loads suppress spinner flicker (~300 ms delay), and slow loads communicate real steps?
- [ ] Does the app absorb complexity (Tesler's law) and accept messy formatting (Postel's law)?
- [ ] Does every flow respect `prefers-reduced-motion`?
