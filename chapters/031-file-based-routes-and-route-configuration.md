# Chapter 031: File-Based Routes and Route Configuration

## What you will learn

In Framework Mode, a route needs a URL pattern and a route module. You can connect those pieces explicitly in `app/routes.ts`, or use a file naming convention that generates route configuration from files.

After this chapter, you will be able to:

- Read and write a small `app/routes.ts` configuration.
- Use `index`, `route`, `layout`, and `prefix` for common structures.
- Explain how file-based route names map to URLs.
- Recognize index, dynamic, nested, pathless, splat, and optional routes.
- Choose a routing convention that is understandable for your project.

## 1. Two ways to describe routes

### Explicit route configuration

You write the URL pattern and the module path next to each other in `app/routes.ts`:

```ts
import { index, route } from "@react-router/dev/routes";

export default [
  index("./routes/home.tsx"),
  route("about", "./routes/about.tsx"),
  route("products/:productId", "./routes/product.tsx"),
];
```

This is explicit: a reader can see that `/about` uses `about.tsx`, and `/products/42` uses `product.tsx` with a route parameter. This style is useful when you want the route tree to be visible in one place or when URL organization does not fit a simple filename scheme.

### File-based route configuration

React Router does not automatically turn every file into a route just because it is inside a directory. To use the file-based convention, install and configure `@react-router/fs-routes`:

```bash
npm install @react-router/fs-routes
```

Then configure `app/routes.ts`:

```ts
import type { RouteConfig } from "@react-router/dev/routes";
import { flatRoutes } from "@react-router/fs-routes";

export default flatRoutes() satisfies RouteConfig;
```

With this convention enabled, files in `app/routes/` are interpreted according to their names. For example, `_index.tsx` maps to `/` and `about.tsx` maps to `/about`.

These approaches are not an either/or rule. React Router allows a project to combine explicit routes with routes returned by `flatRoutes()`. Pick the simplest convention the team can follow consistently.

## 2. Explicit route helpers

The route helpers make common route structures easier to read.

### `route()` maps a path to a module

```ts
route("help", "./routes/help.tsx")
```

This describes `/help` and points to the file that implements it. A dynamic segment starts with a colon:

```ts
route("products/:productId", "./routes/product.tsx")
```

For `/products/42`, the route parameter is `productId` and its value is `"42"`.

### `index()` is the default child page

An index route renders at its parent's URL and does not add another path segment:

```ts
import { index, route } from "@react-router/dev/routes";

export default [
  route("account", "./routes/account.tsx", [
    index("./routes/account-home.tsx"),
    route("settings", "./routes/account-settings.tsx"),
  ]),
];
```

The index child appears at `/account`. The settings page appears at `/account/settings`. An index route cannot have children of its own.

### `layout()` adds a parent layout without adding a URL segment

```ts
import { index, layout, route } from "@react-router/dev/routes";

export default [
  layout("./routes/auth-layout.tsx", [
    route("login", "./routes/login.tsx"),
    route("register", "./routes/register.tsx"),
  ]),
];
```

The layout wraps the login and register pages, but its own presence does not create a URL segment. The layout module needs an `<Outlet />` where the matching child page should appear.

### `prefix()` adds a shared path prefix without adding a parent layout

```ts
import { index, prefix, route } from "@react-router/dev/routes";

export default [
  ...prefix("admin", [
    index("./routes/admin-home.tsx"),
    route("users", "./routes/admin-users.tsx"),
  ]),
];
```

This gives the child routes the `/admin` prefix. A prefix groups URL names; it does not itself create a route module or layout.

## 3. File-based route names

When using `flatRoutes()`, filenames express paths and, in many cases, nesting. The following examples use TypeScript extensions, but the convention also supports JavaScript variants.

### Basic and index routes

```text
app/routes/_index.tsx  -> /
app/routes/about.tsx   -> /about
```

The root route module, `app/root.tsx`, is the outer application route. These configured child routes render inside the root route's outlet.

### Dots make URL segments

A dot in the route filename represents a slash in the URL:

```text
app/routes/concerts.trending.tsx -> /concerts/trending
app/routes/help.contact.tsx      -> /help/contact
```

Dots can also express nesting. If `concerts.tsx` exists, routes beginning with `concerts.` are normally nested under it and render through its `<Outlet />`.

