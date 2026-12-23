Before we can use Flux, we need to load it into the browser as an ES module.

## Install from npm

Add the package to the project:

```bash
npm install github:phpgt/Flux
```

If we want a specific release, we can pin the tag:

```bash
npm install "github:phpgt/Flux#v1.2.3"
```

## Import Flux in JavaScript

In most projects, we will import Flux from the main browser entry point:

```js
import "@phpgt/flux";
```

The package exports `src/main.es6`, which creates a `new Flux()` instance immediately. As soon as the script runs, Flux scans the page for any elements with `data-flux`.

## Import Flux directly in HTML

If we are not bundling JavaScript, we can serve the built file directly from `node_modules/@phpgt/flux/dist/flux.js`:

```html
<script type="module" src="/flux.js" defer></script>
```

## Make our site available offline

If we want to opt in to [[Offline navigation]], we also need to serve the built `dist/flux-sw.js` file as `/flux-sw.js` on our own origin, with a JavaScript content type. With npm, we can copy it from `node_modules/@phpgt/flux/dist/flux-sw.js` during deployment.

We then add `data-flux="offline-ready"` to `html`. Flux registers the worker for us. The [[offline navigation]] guide covers HTTPS requirements, archive downloads, crawling and the available settings.

## Turn on debug mode when developing Flux itself

Import the debug entry point before the usual Flux entry point to enable internal logging:

```js
// Add this line before your usual import to enable debug mode.
import "@phpgt/flux/debug";
import "@phpgt/flux";
```

Importing the named `FluxDebug` export alone does not enable logging.

With the debug entry point imported first, Flux logs extra detail to the console while it initialises and reattaches behaviour.

> [!INFO]
> Flux inserts a `<style id="flux-style">` tag when it starts, for minimal hiding/showing of controlled elements. In the browser tests, that is used as the signal that initialisation has completed.

---

Now that the script is loaded, let's build [[your first Flux form]].
