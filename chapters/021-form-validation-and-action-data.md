# Chapter 021: Form Validation and Action Data

## What you will learn

Forms should help people correct mistakes before data is saved. HTML can catch common problems, but trusted validation belongs in the route action or server because browser checks can be bypassed.

This chapter covers:

- HTML constraints such as `required`, `type="email"`, and `minLength`.
- Server/action validation of `FormData`.
- Returning field errors with a 400 response.
- Reading action data and connecting messages to inputs accessibly.
- Keeping failed validation separate from unexpected route errors.

## 1. Two layers of validation

Use client-side or HTML validation to give quick feedback, then repeat important validation in trusted code:

```jsx
<label>
  Email address
  <input type="email" name="email" required />
</label>
```

The browser can prevent many accidental mistakes, such as a missing required value. But a user can disable JavaScript, craft a custom request, or call the endpoint directly. The action/server must still validate email, password rules, lengths, allowed values, and authorization.

Client validation improves convenience. Server validation protects data integrity and security.

## 2. Return field errors from the action

Use `request.formData()` to read the submitted values, validate them, and return a structured error object. Current React Router validation guidance uses the `data` utility with a 400 status for invalid input:

```js
import { data, redirect } from "react-router";

export async function action({ request }) {
  const formData = await request.formData();
  const emailValue = formData.get("email");
  const passwordValue = formData.get("password");

  const email = typeof emailValue === "string" ? emailValue.trim() : "";
  const password = typeof passwordValue === "string" ? passwordValue : "";
  const errors = {};

  if (!email.includes("@")) {
    errors.email = "Enter a valid email address.";
  }
  if (password.length < 12) {
    errors.password = "Use at least 12 characters for your password.";
  }

  if (Object.keys(errors).length > 0) {
    return data({ errors }, { status: 400 });
  }

  await createAccount({ email, password });
  return redirect("/welcome");
}
```

The example's rules are intentionally simple. Real account creation also needs secure password handling, uniqueness checks, rate limits, and other protections on the server.

Returning status 400 communicates that the request was invalid. React Router's current guidance notes that only 2xx action responses trigger normal page-data revalidation, so a 400 validation response does not trigger the usual successful-mutation refresh.

## 3. Display action errors beside fields

For a navigation `<Form>`, use `useActionData()` to read the latest action result:

```jsx
import { Form, useActionData } from "react-router";

function SignupPage() {
  const actionData = useActionData();
  const errors = actionData?.errors;

  return (
    <main>
      <h1>Create an account</h1>
      <Form method="post">
        <div>
          <label htmlFor="email">Email</label>
          <input
            id="email"
            name="email"
            type="email"
            required
            aria-invalid={Boolean(errors?.email)}
            aria-describedby={errors?.email ? "email-error" : undefined}
          />
          {errors?.email && (
            <p id="email-error" role="alert">{errors.email}</p>
          )}
        </div>

        <div>
          <label htmlFor="password">Password</label>
          <input
            id="password"
            name="password"
            type="password"
            required
            minLength={12}
            aria-invalid={Boolean(errors?.password)}
            aria-describedby={errors?.password ? "password-error" : undefined}
          />
          {errors?.password && (
            <p id="password-error" role="alert">{errors.password}</p>
          )}
        </div>

        <button type="submit">Sign up</button>
      </Form>
    </main>
  );
}
```

The `label` names the field, `aria-invalid` communicates the invalid state, and `aria-describedby` connects the input to its message. Keep messages specific and actionable: “Enter a valid email address” is more useful than “Invalid.”

If you use `useFetcher`, its result is available as `fetcher.data` instead of `useActionData()`. The next chapters explain fetcher state and non-navigating forms.

## 4. Validate types and lengths carefully

`FormData.get()` returns a string, a `File`, or `null`. A safe text helper can make repeated checks clearer:

```js
function readText(formData, name) {
  const value = formData.get(name);
  return typeof value === "string" ? value.trim() : "";
}

const title = readText(formData, "title");
const category = readText(formData, "category");
```

For a select field, check the value against an allowlist:

```js
const allowedCategories = new Set(["books", "tools", "home"]);
if (!allowedCategories.has(category)) {
  errors.category = "Choose one of the listed categories.";
}
```

Do not treat a value as safe merely because it came from a `<select>`. Requests can be sent without using your UI.

## 5. Preserve entered values after validation

Users should not have to re-enter every field after a validation mistake. In an appropriate form flow, you can return safe non-sensitive values along with errors:

```js
return data(
  { errors, values: { email, displayName } },
  { status: 400 },
);
```

Then use those values as defaults:

```jsx
const values = actionData?.values;
<input name="email" type="email" defaultValue={values?.email ?? ""} />
```

Do not echo passwords, access tokens, or other sensitive values back into HTML. For controlled fields, use React state carefully; `defaultValue` is often enough for server-returned form values after a submission.

## 6. Validation errors are not unexpected exceptions

Expected input mistakes should usually be returned as action data so the form can show messages beside fields. Error boundaries are for route failures such as a loader crash or unexpected server error. A user misspelling their email should not replace the entire page with a generic error boundary.

Use a 4xx status for invalid input when the route/API contract calls for it. Reserve 5xx statuses or thrown errors for unexpected failures. The exact response format can vary by application; keep the distinction clear and consistent.

