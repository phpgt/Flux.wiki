Flux can expose browser state as CSS custom properties. We choose the values we need in HTML, then use them in our stylesheet. These directives work on their own or alongside background forms, links, live regions, and drag ordering.

## Combining directives

Separate directives with spaces. Newlines and tabs work too, and repeated names are ignored.

```html
<section data-flux="update-inner flux-size flux-visible">
	<p>This region updates from the server and exposes its size and visibility.</p>
</section>
```

Use `auto` when combining the behaviour of an empty `data-flux` attribute with other directives:

```html
<form method="post" data-flux="auto flux-form">
	<label data-flux="flux-field">
		<span>Your name</span>
		<input name="name" required maxlength="40" />
	</label>
	<button>Save</button>
</form>
```

`auto` enables background submission and outer replacement on a form, background navigation on a link, and background submission on a button. Existing empty `data-flux` attributes continue to work. `flux-form` on its own only exposes CSS properties; it does not change submission behaviour.

## Where values are available

Properties are written on the element carrying the directive. That element can use them directly with `var()`, and its descendants inherit them. A nested source supplies its own values within its subtree, so the nearest declaring container supplies the inherited value.

For control and media sources, Flux uses the element itself when it matches, otherwise the **first matching descendant** in document order. A descendant can be several levels deep. The properties still belong to the declaring container.

Supply CSS fallbacks for the period before the first measurement, or when a source cannot provide a value:

```css
.preview {
	transform: scaleX(var(--flux-range, 0));
	transform-origin: left;
}
```

Numbers have no unit suffix. Pointer and range values are clamped to 0–1; dimensions are CSS pixels expressed as numbers. Multiply by the unit we need in `calc()`. Numeric outputs are rounded to four decimal places.

## Pointer coordinates

`flux-pointer` supplies `--flux-pointer-x` and `--flux-pointer-y`, from 0 at the left/top of the declaring element's bounding rectangle to 1 at the right/bottom. Coordinates outside that rectangle are clamped to its edges. Values start at the last known pointer position, initially the viewport's top-left corner.

`flux-pointer-global` supplies `--flux-pointer-global-x` and `--flux-pointer-global-y`, measured across the **browser viewport**, regardless of where the directive is placed. Put it on `<html>` or `<body>` to make the values available throughout the page.

```html
<div class="pointer-pad" data-flux="flux-pointer">
	<span class="marker" aria-hidden="true"></span>
</div>
```

```css
.pointer-pad { position: relative; }
.marker {
	position: absolute;
	left: calc(var(--flux-pointer-x, 0.5) * 100%);
	top: calc(var(--flux-pointer-y, 0.5) * 100%);
	transform: translate(-50%, -50%);
}
```

Both directives also supply unitless **CSS pixel** coordinates: `--flux-pointer-x-px` / `--flux-pointer-y-px` for the local bounding rectangle, and `--flux-pointer-global-x-px` / `--flux-pointer-global-y-px` for the viewport. These are clamped to the same edges as the normalised values. Connections copy the source element's coordinates, even when the destination is a different size.

We can display pixel positions in `::after` using CSS counters:

```html
<div data-flux="flux-pointer flux-pointer-global">
	<p class="local-position">Local position: </p>
	<p class="viewport-position">Viewport position: </p>
</div>
```

```css
.local-position::after {
	counter-reset: x calc(var(--flux-pointer-x-px, 0)) y calc(var(--flux-pointer-y-px, 0));
	content: counter(x) "px, " counter(y) "px";
}
.viewport-position::after {
	counter-reset: x calc(var(--flux-pointer-global-x-px, 0)) y calc(var(--flux-pointer-global-y-px, 0));
	content: counter(x) "px, " counter(y) "px";
}
```

The properties retain fractional pixels; `calc()` rounds them to whole numbers for the counters. For positioning, multiply a pixel value by `1px`, for example `left: calc(var(--flux-pointer-x-px, 0) * 1px)`.

Pointer movements are coalesced before measurement. Scrolling and resizing also refresh the coordinates. These are positional values, not a hover state; use CSS `:hover` when we need to distinguish whether the pointer is over an element.

## Size

`flux-size` supplies `--flux-size-x` and `--flux-size-y`: the element's border-box width and height in CSS pixels, without a `px` suffix. X and Y remain physical axes in vertical writing modes. ResizeObserver supplies untransformed dimensions; before that measurement, the bounding rectangle provides a fallback.

