# Chapter 051: Testing, Accessibility, and Deployment

The task manager is not finished when it works on your machine. This chapter adds checks that protect its behavior, make it usable with different input methods, and verify the production build on the actual hosting model.

## Learning goals

- choose unit, integration, and end-to-end tests for route behavior;
- test forms through their labels and accessible roles;
- audit keyboard use, focus, errors, and pending states;
- build and deploy according to Framework, Data, or Declarative Mode;
- verify direct route loads and production configuration.

## 1. Use several levels of tests

### Unit tests

Test small pure functions such as title validation, status parsing, and date formatting. These tests are fast and isolate rules.

```ts
export function validateTitle(value: string) {
  const title = value.trim();
  if (title.length < 3) return "Use at least 3 characters.";
  if (title.length > 100) return "Keep the title under 100 characters.";
  return null;
}
```

```ts
import { expect, test } from "vitest";
import { validateTitle } from "./validation";

test("rejects a title that is too short", () => {
  expect(validateTitle("  ")).toBe("Use at least 3 characters.");
});

test("accepts a valid title", () => {
  expect(validateTitle("Pay rent")).toBeNull();
});
```

The test framework setup depends on your project. The example assumes Vitest and tests a pure function without a router.

### Component tests

Use React Testing Library to test reusable components. Query by the way people identify controls: role and accessible name, or the associated label.

```tsx
import { render, screen } from "@testing-library/react";
import { expect, test } from "vitest";
import { TaskTitleField } from "./TaskTitleField";

test("shows the task title input with its label", () => {
  render(<TaskTitleField defaultValue="Write notes" />);
  expect(screen.getByRole("textbox", { name: /title/i })).toBeTruthy();
});
```

Avoid testing internal CSS classes when the user-visible behavior is what matters.

### Route integration tests

React Router's `createRoutesStub` can provide route context for reusable components that read loader/action data or use router hooks. It is generally not the right tool to test a whole Framework Mode route module whose generated types depend on the real route tree. For the complete route, test through a running application with an end-to-end tool.

Example stub shape (adjust to your test runner and the current API):

```tsx
const Stub = createRoutesStub([
  {
    path: "/tasks",
    Component: TaskFilter,
    loader: () => ({ filter: "open" }),
  },
]);

render(<Stub initialEntries={["/tasks"]} />);
```

### End-to-end tests

An end-to-end test launches the app like a visitor and exercises real navigation, loaders/actions, and the database test environment. Pseudocode:

```ts
test("creates a task and finds it in the open filter", async ({ page }) => {
  await page.goto("/tasks/new");
  await page.getByRole("textbox", { name: "Title" }).fill("Prepare demo");
  await page.getByRole("button", { name: "Create task" }).click();
  await expect(page.getByRole("heading", { name: "Prepare demo" })).toBeVisible();
  await page.goto("/tasks?status=open");
  await expect(page.getByRole("link", { name: "Prepare demo" })).toBeVisible();
});
```

This is Playwright-style pseudocode; install and configure the tool, fixture database, and assertion library used by your project.

## 2. Test important user paths

For Focus Board, cover at least:

- empty task list and empty filtered result;
- successful create, edit, status change, and delete;
- invalid title and invalid status;
- nonexistent task URL;
- unauthorized task access if accounts exist;
- preservation of form values after validation failure;
- loader refresh after a successful action;
- direct load and refresh of `/tasks/:taskId/edit`;
- browser back and forward after navigation.

Test the user-visible effect, not only that an action function returned an object. An action can return success while failing to persist anything.

## 3. Test accessibility as behavior

Accessibility is part of the interaction contract. Check:

- headings make a meaningful outline;
- every input has a visible, programmatically associated label;
- validation errors are connected to the field and understandable;
- links navigate and buttons perform actions;
- keyboard users can reach controls in a sensible order;
- focus is visible and not trapped unexpectedly;
- pending updates are announced politely with `role="status"` where appropriate;
- errors are not communicated by color alone;
- dialogs move focus appropriately and return it when closed;
- zoom and narrow viewports do not hide essential controls.

Use semantic HTML first. For example, use a `<button>` for submit and an `<a>`/router `<Link>` for navigation. Do not add an ARIA role that conflicts with the element's native role.

### Keyboard-only pass

Put the mouse aside and:

1. Tab through the header and list links.
2. Confirm the focus indicator is visible.
3. Open the create page and complete the form using the keyboard.
4. Submit invalid data; locate and understand the error.
5. Correct it and submit again.
6. Use browser back and forward, then verify focus remains understandable.

