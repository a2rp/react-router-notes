# Chapter 023: `useFetcher` for Non-Navigating Data Work

## What you will learn

Sometimes a component needs to talk to a route loader or action without changing the current URL. Examples include a search suggestion box, an inline save button, or a delete button in a list. `useFetcher` gives that interaction its own data and pending state without creating a navigation.

In this chapter you will learn:

- How a fetcher differs from `<Form>` and `useNavigation`.
- How to load data with `fetcher.load()`.
- How to submit a form with `<fetcher.Form>` or `fetcher.submit()`.
- How to read fetcher state, data, and submitted form values.
- When to give a fetcher a shared key.

## 1. Navigation versus fetcher

A normal `<Form>` usually causes a navigation and updates the browser history. A fetcher interacts with a route loader or action while staying on the current page.

| Tool | Changes the current location? | State scope |
| --- | --- | --- |
| `<Form>` / `useSubmit` | Usually yes | Global navigation via `useNavigation` |
| `<fetcher.Form>` / `fetcher.submit` | No | That fetcher instance |
| `fetcher.load(url)` | No | That fetcher instance |

Use a fetcher when the user should stay on the same page and the result belongs to a local interaction.

## 2. Create a fetcher

Call `useFetcher()` inside a component rendered under a Data Router or Framework router:

```jsx
import { useFetcher } from "react-router";

function SaveButton() {
  const fetcher = useFetcher();
  const isBusy = fetcher.state !== "idle";

  return (
    <fetcher.Form method="post" action="/settings/theme">
      <input type="hidden" name="theme" value="dark" />
      <button type="submit" disabled={isBusy}>
        {isBusy ? "Saving…" : "Use dark theme"}
      </button>
    </fetcher.Form>
  );
}
```

The target route needs an action. A fetcher form does not push a new history entry, but the action can still mutate data and trigger loader revalidation by default.

## 3. Fetcher states and data

A fetcher tracks its own state:

- `"idle"`: no request is active.
- `"loading"`: it is loading route data.
- `"submitting"`: it is submitting to an action.

The fetcher also exposes `data`, which is the latest result returned by its loader or action, and `formData` while a submission is pending.

```jsx
const fetcher = useFetcher();

if (fetcher.state === "submitting") {
  // A mutation is being submitted.
}

if (fetcher.state === "loading") {
  // Data is loading or revalidating.
}

const result = fetcher.data;
const submittedTitle = fetcher.formData?.get("title");
```

Use this local state for a row's save/delete indicator. `useNavigation()` describes navigations; a fetcher's state describes its own request.

## 4. Load data without navigating

The `fetcher.load(url)` method calls the matching route loader without changing the current page:

```jsx
import { useFetcher } from "react-router";

function UserPreview({ userId }) {
  const fetcher = useFetcher();

  return (
    <section>
      <button onClick={() => fetcher.load(`/users/${userId}/preview`)}>
        Load preview
      </button>
      {fetcher.state !== "idle" && <p role="status">Loading preview…</p>}
      {fetcher.data && <p>{fetcher.data.displayName}</p>}
    </section>
  );
}
```

The target route needs a loader. This is helpful for suggestions, popovers, previews, or other secondary data that should not replace the main route.

## 5. Submit data without navigating

You can use the fetcher's form component:

```jsx
function RenameTask({ task }) {
  const fetcher = useFetcher();
  const busy = fetcher.state !== "idle";

  return (
    <fetcher.Form method="post" action={`/tasks/${task.id}/rename`}>
      <label>
        Task title
        <input name="title" defaultValue={task.title} />
      </label>
      <button type="submit" disabled={busy}>
        {busy ? "Saving…" : "Save"}
      </button>
      {fetcher.data?.error && <p role="alert">{fetcher.data.error}</p>}
    </fetcher.Form>
  );
}
```

Or submit programmatically:

```jsx
function MarkReadButton({ messageId }) {
  const fetcher = useFetcher();

  return (
    <button
      type="button"
      disabled={fetcher.state !== "idle"}
      onClick={() => fetcher.submit(
        { intent: "mark-read" },
        { method: "post", action: `/messages/${messageId}` },
      )}
    >
      Mark as read
    </button>
  );
}
```

Use explicit action URLs when the button is outside the route whose action should run.

## 6. Return validation data

An action can return data that appears on `fetcher.data`:

```js
export async function action({ request, params }) {
  const formData = await request.formData();
  const raw = formData.get("title");
  const title = typeof raw === "string" ? raw.trim() : "";

  if (!title) return { error: "A title is required." };

  await renameTask(params.taskId, title);
  return { ok: true };
}
```

