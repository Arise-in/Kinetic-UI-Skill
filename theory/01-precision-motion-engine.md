# Precision Motion Engine (Analytical Springs, 3rd-Order Prefilter & Velocity Handoff)
> **Summary:** Continuous-time analytical 2nd-order damped spring equations, 3rd-order jerk-smoothing target prefilter, absolute-time evaluation rules, and immediate destination readiness with velocity handoff.
> **Load when:** Implementing, tuning, or reviewing any spring animation, card/sheet/modal transition, navigation transition, retargeting, or interaction unlock logic.

## 1. Fundamental Physics Rules

- **Continuous-Time Analytical Physics Only:** All spring and fling models must use closed-form continuous-time analytical solutions evaluated against monotonic timestamps.
- **Prohibited Approximations:** Do not use frame-dependent Euler integration (`x += v * dt`) or arbitrary-duration cubic-bezier/easing curves for specified spring and fling interactions.
- **Units:** All time values $t$ are in **seconds**. Use consistent logical position (e.g., logical px / dp / pt) and velocity (logical px/s) units throughout.
- **Frame-Rate Independence:** Evaluating the same transition at the same elapsed wall-clock time $t$ must yield identical position and velocity on 60 Hz, 90 Hz, and 120 Hz displays.

---

## 2. Second-Order Damped Spring

Governing differential equation:
$$x'' + 2\zeta\omega_n x' + \omega_n^2 (x - x_t) = 0$$

Where:
$$\omega_n = \frac{2\pi}{T}, \qquad y_0 = x_0 - x_t$$

- $x_0$ = initial position, $v_0$ = initial velocity, $x_t$ = target position.
- $T$ is the **undamped natural period** (seconds), NOT automatically the perceptual settling time.
- $\zeta$ is the damping ratio.

### 2.1 Critical Damping ($\zeta = 1$)
$$y(t) = e^{-\omega_n t}\left[y_0 + (v_0 + \omega_n y_0)t\right]$$
$$x(t) = x_t + y(t)$$
$$v(t) = y'(t) = e^{-\omega_n t}\left[v_0 - \omega_n (v_0 + \omega_n y_0)t\right]$$

### 2.2 Underdamping ($0 < \zeta < 1$)
$$\alpha = \zeta\omega_n, \qquad \omega_d = \omega_n\sqrt{1 - \zeta^2}$$
$$y(t) = e^{-\alpha t}\left[y_0\cos(\omega_d t) + \frac{v_0 + \alpha y_0}{\omega_d}\sin(\omega_d t)\right]$$
$$x(t) = x_t + y(t)$$

- **Recommended initial damping range:**
  $$0.85 \leq \zeta \leq 0.92$$
- **Use cases:** Cards, sheets, focus movement, and restrained organic transitions.

### 2.3 Overdamping ($\zeta > 1$)
$$r_1 = -\omega_n\left(\zeta - \sqrt{\zeta^2 - 1}\right), \qquad r_2 = -\omega_n\left(\zeta + \sqrt{\zeta^2 - 1}\right)$$
$$a_1 = \frac{v_0 - r_2 y_0}{r_1 - r_2}, \qquad a_2 = y_0 - a_1$$
$$y(t) = a_1 e^{r_1 t} + a_2 e^{r_2 t}$$
$$x(t) = x_t + y(t), \qquad v(t) = a_1 r_1 e^{r_1 t} + a_2 r_2 e^{r_2 t}$$

- **Important:** Avoid direct large-argument hyperbolic (`cosh`/`sinh`) calculations, which overflow or lose precision for large $t$. Use strictly decaying exponentials $e^{r_1 t}$ and $e^{r_2 t}$ (both $r_1 < 0$ and $r_2 < 0$).
- **Use cases:** High-velocity boundary recovery and strictly non-overshooting returns.

### 2.4 Numerical Safeguards (Mandatory)
- Preserve exact initial conditions: $x(0) = x_0$ and $v(0) = v_0$.
- **Near-critical damping:** When $|\zeta - 1| < \epsilon$ (e.g., $10^{-4}$), switch cleanly to the critical-damping branch to avoid catastrophic cancellation in $\sqrt{|1 - \zeta^2|}$ and $r_1 - r_2$.
- Handle zero displacement ($y_0 = 0, v_0 = 0$) and small denominators safely without `NaN`/`Infinity`.
- Preserve current analytical velocity when retargeting mid-flight.
- Clamp exponents and guard against floating-point overflow/underflow.
- Stop scheduling frames immediately once both position error and velocity are within settling tolerances.
- Always evaluate using **absolute elapsed time** $t = t_{now} - t_{start}$ from a monotonic clock rather than accumulated frame counts.

---

## 3. Third-Order Jerk-Smoothing Target Prefilter

### 3.1 Why It Exists
A pure second-order spring starting from rest ($v_0 = 0$) experiences an instantaneous acceleration step $a(0) = \omega_n^2 (x_t - x_0) \neq 0$, which creates a subtle visual "snap" or harsh mechanical impulse. Coupling the spring to a fast first-order exponential target prefilter creates a **third-order total system** with $a(0) = 0$ (continuous acceleration, bounded initial jerk) without the sluggish lag of three cascaded first-order filters.