### Dynamic segments use `$`

```text
app/routes/products.$productId.tsx -> /products/:productId
```

The URL `/products/42` matches this module, and the parameter is named `productId`. In its loader, a route module can read `params.productId`:

```ts
export async function loader({ params }: Route.LoaderArgs) {
  return { productId: params.productId };
}
```

More than one dynamic segment is allowed, for example `reports.$year.$month.tsx`, with corresponding `year` and `month` parameters.

### Nested routes need a parent outlet

Consider these files:

```text
app/routes/projects.tsx
app/routes/projects._index.tsx
app/routes/projects.$projectId.tsx
```

They represent a projects parent route, the default page at `/projects`, and a project page such as `/projects/abc`. The parent must render an outlet:

```tsx
import { Outlet } from "react-router";

export default function ProjectsLayout() {
  return (
    <main>
      <h1>Projects</h1>
      <Outlet />
    </main>
  );
}
```

Without `<Outlet />`, the child route can match but its UI has nowhere to render within that parent.

### Pathless layout routes use a leading underscore

A leading underscore can create a layout group without adding that group's name to the URL:

```text
app/routes/_auth.tsx
app/routes/_auth.login.tsx
app/routes/_auth.register.tsx
```

The login route is `/login`, not `/_auth/login`. The `_auth.tsx` route can provide a shared layout around both pages. This is useful for a different visual shell, but a layout alone is not an authorization or security check.

### A trailing underscore can opt out of layout nesting

Sometimes the URL should contain a parent word while the page should use a different layout. A trailing underscore on a segment can separate path nesting from layout nesting. For example, `concerts_.mine.tsx` can map to `/concerts/mine` without nesting under `concerts.tsx`. Use this less common convention only when the intended UI hierarchy calls for it; otherwise, normal nested routes are easier to understand.

### Splat routes match the rest of a path

A `$` by itself is a splat segment:

```text
app/routes/files.$.tsx -> /files/*
```

It can match a remainder with slashes, such as `/files/manuals/router.pdf`. The value is available as `params["*"]`. A splat is useful for file paths or catch-all matching, but validate and authorize any requested resource on the server.

A catch-all `$.tsx` can render a not-found page. Set an appropriate 404 response in the route rather than assuming that matching any path automatically returns a 404 status.

### Optional segments use parentheses

Parentheses make a route segment optional:

```text
app/routes/($lang).about.tsx
```

This can match `/about` or `/en/about`. Optional segments can create ambiguous-looking patterns, especially when multiple dynamic segments are involved. Keep the set of possible URLs understandable and test each intended path.

## 4. Keep helper files from becoming routes

With file-based routing, route modules are discovered in the configured route directory. Put a helper next to the routes that use it, but make sure the naming and folder organization follow the convention. The file-route package supports options such as ignoring selected files and choosing a different route directory.

For example, an app can ignore a helper file that lives in the route directory:

```ts
import type { RouteConfig } from "@react-router/dev/routes";
import { flatRoutes } from "@react-router/fs-routes";

export default flatRoutes({
  ignoredRouteFiles: ["routes/helpers/**"],
}) satisfies RouteConfig;
```

An even simpler approach is to place general-purpose utilities outside `app/routes/`, such as in `app/utils/`, so they are not mistaken for route modules.

## 5. Combine route conventions when useful

You can keep a few routes explicit and generate another section from files:

```ts
import type { RouteConfig } from "@react-router/dev/routes";
import { route } from "@react-router/dev/routes";
import { flatRoutes } from "@react-router/fs-routes";

export default [
  route("health", "./health.ts"),
  ...(await flatRoutes({ rootDirectory: "file-routes" })),
] satisfies RouteConfig;
```

This can be useful during gradual adoption or when a part of the route tree has a special organization. Avoid combining conventions just to be clever; make it obvious to the next developer where to find a route.

## 6. Choose a convention

Use explicit route configuration when:

- You want the complete route map visible in one file.
- URL paths and folder names do not line up cleanly.
- Your team prefers explicit relationships over naming conventions.

Use file-based routing when:

- Your routes map naturally to module names.
- You prefer adding a route by creating a file.
- The team agrees on and understands the filename conventions.

The important rule is consistency. A clear route system makes it easier to answer three questions: **what URL matches, which module handles it, and which layout contains it?**

