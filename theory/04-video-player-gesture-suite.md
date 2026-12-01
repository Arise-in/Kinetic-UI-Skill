# Complete Video Player Gesture Suite & Floating HUD
> **Summary:** Full specification for video player gestures: edge protection, power-law vertical-gear scrubber, stackable ±10s double-tap, perceptual brightness/volume, 2.0x long-press, phase-plane swipe-down dismissal, lock, and 3.5s auto-hide HUD.
> **Load when:** Modifying or building video player interactions, scrubbers, double-tap seek, playback speed hold, player dismissal, lock mode, or floating player HUD pills.

## Scope Boundary
Modify **only** the existing Video Player UI and interaction layer. Preserve playback architecture, routes, backend logic, controls, and existing player interfaces. The existing playback API remains the sole seek/speed authority.

---

## 1. System Edge Protection
- Respect real OS gesture insets (`WindowInsets` / safe area insets) first.
- Use approximately **28 dp** as a configurable fallback edge dead-zone **only** when reliable OS inset information is unavailable.
- Never intercept or interfere with system back or OS edge navigation gestures.

---

## 2. Horizontal Seeking
- Continuous drag tracking with correct sign/direction and stable accumulated time delta.
- Strict boundary clamping $[0,\; T_{duration}]$.
- Live current-timestamp and target-timestamp feedback in the floating HUD.
- Zero duplicate seeks caused by input noise; commit/throttle cleanly through the existing playback API as the sole seek authority.

---

## 3. Power-Law & Vertical-Gear Precision Scrubber

### 3.1 Scrub Equation
For horizontal drag distance $\Delta x$ across player width $W$:
$$q = \operatorname{clamp}\left(\frac{|\Delta x|}{W},\; 0,\; 1\right)$$
$$\Delta t = \operatorname{sign}(\Delta x)\, T_{span}\, q^{\gamma}\, G_n$$

**Starting parameters:**
- Non-linearity exponent: $\gamma = 1.2$
- Discrete precision gears: $G_n \in \{0.25,\; 0.5,\; 1,\; 2,\; 4\}$

### 3.2 Vertical Gear Direction & Hysteresis
- **Drag downward:** progressively finer precision (decrease $G_n$, e.g., $1 \to 0.5 \to 0.25$).
- **Drag upward:** progressively coarser precision (increase $G_n$, e.g., $1 \to 2 \to 4$).
- Use **vertical hysteresis** ($T_{high} > T_{low}$) between gear bands to prevent gear chatter.

### 3.3 Anti-Teleport Re-Anchoring Protocol (Mandatory)
Whenever the active gear $G_n$ changes mid-scrub:
1. Preserve the current computed target timestamp $t_{target}$.
2. Capture the current horizontal pointer position $x_{anchor} = x_{current}$.
3. Re-anchor the horizontal reference point so subsequent $\Delta x$ is measured from $x_{anchor}$.
4. Continue accumulating from the unchanged $t_{target}$.

**Hard Invariant:** A gear transition must **never** cause timeline teleportation.

### 3.4 Ownership Guard
- Activate vertical precision gears **only after** `HORIZONTAL_SEEK` ownership has been established.
- Never confuse a vertical-first brightness or volume drag with a scrub gear gesture.

---

## 4. Stackable Double-Tap Skipping
- Support independent **left** (rewind) and **right** (forward) double-tap zones.
- Each completed double-tap sequence adds:
  $$\Delta t = \pm 10\text{ seconds}$$
- **Stackable accumulation:** Repeated taps stack cleanly onto **one pending seek target** (e.g., $+10\text{ s} \to +20\text{ s} \to +30\text{ s}$) instead of firing uncontrolled independent overlapping seeks.
- Accurately disambiguate single tap (toggle controls) from double tap, and prevent noisy repeated activation.

---

## 5. Brightness & Volume Vertical Gestures
- **Left-side vertical gesture:** brightness.
- **Right-side vertical gesture:** volume.
- Use the **perceptual logarithmic curve** $B(u) = (100^u - 1)/99$ and exact touch-down inverse initialization $u_0$ from `03-hysteresis-predictive-touch.md`.
- Display contextual floating HUD feedback while maintaining unambiguous gesture ownership.

---

## 6. Long-Press Playback Speed ($2.0\times$)
Where supported by existing player interfaces, temporarily apply **$2.0\times$** playback speed on long press:
- Save the user's exact original playback speed (e.g., $1.0\times$ or $1.25\times$) before boosting.
- Display a clean `2.0x` floating feedback pill.
- Restore the exact original speed on pointer release.
- **Mandatory safety restoration:** Also restore original speed on pointer cancellation, OS interruption, rotation, backgrounding, or lifecycle destruction. Never leave temporary $2.0\times$ speed stuck active.

---

## 7. Phase-Plane Swipe-Down Dismissal
Implement **only** if an existing compatible dismissal action exists in the app. Never alter navigation routes.

### 7.1 Phase-Plane Metric
For downward displacement $\Delta y$ over container height $H$ and downward velocity $v_y$ relative to reference velocity $v_{ref}$:
$$p = \operatorname{clamp}\left(\frac{\Delta y}{H},\; 0,\; 1\right)$$
$$q = \max\left(0,\; \frac{v_y}{v_{ref}}\right)$$
$$\Phi = \operatorname{clamp}\left(p + \kappa q,\; 0,\; 1\right)$$

### 7.2 Hysteresis Thresholds & Commit Law
- $T_{high} = 0.45$ — enter `dismissal-candidate` state.
- Dead band $[0.30,\; 0.45]$ — retain current candidate state.
- $T_{low} = 0.30$ — cancel `dismissal-candidate` state.
- **Commit only on pointer release** while the candidate state remains valid.
- Calibrate $\kappa$ and $v_{ref}$ against actual device geometry and touch behavior.
- If dismissal is not committed on release, return smoothly using the analytical spring (`01-precision-motion-engine.md`). Small noisy movements must never dismiss the player.

---

## 8. Player Lock & Floating HUD Pills

### 8.1 Supported States
Support reliable control locking/unlocking (`PLAYER_LOCKED`) and contextual floating HUD pills for:
- Seeking (current/target timestamp & delta)
- Brightness
- Volume
- Playback speed (`2.0x`)
- Scrub precision gear ($G_n$)
- Lock state

### 8.2 Visual & Rendering Requirements
- Preserve existing visual styling.
- Lightweight compositing only (translation/opacity); **no permanent layout displacement**, **no unnecessary blur**, **no accidental gesture interception**, and **no unnecessary component reconstruction**.
- **Auto-hide timeout:** Hide inactive HUD/control feedback after **$3.5\text{ seconds}$**.
- Reset the 3.5 s timer on every valid user interaction.
- Never hide feedback during an active gesture.
- Cancel all HUD timers immediately on screen destruction or backgrounding.

---

## 9. Multitouch Safety
- Implement pinch-to-zoom/fill **only** if the existing player architecture supports it reliably.
- Otherwise, safely ignore unsupported multi-pointer/pinch interactions without breaking playback or corrupting active single-pointer gesture states.
