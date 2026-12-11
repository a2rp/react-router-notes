# Chapter 033: Framework Loaders, Client Loaders, and Data Flow

## What you will learn

Route components should mostly describe what the user sees. Route data functions handle the work of obtaining the information the page needs. In Framework Mode, the main choices are a server `loader`, a browser `clientLoader`, or a combination of both.

By the end, you will be able to:

- Explain how `loaderData` reaches a route component.
- Decide whether a route should use `loader` or `clientLoader`.
- Read route parameters and request data in a loader.
- Use a client loader for browser-side APIs or client-only data.
- Understand hydration and `HydrateFallback` at a high level.
- Avoid sending private server data to the browser.

## 1. The data flow in a route

A route's data flow usually looks like this:

```text
URL / request -> route match -> loader or clientLoader -> returned data -> route component
```

For a URL such as `/products/42`, React Router finds the product route. The route's data function can read the `productId` parameter, retrieve the product, and return the result. The page component receives that result as `loaderData`.

This keeps data loading connected to the route that needs it. You do not have to start a request in a component effect and manually coordinate every loading state for basic route data.

## 2. A server `loader`

In Framework Mode with server rendering, a `loader` runs on the server for the initial document request and for client navigations that need route data. During a client navigation, React Router requests the server-side route data automatically. With static pre-rendering, loaders can run at build time for the paths being generated.

```tsx
// app/routes/products.$productId.tsx
import type { Route } from "./+types/products.$productId";
import { getProduct } from "../models/product.server";

export async function loader({ params }: Route.LoaderArgs) {
  const product = await getProduct(params.productId);

  if (!product) {
    throw new Response("Product not found", { status: 404 });
  }

  return {
    id: product.id,
    name: product.name,
    price: product.price,
  };
}

export default function ProductPage({
  loaderData,
}: Route.ComponentProps) {
  return (
    <main>
      <h1>{loaderData.name}</h1>
      <p>${loaderData.price}</p>
    </main>
  );
}
```

The `.server` suffix is a common convention for a server-only module. A server loader is removed from the client bundle, which lets it use server-only resources, but the data it **returns** becomes available to the page. Do not return passwords, private keys, or full database records just because the loader itself runs on the server.

### A loader can use the incoming request

Loaders receive a `request` object as well as route `params`. The request can contain a URL, headers, and an abort signal. For example, a search page can read a query parameter:

```ts
export async function loader({ request }: Route.LoaderArgs) {
  const url = new URL(request.url);
  const query = url.searchParams.get("q") ?? "";
  const results = await searchProducts(query);

  return { query, results };
}
```

This loader receives `/products?q=tea`, reads `tea`, and returns it with the results. A component can show the submitted search term and result list. Chapter 009 introduces query strings in more depth.

## 3. Data returned from loaders

React Router serializes loader data so it can reach the browser. Strings, numbers, booleans, arrays, objects, dates, maps, sets, and other supported values can be used according to the current serialization behavior. For beginner examples, plain objects and arrays are easiest to reason about.

Return a shape that describes what the route needs:

```ts
return {
  product: {
    id: product.id,
    name: product.name,
  },
  relatedProducts: related.map(({ id, name }) => ({ id, name })),
};
```

Keep in mind that data returned from a route is part of the page response and can be inspected by the browser user. A server loader protects its implementation, not the data you choose to return.

## 4. A browser `clientLoader`

`clientLoader` runs in the browser. It is useful when data should come directly from a browser-accessible API, when the route needs browser-only APIs, or when building an SPA that does not use server loaders for route navigation.

```tsx
import type { Route } from "./+types/products.$productId";

export async function clientLoader({ params }: Route.ClientLoaderArgs) {
  const response = await fetch(`/api/products/${params.productId}`);

  if (!response.ok) {
    throw new Response("Could not load the product", {
      status: response.status,
    });
  }

  return response.json();
}

export default function ProductPage({
  loaderData,
}: Route.ComponentProps) {
  return <h1>{loaderData.name}</h1>;
}
```

The browser must be able to call `/api/products/...`, and that API must enforce its own authentication and authorization. A client loader is not a secure place to hide credentials. Any code and values sent to a browser can be inspected by that browser's user.

## 5. Choose server or client loading

