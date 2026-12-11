# Chapter 048: Migrating from React Router v6 and Remix

This chapter is a safe migration playbook. A migration is not a find-and-replace exercise: applications often depend on a specific router mode, server adapter, build tool, and version. First identify what you have, read the official upgrade guide for the target version, and upgrade in small, testable steps.

> **Version note:** React Router's supported versions and migration instructions change. These notes explain the migration approach and common v6/Remix concepts. Before changing dependencies, use the official migration pages linked at the end and check the requirements for the exact version you intend to install.

## Learning goals

You will learn to:

- inventory a React Router v6 or Remix v2 application before upgrading;
- distinguish Declarative, Data, and Framework Mode migration paths;
- plan small upgrades with tests and rollback points;
- identify common import, configuration, route, and server issues;
- avoid combining a framework adoption with an unrelated redesign.

## 1. Start with an inventory

Record these facts in a migration note before editing files:

- current React Router or Remix version;
- React, Node.js, Vite, and TypeScript versions;
- router mode: `<BrowserRouter>`, `createBrowserRouter`, or a route-module framework;
- build tool and deployment target;
- server adapter and any custom request handlers;
- route count, loaders/actions, sessions, and tests;
- any future flags or deprecated API warnings already enabled.

This matters because a small client-side v6 application and a Remix server-rendered application do not share the same upgrade path. The target version's minimum Node and React versions may also be higher than those in an older project.

## 2. Upgrade in checkpoints

Use checkpoints so a failure has a small cause and a clear rollback:

1. Create a branch and confirm the current app builds and its tests pass.
2. Update the current major release to its latest compatible minor/patch release.
3. Resolve deprecation warnings and enable recommended future flags, one at a time.
4. Upgrade the router packages according to the official guide.
5. Fix compiler errors and runtime warnings before changing architecture.
6. Verify navigation, forms, data loading, error routes, and deployment output.
7. Commit each stable checkpoint.

Do not update React, Vite, the router, the database client, and the deployment platform in one giant change unless the official guide requires it. Separate changes make regressions easier to isolate.

## 3. React Router v6 applications

React Router v6 apps commonly use one of these arrangements:

### Declarative routing

```tsx
import { BrowserRouter, Route, Routes } from "react-router-dom";

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/products/:productId" element={<Product />} />
      </Routes>
    </BrowserRouter>
  );
}
```

This style describes UI routes and is a gentle starting point. Many apps can upgrade dependencies and retain the same routing model. Do not introduce loaders/actions merely because the major version changed; adopt new capabilities as a separate planned step.

### Data routing

```tsx
import { createBrowserRouter, RouterProvider } from "react-router-dom";

const router = createBrowserRouter([
  { path: "/", Component: Home },
  { path: "/products/:productId", loader: productLoader, Component: Product },
]);

root.render(<RouterProvider router={router} />);
```

Data Router apps already use route loaders, actions, and `RouterProvider`. Review future flags and the new version's migration page for changed defaults. Test loader return values, redirects, error boundaries, and form revalidation.

### Package imports

In React Router v7, `react-router-dom` remains available as a compatibility re-export to help v6 applications upgrade. Current major-version guidance can change package boundaries: for example, the current v8 guide directs applications to import router APIs from `react-router` and DOM-specific APIs from `react-router/dom`. Follow the guide for your target version rather than applying that future import change to an older target.

```tsx
// Common in v6/v7 applications
import { Link, useNavigate } from "react-router-dom";

// Current v8 guidance separates core and DOM-specific imports
import { Link, useNavigate } from "react-router";
import { RouterProvider } from "react-router/dom";
```

Treat these as alternatives by version, not imports to combine. Check the current official upgrade guide before changing every import.

## 4. Remix v2 applications

Remix v2 and React Router Framework Mode share the route-module model, but migration still involves build configuration, package names, generated route types, and server/runtime setup. The documented path adopts the React Router Vite plugin and framework packages. A typical configuration conceptually changes from Remix's Vite plugin to React Router's plugin:

```ts
// React Router Framework Mode (check exact package versions/docs)
import { reactRouter } from "@react-router/dev/vite";
import { defineConfig } from "vite";

export default defineConfig({
  plugins: [reactRouter()],
});
```

Expect to review at least:

- package names and aligned versions for framework/runtime adapters;
- Vite plugin and configuration changes;
- the route configuration and route file conventions;
- generated `Route.*` types and type-generation scripts;
- server adapter entry points, request context, and deployment scripts;
- session storage, cookies, and environment variables;
- import paths for runtime APIs;
- build and start commands in CI and hosting configuration.

