# Chapter 052: Glossary, Practice Plan, and Next Steps

You have reached the end of the course. This final chapter gathers the terms used throughout the notes, gives you a short review with answers, and suggests a practical plan for turning the examples into lasting skills.

## Course map

The course moved through four stages:

1. **URL and UI routing:** paths, links, parameters, nested routes, layouts, errors, and history.
2. **Data Router:** route objects, loaders, actions, forms, fetchers, pending UI, and revalidation.
3. **Framework Mode:** route modules, server rendering, SPA/static strategies, types, security, tests, and deployment.
4. **Production practice:** performance, migration, debugging, and the task-manager capstone.

React Router has Declarative, Data, and Framework Modes. The modes add capabilities, but do not make every project choose the same architecture. Pick the mode that fits the project and learn the APIs for that mode.

## Glossary

| Term | Beginner-friendly meaning |
|---|---|
| **Action** | A route function that handles a mutation, often submitted by a form. |
| **Active link** | A link whose destination matches the current location; `NavLink` can expose this state. |
| **Action data** | Data returned by the latest route action, often validation messages. |
| **Client loader/action** | A route data or mutation function that runs in the browser rather than on the server. Use only when the architecture needs it. |
| **Data Mode** | Router mode using route objects and `RouterProvider`, with loaders, actions, and pending states. |
| **Declarative Mode** | Basic UI routing with APIs such as `BrowserRouter`, `Routes`, and `Route`. |
| **Error boundary** | Route UI that handles an error thrown during route loading, action, or rendering. |
| **Fetcher** | A router utility to load or submit route data without navigating to a new history entry. |
| **Framework Mode** | React Router's Vite-based framework features, including route modules, generated types, and configurable rendering strategies. |
| **History entry** | A browser navigation record used by back and forward buttons. |
| **Index route** | A default child route rendered at the parent path. |
| **Loader** | A route function that reads data for the route. |
| **Location** | The current URL information, including pathname, search, hash, and navigation state. |
| **Nested route** | A child route rendered inside a parent route's layout. |
| **Outlet** | The place in a parent route where the matching child route renders. |
| **Params** | Named dynamic values extracted from route path segments, such as `:taskId`. |
| **Pending navigation** | A navigation that has started but has not finished loading/rendering its destination. |
| **Progressive enhancement** | A form or link works with basic browser/server behavior and improves when JavaScript is available. |
| **Revalidation** | Running loaders again to refresh route data after navigations or mutations. |
| **Route config** | The set of path patterns and route modules/components that define application URLs. |
| **Route module** | A Framework Mode file that can define a component and exports such as `loader`, `action`, `ErrorBoundary`, or `meta`. |
| **Search params** | Query-string values after `?`, such as `?status=open`. |
| **Session** | Server-managed user data associated with a browser, often identified with a cookie. |
| **SPA** | A single-page application that updates views in the browser without requesting a new HTML document for every navigation. |
| **SSR** | Server-side rendering: generating the initial HTML on the server for a request. |
| **Static pre-rendering** | Generating HTML ahead of a request for known routes/content. |
| **URL** | The address describing a resource or view, including scheme, host, path, query, and hash. |

## Review questions with answers

### 1. When should you use `<Link>` instead of a plain anchor?

**Answer:** Use the router's `<Link>` for internal application navigation so the router can handle the transition. A regular anchor is appropriate for external sites, downloads, or other browser-level navigation as needed.

### 2. Where should route-specific read data normally come from in Data or Framework Mode?

**Answer:** From the route loader and its loader data. This keeps fetching in the route lifecycle instead of duplicating it in component effects.

### 3. What should happen after a successful route action?

**Answer:** By default, the router revalidates relevant loader data so the UI can reflect the server's updated state. Avoid disabling that behavior without a precise reason.

### 4. Why is `params.taskId` different from `params.id`?

**Answer:** Param keys are named by the dynamic segment in the route pattern. `/tasks/:taskId` creates a `taskId` param.

### 5. What is the difference between a validation message and an unexpected route error?

**Answer:** Validation is an expected user correction flow and should be returned/displayed with the form. An error boundary is for unexpected failures or route-level responses such as not found.

