# Spatial Design, Spacing Scales, Corner Geometry & Responsive Layout
> **Summary:** Evidence-labeled theory for safe areas, page insets, 4pt/8pt scales, concentric corner radii, platform touch targets (Apple pt, Android dp, WCAG 2.2 AA/AAA px), grids, aspect ratios, and responsive CSS tokens.
> **Load when:** Designing or reviewing screen padding, spacing scales, corner radii, hit targets, grids, aspect ratios, or responsive breakpoints across mobile, tablet, desktop, or TV.

# Modern UI/UX Spatial Design Skill

> **Purpose:** A practical, evidence-aware reference for designing and implementing spacing, screen insets, padding, gaps, grids, corner radii, hit areas, aspect ratios, and responsive layouts across phones, tablets, laptops, desktops, and televisions.
>
> **Audience:** UI/UX designers, frontend engineers, product designers, design-system authors, and AI coding agents implementing interfaces.
>
> **Last reviewed:** 1 December 2026  
> **Status:** Platform guidance and standards are distinguished from recommended design heuristics. Recheck linked platform documentation before shipping because platform guidance can change.

---

## 0. How to use this skill

Use this document as a design and implementation standard, not as a collection of values to apply blindly. Start with the content and the available application window, choose a coherent spacing and shape vocabulary, then validate the result with real text, real content, accessibility settings, input devices, and multiple viewport sizes.

### Evidence labels used in this document

- **Platform guidance:** A recommendation or specification published by Apple, Google, Microsoft, or another platform owner. Follow it when designing for that platform unless a documented exception applies.
- **Accessibility standard:** A formal conformance criterion such as WCAG 2.2. Its scope, level, units, and exceptions matter.
- **Design-system convention:** A reusable scale adopted by a design system. It is a consistency tool, not a law of human perception.
- **Design heuristic:** A useful starting point that must be tested against the content and context. It is not an official platform rule.
- **Project token:** A value selected for one product. It should be changed only through deliberate design-system governance.

**Never describe a heuristic as an Apple rule, Google rule, universal law, or scientifically proven ratio.** There is no single numeric formula that guarantees a beautiful or usable interface.

---

# 1. The spatial model: what is being measured?

A UI is not just a set of boxes. It is a spatial system made of content, containers, relationships, alignment, negative space, and interactive regions. Every measurement must answer a specific question: where does content begin, what belongs together, how much room does an element need, or how can a user operate it?

## 1.1 Screen edge, safe area, page inset, and content width

These concepts are related but are not interchangeable.

1. **Physical display edge:** The actual edge of the display panel. It is not necessarily the edge of the usable application window.
2. **Application viewport/window:** The area currently available to the app or browser. On desktop, this can be smaller than the physical display because the window may not be maximized. On tablets, split-screen and floating windows change it.
3. **Safe area:** A platform-provided region that avoids system UI or physical obstructions such as a camera housing, Dynamic Island, status/navigation bars, home indicator, or TV overscan. Safe areas can change with device, orientation, and system state.
4. **Page inset / screen padding:** The deliberate space between the safe content boundary and the application’s main layout. This is a product design decision, not the same thing as the system safe area.
5. **Maximum content width:** A limit that prevents content from becoming excessively wide on large displays. It is commonly combined with centered margins.
6. **Content region:** The remaining usable area after safe areas, page insets, sidebars, and other structural regions are accounted for.

**Design rule:** Apply system safe-area information first. Then apply your product’s page inset. Then constrain and lay out the content. Do not hard-code a notch offset or TV safe area into every page when the platform can provide the correct inset.

**Example:** A 390 CSS-pixel-wide mobile viewport has 20px of page inset on each side and no additional horizontal obstruction. The content width is:

```text
content width = viewport width - left inset - right inset
               = 390 - 20 - 20
               = 350 CSS px
```

If the browser has a safe-area inset, that inset must be accounted for as well; it must not be silently assumed to be zero.

## 1.2 Padding

**Padding is the internal space between a component’s content and its own inner boundary.** It protects content from the component’s edge and affects the component’s internal composition. Padding belongs to the component.

Use padding when text, icons, images, or controls need breathing room inside a card, button, input, dialog, navigation bar, or panel.

**Example:** A card is 320px wide and has 20px of horizontal padding on both sides. Its inner content width is 280px, before borders or other internal constraints:

```text
320 - 20 - 20 = 280px
```

Padding is not a substitute for the space between two sibling cards. That relationship belongs to a layout gap, gutter, or margin.

## 1.3 Gap

**Gap is the space between sibling items in a layout group.** It is usually the clearest way to express a repeated relationship in Flexbox or CSS Grid because the parent owns the separation.

Use gap for card grids, button groups, icon-and-label pairs, form fields, metadata rows, and section contents.

**Example:** Three 140px-wide cards with 16px gaps occupy:

```text
3 × 140 + 2 × 16 = 452px
```

There are two gaps, not three: a gap exists between adjacent items, not automatically around the outside of the group.

## 1.4 Margin

**Margin is external space around an element’s box.** It can separate one element from surrounding content or position it within normal flow. Margin is useful for one-off relationships, but repeated sibling layouts are often easier to reason about with a parent `gap`.

**Example:** A feature banner has `margin-block-end: 40px` to separate it from the next major section.

Do not set a bottom margin on every card and then also set a grid row gap unless the double spacing is intentional.

## 1.5 Gutter

A **gutter** is the space between columns in a grid. A gutter is conceptually a grid-level gap. It helps align cards, text blocks, and modules to a shared column structure.

**Example:** A 12-column desktop grid can use a 24px gutter. A card spanning four columns and a panel spanning eight columns then align to the same underlying grid.

## 1.6 The CSS box model

A CSS element consists of content, padding, border, and margin. With the default `content-box`, declared width applies to the content only; padding and border are added outside it. With `border-box`, declared width includes content, padding, and border, which is usually easier for design-system layout calculations.

Recommended project baseline:

```css
*,
*::before,
*::after {
  box-sizing: border-box;
}
```

Do not confuse `border-box` with `margin`: margins remain outside the border box.

**Example:** A `width: 320px` card with `padding: 20px` has a 320px outer width with `border-box`; its content width is 280px if there is no border. With `content-box`, the outer width becomes 360px before borders and margins.

## 1.7 Quick comparison

