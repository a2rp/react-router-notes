# Chapter 016: Loaders and Reading Route Data

## What you will learn

A route often needs data before it can show useful content. A **loader** is a function associated with a Data or Framework route that gets data for that route. React Router runs matched loaders during navigation, then makes each route's result available to its component.

In this chapter you will learn:

- What a loader does and when it runs.
- How to add a loader to a Data Mode route object.
- How to read its result with `useLoaderData`.
- How to fetch JSON safely and handle failed responses.
- Why route components should not fetch the same route data in a mount effect.

## 1. The loader idea

Without a loader, a component might render an empty shell, start a fetch in `useEffect`, then render again when the data arrives. With a route loader, the router knows that the route needs data and runs the loader as part of the navigation before rendering that route's component.

```text
User visits /books
       ↓
React Router matches the /books route
       ↓
The route loader gets the books
       ↓
The component renders with the loader result
```

Loaders are available in Data Mode and Framework Mode. A plain Declarative `<Routes>` setup does not run route loaders.

## 2. Add a loader to a Data Mode route

The loader function can be defined in a module and attached to its route object:

```jsx
import { createBrowserRouter } from "react-router";
import BooksPage, { loader as booksLoader } from "./routes/books-page";

const router = createBrowserRouter([
  {
    path: "/books",
    loader: booksLoader,
    Component: BooksPage,
  },
]);
```

For a first example, the loader can return a local array:

```jsx
export async function loader() {
  return [
    { id: "1", title: "The Web Book" },
    { id: "2", title: "Learning React" },
  ];
}
```

The route component reads the result using `useLoaderData`:

```jsx
import { useLoaderData } from "react-router";

export default function BooksPage() {
  const books = useLoaderData();

  return (
    <main>
      <h1>Books</h1>
      <ul>
        {books.map((book) => <li key={book.id}>{book.title}</li>)}
      </ul>
    </main>
  );
}
```

The data shape returned by the loader becomes the value read by the route's `useLoaderData()` call. Prefer returning a named object for data that has multiple parts:

```js
return { books, count: books.length };
```

Then read it as `const { books, count } = useLoaderData();`.

## 3. Fetch JSON in a loader

Loaders can use `fetch` to call an API. Check the response before trying to parse it:

```jsx
export async function loader() {
  const response = await fetch("/api/books");

  if (!response.ok) {
    throw new Response("Could not load books", {
      status: response.status,
    });
  }

  return response.json();
}
```

The component receives the parsed JSON:

```jsx
import { useLoaderData } from "react-router";

export default function BooksPage() {
  const books = useLoaderData();
  return <h1>{books.length} books</h1>;
}
```

`fetch` does not reject just because the server returned an HTTP error such as 404 or 500. The `response.ok` check catches non-success status codes. Network failures can still throw; route error boundaries are used to handle loader errors and will be covered in Chapter 026.

## 4. Use route loaders for route data

Avoid putting the primary data load for a route in a component effect when a loader is available:

```jsx
// Usually not the best route-data pattern in Data/Framework mode
useEffect(() => {
  fetch("/api/books").then(/* update local state */);
}, []);
```

That approach can briefly render incomplete content, requires separate loading/error state, and may not coordinate with navigation. A loader lets the router prepare route data as part of matching/navigation. Effects are still useful for genuine client-side side effects such as subscriptions, timers, or browser integrations.

## 5. A fuller working example

This example shows the main pieces of a small Data Mode route. Assume the project already uses a single `RouterProvider` as shown in Chapter 015.

```jsx
// routes/books-page.jsx
import { Link, useLoaderData } from "react-router";

export async function loader() {
  const response = await fetch("/api/books");
  if (!response.ok) {
    throw new Response("Books could not be loaded", {
      status: response.status,
    });
  }
  return response.json();
}

export default function BooksPage() {
  const books = useLoaderData();

  return (
    <main>
      <h1>Library</h1>
      {books.length === 0 ? (
        <p>No books have been added yet.</p>
      ) : (
        <ul>
          {books.map((book) => (
            <li key={book.id}>
              <Link to={`/books/${book.id}`}>{book.title}</Link>
            </li>
          ))}
        </ul>
      )}
    </main>
  );
}
```

The router connects the loader and component:

```jsx
import { createBrowserRouter } from "react-router";
import BooksPage, { loader as booksLoader } from "./routes/books-page";

export const router = createBrowserRouter([
  {
    path: "/books",
    loader: booksLoader,
    Component: BooksPage,
  },
]);
```

The API endpoint `/api/books` must exist in the application or development server. A frontend loader cannot invent a backend endpoint. For early practice without a server, return a local array from the loader instead.

## 6. Loaders run for matched route branches

