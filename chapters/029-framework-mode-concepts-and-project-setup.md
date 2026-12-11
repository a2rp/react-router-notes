# Chapter 029: Framework Mode Concepts and Project Setup

## What you will learn

React Router can be used as a small router inside a React app or as the foundation of a complete web application. In this chapter, we introduce **Framework Mode**: what it adds, when to choose it, how a generated project is organized, and how a request travels through the app.

By the end, you should be able to:

- Compare Declarative, Data, and Framework modes.
- Explain what the React Router Vite plugin does.
- Recognize the main files in a Framework Mode project.
- Create a starter project and run it locally.
- Choose a mode that fits a small project.

## 1. The three React Router modes

React Router has three modes. They share routing ideas, but each mode adds more built-in application features.

| Mode | Main job | Common starting API |
| --- | --- | --- |
| Declarative | Match URLs to React components and navigate between them | `<BrowserRouter>`, `<Routes>`, `<Route>` |
| Data | Add route loaders, actions, pending states, and fetchers | `createBrowserRouter()`, `<RouterProvider>` |
| Framework | Add a Vite-powered app structure, route modules, generated types, code splitting, and server/static rendering options | React Router Vite plugin and route modules |

Declarative mode is useful when you want routing and already manage data fetching and app structure yourself. Data mode adds router-managed data loading and mutations while leaving more bundler and server decisions to you. Framework mode uses the Data Mode foundation and adds conventions and tooling for building a whole app.

Think of these as increasing levels of built-in help. More help can mean less setup work, while a lower-level mode gives you more control over how the app is assembled. You can build a useful client-rendered app in any of them; choosing Framework Mode does not force you to use server rendering.

## 2. What Framework Mode adds

Framework Mode is built around the React Router Vite plugin and the **Route Module API**. A route module is a file responsible for one route or part of your application. Depending on what that route needs, it can export a page component, a loader, an action, metadata, links, or an error boundary.

The plugin connects route configuration and route modules to Vite's development and build process. It can provide:

- Route-level data loading and mutations.
- Automatically generated route types.
- Automatic route code splitting.
- Server-side rendering (SSR), if configured for the app.
- Single-page application (SPA) output, if configured for the app.
- Static pre-rendering for selected paths, if configured for the app.
- Navigation state, revalidation, and route error handling.

These features are options and capabilities, not a promise that every project uses every rendering strategy. A Framework Mode project can start simply and adopt server rendering or pre-rendering when the project needs them.

### A useful comparison

Without a router, you might manually inspect the URL, fetch data in an effect, track loading state, and decide what page to show. In Framework Mode, a route can declare its data needs and UI together:

```tsx
// app/routes/products.$productId.tsx
import type { Route } from "./+types/products.$productId";

export async function loader({ params }: Route.LoaderArgs) {
  const product = await getProduct(params.productId);
  return { product };
}

export default function ProductPage({ loaderData }: Route.ComponentProps) {
  return (
    <main>
      <h1>{loaderData.product.name}</h1>
      <p>${loaderData.product.price}</p>
    </main>
  );
}
```

This is a Framework Mode example. `getProduct()` represents a function you provide to read from an API or database. The route module describes the data and page; React Router and the framework build process connect them.

## 3. Start a project

The official starter command creates a React Router project. In a terminal, choose a folder where you keep projects and run:

```bash
npx create-react-router@latest my-router-app
cd my-router-app
npm install
npm run dev
```

The starter may ask questions or use a template depending on the current release. Follow the generated README for the exact scripts and requirements in that project. Open the local URL printed by the development server, often `http://localhost:5173`.

To use a different package manager, follow its equivalent commands and the starter's instructions. The important idea is that the generator prepares React Router, Vite, route configuration, and starter files together. Chapter 030 explains the Vite configuration and development commands in more detail.

### Verify the starter

After the server starts:

1. Open the printed local address in a browser.
2. Confirm that the starter page appears.
3. Change one heading in a route component and save.
4. Confirm that the browser updates without manually rebuilding.
5. Stop the server with `Ctrl+C` in the terminal.

This confirms that the project installs, runs, and watches source files.

## 4. Recognize the starter structure

Generated templates can change, so use the project README and current docs as the source of truth. A common Framework Mode project contains files like these:

```text
my-router-app/
├── app/
│   ├── root.tsx
│   ├── routes.ts
│   └── routes/
│       └── home.tsx
├── public/
├── react-router.config.ts
├── vite.config.ts
├── package.json
└── tsconfig.json
```

| File or folder | Purpose |
| --- | --- |
| `app/root.tsx` | The application root: shared document structure and the place where route content is rendered. |
| `app/routes.ts` | Declares which URL patterns use which route modules. Some projects use file-based route conventions instead. |
| `app/routes/` | Holds page-level route modules. The generated starter may arrange routes differently. |
| `public/` | Static files served directly, such as a favicon or robots file. |
| `react-router.config.ts` | Framework-specific options, such as whether server rendering is enabled. |
| `vite.config.ts` | Vite configuration, including the React Router plugin. |
| `package.json` | Dependencies and scripts such as `dev`, `build`, and `start`. |
| `tsconfig.json` | TypeScript compiler settings. |

The route modules are not ordinary React components only. They may also export data functions and route metadata. Later chapters study route configuration, route module exports, loaders, actions, and generated types separately.

## 5. How a URL becomes a page

Suppose a visitor opens `/products/42`.

1. The browser requests that URL from the app.
2. React Router matches the URL against the route configuration.
3. If the route has a loader, the framework runs it in the appropriate environment for the selected rendering setup.
4. The route component receives its route data and renders the page.
5. When the visitor navigates to another route, React Router handles the transition and updates the route data as needed.

In SSR mode, the server can render the first HTML response and the browser later hydrates it so React can handle interactions. In SPA mode, the browser renders the app without server-rendering each route's HTML. Static pre-rendering creates HTML files for known paths during a build. These options affect deployment and rendering, but the route mental model—match URL, load route data, render route UI—remains useful.

## 6. Route configuration at a glance

A route configuration connects URL patterns to module files. For example:

```ts
// app/routes.ts
import { index, route } from "@react-router/dev/routes";

export default [
  index("./routes/home.tsx"),
  route("about", "./routes/about.tsx"),
  route("products/:productId", "./routes/product.tsx"),
];
```

This maps `/` to the home page, `/about` to the about page, and `/products/42` to a product page whose route parameter is `productId`. The route builder functions are imported from the development package and are used in the route configuration file—not inside a page component.

Framework Mode can also use file-based route conventions through an additional package. Do not assume that the route filename alone creates a route unless your project has configured that convention. Chapter 031 compares route configuration and file-based routing.

## 7. Rendering choices in plain language

- **SPA rendering:** the browser downloads the app and renders route UI there. This can fit apps that rely on client-side APIs or already have an API server.
- **SSR:** a server renders HTML for a request. This can deliver useful page markup before browser JavaScript finishes loading, but it requires a server-compatible deployment and careful separation of server-only code.
- **Static pre-rendering:** the build creates HTML for known paths ahead of time. This can work well for content that changes infrequently or has a known set of routes.

These strategies can affect SEO, first render, hosting, and data access. They are architectural choices. Pick them based on the application and hosting target rather than assuming one strategy is always best. A client-only starter is perfectly reasonable while learning route modules.

## 8. A small route-module example

Here is a simple route module without server data:

```tsx
// app/routes/about.tsx
export default function AboutPage() {
  return (
    <main>
      <h1>About this project</h1>
      <p>This is my first Framework Mode route.</p>
    </main>
  );
}
```

Connect it in `app/routes.ts`:

```ts
import { index, route } from "@react-router/dev/routes";

export default [
  index("./routes/home.tsx"),
  route("about", "./routes/about.tsx"),
];
```

Now `/about` matches the `about.tsx` module. A route file does not need to export every possible feature. Start with a component and add a loader, action, or error boundary only when the route needs one.

## 9. Common beginner mistakes

