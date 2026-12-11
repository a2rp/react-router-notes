# Chapter 029: Framework Mode Concepts and Project Setup

## What you will learn

React Router can be a small routing library inside a React app, or it can provide the structure for a complete web application. This chapter introduces **Framework Mode**: what it adds, how it compares with the other modes, how to create a starter project, and how the main files fit together.

By the end, you should be able to:

- Explain Declarative, Data, and Framework modes in simple terms.
- Identify the extra features Framework Mode provides.
- Create and run a React Router Framework Mode starter.
- Read a basic route configuration and route module.
- Describe the difference between SPA rendering, server rendering, and pre-rendering.

## 1. React Router has three modes

React Router offers three ways to build an app. They share core routing ideas, but each mode adds more built-in application features.

| Mode | Main purpose | Common starting API |
| --- | --- | --- |
| Declarative | Match URLs to React components and navigate | `<BrowserRouter>`, `<Routes>`, `<Route>` |
| Data | Add route loaders, actions, pending states, and fetchers | `createBrowserRouter()`, `<RouterProvider>` |
| Framework | Add route modules, build integration, generated types, and rendering choices | React Router Vite plugin |

In Declarative Mode, you describe which component matches a URL. You decide how that component gets data. Data Mode adds a router-managed data lifecycle: a route can load data before rendering and handle mutations through actions. Framework Mode builds on those ideas and provides tooling and conventions for an entire application.

Imagine three levels of help:

1. **Declarative:** “Show this component for this path.”
2. **Data:** “Also load this route's data and manage its navigation state.”
3. **Framework:** “Also organize route modules, generate route types, split route code, and support different rendering and deployment strategies.”

More built-in help can reduce setup work. A lower-level mode can give you more control over your app's bundler and server. None of the modes is automatically best for every project.

## 2. What Framework Mode adds

Framework Mode uses a Vite plugin and the **Route Module API**. A route module is a file that describes a route's UI and, when needed, its data and other behavior. It can export a page component, a loader, an action, metadata, stylesheet links, or an error boundary.

Framework Mode can provide:

- Route-level data loading, mutations, and revalidation.
- Generated TypeScript types for route parameters and data.
- Automatic route-based code splitting.
- Configurable SPA rendering, server-side rendering (SSR), or static pre-rendering.
- Route-level pending UI and error handling.
- A Vite development server and build pipeline integrated with React Router.

These are capabilities. You do not need to use every feature in your first project, and choosing Framework Mode does not mean SSR is mandatory. Start with the simplest rendering setup that fits the app, then add more when you have a reason.

### Example: UI and route data together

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

`getProduct()` is an application function that you would write to read from an API or database. The loader obtains route data. The default export is the component that displays it. The generated `Route` types help describe the arguments and props for this module.

This example uses Framework Mode route module conventions. Data Mode also supports loaders, but its route configuration and component wiring look different. Avoid mixing code from different modes without understanding which router API your project uses.

## 3. Create and run a starter project

The official starter command creates a Framework Mode project:

```bash
npx create-react-router@latest my-router-app
cd my-router-app
npm install
npm run dev
```

The generator may ask questions or use a template. Follow the generated README for the exact commands and scripts included in your project. When the development server starts, it prints a local address. Open that address in your browser; the default is commonly `http://localhost:5173`.

To verify the starter:

1. Open the local address and confirm that the starter page renders.
2. Find the route component containing a heading.
3. Change the heading and save the file.
4. Confirm that the development server notices the change.
5. Stop the server with `Ctrl+C` in the terminal.

This checks that dependencies installed, the app runs, and the development workflow is active. Chapter 030 covers Vite configuration and the daily development cycle in more depth.

## 4. Recognize the project structure

Templates can change, so use the README generated with your starter as the final guide. A common project has files similar to these:

```text
my-router-app/
├── app/
│   ├── root.tsx
│   ├── routes.ts
│   └── routes/
│       ├── home.tsx
│       └── about.tsx
├── public/
├── react-router.config.ts
├── vite.config.ts
├── package.json
└── tsconfig.json
```