When a user navigates to a route, the router finds the matching route branch and runs the required loaders before rendering the new page. In Data Mode, matched loaders can run in parallel by default. Do not rely on a parent loader finishing first to protect child loaders or to prepare values that child loaders secretly depend on. Each loader should obtain and validate what it needs through its own request/params/context or a deliberately configured shared mechanism.

The router also manages when loader data is refreshed after navigation or a successful action. Later chapters explain route parameters, requests, actions, and revalidation in detail.

## 7. Framework Mode has a different component interface

The same loader idea applies in Framework Mode, but route modules export `loader` and receive typed route props. A simplified example looks like this:

```tsx
import type { Route } from "./+types/books";

export async function loader({ request }: Route.LoaderArgs) {
  const response = await fetch("https://example.test/api/books", {
    signal: request.signal,
  });
  if (!response.ok) throw new Response("Books unavailable", { status: 502 });
  return response.json();
}

export default function Books({ loaderData }: Route.ComponentProps) {
  return <h1>{loaderData.length} books</h1>;
}
```

In a Framework route module, React Router generates the route types and provides loader data through `Route.ComponentProps`; do not copy the Data Mode `useLoaderData()` example into a Framework route without adapting it. This course covers Framework route modules later.

## 8. Common mistakes

| Mistake | Better approach |
| --- | --- |
| Expecting loaders to run under plain `<BrowserRouter><Routes>` | Use Data Mode's `createBrowserRouter` or Framework Mode. |
| Forgetting to attach the loader to the route object | Add `loader: booksLoader` to the route. |
| Calling `response.json()` without checking `response.ok` | Handle unsuccessful status codes first. |
| Returning one shape but rendering another | Keep the loader return shape and component destructuring aligned. |
| Loading route data in an effect and also in a loader | Choose the route loader for primary route data to avoid duplicate requests. |
| Assuming parent loader always runs before child loader | Matched Data Mode loaders can run in parallel; avoid hidden sequencing dependencies. |
| Exposing server-only credentials in a browser fetch | Keep secrets on the server and use an appropriate server endpoint. |

## 9. Practice exercises

### Exercise 1: Connect the route and loader

What property attaches `booksLoader` to a Data Mode route object?

**Answer:** `loader: booksLoader`.

### Exercise 2: Read the result

A loader returns `{ users, total }`. What should a component read?

**Answer:** `const { users, total } = useLoaderData();` in a Data Mode route component.

### Exercise 3: Handle a 500

Why is `if (!response.ok)` useful after `fetch`?

**Answer:** `fetch` resolves for HTTP responses such as 404 and 500; checking `ok` lets the loader report an unsuccessful status instead of treating the response as good JSON data.

### Exercise 4: Pick an API

You need a component to get route data before it renders in Data Mode. Should you use a loader or a `useEffect` fetch?

**Answer:** Use a route loader for the primary route data. Use effects for side effects that are not route data loading.

### Exercise 5: Find the mode mismatch

Your component uses `useLoaderData`, but your app only has `<BrowserRouter>` and `<Routes>`. What is the problem?

**Answer:** The component is using a Data Mode API without a Data Router. Convert the app to `createBrowserRouter` and `RouterProvider`, or remain in Declarative mode and use another data-fetching approach.

## 10. Coding challenge: load a directory

Create a Data Mode route `/people` whose loader returns or fetches a list of people. Render their names and roles. Include an empty-state message, and handle an unsuccessful API response.

### One possible solution

```jsx
// people-route.jsx
import { useLoaderData } from "react-router";

export async function loader() {
  const response = await fetch("/api/people");
  if (!response.ok) {
    throw new Response("People could not be loaded", {
      status: response.status,
    });
  }
  return response.json();
}

export default function PeoplePage() {
  const people = useLoaderData();

  return (
    <main>
      <h1>People</h1>
      {people.length === 0 ? (
        <p>No people are listed yet.</p>
      ) : (
        <ul>
          {people.map((person) => (
            <li key={person.id}>
              <strong>{person.name}</strong> — {person.role}
            </li>
          ))}
        </ul>
      )}
    </main>
  );
}
```

Attach it to a route object:

```jsx
{
  path: "/people",
  loader: peopleLoader,
  Component: PeoplePage,
}
```

For a local-only exercise without an API, replace the `fetch` body with `return [{ id: "1", name: "Sam", role: "Designer" }];`. Test both a non-empty list and an empty array.

## Chapter checklist

- [ ] I can explain what a route loader does.
- [ ] I can attach a loader to a Data Mode route object.
- [ ] I can read its result with `useLoaderData`.
- [ ] I check the HTTP status before using fetched JSON.
- [ ] I understand Framework route modules provide loader data differently.

## Further reading

- [React Router: Data Mode data loading](https://reactrouter.com/start/data/data-loading)
- [React Router: Framework Mode data loading](https://reactrouter.com/start/framework/data-loading)
- [React Router: Route Objects](https://reactrouter.com/start/data/route-object)