| Term | Where it exists | Main purpose | Typical example |
|---|---|---|---|
| Safe area | Between system boundary and usable content region | Avoid system UI / hardware / overscan | Home-indicator inset |
| Page inset | Inside the application layout | Keep main content off window edges | 20px on mobile |
| Padding | Inside a component | Separate content from component edge | 20px card padding |
| Gap | Between siblings in a layout | Express repeated separation | 16px between cards |
| Margin | Outside an element | Separate or position an element | 40px below a banner |
| Gutter | Between grid columns | Maintain grid rhythm | 24px grid gutter |
| Max width | Constrains a content region | Prevent excessive line/card width | 1200px reading layout |

---

# 2. The visual principles behind spacing

Spacing values are only useful when they express a meaningful visual relationship. The principles below are more important than memorizing a table of pixels.

## 2.1 Proximity and grouping

Items placed close together are generally perceived as belonging together. As distance increases, the perceived relationship weakens. This is a core Gestalt grouping principle and is explicitly used in modern design systems such as Fluent and Carbon.

**How to apply it:**

- Keep a title closer to its subtitle than to the next section heading.
- Keep an icon close to the label it explains.
- Keep a form label close to its input.
- Give unrelated sections a larger separation.
- Do not use equal spacing for every relationship; that erases hierarchy.

**Example:** Use 8px between an anime title and its rating, 16px before the synopsis, and 40px before the next independent content section. The exact values are project tokens; the hierarchy is the principle.

## 2.2 Negative space / white space

Negative space is the unoccupied area around and between content. It is not wasted space. It can improve scanning, isolate important information, reduce perceived clutter, and help users understand groups.

Negative space has no universal ideal percentage. The right amount depends on content density, task urgency, screen size, user context, and the visual style of the product. A financial dashboard, a media browser, and a reading app should not necessarily have the same density.

**Example:** A hero action button surrounded by more space can become visually prominent without increasing its colour saturation or size.

## 2.3 Visual hierarchy through spacing

More space around an element can increase its visual prominence. Less space can communicate that an item is part of a dense group. Use this intentionally, not mechanically.

**Example:** A page title may have 8px to its subtitle, while the next section begins 48px later. This makes the title and subtitle read as one group and separates them from the next group.

## 2.4 Alignment and shared edges

Consistent alignment helps users scan and infer relationships. Align the leading edges of headings, body copy, cards, controls, and section content when they belong to the same layout column. Use indentation to communicate hierarchy rather than arbitrary offsets.

Optical alignment may sometimes differ from mathematical alignment because glyph shapes and icons have uneven visual mass. Make such adjustments deliberately and document them when repeated.

**Example:** A 24px circular icon next to text may require a small optical adjustment because the icon's visible shape does not fill its full bounding box. Keep the actual layout grid aligned; correct only the visual imbalance.

## 2.5 Repetition and rhythm

Repeated spacing values create a recognizable rhythm. A consistent scale makes interfaces feel intentional and makes future changes safer. The objective is not to force every space to match; it is to use a limited vocabulary for common relationships.

**Example:** Cards in the same horizontal carousel share the same width, vertical alignment, internal padding, and inter-card gap. A different component family may use a different token.

## 2.6 Common region and separators

Related controls can be grouped by a shared background, surface, outline, or container. Unrelated groups can be separated by space, a divider, or a change in surface. Space should carry as much of the grouping work as practical; borders and dividers should not be added automatically to every element.

**Example:** A settings form can group label, field, and helper text in one region, then separate the next setting with 24px of vertical space rather than drawing a horizontal line after every row.

## 2.7 Density is a product decision

Density means how much information or how many controls occupy a region. There is no single best density for all screens. Dense layouts can be efficient for expert workflows, while spacious layouts can be easier to explore and operate. A good responsive design may change density as space and input method change.

**Example:** A desktop table may show several metadata columns; on mobile, the same information may become a stacked list with only the most important details shown initially.

---

# 3. Spacing scales and token systems

A spacing scale turns one-off numbers into a controlled vocabulary. The common 4-point and 8-point systems are design-system conventions, not scientific laws.

## 3.1 The 4-point base system

A 4-point base uses values that are usually multiples of 4: 4, 8, 12, 16, 20, 24, 28, 32, and so on. It gives designers enough granularity for compact controls and enough predictability for larger layouts.

Microsoft Fluent 2 publishes a global 4px spacing ramp and includes a few off-grid values for specific icon-alignment needs. IBM Carbon also uses small increments and larger values based on a grid-oriented spacing system. These examples support using a scale, not a claim that every product must use identical values.

## 3.2 The 8-point rhythm

An 8-point rhythm uses multiples of 8 for many major layout relationships: 8, 16, 24, 32, 40, 48, 56, 64. It can produce a simple, consistent visual rhythm. A 4px half-step is useful when the 8px step is too coarse, for example for compact icon alignment or dense controls.

**Do not force everything to 8px.** Text metrics, 1px hairlines, icon optical bounds, native controls, and content-specific layouts may require other values.

## 3.3 Recommended starter spacing ramp

Use the following as a practical project scale. It is a recommendation, not a platform mandate.

| Token | Value | Typical use |
|---|---:|---|
| `space-0` | 0px | No separation |
| `space-1` | 4px | Fine adjustment, tight icon/text alignment |
| `space-2` | 8px | Related labels, compact controls |
| `space-3` | 12px | Compact component separation |
| `space-4` | 16px | Standard component gap |
| `space-5` | 20px | Comfortable component padding |
| `space-6` | 24px | Card padding, group separation |
| `space-7` | 28px | Intermediate layout step |
| `space-8` | 32px | Large group separation |
| `space-10` | 40px | Section separation |
| `space-12` | 48px | Major section rhythm |
| `space-16` | 64px | Large layout separation |
| `space-20` | 80px | Spacious hero / editorial layout |
| `space-24` | 96px | Exceptional large-screen separation |

The 2px, 6px, and 10px values may be added as optical or icon-alignment tokens when there is a documented need. They should not become a second uncontrolled spacing system. For a historical cross-check, Material Design’s published metrics/keylines guidance uses an 8dp component grid and a 4dp icon/type alignment grid; modern products should still follow their current component and platform guidance.

## 3.4 Relationship-based starting values

These are starting points for common web/app layouts. Adjust them for density, type size, and platform conventions.

| Relationship | Suggested starting range |
|---|---:|
| Icon to its label | 4–8px |
| Title to subtitle | 4–8px |
| Label to input | 4–8px |
| Input to helper/error text | 4–8px |
| Closely related metadata | 8–12px |
| Related controls | 8–12px |
| Items within a compact card | 12–16px |
| Standard cards in a grid | 16–24px |
| Card internal padding | 16–24px |
| Form field groups | 20–24px |
| Distinct content groups | 24–32px |
| Major page sections | 32–48px |
| Major editorial/hero sections | 48–80px |

