Autocomplete search is for the common case where a form already has a useful results page, but we want to preview those results while the user types.

The important part is that we still build a normal HTTP form first. Without JavaScript, the browser submits the form and shows the results page. With Flux running, the same form can fetch that results page in the background and lift out the marked results element to display inline in the page.

Autocomplete can easily drift into a bespoke JavaScript search client. Flux keeps it as plain hypermedia instead:

- the form still submits to a real results page
- the server still returns HTML
- the results are still links, buttons, and ordinary elements
- the enhanced behaviour disappears cleanly if JavaScript is unavailable

This makes the autocomplete feel fluid while keeping the website's code simple to reason with.

## Start with a normal search form

```html
<form action="/search/" method="get" data-flux="autocomplete">
	<label>
		<span>Search</span>
		<input name="query" type="search" autocomplete="off" />
	</label>
	<button>Search</button>
</form>
```

The form's `action` is still the real search page. Pressing Enter in the field submits the form normally, so the user can still navigate to `/search/?query=...`.

When Flux enhances the form, it hides the submit button because it is no longer needed for the live autocomplete interaction. The button is still useful in the plain HTML version of the page.

## Mark the results on the search page

On the page returned by `/search/`, mark the element that should be used as the autocomplete result panel:

```html
<section data-flux="autocomplete-results">
	<h2>Search results</h2>
	<ul>
		<li><a href="/docs/forms/">Forms</a></li>
		<li><a href="/docs/links/">Links</a></li>
	</ul>
</section>
```

The response should be a complete HTML document, just like other Flux responses. Flux parses that document, finds `data-flux="autocomplete-results"`, and inserts it directly after the autocomplete form.

If the user keeps typing, Flux replaces the mounted results with the latest response. Older, slower responses are ignored so they cannot overwrite newer results.

## Minimum query length

By default, Flux waits until at least three characters have been entered before fetching results.

```html
<form action="/search/" method="get" data-flux="autocomplete">
	<input name="query" type="search" />
</form>
```

This keeps short, noisy searches from sending a request for every one- or two-letter value.

If a search really should start earlier, set `data-flux-min-length` on the form:

```html
<form action="/search/" method="get" data-flux="autocomplete" data-flux-min-length="2">
	<input name="query" type="search" />
</form>
```

Setting it to `0` allows empty searches.

## Keyboard behaviour

Autocomplete results should contain normal focusable elements, usually links:

```html
<section data-flux="autocomplete-results">
	<ul>
		<li><a href="/docs/your-first-form/">Your first Flux form</a></li>
		<li><a href="/docs/link-navigation/">Link navigation</a></li>
	</ul>
</section>
```

Because they are normal links, users can tab through them and press Enter to follow them.

Flux also maps `ArrowDown` and `ArrowUp` onto the same focus order:

- `ArrowDown` moves to the next focusable item
- `ArrowUp` moves to the previous focusable item

This gives keyboard users the expected autocomplete feel without changing the links into custom widgets.

---

Next up, see [[Drag order]] for another example of Flux hiding plain form controls and replacing them with an enhanced interaction.
