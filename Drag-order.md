An HTML list of items could have an HTML form containing an `order` input to reorder the list. Flux can automatically convert this server-rendered form into a drag-and-drop list that works on touch or pointer devices.

The server remains responsible for storing and rendering the order. Flux only provides the browser interaction: it hides the manual order controls, adds a drag handle, moves the item in the DOM while dragging, and submits the existing form in the background when the item is dropped.

## Server-side contract

Each sortable item should contain:

- `data-flux="drag-order"` on the sortable item
- a form inside the sortable item
- an input named `order`
- a submit button

The `order` input uses a zero-based position. If the user drags an item to the first position, Flux submits `order=0`; if they drag it to the fourth position, Flux submits `order=3`.

```html
<ul data-flux="update">
	<li data-flux="drag-order">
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

Without JavaScript, the user can type a zero-based number into the `order` input and press the button. With Flux running, those controls are hidden and replaced with a `.drag-handle` element inside the form, while the sortable host element is what actually moves in the DOM.

## Custom handle text

Flux sets the generated handle's `data-flux-title` to `Drag` by default. The injected stylesheet displays that value as the handle text.

Use `data-flux-drag-handle` to provide different text:

```html
<ul data-flux-drag-handle="Move">
	<li data-flux="drag-order">
		<form method="post">
			<input name="order" />
			<button name="do" value="move">Move</button>
		</form>
	</li>
</ul>
```

The attribute can be placed on the draggable item itself or on its parent container. The item value wins when both are present.

## Ordering across parent containers

For interfaces like Kanban boards, add `data-flux-drag-parent` to each drop container. The value should identify the parent column on the server.

```html
<div class="kanban-board" data-flux="update">
	<ul data-flux-drag-parent="todo" data-flux-drag-handle="Move card">
		<li data-id="1" data-flux="drag-order">
			<form method="post">
				<input type="hidden" name="id" value="1" />
				<input type="hidden" name="parent" value="todo" />
				<input type="hidden" name="order" />
				<button name="do" value="move">Move</button>
			</form>
			<span>Write the tests</span>
		</li>
	</ul>

	<ul data-flux-drag-parent="doing">
		<li class="kanban-card-new">
			<form method="post">
				<input type="hidden" name="parent" value="doing" />
				<input name="title" placeholder="New card" />
				<button name="do" value="save">Save</button>
			</form>
		</li>
	</ul>
</div>
```

When a dragged item is dropped into another parent container, Flux writes:

- `order`: the zero-based position within the new parent
- `parent`: the destination container's `data-flux-drag-parent` value

The `parent` input is optional. If it is not present, Flux behaves like a single-list reorder.

Non-sortable children can live inside a drag parent. In the example above, `.kanban-card-new` is not draggable because it does not have `data-flux="drag-order"`. Flux keeps draggable cards before these non-sortable controls while dragging and still allows empty parents to receive dropped cards.

## Sorting parent containers too

The same directive can be used one level higher. A Kanban board can sort the column containers, while each column sorts its own cards:

```html
<div class="kanban-board" data-flux="update" data-flux-drag-parent="columns">
	<section data-id="todo" data-flux="drag-order">
		<form method="post" data-flux>
			<input type="hidden" name="column" value="todo" />
			<input type="hidden" name="order" />
			<button name="do" value="move-list">Move list</button>

			<label>
				<input name="title" value="To do" />
				<button name="do" value="save-list" data-flux="autosave">Save</button>
			</label>
		</form>

		<ul data-flux-drag-parent="todo">
			<!-- draggable cards -->
		</ul>
	</section>

	<section>
		<form method="post" data-flux>
			<label>
				<input name="title" placeholder="New list" />
				<button name="do" value="save-list" data-flux="autosave">Save</button>
			</label>
		</form>
	</section>
</div>
```

The unnamed list at the end is not draggable because it does not have `data-flux="drag-order"`. The server can render this extra form every time and only create a real column when a non-empty title is autosaved.

Flux compares horizontal pointer movement when sortable siblings are laid out side by side, so the same `order` field works for horizontal columns and vertical cards.

## PHP example

The server should treat the submitted order as the source of truth:

```php
$doAction = $_POST["do"] ?? null;
$id = filter_input(INPUT_POST, "id", FILTER_VALIDATE_INT);
$newOrder = filter_input(INPUT_POST, "order", FILTER_VALIDATE_INT);

if($doAction === "move" && isset($items[$id])) {
	$index = array_search($id, $order, true);

	unset($order[$index]);
	$order = array_values($order);

	$newOrder = max(0, min(count($items) - 1, $newOrder ?? 0));
	array_splice($order, $newOrder, 0, [$id]);

	$_SESSION["drag-order"] = $order;

	header("Location: $_SERVER[SCRIPT_NAME]");
	exit;
}
```

The full working version is in [example/06-drag-order.php](https://github.com/PhpGt/Flux/blob/master/example/06-drag-order.php).

For a cross-parent example with editable cards and a permanent "new card" row in each column, see [example/07-kanban.php](https://github.com/PhpGt/Flux/blob/master/example/07-kanban.php).

## Page updates

Add an update target around the list:

```html
<ul class="drag-drop" data-flux="update">
	<!-- sortable items -->
</ul>
```

Flux moves the dragged item immediately for responsiveness, then submits the form. The returned HTML document refreshes the list from the server-rendered order.

## Floating preview

While dragging, Flux keeps the real item in the list as an invisible placeholder and moves a floating clone under the pointer. The clone copies computed styles from the original item and its children, including `::before` and `::after` pseudo-elements where the browser exposes them, so icon-only handles and generated labels keep their appearance while dragging.

## Touch support

`drag-order` works with mouse, pen, and touch input. Touch dragging uses Pointer Events and tracks movement on the document while a drag is active, so the drag keeps working even when the finger moves away from the handle.

---

To keep users from firing repeated requests too quickly, we can add throttling with [[rate limiting]].