Do not treat the ranges as a formula. A card with very dense metadata may need a smaller gap; a large, image-led card may need more space.

## 3.5 The 1:2 or nested-spacing relationship

A useful heuristic is to make the space within a tightly related group smaller than the space between two groups. For instance, 8px inside a group and 16px between groups. This is sometimes described as a 1:2 relationship.

It is not a universal ratio. The point is to create a visible distinction between “belongs together” and “separate group.” Use hierarchy and visual testing to determine whether 1:1.5, 1:2, or another relationship works for a particular composition.

**Example:** An avatar and username may have an 8px gap. The author row and the post body may have a 16px gap. The post and the next post may have a 24px gap.

---

# 4. Screen insets and page-padding theory

Page insets should respond to available width, safe areas, density, and content type. A fixed margin on every device is rarely appropriate.

## 4.1 Practical page-inset starting points

The following values are design heuristics for web/CSS layouts, expressed in CSS pixels. They are not Apple, Android, or Microsoft specifications.

| Available viewport width | Suggested inline page inset |
|---|---:|
| 320–359px | 12–16px |
| 360–479px | 16–20px |
| 480–599px | 20–24px |
| 600–839px | 24–32px |
| 840–1023px | 24–40px |
| 1024–1279px | 32–48px |
| 1280–1535px | 40–56px |
| 1536px and wider | 48–80px, usually with a max-width container |

For native iOS and Android apps, use platform layout guides, window insets, and density-independent units rather than copying CSS pixel values literally.

## 4.2 Centered maximum-width containers

On large displays, keep text and primary content inside a reasonable maximum width. Allow backgrounds, artwork, and selected dashboards to extend wider when that serves the content.

Suggested project starting points:

| Content type | Suggested maximum width |
|---|---:|
| Long-form reading column | 640–760px |
| Standard text/form page | 720–900px |
| General application content | 1200–1440px |
| Wide media/catalog layout | 1440–1680px, when useful |
| Data-dense dashboard | Content-dependent; test at actual working widths |

These are not universal readability standards. Line length depends on typeface, font size, language, and content. Measure actual character count and line wrapping rather than relying only on a width token.

**Example:** A 1920px-wide browser window can use a centered 1440px content container. The unused width becomes balanced side margins. At a smaller viewport, the container should shrink fluidly while preserving the page inset.

## 4.3 Safe areas are not ordinary padding

On edge-to-edge mobile screens, use platform safe-area insets for notches, Dynamic Island, status bars, home indicators, and gesture areas. For web content, CSS environment variables such as `env(safe-area-inset-top)` can be used where supported, in conjunction with viewport configuration and a tested fallback.

Example:

```css
.page-shell {
  padding-inline: var(--page-inset);
  padding-top: max(var(--page-inset), env(safe-area-inset-top));
  padding-bottom: max(var(--page-inset), env(safe-area-inset-bottom));
}
```

Do not add a fixed “notch padding” to every device. The system-provided value is contextual and may be zero.

## 4.4 TV safe areas

Apple’s current tvOS layout guidance says to inset primary content 80 points from the left and right and 60 points from the top and bottom to protect content from overscan and TV compatibility settings. Treat this as **Apple tvOS platform guidance**, not as a universal web-TV CSS requirement. Other TV platforms and devices can have different safe-area behaviour; test on actual hardware and account for display settings.

For a 1920 × 1080 coordinate canvas using the Apple tvOS inset values for illustration:

```text
Safe content width  = 1920 - 80 - 80 = 1760 points
Safe content height = 1080 - 60 - 60 = 960 points
```

Do not assume a 1920 × 1080 physical panel has a 1920 × 1080 logical coordinate space on every platform.

---

# 5. Corner-radius theory and shape systems

Corner radius affects the perceived softness, density, and personality of a component. It also communicates component families and hierarchy. A coherent radius system is more important than assigning a fashionable radius to every object.

## 5.1 No universal corner-radius law

There is no universal Apple radius scale, universal “correct” corner ratio, or scientifically established rule that every component should use a radius equal to 25% of its height. Platform components can use platform-specific shapes, and different design systems define different shape tokens.

Treat radius values below as a starting scale for a web/application design system. Validate the appearance at real component sizes.

## 5.2 Suggested radius scale

| Token | Radius | Typical use |
|---|---:|---|
| `radius-none` | 0px | Square geometry, media crops, technical tables |
| `radius-xs` | 4px | Very compact utility surfaces |
| `radius-sm` | 8px | Small controls, compact surfaces |
| `radius-md` | 12px | Inputs, standard buttons, small cards |
| `radius-lg` | 16px | Standard cards and panels |
| `radius-xl` | 20px | Large cards and popovers |
| `radius-2xl` | 24px | Hero surfaces and large dialogs |
| `radius-3xl` | 32px | Oversized floating surfaces, when appropriate |
| `radius-pill` | 999px or 50% | Capsules and pills |

A value such as `999px` is a convenient CSS way to create a capsule on a sufficiently short component; `50%` creates a fully circular corner relationship for a square or elliptical shape. Choose the shape intentionally.

## 5.3 Shape family and component hierarchy

Choose a small number of shape families. A practical system might use:

- **Square/low radius:** Dense technical surfaces, tables, code-oriented tools.
- **Rounded rectangle:** General cards, inputs, menus, panels, dialogs.
- **Capsule:** Compact horizontal actions, filter chips, search pills, some isolated buttons.
- **Circle:** Avatar, icon-only action, status indicator.
- **Custom shape:** Brand-specific visual elements used sparingly and consistently.

Do not make every control a pill. Excessive rounding removes shape contrast and can make dense interfaces look inflated or toy-like.

## 5.4 Component size and corner radius

The radius should look appropriate relative to the component’s dimensions. A 16px radius on a 40px-high input is visually different from a 16px radius on a 280px-high panel. A radius-height proportion can be used as an initial check, but never as a rule.

**Optional heuristic:** For ordinary rounded-rectangle controls, a radius around 20–30% of component height can be a useful starting range. For a 48px-high control, that suggests roughly 10–14px. For a pill, use a full capsule radius instead. For large cards, select the radius by comparing the corner curvature to the card’s overall size and neighbouring components.

