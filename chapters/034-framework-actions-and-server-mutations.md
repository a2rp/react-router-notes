# Chapter 034: Framework Actions and Server Mutations

## What you will learn

A **mutation** changes data: creating a task, editing a profile, or deleting a comment. In React Router Framework Mode, a route `action` is a natural place to handle a submitted change. This chapter explains what actions do, how a form calls one, how the action reads data, and what happens to the page after the action finishes.

You will learn to:

- Define a route `action` for server-side work.
- Submit a React Router `<Form>` to an action.
- Read form values from `request.formData()`.
- Return action data or redirect after a successful mutation.
- Understand automatic loader revalidation.
- Keep validation and authorization on the server.

## 1. What is a route action?

A loader reads data for a route. An action handles data sent to a route, usually to create, update, or delete something. In Framework Mode, an exported `action` runs on the server. It can safely call server-side code such as a database module, as long as the module does not leak secrets through returned data.

The basic flow is:

```text
user submits form -> React Router calls matching action -> action checks and saves data
                   -> action returns a result or redirect -> route data is refreshed
```

An action is not automatically safe merely because it runs on the server. It must still validate submitted values, authenticate the user, authorize the requested change, and handle failures.

## 2. Create a simple action

Here is an action that creates a task. The storage functions are placeholders for code you would write for your database or API.

```tsx
// app/routes/tasks.tsx
import { Form } from "react-router";
import type { Route } from "./+types/tasks";
import { addTask, getTasks } from "../models/tasks.server";

export async function loader() {
  return { tasks: await getTasks() };
}

export async function action({ request }: Route.ActionArgs) {
  const formData = await request.formData();
  const title = formData.get("title");

  if (typeof title !== "string" || title.trim() === "") {
    return { error: "Enter a task title." };
  }

  await addTask({ title: title.trim() });
  return { success: true };
}

export default function TasksPage({
  loaderData,
  actionData,
}: Route.ComponentProps) {
  return (
    <main>
      <h1>Tasks</h1>
      <Form method="post">
        <label>
          New task
          <input name="title" />
        </label>
        <button type="submit">Add task</button>
      </Form>

      {actionData?.error && <p role="alert">{actionData.error}</p>}
      {actionData?.success && <p role="status">Task added.</p>}

      <ul>
        {loaderData.tasks.map((task) => (
          <li key={task.id}>{task.title}</li>
        ))}
      </ul>
    </main>
  );
}
```

The `name="title"` attribute matters. HTML form controls are submitted by name, so the action retrieves that value with `formData.get("title")`. `request.formData()` is asynchronous because the request body must be read.

The example shows input checking to teach the flow. Chapter 035 develops a more complete form validation pattern.

## 3. Submit with `<Form>`

Import `<Form>` from `react-router` in a Framework Mode app. It behaves like an HTML form while coordinating with React Router. A `POST` submission calls the matching route action:

```tsx
import { Form } from "react-router";

export default function NewNotePage() {
  return (
    <Form method="post">
      <label>
        Note title
        <input name="title" required />
      </label>
      <button type="submit">Save note</button>
    </Form>
  );
}
```

If the form is on the route that owns the action, the action defaults to that route. You can set `action="/notes/new"` to target a specific route. Use the right HTTP method: forms that change server state should normally use `method="post"`, not a `GET` link.

React Router enhances the form after JavaScript loads. In server-rendered projects, HTML form behavior can provide a basic submission before client JavaScript loads as well. This progressive enhancement is one reason to prefer a real form for form-like tasks.

## 4. Read values safely from FormData

`FormData.get()` returns a `FormDataEntryValue` or `null`. A value may be a string, a file, or absent. Do not assume every submitted field is a string:

```ts
const formData = await request.formData();
const titleValue = formData.get("title");

if (typeof titleValue !== "string") {
  return { error: "A title is required." };
}

const title = titleValue.trim();
```

For a checkbox, the field may be absent when unchecked. For a file input, the value may be a `File`. The server should enforce the expected type and any size or content restrictions.

## 5. Return data or redirect

An action can return a result such as validation feedback:

```ts
return { error: "That title is already in use." };
```

The route component receives returned navigation action data through `actionData`. This is useful when the submitted form should stay visible, such as when displaying validation messages.

After a successful create or update, you may redirect to another URL:

```ts
import { redirect } from "react-router";

export async function action({ request }: Route.ActionArgs) {
  const formData = await request.formData();
  const title = formData.get("title");

  if (typeof title !== "string" || !title.trim()) {
    return { error: "Enter a title." };
  }

  const task = await addTask({ title: title.trim() });
  return redirect(`/tasks/${task.id}`);
}
```

Redirect-after-save helps prevent an accidental repeat submission when a user refreshes the destination page. Choose either a stay-and-show-result flow or a redirect flow based on what makes sense for the user.

## 6. Loader revalidation after an action

After a route action completes, React Router normally revalidates loaders for the current page so the UI can show current server data. For the task example, `loader()` runs again and obtains the updated list. You usually do not need to manually edit a copy of loader data to reflect a normal successful mutation.

This is a helpful default:

```text
before submit: loader returns ["Buy tea"]
action:       add "Read a book"
after action: loader runs again and returns ["Buy tea", "Read a book"]
```

Later chapters cover pending UI, fetchers, and when a route should revalidate. Do not disable revalidation casually: stale UI can make users believe a change did not save or show data they are no longer allowed to see.

