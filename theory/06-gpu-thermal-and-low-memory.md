# GPU Frame-Time Control, Thermal Hysteresis & Low-Memory Execution
> **Summary:** 60/90/120 Hz frame budgets, motion-velocity rendering hysteresis (450/40 px/s), independent OS thermal handling, 1 GB RAM <=15% heap image cache, SurfaceView video, playback-aware suspension, and native API allow-list.
> **Load when:** Optimizing frame deadlines, GPU compositing/blur overhead, thermal throttling, low-RAM (1 GB class) stability, image memory budgets, or active video playback resource protection.

## 1. Frame Budgets & Refresh-Rate Honesty

| Display Refresh Rate | Frame Budget |
| --- | --- |
| **60 Hz** | **16.67 ms** |
| **90 Hz** | **11.11 ms** |
| **120 Hz** | **8.33 ms** |

- Support all available device refresh configurations and Variable Refresh Rate (VRR) using the framework's native frame scheduler.
- **Honesty Law:** Never claim 120 displayed FPS on 60 Hz hardware.
- **Fling Work Priority Order:**
  1. Maintain the active scrolling/gesture frame.
  2. Render currently visible content.
  3. Keep visible placeholders or decoded images stable.
  4. Prepare the upcoming viewport.
  5. Process background work last.
  6. Resume optional decorative/skeleton breathing only when headroom permits.
- Never delay essential touch handling or scrolling to run image decoding or decorative effects.

---

## 2. GPU Compositing & Motion-Velocity Rendering Hysteresis

### 2.1 Compositor-Friendly Properties
- Prefer transient compositor properties: **translation, scale, and alpha/opacity**.
- Avoid unnecessary layout passes, backdrop filters, large blur regions, heavy shadows, nested transparency layers, dynamic clipping, repeated texture uploads, and excessive offscreen compositing.
- **Measure Independently:** Do not assume moving work onto the GPU is automatically faster; profile UI-thread and GPU-thread times separately.

### 2.2 Motion-Velocity Rendering Hysteresis
Implement a temporary lightweight rendering mode during high-velocity interactions without altering permanent UI styling or layout:
- **Enter lightweight mode:** at approximately **$450\text{ logical px/s}$**.
- **Exit / restore optional effects:** only after velocity drops **below $40\text{ logical px/s}$ for at least $80\text{ ms}$**.
- While in lightweight mode, temporarily suspend/reduce optional expensive effects (large blur layers, decorative parallax, nonessential shadows, optional skeleton breathing).
- Calibrate these starting thresholds against actual measured rendering performance.

### 2.3 Independent OS Thermal State
- Treat **OS thermal pressure** and **gesture velocity** as strictly independent inputs.
- Read real OS thermal-state signals where supported; never infer device temperature solely from scroll speed.
- Apply hysteresis-controlled rendering degradation under thermal pressure while **always preserving essential video rendering and content readability**.

---

## 3. Low-Memory Execution Architecture (~1 GB Physical RAM Class)

Target ~1 GB RAM devices without ever assuming the application can consume all system RAM.

### 3.1 Bounded Memory & Image Cache Ceiling
- Query OS-reported memory class and application heap limits.
- **Initial image/bitmap cache ceiling:**
  $$\text{Image cache} \leq 15\%\text{ of reported application heap budget}$$
  *(This ceiling governs the image cache specifically, not total application RAM.)*
- Dynamically shrink and evict the image cache under OS memory-pressure signals.

### 3.2 Memory-Safe Image & View Lifecycle
- Decode to exact target display dimensions; never retain full-resolution bitmaps for small thumbnails.
- Bounded LRU caching, bitmap reuse where supported, prompt reference release, off-screen cleanup, cancellation of obsolete requests, and lifecycle-aware ownership.
- **Selective `RGB_565`:** Use `RGB_565` selectively for opaque, noncritical images where 16-bit color precision is acceptable. **Never** force `RGB_565` on transparent logos, UI overlays, color-critical artwork, or HDR content.
- Never create a second image cache; never allocate bitmaps for skeleton placeholders; never retain entire off-screen component trees; avoid per-frame object allocations in scroll callbacks.

---

## 4. Video Rendering & Playback-Aware Background Suspension

### 4.1 Video Surface Efficiency
- Prefer **`SurfaceView`** (or platform-equivalent hardware overlay surface) for video presentation when compatible with the existing player architecture.
- Preserve overlays, controls, transforms, scaling, touch behavior, and transition composition. Never force a surface swap that breaks existing functionality or alters backend playback logic.

### 4.2 Playback-Aware Background Suspension
While video playback is actively running:
- **Pause** non-player off-screen image prefetching where nonessential.
- **Suspend** off-screen decorative animations.
- **Reduce** unnecessary background image decoding to eliminate CPU and memory-bandwidth contention.
- **Strictly preserve** video buffering, decoding, audio, subtitles, active player UI, and essential app functionality.
- Resume suspended work cleanly once playback stops or the relevant browsing screen becomes active again.

---

## 5. Native Execution Allow-List

Always use existing platform APIs and dependencies first. Do **not** install every package below; justify any new dependency with a measured bottleneck.
- **Native Android / Jetpack Compose:** `Choreographer`, `FrameMetrics`, `WindowInsets`, `HandlerThread` / managed executors, `BitmapFactory` / `ImageDecoder`, `SurfaceView`, Compose frame clocks & `graphicsLayer`.
- **React Native:** Existing compatible Reanimated UI worklets, existing Gesture Handler infrastructure, existing native navigation/screens integrations.
- **Flutter:** `SchedulerBinding`, `Ticker`, Gesture Arena, `dart:ui`, Isolates for appropriate CPU work.
- **Web / Hybrid:** `requestAnimationFrame`, compositor-friendly `transform` / `opacity`, Web Workers for non-UI computation, `OffscreenCanvas` only when supported and measurably beneficial.
