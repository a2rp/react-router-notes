# Chapter 004: Declarative Mode — `BrowserRouter`, `Routes`, and `Route`

## Goals

By the end of this chapter, you will be able to:

- Set up Declarative routing with one `BrowserRouter`.
- Connect URL paths to React components with `Routes` and `Route`.
- Add a fallback page and organize a small route table.
- Recognize the boundary of Declarative mode's `<Routes>` API.

> Examples use the current React Router package import, `react-router`. For another installed major version, check that version's official docs before copying imports.

## 1. The three basic pieces

- **`BrowserRouter`** connects React Router to the browser's history and current URL.
- **`Routes`** looks at the current location and renders the best matching route branch.
- **`Route`** describes a path pattern and the UI to render when it matches.

Keep one `BrowserRouter` near the top of a Declarative-mode app. Components that use router hooks or links must render inside the router context.

```jsx
// src/main.jsx
import ReactDOM from 'react-dom/client';
import { BrowserRouter } from 'react-router';
import App from './App.jsx';

ReactDOM.createRoot(document.getElementById('root')).render(
  <BrowserRouter>
    <App />
  </BrowserRouter>,
);
```

If you call `useNavigate`, `useLocation`, or render `Link` outside a router, React Router cannot find the context it needs and will report an error.

## 2. Connect paths to components

Render your route table inside `Routes`:

```jsx
// src/App.jsx
import { Route, Routes } from 'react-router';

function HomePage() {
  return <h1>Home</h1>;
}

function AboutPage() {
  return <h1>About this shop</h1>;
}

function ContactPage() {
  return <h1>Contact</h1>;
}

function NotFoundPage() {
  return <h1>Page not found</h1>;
}

export default function App() {
  return (
    <Routes>
      <Route path="/" element={<HomePage />} />
      <Route path="/about" element={<AboutPage />} />
      <Route path="/contact" element={<ContactPage />} />
      <Route path="*" element={<NotFoundPage />} />
    </Routes>
  );
}
```

The `element` prop receives JSX, so write `<AboutPage />`, not the component function `AboutPage` in this Declarative syntax. The `*` route acts as a fallback for locations that do not match a more specific route.

## 3. Understand the route table

This small route table defines four possible page results:

| Browser path | Rendered component |
| --- | --- |
| `/` | `HomePage` |
| `/about` | `AboutPage` |
| `/contact` | `ContactPage` |
| Any unmatched path | `NotFoundPage` |

`Routes` chooses a matching route branch. It is not a set of ordinary `if` statements that you should manually run in sequence. More advanced matching patterns—nested routes, index routes, parameters, and splats—are covered in later chapters.

## 4. Separate the route list from page components

As an app grows, move each page into a module and import it into the route file:

```text
src/
  main.jsx
  App.jsx
  pages/
    HomePage.jsx
    AboutPage.jsx
    NotFoundPage.jsx
```

```jsx
// src/App.jsx
import { Route, Routes } from 'react-router';
import HomePage from './pages/HomePage.jsx';
import AboutPage from './pages/AboutPage.jsx';
import NotFoundPage from './pages/NotFoundPage.jsx';

export default function App() {
  return (
    <Routes>
      <Route path="/" element={<HomePage />} />
      <Route path="/about" element={<AboutPage />} />
      <Route path="*" element={<NotFoundPage />} />
    </Routes>
  );
}
```

This keeps routing decisions visible without putting every screen's markup in one file. Use clear page names and keep reusable UI components in a separate folder if that helps the project.

## 5. A route path is not a file path

This route:

```jsx
<Route path="/help" element={<HelpPage />} />
```

does not require a file named `help.html`. React Router matches the browser location and renders the React component. A Framework-mode project has a different route-module/file relationship, introduced in later chapters.

## 6. Keep the router mode straight

The declarative `<Routes>` and `<Route>` components are useful for basic route matching. React Router's documentation notes that route elements inside `<Routes>` do not participate in Data/Framework route loaders, actions, or route-module features. If your app needs those, learn Data or Framework mode rather than expecting this route table to automatically load data.

