# Chapter 017: Loader Params, Requests, and Responses

## What you will learn

A loader receives information about the route and the navigation request. The most useful beginner pieces are `params` and `request`:

- `params` contains dynamic route values such as `productId`.
- `request` is a standard Fetch API `Request` with a URL, headers, and cancellation signal.

This chapter uses them to load one record, read search filters, pass cancellation to `fetch`, and return useful HTTP responses.

## 1. Read route params inside the loader

For a route pattern `/products/:productId`, the matched loader receives a `params` object. The property name matches the `:name` in the path, and the value is text.

```jsx
{
  path: "/products/:productId",
  loader: productLoader,
  Component: ProductPage,
}

async function productLoader({ params }) {
  const productId = params.productId;
  return getProductFromDatabase(productId);
}
```

In Framework Mode, generated types can make the parameter type explicit:

```tsx
import type { Route } from "./+types/product";

export async function loader({ params }: Route.LoaderArgs) {
  return getProduct(params.productId);
}
```

The exact generated type name comes from the route module. This course will cover generated types in Chapter 036.

## 2. Fetch a detail record

Use the parameter to request the matching API record. Encode a dynamic value when inserting it into a URL path segment:

```js
async function productLoader({ params, request }) {
  const productId = params.productId;
  const response = await fetch(
    `/api/products/${encodeURIComponent(productId)}`,
    { signal: request.signal },
  );

  if (response.status === 404) {
    throw new Response("Product not found", { status: 404 });
  }

  if (!response.ok) {
    throw new Response("Could not load product", {
      status: response.status,
    });
  }

  return response.json();
}
```

`encodeURIComponent` is appropriate when inserting a value into one URL segment. Do not encode an entire URL string as if it were one segment.

The `request.signal` is an `AbortSignal` tied to the navigation. If the user navigates away while the request is still in progress, passing the signal allows `fetch` to cancel work that is no longer needed. Cancellation and race conditions are the focus of Chapter 018.

## 3. Read the current URL and query string

The loader's `request` contains the current URL. Use the standard `URL` and `URLSearchParams` APIs to parse search filters:

```js
async function productsLoader({ request }) {
  const url = new URL(request.url);
  const query = url.searchParams.get("q") ?? "";
  const category = url.searchParams.get("category") ?? "all";

  return searchProducts({ query, category });
}
```

For a URL such as `/products?q=lamp&category=home`, `query` is `"lamp"` and `category` is `"home"`. If you need the original string including `?`, inspect `url.search`.

In Framework Mode, the loader also receives a normalized `url` argument. In the common Data Mode examples here, parsing `new URL(request.url)` is clear and works with the Fetch `Request` object.

## 4. Read request headers

Because `request` is a standard Fetch API request, it has a `headers` object:

```js
async function loader({ request }) {
  const acceptLanguage = request.headers.get("Accept-Language");
  return { acceptLanguage };
}
```

This can be useful on the server for content negotiation or other request-aware behavior. Do not trust a header as proof of identity or authorization by itself; authentication must be verified by trusted server logic.

## 5. Return data or a `Response`

A loader can return ordinary JavaScript data:

```js
return { message: "Hello", count: 3 };
```

It can also return a Fetch API `Response`, such as JSON with a status and headers:

```js
return Response.json(
  { product: { id: "42", name: "Notebook" } },
  { headers: { "Cache-Control": "no-store" } },
);
```

React Router can process the response body and make the data available to the route component. In the browser, response handling should still consider status codes. For route error behavior, throw a response to send it to the nearest route error boundary:

```js
throw new Response("Product not found", { status: 404 });
```

Returning a 404 response as ordinary success data and throwing a 404 are different control flows. Throwing indicates that the matched route should render its error UI. We will explore error boundaries in Chapter 026.

## 6. Handle invalid parameters early

Validate the parameter before calling an API when the expected format is known:

```js
function isPositiveIntegerText(value) {
  return /^\d+$/.test(value) && Number(value) > 0;
}

async function orderLoader({ params }) {
  const { orderId } = params;

  if (!isPositiveIntegerText(orderId)) {
    throw new Response("Invalid order ID", { status: 400 });
  }

  return getOrder(Number(orderId));
}
```

Validation protects your data layer from malformed input and lets you return a clear status. Server-side authorization is a separate check: a well-formed ID does not mean the current user may view that record.

