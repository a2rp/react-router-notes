# Chapter 001: Introduction to React Router

## Goals

By the end of this chapter, you will be able to:

- Explain what a route is and why a React app may need a router.
- Connect a browser URL to the React UI that should appear.
- Describe the basic navigation experience of a single-page app.
- Name React Router's three main modes and understand why this course studies them separately.

## 1. A website has more than one screen

A React app might have a home page, a list of products, product details, a sign-in page, and account settings. A route is a rule that connects a URL to a screen or page.

| URL | Page the user expects |
| --- | --- |
| `/` | Home |
| `/products` | Product list |
| `/products/42` | Details for product 42 |
| `/sign-in` | Sign-in form |

The address bar is useful: users can bookmark a page, share a link, refresh it, or use the browser's Back and Forward buttons. A router coordinates that URL with the React UI.

## 2. What problem does a router solve?

Without a router, an app can use conditional rendering:

```jsx
function App() {
  const path = window.location.pathname;

  if (path === '/') return <HomePage />;
  if (path === '/products') return <ProductList />;
  if (path === '/sign-in') return <SignInPage />;

  return <NotFoundPage />;
}
```

This tiny example can be useful for understanding the idea, but a real app soon needs dynamic URLs, nested layouts, navigation links, loading, form submissions, error handling, and browser history. A router provides tested tools for those jobs.

Do not treat the example above as a production router. It reads the URL once and does not subscribe to browser navigation changes, parse dynamic parameters, or coordinate data loading.

## 3. What happens when a user navigates?

In a basic client-side React app:

1. The browser has a URL, such as `/products/42`.
2. The router compares that URL with its route definitions.
3. It identifies the matching route and any parameters, such as `42`.
4. React renders the component or route layout for that match.
5. When the user follows an in-app link, the router updates the URL and UI together.

The router does not create the product or authorize access to it. Your app or server still provides data and checks permissions. A URL is a request for a page, never proof that the user is allowed to see the data.

## 4. Client-side navigation and browser history

Traditional navigation asks the browser for a new document. In a single-page app, a router can handle an in-app link without a full document reload. The URL still changes, and the browser history still records the navigation, so Back and Forward can work.

Use the router's link component for in-app routes. A plain anchor can cause a full document navigation, which can be correct for external destinations, downloads, or another document. Later chapters explain the appropriate link APIs.

Example distinction:

```jsx
// An in-app destination: the router can handle this navigation.
<Link to="/products">Browse products</Link>

// An external destination: a normal anchor is appropriate.
<a href="https://reactrouter.com/">React Router documentation</a>
```

The exact import and setup depend on the router mode and the version in your project. Do not copy route APIs from an older tutorial without checking its version.

## 5. React Router's three modes

Current React Router documentation describes three modes. They build on related routing concepts, but the setup and available features are not identical.

### Declarative mode

Start with route matching and navigation components such as `BrowserRouter`, `Routes`, `Route`, `Link`, and `useNavigate`. This is a straightforward way to connect URLs to components when you already manage data fetching another way.

### Data mode

Define the route tree in a router configuration and add route-level `loader` functions for reading data, `action` functions for mutations, and navigation states. This mode gives the router more responsibility for the data lifecycle.

### Framework mode

Use React Router's Vite-based application framework with route modules, generated types, code splitting, and rendering options such as SPA, server rendering, or static pre-rendering. It provides more conventions and capabilities.

The official documentation describes these features as additive: Declarative is the most minimal, Data adds data APIs, and Framework adds framework features. A beginner can learn the ideas in each mode in order, while keeping each mode's setup separate.

## 6. Important words

- **URL:** The browser address, including its path and optional query string.
- **Path:** The route portion such as `/products/42`.
- **Route:** A configured rule that can match a URL and render UI or handle data.
- **Router:** The object or component that coordinates route matching and navigation.
- **Route component:** The React component shown for a matching route.
- **Parameter:** A named value inside a route path, such as `42` in `/products/42`.
- **History:** The browser's list of visited locations used by Back and Forward.
- **SPA:** A single-page application that updates parts of the page as users navigate.
- **Loader:** A route-level function used by Data and Framework modes to read route data.
- **Action:** A route-level function used by Data and Framework modes to process a mutation, often a form submission.