### 6. Why should every protected loader/action authorize independently?

**Answer:** Child route data requests and actions can run independently or in parallel; a parent loader alone is not a security barrier. Check authentication and authorization where protected data or mutations are accessed.

### 7. What should you check when internal navigation works but direct refresh fails?

**Answer:** Check the server adapter or static host fallback/rewrite setup, base path, and deployed route handling.

### 8. What is the safest `shouldRevalidate` pattern?

**Answer:** Skip only a measured, clearly identified case and return `defaultShouldRevalidate` for everything else.

## A one-week practice plan

Study about 30–60 minutes per day. Use a fresh small project or the Focus Board capstone.

### Day 1: URLs and route structure

Build a small route tree with home, list, detail, and not-found routes. Test direct loads, nested layouts, and browser back/forward.

### Day 2: Parameters and query strings

Add `/tasks/:taskId`, then add `?status=open`. Refresh and share the filtered URL. Confirm that invalid filters behave safely.

### Day 3: Loaders and errors

Move list/detail reads into loaders. Add not-found behavior and a root error boundary. Test a missing record and a simulated server error.

### Day 4: Actions and forms

Create and edit tasks with server-side validation. Preserve submitted values after errors. Confirm that success refreshes the list.

### Day 5: Pending UI and fetchers

Show a pending message on form submissions. Add one non-navigating fetcher interaction, such as toggling a task's completed state.

### Day 6: Security and accessibility

Check authorization in each protected operation. Test keyboard-only navigation, labels, visible focus, field errors, and status announcements.

### Day 7: Test, build, and deploy

Run automated tests, build production assets, deploy to a staging/preview host, and test deep links, refresh, persistence, and error pages.

## How to continue learning

Pick one topic and build a small feature around it rather than reading API pages without a project. Good next exercises:

- replace task storage with a database and add pagination;
- add search with URL parameters and preserve filters during edit;
- add a session-based sign-in flow and per-user authorization;
- add file uploads or an external API route;
- configure a deployment adapter for your host;
- compare Framework Mode with Data Mode for the same small application;
- read release notes before upgrading and write a migration checklist.

For each feature, ask: What URL represents it? Which route owns its data? What happens on invalid input? How does the UI show pending and error states? Which tests prove it works? Does a direct refresh behave correctly?

## Final project completion checklist

- [ ] Route paths and nesting match the intended URLs.
- [ ] Links, back/forward, and query parameters work.
- [ ] Loaders handle missing and failed data clearly.
- [ ] Actions validate and authorize on the server.
- [ ] Forms show pending and field-error states accessibly.
- [ ] Successful mutations refresh affected route data.
- [ ] Error boundaries avoid blank pages and protect sensitive details.
- [ ] Tests cover normal paths and important failures.
- [ ] Production build and deployed deep links work.
- [ ] Secrets and cache headers are configured safely.

## Final challenge: Teach the course back

Without looking at earlier chapters, explain how a click on “Create task” becomes a saved task and updated list.

**Sample answer:** The user opens a route through a router link. The route component renders a labeled form. Submitting it sends named form fields to the route action. The action validates the input, authorizes the operation, writes through the persistence layer, and redirects or returns a result. The router then revalidates relevant loaders. The list component receives fresh loader data and renders it. While waiting, router pending state provides feedback; failures go to field errors or a route error boundary depending on their type.

## Key takeaways

- URLs, route structure, data loading, and mutations form one navigation system.
- Select Declarative, Data, or Framework Mode intentionally.
- Keep the server authoritative for persistence, validation, and authorization.
- Preserve safe defaults and prefer narrow optimizations.
- Test as users navigate, submit, refresh, use a keyboard, and encounter failures.
- Continue learning by building, measuring, testing, and deploying small features.

## Further reading

- [React Router: Picking a Mode](https://reactrouter.com/start/modes)
- [React Router: Quick Start](https://reactrouter.com/tutorials/quickstart)
- [React Router: Route Modules](https://reactrouter.com/start/framework/route-module)
- [React Router: Actions](https://reactrouter.com/start/framework/actions)

**Course complete:** Revisit the capstone checklist, choose one extension, and implement it as a small, tested change.
