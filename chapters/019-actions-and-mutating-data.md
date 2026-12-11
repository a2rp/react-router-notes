# Chapter 019: Actions and Mutating Data

## What you will learn

Loaders read route data. **Actions** handle data changes such as creating, editing, or deleting a record. In Data and Framework modes, actions connect form submissions to mutations and let React Router refresh route data afterward.

In this chapter you will learn:

- How an action is attached to a route.
- How a form calls an action with a non-GET method.
- How an action reads `FormData` and validates values.
- How route loader data revalidates after a successful mutation.
- How to return action feedback and protect server-side operations.

## 1. Read versus write

A loader answers: “What data should this route display?” An action answers: “What should happen when the user submits a change?”

```text
GET-like navigation → loader reads data → page renders
POST-like submission → action changes data → loaders refresh → page renders current data
```

Keep the responsibilities clear. A loader should generally read; an action should handle a mutation. Do not write to a database just because a page was visited.

## 2. Attach an action to a route

An action is a function on a Data Mode route object:

```jsx
{
  path: "/projects/:projectId",
  loader: projectLoader,
  action: projectAction,
  Component: ProjectPage,
}
```

The action receives a Fetch API `request` and route `params`. It can read submitted form fields with `request.formData()`:

```js
export async function projectAction({ request, params }) {
  const formData = await request.formData();
  const title = formData.get("title");

  return updateProject(params.projectId, { title });
}
```

This example shows the flow only. A real action must validate the data, authenticate the requester, and authorize the requested operation on the server.

## 3. Call the action with `<Form>`

React Router's `<Form>` behaves like an HTML form while connecting a submission to a route action:

```jsx
import { Form } from "react-router";

function EditProjectForm({ project }) {
  return (
    <Form method="post">
      <label>
        Project title
        <input name="title" defaultValue={project.title} />
      </label>
      <button type="submit">Save project</button>
    </Form>
  );
}
```

The form submits to its current route by default. You can set `action="/projects/123"` to target a specific action URL. In a route component, keeping the form's action local is often convenient.

A successful action submission causes React Router to revalidate active loader data by default. That keeps the visible page aligned with the updated server data without manually copying the returned record into every component.

## 4. Validate before mutating

Form fields are user-controlled. They can be empty, unexpected, or forged by someone who does not use your UI. Validate input and permissions at the action/server layer:

```js
export async function projectAction({ request, params }) {
  const formData = await request.formData();
  const titleValue = formData.get("title");
  const title = typeof titleValue === "string" ? titleValue.trim() : "";

  if (title.length < 3) {
    return { error: "Project title must be at least 3 characters." };
  }

  const user = await requireUser(request);
  const project = await getProject(params.projectId);
  await requireProjectEditor(user, project);

  await updateProject(project.id, { title });
  return { ok: true };
}
```

The helper functions are placeholders for your real server implementation. Checking that a user is signed in is not enough; also verify that they have permission to change this particular project.

For Framework Mode, server `action` exports run on the server. A `clientAction` is a different API that runs in the browser. Do not put database credentials or trusted authorization logic in a browser-only client action.

## 5. Display action feedback

For a normal `<Form>` submission that navigates, the route component can read the action's returned value with `useActionData()`:

```jsx
import { Form, useActionData } from "react-router";

function NewProjectPage() {
  const actionData = useActionData();

  return (
    <main>
      <h1>New project</h1>
      <Form method="post">
        <label>
          Title
          <input name="title" />
        </label>
        {actionData?.error && <p role="alert">{actionData.error}</p>}
        <button type="submit">Create</button>
      </Form>
    </main>
  );
}
```

The `role="alert"` helps assistive technology notice an error message. More complete validation and status-code patterns are covered in Chapter 021.

## 6. A complete create-item example

Assume the `/tasks` route has both a loader and an action:

```jsx
// routes/tasks.jsx
import { Form, useLoaderData, useActionData } from "react-router";

export async function loader() {
  return taskStore.list();
}

export async function action({ request }) {
  const formData = await request.formData();
  const value = formData.get("title");
  const title = typeof value === "string" ? value.trim() : "";

  if (!title) return { error: "Enter a task title." };

  await taskStore.create({ title });
  return { ok: true };
}

export default function TasksPage() {
  const tasks = useLoaderData();
  const actionData = useActionData();

  return (
    <main>
      <h1>Tasks</h1>
      <Form method="post">
        <label>
          New task
          <input name="title" />
        </label>
        {actionData?.error && <p role="alert">{actionData.error}</p>}
        <button type="submit">Add task</button>
      </Form>
      <ul>
        {tasks.map((task) => <li key={task.id}>{task.title}</li>)}
      </ul>
    </main>
  );
}
```

