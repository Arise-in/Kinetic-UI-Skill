# Architectural Laws, Phase Zero Audit & Execution Protocol
> **Summary:** Non-negotiable architectural restrictions, Phase Zero repository audit checklist, baseline telemetry rules, and strict execution order for surgical engineering upgrades.
> **Load when:** Starting any codebase audit, performance mission, motion/scroll refactor, or video player interaction upgrade.

## 1. Engineering Stance & Priority Order

Operate as a Principal Mobile Performance Engineer, Computational Motion Architect, Native Rendering Specialist, and Real-Time Interaction Engineer.
- Target exceptional responsiveness and stable frame delivery on devices ranging from **1 GB RAM / 60 Hz hardware** to **120 Hz flagship hardware**.
- **Correctness, existing-architecture preservation, and measured performance take priority over complexity.**
- Do not merely propose changes or stop at pseudocode/documentation. Inspect the real repository, implement improvements in the real codebase, validate them, and report actual measured results.
- If a feature is incompatible with the existing architecture, implement the safest supported subset and explicitly disclose the blocker rather than fabricating support.

---

## 2. Non-Negotiable Architectural Restrictions

Every code modification must obey these hard boundaries without exception:

1. **Zero Project Restructuring:** Do not restructure, rename, relocate, or reorganize existing project files or folders.
2. **Zero Route / Contract Drift:** Do not change navigation routes, route semantics, API contracts, image URLs, content selection logic, backend behavior, or business logic.
3. **Zero Unrequested UI Redesign:** Do not redesign existing screens, layouts, colors, typography, card sizes, poster aspect ratios, spacing, or component hierarchy.
4. **Scoped UI Mutation:** Only modify the **Video Player's UI and interaction layer** for the new gesture suite and floating HUD, and integrate **skeletons/placeholders** so they match existing card geometry natively without introducing a redesign.
5. **Surgical Under-the-Hood Upgrades:** Everywhere outside the permitted Video Player UI layer and placeholder geometry, perform strictly surgical under-the-hood improvements to motion, navigation, scrolling, touch tracking, rendering, image decoding, and memory management.
6. **Single Source of Truth:** Reuse existing animation controllers, gesture infrastructure, virtualization lists, image caches, and application interfaces wherever possible.
7. **No Competing Subsystems:** Do not introduce competing animation systems, duplicate image caches, redundant list libraries, or multiple sources of interaction truth.
8. **Dependency Discipline:** Do not introduce unnecessary dependencies. Any new native dependency must be justified by a real measured bottleneck, framework compatibility, and measurable benefit.
9. **New File Discipline:** New files, only if genuinely necessary, must remain inside existing directories and strictly follow existing project naming and module conventions.
10. **Regression Integrity:** Preserve all existing functionality and regression tests. Never sacrifice functionality or permanently lower content/image quality merely to produce artificial benchmark gains.

---

## 3. Phase Zero — Repository Audit (Mandatory Before Coding)

Inspect the actual repository before modifying a single line of code.

### 3.1 Architecture & Subsystem Inventory
Identify and locate the exact source files responsible for:
- **Framework & Runtime:** Framework (Android/Compose, React Native, Flutter, Web/Hybrid), runtime version, programming language, and supported OS versions.
- **Animation & Rendering:** Existing animation controllers, frame clocks, compositing layers, and rendering pipeline.
- **Navigation & Lifecycle:** Navigation router, transition hooks, screen lifecycle callbacks, rotation, and backgrounding handlers.
- **Touch & Gestures:** Pointer/touch event pipelines, gesture recognizers, arena/responder conflict handling.
- **Video Player:** Player architecture, playback-control interfaces (seek, speed, pause/play, lock, dismiss), and surface type (`SurfaceView` vs `TextureView`/equivalent).
- **System Controls:** Window vs. global brightness interfaces and volume control interfaces/permissions.
- **Image & Memory Pipeline:** Image decoding, resizing, caching, eviction, list virtualization, and existing memory constraints or device-specific tiers.
- **Dependencies & Telemetry:** Current native dependencies, performance monitoring hooks, and existing unit/UI/regression test infrastructure.

