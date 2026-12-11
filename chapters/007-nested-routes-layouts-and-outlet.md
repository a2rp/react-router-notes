# Chapter 007: Nested Routes, Layouts, and `Outlet`

## Goals

By the end of this chapter, you will be able to:

- Explain how a route tree can mirror both URL structure and component layout.
- Render a matched child route inside its parent's `Outlet`.
- Create a layout route that does not add a URL segment.
- Add an index route for the default content of a layout.
- Diagnose why a nested route matches but its child UI is not visible.

## 1. Why nest routes?

Imagine an account area with a common heading and navigation, plus separate overview, billing, and security pages. Repeating the heading and navigation in every screen creates duplication. Nested routing lets the parent render the shared layout and a child render the current page inside it.

```text
/account                 Account overview
/account/billing         Billing page
/account/security        Security page
```

The route tree can match the common parent and one child at the same time. The parent stays visible while the child changes.

## 2. Add child routes and an `Outlet`

```jsx
// src/App.jsx
import { Route, Routes } from 'react-router';
import { AccountLayout } from './AccountLayout.jsx';
import { AccountHome } from './AccountHome.jsx';
import { BillingPage } from './BillingPage.jsx';
import { SecurityPage } from './SecurityPage.jsx';

export default function App() {
  return (
    <Routes>
      <Route path="account" element={<AccountLayout />}>
        <Route index element={<AccountHome />} />
        <Route path="billing" element={<BillingPage />} />
        <Route path="security" element={<SecurityPage />} />
      </Route>
    </Routes>
  );
}
```

The parent layout needs to render an `<Outlet />` where the active child should appear:

```jsx
// src/AccountLayout.jsx
import { Link, Outlet } from 'react-router';

export function AccountLayout() {
  return (
    <main>
      <header>
        <h1>Account</h1>
        <nav aria-label="Account navigation">
          <Link to="/account">Overview</Link>
          <Link to="/account/billing">Billing</Link>
          <Link to="/account/security">Security</Link>
        </nav>
      </header>

      <section>
        <Outlet />
      </section>
    </main>
  );
}
```

At `/account/billing`, the user sees the `AccountLayout` and the `BillingPage` rendered in the outlet. At `/account`, the index child `AccountHome` appears there.

## 3. Parent paths are included automatically

Child paths are relative to the parent in the route tree. Because the parent path is `account`, a child path of `billing` becomes `/account/billing`.

```jsx
<Route path="account" element={<AccountLayout />}>
  <Route path="billing" element={<BillingPage />} />
</Route>
```

Do not repeat the whole parent path inside each child without a reason. Relative child paths make the hierarchy easier to maintain if the parent segment changes.

## 4. Index routes fill the parent's own URL

The route `/account` is the parent path. An `index` route supplies the default content for that exact URL:

```jsx
<Route path="account" element={<AccountLayout />}>
  <Route index element={<AccountHome />} />
  <Route path="billing" element={<BillingPage />} />
</Route>
```

Without an index child, the layout may still render at `/account`, but its `<Outlet />` has no child route to display. Index routes cannot have children; use a normal route or another layout if more nesting is needed.

## 5. Layout routes without a path

Sometimes a set of pages should share a layout without adding a URL segment. A route without a `path` can create layout nesting:

```jsx
<Routes>
  <Route element={<MarketingLayout />}>
    <Route path="/" element={<HomePage />} />
    <Route path="/pricing" element={<PricingPage />} />
    <Route path="/contact" element={<ContactPage />} />
  </Route>
</Routes>
```

`MarketingLayout` also needs an `<Outlet />`. The pathless parent adds component/layout nesting but contributes no URL part. This can be useful for different navigation shells, such as a public marketing layout and a separate signed-in dashboard layout.

## 6. Layout nesting and URL nesting are related, not identical

A route path can act as a prefix for its children without rendering a layout component:

```jsx
<Route path="projects">
  <Route index element={<ProjectsHome />} />
  <Route path=":projectId" element={<ProjectPage />} />
</Route>
```

This groups the paths under `/projects`. If you want shared UI at that level, provide a parent `element` that renders an `<Outlet />`. Use the route tree to express the UI structure you actually want, not just to copy the URL's punctuation.

## 7. A second example: documentation pages

```jsx
<Routes>
  <Route element={<DocsLayout />}>
    <Route path="/docs" element={<DocsHome />} />
    <Route path="/docs/getting-started" element={<GettingStarted />} />
    <Route path="/docs/accessibility" element={<AccessibilityGuide />} />
  </Route>
</Routes>
```

