# Chapter 042: Authentication, Sessions, and Protected Data

## What you will learn

An app may need to know who is making a request and whether that person may read or change a particular record. These are related but different questions:

- **Authentication:** Who is this user?
- **Authorization:** Is this user allowed to do this specific thing?

This chapter explains how Framework Mode loaders and actions should check access, how a session can identify a signed-in user, why a parent loader is not automatically a security gate, and how to protect a user's records.

## 1. Hiding a link does not protect data

Suppose an app hides its “Admin” link from regular users. A visitor can still type `/admin` into the address bar or send a request directly. The UI is not an access-control system.

Protect data and mutations at the trusted server boundary:

```text
request -> authenticate the user -> authorize this resource/action -> read or change data
```

The check belongs in a server loader, action, or suitable server middleware. A client loader, hidden button, or disabled form control can improve the user experience, but it cannot be the final security check.

## 2. Authentication is not authorization

Checking that a session has a user ID answers only whether the request is associated with a signed-in account. You must also check what that account can access.

For example:

- Authentication: “The request belongs to user `u-123`.”
- Authorization: “User `u-123` owns project `p-456` and may edit it.”

A signed-in user must not automatically be allowed to read every invoice, task, or profile in the database. Use the requested resource's ownership, role, tenant, or permission rules.

## 3. Create a server-side user helper

Assume a server-only session module exposes `getSession`. A helper can read the session, resolve the user, and redirect when no valid user exists:

```ts
// app/auth.server.ts
import { redirect } from "react-router";
import { getSession } from "./sessions.server";
import { findUserById } from "./models/users.server";

export async function requireUser(request: Request) {
  const session = await getSession(request.headers.get("Cookie"));
  const userId = session.get("userId");

  if (typeof userId !== "string") {
    throw redirect("/login");
  }

  const user = await findUserById(userId);
  if (!user) {
    throw redirect("/login");
  }

  // Return only the user fields server code needs.
  return { id: user.id, role: user.role };
}
```

The session and lookup functions are application-specific. Store session secrets on the server and use secure cookie settings in production. Chapter 028 covers session storage and cookies in detail.

## 4. Protect every relevant loader

Call the helper before returning protected data:

```ts
import type { Route } from "./+types/account";
import { requireUser } from "../auth.server";
import { getAccountSummary } from "../models/accounts.server";

export async function loader({ request }: Route.LoaderArgs) {
  const user = await requireUser(request);
  const summary = await getAccountSummary(user.id);

  return { summary };
}
```

The database query is scoped to the authenticated user's ID. Avoid loading another user's data first and relying on the component to hide it later.

## 5. Protect every relevant action too

Actions change data and need their own access checks:

```ts
import type { Route } from "./+types/account-name";
import { requireUser } from "../auth.server";
import { updateDisplayName } from "../models/accounts.server";

export async function action({ request }: Route.ActionArgs) {
  const user = await requireUser(request);
  const formData = await request.formData();
  const nameValue = formData.get("displayName");

  if (typeof nameValue !== "string" || nameValue.trim().length < 2) {
    return { error: "Enter a display name with at least two characters." };
  }

  await updateDisplayName(user.id, nameValue.trim());
  return { ok: true };
}
```

Do not trust a hidden field such as `<input name="userId" value="...">` to tell the action whose account to change. The current user's identity must come from a verified session or another trusted authentication mechanism.

## 6. Check authorization for the requested record

Even after requiring a signed-in user, check access to the specific object. A query that includes the owner is often safer than fetching arbitrary data and forgetting the comparison:

```ts
export async function loader({ request, params }: Route.LoaderArgs) {
  const user = await requireUser(request);
  const project = await findProjectForUser({
    projectId: params.projectId,
    userId: user.id,
  });

  if (!project) {
    throw new Response("Project not found", { status: 404 });
  }

  return { project: { id: project.id, name: project.name } };
}
```

Returning a not-found response for an inaccessible resource can avoid revealing whether another user's record exists. Your app should choose and consistently apply an appropriate policy.

An action must repeat this record-level check before changing the project. A loader check from an earlier page view does not authorize a later mutation.

## 7. Why a parent loader alone is not a security gate

Nested route loaders can run in parallel. Loaders can also be called independently through a navigation or fetcher. Therefore, a parent loader that redirects an anonymous user does not necessarily prevent a child loader or action from being requested.

For each protected operation, do one of the following:

- Call a shared `requireUser()` helper in that loader or action; or
- Use server middleware attached to the protected route or a common route ancestor, and still perform resource-specific authorization where needed.

Do not protect routes by checking only whether the URL starts with `/admin`. Attach the check to the route tree and operation that actually accesses the data. If you use middleware, understand which document and data requests pass through it in your runtime and test that behavior.

## 8. Sign-in and sign-out at a glance

A sign-in action generally performs these steps:

1. Read and validate the submitted credentials.
2. Verify them using a password-hashing library and the user store.
3. Create or update the session with the verified user's identifier.
4. Commit the session cookie in the response.
5. Redirect to an appropriate page.

