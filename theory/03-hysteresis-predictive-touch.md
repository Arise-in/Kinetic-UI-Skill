# Hysteresis State Machine, Predictive Touch & Perceptual Controls
> **Summary:** Dual-threshold hysteresis state machines, timestamp-aware WLS velocity estimation, visual-only touch prediction (<=8 ms), and perceptual logarithmic brightness/volume mapping.
> **Load when:** Building or debugging touch tracking, gesture disambiguation, velocity trackers, predictive rendering, or brightness/volume sliders and gestures.

## 1. Dual-Threshold Hysteresis Law

Every threshold-sensitive gesture or rendering-mode transition **must** use separated entry and exit thresholds:
$$T_{high} > T_{low}$$

- **Enter** the state at $T_{high}$.
- **Remain active** inside the dead band $[T_{low},\; T_{high}]$.
- **Exit** only when dropping below $T_{low}$.

This guarantees **zero boundary chatter** under real-world $\pm 2\text{ px}$ to $\pm 4\text{ px}$ touch noise and irregular sampling intervals.

---

## 2. Explicit Gesture State Machine

Implement an explicit finite state machine with unambiguous ownership rather than ad-hoc boolean flags:

- `IDLE`
- `TOUCH_PENDING`
- `TAP_PENDING`
- `HORIZONTAL_SEEK`
- `VERTICAL_BRIGHTNESS`
- `VERTICAL_VOLUME`
- `DOUBLE_TAP_SEEK`
- `LONG_PRESS`
- `PINCH`
- `PLAYER_LOCKED`
- `CANCELLED`

### Ownership & Disambiguation Rules
- Respect **platform touch slop** before committing to a drag.
- Require clear **direction dominance** (horizontal vs. vertical) before locking into a directional state.
- **Stable ownership:** Once a gesture acquires ownership (e.g., `HORIZONTAL_SEEK`), minor directional noise must never switch its type (e.g., never accidentally flipping into `VERTICAL_VOLUME`).
- **Explicit cancellation:** Handle `ACTION_CANCEL`, OS gesture takeovers, backgrounding, and rotation by cleanly transitioning to `CANCELLED` and reverting any temporary state (such as 2.0x speed).

---

## 3. Timestamp-Aware Input Sampling & WLS Velocity

### 3.1 Bounded Sample Buffer
Maintain a small, fixed-size ring buffer storing per-sample tuples:
- Monotonic **timestamp** (seconds or nanoseconds converted to seconds).
- Logical **X / Y coordinates**.
- **Pointer ID**.
- **Pointer state** (down, move, up, cancel).

### 3.2 Weighted Least Squares (WLS) Velocity Estimation
- Estimate $(v_x, v_y)$ using **timestamp-aware weighted least squares** over recent valid samples (weighting newer samples higher so sudden direction reversals respond rapidly while jitter averages out).
- **Mandatory Sample Rejection:**
  - Reject invalid or non-monotonic timestamps ($\Delta t \leq 0$).
  - Reject duplicate samples.
  - Reject pointer ID discontinuities (switching fingers mid-drag).
  - Reject implausible coordinate jumps / digitizer spikes.

---

## 4. Visual-Only Touch Prediction

For **visual rendering only**, project the pointer forward by a bounded horizon $h$:
$$x_{predicted} = x + v_x h, \qquad y_{predicted} = y + v_y h$$

- **Initial prediction horizon:**
  $$h \leq 8\text{ ms}\quad (0.008\text{ s})$$
- **Confidence & Boundary Gating:** Disable or smoothly attenuate $h \to 0$ near gesture/screen boundaries and whenever sample count is low or velocity-fit residual error is high (low confidence).
- **CRITICAL SAFETY INVARIANT:**
  - Predicted coordinates must **NEVER** execute navigation, seeking, playback changes, dismissal, or any irreversible action.
  - **Only confirmed real touch samples** can activate, commit, or transition gesture states.

---

## 5. Perceptual Brightness & Volume Mapping

Human perception of luminance and loudness is approximately logarithmic (Weber-Fechner). Linear mapping feels overly sensitive at the low end and sluggish at the high end.

### 5.1 Forward Perceptual Curve
For normalized gesture progress $u \in [0, 1]$:
$$B(u) = \frac{100^u - 1}{99}$$

### 5.2 Exact Inverse Initialization (On Touch-Down)
Read the actual current brightness or volume value $B_{current} \in [0, 1]$ at touch-down and invert the curve to initialize the gesture accumulator with zero jump:
$$u_0 = \frac{\ln(1 + 99\,B_{current})}{\ln(100)}$$

### 5.3 Implementation Requirements
- Maintain a continuous **floating-point accumulator** for $u$ throughout the drag.
- Avoid repeated coarse integer volume updates and unnecessary OS/platform IPC calls (dispatch only when the quantized output actually changes).
- Respect OS permissions and existing application interfaces.
- **Window vs. Global Brightness Law:** Never mutate global device display brightness if the application currently controls only window-level brightness.
