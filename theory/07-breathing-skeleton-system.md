# Premium Breathing Skeleton & Placeholder-First System (Zero Shimmer)
> **Summary:** Apple TV-grade restrained placeholder system with strictly prohibited shimmer, stationary cosine opacity breathing (0.92–1.00 over 2.8s), single shared clock, adaptive scroll/thermal/memory pause, and zero-CLS loading transitions.
> **Load when:** Designing, building, or reviewing loading states, skeleton screens, poster/thumbnail placeholders, or image-to-content fade transitions.

## 1. Visual Philosophy & Restraint

Use the calm visual restraint of premium streaming apps (such as Apple TV) as a **quality reference**, without copying their interface or redesigning the existing app.
- Match the existing app's exact card geometry, poster/landscape aspect ratios, corner radii, spacing, and typography hierarchy.
- Use understated, low-contrast, theme-aware neutral surface colors native to the existing design system.
- Maintain the exact visual silhouette of real content so the skeleton feels like a natural, unfinished version of the real UI—never a generic web loading template.
- **Zero Artificial Decoration:** Do not introduce new color palettes, gradients, glowing borders, animated outlines, particles, or glass effects just to make loading look flashy.
- **Cheaper Than Real Content:** A skeleton must require zero network requests, zero image downloads, zero bitmap allocations, zero blur, zero video/canvas overhead, and zero app-wide state updates.

---

## 2. ABSOLUTELY NO SHIMMER (Hard Prohibition)

Shimmer animations are **strictly prohibited** under all circumstances. Do **not** implement or approximate:
- Moving gradient bands or diagonal/horizontal shimmer
- Sweeping highlights or traveling light reflections
- Animated gradient masks or moving alpha masks
- Repeating brightness sweeps or moving gloss overlays
- Animated shine particles, wave-like loading effects, or flashing transitions
- Importing any third-party shimmer library

**The skeleton must breathe, never shimmer.**

---

## 3. Stationary Breathing Animation Model

Animate a subtle, stationary opacity pulse across the placeholder surface so it gently brightens and returns without drawing attention away from loaded content.

### 3.1 Mathematical Model & Starting Parameters
$$\alpha_{min} = 0.92, \qquad \alpha_{max} = 1.00, \qquad T_{cycle} = 2.8\text{ seconds}$$

Smooth, symmetric cosine breathing curve:
$$\alpha(t) = \alpha_{min} + (\alpha_{max} - \alpha_{min})\frac{1 - \cos(2\pi t / T_{cycle})}{2}$$

*(Tune these starting parameters against the actual display, dark/light theme contrast, and low-end hardware performance.)*

### 3.2 Mandatory Engineering Rules
1. Animate **only opacity** (or an equally inexpensive compositor-compatible color/alpha property).
2. **Never animate** skeleton position, width, height, scale, or moving highlights.
3. **Single Shared Clock Law:** Never create one animation controller per card/poster. Use **one shared, lightweight animation clock** driving only currently visible skeletons.
4. **Zero Whole-List Rebuilds:** The shared breathing clock must never trigger whole-list or parent-screen rebuilds/recompositions.
5. **No Expensive Offscreen Layers:** Profile the chosen opacity path so group opacity does not trigger costly offscreen compositing passes (`saveLayer`).
6. Keep amplitude subtle—placeholders must never visibly flash or blink.

---

## 4. Adaptive Breathing Behavior (Performance & Accessibility)

| System Condition | Required Skeleton Behavior |
| --- | --- |
| **Idle scrolling** | Visible skeletons breathe gently on the single shared clock; off-screen skeletons do zero work. |
| **Moderate scrolling** | Continue lightweight breathing **only** while frame delivery remains healthy; never add work. |
| **Aggressive scrolling / fling** | **Pause** optional breathing and freeze visible placeholders at a stable static state so scroll rendering and image decode get 100% priority. |
| **Memory or thermal pressure** | **Freeze** skeletons into static neutral surfaces; disable nonessential animation while keeping exact geometry. |
| **Reduced-motion enabled** | Strictly **static** placeholders at all times. |
| **Scroll settles** | Resume breathing smoothly from the shared phase rather than abruptly snapping every card. |

---

## 5. Content-Matched Skeleton Geometry

Build dedicated variants matching real components—never generic identical rectangles:
- **Portrait posters:** Exact poster aspect ratio, corner radius, dimensions, and optional restrained static metadata lines matching real cards.
- **Landscape thumbnails / episode cards:** Exact landscape ratio, spacing, and title/metadata placement.
- **Hero sections:** Exact hero dimensions reserving both media and text regions with zero shift.
- **Text & metadata:** Restrained static shapes approximating real line lengths and alignment; avoid excessive repeated lines.
- **Navigation & controls:** Do **not** skeletonize already-available, functional navigation chrome or player controls—only represent genuinely loading content.

---

## 6. Placeholder-First Rendering & Zero-CLS Transitions

Every image-bearing component (posters, landscape thumbnails, hero artwork, episode thumbnails, recently updated cards) must reserve its final exact dimensions **before** decoding begins:
- **Zero layout shift:** Never collapse image boxes on loading or failure; never jump layouts when images decode.
- **Anti-flash appearance delay:** Avoid flashing a skeleton when cached/fast images load almost instantly. Use a configurable initial delay of approximately **$120\text{ ms}$** (calibrated against the real image pipeline).
- **Commitment:** Once displayed, hold the skeleton steadily until real content is ready; never show a placeholder after real content is already available.
- **Restrained crossfade:** Transition to the decoded image with a short, lightweight opacity fade of approximately **$120\text{–}180\text{ ms}$** without extra layout passes or GPU spikes.
- **Cancellation:** Immediately cancel obsolete placeholder timers/work when an item leaves the viewport or is destroyed.
