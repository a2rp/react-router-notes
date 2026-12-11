# Chapter 024: Optimistic UI and Fetcher States

## What you will learn

An optimistic UI shows the likely result of a user action before the server confirms it. For example, a favorite star can fill immediately when clicked, while the save request is still pending. If the action fails, the UI returns to the confirmed server data.

This chapter explains:

- When an optimistic update is appropriate.
- How `fetcher.formData` describes the pending change.
- How to derive temporary UI from submitted values.
- How to show pending and error states.
- When to prefer ordinary pending feedback instead of optimism.

## 1. The optimistic UI pattern

The pattern has three stages:

```text
Confirmed server value → user submits → show expected value immediately
                                      ↓
                           action succeeds: loader data confirms it
                           action fails: show error and revert to confirmed value
```

Optimism makes a predictable action feel faster. It should not promise a result that may be rejected or difficult to reverse.

## 2. Read the pending form value

`fetcher.formData` contains the submitted fields while the fetcher is working. Compare it with the confirmed loader data to derive the temporary display value:

```jsx
import { useFetcher } from "react-router";

function FavoriteButton({ item }) {
  const fetcher = useFetcher();

  const favorite = fetcher.formData
    ? fetcher.formData.get("favorite") === "true"
    : item.favorite;

  return (
    <fetcher.Form method="post" action={`/items/${item.id}/favorite`}>
      <button
        type="submit"
        name="favorite"
        value={favorite ? "false" : "true"}
        aria-pressed={favorite}
        aria-label={favorite ? "Remove from favorites" : "Add to favorites"}
      >
        {favorite ? "★" : "☆"}
      </button>
    </fetcher.Form>
  );
}
```

The visible value changes as soon as the form submits. When the action completes, `fetcher.formData` is no longer the active submission, so the component falls back to the loader's confirmed `item.favorite` value. If the action succeeded, revalidation provides the updated item. If it failed, the old value appears again.

## 3. Add a clear pending indicator

Optimistic UI should still tell users that the request is in progress:

```jsx
const isSaving = fetcher.state !== "idle";

return (
  <div aria-busy={isSaving}>
    <fetcher.Form method="post" action={`/items/${item.id}/favorite`}>
      <button type="submit" aria-pressed={favorite}>
        {favorite ? "★ Favorited" : "☆ Favorite"}
      </button>
    </fetcher.Form>
    {isSaving && <span role="status">Saving favorite…</span>}
    {fetcher.data?.error && <p role="alert">{fetcher.data.error}</p>}
  </div>
);
```

For a toggle, allowing another click while the first is pending requires care. You can disable the button until the action finishes, or design the action to safely handle rapid repeated intents. Decide based on the interaction instead of blindly disabling or enabling every control.

## 4. Optimistically rename a task

The submitted title can be displayed while saving:

```jsx
function TaskTitle({ task }) {
  const fetcher = useFetcher();
  const pendingTitle = fetcher.formData?.get("title");
  const title = typeof pendingTitle === "string" ? pendingTitle : task.title;

  return (
    <section aria-busy={fetcher.state !== "idle"}>
      <h2>{title}</h2>
      {fetcher.state !== "idle" && <p role="status">Saving title…</p>}
      {fetcher.data?.error && <p role="alert">{fetcher.data.error}</p>}
      <fetcher.Form method="post" action={`/tasks/${task.id}/rename`}>
        <label>
          New title
          <input name="title" defaultValue={task.title} />
        </label>
        <button type="submit">Save</button>
      </fetcher.Form>
    </section>
  );
}
```

The title input's `defaultValue` does not track every server update after the initial mount. For a richer inline editor, use controlled state or remount/reset it when the confirmed title changes. Keep draft input state separate from the optimistic display when needed.

## 5. Optimism needs a known future state

Good candidates:

- Toggle a favorite flag.
- Mark a task complete/incomplete.
- Add a small item to a list when the returned item shape is predictable.
- Display a new title while a rename request is pending.

Poor candidates:

- Payment or irreversible financial actions.
- Operations where the server may transform the result in complex ways.
- Actions where the user has no permission and rejection is likely.
- Expensive tasks where showing success early would mislead the user.

For uncertain actions, a clear “Saving…” indicator and success/error result may be more honest than predicting the final state.

## 6. Multiple pending fetchers

Each fetcher tracks one interaction. If a page has many rows that can update independently, each row can have its own `useFetcher()` call. The UI can then show a spinner only for the row being changed.

