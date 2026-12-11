# Chapter 010: Location, Navigation State, and Browser History

## What you will learn

React Router keeps track of the current location and coordinates with the browser's history. Understanding this gives you useful tools for small UI details, analytics, return links, and predictable back/forward behavior.

This chapter covers:

- The parts of a router location: `pathname`, `search`, `hash`, `state`, and `key`.
- Reading the current location with `useLocation`.
- How `PUSH`, `REPLACE`, and `POP` describe history movement.
- Passing temporary state during a link navigation.
- Why location state is not a replacement for a URL or server data.

## 1. What is a location?

A location describes one entry in the navigation history. It contains the URL pieces and may carry client-side state.

For this URL:

```text
/products/42?tab=reviews#top
```

the location includes:

| Property | Example | Meaning |
| --- | --- | --- |
| `pathname` | `/products/42` | The path portion |
| `search` | `?tab=reviews` | Query string, including `?` |
| `hash` | `#top` | Fragment, including `#` |
| `state` | any app-provided value | Extra client-side navigation data |
| `key` | router-generated string | Identifies this history entry |

The `location` returned by React Router is not just `window.location`; it also includes router-managed state and an entry key.

## 2. Read the current location with `useLocation`

`useLocation` returns the current router location. The hook must be called by a component rendered under a router.

```jsx
import { useLocation } from "react-router";

function CurrentPageInfo() {
  const location = useLocation();

  return (
    <aside>
      <p>Path: {location.pathname}</p>
      <p>Search: {location.search || "(none)"}</p>
      <p>Hash: {location.hash || "(none)"}</p>
    </aside>
  );
}
```

Use the right hook for each URL part: `useParams` for matched dynamic path segments, `useSearchParams` for query values, and `useLocation` when you need the whole current location or want to react to a location change.

## 3. Run an effect when navigation changes

A common use is sending page-view information to an analytics system. Side effects belong in `useEffect`, not directly in the component body, because the component can render for reasons other than navigation.

```jsx
import { useEffect } from "react";
import { useLocation } from "react-router";

function PageViewTracker() {
  const location = useLocation();

  useEffect(() => {
    // Replace this with your analytics provider's page-view call.
    console.info("Page view:", location.pathname + location.search);
  }, [location]);

  return null;
}
```

Render the tracker once inside the router, often near the top of the route tree:

```jsx
<BrowserRouter>
  <PageViewTracker />
  <AppRoutes />
</BrowserRouter>
```

In a real application, avoid logging private query values or personal information to analytics unless you have an appropriate privacy and data-handling plan.

## 4. Browser history: push, replace, and pop

Imagine your history entries are `Home → Products → Product 42`.

- **PUSH** adds a new entry. A normal `<Link>` navigation usually pushes. The Back button can return to the previous entry.
- **REPLACE** replaces the current entry. The Back button will skip the replaced entry.
- **POP** means the user moved to an existing history entry, commonly using Back or Forward. It is also the initial navigation action in many router setups.

React Router offers `useNavigationType()` to read the action associated with the current location:

```jsx
import { useNavigationType } from "react-router";

function NavigationDebugInfo() {
  const action = useNavigationType();
  return <small>History action: {action}</small>;
}
```

The returned value is one of `"POP"`, `"PUSH"`, or `"REPLACE"`. You rarely need to build your application around this value, but it can help explain browser history behavior or support a carefully designed transition.

You can ask a link to replace the current entry:

```jsx
<Link to="/dashboard" replace>
  Open dashboard without keeping this page in history
</Link>
```

Use `replace` for cases such as correcting an obsolete URL or avoiding an unwanted intermediate entry. Do not use it for every link; users expect Back to return to the page they came from.

## 5. Pass location state with a link

Sometimes the destination needs small context that does not need to be part of a shareable URL. A link can attach state to the next location:

```jsx
import { Link } from "react-router";

function ProductCard({ product }) {
  return (
    <Link
      to={`/products/${product.id}`}
      state={{ from: "catalog", returnTo: "/products" }}
    >
      View {product.name}
    </Link>
  );
}
```

The destination reads that state from `useLocation()`:

```jsx
import { useLocation } from "react-router";

function ProductPage() {
  const location = useLocation();
  const cameFromCatalog = location.state?.from === "catalog";

  return (
    <main>
      <h1>Product details</h1>
      {cameFromCatalog && <p>You opened this product from the catalog.</p>}
    </main>
  );
}
```

The optional chaining `?.` matters: someone may open `/products/42` directly, so there may be no location state. Always make the destination work without it.

Location state is stored in browser history state. React Router's documentation notes that it is not available on the server. It is useful for client-side hints such as where the user came from, but it should not be required to render the page correctly.

### A common pattern: open a preview, then return

```jsx
function ProductCard({ product }) {
  return (
    <Link
      to={`/products/${product.id}`}
      state={{ returnTo: "/products" }}
    >
      {product.name}
    </Link>
  );
}

function ProductPage() {
  const location = useLocation();
  const returnTo = location.state?.returnTo ?? "/products";

  return <Link to={returnTo}>Back to products</Link>;
}
```

This preserves a simple return destination when the page is opened from the list. A production app should only navigate to trusted in-app destinations; do not blindly redirect to arbitrary user-provided external URLs.

