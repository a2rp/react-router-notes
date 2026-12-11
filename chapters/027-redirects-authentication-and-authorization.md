# Chapter 027: Redirects, Authentication, and Authorization

## What you will learn

Many applications need to send a visitor to sign in before showing private pages. React Router can redirect from a loader or action, but a client-side redirect alone does not secure data. Authentication and authorization must happen at a trusted server boundary.

This chapter explains:

- The difference between authentication and authorization.
- How loaders/actions use `redirect()`.
- How to return users to a safe destination after login.
- Why parent loaders cannot necessarily protect child loaders.
- How to protect both reads and writes.
- How to avoid open redirect vulnerabilities.

## 1. Authentication versus authorization

- **Authentication** asks: “Who is this user?” It verifies the user's identity/session.
- **Authorization** asks: “May this user perform this action on this resource?”

A user can be signed in and still lack access to a specific project. Every protected read and mutation must verify the appropriate permission.

## 2. Redirect from a loader

In Data Mode or Framework Mode, a loader can redirect before rendering protected route data:

```js
import { redirect } from "react-router";

export async function loader({ request }) {
  const user = await getUserFromSession(request);

  if (!user) {
    const url = new URL(request.url);
    const returnTo = url.pathname + url.search;
    throw redirect(`/login?returnTo=${encodeURIComponent(returnTo)}`);
  }

  return { user };
}
```

`redirect()` returns a redirect response. Throwing it from a loader/action is a common control-flow pattern. The user is sent to the login route instead of rendering the private page.

The helpers here are placeholders. In Framework Mode, `getUserFromSession` should validate a server-side session or trusted cookie. In Data Mode, the route loader often runs in the browser, so the API endpoint it calls must independently enforce authentication and authorization.

## 3. Authenticate and authorize the resource itself

Protect the resource loader, not only the visible navigation link:

```js
export async function projectLoader({ request, params }) {
  const user = await requireUser(request);
  const project = await projectStore.find(params.projectId);

  if (!project) {
    throw new Response("Project not found", { status: 404 });
  }

  if (!canViewProject(user, project)) {
    throw new Response("You do not have access to this project", {
      status: 403,
    });
  }

  return { project };
}
```

Some applications return 404 instead of 403 to avoid revealing whether a private resource exists. Choose a policy deliberately, and enforce it on the server/API.

## 4. Protect actions too

Do not assume a protected loader automatically protects the action. A user can submit directly to an action URL. Authenticate and authorize every mutation:

```js
export async function action({ request, params }) {
  const user = await requireUser(request);
  const project = await projectStore.find(params.projectId);

  if (!project || !canEditProject(user, project)) {
    throw new Response("Not found", { status: 404 });
  }

  const formData = await request.formData();
  const titleValue = formData.get("title");
  const title = typeof titleValue === "string" ? titleValue.trim() : "";
  if (!title) return { error: "Enter a title." };

  await projectStore.update(project.id, { title });
  return { ok: true };
}
```

The client controls the request. Hidden fields, disabled buttons, and route layouts do not enforce permission. Authorization belongs in trusted server logic.

## 5. Parent loaders do not automatically guard children

React Router can run matched loaders in parallel, and loaders/actions can be requested independently. Therefore a parent loader that checks login is not necessarily a security barrier for child loaders/actions.

For sensitive server work:

- Authenticate each protected handler, or use trusted server middleware that runs before those handlers.
- Authorize access to the requested resource in the handler or trusted middleware.
- Protect API endpoints even if the React UI hides the data.

A parent route can still provide a useful shared UI or redirect experience, but do not rely on its loader as the only access control.

## 6. Redirect after successful login

After credentials are accepted, the action can set the session and redirect to the requested destination:

```js
import { redirect } from "react-router";

export async function action({ request }) {
  const formData = await request.formData();
  const email = formData.get("email");
  const password = formData.get("password");

  const user = await verifyCredentials(email, password);
  if (!user) {
    return { error: "Email or password was not accepted." };
  }

  await createSession(request, user.id);
  const formReturnTo = formData.get("returnTo");
  const destination = getSafeInternalPath(formReturnTo);
  return redirect(destination ?? "/dashboard");
}
```

The sign-in form can include the return path as a hidden field. That value is untrusted, even if your app originally generated it.

## 7. Prevent open redirects

An open redirect happens when an app accepts a user-controlled destination such as `https://attacker.example` and redirects there after login. Validate return paths against an internal-path rule or allowlist:

```js
function getSafeInternalPath(value) {
  if (typeof value !== "string") return null;
  if (!value.startsWith("/")) return null;
  if (value.startsWith("//")) return null;
  if (value.includes("\\")) return null;
  return value;
}
```

For a stricter application, allow only known route patterns and reject encoded or normalized variations that could escape your intended origin. React Router's `redirect()` accepts absolute URLs, so validate any user-provided redirect destination before passing it to the function.

## 8. Redirect from an action

Actions often redirect after completing a successful mutation:

```js
export async function action({ request }) {
  const formData = await request.formData();
  const title = formData.get("title");
  const created = await createRecord({ title });
  return redirect(`/records/${created.id}`);
}
```

This is usually preferable to calling `navigate()` from the form component after an action, because the action already knows whether the server operation succeeded and what destination is appropriate.

## 9. Declarative-only applications

In a plain Declarative Mode app, you can render different UI based on client session state or use a route guard component for navigation. That may improve the experience, but it is not server security. The server or API must still reject unauthenticated/unauthorized requests to private data and mutations.

Use the router mode that fits your app, but keep the trust boundary clear: React code in the browser is visible and controllable by the user.

## 10. Common mistakes

| Mistake | Better approach |
| --- | --- |
| Hiding an admin link and assuming access is protected | Check permissions in the loader/action or server middleware. |
| Checking only whether a user is signed in | Also authorize access to the specific resource/action. |
| Relying on a parent loader to guard child loaders | Protect each sensitive handler or use trusted middleware. |
| Protecting reads but not the matching action | Authenticate and authorize both loader and action. |
| Redirecting to arbitrary `returnTo` input | Validate destinations as safe internal paths or use an allowlist. |
| Treating a client route guard as API security | Enforce access on the server/API. |
| Revealing private record existence unintentionally | Choose a deliberate 403/404 policy. |

## 11. Practice exercises

### Exercise 1: Identify the check

The user has a valid session but tries to edit a project owned by someone else. Is the missing check authentication or authorization?

**Answer:** Authorization. The app knows who the user is but must decide whether they can edit that project.

### Exercise 2: Protect a delete action

Why should a delete action verify permission even if the page's loader already checked it?

**Answer:** The action can be called directly and loaders may run independently. The action must protect the mutation itself.

### Exercise 3: Redirect destination

Should `returnTo=https://evil.example` be passed directly to `redirect()`?

**Answer:** No. It is user-controlled and could create an open redirect. Validate it as a safe internal path or allowlisted destination.

### Exercise 4: Pick a status

What are common choices when a signed-in user lacks access to a resource?

**Answer:** Return 403 Forbidden, or intentionally return 404 to avoid disclosing the resource exists. The policy should be deliberate and consistent.

### Exercise 5: Root layout security

Does a client-side layout that redirects unauthenticated users prove the API is protected?

**Answer:** No. API/server handlers must enforce authentication and authorization themselves.

## 12. Coding challenge: protected project details

Create a protected project route. If no user is signed in, redirect to `/login` with an encoded internal return path. If signed in but not authorized, return a safe 403/404 response. Protect both loading the project and renaming it. After login, accept only a safe internal return path.

### One possible solution outline

```js
async function requireProjectAccess(request, projectId, permission) {
  const user = await requireUser(request);
  const project = await projectStore.find(projectId);
  if (!project || !can(user, permission, project)) {
    throw new Response("Not found", { status: 404 });
  }
  return { user, project };
}

export async function loader({ request, params }) {
  const { project } = await requireProjectAccess(
    request,
    params.projectId,
    "view",
  );
  return { project };
}

export async function action({ request, params }) {
  const { project } = await requireProjectAccess(
    request,
    params.projectId,
    "edit",
  );
  const formData = await request.formData();
  const title = String(formData.get("title") ?? "").trim();
  if (!title) return { error: "Enter a title." };
  await projectStore.update(project.id, { title });
  return { ok: true };
}
```

The example omits the real session implementation and database details. Add tests for anonymous access, an authorized user, a signed-in user without permission, and a crafted `returnTo` value pointing to another origin.

## Chapter checklist

- [ ] I can explain authentication versus authorization.
- [ ] I redirect from loaders/actions when navigation should depend on trusted checks.
- [ ] I protect both route data reads and mutations.
- [ ] I do not rely on a parent loader or client UI as the only security layer.
- [ ] I validate user-controlled redirect destinations.

## Further reading

- [React Router: `redirect`](https://reactrouter.com/api/utils/redirect)
- [React Router: Framework data loading and authorization](https://reactrouter.com/start/framework/data-loading)
- [React Router: Middleware](https://reactrouter.com/how-to/middleware)