**Example:** A 48px-high primary button with a 12px radius will look like a modern rounded rectangle. A 48px-high button with a 24px-or-larger radius becomes a capsule. Both are valid, but they express different shape languages.

## 5.5 Nested-radius / concentric-corner heuristic

When one rounded surface is inset evenly inside another, a useful geometric approximation is:

```text
inner radius ≈ outer radius - inset distance
```

For example, if an outer card has a 24px radius and an image is inset by 8px from each edge, an inner image radius around 16px can make the two outlines feel concentric:

```text
24px - 8px = 16px
```

This works as a starting point when the inset is uniform and both shapes use compatible corner geometry. It is not an absolute law: different border widths, non-uniform padding, nested clipping, superellipse/continuous curves, or separate optical treatments may require adjustment. Do not let the computed inner radius become negative; clamp it to zero or choose a different construction.

## 5.6 Border radius, continuous curves, and optical appearance

CSS `border-radius` defines a circular/elliptical corner curve. Some native systems and design languages use corner treatments that look more continuous or squircle-like. A mathematically identical numeric radius can therefore look different across systems.

Do not assume that a CSS rounded rectangle exactly reproduces a native Apple control. When native fidelity matters, use the platform’s native component or shape API. When working on the web, keep the web design internally consistent rather than claiming pixel-perfect platform equivalence.

## 5.7 Clipping and radius inheritance

When an image, video, or child surface must follow a parent card’s shape, ensure clipping is applied to the correct container. A child image can otherwise visibly escape the parent’s rounded corners. Decide whether the child should share the exact parent radius or use a nested radius based on its inset.

**Example:** A poster placed flush against the top edge of a card may share the top-left and top-right radii but have square bottom corners if it visually joins a text panel. A fully inset image can use a smaller radius on all four corners.

---

# 6. Touch targets, hit areas, and invisible padding

A control’s visible icon or glyph does not need to occupy the whole interactive area. The interactive area, often called the hit target or target area, is the region that actually responds to input.

## 6.1 Platform and standards measurements

Keep the units and scopes separate:

| Guidance | Target size | Scope / meaning |
|---|---:|---|
| Apple iOS/iPadOS HIG | 44 × 44 pt recommended default; 28 × 28 pt listed minimum | Native Apple control-size guidance. Aim for the recommended default for comfortable touch interaction. |
| Apple macOS HIG | 28 × 28 pt recommended default; 20 × 20 pt listed minimum | Native macOS control-size guidance; pointer precision does not remove accessibility needs. |
| Apple tvOS HIG | 66 × 66 pt recommended default; 56 × 56 pt listed minimum | Native tvOS control-size guidance; also design for focus, viewing distance, and remote navigation. |
| Android accessibility guidance | At least 48 × 48 dp | Recommended minimum touch target for Android interactive elements. |
| WCAG 2.2 SC 2.5.8 (Level AA) | 24 × 24 CSS px | Minimum target size criterion, subject to defined exceptions including spacing |
| WCAG 2.2 SC 2.5.5 (Level AAA) | 44 × 44 CSS px | Enhanced target size criterion, subject to defined exceptions |
| Apple tvOS controls | Native control sizing and focus behaviour | Use tvOS native sizing/focus guidance rather than treating it as a phone touch target |

A CSS pixel, Android dp, and Apple point are logical units, but they are not interchangeable implementation units. Do not multiply one platform’s value by device pixel ratio or copy it literally into another platform’s native UI.

## 6.2 Visual size versus hit size

A 20–24px icon can sit inside a 44pt or 48dp interactive region. This makes an interface visually refined without making controls difficult to activate.

**Example:** A web icon button may have a 24px SVG inside a 48 × 48 CSS-pixel button. Center the SVG while keeping the button’s complete hit area clickable.

```css
.icon-button {
  inline-size: 48px;
  block-size: 48px;
  display: inline-grid;
  place-items: center;
}

.icon-button svg {
  inline-size: 24px;
  block-size: 24px;
}
```

This is an illustrative web value; use native points or dp in native apps.

## 6.3 Invisible padding and minimum dimensions

When the visible artwork is smaller than the required target, expand the clickable or tappable parent rather than drawing a larger icon.

**Example:** A 24px icon centered in a 48px square leaves 12px of additional target space on each side:

```text
(48 - 24) / 2 = 12px
```

The parent target must be the actual interactive element. Do not place an invisible hit area over a neighbouring control or allow targets to overlap unpredictably.

## 6.4 Target spacing

Target size and target separation are separate concerns. Adequate separation reduces accidental activation of neighbouring controls. Google’s accessibility guidance recommends spacing targets to avoid mistakes; use the platform component guidance where it gives an exact value. Material Design’s published accessibility guidance recommends 8dp or more between touch targets in most cases. Treat this as Material guidance, not a WCAG requirement; increase the separation when controls are small, frequently used, or difficult to reverse.

**Example:** Two 48dp Android targets with an 8dp gap occupy:

```text
48 + 8 + 48 = 104dp
```

## 6.5 Placement and reachability

On mobile, consider one-handed reach and frequent action placement. Primary, repeated actions should be easy to reach without forcing awkward stretching, while destructive or irreversible actions should not be placed where they are easy to trigger accidentally.

Do not place the only important control at an inaccessible edge or under system gesture regions. Respect safe areas and test with real devices, different hand sizes, and accessibility settings.

## 6.6 TV and remote interaction

A TV remote is not a touch screen. Focus navigation, directional movement, selected-state visibility, reading distance, and the size of the focused item are central.

- Use a clear focus indicator with sufficient contrast.
- Leave enough space for focus enlargement, shadows, and scale transforms.
- Ensure a focused card cannot cover important text or collide with a neighbour.
- Keep focus movement predictable in rows and grids.
- Make the selected item visually obvious from a normal viewing distance.
- Test with a physical remote, not only a mouse.

Apple’s tvOS layout guidance supplies sample grid spacing, including 40pt horizontal spacing and at least 100pt vertical spacing for the cited unfocused grid examples. Those are tvOS design examples, not general spacing rules for all TV platforms.

---

# 7. Grid theory: columns, gutters, margins, and baselines

A grid is an invisible structure that supports alignment and composition. It is not a visible cage that every object must fill.

## 7.1 Three primary grid dimensions

1. **Columns:** Vertical divisions used to align and size content.
2. **Gutters:** The horizontal spaces between columns.
3. **Margins:** The space between the outer grid and the application content boundary.