## 6. Location state is not the URL

Use location state for temporary context. Use the URL when the information should be shareable, bookmarkable, or survive opening the destination in a new tab.

| Need | Better place |
| --- | --- |
| Product ID | Path parameter, such as `/products/42` |
| Search term or sort order | Query string, such as `?q=lamp&sort=price` |
| Section within a document | Hash, such as `#reviews` |
| Optional client hint like “opened from catalog” | Location state |
| Canonical product data | Loader/API/server data, not location state |

Never put passwords, access tokens, or other secrets in location state. It is browser-side state, not a secure vault. Also avoid placing large objects there; pass an identifier in the URL and load the canonical data at the destination.

## 7. The location key

Each location has a `key` that identifies a history entry. The first location commonly has the key `"default"`; later locations receive generated keys. This can help coordinate per-entry state with an external storage mechanism, but most beginner apps do not need to use it directly.

```jsx
const location = useLocation();
console.log(location.key);
```

Do not treat the key as a product ID or stable permanent identifier. It represents a navigation history entry, not the underlying resource.

## 8. Common mistakes

| Mistake | Why it is a problem | Better approach |
| --- | --- | --- |
| Using `window.location` for every router task | It misses router-specific state and can cause full-page navigation if assigned. | Use `useLocation`, `Link`, and router navigation APIs. |
| Assuming `location.state` always exists | A direct visit or refresh may have no state. | Use optional chaining and a fallback. |
| Storing required page data only in location state | A shared URL or server render cannot rely on that client-only hint. | Put identifiers in the URL and load data from a canonical source. |
| Putting secrets in location state | Browser history state is not a secure secret store. | Keep secrets server-side or in an appropriate secure mechanism. |
| Replacing every history entry | Back navigation becomes confusing. | Use `replace` only when removing the current intermediate URL is intentional. |
| Sending all query data to analytics | URLs can contain sensitive or identifying information. | Collect only approved, necessary data. |

## 9. Practice exercises

### Exercise 1: Read the URL parts

For `/search?q=router#results`, what are `pathname`, `search`, and `hash`?

**Answer:** `pathname` is `/search`, `search` is `?q=router`, and `hash` is `#results`.

### Exercise 2: Choose `PUSH` or `REPLACE`

The user clicks a link from a list to a detail page and expects Back to return to the list. Should the app push or replace?

**Answer:** Push (the normal `<Link>` behavior) so Back returns to the list.

### Exercise 3: Direct visit safety

Why should a page read `location.state?.from` instead of `location.state.from`?

**Answer:** Direct visits and some refresh/navigation paths may provide no state, so `location.state` can be `null` or `undefined`. Optional chaining avoids a runtime error.

### Exercise 4: Put data in the right place

Where should a filterable search phrase go if the user should be able to bookmark it? Where can an optional “opened from carousel” hint go?

**Answer:** Put the search phrase in the query string. The optional carousel hint can go in location state.

### Exercise 5: Interpret navigation type

The user clicks a normal link, then presses Back. Which navigation types are commonly observed?

**Answer:** The link typically creates a `PUSH`; returning with Back is a `POP`.

## 10. Coding challenge: a safe return link

Build a list page linking to `/articles/:articleId`. Pass a `returnTo` hint in state. On the detail page, show “Back to articles” using that hint when present, and use `/articles` when the user arrived directly.

### One possible solution

```jsx
import { Link, useLocation, useParams } from "react-router";

const articles = [
  { id: "history", title: "A Short History of URLs" },
  { id: "routing", title: "Why Client-Side Routing Helps" },
];

function ArticleList() {
  return (
    <main>
      <h1>Articles</h1>
      <ul>
        {articles.map((article) => (
          <li key={article.id}>
            <Link
              to={`/articles/${article.id}`}
              state={{ returnTo: "/articles" }}
            >
              {article.title}
            </Link>
          </li>
        ))}
      </ul>
    </main>
  );
}

function ArticleDetails() {
  const { articleId } = useParams();
  const location = useLocation();
  const article = articles.find((item) => item.id === articleId);
  const returnTo = location.state?.returnTo ?? "/articles";

  if (!article) {
    return (
      <main>
        <h1>Article not found</h1>
        <Link to={returnTo}>Back to articles</Link>
      </main>
    );
  }

  return (
    <main>
      <h1>{article.title}</h1>
      <p>Article key: {article.id}</p>
      <Link to={returnTo}>Back to articles</Link>
    </main>
  );
}
```

Add the two routes in your app and test all three cases: navigate from the list, open a detail URL directly, and try an unknown article ID. The page should remain usable in every case.

## Chapter checklist

- [ ] I can name the main properties of a router location.
- [ ] I know `PUSH`, `REPLACE`, and `POP` describe history actions.
- [ ] I can pass a nonessential hint through link state and read it safely.
- [ ] I know URL state should hold information that needs to be shareable.
- [ ] I never rely on location state for secrets or required canonical data.

## Further reading

- [React Router: `useLocation`](https://reactrouter.com/api/hooks/useLocation)
- [React Router: `useNavigationType`](https://reactrouter.com/api/hooks/useNavigationType)
- [React Router: location state on links](https://reactrouter.com/api/components/Link)
