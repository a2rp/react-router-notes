# Chapter 047: Performance, Caching, and Revalidation Strategy

This chapter shows how to make a React Router application feel fast while keeping its data correct. Performance work starts with measuring a real user journey. Then improve the slow part, and verify the result. Avoid skipping loader work just because a request looks unnecessary: stale account, permission, or inventory data can be worse than a slightly slower screen.

## Learning goals

By the end, you can:

- identify whether a delay comes from JavaScript, rendering, a network request, or a server;
- explain router revalidation and use `shouldRevalidate` safely;
- choose sensible HTTP cache headers for public and private responses;
- recognize where caching belongs and where it can expose stale or sensitive data;
- compare a change with a baseline instead of guessing.

## 1. Measure before you optimize

Pick a common user task, such as opening a product page, submitting a form, or returning to a filtered list. Record what happens:

1. Is the initial document slow, or only a later navigation?
2. Which network request takes the longest?
3. Is the browser downloading a large JavaScript bundle?
4. Does the server spend time on a database or external API?
5. Does the screen render repeatedly while data is unchanged?

Use browser developer tools' Network and Performance panels. Compare the same task on the same device and network before and after the change. In production, use real-user metrics and server timing where available. A local development build can behave differently from a production build.

**Example:** If the route waits 1.8 seconds for `/api/products/42`, reducing a button's render time by 2 milliseconds will not solve the experienced delay. Investigate the slow request first.

## 2. Know what React Router revalidates

Loaders provide route data. After certain navigations and successful mutations, React Router may call matched loaders again so that the UI reflects server state. This is revalidation. It is usually the safe default: after saving a task, the list loader can return the updated list.

Exact defaults vary by router mode. In current documentation, Framework Mode with server rendering revalidates active loaders on navigations and successful submissions. Framework SPA Mode and Data Mode use changed parameters/search parameters and successful submissions to decide when to reload. A same-URL navigation is treated as a refresh. Check the documentation for the mode and version used by your project.

```tsx
// A successful save can cause the route's loader to return fresh tasks.
export async function action({ request }: Route.ActionArgs) {
  const formData = await request.formData();
  await saveTask(String(formData.get("title")));
  return { ok: true };
}

export async function loader() {
  return { tasks: await getTasks() };
}
```

Do not add manual fetching or duplicate state by default. The router's loader/action cycle already coordinates server data and the UI.

## 3. Use `shouldRevalidate` narrowly

If measurement shows that a particular request should not reload the route data, a route can export `shouldRevalidate` in Framework Mode or configure it on a route object in Data Mode. The safest pattern is to handle one known case and return `defaultShouldRevalidate` for everything else.

```tsx
import type { ShouldRevalidateFunctionArgs } from "react-router";

export function shouldRevalidate({
  formMethod,
  formAction,
  defaultShouldRevalidate,
}: ShouldRevalidateFunctionArgs) {
  // This analytics-only POST does not change the task list.
  if (formMethod === "POST" && formAction?.endsWith("/analytics")) {
    return false;
  }

  // Preserve router defaults for edits, deletes, route changes, and refreshes.
  return defaultShouldRevalidate;
}
```

This is a teaching example. Match the action URL carefully in your application; an overly broad condition can silently leave the page stale. Returning `false` for every case opts out of normal behavior, including parameter changes and explicit revalidation. Parent and child routes make their decisions independently, so skipping a child loader does not automatically skip an ancestor loader.

You can also pass `defaultShouldRevalidate={false}` to a specific `<Form>`, `<Link>`, fetcher form, or supported navigation/submission call when one event should use a different default. Any route-level `shouldRevalidate` can still make the final decision.

### Safe decision checklist

Before skipping a loader, answer all of these:

- What exact event is being skipped?
- Can that event change this loader's result?
- Could it change permissions, the current user, or data used by another matched route?
- What action or navigation will refresh the data afterward?
- Have you tested both the skipped case and ordinary edits/deletes/parameter changes?

If you cannot answer these clearly, keep the default.

## 4. HTTP caching is separate from router revalidation

HTTP cache headers tell browsers and intermediary caches whether a response may be stored and reused. Router revalidation decides whether the application asks its loaders for fresh data. They are related to perceived freshness, but they are not the same mechanism.

Common directives include:

- `Cache-Control: no-store` — do not store this response. Useful for highly sensitive responses.
- `Cache-Control: private, max-age=60` — a browser may reuse a user-specific response briefly; shared caches must not store it.
- `Cache-Control: public, max-age=300` — a response can be shared and reused for five minutes when it is truly public.
- `Cache-Control: public, max-age=0, s-maxage=3600` — browsers revalidate immediately while a shared cache may reuse it for an hour, if the deployment supports this policy.

Never mark personalized account data `public` just to make it faster. Be careful with cookies, authorization headers, and any response that differs by user or tenant. Cache policy must be reviewed together with the server/CDN configuration.

In React Router Framework Mode, route `headers` exports can set response headers. A loader can return data with headers, and the route's `headers` export must deliberately include loader/action headers when appropriate.

