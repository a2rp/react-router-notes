# Chapter 032: Route Modules, Components, and Exports

## What you will learn

A **route module** is a file connected to a URL by `app/routes.ts` or by a configured file-route convention. It can describe the page component and optional behavior such as loading data, handling a form submission, displaying route errors, and adding document metadata.

In this chapter, you will learn to:

- Identify the route module's default component export.
- Read the generated `Route` types and use component props.
- Understand the purpose of common route exports.
- Keep server-only and browser-only code in the right place.
- Organize a route without exporting features it does not need.

## 1. What makes a route module?

If your route configuration contains this entry:

```ts
route("teams/:teamId", "./routes/team.tsx")
```

then `app/routes/team.tsx` is the route module for a URL such as `/teams/blue`. Route modules are the units Framework Mode uses to connect route behavior to the matching URL.

A route module does not have to export every feature. A simple page can export only a component. A data-driven page might also export a `loader`. A form page may add an `action`. Add features as the route needs them.

## 2. The default export is the page component

React Router renders the module's default export when the route matches:

```tsx
// app/routes/about.tsx
export default function AboutPage() {
  return (
    <main>
      <h1>About</h1>
      <p>This route explains what the app does.</p>
    </main>
  );
}
```

The component is an ordinary React component. It can use other components, render links, and receive route props. In Framework Mode, the generated `Route` type describes the props for the module.

## 3. Generated route types and component props

React Router generates route-specific types under `+types`. Import the type from the generated path associated with the route module:

```tsx
import type { Route } from "./+types/team";

export default function TeamPage({
  params,
}: Route.ComponentProps) {
  return <h1>Team: {params.teamId}</h1>;
}
```

Generated `Route.ComponentProps` can include values such as `params`, `loaderData`, `actionData`, and matched route information. The exact useful fields depend on your route and its exports. Generated types help catch a misspelled parameter or a component expecting the wrong data shape.

For example, if the route pattern is `teams/:teamId`, then `params.teamId` is the parameter. A generated type can flag `params.teamID` if that property does not exist.

### Using loader data

```tsx
import type { Route } from "./+types/team";

export async function loader({ params }: Route.LoaderArgs) {
  const team = await getTeam(params.teamId);
  return { team };
}

export default function TeamPage({
  loaderData,
}: Route.ComponentProps) {
  return <h1>{loaderData.team.name}</h1>;
}
```

This example introduces a loader but does not teach its full lifecycle. Later chapters cover server loaders, client loaders, actions, and revalidation in depth.

## 4. Common route module exports

The exports below are named exports. A module can use only the ones it needs.

| Export | Purpose |
| --- | --- |
| `default` | The React component rendered when the route matches. |
| `loader` | Provides route data in server-side Framework Mode. |
| `clientLoader` | Loads or combines route data in the browser. |
| `action` | Handles a route mutation on the server, such as a submitted form. |
| `clientAction` | Handles route mutation work in the browser when the app needs it. |
| `ErrorBoundary` | Renders an error UI for an error in this route branch. |
| `HydrateFallback` | Renders a fallback while a server-rendered page is being hydrated when configured for that behavior. |
| `meta` | Describes page metadata in setups using the route meta API. |
| `links` | Adds document link elements, often stylesheets. |
| `headers` | Defines response headers for the route response. |
| `handle` | Attaches custom information that other matched routes or app code can inspect. |
| `shouldRevalidate` | Customizes whether a route loader should run again after navigation or mutation. |
| `middleware` | Adds server-side work around matched route data handling when middleware is enabled. |

Names and behavior are important: `loader` is a named export, while the page component is the default export. A route module can export both.

### A small route module with an error boundary

```tsx
import type { Route } from "./+types/product";

export async function loader({ params }: Route.LoaderArgs) {
  const product = await getProduct(params.productId);

  if (!product) {
    throw new Response("Product not found", { status: 404 });
  }

  return { product };
}

export default function ProductPage({
  loaderData,
}: Route.ComponentProps) {
  return <h1>{loaderData.product.name}</h1>;
}

export function ErrorBoundary() {
  return (
    <main>
      <h1>We could not show this product</h1>
      <p>Try another product or return to the catalog.</p>
    </main>
  );
}
```

When the loader throws, React Router can render the route's error boundary instead of the normal page. A production error boundary should explain what the user can do and should avoid exposing private stack traces.

## 5. Route component props versus hooks

In Framework Mode, generated route props are a convenient, route-specific way to access route data:

```tsx
export default function ProductPage({ loaderData, params }: Route.ComponentProps) {
  // Both values are typed for this route module.
}
```

React Router hooks such as `useLoaderData()` or `useParams()` are also part of the broader API. In Framework Mode, the generated component props often provide stronger route-specific typing and make the data dependency visible in the component signature. Use the convention recommended by the codebase, and do not mix examples from Data Mode without checking their types and router setup.

## 6. Keep server and browser code separated

Framework Mode can run route code in different environments. Database access, private API credentials, and file-system work belong on the server. Code that touches `window`, `document`, or browser storage belongs in browser-safe code and must not execute during server rendering.

Use clearly named server-only modules (for example, `db.server.ts`) for private server access. Import them only from server-side route exports. Never send passwords, private keys, or unrestricted database records to the browser through `loaderData`.