The route config attaches both functions:

```jsx
{
  path: "/tasks",
  loader: tasksLoader,
  action: tasksAction,
  Component: TasksPage,
}
```

After a successful form submission, the route loader runs again by default. The task list then displays the saved item. Replace `taskStore` with a real server/database layer in an actual app.

## 7. Actions, HTTP methods, and navigation

`<Form method="post">` calls an action and causes a navigation submission. The destination and submission method are part of the routing request. A normal `<Form>` is useful when the submission should be represented in navigation and can update the page.

React Router's `<Form>` also supports standard form methods such as `get` and `post`. Use GET for reading/searching URL state; use POST for a mutation. Later form chapters discuss FormData, method handling, validation, and pending UI.

## 8. Automatic revalidation

After a successful action, React Router normally re-runs relevant route loaders so the page receives fresh data. This prevents a common bug where the backend changes but the page continues showing an old list.

Start with this automatic behavior. Custom revalidation controls are advanced; disabling refresh can leave the interface out of sync. We will examine `useRevalidator`, `shouldRevalidate`, and related synchronization in later chapters.

## 9. Common mistakes

| Mistake | Better approach |
| --- | --- |
| Mutating data in a loader | Use an action for writes and a loader for reads. |
| Forgetting `method="post"` on a mutation form | Set a non-GET method so React Router calls the action. |
| Assuming inputs are trustworthy | Validate types, length, format, and permissions in the action/server. |
| Updating the UI but not the persistent data | Perform the mutation in the trusted data layer. |
| Manually refreshing every route after an action | Start with React Router's automatic loader revalidation. |
| Hiding validation errors from assistive technology | Associate messages with fields and use suitable live/error semantics. |
| Putting credentials or privileged writes in a client action | Keep trusted server operations on the server. |

## 10. Practice exercises

### Exercise 1: Choose loader or action

Which function should read a task list, and which should create a task?

**Answer:** The loader reads the task list; the action creates a task.

### Exercise 2: Read form data

What two steps read a submitted `title` from a loader/action `request`?

**Answer:** `const formData = await request.formData();` then `const title = formData.get("title");`.

### Exercise 3: Refresh the list

What usually happens to active loader data after a successful action?

**Answer:** React Router automatically revalidates relevant loaders so the UI can display fresh data.

### Exercise 4: Validate permissions

Why is checking that someone is signed in not enough before updating `/projects/:projectId`?

**Answer:** The signed-in user may not own or have edit permission for that specific project. The server must authorize the requested resource operation.

### Exercise 5: Show returned errors

Which hook reads data returned by a route action after a navigation form submission?

**Answer:** `useActionData()`.

## 11. Coding challenge: add a task safely

Create a `/tasks` route with a loader, an action, a form, and a task list. Reject blank titles, display the validation message, and show new tasks after the successful action revalidates the loader.

### One possible solution

```jsx
import { Form, useActionData, useLoaderData } from "react-router";

const tasks = [];
let nextId = 1;

export async function loader() {
  return tasks;
}

export async function action({ request }) {
  const formData = await request.formData();
  const value = formData.get("title");
  const title = typeof value === "string" ? value.trim() : "";

  if (title.length === 0) {
    return { error: "A task title is required." };
  }

  tasks.push({ id: String(nextId++), title });
  return { ok: true };
}

export default function TasksPage() {
  const taskList = useLoaderData();
  const actionData = useActionData();

  return (
    <main>
      <h1>Tasks</h1>
      <Form method="post">
        <label>
          Task title
          <input name="title" />
        </label>
        {actionData?.error && <p role="alert">{actionData.error}</p>}
        <button type="submit">Add task</button>
      </Form>
      <ul>
        {taskList.map((task) => <li key={task.id}>{task.title}</li>)}
      </ul>
    </main>
  );
}
```

This in-memory array only lasts while the JavaScript process is running and is not suitable for production. A real app stores tasks in a database and verifies the user's permissions. Test blank input and a valid title, then confirm the list updates without manually refreshing the browser.

## Chapter checklist

- [ ] I can explain how actions differ from loaders.
- [ ] I can attach an action to a Data/Framework route.
- [ ] I can submit a mutation with `<Form method="post">`.
- [ ] I validate input and authorization on the trusted server.
- [ ] I understand successful actions trigger loader revalidation by default.

## Further reading

- [React Router: Actions](https://reactrouter.com/start/data/actions)
- [React Router: Framework Actions](https://reactrouter.com/start/framework/actions)
- [React Router: `<Form>`](https://reactrouter.com/api/components/Form)