## 7. The browser can also have an action

Framework Mode supports `clientAction` for mutation work that runs in the browser. If both a `clientAction` and a server `action` are defined, `clientAction` takes priority for the browser submission. Use it when the app intentionally performs the mutation through a client-accessible API or local client data layer.

```ts
export async function clientAction({ request }: Route.ClientActionArgs) {
  const formData = await request.formData();
  const title = formData.get("title");

  if (typeof title !== "string" || !title.trim()) {
    return { error: "Enter a title." };
  }

  const response = await fetch("/api/tasks", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ title: title.trim() }),
  });

  if (!response.ok) {
    return { error: "The task could not be saved." };
  }

  return { success: true };
}
```

The API must perform its own validation and authorization. Client-side checks improve feedback but are not a security boundary. For private database operations, a server `action` is generally the straightforward choice.

## 8. Security and correctness checklist

For every action that changes important data:

1. Read and validate the submitted values on the server.
2. Authenticate the request where the operation requires a signed-in user.
3. Check that this user is allowed to change this particular record.
4. Save only intended fields; do not trust a submitted user ID or role.
5. Return only safe feedback and data.
6. Handle expected failures without exposing stack traces or database details.
7. Consider request forgery protections appropriate to the session and deployment setup.

Authentication answers “who is making this request?” Authorization answers “may this user perform this exact operation on this record?” Both checks matter. Chapter 043 looks at broader web security risks.

## 9. Common mistakes

| Mistake | Better approach |
| --- | --- |
| Using `GET` to create or delete a record | Use a mutation method such as `POST`; keep `GET` safe for reading. |
| Forgetting a `name` on an input | Give each submitted control a name and retrieve that same name in the action. |
| Assuming `formData.get()` always returns a string | Check its type and handle `null` or file values. |
| Trusting browser-side validation | Validate again in the server action. |
| Writing a database query directly in a page component | Put server mutation logic in an action and server-only model module. |
| Returning a success message before the save completes | Await the mutation, then return success or redirect. |
| Assuming the loader list updates itself without revalidation | React Router normally revalidates after an action; keep loader data as the source of truth. |
| Checking only whether a user is signed in | Also authorize the operation on the specific record. |

## 10. Practice exercises

### Exercise 1: Choose the method

Should a form that creates a support ticket use `GET` or `POST`?

**Answer:** `POST`, because creating a ticket changes server state.

### Exercise 2: Find a submitted field

An input has `name="email"`. Which key should the action use with `formData.get()`?

**Answer:** `formData.get("email")`.

### Exercise 3: Handle a missing input

Why should an action check whether a value from `formData.get()` is a string?

**Answer:** The value might be `null` when absent or a `File` for a file input. Type checking avoids treating an unexpected value as text.

### Exercise 4: Validation location

If a form already uses the HTML `required` attribute, does the server still need to validate?

**Answer:** Yes. Client-side validation can be bypassed, so the server must validate untrusted input.

### Exercise 5: What updates the list?

After a successful action adds an item, what normally causes the page's loader data to reflect the saved list?

**Answer:** React Router automatically revalidates route loaders after the action completes.

## 11. Challenges with solutions

### Challenge A: Add a task safely

Create a form with a named title input and an action that rejects blank titles before calling `addTask()`.

**One solution:**

```tsx
import { Form } from "react-router";
import type { Route } from "./+types/tasks";
import { addTask } from "../models/tasks.server";

export async function action({ request }: Route.ActionArgs) {
  const formData = await request.formData();
  const value = formData.get("title");

  if (typeof value !== "string" || value.trim() === "") {
    return { error: "A task title is required." };
  }

  await addTask({ title: value.trim() });
  return { success: true };
}

export default function NewTask() {
  return (
    <Form method="post">
      <label>
        Task title <input name="title" />
      </label>
      <button type="submit">Create task</button>
    </Form>
  );
}
```

The action still needs authentication and authorization if tasks belong to users. The model function is illustrative.

### Challenge B: Decide between action data and redirect

For a sign-in form with invalid credentials, should the action return inline error data or redirect to the dashboard?

**Example answer:** Return inline error data so the user can correct the form. Redirect to the dashboard only after valid credentials and a successful sign-in.

### Challenge C: Find the security gap

An action accepts `ownerId` from a hidden input and creates a task for that ID without checking the current user. What is wrong?

**Answer:** Hidden inputs are user-controlled. The action must identify the signed-in user from trusted session/authentication data and authorize the operation server-side instead of trusting the submitted `ownerId`.

## Chapter recap

- A Framework Mode `action` handles route mutations on the server.
- React Router `<Form method="post">` submits form data to an action.
- The action reads values with `request.formData()` and must validate them.
- Return action data for inline results or redirect after a successful change.
- Loaders normally revalidate after an action so the UI reflects current data.
- Browser validation is not security; authenticate and authorize on the server.

## Further reading

- [Framework Actions](https://reactrouter.com/start/framework/actions)
- [Framework Data Loading](https://reactrouter.com/start/framework/data-loading)
- [Form component](https://reactrouter.com/api/components/Form)
- [Route Module API](https://reactrouter.com/start/framework/route-module)

## What's next

Chapter 035 combines Framework Mode forms, fetchers, and revalidation into practical interaction patterns.