```tsx
import { data } from "react-router";

export async function loader() {
  const products = await getPublicProducts();
  return data(
    { products },
    { headers: { "Cache-Control": "public, max-age=300" } },
  );
}

export function headers({ loaderHeaders }: Route.HeadersArgs) {
  return {
    "Cache-Control": loaderHeaders.get("Cache-Control") ?? "no-store",
  };
}
```

The exact `Route.HeadersArgs` type and response helpers depend on the installed React Router version and project mode. Follow the generated types and official docs for your application. For user-specific data, a deliberately conservative policy such as `private, no-store` may be appropriate; choose it based on your requirements.

## 5. Cache at the right layer

There are several possible places data may be reused:

1. **Router loader data:** available to matched route components and refreshed by router behavior.
2. **Browser HTTP cache:** governed by response headers and validators.
3. **Service worker or client cache:** explicitly programmed; it introduces additional invalidation rules.
4. **CDN/shared cache:** useful for public content, but must not leak personalized responses.
5. **Server/database cache:** may reduce backend work, independent of the browser.

Start with the simplest layer that solves the measured problem. Each extra cache creates an invalidation question: how will edits, deletes, permissions, and sign-outs make old values disappear?

## 6. Reduce work without hiding bugs

- Keep route modules focused and load only the data the route needs.
- Avoid fetching the same resource independently in multiple components when a loader can provide it.
- Use pagination or filtering on the server for large collections.
- Lazy-load genuinely optional UI; route-based code splitting and prefetching were covered earlier.
- Give public, slowly changing content an intentional cache lifetime.
- Keep private data private and refresh it after mutations that can affect it.
- Remove duplicate state and effects that repeat loader requests.
- Test with realistic data sizes and network conditions.

## Example: task list after an analytics event

Suppose a dashboard loader reads tasks. A separate analytics action records a view and cannot change any task. If profiling confirms the dashboard query is unnecessarily repeated by that particular event, you could narrowly skip revalidation for that action as shown above. Creating, editing, or deleting a task must continue to use the router's default revalidation so the displayed task list stays accurate.

Do not copy the condition blindly. In another application, analytics may affect recommendations or audit information displayed on the same page.

## Exercises

### Exercise 1: Find the slow step

A page takes 2 seconds to appear. The browser shows the JavaScript bundle downloaded in 200 ms, while the route data request takes 1.6 seconds. Which part should you investigate first?

**Answer:** Investigate the route data request and the server work behind it first. The bundle is not the dominant delay in this measurement.

### Exercise 2: Choose a cache policy

An endpoint returns the same public list of countries to every visitor. An account page returns the signed-in person's billing details. Which response is safer to make publicly cacheable?

**Answer:** The public country list may be eligible for a public cache policy. The billing response is personalized and must not be placed in a shared public cache; use an appropriate private/no-store policy based on security needs.

### Exercise 3: Revalidation reasoning

After a successful task edit, should the task-list loader normally re-run?

**Answer:** Yes, unless the UI has another reliable mechanism that updates all affected data. Router revalidation is the safe default for synchronizing the list with the server.

## Challenges

### Challenge A: Write a narrow optimization

Given a measured route that need not reload after a `POST /analytics` request, write a `shouldRevalidate` function that skips only that event and preserves defaults otherwise.

**Solution:**

```tsx
export function shouldRevalidate({
  formMethod,
  formAction,
  defaultShouldRevalidate,
}: ShouldRevalidateFunctionArgs) {
  if (formMethod === "POST" && formAction?.endsWith("/analytics")) {
    return false;
  }
  return defaultShouldRevalidate;
}
```

Import `ShouldRevalidateFunctionArgs` from `react-router` in a TypeScript project, then verify task creation, editing, deletion, and parameter changes still refresh the right routes.

### Challenge B: Plan an experiment

Write a short before/after test plan for a slow search page.

**Sample answer:** Use the same browser, device, network profile, query, and dataset. Record navigation-to-results time and the search request duration in a production-like build for five runs. Optimize the slowest measured part, repeat five runs, and compare the median. Check that changing the query still loads new results and that browser back/forward behavior remains correct.

## Key takeaways

- Measure an actual user task before changing code.
- Router revalidation keeps loader data synchronized; preserve its defaults unless a measured case justifies a narrow exception.
- Return `defaultShouldRevalidate` for cases you have not explicitly optimized.
- HTTP caching and router loader revalidation are separate mechanisms.
- Public shared caching is appropriate only for data that is genuinely safe to share.
- Every cache needs a clear freshness and invalidation policy.

## Further reading

- [React Router: Revalidation Optimization](https://reactrouter.com/how-to/optimize-revalidation)
- [React Router: HTTP Headers](https://reactrouter.com/how-to/headers)
- [React Router: State Management](https://reactrouter.com/explanation/state-management)

**Next:** Chapter 048 covers migration from React Router v6 and Remix, including how to approach upgrade work without mixing incompatible APIs.
