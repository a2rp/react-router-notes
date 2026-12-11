# Chapter 009: Query Strings and `useSearchParams`

## What you will learn

Search a product catalog for a phrase, filter it by category, or choose a sort order. These choices often belong in the URL after a question mark:

```text
/products?q=lamp&category=home&sort=price
```

The part after `?` is the query string (also called the search string). React Router's `useSearchParams` hook reads and updates it. Because the values are in the URL, users can bookmark, share, refresh, and navigate back to a particular search.

After this chapter, you can:

- Distinguish route parameters from query parameters.
- Read values with `URLSearchParams` methods.
- Update query values through `setSearchParams`.
- Parse and validate text values such as page numbers.
- Build a small filterable list whose state is reflected in the URL.

## 1. Route parameters versus query parameters

A route parameter is part of the path and often identifies a particular record:

```text
/products/42
```

With a route like `/products/:productId`, `useParams()` returns `productId === "42"`.

Query parameters follow `?` and commonly describe a view or search:

```text
/products?category=home&page=2
```

Here `category` and `page` are query parameters. The route may simply be `/products`; use `useSearchParams` to access the query values.

| URL part | Example | Common purpose |
| --- | --- | --- |
| Path segment | `/products/42` | Identify a record or section |
| Query string | `?q=lamp&sort=price` | Search, filtering, sorting, pagination |
| Hash | `#reviews` | Point to a location within the page |

## 2. Read query values

`useSearchParams` returns a pair: the current `URLSearchParams` object and a function that updates the URL.

```jsx
import { useSearchParams } from "react-router";

function SearchSummary() {
  const [searchParams] = useSearchParams();
  const query = searchParams.get("q") ?? "";

  return <p>You searched for: {query || "everything"}</p>;
}
```

If the page is `/products?q=desk%20lamp`, `get("q")` returns the decoded text `desk lamp`. Use `.get(name)` to read the first value, `.has(name)` to check whether a key exists, and `.getAll(name)` when a key can appear multiple times.

```js
const params = new URLSearchParams("?tag=beginner&tag=react");
params.get("tag"); // "beginner" (first value)
params.getAll("tag"); // ["beginner", "react"]
params.has("sort"); // false
```

`URLSearchParams` is a browser web API; it is not a plain JavaScript object. Use its methods rather than `searchParams.q`.

## 3. Update the URL with `setSearchParams`

Calling the setter causes a navigation to the updated search URL:

```jsx
import { useSearchParams } from "react-router";

function SortPicker() {
  const [searchParams, setSearchParams] = useSearchParams();
  const sort = searchParams.get("sort") ?? "name";

  function chooseSort(event) {
    setSearchParams({ sort: event.target.value });
  }

  return (
    <label>
      Sort by
      <select value={sort} onChange={chooseSort}>
        <option value="name">Name</option>
        <option value="price">Price</option>
      </select>
    </label>
  );
}
```

Selecting price updates the URL to include `?sort=price`. The URL can now be copied or bookmarked, and browser back/forward navigation can revisit earlier choices.

You can set several values at once:

```js
setSearchParams({ q: "desk lamp", category: "home", page: "1" });
```

Values are strings in the URL. If you provide a number, convert it to text explicitly when that makes your intent clearer: `page: String(2)`.

## 4. Preserve other values when changing one filter

Passing an object to `setSearchParams` creates the search parameters represented by that object. If a page should keep existing keys while changing one key, update the current parameters:

```jsx
function SortButtons() {
  const [searchParams, setSearchParams] = useSearchParams();

  function setSort(sort) {
    const next = new URLSearchParams(searchParams);
    next.set("sort", sort);
    next.delete("page"); // a changed sort usually restarts pagination
    setSearchParams(next);
  }

  return (
    <div>
      <button onClick={() => setSort("name")}>Sort by name</button>
      <button onClick={() => setSort("price")}>Sort by price</button>
    </div>
  );
}
```

Making a copy is useful because `URLSearchParams` is mutable. Do not mutate the hook's object and expect the URL to update automatically. Call `setSearchParams` with the next values.

The setter also accepts a callback:

```js
setSearchParams((current) => {
  const next = new URLSearchParams(current);
  next.set("sort", "price");
  return next;
});
```

React Router documents that multiple calls to this setter in one tick do not queue and build on each other like React state updates. Prefer one call that changes all desired keys together.

