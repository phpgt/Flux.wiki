Live regions let us keep server-rendered HTML fresh by polling the current page URL in the background.

[`examples/components/polling.php`](https://github.com/PhpGt/Flux/blob/master/examples/components/polling.php) shows the pattern with a clock that is rendered on the server and refreshed every five seconds.

If we want pages to appear immediately from a local cache, then check for changes once in the background, we can use [[Offline navigation]]. Its `refresh` command lets us update selected information after that check; `live` is for regions that need repeated polling.

## The simplest live region

```html
<time data-flux="live">12:00:00</time>
```

`data-flux="live"` is shorthand for `data-flux="live-outer"`, so the whole `<time>` element is replaced each time the poll runs.

## Replace only the contents

If we want to keep the container and refresh only its children, we can use `live-inner`:

```html
<div data-flux="live-inner">
	<strong>Waiting for the next refresh...</strong>
</div>
```

## Control the polling rate

Each live element can define its own interval in seconds:

```html
<time data-flux="live" data-flux-rate="5">12:00:00</time>
```

If we omit `data-flux-rate`, Flux uses one second.

## How polling behaves

Flux maintains a single polling scheduler even if there are several live targets on the page. It works out which targets are due, fetches the current document once, then applies updates only to those live targets.

That keeps the behaviour simple:

- one current page URL
- one background fetch per due poll
- multiple live targets refreshed from the same returned document

## Visibility and idle pages

Polling considers live targets that intersect the viewport. If all targets are off-screen, or the tab is hidden, Flux stops its polling timer. When a target becomes visible again, an overdue update uses one request; Flux does not replay missed polling intervals.

A request already in progress may finish. Its response is only passed to the live renderer for targets that are still active at that point. Ordinary form submissions and link requests continue to follow the user's interaction.

Visibility uses IntersectionObserver, including clipping by scrolling containers. It measures geometric intersection, so it does not detect a covering element or zero opacity. Browsers without IntersectionObserver keep polling connected targets while the tab is visible.

See [[Performance]] for the scheduling rules and repeatable browser measurements.

## Live targets can update early

Live regions are not limited to their polling interval. If another Flux interaction already downloads a fresh HTML document, such as a form submission or link navigation, Flux also applies matching live updates from that document.

For example, a chat history might poll every ten seconds:

```html
<ul data-flux="live" data-flux-rate="10">
	<li>Latest message</li>
</ul>
```

If a Flux form on the same page submits a new message and the response contains an updated chat history, Flux uses that response immediately. It would be wasteful to ignore HTML we have already downloaded just because the next scheduled live poll is not due yet.

After using a form or link response this way, Flux also treats the live targets as refreshed, so the next poll is scheduled from that point.

## Not modified responses

Servers may respond to a live poll with `304 Not Modified` when nothing has changed. Flux treats this as a quiet no-op: it does not log an error, it does not try to parse a response body, and it waits until the next scheduled poll.

## Live targets survive page updates

If a larger Flux update replaces a container that contains a live region, Flux reinitialises the new live element and keeps polling.

## What about WebSockets, or Server-Sent Events?

The functionality of `data-flux="live"` is currently poll-only, by design.

The purpose of Flux is to introduce fluid user experience without changing server-side code.

When responses are zipped from the server (any modern web server will automatically zip responses), there is little benefit to streaming individual elements' HTML changes via WebSockets or Server-Sent Events, because for the few bytes that are saved, there has to be one individual socket connection left open per visitor, which requires more effort to scale well.

If there's a demand for any other type of live update, [please open an issue on GitHub](https://github.com/phpgt/Flux/issues) or cast your vote on an already open issue.

---

The remaining directives are smaller but still useful. Next we will cover `autosave`, `submit`, and attribute-only refreshes in [[autosave and background submits]].