```jsx
function DocsLayout() {
  return (
    <div className="docs-layout">
      <DocsSidebar />
      <article>
        <Outlet />
      </article>
    </div>
  );
}
```

For a growing site, you could use a pathful `/docs` parent with relative children and an index route. The important idea is the same: the layout owns stable surrounding UI, and the outlet marks where the matched child belongs.

## 8. Common nested-route errors

### The parent renders, but no child appears

Check that the parent component includes `<Outlet />` and that the current URL matches a child route. For the parent's own URL, add an index child if default content is needed.

### Child paths repeat the parent segment

If the parent is `account`, a child `billing` becomes `/account/billing`. A child path of `/account/billing` can change the nesting semantics and is rarely needed in a simple relative child tree. Prefer relative children unless a route is intentionally absolute.

### Parent component has no router provider

`Outlet` must render within a route match from a React Router tree. The route component alone, rendered outside the router, does not create that relationship.

### Expecting a layout route to change the URL

A pathless layout adds no path segment. Add a `path` to the parent if its URL should contain a segment.

### Making the layout too large

Only place UI that is genuinely shared in the parent. Page-specific details belong in child screens; otherwise the layout becomes coupled to every page.

## 9. Debug the route tree with a URL table

Before testing, write the expected mapping:

| URL | Parent layout | Child page |
| --- | --- | --- |
| `/account` | `AccountLayout` | `AccountHome` |
| `/account/billing` | `AccountLayout` | `BillingPage` |
| `/account/security` | `AccountLayout` | `SecurityPage` |

Then test every row, including a direct refresh. A route tree that renders after clicking from the home page should also be checked by entering the URL directly in the address bar.

## 10. Exercises with answers

### Exercise 1: Work out the child URL

The parent path is `teams`, and a child path is `members`. What URL does the child represent?

**Answer:** `/teams/members`.

### Exercise 2: Find the missing component

Routes match `/account/settings`, and `AccountLayout` renders, but the settings page is invisible. What should you inspect first?

**Answer:** Check that `AccountLayout` renders `<Outlet />` at the intended place, and verify that the `settings` child route matches the current URL.

### Exercise 3: Fill the parent URL

What route should render the default page at `/account` while remaining a child of the `account` layout?

**Answer:** An index child: `<Route index element={<AccountHome />} />`.

### Exercise 4: Pathless layout

Does `<Route element={<PublicLayout />}>` add a segment to the URL?

**Answer:** No. A route without a path can add layout nesting without adding a URL segment.

## 11. Challenges with answers

### Challenge A: Build a help center

Create a help layout with a sidebar, a default help home, and child routes for `/help/faq` and `/help/contact`.

**One possible answer:**

```jsx
<Routes>
  <Route path="help" element={<HelpLayout />}>
    <Route index element={<HelpHome />} />
    <Route path="faq" element={<FaqPage />} />
    <Route path="contact" element={<ContactSupportPage />} />
  </Route>
</Routes>
```

`HelpLayout` should render its sidebar and `<Outlet />`. The paths are `/help`, `/help/faq`, and `/help/contact`.

### Challenge B: Separate two app shells

Your app has public pages with a marketing header and signed-in pages with a dashboard sidebar. How can the route tree express both shells?

**Answer:** Use separate pathless layout routes, each with its own child route group and outlet. Give protected pages a clear path prefix if that matches the URL design, and enforce access on the server/data operations separately.

### Challenge C: Fix a duplicate layout

Every child page repeats the same heading and navigation. What should you refactor?

**Answer:** Move shared UI to a parent layout route, render an `<Outlet />` where page-specific content belongs, and keep only child-specific content in each page component.

## Key takeaways

- Nested routes let a parent layout remain visible while the child route changes.
- `<Outlet />` is the placeholder where the matched child route renders.
- Child path segments are added to their parent path; an index route renders at the parent's own URL.
- A pathless route adds layout nesting without adding a URL segment.
- Test each route-tree branch and remember that routing does not itself protect private data.

## Further reading

- [React Router: Declarative routing](https://reactrouter.com/start/declarative/routing)
- [React Router: `Outlet`](https://reactrouter.com/api/components/Outlet)
- [React Router: `useOutlet`](https://reactrouter.com/api/hooks/useOutlet)
- [React Router: Data-mode routing](https://reactrouter.com/start/data/routing)
