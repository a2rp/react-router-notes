# Chapter 040: Code Splitting, Lazy Routes, and Prefetching

## What you will learn

The browser should not need to download every screen in a large app before it can show the first one. **Code splitting** breaks JavaScript into smaller pieces. React Router Framework Mode does this for routes, and links can optionally prefetch route code and data before the user navigates.

By the end, you will be able to:

- Explain route-based code splitting.
- Understand why Framework Mode usually does not need manual `React.lazy()` for each route.
- Choose a `<Link prefetch>` strategy.
- Balance navigation speed against extra network work.
- Check whether an optimization actually helped.

## 1. The problem: one giant JavaScript bundle

Imagine a shop app with a home page, product pages, an admin dashboard, and a large charting tool. If the browser must download all of that code before showing the home page, visitors pay for code they may never use.

Code splitting divides the app into chunks. The browser downloads the shared app code and the parts needed for the current route. When a user visits another route, the browser can load that route's chunk.

```text
One large bundle:
Home + Products + Admin + Charts + Help -> downloaded together

Route chunks:
Shared shell + Home -> downloaded first
Products route     -> downloaded when needed
Admin and Charts   -> downloaded only for relevant routes
```

Smaller initial downloads can improve startup time, especially on slower devices or networks. Splitting too aggressively can also create more requests, so measure real builds and user behavior.

## 2. Framework Mode splits route modules automatically

In Framework Mode, route modules are known to the build system. React Router can make them separate entry points and load the modules needed for the current URL instead of requiring one giant route bundle.

```ts
import { route } from "@react-router/dev/routes";

export default [
  route("about", "./routes/about.tsx"),
  route("reports", "./routes/reports.tsx"),
];
```

The `/about` visit needs the about route; the reports route does not need to be loaded just to render it. Framework Mode can also split certain route exports, such as client loaders and client actions, so route data work can begin independently from component code.

This behavior is part of the framework build. In most Framework Mode apps, do not wrap every route component in `React.lazy()` by hand. First rely on the route-level splitting provided by the framework, then inspect build output and measure before adding another layer.

## 3. Route splitting does not split every dependency

If many route files import a large utility or UI package, that dependency may still be shared or appear in more than one chunk depending on the build. A route chunk can also become large if it imports a large charting or editor library.

Useful habits:

- Import only the pieces of a library that you use when supported.
- Keep route-specific heavy code in the route that needs it.
- Do not import a rarely used admin tool from the shared root route.
- Inspect production build output when bundle size matters.
- Measure before and after changing chunk strategy.

Avoid splitting for the sake of a pretty bundle diagram. The goal is a faster and reliable experience for actual users.

## 4. Prefetch route code and data with links

React Router `<Link>` supports a `prefetch` prop in Framework Mode. It can request route modules and data before a click, based on the behavior you choose:

```tsx
import { Link } from "react-router";

export function MainNavigation() {
  return (
    <nav>
      <Link to="/products" prefetch="intent">Products</Link>
      <Link to="/about">About</Link>
    </nav>
  );
}
```

The common values are:

| Value | When prefetching happens | Useful for |
| --- | --- | --- |
| `"none"` | Never; this is the default | Links where prefetching is unnecessary. |
| `"intent"` | When the user hovers or focuses the link | Likely next steps in a desktop or keyboard flow. |
| `"render"` | When the link renders | A small, highly likely next page. Use sparingly in long lists. |
| `"viewport"` | When the link enters the viewport | Links visible on screen, often useful on mobile. |

Prefetching is an optimization, not a requirement. The link should still work correctly if the user clicks before the prefetch completes or if the prefetch fails.

## 5. Choosing a prefetch behavior

### `intent`

Intent prefetches when the user points at or focuses a link. It can make a likely next navigation feel faster without loading every link as soon as the page appears. It is a reasonable starting choice for important navigation links.

```tsx
<Link to="/account" prefetch="intent">Account</Link>
```

Keyboard focus counts as intent, so this can also benefit keyboard users. Prefetching should not be the only accessibility feedback; the link remains a normal link.

### `viewport`

Viewport prefetching can be useful for links visible on a small screen, such as cards in a list. But a page with many visible links could create extra requests.

```tsx
<Link to={`/articles/${article.slug}`} prefetch="viewport">
  {article.title}
</Link>
```

Use it where nearby links are likely to be opened and the amount of data is reasonable.

### `render`

Render prefetch starts when a link is rendered. It can be effective for a single, obvious next step, but can waste bandwidth if applied to every link in a large menu or list.

```tsx
<Link to="/checkout" prefetch="render">Continue to checkout</Link>
```

Do not apply it indiscriminately to thousands of records.

### `none`

The default behavior does not prefetch. This is appropriate when there is no clear value, when destinations are rarely visited, or when prefetch requests are expensive.

## 6. Prefetching costs network and server work

Prefetching can improve a likely navigation, but it may also download data the user never uses. If a page has many cards and each link prefetches on render, the app can make many unnecessary requests. That can consume bandwidth, CPU, API capacity, or a user's mobile data.

Consider:

- How many links appear at once?
- How large is the route's JavaScript and data?
- How often do users follow that link?
- Is the data public and safe to request before navigation?
- Does the server or API have capacity for extra requests?
- Does prefetching work well on touch devices and with keyboard focus?

Use `intent` for likely next steps and `viewport` for a manageable set of visible links. Start with default behavior elsewhere and measure.

## 7. CSS selector detail