For example, the server may return only the fields the page needs:

```ts
export async function loader({ params }: Route.LoaderArgs) {
  const record = await database.product.findUnique({
    where: { id: params.productId },
  });

  if (!record) {
    throw new Response("Not found", { status: 404 });
  }

  return {
    product: {
      id: record.id,
      name: record.name,
      price: record.price,
    },
  };
}
```

The exact database API is illustrative. The important habit is to return a deliberate, safe view model instead of an entire private database record.

## 7. Metadata in route modules

Framework routes can define document metadata. Current React Router documentation recommends React 19's built-in document metadata elements for many cases, while the route `meta` export remains available for route-driven metadata. Follow the approach used by your project and ensure the root document renders the required framework components.

An example using built-in metadata elements is:

```tsx
export default function HelpPage() {
  return (
    <main>
      <title>Help | Example App</title>
      <meta name="description" content="Find help using Example App." />
      <h1>Help</h1>
    </main>
  );
}
```

This chapter introduces the export surface; Chapter 041 explains metadata, stylesheet links, headers, and document head behavior in more detail.

## 8. A practical route-module checklist

When adding a route, ask:

1. Which URL pattern points to this module?
2. What should the default component render?
3. Does the route need server data or a browser data request?
4. Does it accept a mutation or form submission?
5. What should users see if loading or rendering fails?
6. Which fields are safe and necessary to send to the browser?
7. Does the route need title, description, stylesheet, or response headers?

You do not need to answer every question by adding an export. “Not needed for this route” is often the right decision.

## 9. Common mistakes

| Mistake | Better approach |
| --- | --- |
| Exporting the page as a named `Component` instead of `default` | Export the route's page as the default export. |
| Calling `loaderData` a function | It is data passed to the component; the `loader` export is the function. |
| Guessing route type imports | Use the generated `./+types/<route-name>` type for that module. |
| Returning secrets in route data | Return only the safe fields required by the UI. |
| Importing database code into browser code | Keep database work in a server-only module and server route export. |
| Adding every possible named export to every route | Export only the behavior this route uses. |
| Displaying raw server errors to visitors | Log details safely on the server and show a useful, non-sensitive message. |
| Assuming `meta` arrays from parent routes always merge | Check the current metadata behavior; route metadata composition is deliberate and may replace rather than merge descriptors. |

## 10. Practice exercises

### Exercise 1: Find the page component

Which route-module export is rendered as the page?

**Answer:** The default export.

### Exercise 2: Route parameter types

The route is `teams/:teamId`. What is the matching parameter property called?

**Answer:** `params.teamId`.

### Exercise 3: Loader and component

What is the difference between a `loader` and `loaderData`?

**Answer:** The `loader` is a function that obtains route data. `loaderData` is the returned value supplied to the route component.

### Exercise 4: Missing product

Where can a route provide UI for a route error?

**Answer:** In an `ErrorBoundary` named export.

### Exercise 5: Protect a secret

Should a database password be returned as part of `loaderData` so a browser component can use it?

**Answer:** No. The password stays server-side. The loader should return only the safe data the page needs.

## 11. Challenges with solutions

### Challenge A: Create a typed team page

Make a route module that accepts a `teamId` parameter and displays a team name from loader data.

**One solution:**

```tsx
import type { Route } from "./+types/team";

export async function loader({ params }: Route.LoaderArgs) {
  const team = await getTeam(params.teamId);
  return { team };
}

export default function TeamPage({
  loaderData,
}: Route.ComponentProps) {
  return <h1>{loaderData.team.name}</h1>;
}
```

`getTeam()` is an application function you supply. A real loader should also handle the case where the team does not exist.

### Challenge B: Add useful error UI

Add a route error boundary that helps the user recover without exposing internal details.

**One solution:**

```tsx
export function ErrorBoundary() {
  return (
    <main>
      <h1>Something went wrong</h1>
      <p>Please try again, or return to the team list.</p>
      <a href="/teams">View teams</a>
    </main>
  );
}
```

In a real app, use the route error APIs to distinguish a known 404 from an unexpected failure, while keeping sensitive details out of the page.

### Challenge C: Review a route's data

Imagine a database record contains `id`, `name`, `price`, `internalCost`, and `supplierApiKey`. Which values should a public product page receive?

**Example answer:** Only the fields needed by the public page, such as `id`, `name`, and `price`. `internalCost` and `supplierApiKey` should not be exposed.

## Chapter recap

- A route module is the file connected to a route configuration entry.
- Its default export is the rendered page component.
- Named exports add optional behavior such as loaders, actions, and error boundaries.
- Generated `Route` types describe route-specific arguments and component props.
- Keep private server code and secrets away from browser bundles and returned route data.
- Start with the exports a route needs; add other features later.

## Further reading

- [Route Module API](https://reactrouter.com/start/framework/route-module)
- [Framework Route Module Type Safety](https://reactrouter.com/how-to/route-module-type-safety)
- [Framework Routing](https://reactrouter.com/start/framework/routing)

## What's next

Chapter 033 explains Framework Mode loaders, client loaders, and how route data reaches the page.
