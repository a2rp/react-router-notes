# Chapter 043: Security, CSRF, XSS, Validation, and Secrets

## What you will learn

React Router provides routes, forms, loaders, actions, cookies, and server-side code. Those features are building blocks; your application still has to protect requests and data. This chapter introduces several important web security ideas and shows where they connect to route code.

You will learn to:

- Validate untrusted route parameters and form values on the server.
- Understand cross-site request forgery (CSRF) and cookies.
- Avoid cross-site scripting (XSS) when displaying user content.
- Keep credentials and secrets out of browser bundles and Git.
- Use cookie flags and security headers thoughtfully.
- Recognize why framework safeguards do not replace application checks.

## 1. Treat incoming values as untrusted

Values from a URL, form, cookie, API request, or external service can be changed by a user. HTML validation and TypeScript types help with usability and development, but neither stops someone from sending a custom HTTP request.

Validate data at the trusted server boundary before using it:

```ts
const formData = await request.formData();
const titleValue = formData.get("title");

if (typeof titleValue !== "string") {
  return { error: "A title is required." };
}

const title = titleValue.trim();
if (title.length < 2 || title.length > 100) {
  return { error: "Use a title between 2 and 100 characters." };
}
```

Validation should match the business rule: allowed formats, length limits, legal enum values, and relationships between fields. Do not accept extra properties just because the browser's form did not render them.

For a numeric URL parameter, parse and check it:

```ts
const amount = Number(params.amount);
if (!Number.isFinite(amount) || amount < 0) {
  throw new Response("Invalid amount", { status: 400 });
}
```

After parsing, enforce domain rules too. A value being a number does not mean a user is allowed to charge that amount.

## 2. CSRF: cookies can be sent without a click in your app

Browsers automatically attach matching cookies to requests. **Cross-site request forgery (CSRF)** happens when an attacker tricks a signed-in browser into sending a state-changing request to another site where that browser has an active session.

For example, a malicious page might try to submit a form to a banking app. The browser may attach the bank's session cookie even though the user did not intentionally perform that action inside the bank app.

Defenses commonly include:

- Use `SameSite` cookie settings that fit the app, often `Lax` as a starting point.
- Protect state-changing requests with framework-supported origin checks and/or a correctly designed CSRF token strategy.
- Do not mutate state in `GET` loaders or links.
- Validate the HTTP method and input in actions.
- Keep React Router and adapters updated to supported security fixes.
- Review custom server endpoints too; framework protections only apply where they are actually used.

React Router's maintained Framework Mode includes protections around action submissions. Keep the app and runtime current and consult the current security documentation for your installed version. These defenses complement—not replace—server-side authorization, input validation, and secure session configuration.

**CORS is not a general CSRF defense.** CORS primarily controls whether browser JavaScript can read certain cross-origin responses. A cross-site form submission may still reach a server. Design cookie and request protections directly rather than relying on CORS alone.

## 3. XSS: keep user content from becoming executable markup

Cross-site scripting (XSS) happens when untrusted content is interpreted as executable HTML or script. React escapes text values in ordinary JSX:

```tsx
export function Comment({ text }: { text: string }) {
  return <p>{text}</p>;
}
```

If `text` contains `<script>...</script>`, React renders it as text rather than executing it. Keep this safe default by avoiding raw HTML insertion for untrusted content.

This API bypasses React's normal escaping and is dangerous with untrusted input:

```tsx
<div dangerouslySetInnerHTML={{ __html: commentFromUser }} />
```

If the product truly needs user-authored HTML, use a well-maintained sanitizer configured with a strict allowlist, and consider a Content Security Policy as another layer. Do not try to write your own sanitizer with string replacements. Also validate links and URLs: a text field that accepts arbitrary `javascript:` URLs may create unsafe links even without raw HTML.

## 4. Secure cookies and sessions

Use cookie settings that reduce exposure and accidental cross-site sending. A common session cookie configuration includes:

```ts
cookie: {
  name: "__session",
  httpOnly: true,
  secure: process.env.NODE_ENV === "production",
  sameSite: "lax",
  path: "/",
  secrets: [sessionSecret],
}
```

- `httpOnly` prevents ordinary browser JavaScript from reading the cookie.
- `secure` sends it only over HTTPS.
- `sameSite` controls when cross-site requests include it.
- `path` limits the URL paths that receive it.
- `secrets` signs cookie-backed data so modification can be detected.

Signing detects tampering; it does not encrypt or hide the contents. Store only small, non-sensitive session values such as an identifier, and keep the signing secret out of source control. For high-risk applications, use a server-side session store and a deliberate expiration/revocation policy.

## 5. Keep secrets on the server

Secrets include database passwords, private API keys, OAuth client secrets, session signing keys, and private tokens. Keep them in protected deployment environment variables or a secret manager. Do not commit them to Git, place them in a React component, or return them from a loader.

Put privileged code in server-only modules, such as `database.server.ts`, and import it only from server loaders/actions or other server code. Anything included in a client bundle, browser network response, or rendered page should be treated as public.

Example server-only configuration:

```ts
// app/config.server.ts
const databaseUrl = process.env.DATABASE_URL;

if (!databaseUrl) {
  throw new Error("DATABASE_URL must be configured on the server");
}

export const serverConfig = { databaseUrl };
```

Do not expose `serverConfig` in route data. The app should use it internally to connect to the database and return only the user-facing result.

## 6. Passwords and authentication

Never store or log plaintext passwords. Use a maintained authentication library or provider when possible. If your app is responsible for password storage, use a modern password-hashing algorithm and a reviewed library designed for passwords; do not use plain SHA-256 or reversible encryption as a password-storage shortcut.

Also consider:

- Rate limiting or abuse controls for sign-in and recovery routes.
- Multi-factor authentication where the risk warrants it.
- Session rotation after sign-in and privilege changes.
- Secure account-recovery processes.
- Avoiding user enumeration in login and reset responses.
- Revoking sessions after sign-out, password change, or suspected compromise.

The correct implementation depends on your identity provider and application. This learning course is not a substitute for that provider's current security guidance.

## 7. Security headers and Content Security Policy

HTTP security headers can add useful browser protections. Examples include `X-Content-Type-Options`, a suitable `Referrer-Policy`, and a carefully configured Content Security Policy (CSP). A CSP can limit which scripts, styles, images, and connections the browser accepts.

A strict CSP may require nonces for inline scripts emitted by server rendering. React Router's server entry and its script components have nonce support; follow the current guide for your installed version and ensure the same per-response nonce is used consistently. Do not copy a policy blindly: test it, inspect browser reports, and remove unnecessary allowances rather than casually adding `unsafe-inline` or `unsafe-eval`.

Security headers do not replace safe output encoding, authorization, or validation. They are additional layers.

## 8. Protect uploaded files and API requests

File uploads and JSON endpoints require their own checks:

- Limit request and file sizes.
- Check allowed content types and inspect file contents; do not trust the filename or browser-provided MIME type alone.
- Store uploads outside executable web roots where appropriate.
- Generate safe storage names and avoid path traversal.
- Authenticate and authorize each upload or download.
- Validate JSON data on the server even when the client uses TypeScript.
- Apply rate limits and abuse controls where appropriate.

An action that checks only the file extension can still receive a file with a different content type. Use a deliberate upload strategy and storage service for production apps.

## 9. A route security review

Before shipping a loader or action that touches private data, ask:

1. What inputs can the requester control?
2. Are they validated on the server?
3. Is the request authenticated?
4. Is the user authorized for this exact record and operation?
5. Is any response field private or unnecessary?
6. Could a cross-site request trigger a mutation?
7. Is user content rendered as text or sanitized before HTML insertion?
8. Are secrets excluded from client code, route data, logs, and Git?
9. Does the endpoint have size, rate, and abuse limits appropriate to its use?

## 10. Common mistakes