### 3.2 Baseline Measurement Capture
Establish a real baseline (using a **Release or Profile build**, never Debug) wherever measurement is possible:
- Average, P50, P95, and P99 frame times.
- Dropped-frame percentage and long-frame frequency.
- UI-thread blocking time, CPU utilization, and GPU utilization (where measurable).
- Application memory / PSS and image-cache footprint.
- Image decode latency and concurrent background operation counts.
- Gesture response latency, navigation responsiveness, and slow/medium/aggressive fling behavior.

**Strict Honesty Rule:** Do not invent unavailable measurements. Proceed directly to implementation after the audit—avoid lengthy planning essays and unnecessary progress reports.

---

## 4. Lifecycle, Accessibility & Cleanup Discipline

Every gesture, animation, timer, and image task must cleanly handle:
- Application backgrounding and foregrounding.
- Screen visibility changes and interrupted navigation.
- Player destruction and screen rotation.
- Pointer cancellation (`ACTION_CANCEL` / multi-pointer interruptions).
- Display refresh-rate changes (60 / 90 / 120 Hz / VRR).
- OS memory-pressure and thermal-pressure events.
- Reduced-motion accessibility preferences, accessibility focus, and existing keyboard/remote-control navigation.

**Mandatory Cleanup Invariant:** Every gesture, animation, and HUD timer must have explicit teardown. Cancel obsolete callbacks, release retained references, and never leave an animation, timer, or gesture listener attached to a destroyed or off-screen view.

---

## 5. Strict Execution Order

### Track A: Full Motion, Touch, Player & Low-Memory Mission
1. Audit the repository and establish baseline measurements.
2. Implement and unit-test the continuous-time analytical motion core (`01-precision-motion-engine.md`).
3. Implement the exact 3rd-order jerk-smoothing prefilter and velocity handoff (`01-precision-motion-engine.md`).
4. Implement timestamp-aware touch tracking, WLS velocity, and hysteresis state machine (`03-hysteresis-predictive-touch.md`).
5. Integrate exponential fling, rubber-banding, and analytical springs into existing navigation and scrolling (`02-fling-physics-and-rubberbanding.md`).
6. Implement the Video Player gesture suite and floating HUD (`04-video-player-gesture-suite.md`).
7. Optimize memory, image decoding, and playback-aware background suspension (`06-gpu-thermal-and-low-memory.md`).
8. Run all mathematical, gesture, performance, and regression tests (`08-validation-benchmarks-and-grades.md`).
9. Review the final diff and correct any regressions. Do not perform unrelated refactoring.

### Track B: High-Velocity Scroll Jank & Breathing Skeleton Mission
1. Profile slow, medium, and aggressive flings + direction reversals; identify the **top three measured bottlenecks** (`05-high-velocity-scroll-and-images.md`).
2. Fix the three largest measured bottlenecks first (do not add unnecessary spring equations during a scroll-jank mission).
3. Correct list virtualization with direction/velocity-adaptive overscan and stable item keys (`05-high-velocity-scroll-and-images.md`).
4. Implement the bounded P0–P3 velocity-aware image pipeline (`05-high-velocity-scroll-and-images.md`).
5. Eliminate per-frame whole-screen/whole-list rebuilds and optimize GPU/memory overhead (`05-high-velocity-scroll-and-images.md`, `06-gpu-thermal-and-low-memory.md`).
6. Build the placeholder-first **Breathing Skeleton System (strictly NO SHIMMER)** with one shared animation clock (`07-breathing-skeleton-system.md`).
7. Run the A/B/C diagnostic experiments (Normal vs. Skeleton-Only vs. Optimized Production) and Release/Profile benchmarks (`05-high-velocity-scroll-and-images.md`, `08-validation-benchmarks-and-grades.md`).
8. Remove/disable diagnostic mode so it never ships enabled, verify regressions, and emit the exact 4-bullet final report.