## 5. Build a search form that follows the URL

Here is a compact example for a product list. The input reads its value from the URL, and submitting the form updates the query string.

```jsx
import { useSearchParams } from "react-router";

const products = [
  { id: "1", name: "Desk lamp", category: "home" },
  { id: "2", name: "Travel mug", category: "kitchen" },
  { id: "3", name: "Reading lamp", category: "home" },
];

function ProductsPage() {
  const [searchParams, setSearchParams] = useSearchParams();
  const query = searchParams.get("q") ?? "";
  const category = searchParams.get("category") ?? "all";

  const visibleProducts = products.filter((product) => {
    const matchesText = product.name.toLowerCase().includes(query.toLowerCase());
    const matchesCategory = category === "all" || product.category === category;
    return matchesText && matchesCategory;
  });

  function handleSubmit(event) {
    event.preventDefault();
    const formData = new FormData(event.currentTarget);
    const next = new URLSearchParams(searchParams);
    const nextQuery = String(formData.get("q") ?? "").trim();

    if (nextQuery) next.set("q", nextQuery);
    else next.delete("q");

    next.set("page", "1");
    setSearchParams(next);
  }

  return (
    <main>
      <h1>Products</h1>
      <form onSubmit={handleSubmit}>
        <label>
          Search products
          <input name="q" defaultValue={query} />
        </label>
        <button type="submit">Search</button>
      </form>

      <label>
        Category
        <select
          value={category}
          onChange={(event) => {
            const next = new URLSearchParams(searchParams);
            next.set("category", event.target.value);
            next.set("page", "1");
            setSearchParams(next);
          }}
        >
          <option value="all">All</option>
          <option value="home">Home</option>
          <option value="kitchen">Kitchen</option>
        </select>
      </label>

      {visibleProducts.length === 0 ? (
        <p>No products match those filters.</p>
      ) : (
        <ul>
          {visibleProducts.map((product) => (
            <li key={product.id}>{product.name} ({product.category})</li>
          ))}
        </ul>
      )}
    </main>
  );
}
```

For a full application, consider making the input controlled if it must update on every keystroke. A submitted form is a good starting point because it avoids navigating on every character. In a Data or Framework route, a route loader can read `request.url` and use the query string to fetch the matching results; that approach is covered later.

## 6. Parse and validate query values

Query values are text, and users can edit them directly. A page value should be checked before being used:

```js
function readPage(searchParams) {
  const rawPage = searchParams.get("page");
  const page = Number(rawPage ?? "1");

  if (!Number.isInteger(page) || page < 1) {
    return 1;
  }

  return page;
}
```

For constrained choices, use an allowlist:

```js
const allowedSorts = new Set(["name", "price"]);
const requestedSort = searchParams.get("sort");
const sort = allowedSorts.has(requestedSort) ? requestedSort : "name";
```

Do not treat query parameters as trusted input. Validate on the server when they affect database queries, access decisions, or other sensitive behavior.

## 7. Repeated keys and removal

Some filters allow selecting more than one value. A URL may contain `?tag=react&tag=beginner`:

```js
const tags = searchParams.getAll("tag");
```

To set repeated values, the current React Router setter supports array values in its object initializer:

```js
setSearchParams({ tag: ["react", "beginner"] });
```

To remove one key, use `.delete()` on a copy and submit it:

```js
const next = new URLSearchParams(searchParams);
next.delete("q");
setSearchParams(next);
```

To remove all query parameters, call `setSearchParams({})`. Think about which other values should be preserved before replacing the entire query string.

## 8. `defaultInit` does not immediately rewrite the URL

You may supply defaults when calling the hook:

```js
const [searchParams] = useSearchParams({ page: "1", sort: "name" });
```

The defaults can be read when the URL has no such values, but React Router's documented `defaultInit` does not change the browser URL on the first render. If the canonical URL must visibly include those defaults, call the setter intentionally or redirect/normalize in your route logic.

## 9. Common mistakes

| Mistake | Better approach |
| --- | --- |
| Reading `searchParams.q` | Use `searchParams.get("q")`. |
| Forgetting a missing key returns `null` | Use a fallback, such as `get("q") ?? ""`. |
| Treating `page` as a number | Parse it, then validate it. |
| Mutating `searchParams` without calling the setter | Copy it, change the copy, and call `setSearchParams`. |
| Replacing all filters when only one changed | Copy existing parameters, then update the relevant key. |
| Calling the setter several times in one event and expecting updates to queue | Make one combined update. |
| Trusting query input in server-side operations | Validate it on the server as well. |

