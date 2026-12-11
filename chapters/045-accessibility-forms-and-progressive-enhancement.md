# Chapter 045: Accessible Forms and Progressive Enhancement

## What you will learn

Accessible forms and resilient navigation begin with HTML semantics. React Router enhances those browser features with route actions, pending UI, and client-side navigation. This chapter shows how to label controls, connect errors, communicate status, manage route changes, and keep core interactions useful while JavaScript is loading.

You will learn to:

- Label inputs so screen readers and users can identify them.
- Connect validation messages to the right fields.
- Use status and alert roles appropriately.
- Make pending states clear without removing useful feedback.
- Understand progressive enhancement with links and forms.
- Consider focus and announcements after client-side navigation.

## 1. Start with semantic HTML

Use the element that matches the job. Links navigate; buttons perform actions; labels identify form controls. A placeholder is not a replacement for a label because it disappears when someone types and may have low contrast.

```tsx
<label htmlFor="email">Email address</label>
<input id="email" name="email" type="email" autoComplete="email" />
```

The label's `htmlFor` value matches the input's `id`. Clicking the label focuses the input, and assistive technology announces the label with the control.

For related choices, group them:

```tsx
<fieldset>
  <legend>Preferred contact method</legend>
  <label><input type="radio" name="contact" value="email" /> Email</label>
  <label><input type="radio" name="contact" value="phone" /> Phone</label>
</fieldset>
```

## 2. Connect validation messages to inputs

When the server rejects a value, tell the user what happened and associate the message with its control. Use `aria-invalid` for a field with an error and `aria-describedby` to reference the error text:

```tsx
type ActionData = { errors?: { email?: string } };

export default function Signup({ actionData }: Route.ComponentProps) {
  const emailError = actionData?.errors?.email;

  return (
    <Form method="post">
      <label htmlFor="email">Email address</label>
      <input
        id="email"
        name="email"
        type="email"
        aria-invalid={Boolean(emailError)}
        aria-describedby={emailError ? "email-error" : undefined}
      />
      {emailError && (
        <p id="email-error">{emailError}</p>
      )}
      <button type="submit">Create account</button>
    </Form>
  );
}
```

The action still needs server-side validation; these attributes only improve the experience of reading and correcting the result. When there are several errors, provide a short summary near the top and links that move focus to the invalid controls.

## 3. Announce important feedback

Use a live-region role when a message appears without a full page navigation and users need to be informed:

```tsx
{fetcher.state !== "idle" && (
  <p role="status">Saving your changes…</p>
)}

{fetcher.data?.error && (
  <p role="alert">{fetcher.data.error}</p>
)}
```

`role="status"` is generally polite and suitable for progress or success messages. `role="alert"` is assertive; use it for an important error, not for every small change. Avoid adding a live region to a message that already causes a full page update and would be announced redundantly.

## 4. Make pending states understandable

Users need to know that a request started and whether they can submit again. A fetcher can provide local pending state:

```tsx
const fetcher = useFetcher();
const busy = fetcher.state !== "idle";

return (
  <fetcher.Form method="post" action="/settings/name">
    <label htmlFor="display-name">Display name</label>
    <input id="display-name" name="displayName" />
    <button type="submit" disabled={busy}>
      {busy ? "Saving…" : "Save name"}
    </button>
    <p role="status" aria-live="polite">
      {busy ? "Saving your display name." : ""}
    </p>
  </fetcher.Form>
);
```

Do not make the only feedback a color change or spinner. Include text when useful. Disable a submit button only when preventing duplicate submissions is helpful; make sure users can still read existing values and error messages. The server must also handle duplicate or repeated requests safely.

## 5. Progressive enhancement with links and forms

Progressive enhancement means the basic content and task work with normal web features, then JavaScript improves the experience. A React Router `<Link>` renders a regular anchor with an `href`, and a server-rendered `<Form>` can submit through the browser before client JavaScript finishes loading.

```tsx
import { Form, Link } from "react-router";

export default function SearchPage() {
  return (
    <main>
      <h1>Search articles</h1>
      <Form method="get" action="/search">
        <label htmlFor="query">Search terms</label>
        <input id="query" name="q" type="search" />
        <button type="submit">Search</button>
      </Form>
      <Link to="/help">Search help</Link>
    </main>
  );
}
```

The URL can represent the search term, making the result bookmarkable and shareable. After JavaScript loads, React Router can intercept the navigation and show a custom pending state without changing the basic form design.

Native HTML forms support `GET` and `POST`. React Router can enhance additional methods, but a form using methods unsupported by native HTML is not progressively enhanced in the same way. Use HTML-compatible methods when no-JavaScript behavior matters.

## 6. Focus after client-side navigation

In a traditional document navigation, the browser loads a new page. In client-side navigation, React Router updates the route without a full document load. Your app should consider where keyboard focus goes and how screen-reader users learn that the page changed.

Good practices include:

- Keep a meaningful `<h1>` on each page and make it easy to find.
- Provide a consistent route-change announcement or focus management strategy when needed.
- Ensure focus is not lost inside removed content after navigation.
- Preserve browser back and forward behavior through real links and URLs.
- Announce long-running transitions and errors in a non-disruptive way.

React Router handles route matching and navigation; it does not automatically decide the complete focus and announcement policy for your particular interface. Test with keyboard navigation and assistive technology. Chapter 012 covered error boundaries; include focus and announcement behavior when reviewing them.

