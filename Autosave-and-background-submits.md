By this point we have covered the main interaction patterns. This page fills in the remaining public directives that we use to fine-tune how requests are triggered and how targets are refreshed.

## `data-flux="submit"` on buttons

We have already used this directive in earlier examples, but it is worth stating the rule plainly: `submit` belongs on a `<button>` inside a form.

```html
<form method="post" data-flux="update-inner">
	<input name="title" />
	<button name="do" value="save" data-flux="submit">Save</button>
</form>
```

When clicked, Flux submits the containing form in the background and includes the clicked button's name and value in the `FormData`.

## `data-flux="autosave"` on buttons

Autosave also belongs on a `<button>`, but the behaviour is different:

```html
<form method="post" data-flux="update-inner">
	<label>
		<span>Title</span>
		<input name="title" />
	</label>
	<button name="do" value="save" data-flux="autosave">Save</button>
</form>
```

Flux hides the autosave button with its injected stylesheet, then listens for changes within the form. When a field changes, Flux submits the form automatically using that button's name and value.

This takes our plain HTML save button and converts it to an automatic autosave when JavaScript is running.

## Combining autosave with drag ordering

Autosave can be used inside a draggable card. This is useful for Kanban-style boards where a card can be edited in place and also dragged between columns.

The important part is that this still uses ordinary Flux attributes:

- `data-flux="drag-order"` on the draggable card
- `data-flux` on the card form, so ordinary submits happen in the background
- `data-flux="autosave"` on a hidden save button

```html
<li data-id="1" data-flux="drag-order">
	<form method="post" data-flux>
		<input type="hidden" name="id" value="1" />
		<input type="hidden" name="parent" value="todo" />
		<input type="hidden" name="order" />
		<button name="do" value="move">Move</button>

		<label>
			<span>Card title</span>
			<input name="title" value="Write the tests" />
			<button name="do" value="save" data-flux="autosave">Save</button>
		</label>
	</form>
</li>
```

Flux hides both the autosave button and the drag-order controls when JavaScript is running. Changing `title` submits `do=save`; dragging the card submits `do=move` with the new `order`.

> [!IMPORTANT]
> If the autosave button and move button both use `name="do"`, keep the `value="move"` button first in the form. The drag-order handler uses the first `button[name="do"]` as the move submitter.

The same pattern works for list containers themselves. A column can have an autosaved title form and a hidden `do=move-list` button, while the cards inside the column have their own drag-order forms.

An extra unnamed column can be rendered as a normal autosave form without `data-flux="drag-order"`. It will stay at the end of the board and can become a real sortable column once the server receives a non-empty title.

## Attribute-only refreshes

Sometimes the content of an element doesn't need changing, but the element's attributes do. For that, we can use `update-attributes`:

```html
<button	data-flux="update-attributes" disabled aria-busy="true">Save</button>
```

When Flux processes the returned document, it removes attributes that no longer exist and applies the fresh attribute set from the matching element.

This is useful for state such as:

- `disabled`
- `aria-*`
- `class`
- `data-*`

## Combining directives across the page

It's normal to combine several directives in one interface:

- a button with `submit`
- a wrapper with `update-inner`
- a status badge with `update-attributes`
- a live clock elsewhere on the page

Flux treats each registered target according to the response type it is handling.

---

Next up, use a normal results page to build [[autocomplete search]].
