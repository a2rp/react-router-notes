# Chapter 022: Pending UI with `useNavigation`

## What you will learn

When a user clicks a link or submits a form, the app may need time to load data or save a change. A pending indicator makes that wait visible and reassures the user that the action is underway.

This chapter explains:

- The `idle`, `loading`, and `submitting` navigation states.
- A global navigation indicator with `useNavigation`.
- Local pending styles with `NavLink`.
- Pending form buttons and duplicate-submit prevention.
- Why pending UI should be useful, brief, and accessible.

## 1. What is pending UI?

Suppose a user clicks a link to a route whose loader takes a moment. React Router waits for the next route data before rendering that page. Without feedback, the click may seem broken. Pending UI can show a progress bar, spinner, disabled button, or “Saving…” label while that work is in progress.

Pending UI is an interface state, not a separate data-fetching mechanism. React Router already knows whether a navigation or submission is in progress.

## 2. Read state with `useNavigation`

The `useNavigation` hook returns the current router navigation. Its `state` is commonly:

- `"idle"` — no navigation is in progress.
- `"loading"` — the next route's loader data is being loaded.
- `"submitting"` — a form is being submitted to an action.

```jsx
import { useNavigation } from "react-router";

function GlobalPendingIndicator() {
  const navigation = useNavigation();
  const isBusy = navigation.state !== "idle";

  if (!isBusy) return null;

  return <p role="status">Loading next page…</p>;
}
```

Render this inside the Data Router or Framework app tree, often in the root layout. It observes navigation and regular route-form submissions. It does not represent every independent fetcher; fetchers have their own local state, covered in Chapter 023.

## 3. Add a global progress bar

A global indicator can be styled without changing the route content:

```jsx
function RootLayout() {
  const navigation = useNavigation();

  return (
    <>
      {navigation.state !== "idle" && (
        <div className="top-progress" role="progressbar" aria-label="Loading page" />
      )}
      <SiteHeader />
      <Outlet />
    </>
  );
}
```

Example CSS:

```css
.top-progress {
  position: fixed;
  inset: 0 0 auto;
  height: 3px;
  background: #2563eb;
  z-index: 1000;
  animation: progress-pulse 1s ease-in-out infinite alternate;
}

@keyframes progress-pulse {
  from { opacity: 0.45; }
  to { opacity: 1; }
}

@media (prefers-reduced-motion: reduce) {
  .top-progress { animation: none; }
}
```

A progress bar without a known percentage should not pretend it knows the exact completion amount. A status message or indeterminate progress bar is more honest than a fabricated numeric value.

## 4. Local pending state with `NavLink`

`NavLink` can style the link associated with a pending navigation:

```jsx
import { NavLink } from "react-router";

function MainNavigation() {
  return (
    <nav aria-label="Main navigation">
      <NavLink to="/dashboard">
        {({ isPending, isActive }) => (
          <span className={isActive ? "active" : ""}>
            Dashboard {isPending ? "(loading…)" : ""}
          </span>
        )}
      </NavLink>
      <NavLink to="/reports" className={({ isPending }) => isPending ? "pending" : ""}>
        Reports
      </NavLink>
    </nav>
  );
}
```

The pending state is available while navigating to that link's destination. An active link means the current location matches it; a pending link means that destination is in flight. They describe different things.

## 5. Pending state for a normal form

For a `<Form>` submission that navigates, use `useNavigation` and inspect the submission metadata:

```jsx
import { Form, useNavigation } from "react-router";

function CreateProjectForm() {
  const navigation = useNavigation();
  const isSubmitting =
    navigation.state === "submitting" &&
    navigation.formAction === "/projects/new";

  return (
    <Form method="post" action="/projects/new">
      <label>
        Project name
        <input name="name" required />
      </label>
      <button type="submit" disabled={isSubmitting}>
        {isSubmitting ? "Creating…" : "Create project"}
      </button>
      {isSubmitting && <p role="status">Your project is being saved.</p>}
    </Form>
  );
}
```

Checking `formAction` prevents an unrelated navigation from changing this form's button label. For a simple page with only one form, checking `navigation.state === "submitting"` may be enough.

Disabling the submit button during a mutation reduces accidental duplicate clicks. Server-side duplicate protection may still be needed for important operations.

## 6. Different pending phases

A navigation submission may first be `submitting` while the action runs, then `loading` while loader data revalidates. You can present different labels:

```jsx
const saving = navigation.state === "submitting";
const refreshing = navigation.state === "loading";

return (
  <>
    {saving && <p role="status">Saving changes…</p>}
    {refreshing && <p role="status">Refreshing page data…</p>}
    <Outlet />
  </>
);
```

Use a small number of clear states. Too many changing messages can distract users, especially when requests complete quickly.

## 7. Form submission data and optimistic preview

During a navigation submission, `navigation.formData` may contain the submitted values. This can help preview the value the user is saving, but optimistic UI patterns are covered later. Do not assume the server accepted the data until the action completes.

```jsx
const submittedTitle = navigation.formData?.get("title");
```

This is useful for feedback, but the route's persisted loader data remains the source of truth after completion.

## 8. Avoid layout shift and inaccessible feedback

- Reserve space for indicators when sudden movement would be distracting.
- Use text such as “Saving…” when a spinner alone is unclear.
- Add `role="status"` for nonurgent progress announcements.
- Keep focus in a predictable place; do not move it to a spinner.
- Disable controls only when repeated actions would be harmful or confusing.
- Respect reduced-motion preferences.
- Make sure a failed submission can still be corrected and submitted again.

## 9. Common mistakes

| Mistake | Better approach |
| --- | --- |
| Showing a global spinner even when navigation is idle | Check `navigation.state !== "idle"`. |
| Treating `loading` and `submitting` as the same phase | Use the state and submission metadata to explain the work accurately. |
| Using `useNavigation` for every fetcher | Read a fetcher's own state for independent non-navigation work. |
| Showing “Saved” before the action succeeds | Say “Saving…” while pending; show success only after success. |
| Disabling the submit button forever after an error | Re-enable it once the navigation returns to idle. |
| Using motion-only feedback | Include visible text or accessible status semantics. |
| Assuming client button disabling prevents duplicate writes | Validate and make critical operations safe on the server too. |

## 10. Practice exercises

### Exercise 1: Identify the phase

The router is waiting for a destination route's loader after a link click. Which state is typically active?

**Answer:** `"loading"`.

### Exercise 2: Identify a form submission

Which state is typically active while a route action is handling a POST form submission?

**Answer:** `"submitting"`.

### Exercise 3: Scope a button label

Why might `navigation.formAction` be checked in a page with several forms?

**Answer:** It lets a form respond only to its own submission instead of changing its button because some other form or route is navigating.

### Exercise 4: Choose the state hook

You submit a `fetcher.Form` that does not navigate. Should its local button read `useNavigation()` or the fetcher's state?

**Answer:** Use that fetcher's own `state`; `useNavigation` describes global navigation state.

### Exercise 5: Announce progress

Name one way to expose a nonurgent “Saving…” message to assistive technology.

**Answer:** Render it with `role="status"`.

## 11. Coding challenge: pending project form

Build a project creation form that disables its button only while its own action is submitting, displays a status message, and shows “Loading project…” during the subsequent data-loading phase.

### One possible solution

```jsx
import { Form, Outlet, useNavigation } from "react-router";

function ProjectLayout() {
  const navigation = useNavigation();
  const isSavingProject =
    navigation.state === "submitting" &&
    navigation.formAction === "/projects/new";
  const isLoading = navigation.state === "loading";

  return (
    <main>
      {isLoading && <p role="status">Loading project data…</p>}
      <Form method="post" action="/projects/new">
        <label>
          Project name
          <input name="name" required />
        </label>
        <button type="submit" disabled={isSavingProject}>
          {isSavingProject ? "Saving…" : "Create project"}
        </button>
        {isSavingProject && <p role="status">Creating your project.</p>}
      </Form>
      <Outlet />
    </main>
  );
}
```

Attach a matching action and loader to your route tree. Test a slow network, a successful submission, and a validation failure. The form should return to an enabled state after the request finishes.

## Chapter checklist

- [ ] I can read navigation state with `useNavigation`.
- [ ] I understand `idle`, `loading`, and `submitting`.
- [ ] I can show pending UI globally or beside a specific form.
- [ ] I use fetcher state for work that does not navigate.
- [ ] Pending messages are accessible and do not claim success too early.

## Further reading

- [React Router: Pending UI](https://reactrouter.com/start/framework/pending-ui)
- [React Router: `useNavigation`](https://reactrouter.com/api/hooks/useNavigation)
- [React Router: Form](https://reactrouter.com/api/components/Form)
