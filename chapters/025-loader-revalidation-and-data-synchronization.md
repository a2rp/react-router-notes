# Chapter 025: Loader Revalidation and Data Synchronization

## What you will learn

After an action changes server data, the page needs current data. React Router can re-run relevant loaders automatically. This process is called **revalidation**.

You will learn:

- What causes route loaders to revalidate.
- Why automatic revalidation is a good default.
- How to request revalidation for an external event with `useRevalidator`.
- How `shouldRevalidate` and `defaultShouldRevalidate` can skip work.
- How to avoid stale UI and unnecessary data-fetching code.

## 1. What does revalidation mean?

Suppose a loader displays a list of tasks and an action creates one. Revalidation runs the relevant loader again so the list reflects the saved task:

```text
Loader returns tasks ──> page displays list
       │
       └─ action creates task ──> router re-runs loader ──> fresh list
```

Without synchronization, the server could contain the new task while the browser still displays the old list. React Router's data APIs coordinate this refresh for you.

## 2. The normal default: let the router revalidate

After a successful action submitted through `<Form>`, `useSubmit`, or a fetcher, React Router normally revalidates active route loaders. GET navigations can also revalidate when route parameters or search parameters change. Exact default rules differ between Data Mode and Framework Mode, so check the documentation for the mode and version in your project.

For common create/read/update/delete interactions, start with the default. This is usually simpler and safer than writing custom synchronization logic.

```jsx
function TaskList() {
  const tasks = useLoaderData();
  const fetcher = useFetcher();

  return (
    <main>
      <fetcher.Form method="post" action="/tasks/new">
        <input name="title" required />
        <button type="submit">Add task</button>
      </fetcher.Form>
      <ul>{tasks.map((task) => <li key={task.id}>{task.title}</li>)}</ul>
    </main>
  );
}
```

After the action saves a task, the task-list loader revalidates by default. You do not need to separately run `fetch('/api/tasks')` in an effect just to refresh the same route data.

## 3. When loaders usually run again

At a high level, loaders may revalidate when:

- A navigation changes relevant route parameters.
- A GET navigation changes search parameters used by the loader.
- A successful action may have changed data displayed by the active routes.
- The app explicitly asks for revalidation.

React Router avoids blindly re-running every loader for every possible event. The exact rules depend on router mode, action status, whether a fetcher or navigation initiated the event, and route configuration.

An action returning a 4xx validation result is generally treated differently from a successful mutation. This prevents reloading page data for a form that was rejected without changing data.

## 4. Manual revalidation for external changes

Sometimes data changes outside normal route actions: another browser tab updates a record, a WebSocket reports an update, or the user returns to a tab after a long time. `useRevalidator` provides a manual `revalidate()` function for those situations:

```jsx
import { useRevalidator } from "react-router";

function RefreshButton() {
  const revalidator = useRevalidator();

  return (
    <button
      type="button"
      onClick={() => revalidator.revalidate()}
      disabled={revalidator.state !== "idle"}
    >
      {revalidator.state === "idle" ? "Refresh data" : "Refreshing…"}
    </button>
  );
}
```

The revalidator exposes `state`, which is usually `"idle"` or `"loading"`. This API is not normally needed after submitting a standard action; the router already revalidates for you.

### Revalidate on window focus

Conceptual example:

```jsx
function RevalidateOnFocus() {
  const revalidator = useRevalidator();

  useEffect(() => {
    function handleFocus() {
      if (revalidator.state === "idle") revalidator.revalidate();
    }

    window.addEventListener("focus", handleFocus);
    return () => window.removeEventListener("focus", handleFocus);
  }, [revalidator]);

  return null;
}
```

For a production focus listener, avoid duplicate requests and consider whether the app actually needs a refresh every time. A real-time app may use another update channel and revalidate selectively.

## 5. Skip revalidation for one request

If one submission cannot affect the route's displayed data, the call site can opt out of default revalidation:

```jsx
<Form
  method="post"
  action="/analytics/record-view"
  defaultShouldRevalidate={false}
>
  <button type="submit">Record view</button>
</Form>
```

The same option is available on supported links and submit APIs. Use this only when you know the action cannot affect the loader data being skipped. A mistaken opt-out can leave the page stale.

## 6. Advanced route-level `shouldRevalidate`

A route can define `shouldRevalidate` to make a per-loader decision. In Data Mode this is set on the route object; in Framework Mode it is exported from the route module.

```js
function shouldRevalidate({
  formMethod,
  formAction,
  defaultShouldRevalidate,
}) {
  if (formMethod === "POST" && formAction?.endsWith("/analytics")) {
    return false;
  }

  return defaultShouldRevalidate;
}
```

The important safe pattern is to preserve `defaultShouldRevalidate` for cases your code does not specifically understand. If you define `shouldRevalidate`, you take responsibility for overriding the default decision for that route.

Returning `false` for every event is dangerous. It can prevent updates after a successful mutation, a changed route parameter, or an important search change. Also, a child route skipping its loader does not automatically skip its parent or sibling loaders; each matched route makes its own decision.

## 7. Avoid duplicate client state for server data

If a loader already owns the current task list, copying it into `useState` and manually syncing after every mutation creates two sources of truth:

```jsx
// Often unnecessary duplication for route-owned data
const tasks = useLoaderData();
const [localTasks, setLocalTasks] = useState(tasks);
```

Instead, use `useLoaderData()` as the confirmed list, let actions mutate server data, and let revalidation update the result. Local React state is still appropriate for drafts, open panels, or temporary UI choices that are not server data.

Optimistic UI can show an in-flight predicted value, but after the request the server-backed loader data should confirm the final state. See Chapter 024.

## 8. A full synchronization example

```jsx
// routes/tasks.jsx
export async function loader() {
  return taskStore.list();
}

export async function action({ request }) {
  const formData = await request.formData();
  const titleValue = formData.get("title");
  const title = typeof titleValue === "string" ? titleValue.trim() : "";

  if (!title) {
    return data({ error: "Enter a title." }, { status: 400 });
  }

  await taskStore.create({ title });
  return { ok: true };
}

export default function Tasks() {
  const tasks = useLoaderData();
  const fetcher = useFetcher();

  return (
    <main>
      <fetcher.Form method="post">
        <label>
          Task
          <input name="title" />
        </label>
        <button type="submit" disabled={fetcher.state !== "idle"}>
          {fetcher.state === "idle" ? "Add" : "Adding…"}
        </button>
        {fetcher.data?.error && <p role="alert">{fetcher.data.error}</p>}
      </fetcher.Form>
      <ul>{tasks.map((task) => <li key={task.id}>{task.title}</li>)}</ul>
    </main>
  );
}
```

The successful action updates the store, then active loader data revalidates and returns the new tasks. A validation error returns 400 and can be shown without pretending the task was created.

## 9. Common mistakes

| Mistake | Better approach |
| --- | --- |
| Manually refetching after every route action | Start with the router's automatic revalidation. |
| Returning `false` from every `shouldRevalidate` case | Fall back to `defaultShouldRevalidate` unless you have a precise reason. |
| Assuming every loader always runs after every navigation | Learn the defaults for your mode/version; React Router avoids unnecessary work. |
| Using manual revalidation for ordinary CRUD | Use `<Form>`, `useSubmit`, or `useFetcher`; actions revalidate automatically. |
| Keeping copied server data in local state and forgetting to sync it | Render confirmed route data from loader results. |
| Disabling revalidation without checking which routes depend on the data | Verify every active loader that may display the changed record. |
| Assuming a child `shouldRevalidate` controls its parent | Each matched route decides independently. |

## 10. Practice exercises

### Exercise 1: Refresh after create

You add a task through a successful fetcher action. What usually refreshes the list loader?

**Answer:** React Router's automatic action revalidation.

### Exercise 2: External event

A WebSocket event says a record changed in another client. Which API can request route data again?

**Answer:** `useRevalidator()` and its `revalidate()` method.

### Exercise 3: Choose a call-site opt-out

An analytics-only action cannot change any displayed route data. What can prevent an unnecessary default loader refresh for that submission?

**Answer:** Use `defaultShouldRevalidate={false}` on that specific form/submission, if the app's route behavior confirms it is safe.

### Exercise 4: Preserve the default

Why should a custom `shouldRevalidate` return `defaultShouldRevalidate` for unhandled cases?

**Answer:** It keeps React Router's correct default behavior for parameter changes, search changes, and other events the custom logic does not specifically handle.

### Exercise 5: Avoid two sources of truth

Why might copying loader data into local state create bugs?

**Answer:** The local copy can become stale when loader data revalidates, leaving two competing versions of the same server data.

## 11. Coding challenge: refresh only when appropriate

Build a task list and an analytics-only action. Let successful task mutations use automatic revalidation. Skip revalidation only for the analytics submission. Add a manual Refresh button for an external-change simulation.

### One possible solution

```jsx
function AnalyticsButton() {
  return (
    <Form
      method="post"
      action="/analytics/view"
      defaultShouldRevalidate={false}
    >
      <button type="submit">Record view</button>
    </Form>
  );
}

function TasksPage() {
  const tasks = useLoaderData();
  const revalidator = useRevalidator();

  return (
    <main>
      <button
        type="button"
        disabled={revalidator.state !== "idle"}
        onClick={() => revalidator.revalidate()}
      >
        {revalidator.state === "idle" ? "Refresh" : "Refreshing…"}
      </button>
      <AnalyticsButton />
      <ul>{tasks.map((task) => <li key={task.id}>{task.title}</li>)}</ul>
    </main>
  );
}
```

Keep the ordinary task-creation form at its default revalidation behavior. Verify that new tasks appear after creation, while the analytics-only event does not unnecessarily reload task data. In a real project, measure before optimizing further.

## Chapter checklist

- [ ] I understand how loader revalidation synchronizes server-backed UI.
- [ ] I rely on default revalidation for ordinary action mutations.
- [ ] I use `useRevalidator` for external changes, not standard CRUD.
- [ ] I preserve `defaultShouldRevalidate` for unhandled cases.
- [ ] I avoid unnecessary duplicate copies of loader-owned data.

## Further reading

- [React Router: Revalidation Optimization](https://reactrouter.com/how-to/optimize-revalidation)
- [React Router: `useRevalidator`](https://reactrouter.com/api/hooks/useRevalidator)
- [React Router: Route Objects and `shouldRevalidate`](https://reactrouter.com/start/data/route-object)
