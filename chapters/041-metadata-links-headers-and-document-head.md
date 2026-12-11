# Chapter 041: Metadata, Links, Headers, and the Document Head

## What you will learn

Each route may need its own browser tab title, search description, stylesheet, icon, preload, or HTTP response headers. React Router route modules can contribute some of this information to the document and response.

By the end, you will be able to:

- Explain the difference between document metadata and HTTP headers.
- Set a route title and description.
- Add stylesheet or other `<link>` elements through the route `links` export.
- Understand the root document components `<Meta />` and `<Links />`.
- Set response headers carefully and test the built result.

## 1. The document head and HTTP response are different

The HTML document has a `<head>` element. It can contain a page title, description, stylesheets, icons, and other document links. Browsers, search engines, and social platforms use some of this information.

An HTTP response also has headers, such as `Cache-Control` or `Content-Type`. These are sent with the network response and are not HTML tags inside `<head>`.

| Information | Example | Where it belongs |
| --- | --- | --- |
| Browser tab title | `Products | Acme` | HTML `<title>` or React Router metadata |
| Search description | A short page summary | HTML `<meta name="description">` |
| Stylesheet URL | `/assets/products.css` | HTML `<link rel="stylesheet">` |
| Cache policy | `public, max-age=300` | HTTP `Cache-Control` response header |
| Clickjacking policy | `frame-ancestors 'none'` | HTTP Content-Security-Policy response header |

Mixing these up causes confusing results. A meta description is not a security policy, and `Cache-Control` is not a `<meta>` tag.

## 2. The root route renders the document

In Framework Mode, `app/root.tsx` is the outer route and usually renders the document structure. Depending on the template and React version, it may look similar to:

```tsx
import { Links, Meta, Outlet, Scripts, ScrollRestoration } from "react-router";

export function Layout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <head>
        <meta charSet="utf-8" />
        <meta name="viewport" content="width=device-width, initial-scale=1" />
        <Meta />
        <Links />
      </head>
      <body>
        {children}
        <ScrollRestoration />
        <Scripts />
      </body>
    </html>
  );
}

export default function Root() {
  return <Outlet />;
}
```

This is an illustrative shape, not a replacement for the generated root file. Preserve your template's required document pieces. `<Outlet />` renders the matched child route. `<Meta />` and `<Links />` render route module metadata and link descriptors when your project uses those APIs.

## 3. Set page titles and descriptions

For React 19, current React Router documentation recommends React's built-in document metadata elements for many cases. A route can render a title and description:

```tsx
export default function AboutPage() {
  return (
    <main>
      <title>About | Acme Books</title>
      <meta
        name="description"
        content="Learn how Acme Books helps readers find their next book."
      />
      <h1>About Acme Books</h1>
      <p>We help readers discover books they will enjoy.</p>
    </main>
  );
}
```

React handles these metadata elements as document metadata and places them in the document head. Make titles and descriptions accurate to the route. Avoid using the same title for every product or article if each page has unique content.

### The route `meta` export

React Router also supports a `meta` route export, which is rendered by `<Meta />` in the root document:

```ts
export function meta() {
  return [
    { title: "About | Acme Books" },
    {
      name: "description",
      content: "Learn how Acme Books helps readers find their next book.",
    },
  ];
}
```

Choose the metadata pattern supported and recommended by your React version and project. Do not define conflicting titles with multiple approaches on the same route.

When using route `meta` exports, the descriptors from the last matching route are used. The array is replaced rather than automatically merged with every parent route's array. If a child page needs both site-wide and page-specific metadata, build the desired descriptors deliberately.

## 4. Add stylesheet and document links

The `links` export defines `<link>` elements for a route. In Framework Mode, a common stylesheet pattern uses Vite's `?url` import:

```tsx
import dashboardStyles from "./dashboard.css?url";

export function links() {
  return [
    { rel: "stylesheet", href: dashboardStyles },
  ];
}
```

The root's `<Links />` component renders the link descriptors from the matched routes. React Router can then include route-specific assets when that route is active.

The `links` export can describe other useful links too, such as an icon or a preload:

```ts
export function links() {
  return [
    { rel: "icon", href: "/favicon.png", type: "image/png" },
    { rel: "preload", href: "/images/banner.webp", as: "image" },
  ];
}
```

Preload only assets needed soon; preloading too much competes with more important downloads. For React 19, rendering a stylesheet `<link>` directly in a component can also be an option. Use one consistent styling pattern in a route and follow the project's Vite setup.

## 5. Set response headers

A route module can export `headers()` to define HTTP response headers during server rendering:

```ts
export function headers() {
  return {
    "Cache-Control": "public, max-age=300, s-maxage=3600",
  };
}
```

This example is only suitable for content that is genuinely public and safe to cache. Do not put private account responses in a shared public cache. Cache policy should reflect how often data changes and whether it is personalized.

Some headers depend on loader or action responses. Those functions can also return or throw response data with headers where appropriate. Header behavior can involve parent and child route responses, so verify the final network response rather than assuming one route's return object is the only source.

Security headers such as Content-Security-Policy should be based on the application's script, style, image, and embedding requirements. A restrictive policy can break resources if configured without testing. Chapter 043 covers security topics separately.