```html
<article class="sized-card" data-flux="flux-size">
	<h2>A heading that responds to this card</h2>
</article>
```

```css
.sized-card h2 {
	font-size: clamp(1rem, calc(var(--flux-size-x, 400) * 0.06px), 2rem);
}
```

Avoid making the measured box's own dimensions depend directly on those same measurements: that can create a resize feedback loop. Use the values to style its contents or another region.

## Visibility

- `flux-visible` supplies `--flux-visible`: 1 while any positive area of the element intersects its viewport, otherwise 0.
- `flux-first-visible` supplies `--flux-first-visible`: initially 0, then permanently 1 after the first intersection for that element's current history.

IntersectionObserver accounts for clipping by scrolling ancestors. This describes geometric intersection, not whether another element covers the content or whether its opacity is zero. An element taller than the viewport can still become visible.

```html
<section class="reveal" data-flux="flux-visible flux-first-visible">
	<p>A region we can scroll into view.</p>
</section>
```

```css
.reveal {
	opacity: calc(0.25 + var(--flux-visible, 1) * 0.75);
	border-color: rgb(40 120 70 / var(--flux-first-visible, 0));
	transition: opacity 300ms;
}
@media (prefers-reduced-motion: reduce) {
	.reveal { transition: none; }
}
```

The values are binary. The CSS transition provides the fade; these properties do not express scroll progress. Visibility observation continues while the element is off-screen. If IntersectionObserver is unavailable, Flux treats elements as visible and keeps their sources active.

## Range, select, and colour controls

| Directive | First matching element | Property | Value |
| --- | --- | --- | --- |
| `flux-range` | `input[type="range"]` | `--flux-range` | `(value - min) / (max - min)`, clamped to 0–1 |
| `flux-select` | `select` | `--flux-select` | The selected value as a finite number |
| `flux-color` | `input[type="color"]` | `--flux-color` | The control's selected colour, normally `#rrggbb` |

Range defaults are 0 and 100 when `min` and `max` are omitted. A maximum at or below the minimum produces 0. A blank or non-numeric select value removes the property, allowing a CSS fallback. With a multiple select, the native `value` is the first selected option's value.

```html
<label data-flux="flux-range">
	<span>Intensity</span>
	<input type="range" min="10" max="30" value="20" />
	<span class="intensity-preview" aria-hidden="true"></span>
</label>

<div class="layout-preview" data-flux="flux-select">
	<label><span>Columns</span><select><option value="2">Two</option><option value="3">Three</option></select></label>
	<div class="tiles"><span>One</span><span>Two</span><span>Three</span></div>
</div>

<label class="colour-preview" data-flux="flux-color">
	<span>Accent colour</span>
	<input type="color" value="#326c85" />
</label>
```

```css
.intensity-preview { opacity: var(--flux-range, 0.5); }
.tiles { display: grid; grid-template-columns: repeat(var(--flux-select, 2), 1fr); }
.colour-preview { border-color: var(--flux-color, #326c85); }
```

## Field values and interaction history

`flux-field` reads the first `input` or `textarea`. Put it on a field's label or wrapper when nearby guidance needs the same values.

| Property | Meaning |
| --- | --- |
| `--flux-field-length` | Current string length, using the browser's UTF-16 length convention |
| `--flux-field-empty` | 1 for an empty value, otherwise 0 |
| `--flux-field-valid` / `--flux-field-invalid` | Native `validity.valid` and its inverse, as 1/0 |
| `--flux-field-remaining` | `maxlength - length`, with a minimum of 0; absent without `maxlength` |
| `--flux-field-filled-scalar` | `length / maxlength`, clamped to 0–1; absent without `maxlength`, and 0 when the limit is zero |
| `--flux-field-too-short` | Native `validity.tooShort`, as 1/0 |
| `--flux-field-pattern-error` | Native `validity.patternMismatch`, as 1/0 |
| `--flux-field-dirty` / `--flux-field-clean` | Whether an input/change event has revealed a value different from the initial value; dirty stays set even after reverting |
| `--flux-field-touched` / `--flux-field-untouched` | Whether the field has received focus; touched stays set |
| `--flux-field-changed` / `--flux-field-unchanged` | Whether its current value differs from its initial value |

```html
<label data-flux="flux-field">
	<span>Short description</span>
	<textarea name="description" maxlength="200"></textarea>
	<span class="character-budget" aria-hidden="true"></span>
</label>
```