## 7. A tiny route map before code

Before writing a router, sketch the pages and URLs:

```text
/                         Home
/products                 Product list
/products/:productId      Product details
/about                    About
*                         Not found
```

The colon-prefixed segment `:productId` means the matching value changes per product. The `*` is commonly used for a fallback route, although the exact configuration depends on the mode.

This map helps you notice missing pages and decide which routes share a layout. For example, the product list and details may share a catalog navigation bar.

## 8. What React Router does not do automatically

React Router helps with navigation and route data workflows, but it does not automatically:

- Create a backend API or database.
- Make a private route secure by hiding its link.
- Validate all data on a trusted server.
- Decide where or how your app is hosted.
- Fix a static host that returns a 404 for a nested SPA URL.
- Remove the need for accessibility, privacy, or error handling.

For example, a user can type `/admin` directly. A hidden menu item is only a presentation choice. Protected loaders, actions, APIs, and server operations must enforce authentication and authorization where they execute.

## 9. Try it without installing anything

Use a pencil or text file to design routes for a small book shop:

```text
/                         Home
/books                    All books
/books/:bookId            One book
/cart                     Shopping cart
/sign-in                  Sign-in form
*                         Not found
```

Ask for each route: Is it a page, a reusable layout, or a data operation? What should happen if the book ID does not exist? Can the user refresh this URL? Which page should the Back button return to?

## 10. Exercises with answers

### Exercise 1: Identify the route

What screen should match `/books/781` in the book shop map?

**Answer:** The book detail page. The value `781` is the route parameter for the book identifier.

### Exercise 2: Is this external?

Should an in-app link from `/books` to `/cart` use the router's navigation link or an external anchor?

**Answer:** Use the router's link component because `/cart` is part of the same app. A normal anchor is suitable for a separate site or document navigation.

### Exercise 3: Does hiding a link protect a page?

If the navigation menu hides `/admin` from signed-out users, is the admin data secure?

**Answer:** No. Users can enter the URL directly or call the underlying API. The server-side route, loader, action, or API must authenticate and authorize each protected request.

### Exercise 4: Pick a mode

You already have a React app and only need URL-to-component matching. Which mode is a reasonable starting point?

**Answer:** Declarative mode is a reasonable minimal starting point. If you also want route loaders and actions, consider Data mode; if you want the integrated Vite framework and rendering strategies, consider Framework mode.

## 11. Challenges with answers

### Challenge A: Plan a learning route table

Design routes for a course website with a course list, a course detail page, lesson pages, and a help page.

**One possible answer:**

```text
/courses                       Course list
/courses/:courseId             Course detail
/courses/:courseId/lessons/:lessonId  Lesson detail
/help                          Help
*                              Not found
```

The course and lesson pages can share a course layout, depending on the application's information architecture.

### Challenge B: Explain a refresh failure

In a single-page app, clicking a router link to `/about` works, but refreshing `/about` returns a host 404. What is likely missing?

**Answer:** The hosting server is not configured to serve the SPA entry document for valid app routes. Configure a fallback/rewrite appropriate for the host, or choose a server-rendered deployment strategy.

### Challenge C: Choose architecture from needs

An app needs route-based loading and form actions but wants to keep control of its own bundler and server. Which mode might fit?

**Answer:** Data mode may fit because it supplies data APIs while allowing more control over bundling and server architecture. Confirm the current mode guide and deployment needs before choosing.

## Key takeaways

- A route connects a URL to a UI or route behavior; a router keeps navigation and rendering coordinated.
- Browser URLs support sharing, bookmarks, refresh, and Back/Forward navigation.
- React Router currently documents Declarative, Data, and Framework modes; their setup and APIs differ.
- A router is not a backend, a database, or an authorization system.
- Sketching a route map first makes the app's pages and missing states easier to see.

## Further reading

- [React Router home](https://reactrouter.com/home)
- [Picking a React Router mode](https://reactrouter.com/start/modes)
- [Declarative mode installation](https://reactrouter.com/start/declarative/installation)
- [Data mode installation](https://reactrouter.com/start/data/installation)
- [Framework mode installation](https://reactrouter.com/start/framework/installation)
