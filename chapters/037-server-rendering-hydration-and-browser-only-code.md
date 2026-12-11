# Chapter 037: Server Rendering, Hydration, and Browser-Only Code

## What you will learn

React applications can render UI on a server and then become interactive in the browser. That handoff is called **hydration**. This chapter explains the basic sequence, why browser globals can cause errors during rendering, and how to separate server-only and client-only work.

By the end, you will be able to:

- Describe server rendering and hydration in plain language.
- Explain why `window`, `document`, and `localStorage` are not always available.
- Move browser-only work into an effect, event, or client loader.
- Use `.server` and `.client` module conventions appropriately.
- Recognize a hydration mismatch and common ways to prevent one.

## 1. What server rendering does

With server-side rendering (SSR), a server runs React code for the incoming page request and sends HTML to the browser. The browser can display that HTML before all client JavaScript is ready. React Router can run server loaders and render the matched route tree on the server.

The first page request often follows this path:

```text
browser requests URL -> server runs route data/rendering -> HTML response -> browser displays HTML
```

Server rendering can provide useful markup quickly and can help crawlers that read the HTML. It also means your initial render must be able to run in a server environment. The server does not have the browser's `window`, `document`, `localStorage`, or DOM.

## 2. What hydration does

After the browser receives the HTML, JavaScript loads. React hydrates the existing markup: it attaches event handling and makes the page interactive without replacing the whole document unnecessarily.

```text
server HTML -> browser paints page -> client JavaScript loads -> React hydrates -> interactions work
```

Hydration expects the initial browser render to match the HTML produced by the server. If the two render different text or structure, React may report a hydration mismatch and update the page unexpectedly.

## 3. Why browser globals can fail

This component reads `window` immediately while rendering:

```tsx
export default function ThemeName() {
  const theme = localStorage.getItem("theme");
  return <p>Theme: {theme}</p>;
}
```

During server rendering, `localStorage` does not exist, so the code can throw a `ReferenceError`. Checking `typeof window !== "undefined"` may avoid that exception, but it can still produce different initial output on the server and browser. For example, the server may render “Theme: light” and the browser may render “Theme: dark,” causing a hydration mismatch.

## 4. Run browser work after hydration

For many browser-only tasks, use a React effect. Effects run in the browser after the component is rendered, so the server and first browser render can begin with the same value:

```tsx
import { useEffect, useState } from "react";

export default function ThemeName() {
  const [theme, setTheme] = useState("light");

  useEffect(() => {
    const savedTheme = localStorage.getItem("theme");
    if (savedTheme) setTheme(savedTheme);
  }, []);

  return <p>Theme: {theme}</p>;
}
```

The server renders “Theme: light.” The browser initially renders that same text, then the effect reads storage and updates it. If the browser preference is important to the visual design, choose an initial strategy that avoids a jarring flash while keeping server and browser output consistent.

Event handlers are also browser-only moments:

```tsx
export default function CopyButton() {
  async function copyPageUrl() {
    await navigator.clipboard.writeText(window.location.href);
  }

  return <button onClick={copyPageUrl}>Copy page link</button>;
}
```

The `navigator` and `window` access happens after the user clicks. Handle browser permission failures and unsupported clipboard APIs in a real app.

## 5. Use `clientLoader` for route data that needs the browser

If browser-only data is part of route loading, use a Framework Mode `clientLoader` instead of reading browser globals in the component's render:

```ts
export async function clientLoader() {
  const selectedView = localStorage.getItem("view") ?? "list";
  return { selectedView };
}
```

If the route is server-rendered and this client loader must run during the initial hydration, set `clientLoader.hydrate = true as const` and provide a `HydrateFallback` as needed. If the browser loader runs only on later navigations, the first server render needs to have usable data without it. Chapter 033 introduced client loaders; this chapter focuses on why they exist.

Do not put authentication secrets in a client loader. Browser code and browser responses are visible to the user.

## 6. Server-only modules

Database clients, filesystem access, and private credentials belong in server-only code. React Router supports `.server` file or directory conventions that keep server modules out of client bundles.

```ts
// app/models/users.server.ts
import { database } from "./database.server";

export async function getPublicUser(id: string) {
  const user = await database.user.findUnique({ where: { id } });
  if (!user) return null;

  return { id: user.id, displayName: user.displayName };
}
```

Use this module from a server `loader` or `action`, and return only the information needed in the browser. A `.server` filename is not a substitute for protecting the data you return.

## 7. Client-only modules

A `.client` filename or `.client` directory can keep a browser-dependent module out of the server bundle:

```ts
// app/feature-detection.client.ts
export const supportsShare = "share" in navigator;
```

Exports from a client-only module are `undefined` on the server. Therefore, use them only in effects, browser event handlers, or other code that runs in the client. Do not read the export to decide the server's initial HTML.

For example:

```tsx
import { useEffect, useState } from "react";
import { supportsShare } from "../feature-detection.client";

export function ShareButton() {
  const [ready, setReady] = useState(false);

  useEffect(() => {
    setReady(true);
  }, []);

  if (!ready || !supportsShare) return null;

  return <button onClick={() => navigator.share({ title: "Notes" })}>Share</button>;
}
```

