# Chapter 026: Error Boundaries and Error Responses

## What you will learn

Loaders, actions, and route components can fail. A route error boundary lets the app replace the failed portion of the UI with a useful message instead of leaving the user with a blank page.

This chapter covers:

- What a route error boundary catches.
- The difference between expected 4xx/5xx responses and JavaScript errors.
- Reading route errors in Data Mode and Framework Mode.
- How nested boundaries choose the closest handler.
- Safe error messages for users and private diagnostics for developers.

## 1. What is a route error boundary?

An error boundary is a route-level fallback UI. In Data and Framework modes, React Router can catch errors from route loaders, actions, and component rendering, then render the closest route boundary in the matched route tree.

```text
Child loader throws
       ↓
Look for the child's ErrorBoundary
       ↓ if none
Use the closest parent ErrorBoundary
```

At minimum, an app should have a root error boundary so failures do not produce a blank app shell.

## 2. Distinguish route responses from ordinary errors

Two common categories are:

1. **Route error response**: a status-bearing error such as 404 Not Found or 403 Forbidden, often thrown from a loader/action.
2. **Unexpected JavaScript error**: a thrown `Error`, such as a bug or unexpected failure.

Use `isRouteErrorResponse(error)` to check whether a thrown value is a route response:

```jsx
import { isRouteErrorResponse } from "react-router";

function describeError(error) {
  if (isRouteErrorResponse(error)) {
    return `${error.status} ${error.statusText}`;
  }
  if (error instanceof Error) return error.message;
  return "Unknown error";
}
```

Do not assume every thrown value is an `Error` instance. The hook returns `unknown`, so narrow the type before reading properties.

## 3. A Data Mode error boundary

In Data Mode, define an `ErrorBoundary` on a route object. The boundary can read the thrown value with `useRouteError()`:

```jsx
import { isRouteErrorResponse, useRouteError } from "react-router";

function RootErrorBoundary() {
  const error = useRouteError();

  if (isRouteErrorResponse(error)) {
    return (
      <main>
        <h1>{error.status} {error.statusText}</h1>
        <p>{String(error.data ?? "The request could not be completed.")}</p>
      </main>
    );
  }

  return (
    <main>
      <h1>Something went wrong</h1>
      <p>Please try again later.</p>
    </main>
  );
}
```

Attach it to a route:

```jsx
{
  path: "/",
  Component: RootLayout,
  ErrorBoundary: RootErrorBoundary,
  children: [/* routes */],
}
```

This Data Mode boundary does not receive a prop automatically; it reads the error through `useRouteError()`.

## 4. Report a not-found response from a loader

If a loader cannot find a record required by the route, it can throw a 404 response to the nearest boundary:

```js
export async function loader({ params }) {
  const product = await productStore.find(params.productId);

  if (!product) {
    throw new Response("Product not found", { status: 404 });
  }

  return { product };
}
```

The route boundary can render a specific message for that status. In current React Router versions, the `data` utility is also commonly used to throw structured data with a status:

```js
import { data } from "react-router";

throw data({ message: "Product not found" }, { status: 404 });
```

Choose a response shape and keep the boundary consistent with it. For an ordinary form validation problem, return action data and show inline field errors rather than throwing to the route boundary. Chapter 021 explains that distinction.

## 5. Framework Mode error boundary

In Framework Mode, a route module exports an `ErrorBoundary`. Generated route types provide the error as a prop:

```tsx
import { isRouteErrorResponse } from "react-router";
import type { Route } from "./+types/product";

export function ErrorBoundary({ error }: Route.ErrorBoundaryProps) {
  if (isRouteErrorResponse(error)) {
    if (error.status === 404) {
      return <h1>Product not found</h1>;
    }
    return <h1>Request failed ({error.status})</h1>;
  }

  return <h1>We could not load this product.</h1>;
}
```

Framework Mode passes the error prop to the route boundary. This differs from the Data Mode pattern above, where `useRouteError()` reads the error. Follow the APIs for the selected mode; do not mix the two signatures.

## 6. Nested error boundaries

The closest boundary in the route tree handles the error. If a child route has no boundary, the error bubbles to the nearest ancestor boundary.

```jsx
const routes = [
  {
    path: "/app",
    Component: AppLayout,
    ErrorBoundary: AppErrorBoundary,
    children: [
      {
        path: "invoices/:invoiceId",
        Component: InvoicePage,
        ErrorBoundary: InvoiceErrorBoundary,
        children: [
          { path: "payments", Component: PaymentsPage },
        ],
      },
    ],
  },
];
```

An error in `PaymentsPage` bubbles to `InvoiceErrorBoundary`; an error in `AppLayout` uses `AppErrorBoundary`. This lets a detail section fail while the rest of the app's shell remains available. If no child boundary exists, the root boundary is the fallback.

