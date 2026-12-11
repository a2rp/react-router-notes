# Chapter 003: Project Setup and Choosing a Router Mode

## Goals

By the end of this chapter, you will be able to:

- Check whether your computer is ready to run a React project.
- Choose Declarative, Data, or Framework mode based on the app's needs.
- Create a starter app without mixing setup instructions from different modes.
- Start the development server and find the entry files.
- Understand when to follow a template's setup instead of building from scratch.

> React Router's command names, package requirements, and supported Node versions can change. Check the current installation page and use the same package manager throughout a project.

## 1. Prerequisites

You should have:

- Node.js installed.
- A package manager such as npm (included with Node.js), pnpm, or Yarn.
- A code editor and terminal.
- Basic knowledge of JavaScript modules, React components, and JSX.

Check your tools:

```bash
node --version
npm --version
```

If the terminal says a command is not recognized, install or repair Node.js first, then open a fresh terminal. Do not copy a version number from an old tutorial; use the version required by the current template and your deployment environment.

## 2. Choose a mode before choosing a starter

React Router's features are organized into three modes. Choose one as your starting architecture:

| Mode | A good fit when | Typical setup |
| --- | --- | --- |
| Declarative | You need URL-to-component routing and already own the data layer | React app with `BrowserRouter`, `Routes`, and `Route` |
| Data | You want route loaders, actions, pending state, and revalidation, but want to control the rest of the app setup | React app with `createBrowserRouter` and `RouterProvider` |
| Framework | You want an integrated app framework with route modules, generated types, code splitting, and SPA/SSR/pre-render options | `create-react-router` project and Vite plugin |

Think about how much architecture you want the router to provide. Declarative mode is the most minimal. Data mode adds route data features. Framework mode adds project conventions and rendering options. A feature list alone does not determine the mode; also consider the server, deployment target, and team workflow.

## 3. Start in Declarative mode

If you already have a React app and only need routing, add the current React Router package:

```bash
npm install react-router
```

The current official setup uses imports from `react-router`. Many older React Router v6 tutorials use `react-router-dom`; when following them, check the exact version and package conventions before copying commands.

Wrap your React app in `BrowserRouter` near the entry point:

```jsx
// src/main.jsx
import React from 'react';
import ReactDOM from 'react-dom/client';
import { BrowserRouter } from 'react-router';
import App from './App.jsx';

ReactDOM.createRoot(document.getElementById('root')).render(
  <BrowserRouter>
    <App />
  </BrowserRouter>,
);
```

Then the app can declare route matches:

```jsx
// src/App.jsx
import { Route, Routes } from 'react-router';

function Home() {
  return <h1>Home</h1>;
}

function About() {
  return <h1>About</h1>;
}

export default function App() {
  return (
    <Routes>
      <Route path="/" element={<Home />} />
      <Route path="/about" element={<About />} />
    </Routes>
  );
}
```

This example intentionally covers only basic route rendering. It does not configure a server fallback for production hosting; deployment is covered later.

## 4. Create a Vite app for Declarative or Data mode

For a new client-side React app, Vite can provide the project and development server. The current CLI may prompt for framework and variant; select React and JavaScript or TypeScript according to your preference.

```bash
npm create vite@latest router-practice
cd router-practice
npm install
npm install react-router
npm run dev
```

Open the local address printed by Vite. Add the router setup to the app entry point. Keep the existing package manager lockfile and scripts; do not generate a second project inside the first one by running a starter command from the wrong directory.

For Data mode, use a router configuration with `createBrowserRouter` and render it with `RouterProvider`. The router should be created once outside React rendering:

```jsx
// src/router.jsx
import { createBrowserRouter } from 'react-router';
import Home from './pages/Home.jsx';
import About from './pages/About.jsx';

export const router = createBrowserRouter([
  { path: '/', Component: Home },
  { path: '/about', Component: About },
]);
```

```jsx
// src/main.jsx
import ReactDOM from 'react-dom/client';
import { RouterProvider } from 'react-router/dom';
import { router } from './router.jsx';

ReactDOM.createRoot(document.getElementById('root')).render(
  <RouterProvider router={router} />,
);
```

`RouterProvider` is the starting point for Data mode. Later chapters add loaders, actions, and pending UI to this route tree.

## 5. Start a Framework mode project

Framework mode has its own CLI starter and file conventions. Use the template maintained by React Router:

```bash
npx create-react-router@latest my-react-router-app
cd my-react-router-app
npm install
npm run dev
```

The project README and generated files explain the template's scripts and route structure. Do not replace Framework mode setup with `BrowserRouter` just because that is the first example in an older tutorial; framework projects use their configured router entry points and route modules.

Framework mode can be configured for different rendering strategies, but those strategies require compatible hosting. A static host and a runtime server have different responsibilities. Choose a starter based on how you intend to deploy, not only what runs locally.

