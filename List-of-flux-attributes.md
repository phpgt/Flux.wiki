This page is the reference sheet for every public Flux directive and attribute. The rest of the guide introduces them gradually, but it's useful to have them listed here in one place.

## `data-flux`

Values are separated by whitespace. For example, `data-flux="update-inner flux-size"` combines a server update target with measured CSS dimensions. Connection expressions stay together inside parentheses, including spaces within their selectors. See [[CSS properties]] for the full syntax and property reference.

### `data-flux="auto"`

The explicit form of an empty `data-flux` attribute, useful in combinations such as `<form data-flux="auto flux-form">`. On a form it enables background submission and outer updates; on a link it enables background navigation; on a button it enables background submission of its form.

### CSS property sources

| Directive | Values exposed |
| --- | --- |
| `flux-pointer` | Local pointer X/Y, normalised to 0–1 and in CSS pixels |
| `flux-pointer-global` | Viewport pointer X/Y, normalised to 0–1 and in CSS pixels |
| `flux-size` | Border-box width and height in CSS pixels |
| `flux-visible` | Current geometric viewport intersection, 0/1 |
| `flux-first-visible` | First-intersection history, 0/1 |
| `flux-range` | Range value normalised across min/max |
| `flux-select` | Numeric selected option value |
| `flux-color` | Selected colour |
| `flux-field` | Length, validity, character budget, and interaction history |
| `flux-form` | Valid/invalid field counts and validity ratio |
| `flux-palette` | Image/video colours and temperature |
| `flux-truncated` | Content clipping on either axis |
| `flux-time` | Local seconds, minutes, twelve-hour time, and clock-hand scalars |
| `flux-date` | Calendar values, localised names, and year/month/week/day progress |

See [[Time and date]] for the clock and calendar reference, including the `--flux-day-scalar` name.

These directives expose properties on their declaring element. They can be combined with existing request and update directives. `(flux-pointer,flux-size@footer > .preview, #summary)` also copies the named sources' properties to all matching destinations. See [[CSS properties]] for each property's exact name, defaults, and lifecycle.

### `data-flux` on a `<form>`

Shorthand for an automatic Flux container. Flux listens for the form's `submit` event, submits it in the background, and registers the form as an outer update target.

```html
<form method="post" data-flux>
	<button name="do" value="save">Save</button>
</form>
```

When the response contains the matching form, Flux replaces the current form with the one from the response.

### `data-flux` on an `<a>`

Shorthand for `data-flux="link"`.

```html
<a href="/next-page" data-flux>Next page</a>
```

### `data-flux` on a `<button>`

Shorthand for `data-flux="submit"`.

```html
<button name="do" value="save" data-flux>Save</button>
```

### `data-flux="update"` and `data-flux="update-outer"`

Replace the whole element with the matching element from the returned HTML document.

### `data-flux="update-inner"`

Keep the element itself, but replace its contents with the matching element's contents from the returned document.

### `data-flux="update-link"`

Apply an outer replacement only for Flux link navigation.

### `data-flux="update-link-inner"`

Apply an inner replacement only for Flux link navigation.

### `data-flux="live"` and `data-flux="live-outer"`

Poll the current page URL and replace the whole element on each refresh.

Live targets can also be refreshed early from another Flux response, such as a form submission, when that response already contains the matching live element.

### `data-flux="live-inner"`

Poll the current page URL and replace only the contents of the element.

Like `live`, this can also update early from another Flux response.

### `data-flux="offline-ready"`

On `html`, enable offline navigation for our public site. Flux registers a service worker, checks the current page in the background, and tries an archive before falling back to crawling internal links. We need to serve the worker file on our own origin first. See [[Offline navigation]] for setup and configuration.

### `data-flux="refresh"`

Mark an element for replacement after an offline page check when `html` has `data-flux-offline-updates="refresh"`. The default mode keeps fresh content for the next visit instead. Matching uses an ID when present, otherwise XPath position, and the matching live element must also declare `refresh`. We can combine this with other commands, such as `data-flux="update refresh"`.

### `data-flux="update-attributes"`

Refresh just the element attributes from the matching element in the returned document.

