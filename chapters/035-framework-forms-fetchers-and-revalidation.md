# Chapter 035: Framework Forms, Fetchers, and Revalidation

## What you will learn

Framework Mode combines HTML forms with route actions. A normal `<Form>` is best when submitting should navigate or change the current URL. A fetcher is useful when the user should submit or load data without leaving the current page.

In this chapter, you will learn to:

- Choose between `<Form>` and `<fetcher.Form>`.
- Show a local pending state while a fetcher works.
- Read a fetcher's returned data and submitted form data.
- Understand why route data revalidates after mutations.
- Keep validation and authorization on the server.

## 1. A form is still a web form

React Router's `<Form>` uses the browser's form model: inputs have names, the form has a method, and the action receives submitted form data. React Router enhances that behavior with route actions, pending navigation state, and automatic data revalidation.

```tsx
import { Form } from "react-router";

export default function ContactPage() {
  return (
    <Form method="post" action="/contact">
      <label>
        Your name
        <input name="name" autoComplete="name" required />
      </label>
      <button type="submit">Send</button>
    </Form>
  );
}
```

Use a meaningful `name` for every field the action needs. Chapter 020 explains `FormData`; Chapter 021 develops validation patterns.

## 2. `<Form>` causes a navigation

A normal React Router `<Form>` submission is navigation-like. It calls the matching action, updates the URL/history behavior as appropriate, and exposes a page-wide pending state through `useNavigation()`.

Use it when the result should lead to another page or when the URL should represent the submitted state. Examples include:

- Signing in and then navigating to the account page.
- Searching and changing the query string in the URL.
- Creating an article and redirecting to its detail page.

The action can return validation data for the same route or return a redirect after success.

## 3. Use a fetcher when the page should stay put

`useFetcher()` gives one interaction its own state and result. A fetcher can call a route loader or action without causing a normal navigation or adding a history entry.

```tsx
import { useFetcher } from "react-router";

export function QuickNoteForm() {
  const fetcher = useFetcher();
  const busy = fetcher.state !== "idle";

  return (
    <fetcher.Form method="post" action="/notes">
      <label>
        Note
        <input name="text" required />
      </label>
      <button disabled={busy} type="submit">
        {busy ? "Saving…" : "Save note"}
      </button>
      {fetcher.data?.error && (
        <p role="alert">{fetcher.data.error}</p>
      )}
      {fetcher.data?.ok && (
        <p role="status">Note saved.</p>
      )}
    </fetcher.Form>
  );
}
```

The fetcher state is commonly `idle`, `submitting`, or `loading`. The exact state transition depends on whether it is submitting a mutation or loading data. For a basic busy indicator, checking `fetcher.state !== "idle"` is easy to understand.

The route action should still validate the input and save it on the trusted server:

```ts
export async function action({ request }: Route.ActionArgs) {
  const formData = await request.formData();
  const value = formData.get("text");

  if (typeof value !== "string" || !value.trim()) {
    return { error: "Write a note before saving." };
  }

  await saveNote({ text: value.trim() });
  return { ok: true };
}
```

The storage function is illustrative. Add authentication and permission checks if notes belong to a user.

## 4. Read the fetcher's data

When the target action returns a value, the fetcher exposes it as `fetcher.data`. This lets a component display a success result or validation message close to the control that submitted it.

```tsx
{fetcher.data?.error && <p role="alert">{fetcher.data.error}</p>}
```

The data belongs to that fetcher instance. It is not automatically the same thing as the route's `loaderData`. Keep the distinction clear:

- `loaderData` is the data returned by a route loader.
- `fetcher.data` is the latest data returned by that fetcher's load or submission.
- `fetcher.state` tells you whether that fetcher is currently working.

## 5. Show the submitted value optimistically

Sometimes the form tells you what the next UI should look like. A fetcher exposes the submitted `FormData` while its request is active. You can use it to show an optimistic value before the server finishes.

```tsx
function RenamePanel({ currentName }: { currentName: string }) {
  const fetcher = useFetcher();
  const submittedName = fetcher.formData?.get("name");
  const shownName =
    typeof submittedName === "string" && submittedName.trim()
      ? submittedName
      : currentName;

  return (
    <section>
      <p>Current name: {shownName}</p>
      <fetcher.Form method="post" action="/profile/name">
        <input name="name" defaultValue={currentName} />
        <button type="submit">Save name</button>
      </fetcher.Form>
    </section>
  );
}
```

This is called optimistic UI: show the likely result while the server request is in flight. If the request fails, show the actual error and return to the saved value. Chapter 024 focuses on optimistic UI patterns.

Use optimism only where the expected result is clear and a failure can be handled honestly. Do not display “saved” before a response if the change could be rejected.

## 6. Revalidation keeps loader data current

After an action succeeds, React Router normally revalidates relevant route data. This means the server remains the source of truth: after adding a note, the route loader runs again and returns the current list.

```text
Initial loader: ["Plan the lesson"]
Fetcher action: add "Read the chapter"
Revalidated loader: ["Plan the lesson", "Read the chapter"]
```

This behavior lets a fetcher update a small part of a page without requiring you to maintain a second hand-written copy of the server list. A fetcher submission does not navigate, but route loader data can still refresh.

For server-rendered Framework Mode apps, revalidation behavior has details around successful and failed responses. The default is a good place to begin. Chapter 047 studies caching and revalidation choices. Avoid disabling revalidation until you know which displayed data the action can change.

## 7. `<Form>` or fetcher? A decision guide