## 6. Keep the three setups separate while learning

These setups are alternatives, not three wrappers that you normally stack around the same app:

```text
Declarative: BrowserRouter -> Routes / Route
Data:        RouterProvider -> createBrowserRouter route tree
Framework:   Vite plugin + route modules + framework entry points
```

You can migrate between modes or use APIs shared across modes, but follow a migration guide and understand the differences. Avoid putting a `BrowserRouter` around an app already rendered by a Data or Framework router; nested independent routers commonly cause “outside of a router” or duplicate navigation behavior.

## 7. A clean project setup checklist

After the starter runs:

1. Read the generated README and package scripts.
2. Find the application entry point and root component.
3. Confirm which React Router mode the code uses.
4. Add a simple home route and a second route.
5. Test a router link, browser Back, and a direct refresh.
6. Commit the lockfile that belongs to the package manager you chose.
7. Keep server secrets out of client code and public environment variables.

## 8. Common setup mistakes

### Following an older package import

A tutorial can show a package name or API from an older major version. Compare it with the current official guide and the version in your lockfile.

### Creating the router during render

For Data mode, create the router once outside the React tree. Recreating it on every render resets router state and is not the intended setup.

### Choosing Framework mode but using a Vite SPA recipe

Framework mode has route modules and a configured framework runtime. Follow the generated template and Framework docs instead of mixing it with a hand-built `BrowserRouter` setup.

### Assuming local development proves production deployment

The dev server can provide route fallbacks automatically. A production host may need an SPA rewrite or a server runtime. Test direct loading of nested paths after deployment.

## 9. Exercises with answers

### Exercise 1: Choose a mode

You have a React app with a separate data-fetching library and need only route matching and navigation. What is a reasonable starting mode?

**Answer:** Declarative mode. It provides basic URL-to-component routing without requiring route loaders and actions.

### Exercise 2: Choose a mode for route data

You want route-level loading, form actions, and pending navigation UI but do not want the React Router Vite framework conventions. Which mode fits?

**Answer:** Data mode. It uses a configured data router and `RouterProvider` while leaving more of the app architecture under your control.

### Exercise 3: Choose a starter

You want a new app with typed route-module APIs and a choice of SPA, server rendering, or pre-rendering. Which starter should you examine?

**Answer:** Framework mode, started with the current `create-react-router` template. Confirm that the deployment target supports the rendering strategy you choose.

### Exercise 4: Diagnose an import mismatch

Your current guide imports from `react-router`, while a 2022 tutorial imports from `react-router-dom`. What should you check?

**Answer:** Check the tutorial's React Router major version and the current official installation guide. Use the package/import convention for the version actually installed, rather than combining examples from different generations.

## 10. Challenges with answers

### Challenge A: Make a project decision

An existing Vite React app already fetches data in custom hooks. The team wants nested URLs but does not want to move data loading into the router yet. Which mode would you choose and why?

**One possible answer:** Declarative mode. It supplies route matching and navigation while the existing hooks remain responsible for data. The team can revisit Data mode later if route-managed loading and mutations become useful.

### Challenge B: Set up a Data mode learning app

List the core setup steps for a new Data mode practice project.

**Answer:** Create a React bundler project, install `react-router`, define one `createBrowserRouter` route tree outside React rendering, render it with `RouterProvider` from `react-router/dom`, and run the project's dev script. Add routes, then test direct loads and navigation.

### Challenge C: Review a generated project

You run `create-react-router` and see route files, Vite configuration, and a root module. What should you do before replacing files with a tutorial's `App.jsx`?

**Answer:** Read the starter README and identify its Framework mode entry points and conventions. Add a route using the generated structure and current Framework docs; do not overwrite framework wiring with an unrelated Declarative-mode skeleton.

## Key takeaways

- Choose a router mode based on how much routing, data, and framework behavior you want the library to own.
- Current official setup uses the `react-router` package for Declarative and Data modes; check installed-version docs before following older tutorials.
- Declarative starts with `BrowserRouter`; Data starts with a single `createBrowserRouter` and `RouterProvider`; Framework uses the generated Vite project and route modules.
- Use one package manager and preserve its lockfile.
- A working dev server does not prove that the deployed host handles direct nested URLs.

## Further reading

- [React Router: Picking a mode](https://reactrouter.com/start/modes)
- [React Router: Declarative mode installation](https://reactrouter.com/start/declarative/installation)
- [React Router: Data mode installation](https://reactrouter.com/start/data/installation)
- [React Router: Framework mode installation](https://reactrouter.com/start/framework/installation)
- [React Router: `createBrowserRouter`](https://reactrouter.com/api/data-routers/createBrowserRouter)
- [React Router: `RouterProvider`](https://reactrouter.com/api/data-routers/RouterProvider)
