# Chapter 002: URLs, Browser History, and Web Navigation

## Goals

By the end of this chapter, you will be able to:

- Identify the parts of a URL and describe what each part is for.
- Explain the difference between a path, query string, and fragment.
- Describe browser history entries and Back/Forward navigation.
- Choose which state belongs in a URL and which state belongs elsewhere.
- Explain why an SPA host needs to serve the app for valid nested paths.

## 1. Read a URL

Consider this example:

```text
https://shop.example.com:443/products/42?color=blue&sort=price#reviews
```

| Part | Example | Meaning |
| --- | --- | --- |
| Scheme/protocol | `https` | How the browser communicates |
| Hostname | `shop.example.com` | The site that receives the request |
| Port | `443` | Network port; the default HTTPS port is often omitted |
| Pathname | `/products/42` | The page or resource path |
| Search/query | `?color=blue&sort=price` | Optional key/value data for the page |
| Fragment/hash | `#reviews` | A position or section within the document |

A route usually matches the pathname. The query string and fragment can affect what the page displays, but they are separate URL parts.

## 2. Path, query string, and fragment

Use the **path** to identify the kind of resource or page:

```text
/products
/products/42
/account/settings
```

Use a **query string** for shareable or bookmarkable view options:

```text
/products?category=books&sort=price&page=2
```

Use a **fragment** for a location within a document or a small in-page target:

```text
/guide#installation
```

These are conventions, not strict laws. Choose a URL design that makes a page understandable and can be copied into a message. Avoid putting secrets such as access tokens in paths or query strings: URLs can be saved in browser history, logs, analytics, screenshots, and referrer data.

## 3. Parse a URL with the platform API

The browser's `URL` and `URLSearchParams` APIs handle encoding and decoding safely:

```js
const url = new URL(
  'https://shop.example.com/products?category=books&page=2',
);

console.log(url.pathname); // /products
console.log(url.searchParams.get('category')); // books
console.log(url.searchParams.get('page')); // 2
```

Build query strings with `URLSearchParams` rather than joining values manually:

```js
const params = new URLSearchParams({
  category: 'children books',
  sort: 'price',
});

console.log(params.toString());
// category=children+books&sort=price
```

When using React Router, route parameters and search parameters have router APIs that keep the UI synchronized with navigation. Later chapters cover them. The native URL APIs are still useful for understanding the URL format and for server or browser code.

## 4. Browser history: push, replace, and pop

The browser keeps a session history stack. A simplified example:

```text
Home  ->  Product list  ->  Product 42
```

- **Push:** Add a new location. Back returns to the previous one.
- **Replace:** Replace the current history entry. Back skips the replaced location.
- **Pop:** Move to an existing history entry, as when the user presses Back or Forward.

Use normal links for ordinary user-driven navigation. Programmatic navigation is useful after a successful operation or another event with no link click. Prefer replacement when an intermediate location should not remain in Back history, such as a completed redirect after sign-in. Think about the user's expectation before choosing.

React Router coordinates URL changes with route rendering. Calling `history.pushState` yourself inside a React Router application can desynchronize router state and browser state, so use the router APIs for in-app navigation.

## 5. Full document navigation and SPA navigation

A traditional link can ask the browser to load a new document. An SPA router can intercept an in-app link, update the URL, and render the matching route without requesting a new HTML document for every click.

Even with client-side navigation, the browser may request the current pathname directly when the user:

- Enters `/products/42` into the address bar.
- Refreshes the page while on `/products/42`.
- Opens a bookmark to that URL in a new tab.

The web server or static host must know how to answer that initial request. For an SPA deployment, valid app paths commonly need a fallback to the app's HTML entry document. Without the fallback, clicks inside the app work but refresh can return a server 404. Server-rendered apps instead need a server that can handle the route request.

## 6. Which state belongs in the URL?

Put state in the URL when users should be able to bookmark it, share it, refresh it, or use Back/Forward to revisit it.

Good URL candidates:

- Current product or article ID.
- Search query and filters.
- Sort order and page number.
- A public tab or section that has a stable address.

Usually keep these outside the URL:

- A password or authentication token.
- A temporary tooltip-open flag.
- Unsaved private form text that should not be shared.
- Large objects or binary data.

The URL is not a secure storage area. Query values are user-controlled input; validate them before using them in database queries or server operations.

## 7. A shareable filter example

Suppose a catalog has these filters:

```text
/products?category=books&sort=price&page=2
```

If the user copies this URL, another person can see the same category, sort order, and page. If the filters live only in component state, reloading may reset them and sharing the URL will not preserve the view.

A good filter URL should have predictable defaults. For example, `sort=featured` may be omitted if “featured” is already the default. Make sure unknown values such as `sort=made-up` fall back safely instead of breaking the page.

## 8. Common URL mistakes

### Putting every UI state in the path

Paths should identify resources or route structure. Search filters and pagination commonly fit better in query parameters.

### Treating query parameters as trusted

A user can edit `?page=-999` or `?sort=secret`. Parse and validate every value.

### Using `window.location` for every navigation

Assigning `window.location` usually triggers a document navigation. Use the router's link component for in-app navigation unless a full document load is intended.

### Forgetting deployment fallback behavior

Test a direct refresh on a nested route in the deployed environment, not only clicks from the home page.

## 9. Exercises with answers

### Exercise 1: Identify the parts

For `https://example.com/search?q=router&page=3#results`, identify the path, query parameters, and fragment.

**Answer:** Path: `/search`. Query parameters: `q=router` and `page=3`. Fragment: `results`.

### Exercise 2: Choose a state location

Where should a product's selected sort order go if the user should be able to share the sorted results?

**Answer:** Usually in the query string, such as `/products?sort=price`. Parse and validate the value, and provide a safe default.

### Exercise 3: Back button expectation

The user visits `/products`, opens `/products/42`, then opens `/account`. Which navigation action should ordinarily let Back return to the product detail page?

**Answer:** A push-style navigation for the move to `/account`, because it adds a new history entry. A replace would replace the current detail page entry.

### Exercise 4: Refresh returns 404

Links from `/` to `/about` work, but refreshing `/about` on a static host returns a server 404. What should you inspect?

**Answer:** The host's SPA fallback/rewrite configuration. It should serve the SPA entry document for valid app paths, or the app should use a deployment strategy with a server that handles the route.

## 10. Challenges with answers

### Challenge A: Design a search URL

Create a URL for a book catalog filtered to science books, sorted by newest, on page 4.

**One possible answer:**

```text
/books?category=science&sort=newest&page=4
```

These values should be validated; if `page` is missing or invalid, use a documented default such as page 1.

### Challenge B: Decide push or replace

A user submits a sign-in form successfully. The app redirects from `/sign-in` to `/account`. Should the app typically push or replace the sign-in entry?

**Answer:** Often replace is appropriate so Back does not return the user to a completed sign-in form. The exact experience depends on whether returning to that page is useful for your app.

### Challenge C: Keep a URL safe

A developer puts `?token=abc123` in a private page URL. Name two risks and a safer approach.

**Answer:** The token can appear in browser history, server/proxy logs, analytics, screenshots, and referrer data. Keep credentials out of URLs; use a secure authentication/session mechanism and validate access on the server.

## Key takeaways

- A URL contains distinct parts: origin, path, query string, and fragment.
- Paths commonly identify pages; query strings commonly encode shareable view state.
- Push adds history, replace overwrites the current entry, and pop moves through existing history.
- A direct refresh is a server request, so deploy routing/fallback behavior must support nested paths.
- URLs are public, user-editable input; never place secrets there and validate values before use.

## Further reading

- [React Router: Routing in Declarative mode](https://reactrouter.com/start/declarative/routing)
- [React Router: Navigating](https://reactrouter.com/start/declarative/navigating)
- [React Router: Picking a mode](https://reactrouter.com/start/modes)
- [MDN: URL API](https://developer.mozilla.org/en-US/docs/Web/API/URL)
- [MDN: History API `pushState`](https://developer.mozilla.org/en-US/docs/Web/API/History/pushState)
- [MDN: `popstate` event](https://developer.mozilla.org/en-US/docs/Web/API/Window/popstate_event)