| File or folder | What it is for |
| --- | --- |
| `app/root.tsx` | The root route and shared document structure. It is where the active route content is rendered. |
| `app/routes.ts` | Route configuration: URL patterns connected to route module files. |
| `app/routes/` | A common place for page-level route modules. Templates may use a different arrangement. |
| `public/` | Static files such as a favicon or `robots.txt`. |
| `react-router.config.ts` | Framework options, including settings such as server rendering. |
| `vite.config.ts` | Vite configuration and the React Router plugin. |
| `package.json` | Dependencies and project commands such as `dev`, `build`, and `start`. |
| `tsconfig.json` | TypeScript compiler settings. |

The files in `app/routes/` are not just React components. A route module can also provide data-loading and mutation functions or other route behavior. Later chapters cover those exports one at a time.

## 5. Connect URL patterns to route modules

A route configuration tells React Router which module belongs to a URL pattern. For example:

```ts
// app/routes.ts
import { index, route } from "@react-router/dev/routes";

export default [
  index("./routes/home.tsx"),
  route("about", "./routes/about.tsx"),
  route("products/:productId", "./routes/product.tsx"),
];
```

This describes three routes:

- `/` uses `home.tsx`.
- `/about` uses `about.tsx`.
- `/products/42` uses `product.tsx`, with `42` available as the `productId` route parameter.

The `index()` and `route()` helpers are used in the route configuration file. They are not components and do not go inside JSX. Chapter 031 will compare explicit route configuration with file-based route conventions.

### A minimal route module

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

The `default` export supplies the route's page component. A route can begin with only a component. Add a `loader`, `action`, or error boundary when the route needs that behavior.

## 6. Follow a request through the app

Suppose someone opens `/products/42`:

1. The browser requests the URL.
2. React Router matches it to `products/:productId`.
3. If the route has a loader, React Router runs it in the environment appropriate to the app's rendering setup.
4. The route component receives the route's data and displays the product.
5. When the visitor navigates to another page, React Router handles the transition and updates route data as needed.

In SSR, a server can render HTML for the initial request, and the browser later hydrates it so React can handle interactions. In SPA rendering, the browser renders the app without the server rendering each route's HTML. Static pre-rendering creates HTML for known paths during the build.

All three strategies use the same useful route mental model: **match the URL, prepare route data, render route UI**. They differ in when and where the HTML is generated and what your hosting environment must provide.

## 7. Understand the rendering choices

### SPA rendering

The browser downloads the app and renders the route UI. This can fit apps that already have an API server or depend heavily on browser-only behavior. The host must still serve the app entry point for client-side routes.

### Server-side rendering (SSR)

A server renders HTML for a request. It can send useful page markup before the browser has finished downloading JavaScript. SSR requires a compatible server runtime and care around code that assumes browser globals such as `window` or `document`.

### Static pre-rendering

The build creates HTML for selected, known paths ahead of time. This can suit content pages whose paths are known during the build. A purely static host cannot run server loaders or actions at request time unless the app also has a server or API for those needs.

Rendering choice can affect initial display, search indexing, hosting, and data access. Choose based on the app's needs, not because one option is always superior. Framework Mode lets a project configure the strategy it needs.

## 8. When Framework Mode is a good fit

Framework Mode is a helpful choice when you want React Router to provide a structured foundation for a full application and you are open to using its build integration. It is especially useful when route data, route actions, generated types, and code splitting fit your app.

Data Mode may be a better fit when you want loaders, actions, and fetchers but prefer to own your bundler and server integration. Declarative Mode may fit a small client-side app where you want URL matching and navigation, and your app already has a separate data strategy.

For example:

- A small settings widget embedded in an existing site may need only Declarative Mode.
- A dashboard with route loaders, but a company-owned custom bundler, may use Data Mode.
- A new multi-page React application that wants integrated routes, data, types, and build support may use Framework Mode.

These are starting points, not strict rules. You can evolve an application as its needs become clearer.