| Situation | Common choice | Reason |
| --- | --- | --- |
| Read a database using private server credentials | `loader` | Keep credentials and database access on the server. |
| Load an API that the browser is allowed to call directly | `clientLoader` | The browser can request it without a server round trip through the app. |
| Use browser storage or another browser-only API | `clientLoader` | `localStorage` and `window` do not exist during server rendering. |
| Render useful HTML on the server, then use browser data on later navigations | Both, if needed | The server loader can provide the first response; the client loader can handle later route visits. |
| Build an SPA with no server route loaders | `clientLoader` | Browser data functions can obtain route data from an API. |
| Read content at build time for a pre-rendered path | `loader` | The loader can run during the pre-render build for that URL. |

This table gives common patterns, not a rule that every app must follow. The selected rendering strategy and backend architecture matter.

## 6. Using a server loader and client loader together

A route can export both. The server loader can provide the first server-rendered response, while the client loader can run for later browser navigations. The client loader can call `serverLoader()` when it wants the server data, request an additional browser API, or combine both.

```tsx
import type { Route } from "./+types/product";

export async function loader({ params }: Route.LoaderArgs) {
  return getProductSummary(params.productId);
}

export async function clientLoader({
  params,
  serverLoader,
}: Route.ClientLoaderArgs) {
  const product = await serverLoader();
  const reviewsResponse = await fetch(
    `/api/products/${params.productId}/reviews`,
  );

  if (!reviewsResponse.ok) {
    return { product, reviews: [] };
  }

  const reviews = await reviewsResponse.json();
  return { product, reviews };
}

export default function ProductPage({
  loaderData,
}: Route.ComponentProps) {
  return (
    <main>
      <h1>{loaderData.product.name}</h1>
      <p>{loaderData.reviews.length} reviews</p>
    </main>
  );
}
```

Here the browser loader merges server-provided product details with reviews from an API. Real applications should also validate the response shape and choose a useful error experience. Avoid adding a client loader when a normal server loader already solves the need simply.

## 7. Client loader hydration and fallback UI

When a route is server-rendered, a client loader normally handles later client navigations. If it must also run during the initial browser hydration, set its `hydrate` property:

```ts
export async function clientLoader({ params }: Route.ClientLoaderArgs) {
  return loadBrowserSpecificData(params);
}

clientLoader.hydrate = true as const;
```

If the client loader needs to finish before the route can display its normal content during hydration, export a `HydrateFallback` component:

```tsx
export function HydrateFallback() {
  return <p role="status">Preparing this page…</p>;
}
```

Use this intentionally. A fallback is visible UI, so it should explain the wait and remain accessible. Whether a loader needs to run during hydration depends on the data and rendering strategy.

## 8. SPA mode and client data

When Framework Mode is configured as an SPA, route navigation happens in the browser and there is no server route loader to call for those navigations. Use `clientLoader` for route data and call a backend API when the app needs data from a database. The API is still responsible for authorization and input validation.

For example, browser-only saved filters might be read like this:

```ts
export async function clientLoader() {
  const savedFilter = localStorage.getItem("product-filter") ?? "all";
  const response = await fetch(`/api/products?filter=${savedFilter}`);

  if (!response.ok) {
    throw new Response("Could not load products", { status: response.status });
  }

  return { savedFilter, products: await response.json() };
}
```

Because `localStorage` is browser-only, this code belongs in a client loader, not in server-rendered code that might execute where `window` and `localStorage` are unavailable. Also validate or encode values before placing them in a URL; the server must validate them again.

## 9. Loading and error states

Route data functions run as part of navigation. React Router exposes navigation state and route error boundaries for the UI to respond. Do not make a component silently render `undefined` when data is missing. Define the expected return shape, handle not-found cases, and display a useful pending or error message where appropriate.

For example, when rendering a list:

```tsx
export default function ProductsPage({ loaderData }: Route.ComponentProps) {
  if (loaderData.products.length === 0) {
    return <p>No products matched this search.</p>;
  }

  return (
    <ul>
      {loaderData.products.map((product) => (
        <li key={product.id}>{product.name}</li>
      ))}
    </ul>
  );
}
```

The example handles an empty result as a normal state. A network failure or server exception is a different state and should be handled by the route's error strategy.

## 10. Common mistakes