## 10. Practice exercises

Attempt these before checking the answer beneath each one.

### Exercise 1: Read a search string

For `/books?q=history&page=3`, what does `searchParams.get("q")` return? What does `searchParams.get("page")` return?

**Answer:** It returns the strings `"history"` and `"3"`. The second value is not a number until you convert it.

### Exercise 2: Remove an empty search term

When a user submits a blank search input, should the URL contain `q=` or omit `q`? Show one way to omit it.

**Answer:** Either can be a deliberate convention; this course's example omits it. Copy the params, then call `next.delete("q")` and pass `next` to `setSearchParams`.

### Exercise 3: Preserve a filter

The URL is `?q=lamp&category=home`. Update `sort=price` without losing the other keys.

**Answer:**

```js
const next = new URLSearchParams(searchParams);
next.set("sort", "price");
setSearchParams(next);
```

### Exercise 4: Validate pagination

What should your code do for `?page=-2`, `?page=2.5`, or `?page=hello`?

**Answer:** Treat them as invalid and use a safe default such as page 1, or show a validation state. Use `Number(...)`, `Number.isInteger(...)`, and a positive lower bound before using the value.

### Exercise 5: Multiple values

Which method reads every `tag` from `?tag=router&tag=react`?

**Answer:** `searchParams.getAll("tag")`, which returns `["router", "react"]`.

## 11. Coding challenge: shareable task filters

Create a task list with a search box and a status filter (`all`, `open`, `done`). Keep both choices in the URL as `q` and `status`. Refresh the page and confirm the same results remain selected. Include a reset button that removes both values.

### One possible solution

```jsx
import { useSearchParams } from "react-router";

const tasks = [
  { id: "a", title: "Read route docs", status: "open" },
  { id: "b", title: "Build search page", status: "done" },
  { id: "c", title: "Practice query strings", status: "open" },
];

function TaskFilters() {
  const [searchParams, setSearchParams] = useSearchParams();
  const query = searchParams.get("q") ?? "";
  const status = searchParams.get("status") ?? "all";

  const visibleTasks = tasks.filter((task) => {
    const matchesText = task.title.toLowerCase().includes(query.toLowerCase());
    const matchesStatus = status === "all" || task.status === status;
    return matchesText && matchesStatus;
  });

  function updateParam(name, value) {
    const next = new URLSearchParams(searchParams);
    if (value) next.set(name, value);
    else next.delete(name);
    setSearchParams(next);
  }

  function reset() {
    setSearchParams({});
  }

  return (
    <main>
      <h1>Tasks</h1>
      <label>
        Search
        <input
          value={query}
          onChange={(event) => updateParam("q", event.target.value)}
        />
      </label>
      <label>
        Status
        <select value={status} onChange={(event) => updateParam("status", event.target.value)}>
          <option value="all">All tasks</option>
          <option value="open">Open</option>
          <option value="done">Done</option>
        </select>
      </label>
      <button type="button" onClick={reset}>Reset filters</button>
      <ul>
        {visibleTasks.map((task) => (
          <li key={task.id}>{task.title} — {task.status}</li>
        ))}
      </ul>
    </main>
  );
}
```

This example updates on each keystroke, which demonstrates the URL connection but may create many history entries in a real app. For a production search box, consider submitting on Enter, debouncing, or replacing the current history entry where appropriate. Also add a guard so an invalid `status` value falls back to `all`.

## Chapter checklist

- [ ] I can explain how query strings differ from dynamic path parameters.
- [ ] I can read values with `.get()` and repeated values with `.getAll()`.
- [ ] I can update a query value while preserving the other filters.
- [ ] I know the hook setter causes navigation and values remain strings.
- [ ] I validate query values before relying on them.

## Further reading

- [React Router: URL values](https://reactrouter.com/start/declarative/url-values)
- [React Router: `useSearchParams` API](https://reactrouter.com/api/hooks/useSearchParams)
- [MDN: URLSearchParams](https://developer.mozilla.org/docs/Web/API/URLSearchParams)