## 7. A complete detail-loader example

```jsx
// routes/book.jsx
import { useLoaderData } from "react-router";

export async function loader({ params, request }) {
  const response = await fetch(
    `/api/books/${encodeURIComponent(params.bookId)}`,
    { signal: request.signal },
  );

  if (response.status === 404) {
    throw new Response("Book not found", { status: 404 });
  }

  if (!response.ok) {
    throw new Response("Unable to load the book", {
      status: response.status,
    });
  }

  const book = await response.json();
  return { book };
}

export default function BookPage() {
  const { book } = useLoaderData();
  return (
    <main>
      <h1>{book.title}</h1>
      <p>Author: {book.author}</p>
    </main>
  );
}
```

Route configuration:

```jsx
{
  path: "/books/:bookId",
  loader: bookLoader,
  Component: BookPage,
}
```

This example expects an API endpoint that returns JSON with `title` and `author`. If the endpoint is not available in your practice app, return a local object from the loader and continue learning the route-data flow.

## 8. Common mistakes

| Mistake | Better approach |
| --- | --- |
| Using `params.id` when the path says `:bookId` | Read `params.bookId`. |
| Assuming params are numeric | Treat them as strings and parse/validate when needed. |
| Forgetting query strings are in `request.url` | Parse `new URL(request.url).searchParams`. |
| Not passing `request.signal` to a fetch | Pass it when cancellation of an in-progress request is useful. |
| Assuming `fetch` throws for a 404 or 500 | Check `response.ok` or `response.status`. |
| Treating a valid-looking ID as authorized | Perform authentication and authorization on the trusted server. |
| Using raw user input to construct a path | Encode the individual path segment and validate the value. |

## 9. Practice exercises

### Exercise 1: Match the parameter name

The route path is `/teams/:teamId/members/:memberId`. What keys are in `params`?

**Answer:** `params.teamId` and `params.memberId`.

### Exercise 2: Read a query

How do you read `?sort=price` from the loader request?

**Answer:**

```js
const url = new URL(request.url);
const sort = url.searchParams.get("sort");
```

### Exercise 3: Handle an HTTP 404

Does `fetch()` reject just because an API sends HTTP 404?

**Answer:** No. Check `response.status` or `response.ok`, then handle the 404 intentionally.

### Exercise 4: Validate an ID

Why is `params.orderId` not enough to safely call a database function that expects a positive integer?

**Answer:** It is user-controlled string input and could be missing, malformed, zero, or otherwise invalid. Validate its format and convert it before using it.

### Exercise 5: Cancel an unnecessary request

What option can you pass to `fetch` so it can observe navigation cancellation?

**Answer:** `{ signal: request.signal }`.

## 10. Coding challenge: searchable article loader

Create a Data Mode loader for `/articles/:articleId`. It should:

- Read the article ID from `params`.
- Read an optional `?preview=true` query parameter.
- Fetch the article with the request's abort signal.
- Throw a 404 response when the article does not exist.
- Return `{ article, preview }` to the component.

### One possible solution

```js
export async function articleLoader({ params, request }) {
  const url = new URL(request.url);
  const preview = url.searchParams.get("preview") === "true";
  const response = await fetch(
    `/api/articles/${encodeURIComponent(params.articleId)}`,
    { signal: request.signal },
  );

  if (response.status === 404) {
    throw new Response("Article not found", { status: 404 });
  }

  if (!response.ok) {
    throw new Response("Article service failed", {
      status: response.status,
    });
  }

  const article = await response.json();
  return { article, preview };
}
```

The route component can read the returned shape with `useLoaderData()` in Data Mode. Add server-side authorization if draft articles should only be visible to approved users; the query string must not grant access by itself.

## Chapter checklist

- [ ] I can access route params and the current request in a loader.
- [ ] I can parse query parameters from `request.url`.
- [ ] I know `fetch` needs explicit HTTP status checking.
- [ ] I can pass a request's abort signal into a fetch.
- [ ] I validate IDs and keep authorization on a trusted server.

## Further reading

- [React Router: Loader arguments](https://reactrouter.com/api/route/LoaderFunctionArgs)
- [React Router: Framework data loading](https://reactrouter.com/start/framework/data-loading)
- [React Router: Data Mode data loading](https://reactrouter.com/start/data/data-loading)
