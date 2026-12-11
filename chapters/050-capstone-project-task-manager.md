# Chapter 050: Capstone Project — Task Manager

Build a small task manager called **Focus Board**. It will have a task list, status filters, task details, create/edit forms, validation, and pending feedback. This project combines routing, loaders, actions, nested layouts, search parameters, and error handling.

## What you will build

Routes:

| URL | Purpose |
|---|---|
| `/` | Redirect to the task list or show a welcome page |
| `/tasks` | List tasks with an optional status filter |
| `/tasks/new` | Create a task |
| `/tasks/:taskId` | View task details |
| `/tasks/:taskId/edit` | Edit an existing task |

Each task has an `id`, `title`, `description`, `status` (`open` or `done`), and `createdAt`. Use a real database or a server-only persistence layer in a deployed app. An in-memory array is useful for a first exercise, but it resets on server restart and may be shared across users; do not mistake it for production storage.

## Step 1: Create the application

Use the current official React Router Framework Mode starter command and follow its prompts. Package names and starter commands may change, so consult the official Quick Start for the version you install. Confirm that these work before adding the capstone:

```bash
npm install
npm run dev
npm run build
```

Use TypeScript if it is available in your starter. This chapter uses Framework Mode route modules and generated route types. In Data Mode, the same route ideas apply but the route objects and component data APIs differ.

## Step 2: Configure nested routes

Here is a route configuration using explicit route modules:

```tsx
// app/routes.ts
import {
  type RouteConfig,
  index,
  route,
} from "@react-router/dev/routes";

export default [
  index("./routes/home.tsx"),
  route("tasks", "./routes/tasks/layout.tsx", [
    index("./routes/tasks/list.tsx"),
    route("new", "./routes/tasks/new.tsx"),
    route(":taskId", "./routes/tasks/detail.tsx"),
    route(":taskId/edit", "./routes/tasks/edit.tsx"),
  ]),
] satisfies RouteConfig;
```

The task layout renders shared navigation and an `<Outlet />` for the selected child route:

```tsx
// app/routes/tasks/layout.tsx
import { Link, Outlet } from "react-router";

export default function TaskLayout() {
  return (
    <main>
      <header>
        <h1>Focus Board</h1>
        <nav aria-label="Task navigation">
          <Link to="/tasks">All tasks</Link>{" "}
          <Link to="/tasks/new">Create task</Link>
        </nav>
      </header>
      <Outlet />
    </main>
  );
}
```

Route order is not a substitute for clear route patterns. The static `/new` path is a separate route from `/:taskId`; make sure the config and route matching behave as expected in your installed version.

## Step 3: Define a persistence boundary

Keep route modules separate from database details. Create a server-only module with functions like these:

```ts
// app/models/task.server.ts (interface sketch)
export type TaskStatus = "open" | "done";

export type Task = {
  id: string;
  title: string;
  description: string;
  status: TaskStatus;
  createdAt: string;
};

export async function listTasks(filter: "all" | TaskStatus): Promise<Task[]> {
  // TODO: query your database, filtering and sorting on the server
  throw new Error("Connect listTasks to your persistence layer");
}

export async function findTask(id: string): Promise<Task | null> {
  // TODO: query by id; return null when it does not exist
  throw new Error("Connect findTask to your persistence layer");
}

export async function createTask(input: {
  title: string;
  description: string;
}): Promise<Task> {
  // TODO: insert a row and return the stored task
  throw new Error("Connect createTask to your persistence layer");
}

export async function updateTask(
  id: string,
  input: { title: string; description: string; status: TaskStatus },
): Promise<Task | null> {
  // TODO: update and return the task, or null when id is unknown
  throw new Error("Connect updateTask to your persistence layer");
}
```

These are intentionally unimplemented boundaries: the course does not assume a particular database. Use a SQLite/PostgreSQL adapter or another persistent store. Never import database credentials into browser code. Framework Mode keeps server-only loader/action code out of the client bundle, but secrets still belong in server environment variables.

## Step 4: List and filter tasks with a loader

Read the filter from the URL so it can be bookmarked and shared:

```tsx
// app/routes/tasks/list.tsx
import { Link, useSearchParams } from "react-router";
import type { Route } from "./+types/list";
import { listTasks } from "~/models/task.server";

export async function loader({ request }: Route.LoaderArgs) {
  const url = new URL(request.url);
  const requested = url.searchParams.get("status");
  const filter = requested === "open" || requested === "done" ? requested : "all";
  const tasks = await listTasks(filter);
  return { tasks, filter };
}

export default function TaskList({ loaderData }: Route.ComponentProps) {
  const [searchParams] = useSearchParams();
  const { tasks, filter } = loaderData;

  return (
    <section>
      <h2>Tasks</h2>
      <nav aria-label="Filter tasks">
        <Link to="/tasks">All</Link>{" "}
        <Link to="/tasks?status=open">Open</Link>{" "}
        <Link to="/tasks?status=done">Done</Link>
      </nav>
      <p>Showing: {filter}. URL status: {searchParams.get("status") ?? "all"}</p>
      {tasks.length === 0 ? (
        <p>No tasks match this filter. <Link to="/tasks/new">Create one</Link>.</p>
      ) : (
        <ul>
          {tasks.map((task) => (
            <li key={task.id}>
              <Link to={`/tasks/${task.id}`}>{task.title}</Link> — {task.status}
            </li>
          ))}
        </ul>
      )}
    </section>
  );
}
```

The `useSearchParams` value is included here to demonstrate reading query state, but the server loader should be the source of the displayed list. Avoid maintaining a second task array in component state.

## Step 5: Create tasks with an action and validation

Validate on the server because client-side constraints can be bypassed. Keep validation errors as ordinary returned data so the form can show them without treating the input as an application crash.

```tsx
// app/routes/tasks/new.tsx
import { Form, Link, redirect, useActionData } from "react-router";
import type { Route } from "./+types/new";
import { createTask } from "~/models/task.server";

export async function action({ request }: Route.ActionArgs) {
  const formData = await request.formData();
  const title = String(formData.get("title") ?? "").trim();
  const description = String(formData.get("description") ?? "").trim();

  if (title.length < 3) {
    return { errors: { title: "Use at least 3 characters." }, values: { title, description } };
  }
  if (title.length > 100) {
    return { errors: { title: "Keep the title under 100 characters." }, values: { title, description } };
  }

  const task = await createTask({ title, description });
  return redirect(`/tasks/${task.id}`);
}

export default function NewTask() {
  const actionData = useActionData<typeof action>();
  const errors = actionData && "errors" in actionData ? actionData.errors : undefined;
  const values = actionData && "values" in actionData ? actionData.values : undefined;

  return (
    <section>
      <h2>Create a task</h2>
      <Form method="post">
        <label htmlFor="title">Title</label>
        <input id="title" name="title" required minLength={3} maxLength={100}
          defaultValue={values?.title ?? ""} aria-invalid={Boolean(errors?.title)}
          aria-describedby={errors?.title ? "title-error" : undefined} />
        {errors?.title && <p id="title-error" role="alert">{errors.title}</p>}

        <label htmlFor="description">Description</label>
        <textarea id="description" name="description" maxLength={1000}
          defaultValue={values?.description ?? ""} />

        <button type="submit">Create task</button>
        <Link to="/tasks">Cancel</Link>
      </Form>
    </section>
  );
}
```

The code returns safe field-level errors and preserves values. The server must also enforce the description length and any business rules.

## Step 6: Load a task and handle not-found

```tsx
// app/routes/tasks/detail.tsx
import { Link, data } from "react-router";
import type { Route } from "./+types/detail";
import { findTask } from "~/models/task.server";

export async function loader({ params }: Route.LoaderArgs) {
  const task = await findTask(params.taskId);
  if (!task) throw data("Task not found", { status: 404 });
  return { task };
}

export default function TaskDetail({ loaderData }: Route.ComponentProps) {
  const { task } = loaderData;
  return (
    <article>
      <h2>{task.title}</h2>
      <p>{task.description || "No description."}</p>
      <p>Status: {task.status}</p>
      <Link to={`/tasks/${task.id}/edit`}>Edit</Link>{" "}
      <Link to="/tasks">Back to tasks</Link>
    </article>
  );
}
```

## Step 7: Edit and complete tasks

Use an action for edits. A task ID from a URL is untrusted input: the persistence layer must verify that the task exists and that the signed-in user is allowed to change it.

```tsx
// app/routes/tasks/edit.tsx — core loader/action idea
import { data, redirect } from "react-router";
import type { Route } from "./+types/edit";
import { findTask, updateTask } from "~/models/task.server";

export async function loader({ params }: Route.LoaderArgs) {
  const task = await findTask(params.taskId);
  if (!task) throw data("Task not found", { status: 404 });
  return { task };
}

export async function action({ request, params }: Route.ActionArgs) {
  const formData = await request.formData();
  const title = String(formData.get("title") ?? "").trim();
  const description = String(formData.get("description") ?? "").trim();
  const status = formData.get("status");

  if (title.length < 3 || title.length > 100) {
    return { error: "Title must be 3–100 characters." };
  }
  if (status !== "open" && status !== "done") {
    return { error: "Choose a valid task status." };
  }

  const task = await updateTask(params.taskId, { title, description, status });
  if (!task) throw data("Task not found", { status: 404 });
  return redirect(`/tasks/${task.id}`);
}
```

