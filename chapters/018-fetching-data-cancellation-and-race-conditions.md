# Chapter 018: Fetching Data, Cancellation, and Race Conditions

## What you will learn

Network requests do not always finish in the order they started. If a user searches for `ca` and quickly changes it to `cat`, the response for `ca` might arrive last. Showing that old result after the user typed `cat` is a race-condition bug.

This chapter explains:

- How React Router handles interrupted navigations and stale data.
- How to pass a loader's `request.signal` to `fetch`.
- How fetchers cancel their own interrupted requests.
- Why client cancellation does not guarantee that a server operation stopped.
- How to reason about stale responses and safe mutations.

## 1. What is a race condition?

Imagine two requests start in this order:

```text
Request A: search for "ca"   ─────────────────── finishes second
Request B: search for "cat"       ───── finishes first
```

If the UI displays whichever request finishes last, it may show results for `ca` even though the input says `cat`. The result is stale because a newer request has already started.

Network delay is unpredictable. A fast local request may finish after a slow remote request, and users can click links or submit forms repeatedly while an earlier operation is still pending.

## 2. React Router coordinates navigations

For route navigations, React Router follows browser-like behavior. If a user starts navigating to one page and then chooses another before the first navigation has finished, React Router cancels the interrupted navigation's in-flight route data requests and processes the newer navigation.

This helps prevent the old navigation's stale data from replacing the newer page. For revalidations, React Router similarly avoids committing stale revalidation responses when a newer response has already arrived.

You usually do not need to implement a separate “latest request wins” counter for ordinary route loader navigations. Use the router's loader/action system so it can coordinate route data with navigation.

## 3. Pass `request.signal` to fetch

In a Data Mode loader, pass the supplied abort signal to `fetch`:

```js
export async function searchLoader({ request }) {
  const url = new URL(request.url);
  const query = url.searchParams.get("q") ?? "";

  const response = await fetch(
    `/api/search?q=${encodeURIComponent(query)}`,
    { signal: request.signal },
  );

  if (!response.ok) {
    throw new Response("Search failed", { status: response.status });
  }

  return response.json();
}
```

When React Router interrupts that navigation, it aborts the request signal. The browser's `fetch` can then stop waiting for the response and release resources. Passing the signal also makes the cancellation relationship clear to any code that wraps the request.

If you call another abortable API from the loader, pass the same signal when it supports one. Some APIs and libraries accept an `AbortSignal`; check their documentation.

## 4. Search-as-you-type with a fetcher

A fetcher can load data without navigating the whole page. When the same fetcher starts a newer request, React Router cancels its own interrupted request and keeps the UI associated with the latest one.

Conceptual Framework/Data route example:

```jsx
// Search route loader
export async function loader({ request }) {
  const url = new URL(request.url);
  const query = url.searchParams.get("q") ?? "";
  return query ? searchCities(query) : [];
}
```

The component can submit the form as the user types:

```jsx
import { useFetcher } from "react-router";

function CitySearch() {
  const fetcher = useFetcher();

  function handleChange(event) {
    const form = event.currentTarget.form;
    if (form) fetcher.submit(form);
  }

  const cities = fetcher.data ?? [];

  return (
    <fetcher.Form action="/city-search" role="search">
      <label>
        Find a city
        <input name="q" onChange={handleChange} />
      </label>
      {fetcher.state !== "idle" && <p>Searching…</p>}
      {fetcher.state === "idle" && cities.length === 0 && (
        <p>No matching cities.</p>
      )}
      <ul>
        {cities.map((city) => <li key={city.id}>{city.name}</li>)}
      </ul>
    </fetcher.Form>
  );
}
```

This example shows the coordination idea, but real type-ahead controls also need keyboard interaction, focus management, screen-reader announcements, and perhaps a debounce to reduce request volume. Those accessibility details are discussed in Chapter 045.

Each fetcher instance manages its own request. Starting a new request on fetcher A does not cancel an unrelated request on fetcher B. A fetcher can interrupt itself when it starts another request.

## 5. Cancellation is not server rollback

Aborting a browser request means the client no longer needs that response. It does **not** guarantee the server stopped processing the request. The server may already have received it and may continue an operation.

This is especially important for writes. If a user submits a payment or creates a record and navigates away, the browser cancellation does not prove that the server did not commit the operation. Design server mutations to handle retries and duplicate submissions safely where needed.

For example, payment APIs commonly use idempotency keys. A database write may need a transaction or uniqueness rule. Do not rely on client-side abort as a transaction rollback mechanism.

## 6. Handle aborts without noisy error messages

When a request is aborted, the resulting error may be an `AbortError`. In a loader, allow expected navigation cancellation to propagate through router handling instead of converting it into a scary “server is down” screen:

```js
export async function loader({ request }) {
  try {
    const response = await fetch("/api/report", {
      signal: request.signal,
    });
    if (!response.ok) {
      throw new Response("Report unavailable", { status: response.status });
    }
    return response.json();
  } catch (error) {
    if (request.signal.aborted) {
      // The navigation no longer needs this result. Let cancellation remain cancellation.
      throw error;
    }
    throw error;
  }
}
```

The explicit catch is not necessary if you do not need custom handling; `fetch` already rejects on abort. Do not swallow all errors and return fake empty data, because that can hide actual failures. On the server, avoid reporting intentionally aborted requests as application failures in your logs.

## 7. A manual latest-request pattern outside route loaders

If a request is not managed by a route loader or fetcher, an `AbortController` can cancel the prior client request. This example is useful for understanding the browser API, though route loaders/fetchers are preferred when the work belongs to route navigation.

