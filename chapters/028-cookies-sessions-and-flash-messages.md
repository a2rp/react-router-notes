# Chapter 028: Cookies, Sessions, and Flash Messages

## What you will learn

HTTP requests are independent. A cookie lets a browser send a small value back on later requests, and a session lets an application associate requests with data such as a signed-in user. A **flash message** is short-lived session data, often used to show “Saved successfully” after a redirect.

This chapter introduces:

- Cookies and sessions in server-side React Router routes.
- Cookie-backed session storage.
- Reading and committing session changes.
- One-time flash messages.
- Important cookie security attributes and session limitations.

## 1. Cookies and sessions

A server can send a `Set-Cookie` header in a response. The browser stores that cookie and sends it in the `Cookie` header on later requests that match the cookie's scope.

```text
Server response: Set-Cookie: __session=...
Later browser request: Cookie: __session=...
```

A session is application state associated with those requests. React Router's server-side session storage APIs know how to read cookies, create session data, and generate `Set-Cookie` headers from loaders/actions.

This is server-side web functionality. A browser-only Declarative/Data app should not embed signing secrets in its JavaScript bundle. In that setup, have a trusted server/API manage the session and protect its endpoints.

## 2. Configure cookie session storage

In a Framework Mode app, put session code in a server-only module, often named `app/sessions.server.ts` or `app/sessions.server.js`:

```ts
import { createCookieSessionStorage } from "react-router";

type SessionData = {
  userId: string;
};

type SessionFlashData = {
  notice: string;
  error: string;
};

const sessionSecret = process.env.SESSION_SECRET;
if (!sessionSecret) {
  throw new Error("SESSION_SECRET must be configured on the server");
}

export const sessionStorage = createCookieSessionStorage<
  SessionData,
  SessionFlashData
>({
  cookie: {
    name: "__session",
    httpOnly: true,
    path: "/",
    sameSite: "lax",
    secure: process.env.NODE_ENV === "production",
    secrets: [sessionSecret],
  },
});

export const { getSession, commitSession, destroySession } = sessionStorage;
```

Keep the secret in the deployment environment, never commit it to the repository, and rotate it according to your security needs. The `secure` flag requires HTTPS, so use it in production and configure local development intentionally.

## 3. Read and commit a session

Read a session from the incoming request's Cookie header:

```ts
const session = await getSession(request.headers.get("Cookie"));
const userId = session.get("userId");
```

When you modify session values, commit the session and send its `Set-Cookie` header in the response:

```ts
session.set("userId", "user-123");

return redirect("/dashboard", {
  headers: {
    "Set-Cookie": await commitSession(session),
  },
});
```

If you change session data but forget `commitSession()`, the browser will not receive the updated session cookie. For server-side session storage, committing may persist the record and update the session ID cookie.

## 4. Sign-in and sign-out examples

### Sign in

```ts
import { redirect } from "react-router";
import { getSession, commitSession } from "./sessions.server";

export async function action({ request }: Route.ActionArgs) {
  const formData = await request.formData();
  const email = formData.get("email");
  const password = formData.get("password");
  const user = await verifyCredentials(email, password);

  if (!user) {
    return { error: "Email or password was not accepted." };
  }

  const session = await getSession(request.headers.get("Cookie"));
  session.set("userId", user.id);

  return redirect("/dashboard", {
    headers: { "Set-Cookie": await commitSession(session) },
  });
}
```

The credential verification and session code must run on a trusted server. Store only the minimum session information needed, often a user ID or session identifier. Do not store a raw password in a cookie or session.

### Sign out

```ts
import { redirect } from "react-router";
import { getSession, destroySession } from "./sessions.server";

export async function action({ request }: Route.ActionArgs) {
  const session = await getSession(request.headers.get("Cookie"));
  return redirect("/", {
    headers: { "Set-Cookie": await destroySession(session) },
  });
}
```

The action destroys or expires the session and sends the corresponding cookie header. A production logout flow may also revoke a server-side session record.

## 5. Flash messages

A flash value is intended to be read once. A common pattern is to set it before redirecting, then read and commit it in the destination loader:

```ts
// In a successful save action:
const session = await getSession(request.headers.get("Cookie"));
session.flash("notice", "Your profile was saved.");

return redirect("/profile", {
  headers: { "Set-Cookie": await commitSession(session) },
});
```

```ts
// In the /profile loader:
export async function loader({ request }: Route.LoaderArgs) {
  const session = await getSession(request.headers.get("Cookie"));
  const notice = session.get("notice"); // Reading consumes the flash value.

  return data(
    { notice },
    { headers: { "Set-Cookie": await commitSession(session) } },
  );
}
```

The component can display it:

```tsx
export default function Profile({ loaderData }: Route.ComponentProps) {
  return (
    <main>
      {loaderData.notice && <p role="status">{loaderData.notice}</p>}
      <h1>Profile</h1>
    </main>
  );
}
```

Reading a flash value removes it from the session, so commit the session after reading; otherwise the browser may send the unconsumed cookie again and the message can reappear. Use a separate session key for regular `set()` data and flash data.

