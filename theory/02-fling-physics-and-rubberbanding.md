# Exponential Fling Physics & Hyperbolic Rubber-Banding
> **Summary:** Continuous-time exponential fling decay, exact integrated displacement, continuous landing projection for snap/pagination, stopping time, and hyperbolic rubber-band overscroll resistance.
> **Load when:** Implementing or tuning scrolling deceleration, fling-to-snap pagination, carousel landing targets, or edge overscroll / rubber-band physics.

## 1. Continuous-Time Exponential Fling Physics

Use an exact continuous-time exponential velocity decay model rather than discrete per-frame multiplication or ad-hoc easing curves.

### 1.1 Velocity Decay & Decay Rate
$$v(t) = v_0 e^{-\lambda t}$$

Given a per-millisecond decay factor $d \in (0, 1)$:
$$\lambda = -1000 \ln(d)$$

**Starting calibration parameters** (calibrate against platform feel, not universal constants):
- **Normal scrolling:** $d = 0.998 \implies \lambda \approx 2.002\text{ s}^{-1}$
- **Fast scrolling:** $d = 0.990 \implies \lambda \approx 10.050\text{ s}^{-1}$

### 1.2 Exact Integrated Displacement & Velocity Update
Over any elapsed interval $\Delta t$ (in seconds):
$$\Delta x = \frac{v_0}{\lambda}\left(1 - e^{-\lambda \Delta t}\right)$$
$$v_{next} = v_0 e^{-\lambda \Delta t}$$

- For absolute-time evaluation from fling release timestamp $t_{release}$ with $t = t_{now} - t_{release}$:
  $$x(t) = x_0 + \frac{v_0}{\lambda}\left(1 - e^{-\lambda t}\right), \qquad v(t) = v_0 e^{-\lambda t}$$

### 1.3 Continuous Landing Projection (Snap & Pagination)
Compute the exact asymptotic resting position **immediately upon pointer release**:
$$x_{projected} = x_0 + \frac{v_0}{\lambda}$$

- Feed $x_{projected}$ directly into existing snap, carousel, or pagination target selection so the target is known on frame 0 after release.
- **Consistency Law:** Never mix discrete geometric-series projections ($\sum d^k$) with continuous-time exponential integration. Mixing them causes systematic landing-position mismatch and visible snap corrections at the end of a fling.

### 1.4 Exact Stopping Time
Given a minimum perceptible velocity threshold $v_{min} > 0$:
$$t_{stop} = \begin{cases} 0, & |v_0| \leq v_{min} \\ \dfrac{\ln(|v_0| / v_{min})}{\lambda}, & |v_0| > v_{min} \end{cases}$$

- Stop scheduling frames immediately at $t \geq t_{stop}$ (or when $|v(t)| \leq v_{min}$) to eliminate idle wakeups and battery drain.

---

## 2. Hyperbolic Rubber-Banding (Bounded Overscroll)

When a drag or fling exceeds a scroll boundary by raw overscroll distance $x$, map it through a smooth hyperbolic tangent resistance curve:

$$f(x) = D_{max} \tanh\left(\frac{0.55\,x}{D_{max}}\right)$$

Where:
- $x$ = raw overscroll displacement past the boundary (in logical units).
- $D_{max}$ = maximum asymptotic visual displacement allowed for the axis/container.

### 2.1 Required Physical Properties
1. **Smooth resistance buildup:** Derivative $f'(x) = 0.55\,\operatorname{sech}^2(0.55x / D_{max})$ decreases smoothly and monotonically as $|x|$ grows.
2. **Exact initial slope of 0.55:** Near the boundary ($x \to 0$), $f'(0) = 0.55$, giving immediate tactile resistance without a hard stop.
3. **Strictly bounded overscroll:** $|f(x)| < D_{max}$ for all finite $x$; content can never be pulled off-screen or into broken layout territory.
4. **Zero abrupt clipping:** No piecewise-linear kinks or hard clamps that cause visual jumps.
5. **Correct density & axis scaling:** Compute $x$ and $D_{max}$ in logical display-independent units appropriate to the active scroll axis (horizontal vs. vertical).
6. **Smooth physical return:** On release from overscroll, return to the valid boundary using the analytical spring (`01-precision-motion-engine.md`, overdamped branch for high-velocity boundary recovery) while preserving release velocity.