The component can show the result without changing routes:

```jsx
{fetcher.data?.error && <p role="alert">{fetcher.data.error}</p>}
{fetcher.data?.ok && <p role="status">Saved.</p>}
```

For HTTP-status-aware validation contracts, use the documented `data` response helper and an appropriate 4xx status. Keep expected user-correctable errors distinct from unexpected failures.

## 7. Fetcher keys and sharing state

By default, a fetcher is scoped to the component that creates it. You may provide a unique key to identify one fetcher and access the same fetcher state elsewhere:

```jsx
const fetcher = useFetcher({ key: "global-search" });
```

Another component can call `useFetcher({ key: "global-search" })` to access the same fetcher. Use shared keys only when two components truly need the same request state. Most forms should use a local unkeyed fetcher to avoid accidental coupling.

## 8. Fetchers and revalidation

When a fetcher submits to an action successfully, React Router normally revalidates relevant route loaders so server-backed UI stays current. The fetcher itself owns its pending/data state; `useNavigation` may remain idle because the URL did not change.

Do not disable revalidation casually. If a mutation updates a record displayed in a loader, fresh loader data is usually the simplest way to synchronize the UI. Later chapters discuss optimistic UI and revalidation details.

## 9. Common mistakes

| Mistake | Better approach |
| --- | --- |
| Using `useNavigation` to track a non-navigating fetcher form | Read that fetcher's `state`. |
| Expecting a fetcher submission to change the URL | Use `<Form>` when navigation/history should change. |
| Forgetting the target route needs a loader/action | Define the route handler at the `action` URL. |
| Showing stale action errors after a new attempt | Clear or replace the feedback when the user starts a new request. |
| Sharing one fetcher key across unrelated controls | Give each independent interaction its own fetcher. |
| Mutating without checking server permissions | Authenticate and authorize the action on the server. |
| Skipping revalidation for a changed server record | Keep default revalidation unless a measured reason supports a custom strategy. |

## 10. Practice exercises

### Exercise 1: Choose a fetcher

A “favorite” star should update without taking the user to another page. Which tool is a good fit?

**Answer:** A `useFetcher` with a `<fetcher.Form>` or `fetcher.submit()` targeting an action.

### Exercise 2: Read pending state

Which property indicates whether a fetcher is idle, loading, or submitting?

**Answer:** `fetcher.state`.

### Exercise 3: Read a validation error

An action returns `{ error: "Title required" }` to a fetcher submission. Where can the component read it?

**Answer:** `fetcher.data?.error`.

### Exercise 4: Load a preview

Which method calls a loader without navigating: `fetcher.load(url)` or `navigate(url)`?

**Answer:** `fetcher.load(url)`.

### Exercise 5: Select the right state source

Your page-level `navigation.state` is idle, but an inline fetcher save is in progress. Which state should the row inspect?

**Answer:** The row's own `fetcher.state`.

## 11. Coding challenge: inline task completion

Create a task row with a button to mark the task complete. Use a fetcher so the route does not navigate. Disable the row's button while submitting, show “Updating…”, and display a returned error.

### One possible solution

```jsx
import { useFetcher } from "react-router";

function TaskRow({ task }) {
  const fetcher = useFetcher();
  const busy = fetcher.state !== "idle";

  return (
    <li>
      <span>{task.title}</span>
      <fetcher.Form method="post" action={`/tasks/${task.id}/complete`}>
        <button name="completed" value="true" disabled={busy}>
          {busy ? "Updating…" : task.completed ? "Completed" : "Mark complete"}
        </button>
      </fetcher.Form>
      {fetcher.data?.error && <p role="alert">{fetcher.data.error}</p>}
    </li>
  );
}
```

The matching action should validate the task ID, check that the current user may edit the task, update it, and return an error if the operation fails. After a successful action, allow route data to revalidate so the list reflects the saved state.

## Chapter checklist

- [ ] I can explain why a fetcher is useful when the URL should stay put.
- [ ] I can load route data with `fetcher.load`.
- [ ] I can submit to an action with `<fetcher.Form>` or `fetcher.submit`.
- [ ] I can display the fetcher's pending state and returned data.
- [ ] I use independent fetchers for independent interactions.

## Further reading

- [React Router: Using Fetchers](https://reactrouter.com/how-to/fetchers)
- [React Router: `useFetcher`](https://reactrouter.com/api/hooks/useFetcher)
- [React Router: Form versus fetcher](https://reactrouter.com/explanation/form-vs-fetcher)
