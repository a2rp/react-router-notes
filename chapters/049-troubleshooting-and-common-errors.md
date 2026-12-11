# Chapter 049: Troubleshooting and Common Errors

When routing breaks, start with the observable symptom. Write down the URL, what you expected, what appeared, and any console/server error. Then trace the route match, data request, action, render, and deployment layer in order. This chapter gives a repeatable method instead of a collection of guesses.

## Learning goals

- narrow a bug to routing, data, rendering, build, or hosting;
- use route error boundaries to show useful recovery UI;
- diagnose common parameter, form, refresh, and import problems;
- log failures without exposing secrets;
- turn a fix into a regression test.

## 1. A five-step debugging routine

1. **Reproduce:** write the exact URL and user actions needed to trigger the issue.
2. **Observe:** inspect the address bar, browser console, Network panel, and server logs.
3. **Locate:** decide whether the route failed to match, loader/action failed, component threw, or the host returned an error.
4. **Change one thing:** fix the likely cause without simultaneously changing unrelated routes.
5. **Verify:** repeat the failure case, then test nearby behaviors such as back/forward, direct refresh, and invalid input.

This simple routine prevents an error message from sending you immediately into the wrong layer. A 404 can come from route matching or from a host that does not forward deep URLs to the app.

## 2. “No routes matched location”

Check:

- the route's exact path and whether it is nested under a parent;
- whether a parent route renders `<Outlet />`;
- trailing slash assumptions and case-sensitive matching configuration;
- dynamic parameter spelling (`:productId` versus reading `params.id`);
- wildcard route placement and whether its parent path matches.

```tsx
<Routes>
  <Route path="/products/:productId" element={<Product />} />
  <Route path="*" element={<NotFound />} />
</Routes>
```

For this route, read `productId`, not `id`:

```tsx
const { productId } = useParams();
```

In nested route trees, a parent layout must render its nested content:

```tsx
function AppLayout() {
  return (
    <main>
      <SiteNavigation />
      <Outlet />
    </main>
  );
}
```

## 3. “useNavigate/useLoaderData must be used within a Router”

Router hooks require the matching router context. Check that:

- the app is wrapped by the intended router/provider;
- the component is rendered beneath it, not beside it;
- tests include a router or use the appropriate route test helper;
- you are not nesting incompatible routers accidentally.

```tsx
root.render(
  <BrowserRouter>
    <App />
  </BrowserRouter>,
);
```

For Data Mode, render the provider created for that router, not a `<BrowserRouter>` around the same route tree. Framework Mode provides route context through the framework entry point.

## 4. Loader and action failures

When route data or a mutation fails, inspect the actual request in the Network panel: URL, method, status, response body, and timing. Then inspect server logs for the matching request identifier. Do not log passwords, session cookies, tokens, or full sensitive form bodies.

Common causes:

- a loader expects a parameter that is absent or named differently;
- an API returned a non-success response that the code did not handle;
- code reads browser globals such as `window` inside server-only execution;
- a form uses a different method/action than the server handler expects;
- a session is missing or an authorization check rejected the request;
- a request was interrupted by navigation and its abort signal was ignored.

Handle a missing record as a not-found response rather than allowing an unclear `undefined` access:

```tsx
import { data } from "react-router";

export async function loader({ params }: Route.LoaderArgs) {
  const product = await getProduct(params.productId);
  if (!product) {
    throw data("Product not found", { status: 404 });
  }
  return { product };
}
```

Use the response/error API supported by your installed version. The example uses current Framework Mode conventions; Data Mode and older releases may expose different helpers.

## 5. Add an error boundary

An error boundary prevents route failures from turning into an unexplained blank screen. In Framework Mode, a route can export `ErrorBoundary`; in Data Mode, the configured boundary can read the route error with `useRouteError`.

```tsx
import { isRouteErrorResponse, useRouteError } from "react-router";

export function ErrorBoundary() {
  const error = useRouteError();

  if (isRouteErrorResponse(error)) {
    return (
      <main>
        <h1>{error.status} {error.statusText}</h1>
        <p>{String(error.data)}</p>
      </main>
    );
  }

  return (
    <main>
      <h1>Something went wrong</h1>
      <p>Please try again. If the problem continues, contact support.</p>
    </main>
  );
}
```

Place a root boundary at minimum, and add narrower boundaries where a section can fail independently. The closest boundary handles the error. In production, show safe guidance to the visitor and send technical details to protected server-side logging. Do not render stack traces or secrets to users.

Validation errors are ordinary form outcomes, not unexpected application crashes. Return field errors to the form instead of throwing just to activate an error boundary.

## 6. Form submits but nothing changes

Check:

- the form method and action URL;
- input `name` attributes (unnamed controls are not included in `FormData`);
- whether the action reads the same field names;
- validation response and status;
- whether the action persists data or only returns a message;
- whether the affected loader is revalidated after success.

```tsx
<Form method="post">
  <label>
    Task title
    <input name="title" required />
  </label>
  <button type="submit">Add task</button>
</Form>
```

Then inspect submitted payload in the Network panel. If JavaScript is disabled in a Framework Mode form, progressive enhancement can help expose whether the server action/form contract works independently of client-side behavior.

## 7. Navigation works internally, direct refresh fails

If clicking links works but reloading `/reports/weekly` returns a hosting 404, the router may be fine. The web server/CDN must route that request to the application server or SPA fallback, depending on the deployment mode. Verify the configured adapter and rewrite rules. Test a deep URL from a fresh browser tab on the deployed host.

Also check base paths. If the site is served from `/my-app/`, asset paths, router basename, and hosting rewrites must agree. A mismatch often appears as missing JavaScript or CSS on deep routes.

## 8. Build and import errors

When the build reports an unavailable export or package:

1. Read the first error and identify the package named in it.
2. Check installed versions with your package manager.
3. Compare that package's exports with the official docs for the installed version.
4. Ensure related React Router framework packages use compatible versions.
5. Reinstall from the lockfile only after making the dependency change intentionally.

Avoid mixing examples from different majors. Package names and import boundaries can change. A development server may also resolve dependencies differently from a production build, so run the actual build command.

## 9. Pending UI never appears or stays forever

For navigation pending state, inspect whether the clicked link actually starts a router navigation or triggers a full document navigation. For a fetcher, inspect its state transitions: idle, submitting/loading, and idle again. If it never finishes, check whether a promise is left unresolved, a server request is hanging, or an error is not handled.

Keep pending UI visible and accessible:

```tsx
const navigation = useNavigation();
const isBusy = navigation.state !== "idle";

return (
  <main aria-busy={isBusy}>
    {isBusy && <p role="status">Loading page…</p>}
    <Outlet />
  </main>
);
```

## 10. Report errors usefully

An error boundary is for user recovery. Error reporting is a separate concern. Capture route failures on the server using the framework's supported error-reporting hook, suppress expected aborted requests, and attach safe context such as route ID, request ID, and deployment version. Keep personally identifying data and credentials out of logs.

## Exercises

### Exercise 1: Parameter mismatch

The route is `/orders/:orderId`, but the component reads `useParams().id`. What is wrong?

**Answer:** The parameter key comes from the path segment name, so read `orderId` or rename the route segment consistently.

### Exercise 2: Deep URL 404

Navigation from `/` to `/help` works, but directly loading `/help` on a static host returns 404. What layer should you inspect first?

**Answer:** Hosting fallback/rewrite configuration. The host must serve the SPA entry file for application routes, or use the correct framework server adapter.

### Exercise 3: Blank screen on loader error

What UI should be added, and where should the stack trace go?

**Answer:** Add a root route error boundary with a useful recovery message. Keep stack traces in protected server-side logs, not in production UI.

## Challenges

### Challenge A: Diagnose a form bug

A save action receives no `title`. Name three things to inspect.

**Sample answer:** Verify the input has `name="title"`; confirm the correct form submits to the expected action and method; inspect the Network request's form payload; verify action code reads `formData.get("title")`.

### Challenge B: Create a reproducible bug report

Write a report for a route that fails only after refresh.

**Sample answer:** “On production build 1.4.2, open `/reports/weekly` directly in a new tab and refresh. Expected: weekly report. Actual: host 404 before app loads. Internal navigation from `/` succeeds. Browser Network shows document request `/reports/weekly` returns 404. Suspect host fallback/SSR adapter configuration.”

## Key takeaways

- Reproduce the issue and identify the failing layer before editing code.
- Match route paths and parameter names exactly; verify nested layouts render `<Outlet />`.
- Use router context and error boundaries appropriate to the app's mode.
- Inspect request method, URL, status, and payload when loaders/actions fail.
- Treat direct-refresh failures as a possible hosting/server-routing problem.
- Keep production errors useful to users and technical details in secure logs.

## Further reading

- [React Router: Error Boundaries](https://reactrouter.com/how-to/error-boundary)
- [React Router: Error Reporting](https://reactrouter.com/how-to/error-reporting)
- [React Router: Route Module](https://reactrouter.com/start/framework/route-module)
- [React Router: Route Module Type Safety](https://reactrouter.com/how-to/route-module-type-safety)

**Next:** Chapter 050 builds a complete task manager that combines nested routes, loaders, actions, validation, and pending UI.
