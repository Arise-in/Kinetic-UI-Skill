# Materials Physics: Frosted Glass (Glassmorphism) vs. Apple Liquid Glass
> **Summary:** Optical, mathematical, and architectural distinction between classic frosted glass and Apple's Liquid Glass (refraction, Fresnel/specular highlights, adaptive legibility), with hard Don'ts (no 1px flat borders, no glass-on-glass, no content-layer glass) and GPU/accessibility fallbacks.
> **Load when:** Designing, implementing, or reviewing translucent bars, floating controls, frosted glass/glassmorphism, Apple Liquid Glass, backdrop blur, or elevated overlays.

## 1. Evidence & Honesty Contract

- **Platform guidance:** Apple's Liquid Glass rules come from Apple Developer Documentation ([Liquid Glass](https://developer.apple.com/documentation/technologyoverviews/liquid-glass), [Icon Composer](https://developer.apple.com/icon-composer/), [App icons HIG](https://developer.apple.com/design/human-interface-guidelines/app-icons)) and `references/craft/liquid-glass.md` / `references/craft/materials.md`.
- **Optical physics:** Snell's law, Fresnel reflectance, and Gaussian convolution describe real light transport.
- **Cross-platform honesty:** Never claim a flat CSS `backdrop-filter: blur()` is "Apple Liquid Glass." On native Apple platforms, use system APIs (`UIGlassEffect` / SwiftUI glass modifiers). On Web, Flutter, and React Native, either implement genuine edge-refraction shaders where frame budgets allow, or degrade cleanly to restrained translucent/solid surfaces.

---

## 2. Frosted Glass (Glassmorphism) vs. Apple Liquid Glass

Most AI-generated UI confuses these two completely different optical phenomena. They differ in **physics, math, lighting, and GPU cost**:

| Dimension | Classic Frosted Glass (Glassmorphism) | Apple Liquid Glass |
| --- | --- | --- |
| **Optical mechanism** | **Isotropic scattering** (uniform Gaussian blur + semi-opaque tint). Light is diffused evenly; background shapes are softened, never bent. | **Refraction + dynamic specular + adaptive translucency.** Light bends through curved edges (lensing), picking up and transmitting color and shape from behind ([Icon Composer](https://developer.apple.com/icon-composer/)). |
| **Underlying math** | 2D Gaussian convolution: $I_{out}(x,y) = (G_\sigma * I_{bg})(x,y)$, composited with flat tint $\alpha C_{tint} + (1-\alpha)I_{out}$. | Edge-normal Snell refraction + directional Fresnel specular rim + adaptive luminance-aware compositing + fluid shape morphing. |
| **Edge treatment** | Often ruined by a flat `1px solid` border. Correct frosted glass separates via luminance contrast or a subtle directional top-edge sheen, **never** a uniform flat wireframe stroke. | Dynamic **specular highlights** (Inside, Outside, or Automatic) that shift with geometry, motion, and light angle—never static baked strokes ([Creating your app icon using Icon Composer](https://developer.apple.com/documentation/xcode/creating-your-app-icon-using-icon-composer)). |
| **Color & contrast** | Static tint color; easily fails WCAG contrast when bright/busy content scrolls underneath. | **Adaptive color infusion & legibility:** underlying content infuses the material while the system dynamically shifts foreground/surface contrast across light and dark backgrounds. |
| **Motion behavior** | Static rectangular slab. | Fluid, cohesive material where controls merge, separate, and flex smoothly during interaction. |
| **Allowed layer** | Floating navigation/bars/sheets sparingly; never on dense scrolling cards. | **Strictly the floating functional / navigation layer** (tab bars, toolbars, floating pills, controls)—never on primary content layers. |

---

## 3. Optical & Mathematical Foundations

### 3.1 Frosted Glass Convolution (Why Blur Alone Looks Flat)
A standard frosted backdrop applies a separable 2D Gaussian kernel of standard deviation $\sigma$:
$$G_\sigma(x, y) = \frac{1}{2\pi\sigma^2}\exp\left(-\frac{x^2 + y^2}{2\sigma^2}\right)$$
followed by alpha-over compositing:
$$C_{frosted} = \alpha_{tint} C_{tint} + (1 - \alpha_{tint})(G_\sigma * I_{bg})$$

- **Visual flaw when misused:** Because $G_\sigma$ is spatially uniform, every pixel inside the box receives the same blur. There is zero optical curvature or lens compression near the perimeter, so slapping a flat `1px solid rgba(255,255,255,0.2)` border around it reads as a flat CSS card with a blurry background, not glass.

### 3.2 Liquid Glass Edge Refraction (Snell's Law Lensing)
Real optical glass bends rays at curved edges according to **Snell's Law**:
$$n_1 \sin\theta_i = n_2 \sin\theta_t$$
where $n_1 \approx 1.0$ (air) and $n_2 \approx 1.45\text{–}1.52$ (optical glass).

In a 2D UI glass shader (rounded capsule/pill with signed distance field $d(x,y)$ and inward edge normal $\hat{n}$):
1. Define a smooth bevel height profile $h(d)$ near the perimeter ($0 \leq d \leq w_{bevel}$), flat in the interior ($d > w_{bevel}$).
2. Compute the surface slope gradient $\nabla h$, which bends background UV sampling coordinates inward/outward near the rim:
   $$\mathbf{u}_{refracted} = \mathbf{u} - k_{refract}\,\nabla h(\mathbf{u})$$
3. Optional subtle chromatic dispersion offsets R/G/B channels slightly along $\nabla h$ only at the rim (keep strictly restrained—never rainbow artifacts).

### 3.3 Dynamic Specular Rim (Schlick's Fresnel Approximation)
Instead of a flat `1px` border, real glass reflects light grazing its curved edge according to **Schlick's Fresnel approximation**:
$$F(\theta) = F_0 + (1 - F_0)(1 - \cos\theta)^5, \qquad F_0 = \left(\frac{n_1 - n_2}{n_1 + n_2}\right)^2 \approx 0.04$$
- At grazing angles along the curved bevel ($\cos\theta \to 0$), reflectance spikes smoothly into a crisp directional rim highlight oriented toward the light vector $\hat{L}$ (typically top-leading).
- On the opposite edge, reflectance drops naturally—eliminating the artificial "uniform 1px outline" look.

---

## 4. Non-Negotiable Material Rules & Hard DON'Ts

1. **NO 1px Flat Hairline Borders on Glass:** Never wrap a frosted glass or Liquid Glass element in a uniform `1px solid rgba(...)` border. If edge separation is needed on non-shader platforms (Web/RN/Flutter), use a **directional top/leading inner specular gradient** (`inset 0 1px 0 rgba(255,255,255,0.18)` in dark mode) or subtle ambient shadow/luminance contrast—never a uniform 4-sided wireframe stroke.
2. **NO Liquid Glass on Content Layers:** Never apply Liquid Glass or heavy backdrop blur to content cards, poster grids, list rows, article bodies, or tables. Glass belongs **exclusively** on the floating functional layer (tab bars, toolbars, floating player HUD pills, popovers, controls).
3. **NO Glass-on-Glass Stacking:** Never stack a translucent/blurred element on top of another translucent/blurred element. It destroys text contrast, causes muddy luminance buildup, and multiplies GPU offscreen render passes.
4. **NO Over-Tinting:** Do not saturate glass with heavy opaque brand colors until it stops letting underlying content breathe. Keep controls lightly tinted/monochrome over colorful media so content remains the hero ([Liquid Glass](https://developer.apple.com/documentation/technologyoverviews/liquid-glass)).
5. **NO Baked Static Effects Over System Liquid Glass:** On Apple platforms (iOS/iPadOS/macOS), do not bake static drop shadows, bevels, glows, or fake highlights onto layers that receive dynamic system Liquid Glass—they conflict with the live system lighting ([App icons HIG](https://developer.apple.com/design/human-interface-guidelines/app-icons)).
6. **Legibility Always Overrides Material:** Text and icons on top of glass must maintain WCAG contrast ($\geq 4.5:1$ body, $\geq 3:1$ large/icons) even over worst-case bright/high-contrast scrolling media (use adaptive scrims or dynamic foreground polarity when needed).

---

## 5. Performance, Low-Memory & Accessibility Coupling

Link directly to `theory/06-gpu-thermal-and-low-memory.md`:
- **High-Velocity Scroll Hysteresis:** When scroll velocity exceeds **$450\text{ logical px/s}$**, freeze or downgrade optional large backdrop blurs/shaders to a lightweight translucent tint; restore only after velocity stays below **$40\text{ logical px/s}$ for $\geq 80\text{ ms}$**.
- **1 GB RAM / Thermal Pressure:** Avoid full-screen or stacked `BackdropFilter` / `backdrop-filter` passes; every live blur allocates offscreen render targets and consumes memory bandwidth. Under OS thermal pressure, degrade cleanly to a solid/high-opacity semantic surface.
- **Reduce Transparency Accessibility:** Always honor `prefers-reduced-transparency` / OS Reduce Transparency by replacing blur/glass with a high-contrast opaque semantic surface while keeping exact geometry and hit targets.
- **Video Player HUD:** Never put expensive live backdrop blur behind rapid-update player HUD pills (`theory/04-video-player-gesture-suite.md`)—use lightweight compositor-friendly translucent scrims with zero layout shift.