### 3.2 Exact Closed-Form Solution
Initial prefilter time constant and rate:
$$\tau_f = 0.015\text{ seconds}$$
$$\alpha_f = \max\left(\frac{1}{\tau_f},\; 2.5\omega_n\right)$$

Filtered target trajectory:
$$u(t) = x_0 + (x_t - x_0)\left(1 - e^{-\alpha_f t}\right)$$

Displacement and characteristic denominator:
$$dx_0 = x_t - x_0$$
$$D_f = \alpha_f^2 - 2\zeta\omega_n\alpha_f + \omega_n^2$$
$$A = -\frac{\omega_n^2 dx_0}{D_f}$$

Shifted homogeneous initial conditions:
$$y_{h0} = -dx_0 - A$$
$$v_{h0} = v_0 + \alpha_f A$$

Evaluate the standard homogeneous second-order spring position $y_h(t)$ and velocity $y_h'(t)$ from Section 2 using $(y_{h0}, v_{h0})$. The exact final analytical solution is:
$$x(t) = x_t + y_h(t) + A e^{-\alpha_f t}$$
$$v(t) = y_h'(t) - \alpha_f A e^{-\alpha_f t}$$

Guaranteed boundary properties:
- $x(0) = x_0$
- $v(0) = v_0$
- For a transition starting from rest ($v_0 = 0$): **$a(0) = 0$** (smooth initial acceleration ramp, zero instantaneous step).

### 3.3 Activation Rules
- **Apply** the prefilter to programmatic target transitions starting with low velocity:
  $$|v_0| < 50\text{ logical px/s}$$
- **Bypass** the prefilter (set $A = 0$ and use the pure second-order spring) when:
  $$|v_0| \geq 50\text{ logical px/s}$$
  This preserves immediate, lossless velocity handoff from flicks and drags.
- **Never apply** the prefilter to raw direct finger tracking while a pointer is down.
- Use the **pure overdamped** solution for high-velocity boundary recovery.

### 3.4 Numerical Safeguards & Absolute-Time Law
- Verify that $D_f$ is safely separated from zero (guaranteed when $\alpha_f \geq 2.5\omega_n$ and $\zeta$ is in range, but still guard against degenerate inputs—never divide by an effectively zero denominator).
- Handle invalid or degenerate parameters without producing unstable or `NaN` output.
- **Absolute-Time Evaluation Law:** For a fixed target, evaluate the entire analytical expression from the original transition start timestamp $t_{start}$.
  - Do **not** approximate it by integrating one-pole state updates frame by frame.
  - Do **not** re-anchor the spring on every rendered frame.
- **Retargeting Law:** When a genuinely new target arrives, capture the current analytical position $x(t_{now})$ and velocity $v(t_{now})$ once, initialize the new transition from that exact state, and reset $t_{start} = t_{now}$. This preserves $C^1$ position and velocity continuity without multi-frame filter accumulation.

---

## 4. Immediate Destination Readiness & Velocity Handoff

Decouple interactive readiness from the long asymptotic tail of a spring transition so apps feel instantaneous without ever accepting mistapped clicks on moving targets.

### 4.1 Lightweight Shell First
- Prepare and present the destination's lightweight shell in the **first available frame**.
- Defer only nonessential expensive visual work.
- Preserve existing screen structure, navigation routes, and API/data-fetching behavior.
- Never expose uninitialized or incorrectly positioned hit targets.

### 4.2 Directed Spatial Progress
$$p = \operatorname{clamp}\left(\frac{x - x_0}{x_t - x_0},\; 0,\; 1\right)$$

- Use a safe completed-transition fallback ($p = 1$) when $|x_t - x_0|$ is effectively zero.
- **Signed progress is intentional:** movement *away* from the destination must never count as completed forward progress.

### 4.3 Interaction Unlock Conditions (ALL Must Hold)
Unlock destination interaction **only** when every condition below is satisfied simultaneously:
1. **Spatial progress:** At least 85% of intended spatial displacement is completed:
   $$p \geq 0.85$$
2. **Layout ready:** The destination layout has been initialized.
3. **Hit targets stable:** Actual hit targets have been laid out and rendered at valid coordinates.
4. **Low residual velocity:** Transition velocity is sufficiently low (initial threshold):
   $$|v| \leq 80\text{ logical px/s}$$
5. **Two-frame stability confirmation:** The velocity condition must hold for **two consecutive presented frames** before unlocking (unless the existing framework provides an equivalent verified stable-hit-testing guarantee).

### 4.4 Pointer Isolation & Interruption Handoff
- **Ignore pre-unlock pointers:** Ignore any pointer sequence that began *before* interaction unlock. Never replay queued taps against the newly unlocked destination.
- **Lossless interruption:** If a transition is interrupted, preserve its exact current position and analytical velocity:
  $$v_{new}(0) = v_{current}$$
- Reversals and redirects must never restart from rest unless the actual physical interaction requires it.
