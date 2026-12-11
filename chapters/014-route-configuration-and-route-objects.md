# Chapter 014: Route Configuration and Route Objects

## What you will learn

So far, most routes have been declared as JSX `<Route>` elements. React Router can also describe routes as JavaScript objects. These **route objects** make the route tree explicit and can hold more than a path and component: they can later include loaders, actions, and error boundaries.

In this chapter you will learn:

- The common fields in a route object.
- How parent and child routes form a tree.
- How index routes, pathless layouts, and path-prefix routes differ.
- How to keep route configuration readable and reusable.
- When a route object tree is used by a Data Router.

This chapter focuses on the shape and meaning of route configuration. The next chapter will set up `createBrowserRouter` and `RouterProvider` in a working Data Mode app.

## 1. A route object is a description

A simple route object has a `path` and a component:

```jsx
const routes = [
  {
    path: "/",
    Component: HomePage,
  },
];
```

The array is a list of possible routes. Each object describes one route. `Component` is the React component React Router renders when that route matches. A JSX element form is also supported in relevant route configuration APIs:

```jsx
{
  path: "/about",
  element: <AboutPage />,
}
```

Use the spelling shown by the API you are using. In route object examples, `Component: AboutPage` is a convenient and common form.

## 2. Parent and child route objects

Nested routes are represented by a `children` array. The child path is relative to the parent path:

```jsx
const routes = [
  {
    path: "/dashboard",
    Component: DashboardLayout,
    children: [
      { index: true, Component: DashboardHome },
      { path: "settings", Component: DashboardSettings },
    ],
  },
];
```

This configuration describes `/dashboard` and `/dashboard/settings`. The parent's component should render an `<Outlet />` where the child page belongs:

```jsx
import { Outlet } from "react-router";

function DashboardLayout() {
  return (
    <div>
      <header><h1>Dashboard</h1></header>
      <nav>{/* dashboard links */}</nav>
      <Outlet />
    </div>
  );
}
```

The route tree describes both matching and UI composition. Without an `<Outlet />`, the parent can match while its child has nowhere to render.

## 3. Index routes

An index route is the default child page at its parent's URL. It has `index: true` and does not have a `path`:

```jsx
{
  path: "dashboard",
  Component: DashboardLayout,
  children: [
    { index: true, Component: DashboardHome },
    { path: "settings", Component: DashboardSettings },
  ],
}
```

`DashboardHome` renders at `/dashboard`, while settings renders at `/dashboard/settings`. Index routes cannot have children because they represent the default leaf at that location.

Do not write `{ path: "", ... }` when you mean the default child. Use the `index: true` form so the intent is clear.

## 4. Pathless layout routes

A route object without a `path` can add a layout without adding a URL segment:

```jsx
{
  Component: AccountLayout,
  children: [
    { path: "profile", Component: ProfilePage },
    { path: "security", Component: SecurityPage },
  ],
}
```

The children match `/profile` and `/security` in this simple root context, while both render through `AccountLayout`'s `<Outlet />`. In a larger tree, the layout is nested under its parent's path. Use a pathless layout when several routes share visual structure or route-level behavior without adding a word to the URL.

## 5. Path-prefix routes

A route with a `path` and children but no component can group paths under a prefix without adding a UI layout:

```jsx
{
  path: "projects",
  children: [
    { index: true, Component: ProjectsHome },
    { path: ":projectId", Component: ProjectPage },
  ],
}
```

This route object contributes the `projects` prefix but does not render a parent component. Use it when you want to organize route paths without adding a wrapper UI.

Compare the two:

| Route object | Adds URL path? | Renders its own layout? |
| --- | --- | --- |
| Pathless layout with `Component` and `children` | No | Yes, if it renders an outlet |
| Path-prefix route with `path` and `children`, no component | Yes | No |

## 6. A complete route tree

Here is a compact example combining an index page, nested project routes, and a layout:

```jsx
const routes = [
  {
    path: "/",
    Component: RootLayout,
    children: [
      { index: true, Component: HomePage },
      { path: "about", Component: AboutPage },
      {
        path: "projects",
        Component: ProjectsLayout,
        children: [
          { index: true, Component: ProjectList },
          {
            path: ":projectId",
            Component: ProjectLayout,
            children: [
              { index: true, Component: ProjectOverview },
              { path: "tasks", Component: ProjectTasks },
              { path: "settings", Component: ProjectSettings },
            ],
          },
        ],
      },
      { path: "*", Component: NotFoundPage },
    ],
  },
];
```

Read it from the outside inward:

1. `RootLayout` is the shared shell.
2. Its index page is the home page at `/`.
3. `about` becomes `/about`.
4. `projects` becomes `/projects` and has its own layout.
5. `:projectId` matches a project ID under `/projects`.
6. `tasks` and `settings` are child pages for that project.

Each parent layout that should display child routes needs an `<Outlet />`.

## 7. Route objects can grow with the app

Route objects can later include route data and behavior:

```jsx
{
  path: "projects/:projectId",
  loader: projectLoader,
  action: projectAction,
  Component: ProjectPage,
  ErrorBoundary: ProjectErrorBoundary,
}
```

The loader can read route parameters before rendering; an action can process a mutation; an error boundary can display route errors. We will learn these features in upcoming chapters. They require a Data Router or Framework Mode; do not expect them to work just by adding them to a plain Declarative `<Routes>` tree.

Keep configuration outside component render when creating a Data Router. Router objects should not be recreated on every render. We will see the complete setup next.

## 8. `Component` versus `element`

The declarative `<Route>` API uses `element={<Page />}`. A route object may use `Component: Page` or, in supported contexts, `element: <Page />`.

```jsx
// Component reference
{ path: "about", Component: AboutPage }

// Element instance
{ path: "about", element: <AboutPage /> }
```

For route-object examples in this course, prefer `Component` to make it obvious that the value is a component function. Follow the type definitions and examples for the exact router version and mode installed in a real project.

## 9. Common mistakes

| Mistake | Better approach |
| --- | --- |
| Giving every child a leading slash without reason | Use child paths relative to their parent to express nesting clearly. |
| Forgetting `<Outlet />` in a layout | Add the outlet where child pages should appear. |
| Giving an index route a `path` | Use `{ index: true, Component: ... }`. |
| Adding children to an index route | Index routes are leaves; put children on a non-index parent. |
| Using a pathless layout when no shared UI is needed | Use a path-prefix route if you only need grouping. |
| Adding loaders to a plain declarative route tree and expecting them to run | Use a Data Router or Framework Mode for data APIs. |
| Recreating a Data Router configuration on every render | Define the router once outside component render. |

## 10. Practice exercises

### Exercise 1: Work out the URLs

Given a parent `{ path: "account", children: [{ path: "profile" }] }`, what URL does the child match under the app root?

**Answer:** `/account/profile`.

### Exercise 2: Choose an index route

You need a default page at `/dashboard` and a settings child at `/dashboard/settings`. Write the two child objects.

**Answer:**

```js
children: [
  { index: true, Component: DashboardHome },
  { path: "settings", Component: DashboardSettings },
]
```

### Exercise 3: Choose pathless or prefix

You want four pages to share a sidebar but do not want `account` added to their URLs. Which route kind fits?

**Answer:** A pathless layout route with a `Component`, `children`, and an `<Outlet />`.

### Exercise 4: Find why a child is invisible

The parent component renders a heading but not the matched child page. What likely needs to be added?

**Answer:** Add `<Outlet />` to the parent at the position where child route content should render.

### Exercise 5: Data API mode

Can a `loader` on a route object run if those routes are only being rendered through a plain `<Routes>` component?

**Answer:** No. Route data APIs need a Data Router or Framework Mode setup.

## 11. Coding challenge: organize a reading app

Design route objects for:

- `/` home page.
- `/books` list inside a shared `LibraryLayout`.
- `/books/:bookId` book details with a nested `/reviews` child.
- A catch-all not-found page.

### One possible solution

```jsx
const routes = [
  {
    path: "/",
    Component: RootLayout,
    children: [
      { index: true, Component: HomePage },
      {
        path: "books",
        Component: LibraryLayout,
        children: [
          { index: true, Component: BookList },
          {
            path: ":bookId",
            Component: BookLayout,
            children: [
              { index: true, Component: BookDetails },
              { path: "reviews", Component: BookReviews },
            ],
          },
        ],
      },
      { path: "*", Component: NotFoundPage },
    ],
  },
];
```

The root layout, library layout, and book layout should each render `<Outlet />`. Add navigation links and verify the paths by hand before building the router: `/`, `/books`, `/books/42`, and `/books/42/reviews`.

## Chapter checklist

- [ ] I can read a route-object tree from parent to child.
- [ ] I know the difference between an index route and a path route.
- [ ] I can explain a pathless layout and a path-prefix route.
- [ ] I know nested layout components need `<Outlet />`.
- [ ] I know route data properties require Data or Framework mode.

## Further reading

- [React Router: Data Mode routing](https://reactrouter.com/start/data/routing)
- [React Router: Route Objects](https://reactrouter.com/start/data/route-object)
- [React Router: `createBrowserRouter`](https://reactrouter.com/api/data-routers/createBrowserRouter)
