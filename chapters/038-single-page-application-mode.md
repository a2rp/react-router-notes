# Chapter 038: Single Page Application Mode

## What you will learn

React Router Framework Mode can build a client-rendered Single Page Application (SPA). In this setup, a static host serves the app's HTML and assets, and React Router handles in-app navigation in the browser.

This chapter explains:

- What SPA Mode changes in Framework Mode.
- How to enable it with `ssr: false`.
- Why the root route is still rendered at build time.
- How route data and mutations work without runtime server loaders.
- Why static hosts need a route fallback.
- When SPA Mode is a good fit and when it is not.

## 1. What is an SPA?

A Single Page Application loads a document and then updates the displayed page in the browser as the user navigates. Instead of requesting a new HTML document for every internal link, client-side JavaScript matches the URL, loads the needed route code or data, and changes the rendered UI.

This does not mean that the app has no server anywhere. A SPA can call a separate API server for data, and its static files still come from a web host or CDN. The term describes how page navigation and rendering work in the frontend.

## 2. Enable Framework Mode SPA Mode

Framework Mode uses server rendering by default. To disable **runtime** server-side rendering, configure `react-router.config.ts`:

```ts
import type { Config } from "@react-router/dev/config";

export default {
  ssr: false,
} satisfies Config;
```

Then run the production build using your project's script, commonly:

```bash
npm run build
```

In SPA Mode, the build produces a client application and an `index.html` shell that can be served as a static site. The app still uses Framework Mode route modules, route configuration, and client-side navigation.

## 3. Important: the root is rendered during the build

Setting `ssr: false` disables runtime document rendering. React Router still renders the root route during the build to create `index.html`. This gives the HTML shell meaningful content instead of only an empty mounting element.

Because that root render happens in a build environment, it must be safe without browser globals. Do not read `window`, `document`, or `localStorage` during the root component's initial render. Use an effect, an event handler, or client-side route data after the app starts. Chapter 037 explains this environment boundary in detail.

The root route can have a `HydrateFallback` component to show a loading shell while the application hydrates:

```tsx
import { Outlet } from "react-router";

export function HydrateFallback() {
  return (
    <main>
      <h1>Task Board</h1>
      <p role="status">Loading the application…</p>
    </main>
  );
}

export default function Root() {
  return <Outlet />;
}
```

The fallback is part of the root HTML produced at build time. Keep it lightweight and useful; a visitor may see it while the browser downloads and starts the client app.

## 4. Data loading in SPA Mode

In SPA Mode, there is no runtime React Router server executing route `loader` functions for each page request. For route-specific data at runtime, use `clientLoader` to call a browser-accessible API:

```tsx
import type { Route } from "./+types/projects";

export async function clientLoader() {
  const response = await fetch("/api/projects");

  if (!response.ok) {
    throw new Response("Could not load projects", {
      status: response.status,
    });
  }

  return { projects: await response.json() };
}

export default function ProjectsPage({
  loaderData,
}: Route.ComponentProps) {
  return (
    <ul>
      {loaderData.projects.map((project) => (
        <li key={project.id}>{project.name}</li>
      ))}
    </ul>
  );
}
```

The API may live on the same origin or a different service. If it is on another origin, configure the API's CORS policy and authentication correctly. The browser must be able to reach it, and the API must perform its own authorization checks.

### The root loader exception

The root route can export a `loader` in SPA Mode, but it runs at **build time** to help generate the HTML shell. It is not a request-time server loader for each visitor. Use it for stable build-time information such as a public version label. Do not use it for per-user data that must be fetched after sign-in.

Ordinary route-specific runtime data should use `clientLoader`, unless those routes are explicitly pre-rendered as part of the build. Chapter 039 covers pre-rendering.

## 5. Mutations in SPA Mode

Use `clientAction` when a Framework Mode SPA submits a mutation through the browser. The action can call an API and return safe feedback:

```ts
import type { Route } from "./+types/projects.new";

export async function clientAction({ request }: Route.ClientActionArgs) {
  const formData = await request.formData();
  const nameValue = formData.get("name");

  if (typeof nameValue !== "string" || !nameValue.trim()) {
    return { error: "Enter a project name." };
  }

  const response = await fetch("/api/projects", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ name: nameValue.trim() }),
  });

  if (!response.ok) {
    return { error: "The project could not be saved." };
  }

  return { ok: true };
}
```

The API—not the client action—must validate the request, authenticate the user, and authorize the change. JavaScript sent to a browser is visible and can be modified. Never embed a private API key in a client action.

After successful mutations, React Router can revalidate client route data. A `clientLoader` can request the updated list from the API so the page reflects the server's current state.

## 6. Static hosting needs a fallback

A static host knows how to return files. If someone visits `/projects/42` directly, the host may search for a physical file at that path and return a 404. A client router cannot render the route until the app's HTML and JavaScript load.

Configure the host to serve the built `index.html` for application routes that do not match a real file. Many hosts call this a **rewrite** or **SPA fallback**. An example rule used by some static hosts is:

```text
/*    /index.html   200
```

Host configuration syntax differs. Use the instructions for your chosen platform. Confirm both cases work:

1. Navigate to a route by clicking a link inside the running app.
2. Paste that same route URL into a new browser tab and reload.

If internal navigation works but direct reload returns a host 404, the fallback is likely missing or misconfigured.

## 7. What you gain and what you must provide

| SPA Mode gives you | Your application or host must provide |
| --- | --- |
| Browser-side route matching and navigation | A static host or CDN for the built client files |
| Framework route modules and generated types | A separate API for private database-backed data |
| Build-time root HTML and an optional hydration fallback | A rewrite/fallback to `index.html` for valid client routes |
| Client loaders and client actions | API authentication, authorization, validation, and CORS as needed |
| No runtime React Router document server | Any backend services the app requires |

SPA Mode can simplify hosting, but it does not remove backend security and data responsibilities.

## 8. When SPA Mode is a good fit

SPA Mode can be a good fit when:

- The app is mostly an authenticated dashboard or interactive tool.
- A separate API already owns data and authorization.
- Static hosting is a good match for the deployment environment.
- The team is comfortable fetching route data from the browser.

Consider server rendering or pre-rendering when the app needs request-time server data, useful HTML for many public pages, or server-only integrations closely tied to routes. A hybrid strategy may also fit: pre-render public pages and serve an API for private interactions. Chapter 039 compares pre-rendering and SEO concerns.

## 9. Common mistakes

| Mistake | Better approach |
| --- | --- |
| Assuming `ssr: false` means the root never runs outside a browser | The root route is rendered during build to produce `index.html`. |
| Putting per-user information in a root loader | In SPA Mode, that loader runs at build time; load user data through a runtime API and client loader. |
| Using a server `loader` on every SPA route | Use `clientLoader` for runtime route data, unless a path is pre-rendered. |
| Putting private API credentials in `clientAction` | Keep secrets on the API server and authorize every request there. |
| Testing only internal navigation | Also reload and directly open nested route URLs. |
| Forgetting a host fallback | Rewrite valid application paths to the built `index.html`. |
| Expecting static hosting to run route actions | Static hosting serves files; use client actions that call an API or choose a server deployment. |
| Reading `window` during the root's initial render | Use an effect or client-only behavior after the browser starts. |

## 10. Practice exercises

### Exercise 1: Enable SPA Mode

Which setting disables runtime SSR in Framework Mode?

**Answer:** Set `ssr: false` in `react-router.config.ts`.

### Exercise 2: Root route timing

When does the root route still render after setting `ssr: false`?

**Answer:** During the build, to generate the SPA's `index.html` shell.

### Exercise 3: Runtime API data

Which route export should normally fetch per-visit data in SPA Mode?

**Answer:** A `clientLoader`, usually calling a browser-accessible API.

### Exercise 4: Direct URL reload

Internal links work, but refreshing `/settings/profile` gives a host 404. What should you inspect?

**Answer:** The static host's rewrite or SPA fallback rule that should serve `index.html` for valid app routes.

### Exercise 5: Protect a write

Where must authorization for a `clientAction` request be enforced?

**Answer:** On the trusted API/server that receives the request. Client code cannot be trusted to enforce permissions.

## 11. Challenges with solutions

### Challenge A: Configure a project for SPA output

Write a minimal React Router config that disables runtime SSR.

**Solution:**

```ts
import type { Config } from "@react-router/dev/config";

export default {
  ssr: false,
} satisfies Config;
```

Then run the template's production build and deploy its client output with a fallback to `index.html`.

### Challenge B: Plan data for an account dashboard

Your dashboard is a static SPA, but its data is private and stored in a database. Describe the request flow.

**Example answer:** The route's `clientLoader` requests `/api/dashboard`. The API verifies the user's session, checks authorization, reads the database, and returns only permitted fields. The client loader displays the response but contains no database credentials or secret API keys.

### Challenge C: Diagnose a browser-global build failure

The SPA build fails because `window` is undefined in `app/root.tsx`. What is the underlying reason and a suitable fix?

**Answer:** React Router renders the root route during the build even in SPA Mode. Move the browser access into a `useEffect`, event handler, or client-side loader so the initial root render is safe in the build environment.

## Chapter recap

- Framework Mode SPA output is enabled with `ssr: false`.
- The root route still renders during the build to create `index.html`.
- Use client loaders and client actions for runtime route data and mutations in a static SPA.
- Backend APIs remain responsible for validation, authentication, and authorization.
- Configure the static host to serve `index.html` for valid application routes.
- Test both client navigation and direct URL reloads.

## Further reading

- [Single Page App (SPA)](https://reactrouter.com/how-to/spa)
- [Rendering Strategies](https://reactrouter.com/start/framework/rendering)
- [Client Data](https://reactrouter.com/how-to/client-data)
- [Deploying React Router](https://reactrouter.com/start/framework/deploying)

## What's next

Chapter 039 covers static pre-rendering, choosing paths to generate at build time, and what those choices mean for public pages and SEO.