Keep route behavior stable while the toolchain changes. First make one representative route work end to end; then migrate remaining routes and remove obsolete dependencies only after the build and deployment succeed.

## 5. Migration checklist for a route

For each route, compare behavior before and after:

1. Does the same URL select the route, including nested and dynamic paths?
2. Does it render the same layout and child content?
3. Does the loader use request URL, params, cookies, and errors correctly?
4. Does the action validate input and return the same success/error outcome?
5. Do redirects preserve intended destinations?
6. Does browser back/forward still work?
7. Do pending states and error boundaries still appear?
8. Does the route work after a direct page refresh on the deployed host?

## 6. Common migration problems

### “Module not found” after a package update

Check the target version's package names and exports. Install the framework/runtime packages required by that mode, then update imports exactly as the official guide describes. Do not guess by copying imports from a different major release.

### The app builds locally but refresh returns 404 in production

The host may not be configured to serve the application entry point for route URLs. Framework/server-rendered apps need their server adapter. Static SPAs need an appropriate fallback rewrite. Test a deep link directly on the deployed host.

### Loader data is missing or stale

Check that route mode and loader conventions match the app. Verify loader responses, action revalidation, and errors. If optimizing revalidation, preserve defaults except for the exact case you intend to skip.

### Generated types fail

Run the framework's route type generation command from the project scripts, inspect the configured route tree, and ensure the generated types are not stale or accidentally committed from a different configuration.

### A Remix adapter no longer starts

Compare the adapter, request handler, environment bindings, and start script with the React Router adapter docs for the target runtime. Confirm that the deployed Node/runtime version satisfies the requirements.

## 7. Safe package-upgrade workflow

Use your package manager consistently. For example, with npm:

```bash
# Inspect current versions
npm ls react react-dom react-router react-router-dom

# After choosing an upgrade target from its official guide,
# update only the packages required for that target.
npm install
npm run typecheck
npm test
npm run build
```

The exact install command depends on your target major and whether you use Framework Mode. Do not run an unreviewed `@latest` command in a production repository: first check release compatibility, package alignment, and the lockfile diff.

## Exercises

### Exercise 1: Identify the mode

Your app has `<BrowserRouter>` and `<Routes>`, but no route `loader` or `action`. Which route style does it use?

**Answer:** Declarative Mode. Begin with that app's upgrade path; adopting Data or Framework Mode can be a later, separate decision.

### Exercise 2: Choose the first migration step

The app has failing tests before any package change. Should you update the router first?

**Answer:** No. Establish a passing baseline or document known failures first. Otherwise you cannot tell whether the upgrade caused them.

### Exercise 3: Deep-link failure

The homepage works after deployment, but refreshing `/products/42` returns the host's 404 page. What should you inspect?

**Answer:** Inspect server adapter or static-host fallback/rewrite configuration for deep routes. Also test the route URL directly on the deployed host.

## Challenges

### Challenge A: Build a migration inventory

Write down the mode, versions, build tool, runtime, deployment host, and test commands for a project you know.

**Sample answer:** “Data Mode; React Router 6.x; React 18; Node 20; Vite 5; deployed as a static SPA on a CDN with fallback rewrites; `npm run typecheck`, `npm test`, and `npm run build`.” The exact values must come from the actual repository.

### Challenge B: Create a route parity test

Pick a route with a form and define checks for the current and upgraded app.

**Sample answer:** Open the route directly; submit an invalid form and verify field errors; submit valid data and verify the server change and refreshed list; trigger an action error and verify the route boundary; use back/forward; reload the deep URL in production-like hosting.

## Key takeaways

- Determine router mode and runtime before choosing an upgrade path.
- Read requirements for the precise target version; package and import guidance evolves.
- Make a passing baseline and upgrade in small, tested checkpoints.
- Keep route behavior stable while changing packages and build configuration.
- Test deep links and deployed server behavior, not only local navigation.
- Treat Remix-to-Framework migration as a toolchain/server migration as well as a routing migration.

## Further reading

- [React Router: Updating from v7](https://reactrouter.com/upgrading/v7)
- [React Router: Adopting Framework Features from RouterProvider](https://reactrouter.com/upgrading/router-provider)
- [React Router API Reference: v6 and v7 documentation](https://api.reactrouter.com/)
- [React Router changelog](https://reactrouter.com/changelog)

**Next:** Chapter 049 is a troubleshooting guide for common routing, data, build, and deployment failures.