```css
.character-budget::after {
	counter-reset: remaining var(--flux-field-remaining, 200);
	content: counter(remaining) " characters remaining";
}
```

Length and emptiness refer to the native string `value`. For checkbox/radio interaction history, Flux compares `checked` instead. Native constraints retain their browser semantics: for example, `tooShort` depends on user editing and is not simply a check that a `minlength` attribute exists.

A form reset clears dirty/touched and recomputes changed against the original baseline. A cancelled reset leaves history alone. Background Flux replacements preserve history for matching elements (ID first, otherwise Flux's DOM-path matching). Link navigation starts fresh history. Moving an existing node keeps its history; removing it releases its binding.

## Form validity

`flux-form` reads the declaring form, or the first descendant form. It counts `input`, `select`, and `textarea` controls that participate in native constraint validation (`willValidate` is true), including controls associated through a `form` attribute outside the form's subtree.

| Property | Meaning |
| --- | --- |
| `--flux-form-field-count` | Number of participating fields |
| `--flux-form-valid-count` | Number whose `validity.valid` is true |
| `--flux-form-invalid-count` | Number whose `validity.valid` is false |
| `--flux-form-all-valid` | 1 when none are invalid, otherwise 0 |
| `--flux-form-valid-scalar` | Valid fields divided by total fields, from 0–1 |

An empty form has all-valid = 1 and valid-scalar = 1. Optional fields count when eligible; this ratio describes validity, not how many required fields have been completed. Buttons and fields barred from validation are excluded.

```html
<form method="post" data-flux="auto flux-form">
	<label><span>Email address</span><input type="email" name="email" required /></label>
	<div class="validity-meter" aria-hidden="true"></div>
	<button>Save</button>
</form>
```

```css
.validity-meter {
	transform: scaleX(var(--flux-form-valid-scalar, 0));
	transform-origin: left;
}
```

Control sources refresh on native input/change events, resets, and relevant DOM changes. Plain JavaScript assignment to `.value` or a call to `setCustomValidity()` does not emit an event: dispatch `input` or `change` after such a change when CSS needs to refresh. Flux's own rendering refreshes the values automatically. CSS indicators complement native form behaviour and server validation.

## Image and video palettes

`flux-palette` reads the first `img` or `video`, or the declaring element itself when applicable.

| Property | Meaning |
| --- | --- |
| `--flux-palette` | Dominant colour: the most populated colour group in the sample |
| `--flux-palette-accent` | Colour with the largest RGB channel spread |
| `--flux-palette-dark` | Darkest representative colour above the near-black threshold |
| `--flux-palette-light` | Lightest representative colour below the near-white threshold |
| `--flux-palette-average` | Mean sampled RGB colour |
| `--flux-palette-temp` | Mean red minus mean blue, divided by 255: −1 cool to +1 warm |

Colours are `#rrggbb`. The sample is 16×16 pixels; colours are grouped into 16 levels per RGB channel, ignoring pixels with alpha below 128. Dark/light thresholds are 4% and 96% weighted RGB brightness. When no suitable accent or extreme exists, the dominant colour is used. A wholly transparent sample supplies no palette.

```html
<figure class="artwork" data-flux="flux-palette">
	<img src="/images/landscape.jpg" alt="Hills beneath a golden sun" />
	<figcaption>A landscape study</figcaption>
</figure>

<figure class="artwork" data-flux="flux-palette">
	<video src="/media/colour-study.webm" controls muted playsinline></video>
	<figcaption>A moving colour study</figcaption>
</figure>
```

```css
.artwork { border-color: var(--flux-palette, #244c78); }
.artwork figcaption { background: var(--flux-palette-light, #eee); }
```

Images are sampled after loading and cached for the current source while the binding remains attached. Video frames supply the same full palette, sampled at most four times per second during playback. Paused video keeps its current palette; seeking refreshes the displayed frame. Flux uses `requestVideoFrameCallback` where available and native media events otherwise.

Pixel sampling requires readable media. Cross-origin media needs the appropriate CORS response and `crossorigin="anonymous"`. If the canvas cannot read a source, Flux leaves CSS fallbacks available and avoids repeatedly retrying that source. The palette is an approximation for presentation, not a guarantee of accessible foreground/background contrast.

## Truncation

Apply `flux-truncated` to the element whose content may be clipped:

```html
<p class="summary" data-flux="flux-truncated">A description that may need more room.</p>
```

It supplies `--flux-truncated-x`, `--flux-truncated-y`, and `--flux-truncated`, each 0 or 1. The combined flag is 1 when either axis overflows its client dimensions and that axis's overflow is not `visible`.

```css
.summary {
	overflow: hidden;
	white-space: nowrap;
	text-overflow: ellipsis;
	border-bottom-color: rgb(180 80 30 / var(--flux-truncated, 0));
}
```

Flux remeasures after box resizing, content changes, font loading, and Flux updates. This covers ellipsis, line clamping, and scrollable clipped content; it is a geometric overflow test rather than an inspection of the painted ellipsis. Browser integer rounding can hide subpixel overflow.

## Time and date

`flux-time` exposes local seconds, minutes, and twelve-hour dial positions, with scalars for positioning analogue clock hands. `flux-date` exposes calendar numbers, localised day/month names, and progress through the year, month, week, and day.

```html
<section data-flux="flux-time flux-date">
	<span class="hour-hand"></span>
	<p class="today"></p>
</section>
```

Both sources share a second-aligned timer and pause when neither their source nor connected destinations are visible. See [[Time and date]] for every property, calendar rules, and a complete clock example. Day progress uses the name `--flux-day-scalar`.

## Connecting another region

A connection enables its named sources locally and copies their properties to **every element matching its selector list** in the document:

```html
<section data-flux="flux-visible (flux-pointer,flux-size@footer > .preview, #summary)">
	<p>This element supplies the measurements.</p>
</section>
<footer><div class="preview"></div></footer>
<aside id="summary"></aside>
```

The syntax is `(source,another-source@selector,another-selector)`. Spaces inside the parentheses belong to the selector expression. CSS selector functions such as `:is(.a, .b)`, quoted attribute values, and escaped characters are supported. Connections are for CSS sources, not request directives such as `submit`.

Connected regions receive values; they do not become measurement sources. A missing destination is allowed and will be connected if it appears later. Matching is refreshed after DOM mutations and Flux rendering, including changes to selector attributes. It is not continuously evaluated for transient selector states such as `:hover`; use stable selectors for destinations. Shadow roots are outside this document-level discovery.

When a connection disappears, Flux restores the destination's previous inline declaration. Competing sources for the same property produce a console warning: the first attached binding has precedence, and the next binding takes over if it is removed. A directly bound source and a connection can also compete; give independent measurements separate destinations.

## Updates and performance

One shared animation-frame scheduler measures before it writes. It coalesces repeated events and writes only changed declarations. There is no permanent animation loop when the page is idle. Resize and intersection observers are shared across bindings, and there is one pointer listener while pointer sources are present.

Expensive geometry and palette work pauses when neither the source nor a connected destination is visible. The most recent values remain in CSS. Sources refresh when needed again. Control events and visibility observations stay attached, preserving edit history and detecting re-entry. Hidden tabs pause frame work and video sampling. Off-screen video playback events do not schedule palette frames. Releasing the last owner of a CSS declaration restores its original value immediately, including while the tab is hidden, so cleanup does not retain removed nodes until the next paint.

CSS animations need their own visibility condition. The gauge example combines `flux-visible` with a CSS container query to stop its redline animation off-screen. Flux does not pause native media playback. See [[Performance]] for measurement details.

Bindings are initialised on connected DOM nodes. Once CSS sources are active, a shared MutationObserver discovers added elements, removes obsolete bindings, and retargets connections. Flux's render hooks preserve matching state before replacement and refresh properties after rendering. An attribute-only update can replace inline styles; Flux restores its active properties on the next frame.

## Try the examples

- [Time and date](https://github.com/PhpGt/Flux/blob/master/examples/pages/time.php): an analogue clock, localised labels, and calendar progress.

- [Geometry and visibility](https://github.com/PhpGt/Flux/blob/master/examples/pages/geometry.php): pointer coordinates, connections, dimensions, truncation, and visibility history.
- [Control properties](https://github.com/PhpGt/Flux/blob/master/examples/pages/controls.php): range, select, colour, field history, form validity, reset, and background submission.
- [Media palettes](https://github.com/PhpGt/Flux/blob/master/examples/pages/media.php): local image and video fixtures, all palette colours, and temperature.

For the rest of the public attributes, see [[List of flux attributes]].