## 7. Handle status codes and messages thoughtfully

A user-facing error should tell the visitor what they can do next. It should not expose private implementation details.

```jsx
if (isRouteErrorResponse(error)) {
  if (error.status === 404) return <NotFoundMessage />;
  if (error.status === 403) return <AccessDeniedMessage />;
  return <p>The request failed. Try again later.</p>;
}
```

Avoid rendering raw database messages, stack traces, file paths, tokens, or internal service responses into public HTML. Log diagnostics through a secure server-side reporting path. Framework Mode sanitizes server errors in production, but intentionally thrown data is meant for display and is not automatically sanitized; only throw data you have chosen to expose.

## 8. Error boundaries are not a logging system

An error boundary keeps the UI usable. It does not automatically send the full error to your monitoring service. Error reporting is a separate concern, and server-side handlers should avoid logging expected aborts as application failures.

For a reliable setup:

- Show a safe fallback UI.
- Log unexpected exceptions privately with context such as route and request ID.
- Avoid recording secrets or unnecessary personal data.
- Distinguish expected 404/validation outcomes from unexpected failures.
- Provide a way to retry or navigate to a safe location when appropriate.

## 9. Common mistakes

| Mistake | Better approach |
| --- | --- |
| No root error boundary | Add one so errors do not leave the app blank. |
| Reading `error.message` without checking its type | Use `isRouteErrorResponse` and `instanceof Error` to narrow the value. |
| Throwing for an expected field validation error | Return action data and show the error near the field. |
| Showing database/stack details to visitors | Render safe messages and log diagnostics privately. |
| Adding only a root boundary when a section needs a tailored fallback | Add a closer child boundary for that route section. |
| Assuming Framework and Data boundaries use the same API | Framework receives an error prop; Data Mode can use `useRouteError`. |
| Throwing arbitrary data that includes secrets | Only expose data that is safe for the user-facing boundary. |

## 10. Practice exercises

### Exercise 1: Choose a boundary or action data

A user leaves a required field blank. Should the action return field errors or throw to the route error boundary?

**Answer:** Return action data with a field-specific message. This is an expected, correctable input error.

### Exercise 2: Identify a 404

A loader cannot find invoice `abc`. What status should it report?

**Answer:** 404 Not Found.

### Exercise 3: Find the closest boundary

A payment child route throws. It has no boundary, but its invoice parent has one. Which boundary handles it?

**Answer:** The closest ancestor boundary on the matched route tree: the invoice parent boundary.

### Exercise 4: Narrow an error safely

What utility checks whether a thrown value is a route error response?

**Answer:** `isRouteErrorResponse(error)`.

### Exercise 5: Protect diagnostics

Should a production not-found page display a server stack trace?

**Answer:** No. Show a safe message and log diagnostics privately.

## 11. Coding challenge: a resilient product detail route

Create a product loader that throws 404 when a product is missing and throws a 502-style response when the API is unavailable. Add a route error boundary that displays different user-safe messages for 404, other route responses, ordinary JavaScript errors, and unknown values.

### One possible solution

```js
export async function loader({ params, request }) {
  const response = await fetch(
    `/api/products/${encodeURIComponent(params.productId)}`,
    { signal: request.signal },
  );

  if (response.status === 404) {
    throw new Response("Product not found", { status: 404 });
  }
  if (!response.ok) {
    throw new Response("Product service unavailable", { status: 502 });
  }
  return response.json();
}
```

```jsx
function ProductErrorBoundary() {
  const error = useRouteError();

  if (isRouteErrorResponse(error)) {
    if (error.status === 404) return <h1>We could not find that product.</h1>;
    return <h1>The product service is unavailable. Please try again.</h1>;
  }
  if (error instanceof Error) {
    return <h1>Something went wrong while loading the product.</h1>;
  }
  return <h1>An unknown error occurred.</h1>;
}
```

Attach `ProductErrorBoundary` to the product route object. Verify missing product, API failure, and a deliberate thrown error. Do not render `error.stack` to a production visitor.

## Chapter checklist

- [ ] I can explain what route error boundaries catch.
- [ ] I distinguish route status responses from ordinary JavaScript errors.
- [ ] I know the Data Mode and Framework Mode boundary APIs differ.
- [ ] I understand that the closest matching boundary handles the error.
- [ ] I show safe user messages and keep private diagnostics out of the page.

## Further reading

- [React Router: Error Boundaries](https://reactrouter.com/how-to/error-boundary)
- [React Router: `useRouteError`](https://reactrouter.com/api/hooks/useRouteError)
- [React Router: `isRouteErrorResponse`](https://reactrouter.com/api/utils/isRouteErrorResponse)
