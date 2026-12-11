# Chapter 006: Route Matching, Index Routes, and Wildcards

## Goals

By the end of this chapter, you will be able to:

- Read a route pattern and predict which URLs it can match.
- Use an index route as the default child page for a parent route.
- Add a wildcard route for unmatched paths or a group of nested paths.
- Distinguish an index route from a route with an empty or repeated path.
- Test route matching with concrete example URLs.

## 1. Route matching compares URL patterns with the current path

In Declarative mode, `Routes` examines its `Route` children and renders the matching route branch. A simple route matches one path:

```jsx
<Routes>
  <Route path="/about" element={<AboutPage />} />
</Routes>
```

If the current pathname is `/about`, the page can render. The query string and fragment are different URL parts and do not form part of this simple path pattern:

```text
/about?from=home#team
  path:      /about
  query:     from=home
  fragment:  team
```

## 2. A route table is easier to reason about as examples

```jsx
<Routes>
  <Route path="/" element={<HomePage />} />
  <Route path="/courses" element={<CourseListPage />} />
  <Route path="/help" element={<HelpPage />} />
  <Route path="*" element={<NotFoundPage />} />
</Routes>
```

| Pathname | Matching screen |
| --- | --- |
| `/` | `HomePage` |
| `/courses` | `CourseListPage` |
| `/help` | `HelpPage` |
| `/contact` | `NotFoundPage` |

When a URL has more detailed possibilities, define the route structure rather than building a long chain of path checks inside one component.

## 3. Use an index route for the default child page

Suppose `/dashboard` is a parent area. It needs a default overview, plus a settings page. An index route renders at the parent's own URL:

```jsx
import { Route, Routes } from 'react-router';
import { DashboardLayout } from './DashboardLayout.jsx';
import { DashboardHome } from './DashboardHome.jsx';
import { DashboardSettings } from './DashboardSettings.jsx';

export function AppRoutes() {
  return (
    <Routes>
      <Route path="dashboard" element={<DashboardLayout />}>
        <Route index element={<DashboardHome />} />
        <Route path="settings" element={<DashboardSettings />} />
      </Route>
    </Routes>
  );
}
```

Here, `/dashboard` selects the index child, while `/dashboard/settings` selects the settings child. In Declarative mode, the parent layout needs an `<Outlet />` for its child UI to appear; Chapter 007 explains that layout relationship.

An index route is a default child of a route. It has no `path`, and it cannot have children. If you need a child route below it, create a regular route or a layout route.

## 4. Use a wildcard as a not-found route

A route whose path is `*` can catch paths for which no more specific route matches:

```jsx
<Routes>
  <Route path="/" element={<HomePage />} />
  <Route path="/courses" element={<CourseListPage />} />
  <Route path="*" element={<NotFoundPage />} />
</Routes>
```

Make the not-found page useful. Tell the user the address was not recognized and provide a link back to a known section:

```jsx
import { Link } from 'react-router';

function NotFoundPage() {
  return (
    <main>
      <h1>Page not found</h1>
      <p>Check the address or return to the course list.</p>
      <Link to="/courses">Browse courses</Link>
    </main>
  );
}
```

The wildcard route is UI behavior. In a server-rendered app, a real not-found response status is also important; rendering a 404-looking page does not automatically guarantee the HTTP response status is 404.

## 5. Use a splat for a variable path tail

A pattern ending in `/*` matches a path and any remaining segments after it:

```jsx
<Routes>
  <Route path="/files/*" element={<FileBrowserPage />} />
</Routes>
```

This can match:

```text
/files
/files/manual.pdf
/files/guides/setup/step-one
```

The wildcard tail can be read from router params in contexts that support `useParams`:

```jsx
import { useParams } from 'react-router';

function FileBrowserPage() {
  const { '*': filePath } = useParams();
  return <p>Requested file path: {filePath || '(root)'}</p>;
}
```

Treat the value as user-controlled input. Validate it before using it to select server files or query protected data. The route pattern does not make file access safe.

## 6. Route specificity and overlapping patterns

Routes can overlap. A literal path such as `/courses/new` and a dynamic path such as `/courses/:courseId` could both look plausible for the same URL. React Router's route matching is designed to choose a best matching branch rather than making you write nested `if` statements. Still, clear route design is easier to understand:

```jsx
<Routes>
  <Route path="/courses/new" element={<NewCoursePage />} />
  <Route path="/courses/:courseId" element={<CourseDetailsPage />} />
  <Route path="*" element={<NotFoundPage />} />
</Routes>
```

Test important overlaps explicitly, especially when adding optional or wildcard segments. Do not rely on an assumption that the first JSX line always wins.

## 7. Optional segments and splats