Declarative mode is still useful when:

- Your existing app already has a data-fetching architecture.
- You need simple client-side route matching and navigation.
- You are learning routing fundamentals.

## 7. Test a route manually

Run the development server and try these checks:

1. Open `/` and confirm the home page appears.
2. Change the address bar to `/about` and press Enter.
3. Open an unknown path such as `/does-not-exist` and confirm the fallback appears.
4. Refresh each page and note whether the development server returns the app entry file.
5. Use the browser Back and Forward buttons after navigating between locations.

In this chapter, entering a path directly is a manual check; later chapters add router links and tests.

## 8. Common mistakes

### Missing `BrowserRouter`

`Routes` needs a router context. Wrap the app once at the entry point.

### Wrapping the app multiple times

Usually the application should have one top-level router. Avoid nesting independent `BrowserRouter` components; nested routes are described inside one router tree.

### Importing from an old package name

Newer documentation may use `react-router`, while older projects and tutorials may use `react-router-dom`. Match the installed version and official guide rather than mixing package versions.

### No fallback route

Without a fallback, an unknown path may render no route UI. Add a `path="*"` route for a friendly not-found screen.

### Expecting a route to fetch data by itself

In Declarative mode, `Routes` maps locations to UI. Route modules with loaders/actions belong to Data and Framework mode.

## 9. Exercises with answers

### Exercise 1: Complete the mapping

Which component should render at `/contact` in the sample route table?

**Answer:** `ContactPage`, because its route declares `path="/contact"`.

### Exercise 2: Find the fallback

What path pattern is commonly used for an unmatched-route page?

**Answer:** `path="*"`, with a component such as `NotFoundPage`.

### Exercise 3: Find the context issue

`App` renders `<Routes>`, but `main.jsx` renders `<App />` directly without a router wrapper. What should you change?

**Answer:** Import `BrowserRouter` from `react-router` and render `<App />` inside one top-level `<BrowserRouter>`.

### Exercise 4: JSX or function reference?

In Declarative route syntax, should `element` be `<ProfilePage />` or `ProfilePage`?

**Answer:** Use `<ProfilePage />` because `element` receives a React element.

## 10. Challenges with answers

### Challenge A: Build a small route table

Create routes for `/`, `/courses`, `/help`, and an unmatched path.

**One possible answer:**

```jsx
<Routes>
  <Route path="/" element={<HomePage />} />
  <Route path="/courses" element={<CourseListPage />} />
  <Route path="/help" element={<HelpPage />} />
  <Route path="*" element={<NotFoundPage />} />
</Routes>
```

### Challenge B: Spot the mode mismatch

A tutorial adds a `loader` prop to a `<Route>` inside `<Routes>` and expects route data to appear automatically. What is the problem?

**Answer:** That declarative `<Routes>` tree does not participate in Data/Framework route loading. Use a Data router with `createBrowserRouter` or a Framework route module if route loaders are needed.

### Challenge C: Explain the responsibilities

In one sentence each, what do `BrowserRouter`, `Routes`, and `Route` do?

**Answer:** `BrowserRouter` provides browser navigation context. `Routes` selects a matching route branch for the current location. `Route` describes a path pattern and the UI for that match.

## Key takeaways

- Place one `BrowserRouter` around the Declarative-mode application.
- Put route definitions inside `Routes`; each `Route` maps a path to an element.
- Add a wildcard route for a helpful not-found screen.
- Declarative routes are for matching and rendering; loaders and actions belong to Data/Framework route systems.
- Check the current package/version docs when following older tutorials.

## Further reading

- [React Router: Declarative routing](https://reactrouter.com/start/declarative/routing)
- [React Router: `BrowserRouter`](https://reactrouter.com/api/declarative-routers/BrowserRouter)
- [React Router: `Routes`](https://reactrouter.com/api/components/Routes)
- [React Router: `Route`](https://reactrouter.com/api/components/Route)
- [React Router: Picking a mode](https://reactrouter.com/start/modes)
