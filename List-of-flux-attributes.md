This page is the reference sheet for every public Flux directive and attribute. The rest of the guide introduces them gradually, but it's useful to have them listed here in one place.

## `data-flux`

### `data-flux` on a `<form>`

Shorthand for an automatic Flux container. Flux listens for the form's `submit` event and submits it in the background.

```html
<form method="post" data-flux>
	<button name="do" value="save">Save</button>
</form>
```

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

### `data-flux="live-inner"`

Poll the current page URL and replace only the contents of the element.

### `data-flux="update-attributes"`

Refresh just the element attributes from the matching element in the returned document.

### `data-flux="submit"`

Attach background submission to the containing `<button>`'s form.

### `data-flux="link"`

Attach background navigation to an anchor element.

### `data-flux="autosave"`

Attach change-driven background submission to the containing form. This directive must be placed on a `<button>`, and Flux hides that button automatically.

```html
<form method="post">
	<input name="title" />
	<button name="do" value="save" data-flux="autosave">Save</button>
</form>
```

### `data-flux="autocomplete"`

Enhance a normal search form so it fetches its `action` page in the background while the user types. This directive belongs on a `<form>`.

```html
<form action="/search/" method="get" data-flux="autocomplete">
	<input name="query" type="search" />
	<button>Search</button>
</form>
```

Flux hides submit controls in the enhanced version, waits for at least three characters by default, then submits the form data in the background without pushing a new history entry. A real form submit still works normally.

### `data-flux="autocomplete-results"`

Mark the element on the results page that should be inserted after an autocomplete form.

```html
<section data-flux="autocomplete-results">
	<ul>
		<li><a href="/docs/forms/">Forms</a></li>
	</ul>
</section>
```

The response should still be a complete HTML document. Flux extracts the marked element from that document and mounts it beside the form.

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

### `data-flux-drag-parent`

Mark a parent container as a valid destination for `data-flux="drag-order"` items. This is what allows Kanban-style movement between columns.

```html
<ul data-flux-drag-parent="todo">
	<li data-flux="drag-order">
		<form method="post">
			<input type="hidden" name="parent" value="todo" />
			<input type="hidden" name="order" />
			<button name="do" value="move">Move</button>
		</form>
	</li>
</ul>
```

If the dragged form contains an input named `parent`, Flux fills it with the destination container's `data-flux-drag-parent` value before submitting. The `order` input is still filled with the zero-based position within that destination parent.

Children without `data-flux="drag-order"` are ignored for ordering. They can be used for fixed controls such as a permanent "new card" form at the end of a Kanban column.

Drag-order can be nested. For example, a board can use `data-flux-drag-parent="columns"` to sort list containers, and each list can use its own `data-flux-drag-parent` value to sort cards. Flux uses horizontal ordering when sortable siblings are laid out side by side, and vertical ordering for normal lists.

### `data-flux-drag-handle`

Set the generated drag handle text. Flux writes this value into the handle's `data-flux-title` attribute, which is displayed by Flux's injected stylesheet.

```html
<ul data-flux-drag-handle="Move card">
	<li data-flux="drag-order">
		<form method="post">
			<input name="order" />
			<button name="do" value="move">Move</button>
		</form>
	</li>
</ul>
```

The attribute can be placed on the draggable item or its parent container. If both are present, the draggable item's value is used. If neither is present, Flux uses `Drag`.

## Rate and timing attributes

### `data-flux-rate`

Control how often a Flux interaction can happen. On buttons and links it throttles requests, and on live elements it sets the polling interval.

```html
<button data-flux="submit" data-flux-rate="1">Save</button>
<a href="/news" data-flux="link" data-flux-rate="2">Refresh</a>
<time data-flux="live" data-flux-rate="5">12:00:00</time>
```

The values are in seconds.

On live elements, omitting `data-flux-rate` leaves Flux using a one-second interval.

### `data-flux-min-length`

Set the minimum number of characters required before an autocomplete form fetches results.

```html
<form action="/search/" method="get" data-flux="autocomplete" data-flux-min-length="2">
	<input name="query" type="search" />
</form>
```

If omitted, autocomplete forms use a minimum length of `3`.

## Matching rule

If a Flux element has an `id` attribute, the matching `id` of subsequent responses will be used when replacing. However, flux **does not require you to add an `id` to elements** that need replacing. Instead, it records the current element's path through the DOM and looks up the element at that same path in the new document.

> [!IMPORTANT]
> When we return a fresh HTML document from the server, the structure around Flux targets should stay consistent enough for Flux to find the matching element in the same place.

---

If you want the walkthrough version of the docs rather than the reference sheet, go back to [[your first Flux form]] or continue on to [[examples]].
