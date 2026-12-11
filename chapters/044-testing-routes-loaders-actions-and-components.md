# Chapter 044: Testing Routes, Loaders, Actions, and Components

## What you will learn

Testing helps catch mistakes before a user finds them. A React Router app has several useful test targets: pure business logic, reusable components, route behavior, and complete browser journeys.

In this chapter, you will learn to:

- Choose unit, component, integration, or end-to-end tests.
- Test a reusable component that uses router context.
- Test validation and business logic without a real database.
- Understand the limits of `createRoutesStub` with Framework Mode route types.
- Test important navigation and form flows in a browser.
- Focus tests on user-visible behavior instead of implementation details.

## 1. A useful testing pyramid

Different tests answer different questions:

| Test kind | Example question | Typical speed |
| --- | --- | --- |
| Unit | Does the title validator reject blank text? | Fast |
| Component | Does the form show the action error and let a user type? | Fast |
| Integration | Does a route load, submit, and re-render with real router behavior? | Medium |
| End-to-end (E2E) | Can a user sign in, create a task, and see it in the browser? | Slower |

Use many fast tests for small business rules and a smaller number of end-to-end tests for the most important journeys. A test suite should give useful confidence without duplicating every internal line of code.

## 2. Test pure validation separately

Move validation into a small function when it has meaningful rules:

```ts
export function validateTaskTitle(value: unknown) {
  if (typeof value !== "string") {
    return "Enter a task title.";
  }

  const title = value.trim();
  if (title.length < 2) return "Use at least two characters.";
  if (title.length > 100) return "Use no more than 100 characters.";

  return null;
}
```

A unit test can check the boundary cases without rendering React or connecting to a database:

```ts
import { describe, expect, it } from "vitest";
import { validateTaskTitle } from "./validateTaskTitle";

describe("validateTaskTitle", () => {
  it("rejects blank text", () => {
    expect(validateTaskTitle("   ")).toBe("Use at least two characters.");
  });

  it("accepts a normal title", () => {
    expect(validateTaskTitle("Buy tea")).toBeNull();
  });

  it("rejects a non-string value", () => {
    expect(validateTaskTitle(null)).toBe("Enter a task title.");
  });
});
```

The test names explain behavior. If your project uses another test runner, adapt the import and assertion style.

## 3. Test a reusable router-aware component

Components that use `<Form>`, `useActionData()`, or `useLoaderData()` need router context. React Router provides `createRoutesStub()` to create a small test router for reusable components that depend on this context.

For example, a reusable sign-in form might read action errors:

```tsx
// LoginForm.tsx
import { Form, useActionData } from "react-router";

type LoginActionData = {
  error?: string;
};

export function LoginForm() {
  const actionData = useActionData() as LoginActionData | undefined;

  return (
    <Form method="post">
      <label>
        Email
        <input name="email" type="email" autoComplete="email" />
      </label>
      <label>
        Password
        <input name="password" type="password" autoComplete="current-password" />
      </label>
      {actionData?.error && <p role="alert">{actionData.error}</p>}
      <button type="submit">Sign in</button>
    </Form>
  );
}
```

A component test can stub an action that returns the expected error:

```tsx
import { createRoutesStub } from "react-router";
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { expect, it, vi } from "vitest";
import { LoginForm } from "./LoginForm";

it("shows a sign-in error returned by the action", async () => {
  const user = userEvent.setup();
  const Stub = createRoutesStub([
    {
      path: "/login",
      Component: LoginForm,
      action: vi.fn(() => ({ error: "Email or password is incorrect." })),
    },
  ]);

  render(<Stub initialEntries={["/login"]} />);
  await user.click(screen.getByRole("button", { name: "Sign in" }));

  expect(await screen.findByRole("alert")).toHaveTextContent(
    "Email or password is incorrect.",
  );
});
```

This tests a reusable component in router context. Use accessible queries such as `getByRole()` and `findByRole()` so the test reflects how users identify controls.

## 4. Important limit: route modules and generated types

Framework Mode route modules use generated types such as `Route.ComponentProps`. Those types describe the real route tree, including its actual loader, action, parameters, and parent matches.

`createRoutesStub()` is designed for reusable components that need router context. It is not generally the best way to unit-test a route module's default component directly, because the stubbed route tree may not match the generated `Route.*` types. The type mismatch can be accurate: the test route has different matches or data from the real app.

For an entire route, prefer an integration or E2E test against the running Framework Mode application. For a small route decision, test a pure helper or the server-side operation separately. Avoid forcing types to agree with a test setup that does not represent the real route tree.

## 5. Test action logic with a fake data layer

An action combines HTTP/form handling with application rules. Keep database operations behind a model or service function so the decision logic can be exercised without a production database.

For example:

```ts
export async function createTaskForUser({
  userId,
  title,
  taskStore,
}: {
  userId: string;
  title: string;
  taskStore: { create(input: { userId: string; title: string }): Promise<unknown> };
}) {
  const cleanTitle = title.trim();
  if (!cleanTitle) throw new Error("Title is required");

  return taskStore.create({ userId, title: cleanTitle });
}
```

You can pass a fake store in a unit test and confirm that valid input calls it with the authenticated user ID, while invalid input does not call it. Do not test only that a mocked method was called; also test the user-visible or returned behavior that depends on it.

## 6. Test loaders and actions at the right level

For a loader or action, consider two separate concerns:

1. **Business behavior:** Is the input validated? Is the user allowed to access the record? Does the model return the correct result?
2. **Route integration:** Does a request to the actual route produce the right response, redirect, page, or error state?

Test business logic in small, fast tests. Use a real app test server or E2E tool for route integration. Tests that call a route function directly can be useful, but they must construct realistic `Request`, `params`, session, and context values; they do not verify route matching, document rendering, or the deployed hosting configuration.

For security-sensitive behavior, include tests for denied access as well as success. For example, confirm that user A cannot read or update user B's project.

## 7. Use end-to-end tests for real journeys

E2E tools such as Playwright or Cypress can open the real app in a browser and exercise its actual route tree:

```ts
// Pseudocode-style Playwright example
test("user can create a task", async ({ page }) => {
  await page.goto("/login");
  await page.getByLabel("Email").fill("learner@example.test");
  await page.getByLabel("Password").fill("test-password");
  await page.getByRole("button", { name: "Sign in" }).click();

  await page.getByLabel("New task").fill("Read chapter 44");
  await page.getByRole("button", { name: "Add task" }).click();
  await expect(page.getByText("Read chapter 44")).toBeVisible();
});
```

The test data and sign-in mechanism should be isolated to a test environment. Do not use real customer accounts or production credentials in a test suite.

## 8. Useful testing habits

- Test from the user's point of view: labels, buttons, alerts, and visible outcomes.
- Use semantic roles and accessible names in queries.
- Wait for asynchronous UI with `findBy...` or the testing library's wait utilities.
- Reset test data so one test does not depend on another.
- Cover success, validation failure, not found, and unauthorized cases where they matter.
- Keep test-only credentials and data separate from production.
- Prefer a few high-value E2E flows over a slow E2E test for every tiny detail.
- Run type generation before TypeScript checks when route types are part of the build.

## 9. Common mistakes

| Mistake | Better approach |
| --- | --- |
| Rendering a router-aware component outside router context | Use a real router or `createRoutesStub()` for reusable components. |
| Stubbing a fake route tree for a full Framework route component and ignoring type errors | Test the route through integration/E2E or extract a reusable component. |
| Testing only that a helper was called | Verify meaningful returned data or visible user behavior too. |
| Writing one test that depends on a real database and network | Unit-test rules with fakes, then cover integration separately. |
| Testing only successful access | Also test invalid input, missing data, and unauthorized users. |
| Querying elements by CSS class or implementation detail | Prefer roles, labels, and visible text. |
| Sharing production users or secrets with tests | Use isolated test fixtures and credentials. |

## 10. Practice exercises

### Exercise 1: Choose the test level

You want to check that a validator rejects an empty task title. Which test is a good fit?

**Answer:** A unit test of the pure validation function.

### Exercise 2: Router context

Why might a component using `<Form>` fail when rendered directly in a unit test?

**Answer:** It expects React Router context. Render it inside a real test router or a `createRoutesStub()`.

### Exercise 3: Route-module type error

Why can a stub route's `matches` data conflict with `Route.ComponentProps` from the real app?

**Answer:** The test route tree may omit real parents or use different loader/action data, so its match structure does not represent the generated types for the actual route.

### Exercise 4: Authorization case

What extra case should you test for a project loader that is supposed to restrict data to its owner?

**Answer:** A different signed-in user attempts to load the project and is denied or receives the chosen not-found response.

### Exercise 5: Accessible query

Which query better matches user behavior: find the submit button by its accessible role and name, or find a generated CSS class?

**Answer:** Use the button role and accessible name.

## 11. Challenges with solutions

### Challenge A: Test a validation helper

Write cases for a valid title and an empty title.

**One solution:**

```ts
it("accepts a non-empty title", () => {
  expect(validateTaskTitle("Plan the lesson")).toBeNull();
});

it("rejects a blank title", () => {
  expect(validateTaskTitle("   ")).not.toBeNull();
});
```

Add boundary tests for the minimum and maximum lengths defined by your application.

### Challenge B: Test a router-aware error

What kind of component and test setup is a good use of `createRoutesStub()`?

**Example answer:** A reusable login form that reads `useActionData()` and needs `<Form>` context. Stub a `/login` route with that component and an action that returns an error; assert that the error appears with `findByRole("alert")`.

### Challenge C: Build an authorization test plan

Write three cases for a loader that displays a private project.

**Example answer:** (1) The owner is signed in and sees the permitted project fields. (2) An anonymous request is redirected to sign-in. (3) Another signed-in user cannot read the project and receives the app's chosen not-found or forbidden response.

## Chapter recap

- Use unit tests for isolated rules, component tests for reusable router-aware UI, and E2E tests for complete user journeys.
- `createRoutesStub()` is helpful for components that need router context but may not model the complete real Framework route tree.
- Generated Framework route component types depend on actual route matches, so test route modules through integration/E2E when appropriate.
- Test denied access as well as success for protected data.
- Prefer accessible, user-visible queries and isolated test data.

## Further reading

- [React Router Testing](https://reactrouter.com/start/framework/testing)
- [createRoutesStub API](https://reactrouter.com/api/utils/createRoutesStub)
- [Testing Library Queries](https://testing-library.com/docs/queries/about/)
- [Playwright Test](https://playwright.dev/docs/intro)

## What's next

Chapter 045 focuses on accessible forms and progressive enhancement so routes work well for keyboard users and across loading conditions.