## 9. Common beginner mistakes

| Mistake | Better approach |
| --- | --- |
| Assuming Framework Mode forces SSR | Framework Mode supports multiple rendering strategies. Configure the one your project needs. |
| Mixing `<BrowserRouter>` examples with route-module examples | Identify the mode and top-level router API before copying an example. |
| Assuming a route filename automatically creates a URL | Check `app/routes.ts` or the file-based routing convention configured by the project. |
| Putting a database password in a component or browser bundle | Keep secrets and server-only database access on the server. |
| Adding every feature before building a page | Begin with a route component, then add data or rendering features when useful. |
| Treating a development server as the production server | Run the build and follow the deployment instructions for the selected hosting target. |
| Assuming a generated project can be deployed anywhere without changes | Check the generated template's runtime and deployment requirements. |

## 10. Practice exercises

### Exercise 1: Identify the mode

You find this entry point:

```tsx
<BrowserRouter>
  <App />
</BrowserRouter>
```

Which mode's common starting API is shown?

**Answer:** Declarative Mode.

### Exercise 2: Choose a mode

You want route loaders and actions, but your team wants to manage its own bundler integration. Which mode is a reasonable starting point?

**Answer:** Data Mode. It provides data-router features while leaving more bundler and server decisions to the project.

### Exercise 3: Read the route map

What URL pattern is described by `route("products/:productId", "./routes/product.tsx")`?

**Answer:** A URL such as `/products/42`. The value `42` is the `productId` parameter.

### Exercise 4: Find the page component

In a route module, which export provides its page component: `loader` or `default`?

**Answer:** `default`. A `loader` provides data for the route.

### Exercise 5: Rendering choice

Does using Framework Mode mean every route must be server-rendered?

**Answer:** No. The project can be configured for SPA rendering, SSR, static pre-rendering, or a combination supported by its setup.

### Exercise 6: Verify the generated app

Name two checks you should make after running the starter.

**Answer:** Open the local URL and confirm the page loads; edit a heading and verify the development server updates the page. Stopping the server with `Ctrl+C` is another useful check.

## 11. Challenges with solutions

### Challenge A: Add an About page

Create a page component and connect it to `/about`.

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

Run the development server and visit `/about`. If your generated starter uses different file paths, adapt the example to that structure.

### Challenge B: Plan a recipe route map

Create routes for a home page, a recipe list, and one recipe selected by ID.

**One solution:**

```ts
import { index, route } from "@react-router/dev/routes";

export default [
  index("./routes/home.tsx"),
  route("recipes", "./routes/recipes.tsx"),
  route("recipes/:recipeId", "./routes/recipe.tsx"),
];
```

This describes `/`, `/recipes`, and a path such as `/recipes/pasta-101`. The recipe page can read `recipeId` from generated route parameters in a later chapter.

### Challenge C: Explain Framework Mode

Explain Framework Mode in two or three sentences to a teammate.

**Example answer:** Framework Mode combines React Router with a Vite plugin and route modules to organize an application. It adds generated route types, code splitting, data APIs, and configurable rendering strategies. It builds on React Router's data-routing foundation.

## 12. Chapter recap

- Declarative Mode focuses on matching routes and navigation.
- Data Mode adds route loaders, actions, and data-related UI states.
- Framework Mode adds build integration, route modules, generated types, and rendering choices.
- The starter command creates a working project; inspect its README and structure before making changes.
- Framework Mode does not require SSR.
- A route configuration maps URL patterns to modules; a module can export a component and other route behavior.
- Choose the mode based on how much of the application structure you want React Router to provide.

## Further reading

- [Picking a Mode](https://reactrouter.com/start/modes)
- [Framework Mode: Installation](https://reactrouter.com/start/framework/installation)
- [Framework Mode: Routing](https://reactrouter.com/start/framework/routing)
- [Route Module API](https://reactrouter.com/start/framework/route-module)

## What's next

Chapter 030 covers the Vite configuration and the day-to-day development workflow for a Framework Mode project.
