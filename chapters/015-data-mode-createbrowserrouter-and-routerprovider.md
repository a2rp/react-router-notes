# Chapter 015: Data Mode with `createBrowserRouter` and `RouterProvider`

## What you will learn

Data Mode builds on route objects. You create a router once with `createBrowserRouter`, then render it with `RouterProvider`. This setup enables route features such as loaders, actions, pending navigation state, and route error boundaries.

In this chapter, you will:

- Understand when to choose Data Mode.
- Create a router from route objects.
- Render it with `RouterProvider`.
- Move the router outside the React component tree.
- Avoid mixing Data Mode with `<BrowserRouter>`.

## 1. What is Data Mode?

React Router offers Declarative, Data, and Framework modes. Declarative mode focuses on matching paths to UI and navigating between them. Data Mode uses a route-object tree and adds route-level data loading, mutations, pending states, and error handling. Framework Mode builds on route modules and a build/server workflow.

Choose Data Mode when you want loaders and actions but want to keep your existing React/Vite app structure. A router mode is an application setup choice. Do not mount multiple routers around the same app.

## 2. Install React Router

For a Vite React project, install the package using the command in the current official Data Mode installation guide:

```bash
npm install react-router
```

Use the install command and package imports that match your project's React Router version. Older v6 tutorials may use `react-router-dom`; the current examples in this course follow the current documentation, where common APIs are imported from `react-router`.

## 3. Define routes as objects

Create a route configuration file, for example `src/router.jsx`:

```jsx
import { createBrowserRouter } from "react-router";
import RootLayout from "./routes/root-layout";
import HomePage from "./routes/home-page";
import AboutPage from "./routes/about-page";
import ProductsPage from "./routes/products-page";
import ProductPage from "./routes/product-page";
import NotFoundPage from "./routes/not-found-page";

const routes = [
  {
    path: "/",
    Component: RootLayout,
    children: [
      { index: true, Component: HomePage },
      { path: "about", Component: AboutPage },
      { path: "products", Component: ProductsPage },
      { path: "products/:productId", Component: ProductPage },
      { path: "*", Component: NotFoundPage },
    ],
  },
];

export const router = createBrowserRouter(routes);
```

The root layout must render an outlet:

```jsx
import { Link, Outlet } from "react-router";

export default function RootLayout() {
  return (
    <>
      <header>
        <nav>
          <Link to="/">Home</Link>{" "}
          <Link to="/about">About</Link>{" "}
          <Link to="/products">Products</Link>
        </nav>
      </header>
      <Outlet />
    </>
  );
}
```

The child path `products/:productId` is relative to the parent `/`, so it matches `/products/123`.

## 4. Render the router with `RouterProvider`

In the app entry file, render the router provider. Current docs recommend the DOM-aware export from `react-router/dom` for browser apps:

```jsx
import React from "react";
import { createRoot } from "react-dom/client";
import { RouterProvider } from "react-router/dom";
import { router } from "./router";

createRoot(document.getElementById("root")).render(
  <React.StrictMode>
    <RouterProvider router={router} />
  </React.StrictMode>,
);
```

The `RouterProvider` is typically at the top of the rendered app tree. Your route components can now use router hooks such as `useParams`, `useLocation`, and data hooks added in later chapters.

The provider is also exported from `react-router`; the `react-router/dom` version wires in React DOM's `flushSync` implementation. For a normal browser app, follow the current recommendation and use `react-router/dom`.

## 5. Create one router instance

Create the router once outside React component rendering:

```jsx
// Good: module-level singleton
export const router = createBrowserRouter(routes);
```

Avoid creating a new router inside a component on each render:

```jsx
function App() {
  // Avoid this: a fresh router is constructed whenever App renders.
  const router = createBrowserRouter(routes);
  return <RouterProvider router={router} />;
}
```

A router owns navigation and data state. Recreating it can reset that state and cause confusing behavior. The official API documentation explicitly recommends creating a single router outside the React tree.

## 6. Do not combine routers

Data Mode already provides routing context through `RouterProvider`. Do not wrap it in `<BrowserRouter>`:

```jsx
// Incorrect: two routers are wrapping the same application.
<BrowserRouter>
  <RouterProvider router={router} />
</BrowserRouter>
```

Choose one setup:

```jsx
// Declarative Mode
<BrowserRouter>
  <Routes>{/* Route elements */}</Routes>
</BrowserRouter>
```

or:

```jsx
// Data Mode
<RouterProvider router={router} />
```

Nested routes in the route-object tree are not additional router providers; they are children of the single router configuration.

## 7. A tiny working route tree

This reduced example shows the essential shape:

```jsx
import { createBrowserRouter, Link, Outlet } from "react-router";
import { RouterProvider } from "react-router/dom";
import { createRoot } from "react-dom/client";

function Layout() {
  return (
    <>
      <nav><Link to="/">Home</Link> | <Link to="/hello">Hello</Link></nav>
      <Outlet />
    </>
  );
}

function Home() {
  return <h1>Home</h1>;
}

function Hello() {
  return <h1>Hello from Data Mode</h1>;
}

const router = createBrowserRouter([
  {
    path: "/",
    Component: Layout,
    children: [
      { index: true, Component: Home },
      { path: "hello", Component: Hello },
    ],
  },
]);

createRoot(document.getElementById("root")).render(
  <RouterProvider router={router} />,
);
```

Place this in a project whose Vite entry includes an element with `id="root"`. The routes are `/` and `/hello`. If you remove `<Outlet />` from `Layout`, the child page will not appear.

## 8. `basename` for apps hosted in a subdirectory

If the whole app is served beneath a prefix, the router can be configured with a `basename`:

```jsx
const router = createBrowserRouter(routes, {
  basename: "/my-app",
});
```

This is a deployment configuration detail. Use it only when the hosting path requires it, and verify links and server fallback behavior during deployment. The deployment chapter discusses hosting concerns later.

## 9. Common setup mistakes

| Mistake | Better approach |
| --- | --- |
| Rendering `<Routes>` alone while expecting loaders/actions | Use a Data Router with `createBrowserRouter` and `RouterProvider`. |
| Wrapping `RouterProvider` in `BrowserRouter` | Use only the Data Router provider for the Data Mode app. |
| Creating the router during every component render | Create it once at module scope. |
| Forgetting `<Outlet />` in the root layout | Render an outlet where matched child content belongs. |
| Importing browser APIs from an old tutorial without checking version | Follow the package imports in your installed version's official docs. |
| Mixing route config with Framework route-module conventions | Keep Data and Framework setups separate unless intentionally migrating. |

## 10. Practice exercises

### Exercise 1: Identify the Data Mode pieces

Which API creates the route-object router, and which component renders it in the app?

**Answer:** `createBrowserRouter(routes)` creates it; `<RouterProvider router={router} />` renders it.

### Exercise 2: Find the re-render problem

Why is `createBrowserRouter(routes)` inside a function component usually a bad idea?

**Answer:** It creates a new router on each render, which can reset router state and break predictable navigation. Create one instance outside the React tree.

### Exercise 3: Add a child route

Add an `/about` page beneath a root route object whose path is `/`.

**Answer:** Add `{ path: "about", Component: AboutPage }` to the root object's `children` array and render `<Outlet />` in the root component.

### Exercise 4: Diagnose missing child UI

The URL matches `/hello`, but only the root navigation appears. What should you inspect first?

**Answer:** Check that the parent layout renders `<Outlet />` and that the route is included in the children array.

### Exercise 5: Pick the right router wrapper

Should `RouterProvider` be nested inside `<BrowserRouter>`?

**Answer:** No. `RouterProvider` provides the Data Router context; do not wrap it with a second router.

## 11. Coding challenge: convert a small route list to Data Mode

Create three routes: `/` home, `/contact`, and `/items/:itemId`. Put them under a root layout, add links, render an outlet, and create one router outside React rendering.

### One possible solution

```jsx
import { createRoot } from "react-dom/client";
import { Link, Outlet, useParams, createBrowserRouter } from "react-router";
import { RouterProvider } from "react-router/dom";

function RootLayout() {
  return (
    <>
      <nav>
        <Link to="/">Home</Link>{" "}
        <Link to="/contact">Contact</Link>{" "}
        <Link to="/items/blue">Example item</Link>
      </nav>
      <Outlet />
    </>
  );
}

function Home() { return <h1>Home</h1>; }
function Contact() { return <h1>Contact</h1>; }
function Item() {
  const { itemId } = useParams();
  return <h1>Item: {itemId}</h1>;
}

const router = createBrowserRouter([
  {
    path: "/",
    Component: RootLayout,
    children: [
      { index: true, Component: Home },
      { path: "contact", Component: Contact },
      { path: "items/:itemId", Component: Item },
    ],
  },
]);

createRoot(document.getElementById("root")).render(
  <RouterProvider router={router} />,
);
```

Test each path directly in the address bar, then use the links. Confirm that there is exactly one router provider and no `BrowserRouter` wrapping it.

## Chapter checklist

- [ ] I can explain what Data Mode adds over basic Declarative routing.
- [ ] I can create a route-object tree with `createBrowserRouter`.
- [ ] I can render the app with one `RouterProvider`.
- [ ] I create the router once outside component rendering.
- [ ] My layout includes `<Outlet />` and the app does not nest two routers.

## Further reading

- [React Router: Data Mode installation](https://reactrouter.com/start/data/installation)
- [React Router: `createBrowserRouter`](https://reactrouter.com/api/data-routers/createBrowserRouter)
- [React Router: `RouterProvider`](https://reactrouter.com/api/data-routers/RouterProvider)