React Router supports optional segments such as `:lang?` and splats such as `files/*`. These patterns can be useful but make a route tree more flexible and sometimes less obvious. Prefer explicit routes when there are only a few known destinations.

For example, a language segment might be optional:

```jsx
<Route path=":lang?/categories" element={<CategoriesPage />} />
```

An explicit approach may be easier for a small app:

```jsx
<Route path="categories" element={<CategoriesPage />} />
<Route path=":lang/categories" element={<CategoriesPage />} />
```

Choose the simpler route design for the audience maintaining the app, and verify optional-segment behavior in the current version documentation.

## 8. Declarative, Data, and Framework notation

Declarative mode expresses routes as JSX `<Route>` elements inside `<Routes>`. Data mode expresses a similar route tree as route objects passed to `createBrowserRouter`. Framework mode defines route modules through its route configuration. The matching ideas are related, but the syntax and the APIs attached to each route are mode-specific.

Declarative example:

```jsx
<Routes>
  <Route path="courses" element={<CoursesLayout />}>
    <Route index element={<CourseListPage />} />
    <Route path=":courseId" element={<CoursePage />} />
  </Route>
</Routes>
```

Data mode equivalent shape:

```jsx
const router = createBrowserRouter([
  {
    path: 'courses',
    Component: CoursesLayout,
    children: [
      { index: true, Component: CourseListPage },
      { path: ':courseId', Component: CoursePage },
    ],
  },
]);
```

Do not mix the router providers or put route-object-only data APIs on a Declarative `<Route>` and expect them to work.

## 9. A matching checklist

For each URL, ask:

1. What is the pathname?
2. Is there a static route for it?
3. Does it belong to a nested route tree?
4. Is there a default index child?
5. Does a dynamic or splat segment intentionally match it?
6. If nothing matches, what friendly not-found UI appears?

For a server-rendered app, also ask which HTTP status the server returns for a missing resource.

## 10. Exercises with answers

### Exercise 1: Identify the index page

Given a `dashboard` route with an index child and a `settings` child, which URL shows the index child?

**Answer:** `/dashboard`. The index child renders at its parent's URL.

### Exercise 2: Match a splat

Which pattern can match `/docs/getting-started/install` and capture the tail after `/docs/`?

**Answer:** `/docs/*`. The remaining segments are captured in the splat parameter in APIs that expose route params.

### Exercise 3: Not found

What should happen at `/made-up` if the route table contains `/`, `/courses`, and `*`?

**Answer:** The wildcard route should render the not-found UI. A server-rendered app should also return an appropriate not-found HTTP status for a genuinely missing resource.

### Exercise 4: Overlapping patterns

Why should you test `/courses/new` after adding both `/courses/new` and `/courses/:courseId`?

**Answer:** Both patterns appear capable of matching the same path. Test the specific case and verify the intended route wins instead of relying on source order assumptions.

## 11. Challenges with answers

### Challenge A: Build a dashboard route tree

Create a route structure for `/dashboard`, `/dashboard/reports`, and `/dashboard/settings`, using an index page for the default.

**One possible answer:**

```jsx
<Routes>
  <Route path="dashboard" element={<DashboardLayout />}>
    <Route index element={<DashboardHome />} />
    <Route path="reports" element={<ReportsPage />} />
    <Route path="settings" element={<SettingsPage />} />
  </Route>
</Routes>
```

`DashboardLayout` must render an `<Outlet />` for the child page.

### Challenge B: Choose between explicit and optional paths

Your app supports exactly two paths, `/help` and `/en/help`. Which is clearer for a small course site?

**Answer:** Two explicit route entries can be easier for beginners to read. A shared optional language segment is also possible, but should be used only when it makes the route design clearer.

### Challenge C: Review an unsafe splat

A developer uses the `files/*` parameter directly as a filesystem path. What must be added?

**Answer:** The server must validate and authorize the requested file, prevent path traversal, constrain access to an allowed directory, and avoid treating the client-provided path as trusted. A route pattern alone is not a security check.

## Key takeaways

- `Routes` renders the best matching route branch for the current location.
- An index route is the default child and renders at the parent route's URL.
- A wildcard `*` can provide a fallback; a `prefix/*` pattern can capture a variable path tail.
- Route matching is not a security boundary; validate and authorize data access separately.
- Test overlapping, optional, and wildcard patterns with real example URLs.

## Further reading

- [React Router: Declarative routing](https://reactrouter.com/start/declarative/routing)
- [React Router: Route component](https://reactrouter.com/api/components/Route)
- [React Router: Routes component](https://reactrouter.com/api/components/Routes)
- [React Router: `useParams`](https://reactrouter.com/api/hooks/useParams)
- [React Router: Data-mode routing](https://reactrouter.com/start/data/routing)