Sign-out generally loads the current session, destroys or clears it, sends the resulting `Set-Cookie` header, and redirects. Never store a plaintext password in a cookie or session. Never log passwords or session secrets.

These steps are a flow outline, not a recommendation to implement password storage yourself. Use a maintained authentication library or provider when appropriate, and follow its current security guidance.

## 9. Safe redirect destinations

After a sign-in, apps sometimes redirect to a `returnTo` value from the query string. Treat it as untrusted input. A value such as `https://attacker.example` should not become an open redirect from your site.

For a simple same-site path, validate before using it:

```ts
function safeReturnPath(value: string | null) {
  const fallback = "/account";
  if (!value) return fallback;

  try {
    const appOrigin = "https://app.example";
    const target = new URL(value, appOrigin);
    if (target.origin !== appOrigin) return fallback;
    return `${target.pathname}${target.search}${target.hash}`;
  } catch {
    return fallback;
  }
}
```

This is a minimal example; production applications may need stricter allowlists and handling for encoded or unusual URLs. A redirect target is user input and must be checked.

## 10. Protect data in SPA Mode too

In SPA Mode, client loaders and client actions call browser-accessible APIs. The API must enforce authentication and authorization. A user can directly call the API without using your React component.

```text
SPA clientLoader -> GET /api/projects/123 -> API checks session and project access
```

Do not place a database password, service key, or authorization rule only in client code. Use secure session cookies or an appropriate token architecture, configure cross-origin behavior carefully, and validate all incoming data on the API.

## 11. Common mistakes

| Mistake | Better approach |
| --- | --- |
| Hiding a private link and assuming the route is protected | Check access inside server loaders/actions or suitable server middleware. |
| Checking sign-in but not record ownership | Authorize the exact record and operation. |
| Trusting a submitted `userId` | Derive identity from the verified session or auth provider. |
| Protecting only a parent loader | Protect each loader/action or use correctly attached server middleware. |
| Returning full user/database objects | Return only the fields required by the UI. |
| Assuming client actions enforce permission | Enforce authorization in the API/server that receives the request. |
| Redirecting blindly to a submitted URL | Validate return destinations against a same-site rule or allowlist. |
| Writing password hashing/session logic from scratch | Use maintained libraries/providers and keep secrets server-side. |

## 12. Practice exercises

### Exercise 1: Authentication or authorization?

“The session contains a valid user ID.” Which question has this answered?

**Answer:** Authentication: the request is associated with a signed-in user. Authorization still must determine what that user may access.

### Exercise 2: Hidden field

A form submits `<input type="hidden" name="userId" value="u-123">`. Should the action trust it to decide whose profile to update?

**Answer:** No. Hidden fields can be edited. Use the verified session identity and authorize the operation on the server.

### Exercise 3: Parent loader

Why is redirecting from a parent loader alone not a reliable way to secure every child data request?

**Answer:** Matched loaders can run in parallel and route loaders/actions can be requested independently. Protect each sensitive operation or use appropriate server middleware.

### Exercise 4: Record access

A signed-in user requests `/projects/other-person-project`. What must the loader check?

**Answer:** Whether the current user is allowed to read that exact project, typically by querying with both the project ID and the user's ID or permissions.

### Exercise 5: Client request

Can a user call a client action's API endpoint without clicking the UI button?

**Answer:** Yes. The API must authenticate, validate, and authorize every request independently.

## 13. Challenges with solutions

### Challenge A: Protect a project update

An action receives `projectId` from the URL and `name` from a form. Outline the secure order of work.

**Example answer:** Require a verified user from the request session; validate the project ID and submitted name; load or update the project only when it belongs to or is editable by that user; return validation feedback or success; never accept an untrusted owner ID from the browser.

### Challenge B: Find the vulnerability

This loader is flawed:

```ts
export async function loader({ params }: Route.LoaderArgs) {
  return { project: await getProject(params.projectId) };
}
```

What is missing for a private project?

**Answer:** It does not identify the current user or verify permission to view that project. It should authenticate the request and query/check authorization before returning project data.

### Challenge C: Validate a return path

The login page reads `?returnTo=https://outside.example` and redirects there after success. What risk exists, and what is a safer policy?

**Answer:** It creates an open redirect that can send users to a malicious external site while appearing to come from the trusted app. Accept only validated same-site paths or use a strict list of allowed destinations.

## Chapter recap

- Authentication identifies a user; authorization decides whether that user may access a specific resource or perform a specific action.
- Protect server loaders and actions where they access private data or mutate state.
- Parent loader checks alone are not reliable security gates because route operations can be requested independently or run in parallel.
- Derive identity from a verified session, not a form field.
- Scope data access to the authenticated user's permissions and return only necessary fields.
- Client code must rely on an API that independently enforces security.

## Further reading

- [Framework Data Loading: Authentication and Authorization](https://reactrouter.com/start/framework/data-loading)
- [Sessions and Cookies](https://reactrouter.com/explanation/sessions-and-cookies)
- [Middleware](https://reactrouter.com/how-to/middleware)
- [React Router Security](https://reactrouter.com/how-to/security)

## What's next

Chapter 043 reviews security risks around validation, CSRF, XSS, cookies, and secrets.
