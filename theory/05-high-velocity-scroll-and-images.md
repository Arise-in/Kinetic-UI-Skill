# High-Velocity Scroll Optimization, Virtualization & Velocity-Aware Image Pipeline
> **Summary:** Profiling-first scroll jank elimination, direction/velocity-adaptive list virtualization, P0–P3 bounded priority image pipeline, zero per-frame rebuilds, framework-specific rules, and A/B/C diagnostic experiments.
> **Load when:** Fixing scroll/fling FPS drops, list jank, poster/thumbnail loading lag, image decode stalls, excessive recomposition/rebuilds, or optimizing vertical/horizontal scrolling feeds.

## 1. Core Principle: Why Fast Flings Drop Frames

During slow scrolling, the system has enough budget to construct cards, decode posters, compute layouts, and composite frames. During rapid flings, new items enter the viewport far faster than synchronous decoding, component rebuilding, layout measurement, GC spikes, or GPU overdraw can complete.
- **Do not** try to fix scroll jank by adding more spring equations or animation complexity.
- **Profile first:** Capture Release/Profile traces during slow scrolling, medium scrolling, repeated maximum-speed flings, and rapid direction reversals. Identify the **top three measured bottlenecks** and fix those first.

### Bottleneck Checklist (Measure, Never Guess)
- UI/main-thread blocking or JS/framework-runtime saturation
- Excessive component rebuilding or recomposition
- List virtualization failures or unbounded overscan
- Repeated layout and measurement passes
- Synchronous image decoding, resizing, or full-resolution bitmap allocations
- Excessive concurrent network requests or texture uploads
- Garbage collection spikes during scroll callbacks
- GPU overdraw, large blur layers, or expensive offscreen compositing
- Memory-bandwidth contention and excessive cross-thread/bridge scroll listeners

---

## 2. Intelligent List Virtualization

Inspect every major vertical and horizontal scrolling collection and fix the existing framework's virtualization configuration (do not add a new list library unless the existing one is demonstrably inadequate):
- Construct **only** visible items plus a controlled overscan region.
- Use **stable item identities and stable keys**.
- Avoid rebuilding unrelated cards and avoid unnecessary layout recalculation.
- Reuse compatible item structures and maintain consistent item dimensions (`itemExtent` / fixed aspect ratios) where applicable.
- Preserve existing item ordering, interactions, and visual design.
- **Direction & velocity-adaptive overscan:** Prioritize preparing the upcoming visible region in the active scroll direction rather than instantiating hundreds of cards the user immediately flings past.
- **Never set overscan to zero:** Prevent blank gaps, missing cards, and delayed content appearance.

---

## 3. Velocity-Aware Bounded Image Pipeline (P0–P3)

Build a **small bounded priority queue** on top of the existing image system (never create a second competing cache, and never alter image URLs, API contracts, or content selection):

| Priority | Scope | Policy |
| --- | --- | --- |
| **P0** | Currently visible in viewport | Highest priority; never preempted by prefetch. Keep already-visible decoded images available during fast scrolling. |
| **P1** | Immediately upcoming in current scroll direction | Next priority; prepared using scroll direction and velocity. |
| **P2** | Near upcoming viewport | Scheduled only when P0/P1 budgets have headroom. |
| **P3** | Behind viewport or unrelated background prefetch | Lowest priority; **cancel or suspend** during aggressive scrolling or active video playback. |

### Mandatory Pipeline Rules
- Decode images **asynchronously**; never perform expensive decoding on the UI thread.
- Decode close to **actual display dimensions** (never allocate full-resolution bitmaps for small thumbnails).
- **Cancel obsolete** decode and network requests as soon as items leave the active window.
- Deduplicate identical concurrent requests and reuse cached decoded bitmaps.
- **Bound concurrent decode operations** so image work never saturates CPU/memory bandwidth.
- Preserve exact placeholder dimensions while loading to prevent layout shifts (CLS = 0).
- Never fire hundreds of speculative image requests during a fling.

---

## 4. Eliminate Per-Frame Rebuilding

Inspect every scroll listener and reactive state dependency. A scroll offset change must **never** rebuild the entire screen, navigation shell, or every card.
- Strictly separate:
  1. Raw scroll position
  2. Visual animation state
  3. Visibility calculations
  4. Analytics and pagination triggers
  5. Image-prefetch decisions
  6. Skeleton animation state
- Use narrowly scoped observers and throttled side effects; update only components whose visible state genuinely changed.
- Never write local scroll offset into global application state.
- Avoid pushing every raw touch/scroll sample across an expensive JS/native bridge; execute scroll-linked transforms on the UI thread where supported.

---

## 5. Framework-Specific Implementation Guide

Detect the actual framework first and apply its native best practices without installing unnecessary packages:
- **Android `RecyclerView`:** Audit view recycling, `setHasStableIds(true)`, item prefetch, shared `RecycledViewPool`, async image decode sizing, layout depth, and placeholder view reuse.
- **Jetpack Compose:** Audit `LazyColumn`/`LazyRow` virtualization, stable `key` and `contentType`, unstable lambda/data parameters causing recomposition, deferred state reads, `derivedStateOf`, and `graphicsLayer`.
- **React Native:** Audit `FlatList` (or existing virtualized list), `renderItem` memoization/stability, bridge traffic, native image decoding, `windowSize`, `maxToRenderPerBatch`, `getItemLayout`, and UI-thread Reanimated worklets.
- **Flutter:** Audit `ListView.builder` / slivers, `itemExtent` or `prototypeItem`, `ImageCache` bounds, `cacheWidth`/`cacheHeight` decode sizing, widget reconstruction, and targeted `RepaintBoundary` usage.
- **Web / Hybrid:** Audit DOM node count, layout thrashing, paint/compositing cost, `loading`/fetch priority, CSS `content-visibility` / `contain`, and passive `requestAnimationFrame`-gated scroll handlers.

---

## 6. Required A/B/C Diagnostic Experiments

Run three comparable tests (in Release/Profile builds) to isolate image bottlenecks from rendering/layout bottlenecks:
- **Test A — Normal Production Content:** Baseline image requests, decoding, skeletons, and scrolling.
- **Test B — Skeleton-Only Diagnostic Mode:** Temporarily replace image requests and decoding with fixed-dimension skeleton placeholders (preserving exact card dimensions, aspect ratios, list structure, and component hierarchy; zero image downloads or bitmap decoding). **Never ship this mode enabled.**
- **Test C — Optimized Production Pipeline:** Completed virtualization, P0–P3 bounded image scheduler, memory bounds, and breathing skeleton system.

### Diagnostic Decision Matrix
- **B is smooth, A stutters:** Bottleneck is image decoding, texture uploads, or prefetch storming.
- **B still stutters:** Bottleneck is layout, virtualization, framework recomposition/rebuilds, scroll listeners, GC spikes, or GPU compositing.
- **C improves substantially:** Verify image quality, caching, placeholder transitions, and zero blank gaps.
- **Skeleton breathing adds measurable frame cost:** Optimize the shared clock or pause breathing earlier during motion.

### Required Stress Matrix
Test all three modes across: slow scroll, medium scroll, repeated maximum-speed flings, rapid direction reversals, cold image cache, warm image cache, limited network bandwidth, low-memory conditions, skeleton-only rendering, and active video playback with background content loaded.