```jsx
import { useEffect, useState } from "react";

function ManualSearch({ query }) {
  const [results, setResults] = useState([]);
  const [error, setError] = useState(null);

  useEffect(() => {
    const controller = new AbortController();

    async function runSearch() {
      try {
        setError(null);
        const response = await fetch(
          `/api/search?q=${encodeURIComponent(query)}`,
          { signal: controller.signal },
        );
        if (!response.ok) throw new Error("Search request failed");
        setResults(await response.json());
      } catch (err) {
        if (err.name !== "AbortError") setError(err);
      }
    }

    runSearch();
    return () => controller.abort();
  }, [query]);

  if (error) return <p role="alert">Search failed.</p>;
  return <Results items={results} />;
}
```

Each query change causes React to clean up the previous effect before starting the next one. That cleanup aborts the prior request. The new response can then update the current results. Add a debounce if you want to wait briefly after typing before sending a request.

## 8. Race conditions and mutations

React Router prevents many stale UI responses, but the server remains the source of truth for data integrity. Two users can update the same record; a request can reach the server just as the browser cancels it; a retry can repeat an operation.

Use the right server-side tools for the risk:

- Validate the current record before updating it.
- Use transactions for multi-step changes that must succeed together.
- Use idempotency keys for operations where retries must not duplicate the effect.
- Use version columns or conditional updates when lost updates matter.
- Authenticate and authorize each operation on the server.

The router protects interface consistency; it cannot replace backend correctness.

## 9. Common mistakes

| Mistake | Better approach |
| --- | --- |
| Assuming requests always finish in start order | Expect network responses to arrive in any order. |
| Ignoring `request.signal` in a loader fetch | Pass the signal so interrupted work can be canceled. |
| Writing separate stale-response logic for ordinary router navigation | Let loaders/actions/fetchers coordinate their managed requests. |
| Believing a canceled browser request rolled back the server | Make server writes safe for retries and duplicates. |
| Showing “service failure” for an expected navigation abort | Distinguish cancellation from genuine server errors. |
| One fetcher request cancels every fetcher | Each fetcher instance manages its own work; it can interrupt itself. |
| Swallowing all errors and rendering empty data | Handle aborts deliberately and report actual failures appropriately. |

## 10. Practice exercises

### Exercise 1: Order of completion

Search request A starts first, request B starts second, and B returns first. Which results should the user see?

**Answer:** The results for B, the most recent query. Showing A afterward would be stale.

### Exercise 2: Connect the signal

What option passes a loader's abort signal into `fetch`?

**Answer:** `fetch(url, { signal: request.signal })`.

### Exercise 3: Understand client cancellation

If the browser aborts a `POST`, can you conclude the server did not process it?

**Answer:** No. The server may already have received and processed it. Use server-side idempotency and transaction safeguards for important writes.

### Exercise 4: Fetcher scope

Does starting a new request from one fetcher automatically cancel a separate fetcher's request?

**Answer:** No. A fetcher can interrupt its own previous request; separate fetcher instances are independent for that behavior.

### Exercise 5: Pick the right tool

You need search suggestions that update without changing the route. Which React Router tool is a good fit?

**Answer:** A `useFetcher` instance can submit to a loader without a navigation.

## 11. Coding challenge: robust city suggestions

Build a type-ahead search that:

- Uses one fetcher for suggestions.
- Shows “Searching…” while a request is pending.
- Does not show results for a previous query after a newer query is submitted.
- Displays an empty state and a real error state.
- Passes `request.signal` to the server-side fetch.

### One possible solution

```jsx
// Loader endpoint route
export async function loader({ request }) {
  const url = new URL(request.url);
  const query = (url.searchParams.get("q") ?? "").trim();
  if (!query) return [];

  const response = await fetch(
    `https://api.example.test/cities?q=${encodeURIComponent(query)}`,
    { signal: request.signal },
  );
  if (!response.ok) {
    throw new Response("City search failed", { status: response.status });
  }
  return response.json();
}
```

```jsx
import { useFetcher } from "react-router";

function CitySuggestions() {
  const fetcher = useFetcher();
  const cities = fetcher.data ?? [];

  return (
    <fetcher.Form action="/city-search" role="search">
      <label>
        Search cities
        <input
          name="q"
          onChange={(event) => {
            if (event.currentTarget.form) {
              fetcher.submit(event.currentTarget.form);
            }
          }}
        />
      </label>
      {fetcher.state !== "idle" && <p aria-live="polite">Searching…</p>}
      {fetcher.state === "idle" && fetcher.data && cities.length === 0 && (
        <p>No cities found.</p>
      )}
      <ul>
        {cities.map((city) => <li key={city.id}>{city.name}</li>)}
      </ul>
    </fetcher.Form>
  );
}
```

Add an error boundary for the loader failure and keyboard-accessible suggestion selection for a production version. Verify by throttling the network and typing quickly; the UI should not replace newer results with an older response.

## Chapter checklist

- [ ] I can explain how response timing causes race conditions.
- [ ] I know React Router cancels interrupted navigations and avoids stale commits.
- [ ] I pass `request.signal` to loader fetch requests.
- [ ] I understand browser abort does not roll back server work.
- [ ] I use fetchers for independent non-navigation work and handle pending/error/empty states.

## Further reading

- [React Router: Race Conditions](https://reactrouter.com/explanation/race-conditions)
- [React Router: Network Concurrency Management](https://reactrouter.com/explanation/concurrency)
- [MDN: AbortController](https://developer.mozilla.org/docs/Web/API/AbortController)