React Router can insert prefetch `<link>` elements after anchors in the document. A selector such as `nav :last-child` may start selecting the inserted `link` element instead of the last visible navigation item. Prefer selectors that target the visible element type, such as:

```css
nav a:last-of-type {
  margin-inline-end: 0;
}
```

This is a small styling detail, but it can explain why a `:last-child` rule changes after enabling prefetching.

## 8. Measure a production build

Development output is not the same as the optimized production build. To understand splitting:

1. Run the project's production build command.
2. Inspect the output and note which assets are created.
3. Check the initial page's network requests in browser developer tools.
4. Navigate to another route and observe which assets load then.
5. Compare before and after any bundle change.

Look at transfer size and load timing, not only the number of files. A dozen tiny cached chunks may be fine; one huge initial chunk may be costly. Also test an uncached visit because a warm browser cache can hide first-load costs.

## 9. When to use manual lazy loading

There are cases where a component is not a route but is still expensive and rarely used, such as a large chart opened only after clicking “Show analytics.” In that case, React's `lazy()` and `<Suspense>` may be useful inside the route component:

```tsx
import { lazy, Suspense, useState } from "react";

const AnalyticsChart = lazy(() => import("../components/AnalyticsChart"));

export default function ReportsPage() {
  const [showChart, setShowChart] = useState(false);

  return (
    <main>
      <h1>Reports</h1>
      <button onClick={() => setShowChart(true)}>Show chart</button>
      {showChart && (
        <Suspense fallback={<p>Loading chart…</p>}>
          <AnalyticsChart />
        </Suspense>
      )}
    </main>
  );
}
```

The component is downloaded only when it is first rendered. This is component-level splitting, a different decision from route-level splitting. Include an accessible and useful fallback, and make sure the interaction still makes sense if loading takes time.

## 10. Common mistakes

| Mistake | Better approach |
| --- | --- |
| Treating manual `React.lazy()` as required for every Framework Mode route | Framework Mode already splits route modules; use route boundaries first. |
| Prefetching every link when the page renders | Use intent or viewport for a limited set of likely links. |
| Assuming a prefetched request means the user navigated | Prefetch may be unused; the link must work normally without it. |
| Optimizing based only on the development server | Measure the production build and a cold browser load. |
| Putting a heavy optional chart in the shared root module | Split the chart component where it is used if it meaningfully reduces initial code. |
| Using `:last-child` when prefetch links are inserted after anchors | Target the actual anchor, for example `a:last-of-type`. |
| Assuming more chunks always mean faster pages | Check transferred bytes, request overhead, caching, and real navigation timing. |

## 11. Practice exercises

### Exercise 1: Why split routes?

What is one benefit of loading a route's code only when the route is needed?

**Answer:** The initial page can avoid downloading JavaScript for unrelated routes, reducing initial transfer and startup work.

### Exercise 2: Select intent prefetch

Which `prefetch` value starts when a user hovers or focuses a link?

**Answer:** `prefetch="intent"`.

### Exercise 3: Long list of links

Why might `prefetch="render"` be a poor choice for every link in a list of 500 products?

**Answer:** It could request code or data for many products the user will never open, wasting bandwidth and server resources.

### Exercise 4: Framework routes

In Framework Mode, do you normally need to manually wrap each route component in `React.lazy()`?

**Answer:** No. Framework Mode automatically splits route modules. Manual lazy loading may still help for a large non-route component that is rarely used.

### Exercise 5: CSS selector

Why could `nav :last-child` behave differently after enabling link prefetching?

**Answer:** Prefetch can insert a `<link>` element after an anchor, making that element the last child. Target the last anchor, such as `nav a:last-of-type`.

## 12. Challenges with solutions

### Challenge A: Prefetch a likely navigation

Add intent prefetching to a link to the account page.

**Solution:**

```tsx
import { Link } from "react-router";

<Link to="/account" prefetch="intent">My account</Link>
```

The link still navigates normally even if the user moves away before prefetching finishes.

### Challenge B: Improve a long article list

There are 80 article links on a page. How would you decide which prefetch option to use?

**Example answer:** Start without prefetching or use viewport prefetching for visible articles, then measure network requests and navigation speed. Avoid render-prefetching all 80 links because it may fetch many unused routes.

### Challenge C: Split an optional component

An analytics chart is large and appears only after a user asks for it. What React approach can load it on demand?

**Answer:** Use `React.lazy(() => import(...))` and render it inside `<Suspense>` only when the user opens the chart. Provide a loading fallback and test the delayed-load experience.

## Chapter recap

- Framework Mode automatically code-splits route modules.
- Route splitting reduces the amount of unrelated route code needed on the initial page.
- `<Link prefetch>` supports `none`, `intent`, `render`, and `viewport` behavior.
- Prefetching trades possible navigation speed for extra network and server work.
- Use manual component lazy loading for expensive, rarely used non-route UI when measurements support it.
- Check production assets, cold loads, and real network behavior before and after optimization.

## Further reading

- [Automatic Code Splitting](https://reactrouter.com/explanation/code-splitting)
- [Link API](https://reactrouter.com/api/components/Link)
- [PrefetchPageLinks](https://reactrouter.com/api/components/PrefetchPageLinks)
- [React `lazy`](https://react.dev/reference/react/lazy)
- [React `Suspense`](https://react.dev/reference/react/Suspense)

## What's next

Chapter 041 explains route metadata, stylesheet links, response headers, and how route modules contribute to the document head.