A 12-column grid is popular for desktop web layouts because it divides naturally into halves, thirds, quarters, and sixths. It is not mandatory. Two-, four-, six-, or eight-column grids may be more appropriate for a particular product.

## 7.2 Grid calculation

For a grid with `n` columns, content width `W`, and gutter `g`, the width of one equal column is:

```text
column width = (W - (n - 1) × g) / n
```

**Example:** A 1200px content region with 12 columns and 24px gutters:

```text
column width = (1200 - 11 × 24) / 12
             = (1200 - 264) / 12
             = 78px
```

A four-column span is `4 × 78 + 3 × 24 = 384px`.

## 7.3 Responsive grid behaviour

As available width changes, the grid can:

- Change the number of columns.
- Change gutter width.
- Change the number of columns an item spans.
- Reflow from side-by-side to stacked content.
- Constrain or expand maximum width.
- Hide or reveal secondary information where appropriate.

Do not simply shrink every card until text becomes unreadable.

## 7.4 Baseline grid and vertical rhythm

A baseline grid is a horizontal rhythm used to align text baselines and vertical elements. It can improve consistency in typography-heavy interfaces, editorial layouts, and dense tables. It should not override actual font metrics or cause clipped text.

Choose line-height based on typeface, font size, and content. Align text baselines when it improves scanability; center icons optically when appropriate. Do not force all text blocks into fixed heights if that truncates content or breaks accessibility text scaling.

## 7.5 Reading width and line length

Long lines make it harder to track from the end of one line to the start of the next. Constrain long-form content independently of the wider application grid. A 640–760px reading column is a useful starting point for many Latin-script interfaces, but language, font size, and glyph width can change the result. Test real content rather than assuming a fixed character count is universally correct.

---

# 8. Aspect ratios and display proportions

Aspect ratio describes the relationship between width and height. It is calculated as `width / height` and is normally written width:height.

**Example:** A 1920 × 1080 display is 16:9 because both dimensions divide by 120:

```text
1920 / 120 = 16
1080 / 120 = 9
```

Aspect ratio is not the same as screen resolution, physical size, pixel density, or responsive breakpoint.

## 8.1 Common display and media ratios

| Ratio | Decimal width/height | Common context | Notes |
|---|---:|---|---|
| 1:1 | 1.00 | Avatars, square artwork, social tiles | Equal width and height |
| 5:4 | 1.25 | Some older/professional desktop displays | Less common than 16:9 today |
| 4:3 | 1.33 | Many tablets, older TVs/monitors, legacy video | Still useful for some tablet layouts |
| 3:2 | 1.50 | Some laptops, photography, tablets | More vertical room than 16:9 |
| 16:10 | 1.60 | Many modern laptops and productivity displays | Useful for documents and apps |
| 16:9 | 1.78 | Most TVs, common laptops/monitors, video | Common widescreen standard |
| 18:9 | 2.00 | Some tall phones | Marketing shorthand; exact panels vary |
| 19.5:9 | 2.17 | Many modern phones | Tall portrait screens; exact device varies |
| 20:9 | 2.22 | Many modern phones | Tall portrait screens; exact device varies |
| 21:9 | 2.33 | Ultrawide displays and cinematic content | Consumer “21:9” panels may use nearby exact ratios |
| 32:9 | 3.56 | Super-ultrawide monitors | Very wide desktop workspace |
| 9:16 | 0.56 | Shorts, Reels, Stories | Portrait video |
| 2:3 | 0.67 | Poster artwork | Common portrait poster proportion |
| 3:4 | 0.75 | Portrait cards and some photography | More compact than 2:3 |

These are common families, not guaranteed ratios for every device in a category. Manufacturers use different dimensions, rounded marketing labels, aspect-ratio variants, and operating-system display scaling.

## 8.2 Common device-family guidance

| Device family | Ratios often encountered | Layout implication |
|---|---|---|
| Mobile phones | 18:9, 19.5:9, 20:9 and nearby | Portrait-first; account for system bars, safe areas, and thumb reach |
| Tablets | 4:3, 3:2, 16:10 | Support portrait/landscape and multi-window; do not assume one orientation |
| Laptops | 16:9, 16:10, 3:2 | Adapt to available app window, not the laptop label |
| Desktop monitors | 16:9, 16:10, 21:9, 32:9 | Use max-widths and responsive columns; avoid stretching reading content |
| TVs | Most commonly 16:9; legacy 4:3 exists | Prioritize viewing distance, focus, and safe areas |
| Smart displays / foldables | Varies substantially | Respond to current window dimensions and configuration |

## 8.3 Media ratios for a streaming or media application

| Content | Recommended starting ratio | Why |
|---|---|---|
| Video player / episode thumbnail | 16:9 | Matches common widescreen video |
| Hero artwork | 16:9 or a wider cinematic crop | Supports large landscape imagery; test title safe zone |
| Anime / movie poster | 2:3 | Preserves common poster shape |
| Portrait cover / book-like card | 3:4 | A slightly less tall portrait option |
| Avatar | 1:1 | Predictable circular or square crop |
| Social short video | 9:16 | Vertical mobile composition |
| Banner | Content-dependent, often 3:1 to 5:1 | Avoid cropping critical title/logo areas |

Use `object-fit: cover` when intentional cropping is acceptable, and `object-fit: contain` when the entire image must remain visible. Never distort source artwork by forcing an arbitrary width and height without preserving its aspect ratio.

## 8.4 Aspect ratio calculation examples

For a 16:9 player with width 360px:

```text
height = width × 9 / 16
       = 360 × 9 / 16
       = 202.5px
```

For a 2:3 poster with width 160px:

```text
height = width × 3 / 2
       = 160 × 1.5
       = 240px
```

Use CSS `aspect-ratio` where appropriate:

```css
.video-frame {
  aspect-ratio: 16 / 9;
  width: 100%;
  overflow: hidden;
}

.poster {
  aspect-ratio: 2 / 3;
  width: 100%;
  object-fit: cover;
}
```

---

# 9. Responsive and adaptive layout theory

A responsive interface changes its layout as available space changes. An adaptive interface may switch to a different structural arrangement or component pattern at certain size classes. Real products often use both.

## 9.1 Design for the window, not the device name

A tablet in split-screen may have less usable width than a large phone in landscape. A desktop browser may be a narrow window. A foldable can change width without changing product identity. Therefore, use the actual application window or component container as the source of truth.

Android’s current window-size-class guidance uses these width classes:

| Android width class | Available width |
|---|---:|
| Compact | `< 600dp` |
| Medium | `600–839dp` |
| Expanded | `840–1199dp` |
| Large | `1200–1599dp` |
| Extra-large | `≥ 1600dp` |

These are Android adaptive-design classes, not universal CSS breakpoints. Android also defines height classes; compact height is below 480dp, medium height is 480–899dp, and expanded height is 900dp or more. Height can matter for landscape phones and constrained windows.

## 9.2 Practical web breakpoints

For a web application, the following can be used as an initial testing set, not a universal device map:

| Viewport width | Likely layout strategy |
|---|---|
| Below 360px | Compact single-column layout; reduce nonessential metadata |
| 360–599px | Mobile layout; stacked content and touch-first navigation |
| 600–767px | Large mobile / compact tablet; introduce limited two-column patterns only when content fits |
| 768–1023px | Tablet layout; two-column content where useful, wider navigation options |
| 1024–1279px | Small desktop / laptop; sidebar or multi-column layout when useful |
| 1280–1535px | Desktop; broader grid and controlled content width |
| 1536px and above | Wide desktop; expand selected regions, not every text line |

Do not change layout merely because a device is called a phone or tablet. Begin with a narrow layout, expand the viewport, and add a breakpoint only when the content becomes unbalanced or cramped. Container queries can be more appropriate when a reusable component needs to adapt to its own container rather than the overall viewport.

## 9.3 Common responsive transformations

1. **Reposition:** Move controls or content to a more appropriate region.
2. **Resize:** Change width, height, or spacing while preserving readability.
3. **Reflow:** Change a row into a column, or one column into multiple columns.
4. **Show/hide:** Reveal secondary information when there is room; do not hide essential functionality without an accessible alternative.
5. **Re-architect:** Replace a compact navigation or list pattern with a sidebar, master-detail layout, or expanded panel.

**Example:** On mobile, a media detail page may show poster, title, metadata, and actions vertically. On desktop, it may use a two-column hero with artwork on one side and details on the other. The content hierarchy remains familiar even though the composition changes.

## 9.4 Fluid sizing

Prefer fluid constraints over a large number of hard-coded breakpoints. CSS `clamp()` can define a value with a minimum, preferred fluid value, and maximum:

```css
.page-title {
  font-size: clamp(1.75rem, 1.2rem + 2vw, 3rem);
}

.page-shell {
  padding-inline: clamp(1rem, 3vw, 3rem);
}
```

The preferred fluid value should be tested at narrow and wide widths. Fluid sizing does not remove the need for breakpoints when the layout structure must change.

## 9.5 Layout should survive text growth

Test longer translations, increased text sizes, bold system fonts, user zoom, and content with missing metadata. Avoid fixed heights for text-heavy components unless truncation is part of the design and users can reach the full content.

---

# 10. Typography and vertical spacing

Spacing cannot be tuned separately from typography. Font metrics, line height, letter spacing, language, and dynamic text settings all affect the dimensions of a layout.

## 10.1 Line height / leading

Line height controls the vertical distance allocated to a line of text. It is not the same as the gap between two text elements.

Useful web starting points (heuristics):

| Text type | Line-height starting range |
|---|---:|
| Large display heading | 1.05–1.2 × font size |
| Section heading | 1.15–1.3 × font size |
| Body text | 1.4–1.65 × font size |
| Compact labels | 1.2–1.4 × font size |
| Long-form reading | often 1.45–1.7 × font size |

These ranges are not platform specifications. Typeface metrics and language can require different values.

## 10.2 Paragraph spacing

Separate paragraphs enough to show a new thought without making one continuous article feel fragmented. Paragraph spacing can be expressed as a fraction of body line height or as a spacing token. Keep the same paragraph rule within a content type.

## 10.3 Type size and platform units

Apple’s HIG lists platform-specific recommended default and minimum text sizes: for example, iOS/iPadOS 17pt default and 11pt minimum, macOS 13pt and 10pt, and tvOS 29pt and 23pt. These are Apple platform text-size recommendations and must not be copied as CSS pixels or used as a substitute for accessibility testing.

For native interfaces, support Dynamic Type or the platform’s text scaling mechanism. On the web, support browser zoom, text resizing, and reflow. Keep hierarchy meaningful when text becomes larger; do not let fixed cards clip it.

---

# 11. Platform-specific application notes

## 11.1 Apple platforms

- Respect system safe areas and layout guides.
- Use native controls when platform familiarity and behaviour matter.
- Aim for the recommended 44 × 44pt comfortable target size for common iOS/iPadOS touch controls.
- Respect Dynamic Type and platform typography guidance.
- For tvOS, respect the 80pt horizontal and 60pt vertical safe-area insets in Apple’s guidance, and account for focus enlargement and spacing.
- Do not assume a custom web component will visually reproduce native materials, corner curves, or motion.

## 11.2 Android

- Use dp for layout dimensions and sp for text sizes in native Android interfaces.
- Aim for touch targets of at least 48 × 48dp for interactive controls.
- Use window size classes or adaptive layout guidance rather than relying on device labels.
- Account for system bars, display cutouts, edge-to-edge content, and insets.
- Keep app content usable in split-screen, resizable windows, and foldable configurations.

## 11.3 Microsoft / Windows

- Design for the application window rather than the monitor’s physical dimensions.
- Use a deliberate spacing ramp and consistent gutters.
- Support compact, medium, and large window categories as appropriate to the chosen Windows framework.
- Reflow and re-architect content instead of merely scaling everything.
- Keep keyboard, mouse, touch, and focus behaviour coherent.

## 11.4 Web

- Use CSS pixels for CSS layout; remember that CSS pixels are not hardware pixels.
- Use `box-sizing: border-box` as a predictable project default.
- Use logical properties such as `padding-inline` and `margin-block` to support writing directions.
- Use responsive grid/flex layouts, fluid constraints, and container queries where appropriate.
- Use `env(safe-area-inset-*)` when edge-to-edge content requires it and the browser/platform supplies it.
- Test WCAG 2.2 target-size requirements at the appropriate conformance level.

## 11.5 Television

- Prioritize safe-area visibility, readable type at viewing distance, focus states, and directional navigation.
- Design for remote-control operation, not merely for a large touch screen.
- Give focusable cards room to scale or cast shadows without overlapping neighbours.
- Avoid dense small metadata and tiny action icons.
- Validate on a real TV and remote because overscan, scaling, and focus systems vary.

---

# 12. Practical example: a media-browsing screen

The following measurements are an example token application, not a universal template.