If a component elsewhere needs to observe all active fetchers, React Router provides `useFetchers()`. This can support a global optimistic summary, but match each fetcher to a specific form/action before applying its submitted data. Do not assume array position identifies a particular row.

## 7. Handle failure and rollback

The optimistic display is temporary; the loader data remains the confirmed source of truth. If the action returns an error, display it and allow correction. Once the pending submission ends, the displayed value falls back to the unchanged loader data.

```jsx
{fetcher.data?.error && (
  <p role="alert">Could not save: {fetcher.data.error}</p>
)}
```

Do not store the optimistic value permanently in local React state without also reconciling it with the server result. A separate stale state copy can drift from loader data and create harder synchronization problems.

## 8. Common mistakes

| Mistake | Better approach |
| --- | --- |
| Showing a predicted value after the request ends | Fall back to confirmed loader data when `formData` is no longer pending. |
| Treating optimism as proof the server accepted a mutation | Keep a pending indicator and handle failure. |
| Optimistically showing an irreversible action as complete | Use ordinary pending feedback for high-risk or uncertain operations. |
| Ignoring action validation errors | Display `fetcher.data` feedback and revert to confirmed state. |
| Duplicating loader data into local state unnecessarily | Derive the temporary value from `fetcher.formData` and confirmed data. |
| Letting rapid toggles send contradictory updates unintentionally | Disable while pending or design server semantics for repeated intents. |
| Updating every row from a global fetcher list by array index | Match fetcher keys/actions to record IDs. |

## 9. Practice exercises

### Exercise 1: Choose the data source

While a favorite action is pending, where can the UI read the proposed value?

**Answer:** From `fetcher.formData`. The confirmed value comes from loader data.

### Exercise 2: Explain rollback

The server rejects a task completion. Why should the checkbox return to its old value?

**Answer:** The optimistic value was only a temporary prediction. After the fetcher stops submitting, the UI should use confirmed loader data, which still says the task is incomplete.

### Exercise 3: Should this be optimistic?

Should a “charge credit card” button immediately show “Payment complete” before the server responds?

**Answer:** No. This is high-impact and may fail or require extra verification. Show a pending state and only show completion after confirmation.

### Exercise 4: Is fetcher data confirmed state?

What is the difference between `fetcher.formData` and `fetcher.data`?

**Answer:** `formData` describes a currently submitted request; `data` is the latest result returned from a loader or action.

### Exercise 5: Scope the pending indicator

Why is a row-level fetcher useful in a list with many independent favorite buttons?

**Answer:** Each row can track its own request and show pending feedback only for the item being updated.

## 10. Coding challenge: optimistic task completion

Build a task row that immediately changes from “Open” to “Complete” when submitted, sends the new status to an action, shows a saving status, and reverts if the action returns an error.

### One possible solution

```jsx
import { useFetcher } from "react-router";

function TaskStatus({ task }) {
  const fetcher = useFetcher();
  const formStatus = fetcher.formData?.get("status");
  const status = typeof formStatus === "string" ? formStatus : task.status;
  const isComplete = status === "complete";
  const busy = fetcher.state !== "idle";

  return (
    <section aria-busy={busy}>
      <h2>{task.title}</h2>
      <p>Status: {isComplete ? "Complete" : "Open"}</p>
      <fetcher.Form method="post" action={`/tasks/${task.id}/status`}>
        <button
          type="submit"
          name="status"
          value={isComplete ? "open" : "complete"}
          disabled={busy}
        >
          {busy ? "Saving…" : isComplete ? "Reopen task" : "Mark complete"}
        </button>
      </fetcher.Form>
      {busy && <p role="status">Updating task status…</p>}
      {fetcher.data?.error && <p role="alert">{fetcher.data.error}</p>}
    </section>
  );
}
```

The matching action should accept only `open` or `complete`, authorize the user, and update the database. To test rollback, temporarily make the action return an error without changing the task. The row should return to the confirmed value.

## Chapter checklist

- [ ] I know optimism is a temporary prediction while a request is pending.
- [ ] I derive that prediction from `fetcher.formData`.
- [ ] I use loader data as the confirmed value.
- [ ] I show pending/error feedback and allow rollback.
- [ ] I avoid optimism for high-impact or unpredictable actions.

## Further reading

- [React Router: Pending UI and optimistic UI](https://reactrouter.com/start/framework/pending-ui)
- [React Router: Using Fetchers](https://reactrouter.com/how-to/fetchers)
- [React Router: `useFetchers`](https://reactrouter.com/api/hooks/useFetchers)