## 7. Keyboard and visual basics

- Every interactive element must be reachable and usable by keyboard.
- Use a real `<button>` or `<a>` rather than a clickable `<div>`.
- Preserve a visible focus indicator; do not remove outlines without a clear replacement.
- Maintain sufficient text and control contrast.
- Do not communicate success, error, or selection by color alone.
- Give icon-only buttons an accessible name, such as `aria-label="Close dialog"`.
- Keep a logical DOM order that matches the visual and task order.

These are starting checks, not a complete accessibility audit. Automated tools can catch some issues, but manual keyboard and screen-reader testing still matters.

## 8. An accessible form with server validation

An action can return field errors, and the component can render them next to controls:

```tsx
import { Form } from "react-router";
import type { Route } from "./+types/profile";

export async function action({ request }: Route.ActionArgs) {
  const formData = await request.formData();
  const displayName = formData.get("displayName");

  if (typeof displayName !== "string" || displayName.trim().length < 2) {
    return { errors: { displayName: "Enter at least two characters." } };
  }

  await saveDisplayName(displayName.trim());
  return { ok: true };
}

export default function Profile({ actionData }: Route.ComponentProps) {
  const nameError = actionData?.errors?.displayName;

  return (
    <main>
      <h1>Profile</h1>
      <Form method="post">
        <label htmlFor="display-name">Display name</label>
        <input
          id="display-name"
          name="displayName"
          aria-invalid={Boolean(nameError)}
          aria-describedby={nameError ? "display-name-error" : undefined}
        />
        {nameError && (
          <p id="display-name-error" role="alert">{nameError}</p>
        )}
        {actionData?.ok && <p role="status">Profile saved.</p>}
        <button type="submit">Save profile</button>
      </Form>
    </main>
  );
}
```

This example is simplified. Add authentication, authorization, and any additional length or format rules required by the application.

## 9. Common mistakes

| Mistake | Better approach |
| --- | --- |
| Using placeholder text as the only label | Add a visible `<label>` associated with the input. |
| Showing an error only by turning a border red | Add explanatory text and associate it with the field. |
| Using `role="alert"` for every status update | Reserve assertive announcements for important errors; use a polite status for progress. |
| Building clickable `<div>` elements | Use native links and buttons with keyboard support. |
| Communicating pending state only with a spinner | Include clear text or an accessible status message. |
| Assuming client-side navigation manages focus for your UI | Decide and test focus and announcement behavior after route changes. |
| Depending on JavaScript for the only way to submit a server form | Use semantic forms and server actions where the rendering strategy supports progressive enhancement. |
| Trusting native validation as the server's validation | Validate on the server too. |

## 10. Practice exercises

### Exercise 1: Associate a label

What connects `<label htmlFor="city">` to `<input id="city">`?

**Answer:** The matching `htmlFor` and `id` values.

### Exercise 2: Announce a save

Which role is a reasonable default for a non-urgent “Saving…” message?

**Answer:** `role="status"`, which is a polite live region.

### Exercise 3: Error relationship

How can an input identify the element that explains its validation error?

**Answer:** Set `aria-describedby` to the error element's `id`, and set `aria-invalid` when the field is invalid.

### Exercise 4: Native semantics

Which element should navigate to `/help`: a `<Link>`/anchor or a clickable `<div>`?

**Answer:** A `<Link>` that renders an anchor, because it supplies native link behavior and keyboard support.

### Exercise 5: Progressive form methods

Which methods do native HTML forms support without JavaScript enhancement?

**Answer:** `GET` and `POST`.

## 11. Challenges with solutions

### Challenge A: Improve an unlabeled field

Change this input so it has an accessible name:

```tsx
<input name="phone" placeholder="Phone" />
```

**One solution:**

```tsx
<label htmlFor="phone">Phone number</label>
<input id="phone" name="phone" type="tel" autoComplete="tel" />
```

The placeholder may be retained as an example, but it should not replace the label.

### Challenge B: Connect an error message

An email field has an error string `emailError`. Add ARIA attributes and render the message.

**One solution:**

```tsx
<label htmlFor="email">Email</label>
<input
  id="email"
  name="email"
  type="email"
  aria-invalid={Boolean(emailError)}
  aria-describedby={emailError ? "email-error" : undefined}
/>
{emailError && <p id="email-error">{emailError}</p>}
```

### Challenge C: Plan route-change feedback

After a client-side navigation, a screen-reader user is unsure which page opened. Name two improvements you can make.

**Example answer:** Give each page a clear `<h1>` and implement a tested focus or live-region announcement strategy that announces the new page title after navigation. Preserve logical keyboard focus and test with assistive technology.

## Chapter recap

- Use visible labels, semantic controls, and native links and buttons.
- Associate server validation errors with the relevant controls.
- Use status and alert live regions appropriately, not indiscriminately.
- Give clear pending feedback and preserve keyboard interaction.
- Progressive enhancement starts with HTML links and forms, then adds client-side behavior.
- Client-side routing requires thought about focus and route-change announcements.

## Further reading

- [React Router Accessibility](https://reactrouter.com/how-to/accessibility)
- [Progressive Enhancement](https://reactrouter.com/explanation/progressive-enhancement)
- [Form component](https://reactrouter.com/api/components/Form)
- [WAI Forms Tutorial](https://www.w3.org/WAI/tutorials/forms/)

## What's next

Chapter 046 compares deployment options for static output and full-stack hosting.