| Mistake | Better approach |
| --- | --- |
| Fetching route data in an effect by default | Prefer route data APIs when data is required to render a route. |
| Returning private keys from a server loader | Return only the safe values the browser page needs. |
| Using `window` or `localStorage` inside server-only code | Put browser-only work in `clientLoader` or after rendering in a client effect. |
| Assuming a client loader makes an API private | Protect the API on the server; browser requests are visible to users. |
| Setting `clientLoader.hydrate` without a reason | Enable it only when the client loader must run on initial hydration. |
| Forgetting to check `response.ok` | Handle failed HTTP responses before calling `response.json()`. |
| Returning a different data shape on success and failure without planning for it | Define a consistent shape or throw and render an error boundary. |
| Assuming server loader code is secret even when its return value is not | The code is server-side; the returned data is sent to the client. |

## 11. Practice exercises

### Exercise 1: Place the database query

Where should a query that uses a private database password normally run: `loader` or `clientLoader`?

**Answer:** In a server `loader`. The password and database connection should remain on the server.

### Exercise 2: Browser storage

Which data function can read `localStorage` safely: `loader` or `clientLoader`?

**Answer:** `clientLoader`, because `localStorage` exists in the browser and not in a server runtime.

### Exercise 3: Trace the data

If a loader returns `{ name: "Tea" }`, what prop contains it in a Framework Mode route component?

**Answer:** `loaderData`, so the component can read `loaderData.name`.

### Exercise 4: API response

Why should a client loader check `response.ok` before parsing JSON?

**Answer:** `fetch()` does not reject just because an HTTP response is 404 or 500. Checking `ok` lets the route handle failure instead of treating an error page as valid data.

### Exercise 5: Hydration behavior

What does `clientLoader.hydrate = true as const` request?

**Answer:** It requests that the client loader run during the initial hydration of a server-rendered page, rather than only on later client navigations.

## 12. Challenges with solutions

### Challenge A: Load one product on the server

Write a loader that reads the product ID, fetches a product, returns a safe subset, and renders its name.

**One solution:**

```tsx
import type { Route } from "./+types/products.$productId";
import { findProduct } from "../models/product.server";

export async function loader({ params }: Route.LoaderArgs) {
  const product = await findProduct(params.productId);
  if (!product) throw new Response("Not found", { status: 404 });

  return { id: product.id, name: product.name };
}

export default function ProductPage({ loaderData }: Route.ComponentProps) {
  return <h1>{loaderData.name}</h1>;
}
```

The database function is illustrative. It must remain server-side, and the browser receives only the returned ID and name.

### Challenge B: Load a public API in the browser

Write a client loader that loads articles from `/api/articles` and throws a route error if the request fails.

**One solution:**

```ts
export async function clientLoader() {
  const response = await fetch("/api/articles");
  if (!response.ok) {
    throw new Response("Could not load articles", {
      status: response.status,
    });
  }
  return { articles: await response.json() };
}
```

The API should be public or should enforce its own authorization. Never put a private API key in this browser function.

### Challenge C: Decide if you need both loaders

Your app server can read a private profile, but a public analytics endpoint provides live chart points. How might one route combine both data sources?

**Example answer:** Use a server `loader` to return safe profile fields. A `clientLoader` can call `serverLoader()` for that profile and fetch chart points from the browser-accessible analytics endpoint, then return a combined object. Validate the API result and make sure the endpoint allows the current user to see those points.

## Chapter recap

- `loader` obtains server-side route data; `clientLoader` runs in the browser.
- A route component receives the chosen data as `loaderData`.
- A server loader protects its implementation and credentials, but its returned data is visible to the browser.
- Client loaders are useful for browser APIs, SPA data loading, and direct requests to a browser-accessible API.
- A route can combine server and client data, but only when the extra complexity is useful.
- Check fetch responses, handle empty results and errors, and keep private values on the server.

## Further reading

- [Framework Data Loading](https://reactrouter.com/start/framework/data-loading)
- [Client Data](https://reactrouter.com/how-to/client-data)
- [Route Module API](https://reactrouter.com/start/framework/route-module)
- [Framework Rendering Strategies](https://reactrouter.com/start/framework/rendering)

## What's next

Chapter 034 covers Framework Mode actions and server-side mutations.