### `data-flux="submit"`

Attach background submission to the containing `<button>`'s form.

### `data-flux="link"`

Attach background navigation to an anchor element.

### `data-flux="submit-queue"`

On a form, enable background submission with one request at a time. Repeated clicks are ignored. During autosave, one different action can wait for the server-rendered form. Fields are held while a request runs, then restored. A waiting action uses the refreshed fields and tokens and passes normal validation; failed requests cancel it. Combine with `auto` to also replace the form itself: `data-flux="auto submit-queue"`. See [[Submit queue]].

### `data-flux="autosave"`

Attach change-driven background submission to the containing form. This directive must be placed on a `<button>`, and Flux hides that button automatically.

```html
<form method="post">
	<input name="title" />
	<button name="do" value="save" data-flux="autosave">Save</button>
</form>
```

### `data-flux="autocomplete"` and `data-flux="autocomplete-results"`

Put `autocomplete` on a GET form to preview server results while typing. Mark the result region in the response with `autocomplete-results`. Flux inserts that region after the form; pressing Enter still follows the form's normal action. Arrow keys move between the field and result links.

`data-flux-min-length` on the form controls the minimum value length before requesting results (default 3). Use 0 to allow empty searches. See the [search example](https://github.com/PhpGt/Flux/blob/master/examples/components/search.php).

### `data-flux="modal"`

Put `modal` on a server-rendered `<dialog>` to open it as a native modal after Flux inserts it into the page. It also works on the initial page load. An `open` attribute makes the content visible as a non-modal fallback when JavaScript is unavailable.

```html
<div id="selection" data-flux="update-link-inner">
    <dialog open data-flux="modal" aria-labelledby="selection-title">
        <h2 id="selection-title">Selected city</h2>
        <p>London, United Kingdom</p>
        <form method="dialog"><button autofocus>Close</button></form>
    </dialog>
</div>
```

Keep the update region in both the original page and the response. The server decides whether to include the dialog. A `data-flux="link"` result requests that response. The browser manages modal focus, the backdrop and Escape; a `method="dialog"` form closes it without a server request. Reinitialising a dismissed dialog does not reopen it, but a newly rendered replacement does open.

See the [city dialog example](https://github.com/PhpGt/Flux/blob/master/examples/components/city-dialog.php). Dialog styling belongs to the application; this website uses Flair's dialog object.

### `data-flux="drag-order"`

Enhance a server-rendered ordering form into a drag-and-drop control. This directive can be placed either on the sortable item or on the `<form>` inside it.

Flux expects the sortable host to contain a form with:

- an `input` named `order`
- a `button` named `do`

```html
<ul data-flux="update">
	<li data-id="1" data-flux="drag-order">
		<form method="post">
			<input type="hidden" name="id" value="1" />
			<label>
				<span>Move to order</span>
				<input type="number" name="order" />
				<button name="do" value="move">Move</button>
			</label>
		</form>
		<span>one</span>
	</li>
</ul>
```

Flux hides the `order` input, the `do` button, and any containing labels, then adds a `.drag-handle` element. When the item is dropped, Flux writes the zero-based position into `order` and submits the form in the background.

### Moving between lists

Add an input named `parent` to the ordering form and `data-flux-drag-parent` to each destination container. Flux submits the destination's value along with the zero-based order. `data-flux-drag-handle` on the item or its container changes the handle text. See the [board example](https://github.com/PhpGt/Flux/blob/master/examples/components/board.php).

## Offline navigation attributes

These settings belong on `html`, alongside `data-flux="offline-ready"`. Times are whole milliseconds, starting at zero; crawl limits are positive whole numbers. Invalid numeric values use the defaults. See [[Offline navigation]] for examples and the archive format.

| Attribute | Default | Purpose |
| --- | --- | --- |
| `data-flux-offline-updates` | `next-visit` | Keep fresh HTML for the next visit, or use `refresh` to also update marked elements |
| `data-flux-offline-delay` | `2000` | Minimum delay before archive or crawler work |
| `data-flux-offline-refresh-delay` | `2000` | Delay before checking the current page |
| `data-flux-offline-archive` | `offline-bundle.json` within scope | Archive URL |
| `data-flux-offline-archive-interval` | `3600000` | Minimum time between successful imports; `0` checks every visit |
| `data-flux-offline-worker` | `/flux-sw.js` | Worker script URL on our own origin |
| `data-flux-offline-scope` | `/` | Public application path, ending in `/` |
| `data-flux-offline-max-pages` | `200` | Maximum page URLs queued per crawl, including the starting page |
| `data-flux-offline-max-resources` | `1000` | Maximum total URLs queued per crawl, including assets |

### `data-flux-network-status`

Flux maintains this attribute on `html` when we use `offline-ready`; we do not need to set it ourselves. It follows the browser's `navigator.onLine` value, using `online` or `offline`, even when service workers are unavailable. We can select it in CSS with `html[data-flux-network-status="offline"]`, or read `document.documentElement.dataset.fluxNetworkStatus` in JavaScript. An `online` value does not guarantee that our server is reachable.

### `data-flux-offline-ignore`

On an anchor, leave that link out of crawler discovery. A later ordinary visit to the URL can still be cached if it meets the public URL policy. Links with `rel="nofollow"` or `download` are also excluded from discovery.

## Rate and timing attributes

### `data-flux-scroll`

Control how Flux restores scroll positions during link navigation and browser history navigation.

This attribute can be placed on the scrolling element that contains a Flux link:

```html
<section data-flux-scroll="smooth">
	<a href="/reports" data-flux>Reports</a>
</section>
```

Supported values are:

- `auto` - restore scroll positions immediately
- `smooth` - restore scroll positions with smooth browser scrolling
- `preserve` - keep the current scroll position when following a Flux link

Flux uses the nearest `data-flux-scroll` ancestor of the clicked link. On ordinary elements, Flux stores and restores that element's own `scrollTop` and `scrollLeft`. On `<body>` or `<html>`, Flux stores and restores the window scroll position, which gives page-wide behaviour.

Use `data-flux-scroll="preserve"` on a link, or a wrapper around links, for updates such as opening a server-rendered modal:

```html
<a href="?city=2643743" data-flux="link" data-flux-scroll="preserve">London</a>
```

The preserve marker does not define a new scrolling container. Flux uses the nearest ancestor with `auto` or `smooth`, or the window when there is none. It keeps the current coordinates in the new history entry and restores those coordinates after rendering, including any movement caused by focusing inserted content. Other links retain their existing behaviour.

### `data-flux-rate`

Control how often a Flux interaction can happen. On buttons and links it throttles requests, and on live elements it sets the polling interval.

```html
<button data-flux="submit" data-flux-rate="1">Save</button>
<a href="/news" data-flux="link" data-flux-rate="2">Refresh</a>
<time data-flux="live" data-flux-rate="5">12:00:00</time>
```

The values are in seconds.

On live elements, omitting `data-flux-rate` leaves Flux using a one-second interval.

If a live target is refreshed early by another Flux response, Flux treats that as a fresh live update and schedules the next poll from that point.

## Matching rule

If a Flux element has an `id` attribute, the matching `id` of subsequent responses will be used when replacing. However, flux **does not require you to add an `id` to elements** that need replacing. Instead, it records the current element's path through the DOM and looks up the element at that same path in the new document.

> [!IMPORTANT]
> When we return a fresh HTML document from the server, the structure around Flux targets should stay consistent enough for Flux to find the matching element in the same place.

---

If you want the walkthrough version of the docs rather than the reference sheet, go back to [[your first Flux form]] or continue on to [[examples]].

### `data-flux-history`

Set `data-flux-history="false"` on a Flux form, link, or containing element to fetch and render responses without changing the address bar or browser history. Flux uses the nearest attribute, so `data-flux-history="true"` overrides a containing opt-out. History updates remain enabled by default. Link scrolling still follows `data-flux-scroll`.

This applies to Flux requests; ordinary browser navigation is unaffected. Combine `data-flux="autocomplete"`, a `data-flux="submit"` button, and an `update-inner` results target to also submit an autocomplete form in the background when Enter is pressed.