Render a `<Form method="post">` with named fields `title`, `description`, and a select named `status`. Include current values from `loaderData.task`. In a complete project, display the returned `error` beside the form and preserve submitted values.

The snippet uses helpers from earlier sections; ensure the route imports `data`, `redirect`, and model functions and uses the correct generated `Route` type paths for your file layout.

## Step 8: Add pending feedback

Use router state rather than inventing a parallel `isLoading` flag:

```tsx
import { Form, useNavigation } from "react-router";

function CreateTaskForm() {
  const navigation = useNavigation();
  const isSaving = navigation.state === "submitting";

  return (
    <Form method="post" aria-busy={isSaving}>
      <label htmlFor="title">Title</label>
      <input id="title" name="title" required />
      <button disabled={isSaving} type="submit">
        {isSaving ? "Saving…" : "Create task"}
      </button>
      {isSaving && <p role="status">Saving your task…</p>}
    </Form>
  );
}
```

If you use this inside the create route, keep the action and component from Step 5 and incorporate the pending state into that form. The snippet is focused on the state pattern, not a second action definition.

## Step 9: Add status filtering and empty/error states

The list loader already reads `?status=`. Add clear navigation for `all`, `open`, and `done`, plus:

- an empty state when the database has no tasks;
- a no-matches state when a filter has no results;
- an error boundary for unexpected loader or render failures;
- links to create a task and return to the full list.

Do not hide a server failure by returning an empty array. A genuine empty result and a failed database request are different states.

## Step 10: Verify the app

Manually try this sequence:

1. Open `/tasks` directly.
2. Create a valid task and confirm the detail page appears.
3. Try a title that is too short; confirm the validation message and typed text remain.
4. Edit the task and change its status to `done`.
5. Filter with `/tasks?status=done` and `/tasks?status=open`.
6. Open a nonexistent task URL and confirm a 404 boundary appears.
7. Refresh each nested URL directly on the production-like server.
8. Use keyboard-only navigation and check visible focus and labels.

## Exercises

### Exercise 1: Route matching

What is the parameter name for `/tasks/:taskId/edit`?

**Answer:** `taskId`. Read `params.taskId`; do not assume the key is `id`.

### Exercise 2: Validation location

Where must title length be enforced if the app has an HTML `maxLength` attribute?

**Answer:** On the server action too. Browser validation improves usability but is not a security boundary.

### Exercise 3: Filter state

Why store the status filter in `?status=done` instead of only component state?

**Answer:** The URL can be bookmarked, shared, refreshed, and traversed with browser history. The loader can derive data from the same URL.

## Challenges

### Challenge A: Add deletion

Add a delete form that includes a confirmation step and returns to `/tasks` after deletion.

**Sample solution outline:** Submit a POST to the task detail route with a named `intent=delete`; in the action, authenticate and authorize, verify the intent and task ID, delete through the model, then `redirect("/tasks")`. Render an accessible confirmation dialog or a clearly labeled button. Add tests proving another user's task cannot be deleted.

### Challenge B: Add due dates

Add an optional `dueDate` field, validate it on the server, store it as a date-only value, display it with a clear locale format, and test missing and invalid values.

**Sample solution outline:** Add the field to the persistence schema and model type; parse `FormData`; validate format and allowed range; persist the normalized date; add a labeled date input; return field errors; test valid, empty, malformed, and boundary dates. Never trust a browser-provided date as authorization logic.

## Key takeaways

- The capstone uses nested route modules, URL-driven filters, loaders, actions, redirects, and error handling.
- Server actions validate all submitted values before persistence.
- Keep persistence behind a model boundary and use durable storage for real deployments.
- Router actions revalidate page loader data by default, keeping the task list synchronized.
- Use router pending state for feedback and test the actual deployed deep URLs.

## Further reading

- [React Router: Routing](https://reactrouter.com/start/framework/routing)
- [React Router: Data Loading](https://reactrouter.com/start/framework/data-loading)
- [React Router: Actions](https://reactrouter.com/start/framework/actions)
- [React Router: Picking a Mode](https://reactrouter.com/start/modes)

**Next:** Chapter 051 adds automated tests, accessibility checks, and deployment verification to the capstone.