Automated accessibility tools are useful, but they do not replace this manual pass or testing with assistive technology.

## 4. Build before deployment

Run the project's actual checks, not just its dev server:

```bash
npm run typecheck
npm test
npm run build
```

Not every starter defines every script. Inspect `package.json`, add appropriate scripts, and configure the CI job to fail when a check fails. Use the lockfile and a clean install in CI so the build uses the reviewed dependency versions.

For Framework Mode, deployment needs a compatible runtime/adapter for your chosen SSR, SPA, or static rendering strategy. Follow the official deployment guide and the adapter's instructions. A static SPA deployment needs correct deep-link fallback behavior; an SSR deployment needs a server runtime and environment variables configured in the hosting platform.

## 5. Deployment checklist

Before shipping:

- use the official adapter/template for the host when available;
- confirm Node/runtime and package versions satisfy the selected release;
- set secrets as platform environment variables, never in client source;
- configure database connection and run migrations safely;
- configure route fallback or server request handling;
- verify asset base path and public URL;
- set production error reporting and avoid leaking stack traces;
- check `Cache-Control` headers for personalized versus public responses;
- run the production build and start command locally or in a staging environment;
- test a direct deep URL, refresh, form submission, and error route after deploy;
- verify HTTPS, domain, health checks, and rollback plan.

## 6. Smoke-test the deployed app

Open a private/incognito browser or a clean profile so old cache and sessions do not hide problems. Try:

1. `/tasks` directly;
2. `/tasks/new` directly and submit an invalid form;
3. create a task and confirm persistence after a refresh;
4. open `/tasks/<id>/edit` directly;
5. visit an unknown route and a nonexistent task;
6. check keyboard focus and narrow-screen layout;
7. inspect the browser console and server logs for errors.

If it fails, record the exact URL, build/version, status code, and whether the request reached your app server.

## 7. A small CI workflow plan

The job should install locked dependencies, then run checks in a predictable order:

```yaml
steps:
  - checkout
  - setup the supported Node version
  - install dependencies from the lockfile
  - run type checking
  - run unit and integration tests
  - run the production build
```

This is a workflow outline, not a copy-ready provider-specific YAML file. CI syntax and deployment secrets depend on your chosen platform. Do not put secret values in workflow text or logs.

## Exercises

### Exercise 1: Pick a test level

Where should you test that `validateTitle("x")` rejects a one-character string?

**Answer:** Unit test the pure validation function. Add a separate integration/E2E test that verifies the form displays the returned message.

### Exercise 2: Deep link

The production homepage loads, but `/tasks/123` fails on a direct refresh. Name the two major deployment setups to distinguish.

**Answer:** If SSR/Framework server rendering is enabled, inspect the server adapter and runtime routing. If serving a static SPA, inspect host fallback/rewrite behavior. Also check base path configuration.

### Exercise 3: Accessible test query

A test searches for `.btn-primary`. What could be a more user-centered query for a create button?

**Answer:** `getByRole("button", { name: /create task/i })`, because it checks the control's semantic role and accessible name.

## Challenges

### Challenge A: Add three end-to-end tests

Write test cases for create success, invalid create, and nonexistent task.

**Sample answers:**

1. Fill the labeled title field, submit, assert the detail heading, reload, and assert the task remains.
2. Submit a too-short title, assert an associated error is visible and the entered text remains.
3. Open `/tasks/does-not-exist`, assert a not-found heading and a link back to tasks.

### Challenge B: Plan a release checklist

Write five checks to run before merging a deployment change.

**Sample answer:** Typecheck, unit/integration tests, production build, staging deep-link/form smoke test, and secret/header review. Add a rollback plan for database migrations or schema changes.

## Key takeaways

- Use unit tests for pure rules, component tests for reusable UI, and end-to-end tests for complete route flows.
- Query controls by accessible role/name or label.
- Manually test keyboard focus, validation, and pending announcements.
- Build and deploy according to the actual router mode and hosting adapter.
- Verify direct route loads, refreshes, persistence, and errors on the deployed host.
- Protect secrets and define a rollback plan.

## Further reading

- [React Router: Testing](https://reactrouter.com/start/framework/testing)
- [React Router: `createRoutesStub`](https://reactrouter.com/api/utils/createRoutesStub)
- [React Router: Deploying](https://reactrouter.com/start/framework/deploying)
- [Testing Library: About Queries](https://testing-library.com/docs/queries/about/)
- [Testing Library: `ByRole`](https://testing-library.com/docs/queries/byrole/)

**Next:** Chapter 052 closes the course with a glossary, practice plan, and suggestions for continuing beyond the capstone.