This example is simplified; real sharing code should handle rejected promises and browser support. The important part is delaying the client-only value until after hydration.

## 8. SPA mode still has a build-time render

Disabling runtime SSR does not mean React code never runs outside the browser. In React Router SPA Mode, the build still renders the root route to create the HTML document shell. Therefore, code in the initial render should not assume browser globals exist just because `ssr: false` is configured.

Use effects, event handlers, or client loaders for browser-only behavior. If a page must access the DOM immediately, restructure the component so the access happens after the browser has mounted it.

## 9. Hydration mismatch checklist

If you see a hydration warning, compare what the server rendered with what the browser rendered first. Common causes include:

- Reading local storage or current time during render.
- Generating random values during render.
- Rendering different markup based on `window` on the first pass.
- Invalid HTML nesting that the browser repairs differently.
- Server and browser receiving different initial data.
- Locale-dependent date or number formatting that differs by environment.

Use a stable initial render, then update client-specific values in an effect or loader. Avoid suppressing a warning until you understand why the output differs.

## 10. Common mistakes

| Mistake | Better approach |
| --- | --- |
| Reading `window` at module scope | Move browser access into an effect, event handler, or client-only path. |
| Calling `localStorage` during SSR render | Load it after mount or in a client loader. |
| Assuming SPA Mode never renders on the server or build machine | Its root route is still rendered at build time to create the HTML shell. |
| Returning a secret from a server loader | Keep credentials on the server and return only safe display data. |
| Using `.client` exports in initial server markup | Client-only exports are unavailable on the server; use them after hydration. |
| Reading current time or random values to build initial UI | Provide a stable value to server and browser, then update if needed. |
| Ignoring every hydration warning | Find and fix the mismatch so the server and initial browser output agree. |

## 11. Practice exercises

### Exercise 1: Server or browser?

Does a Node.js server normally have the browser's `window` object?

**Answer:** No. `window` is provided by a browser environment, not a normal Node.js server.

### Exercise 2: Hydration order

What happens first: React hydrates the HTML or the browser receives the server HTML?

**Answer:** The browser receives and displays the HTML first; client JavaScript then hydrates it.

### Exercise 3: Local storage

Where is a safe place to read `localStorage` for an enhancement after a page renders?

**Answer:** In a client-side `useEffect`, an event handler, or an appropriate `clientLoader`—not during a server-rendered component's initial render.

### Exercise 4: Server data

Where should a private database credential be used?

**Answer:** In server-only code, such as a `.server` module used from a server loader or action. It must not be returned to the browser.

### Exercise 5: SPA build

Can initial render code in SPA Mode assume that `window` exists?

**Answer:** No. The build renders the root route to create the HTML shell, so initial render code should be safe outside a browser.

## 12. Challenges with solutions

### Challenge A: Fix a browser-global error

This route throws during server rendering:

```tsx
export default function Width() {
  return <p>{window.innerWidth}</p>;
}
```

Change it so the initial server and browser render match.

**One solution:**

```tsx
import { useEffect, useState } from "react";

export default function Width() {
  const [width, setWidth] = useState<number | null>(null);

  useEffect(() => {
    setWidth(window.innerWidth);
  }, []);

  return <p>{width === null ? "Loading width…" : `Width: ${width}px`}</p>;
}
```

Both server and initial browser rendering show the same placeholder. The effect reads the browser width after hydration.

### Challenge B: Separate secret access

A route component imports a database client and reads a user's private email. How should you reorganize it?

**Example answer:** Move the database client and lookup into a server-only module. Call it from the route's server `loader`, check the current user's authorization, and return only the email if the viewer is allowed to see it. Keep database credentials out of the client bundle.

### Challenge C: Investigate a hydration warning

The server renders `Today is Monday`, while the browser initially renders `Today is Tuesday`. Name two likely causes and a general fix.

**Answer:** The server and browser may be in different time zones or the code may read the current date independently during render. Provide a stable initial value used for both renders, then update client-specific time after hydration if necessary.

## Chapter recap

- SSR creates HTML on the server; hydration attaches client-side React behavior to that HTML.
- The initial browser render should match the server markup.
- Browser globals such as `window`, `document`, and `localStorage` are not available during a typical server render or build-time root render.
- Move browser-only work into effects, event handlers, or `clientLoader`.
- Use `.server` modules for private server resources and `.client` modules for browser-dependent libraries.
- SPA Mode still renders the root route at build time, so initial render code must be environment-safe.

## Further reading

- [Rendering Strategies](https://reactrouter.com/start/framework/rendering)
- [Client Modules](https://reactrouter.com/api/framework-conventions/client-modules)
- [Server Modules](https://reactrouter.com/api/framework-conventions/server-modules)
- [Client Data](https://reactrouter.com/how-to/client-data)
- [Client Entry](https://reactrouter.com/api/framework-conventions/entry.client.tsx)

## What's next

Chapter 038 focuses on Single Page Application Mode and its route-data and hosting constraints.