| User action | Starting choice | Why |
| --- | --- | --- |
| Submit a search and let the URL show the query | `<Form method="get">` | The URL and browser history should represent the search. |
| Submit sign-in and go to an account page | `<Form method="post">` | The submission is a navigation flow. |
| Add a row inline and remain on the same list | `<fetcher.Form method="post">` | It avoids a full navigation and has local state. |
| Toggle one item's completion | Fetcher | The interaction can update in place. |
| Load suggestions for a combobox | Fetcher with a GET load | The data request should not change the page URL. |

These are common patterns. Choose based on whether the URL and history should change, where pending feedback belongs, and how the result should appear.

## 8. Fetcher forms and progressive enhancement

React Router's `<Form>` is designed around the HTML form API. A fetcher form enhances a submission so it can happen without a navigation after JavaScript is active. If a particular form must work before JavaScript loads, test its behavior for your rendering and deployment setup and prefer ordinary HTML-compatible methods and semantics.

Native HTML forms understand `GET` and `POST`. React Router can support additional methods in enhanced submissions, but methods beyond the native form set are not progressively enhanced as ordinary HTML in the same way. Use `GET` for safe reads and `POST` for the beginner-friendly mutation examples in this course.

## 9. Common mistakes

| Mistake | Better approach |
| --- | --- |
| Using a fetcher when the user expects the URL to change | Use `<Form>` for navigation-like submissions. |
| Using `<Form>` for every tiny inline toggle | Consider a fetcher so the page can stay in place. |
| Showing no feedback while a request is running | Use `fetcher.state` for local pending feedback. |
| Treating `fetcher.data` as the route's loader result | Keep action/fetcher results distinct from `loaderData`. |
| Assuming a fetcher submission skips loader updates | Actions normally cause relevant route data to revalidate. |
| Reporting success before a server response | Use a pending state or a deliberate optimistic state, then reconcile on success or failure. |
| Relying on disabled buttons for duplicate prevention on the server | Validate and handle duplicate submissions in the action or data layer too. |
| Trusting form fields for authorization | Authenticate and authorize in trusted server code. |

## 10. Practice exercises

### Exercise 1: Choose the component

The user submits a search and should be able to bookmark the resulting URL. Should you start with `<Form>` or `<fetcher.Form>`?

**Answer:** `<Form method="get">`, because the search state should be reflected in the URL and history.

### Exercise 2: Inline save

A user changes a task title in a small row editor and should stay on the task list. Which tool is a natural fit?

**Answer:** A fetcher, commonly `useFetcher()` with `<fetcher.Form method="post">`.

### Exercise 3: Pending state

What simple check tells you that a fetcher is not idle?

**Answer:** `fetcher.state !== "idle"`.

### Exercise 4: Data source

Which value should normally contain a list returned by a route loader after revalidation?

**Answer:** The route component's `loaderData`.

### Exercise 5: Security

Is a fetcher submission automatically authorized because the user cannot see a normal page navigation?

**Answer:** No. The action must still authenticate and authorize the request on the server.

## 11. Challenges with solutions

### Challenge A: Add an inline todo

Create a fetcher form that posts a task title to `/tasks`, disables the submit button while working, and shows action feedback.

**One solution:**

```tsx
import { useFetcher } from "react-router";

export function AddTask() {
  const fetcher = useFetcher();
  const busy = fetcher.state !== "idle";

  return (
    <fetcher.Form method="post" action="/tasks">
      <label>
        Task title <input name="title" required />
      </label>
      <button type="submit" disabled={busy}>
        {busy ? "Adding…" : "Add task"}
      </button>
      {fetcher.data?.error && (
        <p role="alert">{fetcher.data.error}</p>
      )}
      {fetcher.data?.ok && (
        <p role="status">Task added.</p>
      )}
    </fetcher.Form>
  );
}
```

The `/tasks` action must validate the title and perform the mutation. Its loader can provide the updated list after revalidation.

### Challenge B: Show an optimistic checkbox

For a task with `completed`, show the likely new value from `fetcher.formData` while a toggle request is pending.

**One solution:**

```tsx
function TaskStatus({ task }: { task: { id: string; completed: boolean } }) {
  const fetcher = useFetcher();
  const submitted = fetcher.formData?.get("completed");
  const completed =
    submitted === "true" ? true :
    submitted === "false" ? false :
    task.completed;

  return (
    <fetcher.Form method="post" action={`/tasks/${task.id}/status`}>
      <button
        name="completed"
        value={String(!completed)}
        aria-pressed={completed}
      >
        {completed ? "Completed" : "Mark complete"}
      </button>
    </fetcher.Form>
  );
}
```

The server action still validates the value and confirms the current user may update this task. A failed response should produce clear feedback and allow the UI to return to the loader's saved value.

### Challenge C: Explain why a list refreshes

You submit a fetcher form and the displayed list changes even though the URL stayed the same. Why?

**Answer:** The fetcher called an action without navigating, and React Router then revalidated relevant route loaders. The refreshed `loaderData` contains the current list from the server.

## Chapter recap

- Use `<Form>` when submission should behave like navigation or change URL/history.
- Use a fetcher for independent data work that should keep the current page in place.
- Fetchers expose their own state, submitted form data, and returned data.
- Successful actions normally revalidate route loaders so server data remains current.
- Optimistic UI can respond quickly, but it must reconcile errors and still rely on server validation.
- No client UI pattern replaces server-side authentication, authorization, or validation.

## Further reading

- [Framework Pending UI](https://reactrouter.com/start/framework/pending-ui)
- [Using Fetchers](https://reactrouter.com/how-to/fetchers)
- [Form component](https://reactrouter.com/api/components/Form)
- [Revalidation Optimization](https://reactrouter.com/how-to/optimize-revalidation)

## What's next

Chapter 036 explores generated route types, typed parameters, and safer loader and action data in TypeScript.