## 7. Common mistakes

| Mistake | Correction |
| --- | --- |
| Assuming any file in `app/routes/` becomes a route in every setup | File discovery requires `@react-router/fs-routes` and `flatRoutes()` or another explicit convention. |
| Using `index()` as if it added a path segment | An index route renders at its parent's URL. |
| Forgetting `<Outlet />` in a parent component | Nested child UI renders where the parent outlet appears. |
| Expecting a pathless `_auth` route to add `/_auth` to the URL | A leading underscore hides that layout segment from the URL. |
| Treating a layout as access control | Layouts affect rendering; loaders/actions and the server must enforce authorization. |
| Assuming a catch-all returns a 404 automatically | Set the intended HTTP status explicitly. |
| Using many optional and splat routes without tests | Write down examples of expected URLs and test them all. |

## 8. Practice exercises

### Exercise 1: Match a file to its URL

With `flatRoutes()` enabled, what URL does `app/routes/contact.tsx` represent?

**Answer:** `/contact`.

### Exercise 2: Dynamic parameter

What parameter is represented by `app/routes/books.$bookId.tsx`? What is its value at `/books/17`?

**Answer:** The parameter is `bookId`, and the value is `"17"`.

### Exercise 3: Index route

An `index()` route is a child of `/settings`. What URL does the index route render at?

**Answer:** `/settings`; it does not add a new segment.

### Exercise 4: Layout group

If `_account.login.tsx` is part of the file-route convention, does `_account` appear in the URL?

**Answer:** No. The leading underscore marks a pathless layout group, so the login URL is `/login`.

### Exercise 5: File routing setup

What package and helper commonly enable React Router's file-route convention?

**Answer:** Install `@react-router/fs-routes` and call `flatRoutes()` from `app/routes.ts`.

### Exercise 6: Parent route UI

What component should a nested parent render so its matched child can appear?

**Answer:** `<Outlet />`, imported from `react-router`.

## 9. Challenges with solutions

### Challenge A: Design a small course route tree

Create a home page, a course list, a course detail page, and a lesson page nested under a course.

**One explicit configuration:**

```ts
import { index, route } from "@react-router/dev/routes";

export default [
  index("./routes/home.tsx"),
  route("courses", "./routes/courses.tsx"),
  route("courses/:courseId", "./routes/course.tsx", [
    index("./routes/course-home.tsx"),
    route("lessons/:lessonId", "./routes/lesson.tsx"),
  ]),
];
```

This includes `/`, `/courses`, `/courses/react`, and `/courses/react/lessons/routing`. The `course.tsx` component needs an outlet to display its index or lesson child.

### Challenge B: Convert an URL plan into file names

Plan routes for `/`, `/team`, `/team/:memberId`, and `/help/contact` using file-based routing.

**One solution:**

```text
app/routes/_index.tsx
app/routes/team.tsx
app/routes/team.$memberId.tsx
app/routes/help.contact.tsx
```

Because `team.$memberId.tsx` is nested beneath `team.tsx`, the team parent can render an `<Outlet />`. The `help.contact.tsx` name maps its dot to a URL slash.

### Challenge C: Pick a safe not-found design

You create `$.tsx` for unmatched paths. What else should you do?

**Example answer:** Render a helpful not-found page and return an HTTP 404 status from the appropriate route data function. Also test a known route and an unknown route. Do not treat a catch-all as an authorization boundary.

## Chapter recap

- `app/routes.ts` maps URL patterns to route modules explicitly.
- `@react-router/fs-routes` plus `flatRoutes()` enables file naming conventions.
- `index` routes render at the parent URL; `route` adds a path; `layout` adds a UI parent without a URL segment; `prefix` adds shared path text without a parent UI route.
- In file routes, dots represent URL slashes, `$name` marks a parameter, and `_index` marks a root index.
- Nested route components render through `<Outlet />`.
- Pathless layouts organize UI but do not secure data.
- Choose a convention the team can read and maintain consistently.

## Further reading

- [Framework Routing](https://reactrouter.com/start/framework/routing)
- [File Route Conventions](https://reactrouter.com/how-to/file-route-conventions)
- [Route Configuration API](https://reactrouter.com/api/framework-conventions/routes.ts)

## What's next

Chapter 032 focuses on route modules: their component exports, type-safe props, and the other features a route file can provide.
