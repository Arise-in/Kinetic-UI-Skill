# UX Motion: 20 Principles (Timings, Easings & Perceptual Physics)
> **Summary:** 20 actionable UX motion and animation principles with concrete timings, easings, sizes, and pre-ship checks—harmonized with `theory/01`–`02` continuous-time physics and `theory/06` reduced-motion rules.
> **Load when:** Designing or reviewing UI animations, transitions, hover/press states, menus, modals, drag interactions, stagger cascades, or any moving interface element.

## Precedence Rule
When implementing production springs, flings, or rubber-banding, use the continuous-time analytical equations in `theory/01-precision-motion-engine.md` and `theory/02-fling-physics-and-rubberbanding.md`. Use the 20 principles below to govern **intent, choreography, timing, origin, and restraint**. Most screens need 4–5 principles, never all 20.

When building, apply rules quietly and note key choices concisely. When reviewing, cite the broken principle, exact location, and concrete fix.

---

## 1. Squash and Stretch
Things squish on impact, giving physical weight. On a bounce or press, squash one axis and stretch the other to conserve area (`scaleX: 1.1`, `scaleY: 0.9`). Keep duration between **80–150 ms**. Use on playful, physical elements (toggles, like buttons, draggable cards). **Never squash text, numbers, or data.**

## 2. Anticipation
A small counter-movement right before the main action (like crouching before a jump): a send button pulling back before flying off, or a card dipping before launching. Wind-up runs **60–200 ms** and travels **5–25%** of the main move. Reserve for launches and major actions—plain buttons do not need anticipation.

## 3. Stagger
Bring lists in sequentially rather than all at once. Use **30–60 ms** between items and keep the entire cascade under **~300 ms**. Beyond the first **6–8 items**, reveal the rest together so long lists never make users wait.

## 4. Follow-Through
Details keep moving a beat after the main body stops, then settle. Let child elements lag the parent by **20–60 ms**, or use an underdamped spring (`theory/01-precision-motion-engine.md`, $\zeta \in [0.70, 0.85]$ for playful elements or $[0.85, 0.92]$ for restrained cards/sheets). Ideal for sheets, cards with avatars, and layered elements.

## 5. Slow In, Slow Out
Nothing in physical reality starts or stops at constant velocity.
- **Entering:** ease-out (`cubic-bezier(0.16, 1, 0.3, 1)`) or analytical spring.
- **Leaving:** ease-in (`cubic-bezier(0.7, 0, 0.84, 0)`).
- **Moving between on-screen positions:** ease-in-out (`cubic-bezier(0.65, 0, 0.35, 1)`).
- **Linear:** strictly reserved for continuous spinners, progress bars, and marquees.

## 6. Moving in Arcs
Diagonal travel should curve rather than cut a mechanical straight line. Animate X and Y with complementary easings (e.g., ease-out on one axis, ease-in on the other) so the trajectory bends naturally. Short moves under **~40 px** may stay straight.

## 7. Secondary Action
A small supporting motion that reinforces the primary action: a heart filling while the counter ticks up, or a checkmark drawing while the button shifts color. Runs simultaneously or immediately after, and must stay quieter than the main action. If it competes for attention, cut it.

## 8. Snappy Timing
Duration defines perceived speed:
- **Micro-feedback (hover, press):** **100–150 ms**
- **Standard UI transitions:** **150–300 ms**
- **Large panels / full-screen moves:** up to **~400 ms**
- **Over 500 ms:** feels sluggish unless it is a rare, one-time moment (e.g., onboarding).

## 9. Exaggerated Feedback
Push past realism briefly so a key moment lands: a like popping to **1.2x** before settling, or an invalid password shaking **3 times over ~300 ms**. Keep it brief and rare—if everything is exaggerated, nothing stands out.

## 10. Solid Drawing in 3D
Give flat surfaces tactile depth using layered shadows (light mode) or stepped surface luminance (dark mode, `theory/11`), directional top-edge specular highlights (`theory/10`), and subtle perspective tilts (`rotateX`/`rotateY` up to **10–15°** with `perspective: 800–1200px`).

## 11. Origin Awareness
Elements must grow out of the trigger that summoned them. Set `transform-origin` to the anchor (e.g., dropdown from its button, popover from its trigger, modal from its card; Radix exposes `--radix-popover-content-transform-origin`). Scaling from an arbitrary screen center breaks cause and effect.

## 12. Fitts's Law
Bigger, closer targets are faster to acquire. Enforce platform minimums (**44 × 44 pt** Apple, **48 × 48 dp** Android/Material, `theory/09-spatial-design-and-layout.md`) by padding the hit target even when the visible icon is smaller. Place frequent actions near the user's thumb or cursor; on desktop, screen edges and corners offer infinite effective target depth.

## 13. Rubber Banding
When dragging past a scroll boundary, apply smooth resistance instead of a hard stop, then spring back on release.
- **Canonical physics (`theory/02-fling-physics-and-rubberbanding.md`):** Use $f(x) = D_{max}\tanh(0.55x / D_{max})$ for smooth bounded overscroll with exact initial slope `0.55`. (An older rational approximation `offset = (1 - 1 / (drag * 0.55 / size + 1)) * size` shares the same `0.55` initial slope.)

## 14. Hick's Law
More choices increase decision latency. Trim options, group related items, hide advanced settings behind progressive disclosure, and explicitly mark the recommended default when one choice fits most users.

## 15. Von Restorff Effect
The single element that looks distinct is remembered and noticed first. Give the primary CTA or recommended plan a distinct visual treatment—**only one per view**. Two competing highlights cancel each other out.

## 16. Doherty Threshold
Respond within **400 ms** to keep the user in flow, and provide immediate visual acknowledgment within **100 ms**. If backend work takes longer, update optimistically, show a breathing skeleton (`theory/07`), or display progress. Never leave a tap/click without visible response.

## 17. Interruptible Motion
Users must be able to change their mind mid-animation. Always retarget from the **current analytical position and velocity** (`theory/01-precision-motion-engine.md`), never restarting from rest and never blocking input. Prefer springs/transitions over non-interruptible CSS `@keyframes` for menus, drawers, sheets, and toggles.

## 18. Fast Closing
Exits must run faster than entrances (**1/2 to 1/3** of entry duration). Opening orients the user to where something came from; closing gets out of the way once they are done (e.g., open in **250 ms** ease-out, close in **100–150 ms** ease-in).

## 19. Peak-End Rule
People judge an experience by its emotional peak (best or worst moment) and its ending. Give flow completions a crisp, memorable finish (checkmark draw, clean confirmation), and fix the single most frustrating step first.

## 20. Frequency of Use
The more often an interaction repeats, the less it should animate. A command palette opened 50 times a day should appear nearly instantaneously with zero flourish. Reserve richer motion for onboarding, first-time success, and rare milestones. Always honor `prefers-reduced-motion` by swapping movement for an instant state change or subtle crossfade.

---

## Pre-Ship Quick Checks
- [ ] Does every animation serve feedback, orientation, or emphasis?
- [ ] Are durations within range, and do exits run faster than entrances?
- [ ] Does every popover, menu, and modal originate from its trigger?
- [ ] Is every moving element interruptible and velocity-preserving?
- [ ] Does every click/tap produce visible feedback within 100 ms?
- [ ] Does the full flow work cleanly with `prefers-reduced-motion` enabled?