| Mistake | Better approach |
| --- | --- |
| Trusting `required` or client-side validation alone | Validate values again in the server action or API. |
| Mutating data through a `GET` URL | Use a mutation method and protect it against CSRF. |
| Assuming CORS alone blocks CSRF | Use suitable cookie settings and request-origin/token protections. |
| Rendering untrusted HTML with `dangerouslySetInnerHTML` | Render as text or sanitize with a maintained strict allowlist. |
| Putting an API secret in `clientLoader` | Keep it on a trusted server and proxy requests as needed. |
| Treating signed cookies as encrypted | Signing detects tampering; it does not conceal contents. |
| Committing `.env` files with secrets | Keep private files ignored and configure deployment secrets securely. |
| Copying a restrictive CSP without testing | Configure nonce and allowed resources for the actual app, then test reports and pages. |
| Assuming authentication means a user owns every record | Check record-level authorization for each read and write. |

## 11. Practice exercises

### Exercise 1: Validate again

An input has `required`. Must an action still validate it?

**Answer:** Yes. The browser check can be bypassed; server code must validate untrusted input.

### Exercise 2: CORS and CSRF

Does enabling CORS automatically stop cross-site form submissions from reaching an endpoint?

**Answer:** No. CORS primarily governs browser script access to cross-origin responses. Use explicit CSRF protections and cookie settings.

### Exercise 3: React escaping

What is safer for a user comment: `{comment}` in JSX or `dangerouslySetInnerHTML` with the raw comment?

**Answer:** `{comment}`. React escapes text by default; raw HTML insertion can execute attacker-controlled markup.

### Exercise 4: Signed cookie

Does signing a cookie make its content secret from the browser user?

**Answer:** No. Signing helps detect tampering, but does not encrypt the contents.

### Exercise 5: Client secret

Where should a private service API key live?

**Answer:** In protected server-side environment configuration or a secret manager, never in client code or route data.

## 12. Challenges with solutions

### Challenge A: Review an unsafe action

Find two problems in this example:

```ts
export async function action({ request }: Route.ActionArgs) {
  const form = await request.formData();
  const html = form.get("comment");
  await saveComment(html);
  return { html };
}
```

**Example answer:** It does not check that `comment` is a string or enforce length/content limits. It returns raw user content that could become unsafe if rendered as HTML. It also shows no authentication, authorization, or abuse controls. The action should validate the value, check permission, store it safely, and render it as text or sanitize it with a reviewed allowlist if HTML is a real requirement.

### Challenge B: Review a cookie

An authentication cookie is configured with `httpOnly: false` and `secure: false` in a production HTTPS app. What should you review?

**Answer:** Use `httpOnly: true` to prevent ordinary scripts from reading it and `secure: true` so it is sent only over HTTPS. Also choose a suitable `sameSite`, scope, expiration, signing/session strategy, and ensure the site uses HTTPS.

### Challenge C: Keep an API key private

The browser needs data from a vendor API that requires a private key. Where should the request happen?

**Answer:** On a trusted server route loader/action or backend API that reads the key from protected server configuration. Return only the required safe data to the browser.

## Chapter recap

- Validate all untrusted input on the server.
- CSRF takes advantage of cookies being attached to matching requests; use appropriate cookie and request protections.
- CORS is not a general CSRF defense.
- React escapes ordinary text, but raw HTML insertion requires careful sanitization.
- Keep session secrets, database credentials, and private API keys on the server.
- Use secure cookie settings and keep dependencies patched.
- Authentication, authorization, safe output, and request protections work together as layers.

## Further reading

- [React Router Security](https://reactrouter.com/how-to/security)
- [Sessions and Cookies](https://reactrouter.com/explanation/sessions-and-cookies)
- [Server-Only Modules](https://reactrouter.com/api/framework-conventions/server-modules)
- [Form Validation](https://reactrouter.com/how-to/form-validation)
- [OWASP Cross-Site Request Forgery Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)
- [OWASP Cross-Site Scripting Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)

## What's next

Chapter 044 introduces tests for routes, loaders, actions, and user-facing components.
