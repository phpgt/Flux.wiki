Offline navigation lets us make our public pages available before we need them. Once Flux has downloaded a page, we can open it straight away, even without an internet connection.

When we have a connection, Flux checks for fresh HTML in the background. We can keep those changes for the next visit, or also update small, important parts of the page while we are reading it. A photo's like count is a useful example: the photo appears immediately, then its count catches up with the server.

## Make our pages offline-ready

First, we need to serve the built `dist/flux-sw.js` file as `/flux-sw.js` on our own site, with a JavaScript content type. If we are using npm, we can copy it from `node_modules/@phpgt/flux/dist/flux-sw.js` during deployment; the package also exports it as `@phpgt/flux/worker`. When developing Flux itself, `npm run build` builds both the usual browser script and the worker.

We can then opt in on the root element:

```html
<html lang="en" data-flux="offline-ready">
```

We keep loading Flux as described in [[Installing]]. Flux registers the service worker for us, so there is no extra registration code to write.

Service workers need HTTPS, or localhost while we are developing. The worker file must come from our own origin, even if we load the main Flux script from a CDN. We should serve the worker without long-lived HTTP caching so browsers can pick up new versions. If our application already has a service worker for this scope, we need to integrate the Flux worker's handlers with it rather than register a competing worker.

## What happens after the page loads?

By default, Flux waits two seconds after the window loads, then checks the current page against the server and saves the fresh HTML for our next visit. It then tries to download `/offline-bundle.json`, an archive containing our public pages and their assets.

If the archive is unavailable or invalid, Flux starts following internal links and downloading the pages it finds. This is called crawling or spidering the site. The first page appears normally throughout: rendering never waits for the archive or crawler.

After that, the worker serves eligible cached GET requests immediately. Requests for pages or assets we have not downloaded yet go to the network as usual. A page rendered through Flux also schedules a fresh check. If we start another interaction before a check finishes, its response will not update the page we have moved on to.

We can use this with ordinary links as well as `data-flux="link"`. Flux form requests and recurring `live` polls still go to the server.

## Keep changes for our next visit

The default update mode is `next-visit`. Flux saves the fresh page without changing what we are currently looking at. Our reading position, scroll position and unfinished form input stay as they are.

We can make this choice explicit:

```html
<html data-flux="offline-ready" data-flux-offline-updates="next-visit">
```

## Refresh important information straight away

Sometimes we want a small part of the page to catch up immediately. We can choose the `refresh` mode on `html`, then mark those elements with `refresh`:

```html
<html data-flux="offline-ready" data-flux-offline-updates="refresh">
	<!-- Our usual page content goes here. -->
	<output data-flux="refresh">128 likes</output>
</html>
```

Only the marked elements update on screen. Flux still saves the whole fresh page for our next visit, whichever display mode we choose.

Matching follows the same rules as [[Updating part of the page]]: Flux uses an element's `id` when it has one, otherwise its XPath position in the document. We do not need to add IDs to every refresh element, but they are useful when elements can move or new items can be inserted. The corresponding element in the fresh HTML must also declare `refresh`. Missing, unmarked and unchanged elements are left alone.

Flux matches all the elements before replacing any of them, so updating one sibling does not change the XPath used to find the next. Replacements use the usual Flux behaviour for preserving focus and initialising new elements. Keeping our refresh regions small helps us leave the rest of the page undisturbed.

We can combine commands with spaces, just as we can elsewhere in Flux:

```html
<output data-flux="update refresh">128 likes</output>
```

This element can update after an ordinary Flux interaction and after an offline page check. On `html`, we could combine `offline-ready` with a CSS source, such as `data-flux="offline-ready flux-scroll"`. Each command keeps its usual element requirements.

The offline check runs once after a page is rendered. If we need repeated updates, [[Live updates]] explains how to use `data-flux="live"` instead.

## Respond to our connection status

With `offline-ready` enabled, Flux automatically adds `data-flux-network-status` to `html`. Its value is `online` or `offline`, following the browser's network status. We do not need to write this attribute ourselves.

We can use it in CSS:

```css
html[data-flux-network-status="offline"] .requires-network {
	opacity: 0.5;
}
```

Or read it in JavaScript:

```js
const offline = document.documentElement.dataset.fluxNetworkStatus === "offline";
```

Flux sets the value as soon as it initialises and updates it on the browser's `online` and `offline` events. It also restores the attribute after Flux renders or the browser restores a page from its back/forward cache. This works even when service workers are unavailable.

The value reflects `navigator.onLine`. It tells us about the browser's connectivity, rather than whether a particular server is reachable.

## Adjust the defaults

We can put these attributes on `html`, keeping the settings consistent across the pages in our application. Times are whole milliseconds, starting at zero. Crawl limits are positive whole numbers. Invalid numeric values fall back to the defaults.