## 6. SEO basics for route metadata

Metadata helps describe a page, but it does not replace useful page content. For a public article route:

- Use a clear, accurate title that identifies the article.
- Write a concise description that matches the content.
- Render the actual article text in the HTML when using SSR or pre-rendering.
- Use meaningful headings and links.
- Add canonical and social metadata when the project needs them.
- Ensure the final deployed URL is accessible and not accidentally blocked.

Inspect the rendered document or built HTML. A title visible in your React component source is not enough if the root document or metadata setup is incorrect.

## 7. Test the final document and response

For each route, verify both the document and network response:

1. Open the route and inspect the browser tab title.
2. Inspect the DOM's `<head>` for description and stylesheet links.
3. In developer tools, inspect the document response headers.
4. Run a production build and check the generated page if using pre-rendering.
5. Navigate between two routes and confirm route-specific metadata updates.
6. Check that public pages do not leak private data or receive unsafe shared cache headers.

Different rendering strategies create the document at different times. SSR creates HTML per request; pre-rendering writes HTML during a build; SPA Mode builds a root shell. Verify the strategy your deployment actually uses.

## 8. Common mistakes

| Mistake | Better approach |
| --- | --- |
| Placing `Cache-Control` inside a `<meta>` tag | Set it as an HTTP response header. |
| Forgetting `<Links />` when using the route `links` export | Render `<Links />` inside the document `<head>`. |
| Forgetting `<Meta />` when relying on route `meta` exports | Render `<Meta />` inside the document `<head>`. |
| Reusing one generic title across every public route | Provide accurate route-specific title and description values. |
| Assuming parent and child `meta` arrays merge automatically | Build the complete descriptor list you intend; the last matched route replaces the earlier array. |
| Marking personalized data `public` in cache headers | Use an appropriate private/no-store policy for personal responses. |
| Preloading every image | Preload only resources needed early; excess preloads compete for bandwidth. |
| Checking only development output | Verify the final response and production build for the deployed rendering strategy. |

## 9. Practice exercises

### Exercise 1: Document or response?

Does `<meta name="description">` belong to an HTTP response header or the HTML document head?

**Answer:** It belongs to the HTML document head.

### Exercise 2: Cache policy

Where should `Cache-Control` be set?

**Answer:** As an HTTP response header, for example through a route `headers` export or an appropriate response from the route data function.

### Exercise 3: Render route links

Which component renders descriptors from route `links` exports?

**Answer:** `<Links />`, rendered inside the root document's `<head>`.

### Exercise 4: Metadata arrays

Do route `meta` descriptor arrays automatically merge from parent and child routes?

**Answer:** No. The last matched route's metadata array is used, so include the descriptors that page needs.

### Exercise 5: Shared caching

Should a personalized account page use `Cache-Control: public` without careful review?

**Answer:** No. Shared caches could serve one user's response to another. Choose a private, non-cacheable, or carefully partitioned policy appropriate to the data.

## 10. Challenges with solutions

### Challenge A: Create article metadata

Add a title and description to an article page.

**One solution using React 19 metadata elements:**

```tsx
import type { Route } from "./+types/articles.$slug";

export default function ArticlePage({ loaderData }: Route.ComponentProps) {
  const article = loaderData.article;

  return (
    <article>
      <title>{article.title} | Acme Journal</title>
      <meta name="description" content={article.summary} />
      <h1>{article.title}</h1>
      <p>{article.summary}</p>
      <div>{article.body}</div>
    </article>
  );
}
```

The title and summary should be real content for that article, not user-controlled HTML inserted without escaping.

### Challenge B: Add a route stylesheet

Use `links` to include `reports.css` only for the reports route.

**One solution:**

```tsx
import reportsStyles from "./reports.css?url";

export function links() {
  return [{ rel: "stylesheet", href: reportsStyles }];
}
```

The root document must render `<Links />` for this route export to contribute to the head.

### Challenge C: Review a cache header

A loader returns a user's private billing address. Someone suggests `Cache-Control: public, max-age=3600`. What should you do?

**Answer:** Do not mark personalized data as publicly cacheable without a strong, deliberate design that prevents cross-user leakage. Use a private or non-cacheable policy appropriate to the app, and verify the actual response headers.

## Chapter recap

- The HTML document head and HTTP response headers are different layers.
- React 19 metadata elements can provide route titles and descriptions; React Router also supports a `meta` export.
- Route `links` exports describe stylesheet, icon, and preload links rendered by root `<Links />`.
- Route `headers` exports control response headers in server rendering.
- Metadata helps describe real content but does not replace useful, accessible page content.
- Test the rendered document and actual response headers for the deployment strategy.

## Further reading

- [Route Module API](https://reactrouter.com/start/framework/route-module)
- [Meta Tags and SEO](https://reactrouter.com/how-to/meta)
- [HTTP Headers](https://reactrouter.com/how-to/headers)
- [Styling in React Router](https://reactrouter.com/explanation/styling)
- [Root Route](https://reactrouter.com/api/framework-conventions/root.tsx)

## What's next

Chapter 042 focuses on authentication, sessions, and protecting user-specific route data.