## 12.1 Mobile layout example

Assume a 390px-wide CSS viewport:

- Page inset: 16px on each side.
- Content width: 358px.
- Section title to card row: 16px.
- Poster width: 108px.
- Poster ratio: 2:3, producing a 162px height.
- Card gap: 12px.
- Card title to metadata: 6px.
- Section-to-section gap: 32px.
- Icon visual size: 20–24px, inside a larger accessible hit target.

A 108px poster at 2:3 is:

```text
108 × 3 / 2 = 162px high
```

If three posters and two 12px gaps fit into 358px, their total width is:

```text
3 × 108 + 2 × 12 = 348px
```

This leaves 10px of spare width. The grid can use that space intentionally or distribute width using CSS Grid; do not let fractional rounding cause overflow.

## 12.2 Desktop layout example

Assume a 1440px browser viewport:

- Page inset: 40px.
- Content max width: 1360px.
- 12-column grid.
- Gutter: 24px.
- Hero: 7 columns for artwork and 5 for details, or an independently tuned split.
- Poster grid: choose columns based on a minimum poster width and available space.
- Section gap: 48px.
- Card padding: 16–20px.

Do not derive every component width from the screen width alone. Preserve readable text and consistent poster dimensions, then distribute remaining space.

## 12.3 TV layout example

For an Apple tvOS design:

- Respect the platform safe area.
- Use focusable cards with generous horizontal and vertical separation.
- Allow for the focus transform, shadow, and scale state.
- Use legible text at viewing distance; Apple lists a 29pt default and 23pt minimum for tvOS text styles.
- Keep rows predictable and focus traversal logical.

Do not directly copy a desktop mouse-hover style to a TV remote focus state. The selected state must be persistent and obvious.

---

# 13. Implementation starter: CSS tokens and responsive layout

This starter set is intentionally conservative. Change values only after checking the design against actual content and supported devices.

```css
:root {
  /* Spacing scale */
  --space-0: 0;
  --space-1: 0.25rem;  /* 4px at a 16px root size */
  --space-2: 0.5rem;   /* 8px */
  --space-3: 0.75rem;  /* 12px */
  --space-4: 1rem;     /* 16px */
  --space-5: 1.25rem;  /* 20px */
  --space-6: 1.5rem;   /* 24px */
  --space-8: 2rem;     /* 32px */
  --space-10: 2.5rem;  /* 40px */
  --space-12: 3rem;    /* 48px */
  --space-16: 4rem;    /* 64px */
  --space-20: 5rem;    /* 80px */

  /* Radius scale */
  --radius-xs: 0.25rem;
  --radius-sm: 0.5rem;
  --radius-md: 0.75rem;
  --radius-lg: 1rem;
  --radius-xl: 1.25rem;
  --radius-2xl: 1.5rem;
  --radius-3xl: 2rem;
  --radius-pill: 999px;

  /* Layout defaults */
  --page-inset: 1rem;
  --content-max: 90rem;
  --grid-gap: 1rem;
  --section-gap: 2rem;
  --card-padding: 1rem;

  /* Web target-size starting point, not native dp/pt */
  --web-hit-target: 44px;
}

*,
*::before,
*::after {
  box-sizing: border-box;
}

.page-shell {
  width: min(
    calc(100% - var(--page-inset) - var(--page-inset)),
    var(--content-max)
  );
  margin-inline: auto;
}

.content-grid {
  display: grid;
  grid-template-columns: repeat(12, minmax(0, 1fr));
  gap: var(--grid-gap);
}

.card {
  min-width: 0;
  padding: var(--card-padding);
  border-radius: var(--radius-lg);
}

.icon-button {
  min-inline-size: var(--web-hit-target);
  min-block-size: var(--web-hit-target);
  display: inline-grid;
  place-items: center;
}

.video-frame {
  inline-size: 100%;
  aspect-ratio: 16 / 9;
  overflow: hidden;
}

.poster-frame {
  inline-size: 100%;
  aspect-ratio: 2 / 3;
  overflow: hidden;
}

@media (min-width: 600px) {
  :root {
    --page-inset: 1.5rem;
    --grid-gap: 1.25rem;
    --section-gap: 2.5rem;
    --card-padding: 1.25rem;
  }
}

@media (min-width: 1024px) {
  :root {
    --page-inset: 2rem;
    --grid-gap: 1.5rem;
    --section-gap: 3rem;
  }
}

@media (min-width: 1440px) {
  :root {
    --page-inset: 3rem;
  }
}
```

Implementation notes:

- The example’s `44px` web hit target is a conservative web starting point. For WCAG 2.2 AA, understand the actual 24 × 24 CSS-pixel criterion and its exceptions; for AAA, the 44 × 44 CSS-pixel criterion applies with its exceptions. A product may choose the larger target regardless of minimum conformance.
- The `12`-column grid is illustrative. Use fewer columns or a different structure when the content calls for it.
- CSS `rem` values depend on the root font size. Do not assume 1rem always equals 16px if the project changes the root size.
- The page shell should be reviewed for narrow viewport overflow and long translated content.
- Add container queries when component behaviour depends on the component’s available width rather than the entire viewport.
- Native applications should use their platform’s logical units and inset APIs rather than copying this CSS directly.

---

# 14. Design review checklist

Use this checklist before approving a design system or shipping a responsive screen.

## Spatial structure

- [ ] Safe areas are respected independently of the product’s page insets.
- [ ] Screen/page inset is appropriate for the actual viewport/window.
- [ ] Main content has a sensible maximum width on large screens.
- [ ] Padding, gap, margin, and gutter are used for their correct relationships.
- [ ] Repeated layouts share a consistent spacing rhythm.
- [ ] Related items are visibly grouped; unrelated groups are clearly separated.
- [ ] Alignment is intentional and repeated edges line up.
- [ ] Grid columns and gutters adapt without card overflow.

## Corner geometry

- [ ] A deliberate radius scale exists.
- [ ] Components in the same family use compatible radii.
- [ ] Small controls do not look excessively rounded by accident.
- [ ] Nested corners are optically coordinated.
- [ ] Images and video are clipped to the intended parent geometry.
- [ ] Pills, circles, and rounded rectangles are used intentionally.

## Input and accessibility

- [ ] Touch targets meet the applicable platform guidance.
- [ ] WCAG target-size conformance level and exceptions are understood.
- [ ] Visible icon size is not confused with hit-target size.
- [ ] Adjacent targets have enough separation.
- [ ] Keyboard focus is visible and logical on web/desktop.
- [ ] TV focus is obvious and has room to scale.
- [ ] Destructive actions are not easy to trigger accidentally.