| Attribute | Default | What it controls |
| --- | --- | --- |
| `data-flux-offline-updates` | `next-visit` | Keep changes for the next visit, or also update marked elements with `refresh` |
| `data-flux-offline-delay` | `2000` | Minimum delay before downloading an archive or crawling |
| `data-flux-offline-refresh-delay` | `2000` | Delay before checking the current page |
| `data-flux-offline-archive` | `offline-bundle.json` within the scope | Where to download our archive |
| `data-flux-offline-archive-interval` | `3600000` | Minimum time between successful archive imports; `0` checks on every visit |
| `data-flux-offline-worker` | `/flux-sw.js` | Where we serve the worker script |
| `data-flux-offline-scope` | `/` | Our public application path, ending in `/` |
| `data-flux-offline-max-pages` | `200` | Maximum page URLs queued per crawl, including the starting page |
| `data-flux-offline-max-resources` | `1000` | Maximum total URLs queued per crawl, including pages and assets |

Archive downloading waits for both its minimum delay and the current page check to finish. For example, setting the archive delay to five seconds lets our page settle before we download the rest of the site.

For an application in a subdirectory, we can keep its worker and assets together:

```html
<html data-flux="offline-ready"
	data-flux-offline-scope="/guide/"
	data-flux-offline-worker="/guide/flux-sw.js"
	data-flux-offline-archive="/guide/offline-bundle.json"
	data-flux-offline-delay="5000">
```

The worker belongs at or above the scope directory. Serving it from a deeper directory requires an appropriate `Service-Worker-Allowed` response header. Our page assets need to be inside the configured scope too; Flux does not crawl or cache other origins or application paths.

## Prepare an archive on our server

An archive gives us a way to download our whole public site in one background request. We can prepare it in a server cron task and serve it with gzip or Brotli HTTP compression.

Flux reads JSON snapshots with base64-encoded response bodies. This keeps binary assets intact without needing a ZIP decoder in the browser. ZIP files are not supported, and Flux does not install or schedule the server task for us.

```json
{
	"version": "deployment-42",
	"generatedAt": 1790000000000,
	"entries": [
		{"url": "/", "contentType": "text/html; charset=utf-8", "body": "PCFkb2N0eXBlIGh0bWw+"},
		{"url": "/old-page", "redirect": "/new-page"}
	]
}
```

Each `body` contains the base64-encoded bytes of a response, including HTML responses. `generatedAt` is the time the build started, as Unix milliseconds, and `version` identifies the snapshot. The example's homepage body is only a doctype; our actual entries should contain the complete HTML and assets.

We should include pages, stylesheets, scripts, images and fonts, then publish the completed file atomically so a browser cannot download half a build. Entry URLs and redirect destinations follow the same public URL policy as the crawler. Flux rejects duplicate URLs, redirect cycles, malformed base64, empty archives and archives with more than 10,000 entries before writing any entries.

This is the snapshot format used by the `www.php.gt` site's `StaticBundler`. Additional metadata such as `appBuild` is ignored; our server task is responsible for publishing a consistent snapshot for the current deployment.

Imports run inside the worker, so they can continue after we navigate away. Tabs share an import that is already running. A successful import records its check time, while a failed import can be retried on a later visit. If a live page response is newer than an archive entry, Flux keeps that newer response.

Storage errors can leave a partial import, but Flux does not mark it as complete. Browsers may also stop long background tasks or clear local storage, so offline availability depends on what has finished downloading and remains stored.

## How the crawler finds pages and assets

Without an archive, Flux follows ordinary same-origin links and discovers script and media sources, stylesheets, image `srcset` candidates, CSS `url()` references and quoted CSS imports. It respects `base[href]` and redirects. Requests run one at a time so we do not overwhelm a small server.

We can leave a link out of discovery with `data-flux-offline-ignore`:

```html
<a href="/large-download" data-flux-offline-ignore>Download the full collection</a>
```

Links with `rel="nofollow"` or `download` are also left out. These choices affect discovery; a later ordinary visit to an eligible public URL can still be cached.

The crawler runs in the page, so closing or leaving the document interrupts discovery. Another visit can start a new crawl within the configured limits, and pages already stored stay available. A successful archive import skips crawling. Browsers using Data Saver skip bulk downloads, and offline browsers wait for an online event before checking again.

Pages that have no incoming links, and assets loaded through JavaScript module imports or script-created URLs, may need an archive entry or a prior visit. Crawling cannot guarantee that it will find every page; an archive is the more reliable choice when we want a complete site snapshot.

## Choose what belongs in the cache

Offline navigation is intended for public content that is safe to fetch. Flux excludes non-GET requests, query strings, API/search/login/logout paths, range requests, requests with an Authorization header, and responses marked `Cache-Control: private` or `no-store`. Query-string URLs are excluded from archives too. External assets are not available offline through Flux.

Same-origin requests still send cookies, so our server needs to mark personal responses as private or no-store. Actions that change data should use forms with POST rather than GET links. Archive entries are trusted public snapshots without individual cache policies, so we should keep authenticated content out of the archive.

Each scope uses a cache named `flux-offline-v1:<absolute scope URL>`. Flux leaves unrelated caches alone. Cached content persists between visits: removing `offline-ready` from our HTML does not unregister an installed worker. If we retire the feature, we need to unregister the Flux worker and delete its named cache through browser storage tools, or deploy a worker retirement script.

---

For the complete attribute reference, see [[List of flux attributes]]. For regions that need to keep polling while we are on the page, see [[Live updates]].