| Mistake | Better understanding |
| --- | --- |
| Thinking Framework Mode means SSR is mandatory | Framework Mode supports multiple rendering strategies; configure the one the app needs. |
| Mixing examples from different modes | Check whether an example uses `<BrowserRouter>`, `createBrowserRouter()`, or Framework route modules. |
| Expecting every filename in `app/routes` to become a route automatically | Route configuration or an explicitly installed convention determines the mapping. |
| Putting database credentials in browser code | Keep private secrets and server-only access in server-only modules and environment variables. |
| Editing generated configuration without understanding it | Learn the purpose of each setting and make one intentional change at a time. |
| Assuming a local starter is production-ready | Choose a deployment adapter/host, configure environment variables, and run a production build. |
| Importing server-only modules into components that run in the browser | Keep server data access on the server and pass safe results through route data. |

## 10. Practice exercises

### Exercise 1: Identify the mode

You see this app entry:

```tsx
<BrowserRouter>
  <App />
</BrowserRouter>
```

Which mode's common starting API is this?

**Answer:** Declarative Mode.

### Exercise 2: Match the feature

Choose the best fit: “I need route-level loaders and actions, but I want to manage my own bundler setup.”

**Answer:** Data Mode is a natural fit. It provides data-router features while leaving bundler and server integration to the project.

### Exercise 3: Find the route file

In a project, `app/routes.ts` contains `route("about", "./routes/about.tsx")`. What URL does this route match?

**Answer:** `/about`.

### Exercise 4: Choose an export

Which export creates the route's visible page component: `loader` or `default`?

**Answer:** The route module's `default` export is its page component. A `loader` reads data for that route.

### Exercise 5: Rendering strategy

Does selecting Framework Mode automatically mean that every page must be server-rendered?

**Answer:** No. Framework Mode supports different strategies, including SPA behavior, SSR, and static pre-rendering, depending on project configuration.

### Exercise 6: Starter verification

Name two checks you can perform after creating and running the starter project.

**Answer:** Open the printed local URL and confirm the page loads; edit a heading and save to confirm the development server notices the change. Other valid checks include stopping the server with `Ctrl+C` or reviewing the generated project README.

## 11. Challenges with solutions

### Challenge A: Add an About route

Create an `about.tsx` page that renders a heading and short paragraph, then add a route for `/about`.

**One solution:**

```tsx
// app/routes/about.tsx
export default function AboutPage() {
  return (
    <main>
      <h1>About</h1>
      <p>I am learning React Router Framework Mode.</p>
    </main>
  );
}
```

```ts
// app/routes.ts
import { index, route } from "@react-router/dev/routes";

export default [
  index("./routes/home.tsx"),
  route("about", "./routes/about.tsx"),
];
```

Start the development server and visit `/about`. Adapt the imports or starter paths to match the files generated in your own project.

### Challenge B: Sketch a small route map

Plan routes for a recipe app with a home page, a recipe list, and an individual recipe page with an ID.

**One solution:**

```ts
import { index, route } from "@react-router/dev/routes";

export default [
  index("./routes/home.tsx"),
  route("recipes", "./routes/recipes.tsx"),
  route("recipes/:recipeId", "./routes/recipe.tsx"),
];
```

This matches `/`, `/recipes`, and `/recipes/abc123`. The recipe page can read `recipeId` from its generated route params when you study route modules in the next chapters.

### Challenge C: Explain Framework Mode to a teammate

Explain in two or three sentences what Framework Mode contributes.

**Example answer:** Framework Mode uses React Router's Vite plugin and route modules to organize routes, data, and UI. It adds generated route types, code splitting, and configurable rendering options such as SPA, SSR, or static pre-rendering. It builds on React Router's data-routing features.

## 12. Chapter recap

- Declarative Mode focuses on matching routes and navigating.
- Data Mode adds route loaders, actions, and related data states.
- Framework Mode adds the Vite plugin, route modules, generated types, and build/rendering strategies.
- The project generator gives you a working starting structure; inspect its README and configuration before changing it.
- Rendering strategy is a project choice. Framework Mode does not require every app to use SSR.
- A route configuration maps URL patterns to route modules, and a route module can export a UI component and other route behavior.

## Further reading

- [Picking a Mode](https://reactrouter.com/start/modes)
- [Framework Mode: Installation](https://reactrouter.com/start/framework/installation)
- [Framework Mode: Routing](https://reactrouter.com/start/framework/routing)
- [Route Module API](https://reactrouter.com/start/framework/route-module)

## What's next

Chapter 030 explores the Vite configuration and day-to-day development workflow behind a Framework Mode project.