## Responsive behaviour

- [ ] Layout responds to available window/container size, not just device labels.
- [ ] Portrait, landscape, split-screen, and resized-window cases are considered.
- [ ] Text remains readable at larger accessibility settings and browser zoom.
- [ ] No fixed-height text container clips translated or expanded content.
- [ ] Images preserve their aspect ratios.
- [ ] Wide layouts do not stretch reading content unnecessarily.
- [ ] Essential actions remain available when secondary information is collapsed.

## Visual quality

- [ ] Whitespace supports hierarchy rather than merely decorating the screen.
- [ ] The interface does not use one gap value for every relationship.
- [ ] Typography, line-height, and spacing are tuned together.
- [ ] Dense areas are balanced by appropriate breathing room.
- [ ] Optical corrections are limited, documented, and repeatable.
- [ ] The design has been tested with real content and on actual target devices.

---

# 15. Common mistakes to avoid

1. **Treating 8px as a universal law.** A spacing scale creates consistency, but content, type metrics, and platform controls may require other values.
2. **Treating the golden ratio as a UI rule.** It can be a compositional experiment, not a universal layout formula.
3. **Using the same radius everywhere.** Component size and shape family matter.
4. **Using `radius = height × 0.25` as a mandate.** It is only a rough starting heuristic for some rounded rectangles.
5. **Confusing safe areas with page padding.** Apply system insets and product margins as separate layers.
6. **Confusing CSS px, dp, pt, and physical pixels.** They belong to different coordinate systems.
7. **Making an icon visually large to improve its hit area.** Increase the interactive parent area instead.
8. **Ignoring the spacing between hit targets.** Large targets that collide can still be difficult to operate.
9. **Using desktop layouts on TV.** TV requires remote focus, reading-distance typography, and overscan awareness.
10. **Using breakpoints based only on device names.** A window can be resized, split, folded, or rotated.
11. **Stretching all content on large screens.** Use maximum widths and content-aware grids.
12. **Forcing every image into one ratio.** Choose the ratio based on the media type and avoid distortion.
13. **Adding margins and gaps together accidentally.** Define one owner for each separation relationship.
14. **Fixing text containers to one height.** This often breaks dynamic text, translation, and zoom.
15. **Using empty space without hierarchy.** Spacing should explain relationships, not just make a screen look sparse.

---

# 16. Authoritative references

The numerical recommendations in this document are grounded in the following official or standards-based references. Always consult the live pages for the latest details.

## Apple

- [Apple Human Interface Guidelines — Layout](https://developer.apple.com/design/human-interface-guidelines/layout) — visual hierarchy, grouping, safe areas, adaptable layouts, and tvOS safe-area/grid guidance. The page currently specifies 80pt side and 60pt top/bottom tvOS insets.
- [Apple Human Interface Guidelines — Accessibility](https://developer.apple.com/design/human-interface-guidelines/accessibility) — platform-specific recommended and minimum control sizes, spacing, text scaling, and accessibility behaviour.
- [Apple Human Interface Guidelines — Typography](https://developer.apple.com/design/human-interface-guidelines/typography) — platform default/minimum text sizes and Dynamic Type considerations.
- [Apple UI Design Dos and Don’ts](https://developer.apple.com/design/tips/) — 44 × 44pt hit-target guidance, legibility, alignment, and image distortion guidance.
- [Apple Human Interface Guidelines — Buttons](https://developer.apple.com/design/human-interface-guidelines/buttons) — button shapes and spacing guidance, including platform-specific recommendations.

## Google / Android

- [Android Developers — Make apps more accessible](https://developer.android.com/guide/topics/ui/accessibility/apps) — minimum 48 × 48dp interactive target recommendation and examples of increasing the target through padding.
- [Android Developers — Use window size classes](https://developer.android.com/develop/ui/views/layout/use-window-size-classes) — compact, medium, expanded, large, and extra-large adaptive width classes.
- [Material Design — Accessibility](https://m1.material.io/usability/accessibility.html) — published 48dp touch-target and 8dp separation guidance. This is the Material Design 1 guidance page; do not mistake it for a complete specification of every current Material 3 component.
- [Material Design — Metrics and keylines](https://m1.material.io/layout/metrics-keylines.html) — historical 8dp baseline / 4dp icon alignment guidance and layout keylines.

## Microsoft

- [Fluent 2 — Layout](https://fluent2.microsoft.design/layout) — proximity, whitespace, 4px global spacing ramp, grids, margins, gutters, and responsive techniques.
- [Microsoft Learn — Screen sizes and breakpoints](https://learn.microsoft.com/en-us/windows/apps/design/layout/screen-sizes-and-breakpoints-for-responsive-design) — Windows app breakpoints and designing for application window size.
- [Microsoft Learn — Content layout and spacing](https://learn.microsoft.com/en-us/windows/apps/design/basics/content-basics) — spacing, gutters, hierarchy, lists, grids, and control grouping.

## Accessibility standards

- [W3C WCAG 2.2](https://www.w3.org/TR/WCAG22/) — normative accessibility success criteria.
- [W3C Understanding SC 2.5.8 — Target Size (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum) — 24 × 24 CSS-pixel Level AA requirement and spacing exception.
- [W3C Understanding SC 2.5.5 — Target Size (Enhanced)](https://www.w3.org/WAI/WCAG22/Understanding/target-size-enhanced) — 44 × 44 CSS-pixel Level AAA requirement and exceptions.

## Other design systems and web platform references

- [IBM Carbon — Spacing](https://www.carbondesignsystem.com/building-blocks/foundations/spacing/overview) — spacing scale, whitespace, and consistent token usage.
- [MDN — CSS Box Model](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Box_model) — content, padding, border, margin, and `box-sizing`.
- [web.dev — Responsive Web Design Basics](https://web.dev/articles/responsive-web-design-basics) — content-driven breakpoints and responsive layout fundamentals.

---

## Final operating principle

**Design relationships first; assign numbers second.** Start with safe areas, content hierarchy, grouping, and alignment. Apply a coherent token scale. Choose corner shapes that fit each component family. Make hit areas large enough for the input method. Then adapt the grid and content density to the actual available window. Validate with real text, real media, accessibility settings, and real devices. The best UI is not the one that follows the most ratios; it is the one whose geometry consistently makes the interface understandable, comfortable, and effortless to use.