## 7. A reusable validation pattern

For more fields, separate validation from persistence:

```js
function validateProfile(formData) {
  const displayName = readText(formData, "displayName");
  const bio = readText(formData, "bio");
  const errors = {};

  if (displayName.length < 2) {
    errors.displayName = "Use at least 2 characters.";
  }
  if (bio.length > 240) {
    errors.bio = "Keep the bio under 240 characters.";
  }

  return {
    values: { displayName, bio },
    errors,
  };
}

export async function action({ request }) {
  const formData = await request.formData();
  const result = validateProfile(formData);

  if (Object.keys(result.errors).length > 0) {
    return data(result, { status: 400 });
  }

  await saveProfile(result.values);
  return redirect("/profile");
}
```

Separating validation makes rules easier to test without rendering a component. Still validate again at the actual trust boundary; do not assume all callers use the same UI.

## 8. Common mistakes

| Mistake | Better approach |
| --- | --- |
| Relying only on `required` or `minLength` | Repeat important validation in the action/server. |
| Calling `.trim()` on an unchecked `FormData` value | Check for a string first. |
| Showing one generic error for every field | Return field-specific messages when possible. |
| Rendering validation errors in an error boundary | Return action data for expected input errors. |
| Echoing a password back after validation | Never return sensitive fields as form defaults. |
| Failing to connect an error message to its field | Use `aria-describedby`, `aria-invalid`, and a clear label. |
| Accepting any posted select value | Validate against an allowlist in trusted code. |
| Returning success status for invalid input without reason | Follow a consistent response contract; 400 is the documented pattern for validation errors. |

## 9. Practice exercises

### Exercise 1: Client or server?

Where must the app validate a value to protect the database, even if the input uses `required`?

**Answer:** In the action or trusted server layer. Browser validation can be bypassed.

### Exercise 2: Map an error to an input

What two ARIA attributes can tell assistive technology that a field is invalid and associate its error message?

**Answer:** `aria-invalid` and `aria-describedby`.

### Exercise 3: Read an untrusted value

Why is `String(formData.get("age"))` not always ideal validation?

**Answer:** It converts `null` to the string `"null"` and does not prove that the input is a valid number. Check the original type, parse it, and validate the allowed range.

### Exercise 4: Choose the error mechanism

An email field is missing. Should the action throw an unexpected error or return an email validation message?

**Answer:** Return a field validation error as action data; this is an expected user-correctable case.

### Exercise 5: Protect sensitive form data

Should an action return a user's password in `values` so the input remains filled after an error?

**Answer:** No. Never echo passwords or secrets. Preserve only safe values such as display name or email when appropriate.

## 10. Coding challenge: validate a profile form

Build a profile form with `displayName` and `bio`. Require a name of at least two characters and a bio no longer than 240. Return a 400 status with field-specific errors and safe values, show the errors next to the fields, and connect them accessibly.

### One possible solution

```js
import { data, redirect } from "react-router";

export async function action({ request }) {
  const formData = await request.formData();
  const displayName = readText(formData, "displayName");
  const bio = readText(formData, "bio");
  const errors = {};

  if (displayName.length < 2) errors.displayName = "Use at least 2 characters.";
  if (bio.length > 240) errors.bio = "Use 240 characters or fewer.";

  if (Object.keys(errors).length) {
    return data({ errors, values: { displayName, bio } }, { status: 400 });
  }

  await saveProfile({ displayName, bio });
  return redirect("/profile");
}
```

```jsx
function ProfileForm() {
  const result = useActionData();
  const errors = result?.errors;
  const values = result?.values;

  return (
    <Form method="post">
      <label htmlFor="displayName">Display name</label>
      <input
        id="displayName"
        name="displayName"
        defaultValue={values?.displayName ?? ""}
        aria-invalid={Boolean(errors?.displayName)}
        aria-describedby={errors?.displayName ? "displayName-error" : undefined}
      />
      {errors?.displayName && <p id="displayName-error" role="alert">{errors.displayName}</p>}

      <label htmlFor="bio">Bio</label>
      <textarea
        id="bio"
        name="bio"
        defaultValue={values?.bio ?? ""}
        maxLength={240}
        aria-invalid={Boolean(errors?.bio)}
        aria-describedby={errors?.bio ? "bio-error" : undefined}
      />
      {errors?.bio && <p id="bio-error" role="alert">{errors.bio}</p>}
      <button type="submit">Save profile</button>
    </Form>
  );
}
```

The `readText` and `saveProfile` functions are application-specific. Test blank name, valid input, an overlong bio sent directly to the action, and a successful save. The server-side limit remains necessary even though the textarea has `maxLength`.

## Chapter checklist

- [ ] I distinguish browser convenience validation from trusted validation.
- [ ] I return field-specific errors as action data for expected mistakes.
- [ ] I can safely read and validate `FormData` entries.
- [ ] I connect error messages to form fields accessibly.
- [ ] I do not echo sensitive values such as passwords.

## Further reading

- [React Router: Form Validation](https://reactrouter.com/how-to/form-validation)
- [React Router: `useActionData`](https://reactrouter.com/api/hooks/useActionData)
- [MDN: Form validation](https://developer.mozilla.org/docs/Learn/Forms/Form_validation)
