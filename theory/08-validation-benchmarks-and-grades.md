# Validation, Noisy Gesture Simulations, Release Benchmarks & Quality Grades
> **Summary:** Mandatory mathematical unit tests, noisy gesture simulations, Release/Profile-only benchmark rules, quality grading rubric, regression gates, and the exact 4-bullet final report format.
> **Load when:** Verifying any motion/gesture/scroll/skeleton implementation, running benchmarks, grading a UI/UX design or build, or writing the final engineering report.

## 1. Mathematical Unit Tests (Mandatory)

Every motion and control equation must pass deterministic automated unit tests verifying:
- Exact boundary conditions: $x(0) = x_0$ and $v(0) = v_0$.
- Critical ($\zeta = 1$), underdamped ($0 < \zeta < 1$), and overdamped ($\zeta > 1$) branches.
- Near-critical stability ($|\zeta - 1| \to 0$) with zero catastrophic cancellation or `NaN`.
- Third-order prefilter step response and **zero initial acceleration from rest** ($v_0 = 0 \implies a(0) = 0$).
- Velocity handoff ($|v_0| \geq 50\text{ logical px/s}$ bypasses prefilter cleanly).
- Mid-flight target retargeting preserving continuous position and velocity.
- Exact exponential fling displacement $\Delta x$, continuous landing projection $x_{projected}$, and stopping time $t_{stop}$.
- Hyperbolic rubber-banding bounds ($|f(x)| < D_{max}$, initial slope $0.55$).
- Perceptual brightness/volume forward $B(u)$ and inverse $u_0$ round-trip accuracy.
- **Frame-rate invariance:** identical analytical position/velocity at equivalent elapsed time $t$ across 60 Hz, 90 Hz, and 120 Hz sampling grids.

---

## 2. Noisy Gesture Simulations (Mandatory)

Simulate realistic imperfect human touch streams and verify **zero gesture chatter** and **clean state recovery** across:
- $\pm 2\text{ px}$ and $\pm 4\text{ px}$ coordinate noise.
- $8\text{–}25\text{ ms}$ irregular sample intervals.
- Slow drags, fast flicks, and sudden direction reversals.
- Movement lingering right on hysteresis threshold boundaries ($T_{low}$ / $T_{high}$).
- Rapid repeated double-taps (verifying single stacked pending seek target).
- Long-press $2.0\times$ cancellation (verifying original speed always restores).
- Multiple pointers / accidental palm touches.
- System edge gestures inside the 28 dp / OS-inset dead zone.
- Phase-plane swipe-down dismissal (commit vs. spring-back).
- Vertical scrub gear changes (verifying **zero timeline teleportation**).
- Navigation during an active gesture, screen rotation, and `ACTION_CANCEL` pointer cancellation.

---

## 3. Release/Profile Benchmarking & Honesty Rules

- **NEVER benchmark a Debug build.** Capture all performance data exclusively on a **Release or Profile build** with production optimizations enabled (e.g., R8 + Baseline Profiles on Android, production Hermes bundle on React Native, `--profile`/`--release` on Flutter).
- Measure before and after under identical conditions:
  - Average, **P50, P95, and P99 frame times**
  - Dropped-frame percentage and long-frame frequency
  - UI-thread blocking time, CPU utilization, and GPU utilization (where measurable)
  - Application memory / PSS and image-cache footprint
  - Image decode latency and concurrent background operation count
  - Skeleton animation overhead, navigation responsiveness, and player gesture response
- **Strict Attribution Law:** Clearly separate:
  1. Real-device measurements
  2. Emulator measurements
  3. Automated simulations
  4. Estimates
  5. Unverified hardware targets (e.g., if a physical 1 GB RAM device is unavailable, explicitly mark it **unverified**).
- Never invent benchmarks. Never claim 120 FPS on a 60 Hz display.

---

## 4. Regression Gates (All Must Pass)

- Navigation routes and route semantics are unchanged.
- Screen structure, colors, typography, and styling remain unchanged outside the permitted Video Player interaction layer and content-matched skeleton geometry.
- Existing video playback, controls, APIs, and business logic remain intact.
- No unnecessary network requests or duplicate caches were introduced.
- Diagnostic skeleton-only mode is disabled / never shipped enabled.
- Zero gesture, animation, or timer lifecycle leaks.
- All existing unit/UI/regression tests continue to pass.

---

## 5. Integrated Quality Grading Scale (Design + Engineering)

Grade every design review and engineering build strictly against measured findings:

| Grade | Criteria (Must Satisfy All) |
| --- | --- |
| **Grade A — Premium / Ship-Ready** | Zero Critical findings and zero High findings. Accessibility floor passes with measured contrast/target numbers. Continuous-time physics, zero shimmer, bounded memory ($\leq 15\%$ heap image cache), and materially reduced P95/P99 missed frame deadlines on Release/Profile builds. Distinct design point of view with zero generic template clutter. |
| **Grade B — Good / Minor Polish** | Zero Critical findings; at most 1–2 Medium/Low polish items. Core physics, virtualization, image priorities, and breathing skeleton work cleanly without layout shift or gesture chatter; minor tuning or copy/craft polish remains. |
| **Grade C — Needs Work** | Multiple High findings (noticeable fling jank, per-frame rebuilds, generic templated look, missing platform conventions, or uncalibrated thresholds) even if no Critical failures exist. Must not ship before fixing High issues. |
| **Grade F — Critical / Blocked** | Any Critical failure: accessibility failure (contrast $<4.5:1$ body / $<3:1$ large, unreadable type, missing labels), shimmer used instead of breathing, Euler/broken physics or timeline teleportation, navigation/API regression, unbounded memory leak, or fabricated benchmark claims. |

---

## 6. Mandatory Final Report Contract (Exactly Four Bullets)

For engineering implementation missions, end with **exact four bullets**—no lengthy compliance essays, no claims of success just because code compiles:

1. **Implemented / Root Causes:** Top measured root causes identified, major changes implemented, and modified file paths.
2. **Validation:** Mathematical, gesture, diagnostic, and regression tests executed with actual pass/fail results.
3. **Performance:** Actual before-and-after measurements (P50/P95/P99 frame times, dropped frames, memory/cache, decode latency), explicitly separating real-device results from emulator/simulations.
4. **Limitations:** Remaining unresolved issues, architectural restrictions, and hardware targets not yet verified (e.g., physical 1 GB RAM device).