## 6. Cookie attributes

| Attribute | Purpose |
| --- | --- |
| `httpOnly` | Prevents browser JavaScript from reading the cookie. Helps reduce cookie theft through some script-injection attacks. |
| `secure` | Sends the cookie only over HTTPS. Use in production with HTTPS. |
| `sameSite` | Controls cross-site sending behavior; `lax` is a common starting point, but choose based on your authentication flow. |
| `path` | Limits which paths receive the cookie; `/` makes it available throughout the app. |
| `maxAge` / `expires` | Controls cookie lifetime. Choose an intentional session duration. |
| `secrets` | Signs cookie data so tampering can be detected. Keep secrets private and rotate carefully. |

Signing protects integrity; it is not the same as encrypting data for confidentiality. Do not put secrets or highly sensitive personal data into a signed cookie as though it were hidden.

## 7. Cookie sessions versus server-side sessions

`createCookieSessionStorage` stores session data in the cookie itself. It avoids a database round-trip, but cookie size is limited and the data travels with each request. It is suitable for small session values.

For larger sessions or server-controlled revocation, use a server-side store such as a database-backed session storage. The browser then carries an identifier cookie while the session record remains on the server. React Router also offers `createSessionStorage()` for a custom backend.

## 8. Flash-message concurrency gotcha

Nested routes may run multiple loaders for one page. Flash values are consumed when read, and session changes must be committed. If multiple loaders read or clear the same flash key in parallel, the result can be unpredictable. Prefer one designated loader to read a given flash key; use separate keys for independent messages.

## 9. Common mistakes

| Mistake | Better approach |
| --- | --- |
| Changing a session without committing it | Send `Set-Cookie` from `commitSession()`. |
| Forgetting to commit after reading a flash value | Commit the session so the consumed message is removed. |
| Sharing the same key between `set` and `flash` | Use distinct keys. |
| Committing a session secret to Git | Load it from a protected server environment variable. |
| Storing passwords or secrets in cookie-backed session data | Store only minimal identifiers; keep secrets server-side. |
| Believing signed cookies are encrypted | Signing detects tampering; it does not hide the data. |
| Using a cookie session for a large data object | Use a server-side session store for larger or revocable state. |
| Having several nested loaders consume one flash key | Designate one loader or use separate flash keys. |

## 10. Practice exercises

### Exercise 1: Commit a change

You call `session.set("userId", id)` and return a redirect. What else must happen?

**Answer:** Call `commitSession(session)` and include its value in the response's `Set-Cookie` header.

### Exercise 2: One-time message

What does `session.flash("notice", "Saved")` mean?

**Answer:** Store a one-time value that is removed when it is read with `session.get("notice")`.

### Exercise 3: Remove a flash value

Why commit after calling `session.get("notice")` for a flash message?

**Answer:** Reading consumes the value; committing persists that removal so the browser does not send it again.

### Exercise 4: Cookie signing

Does a signed cookie hide its contents from the browser user?

**Answer:** No. Signing helps detect tampering but does not provide confidentiality.

### Exercise 5: Protect the signing secret

Where should `SESSION_SECRET` be stored?

**Answer:** In a protected server environment or secret manager, never in client-side code or a committed file.

## 11. Coding challenge: one-time save notice

After a profile update, set a flash notice and redirect to `/profile`. The profile loader should read the notice once, commit its removal, and expose it to the page. Add a sign-out action that destroys the session.

### One possible solution

```ts
// Update action
export async function action({ request }: Route.ActionArgs) {
  const session = await getSession(request.headers.get("Cookie"));
  const formData = await request.formData();
  const displayName = String(formData.get("displayName") ?? "").trim();

  await saveProfile(session.get("userId"), { displayName });
  session.flash("notice", "Profile updated.");

  return redirect("/profile", {
    headers: { "Set-Cookie": await commitSession(session) },
  });
}
```

```ts
// Profile loader
export async function loader({ request }: Route.LoaderArgs) {
  const session = await getSession(request.headers.get("Cookie"));
  const notice = session.get("notice");
  const userId = session.get("userId");
  const profile = await loadProfile(userId);

  return data(
    { profile, notice },
    { headers: { "Set-Cookie": await commitSession(session) } },
  );
}
```

The real `saveProfile` must validate and authorize on the server. Test the redirect, verify the message appears once, refresh `/profile`, and confirm the message does not reappear.

## Chapter checklist

- [ ] I can explain how cookies carry state across requests.
- [ ] I can read, update, commit, and destroy a server-side session.
- [ ] I know flash data is consumed on read and must be committed.
- [ ] I understand cookie security attributes and the limits of signed cookies.
- [ ] I keep session secrets and trusted auth logic on the server.

## Further reading

- [React Router: Sessions and Cookies](https://reactrouter.com/explanation/sessions-and-cookies)
- [React Router: `createCookieSessionStorage`](https://reactrouter.com/api/utils/createCookieSessionStorage)
- [MDN: HTTP cookies](https://developer.mozilla.org/docs/Web/HTTP/Cookies)
