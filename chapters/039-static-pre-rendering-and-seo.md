# Chapter 039: Static Pre-rendering and SEO

## What you will learn

Static pre-rendering creates HTML for selected routes during the production build. A host can serve that HTML as files instead of waiting for a server to render those pages for each request.

In this chapter, you will learn to:

- Explain what pre-rendering does and when it happens.
- Choose static paths or generate dynamic paths from content.
- Understand how loaders run during pre-rendering.
- Combine selected pre-rendered pages with a server or SPA fallback.
- Plan page metadata, content freshness, and SEO checks.

## 1. What pre-rendering means

In ordinary server rendering, a request arrives and the server renders the page at runtime. With pre-rendering, the build renders selected routes ahead of time and writes their HTML into the client build output.

```text
Build time: route + loader data -> HTML file (and navigation data)
Request time: host serves the already-generated file
```

Pre-rendering can make known pages fast to serve and gives static hosts HTML to return before client JavaScript starts. It is useful for content pages whose paths can be listed at build time, such as an About page, documentation page, or published blog post.

Pre-rendering does not automatically guarantee good search ranking. The page still needs useful content, correct titles and descriptions, crawlable links, an appropriate response and canonical strategy, and a host that serves the generated file correctly.

## 2. Configure paths to pre-render

In `react-router.config.ts`, set `prerender` to `true` to generate all static routes that React Router can determine from the route config:

```ts
import type { Config } from "@react-router/dev/config";

export default {
  prerender: true,
} satisfies Config;
```

This does not invent values for dynamic route parameters. If you have `/articles/:slug`, the build cannot guess every possible slug. Supply known paths:

```ts
import type { Config } from "@react-router/dev/config";

export default {
  prerender: [
    "/",
    "/about",
    "/articles/first-post",
    "/articles/router-basics",
  ],
} satisfies Config;
```

After running the production build, check its output and inspect the generated client directory to confirm the requested paths were created.

## 3. Generate paths from content

For a blog, product catalog, or documentation site, generate paths from your content source:

```ts
import type { Config } from "@react-router/dev/config";
import { getPublishedArticleSlugs } from "./app/models/articles.server";

export default {
  async prerender({ getStaticPaths }) {
    const slugs = await getPublishedArticleSlugs();

    return [
      ...getStaticPaths(),
      ...slugs.map((slug) => `/articles/${slug}`),
    ];
  },
} satisfies Config;
```

`getStaticPaths()` includes static paths from the route configuration. The example adds dynamic article URLs. The database or CMS must be reachable during the build, and the path generator should return only valid, publishable routes.

This means the build is now dependent on the content source. Decide what should happen if the CMS is unavailable, and keep build credentials protected. Do not include secrets in generated client files.

## 4. Loaders run at build time for pre-rendered pages

The routes for each selected path use their regular route loaders during the build. For a route `/articles/:slug`, the loader can load article content using the slug parameter, and React Router renders that data into the generated document.

```tsx
import type { Route } from "./+types/articles.$slug";
import { getPublishedArticle } from "../models/articles.server";

export async function loader({ params }: Route.LoaderArgs) {
  const article = await getPublishedArticle(params.slug);
  if (!article) throw new Response("Article not found", { status: 404 });
  return { article };
}

export default function ArticlePage({ loaderData }: Route.ComponentProps) {
  return (
    <article>
      <h1>{loaderData.article.title}</h1>
      <p>{loaderData.article.summary}</p>
    </article>
  );
}
```

The loader's data is captured for the generated route at build time. If the article changes afterward, the generated file stays unchanged until the next build, unless the deployment strategy also has a runtime server that renders non-pre-rendered or refreshed routes.

## 5. Pre-render with a runtime server or static hosting

### Pre-render some pages and keep SSR

With SSR enabled (the default), pre-render selected routes for quick static responses, while a runtime server can still render routes that were not generated during the build. This is useful when public pages are known but user-specific or frequently changing pages need runtime data.

### Pre-render for a static host

With `ssr: false`, selected paths can be pre-rendered and other paths can use an SPA fallback. The static host serves the generated HTML for pre-rendered paths. Other application URLs must be directed to the SPA fallback so the browser router can render them.

When there is no runtime server, actions and response `headers` cannot run at request time. Use a backend API for mutations and dynamic data. For `ssr: false`, loader usage is limited to root/build behavior and pre-rendered paths; check the current rendering docs for exact constraints in your setup.

## 6. Static host fallback

A static host normally maps a URL to a file. If `/articles/new-post` has a generated HTML file, it can serve that file. If `/account` is not pre-rendered, the host needs to serve the SPA fallback so the client app can start and match the route.

The fallback filename depends on the build configuration. It may be `index.html` or, when the root itself is pre-rendered, a dedicated SPA fallback file. Configure the host to serve the fallback only for application routes that do not match real assets or generated files.

Test all of these after deployment:

1. Open a pre-rendered URL directly.
2. Open a non-pre-rendered client route directly, if the app has one.
3. Reload both URLs.
4. Follow links between pages.
5. Confirm JavaScript and CSS assets load successfully.

## 7. Pre-rendering and SEO

Pre-rendering can help a crawler receive readable HTML, but search visibility depends on more than rendering. For each public page:

- Put meaningful content in the HTML, not only in an empty shell.
- Set a unique, accurate page title and description.
- Use semantic headings and links.
- Use canonical URLs when duplicate paths could show the same content.
- Return or generate appropriate not-found behavior for removed content.
- Avoid putting private or personalized data into public build output.
- Keep generated pages current by rebuilding when content changes.

Inspect the actual built HTML for an article title or heading. A successful development view is not proof that the production artifact contains the expected metadata and content.

## 8. Build-time data and stale pages

The build captures a snapshot of data. Suppose a pre-rendered product price changes in the database after deployment. The HTML may continue showing the old price until another build publishes updated files. This is expected for static output.

Choose a strategy based on how often the data changes:

| Content | Possible strategy |
| --- | --- |
| Documentation or public articles updated occasionally | Pre-render and rebuild when publishing. |
| A large catalog with stable public descriptions | Pre-render selected or all known paths; rebuild on content updates. |
| A logged-in user's shopping cart | Fetch at runtime through a protected server or API. |
| A live inventory count | Load at runtime or refresh using an API; avoid relying on an old static snapshot. |

Pre-rendering is a performance and hosting choice, not a cache invalidation system by itself.

## 9. Common mistakes

| Mistake | Better approach |
| --- | --- |
| Expecting `prerender: true` to discover every `:slug` value | Provide dynamic paths explicitly or generate them from content. |
| Assuming loaders run on each visitor request for a static file | Pre-render loaders run during the build; generated data is a snapshot. |
| Shipping private user data in pre-rendered files | Only pre-render public data that is safe to serve to everyone. |
| Forgetting the SPA fallback for non-generated routes | Configure and test the host rewrite for valid client routes. |
| Assuming pre-rendering alone guarantees SEO | Check HTML content, metadata, links, status behavior, and crawlability. |
| Using build-time data for rapidly changing information | Fetch it at runtime or choose a server strategy. |
| Allowing a missing CMS connection to create incomplete output silently | Fail the build clearly or apply an intentional fallback policy. |
| Pre-rendering a path that no longer exists | Keep the path list current and handle not-found data deliberately. |

## 10. Practice exercises

### Exercise 1: Static path list

You want to pre-render `/`, `/about`, and `/contact`. Which `prerender` value is the clearest starting point?

**Answer:** An array: `prerender: ["/", "/about", "/contact"]`.

### Exercise 2: Dynamic URLs

Why does a route `/articles/:slug` need an explicit list of values for static pre-rendering?

**Answer:** The route pattern does not tell the build which article slugs exist. Provide concrete paths or generate them from the content source.

### Exercise 3: Build snapshot

If an article changes after the pre-rendered site is deployed, will its static HTML automatically update?

**Answer:** No. A new build and deployment are normally needed to update the generated file, unless the app also uses a runtime rendering strategy for that request.

### Exercise 4: Private dashboard

Should `/account` containing personal financial details be pre-rendered into public static files?

**Answer:** No. Private user-specific information should be protected and loaded through an authenticated runtime server or API.

### Exercise 5: Host returns 404

Why might `/about` work through an in-app link but fail when pasted directly into a static host?

**Answer:** The host may not have a file for `/about` and may lack the rewrite to serve the generated page or SPA fallback.

## 11. Challenges with solutions

### Challenge A: Pre-render a list of articles

Generate `/articles/<slug>` paths using a function that returns published slugs.

**One solution:**

```ts
import type { Config } from "@react-router/dev/config";
import { getPublishedArticleSlugs } from "./app/models/articles.server";

export default {
  async prerender({ getStaticPaths }) {
    const slugs = await getPublishedArticleSlugs();
    return [
      ...getStaticPaths(),
      ...slugs.map((slug) => `/articles/${encodeURIComponent(slug)}`),
    ];
  },
} satisfies Config;
```

Make sure the generated slug format matches the route and that the build process can safely access the content source.

### Challenge B: Pick a strategy for mixed content

A site has public help articles and private account pages. What is a reasonable split?

**Example answer:** Pre-render public help articles for fast static delivery. Keep private account routes on a runtime server or fetch their data from a protected API after authentication. Do not include private user data in build output.

### Challenge C: SEO verification

Write three checks you would perform on a generated article page.

**Example answer:** Inspect the built HTML for the article heading and content, confirm the document title and description are unique and accurate, and open the deployed URL directly to confirm the host returns the generated file rather than a 404.

## Chapter recap

- Pre-rendering generates selected route HTML at build time.
- Dynamic paths must be listed or generated from a content source.
- Route loaders run during the build for pre-rendered paths, so their data becomes a snapshot.
- SSR can handle paths not pre-rendered; static deployments need a fallback for other client routes.
- Do not put private or rapidly changing user data in public build output.
- Pre-rendering can help crawlers receive HTML, but SEO also depends on content, metadata, links, and correct hosting.

## Further reading

- [Pre-Rendering](https://reactrouter.com/how-to/pre-rendering)
- [Rendering Strategies](https://reactrouter.com/start/framework/rendering)
- [Single Page App Mode](https://reactrouter.com/how-to/spa)
- [Framework Data Loading](https://reactrouter.com/start/framework/data-loading)

## What's next

Chapter 040 covers route code splitting, lazy loading, and prefetching so users download route code when it is useful.
