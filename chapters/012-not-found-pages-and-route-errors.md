# Chapter 012: Not-Found Pages and Route Errors

## What you will learn

When a visitor enters a URL your app does not recognize, they should see a helpful page rather than an empty screen. This chapter introduces catch-all routes and separates two different problems:

1. **No route matches the URL** — for example, `/unknown-page`.
2. **A route matches, but the requested record is missing** — for example, `/products/999` when that product does not exist.

You will build a not-found page, add a catch-all route, handle missing records, and preview how Data/Framework route error boundaries differ.

## 1. A route not found is not the same as a missing record

Suppose your app has a route pattern `/products/:productId`. The URL `/products/999` still matches that route pattern. If product `999` is absent from the database, the route exists but its resource does not.

By contrast, `/somewhere/else` may not match any route at all. The app needs a fallback route to render a not-found page.

| Situation | Example | Typical response |
| --- | --- | --- |
| No route pattern matches | `/made-up-page` | Catch-all 404 page |
| Route matches, record absent | `/products/999` | Record-specific not-found state or route 404 |
| Code or data operation fails | API/server error | Error boundary or error UI |

These distinctions help you show the right message and debug the right layer.

## 2. Make a helpful not-found component

A good not-found page tells visitors what happened and helps them recover:

```jsx
import { Link } from "react-router";

function NotFoundPage() {
  return (
    <main>
      <h1>Page not found</h1>
      <p>We could not find a page at this address.</p>
      <p>
        Check the URL or return to the <Link to="/">home page</Link>.
      </p>
    </main>
  );
}
```

Use a regular React Router `<Link>` so returning home does not require a full browser reload.

## 3. Add a catch-all route

In Declarative mode, a route with `path="*"` can match paths that did not match a more specific route. Put the fallback alongside your other top-level routes:

```jsx
import { BrowserRouter, Routes, Route } from "react-router";

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<HomePage />} />
        <Route path="/about" element={<AboutPage />} />
        <Route path="/products/:productId" element={<ProductPage />} />
        <Route path="*" element={<NotFoundPage />} />
      </Routes>
    </BrowserRouter>
  );
}
```

React Router ranks route patterns, so the catch-all does not simply win because it appears last. Writing it last is still a useful convention because it makes the fallback easy for a reader to find.

Now `/made-up-page` renders the not-found UI. A wildcard route can also match nested path segments. If you create a splat route such as `files/*`, its `*` parameter contains the remaining path; that is useful for file viewers but is a different purpose from a generic 404 page.

## 4. Handle a missing record inside its detail route

The route `/products/:productId` may match even when the data lookup fails. Check the lookup result:

```jsx
import { Link, useParams } from "react-router";

const products = [
  { id: "10", name: "Notebook" },
  { id: "20", name: "Desk lamp" },
];

function ProductPage() {
  const { productId } = useParams();
  const product = products.find((item) => item.id === productId);

  if (!product) {
    return (
      <main>
        <h1>Product not found</h1>
        <p>There is no product with ID {productId}.</p>
        <Link to="/products">Browse products</Link>
      </main>
    );
  }

  return <h1>{product.name}</h1>;
}
```

If your app does not have a `/products` listing route yet, point the recovery link to a route that exists, such as `/`.

## 5. A simple not-found route tree

Here is a complete small example:

```jsx
import { BrowserRouter, Routes, Route, Link, useParams } from "react-router";

const products = [
  { id: "10", name: "Notebook" },
  { id: "20", name: "Desk lamp" },
];

function HomePage() {
  return (
    <main>
      <h1>Shop</h1>
      <ul>
        {products.map((product) => (
          <li key={product.id}>
            <Link to={`/products/${product.id}`}>{product.name}</Link>
          </li>
        ))}
      </ul>
    </main>
  );
}

function ProductPage() {
  const { productId } = useParams();
  const product = products.find((item) => item.id === productId);
  if (!product) return <h1>Product not found</h1>;
  return <h1>{product.name}</h1>;
}

function NotFoundPage() {
  return (
    <main>
      <h1>404 — Page not found</h1>
      <p>This route is not part of the shop.</p>
      <Link to="/">Return to the shop</Link>
    </main>
  );
}

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<HomePage />} />
        <Route path="/products/:productId" element={<ProductPage />} />
        <Route path="*" element={<NotFoundPage />} />
      </Routes>
    </BrowserRouter>
  );
}

export default App;
```

Test `/`, `/products/10`, `/products/999`, and `/random-path`. Notice the last two are different cases: the former matches a detail route but has no product; the latter matches no intended page route.

## 6. Declarative fallback versus Data/Framework error boundary

In Declarative mode, a `path="*"` route is a straightforward way to render a not-found page. Data and Framework modes also support route error boundaries. A loader can report that a requested record does not exist, and the closest route error boundary can render a 404 response UI.

Conceptual Data Mode example:

```jsx
import { createBrowserRouter, useRouteError, isRouteErrorResponse } from "react-router";

async function productLoader({ params }) {
  const response = await fetch(`/api/products/${params.productId}`);
  if (response.status === 404) {
    throw new Response("Product not found", { status: 404 });
  }
  if (!response.ok) {
    throw new Error("Could not load product");
  }
  return response.json();
}

function ProductErrorBoundary() {
  const error = useRouteError();
  if (isRouteErrorResponse(error) && error.status === 404) {
    return <h1>Product not found</h1>;
  }
  return <h1>Something went wrong while loading this product.</h1>;
}

const router = createBrowserRouter([
  {
    path: "/products/:productId",
    loader: productLoader,
    Component: ProductPage,
    ErrorBoundary: ProductErrorBoundary,
  },
]);
```

This example previews APIs covered in later chapters. A thrown 404 response is handled through a route error boundary, while a generic thrown error can render a different message. In Framework mode the error boundary API is expressed through route module exports and generated types. Follow the setup for the mode your app uses; do not combine this router object with a separate `<BrowserRouter>`.

Error boundaries are for route failures, not ordinary inline form validation. Later chapters explain error boundaries and status-bearing responses in detail.

## 7. Make errors useful and safe

- Give users a plain-language explanation and a next step.
- Keep technical stack traces out of public production screens.
- Log enough diagnostic detail on the server or in your monitoring system.
- Distinguish a missing record (404) from a server failure (500).
- Do not assume a hidden link prevents users from requesting an unknown URL.

During development, detailed errors are useful to developers. In production, show safe messages while recording diagnostic details in an appropriate private system.

## 8. Common mistakes

| Mistake | Better approach |
| --- | --- |
| Having no catch-all route | Add a `path="*"` route for unmatched app URLs in Declarative mode. |
| Treating `/products/999` as an unmatched route | The dynamic route can match; check whether product `999` exists. |
| Showing a blank page for an unknown URL | Render a helpful message and recovery link. |
| Showing a server stack trace to every visitor | Keep public errors safe and log diagnostics privately. |
| Using an error boundary for normal required-field feedback | Render validation feedback near the form; error boundaries handle route failures. |
| Combining route APIs from different modes without setup | Follow the chosen Declarative, Data, or Framework mode. |

## 9. Practice exercises

### Exercise 1: Classify the problem

Your app has `/users/:userId`. The visitor opens `/users/4040`; the route matches, but no user has that ID. Is this an unmatched route or a missing resource?

**Answer:** It is a missing resource. The dynamic route pattern matched; the user lookup returned no result.

### Exercise 2: Add a fallback

What route pattern can render a generic not-found component in a Declarative `<Routes>` tree?

**Answer:** `<Route path="*" element={<NotFoundPage />} />`.

### Exercise 3: Improve a bad page

An unknown URL renders only `404`. Name two helpful additions.

**Answer:** Explain in plain language that the page could not be found and provide a working recovery link, such as Home or Browse products.

### Exercise 4: Choose the error UI

A loader gets a 404 from an API. Should the app show “server is down” or “record not found”?

**Answer:** “Record not found” accurately describes a 404. A 5xx or network failure should use a different service-error message.

### Exercise 5: Find the unsafe detail

Why is rendering `error.stack` directly to every production visitor a poor idea?

**Answer:** It can expose implementation details and internal paths. Show a safe message and send diagnostic details to private logging/monitoring instead.

## 10. Coding challenge: a friendly 404 experience

Extend the shop app so it handles both `/unknown` and `/products/no-such-id`. Each page should tell the visitor what is missing and include a working link home. Use different messages for the unmatched route and the missing product.

### One possible solution

```jsx
function ProductPage() {
  const { productId } = useParams();
  const product = products.find((item) => item.id === productId);

  if (!product) {
    return (
      <main>
        <h1>Product not found</h1>
        <p>No product has the ID “{productId}”.</p>
        <Link to="/">Return to the shop</Link>
      </main>
    );
  }

  return <h1>{product.name}</h1>;
}

function NotFoundPage() {
  return (
    <main>
      <h1>Page not found</h1>
      <p>The address does not match a page in this shop.</p>
      <Link to="/">Return to the shop</Link>
    </main>
  );
}

<Routes>
  <Route path="/" element={<HomePage />} />
  <Route path="/products/:productId" element={<ProductPage />} />
  <Route path="*" element={<NotFoundPage />} />
</Routes>
```

Verify both URLs in the browser. Confirm each recovery link works and that a real product still displays normally.

## Chapter checklist

- [ ] I can distinguish an unmatched URL from a missing record.
- [ ] I can add a Declarative `path="*"` fallback.
- [ ] I give users a helpful recovery path.
- [ ] I know Data/Framework loaders can report a 404 through route error handling.
- [ ] I keep production error details safe.

## Further reading

- [React Router: Declarative routing and splats](https://reactrouter.com/start/declarative/routing)
- [React Router: Error boundaries](https://reactrouter.com/how-to/error-boundary)
- [React Router: `isRouteErrorResponse`](https://reactrouter.com/api/utils/isRouteErrorResponse)
