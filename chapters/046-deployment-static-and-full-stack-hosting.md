# Chapter 046: Deployment, Static Hosting, and Full-Stack Hosting

## What you will learn

Deployment means taking a tested production build and making it available to real users. React Router Framework Mode can run as a static client app or as a full-stack app with a runtime server. The build output and hosting requirements depend on that choice.

By the end, you will be able to:

- Compare static hosting with full-stack hosting.
- Identify the kind of files each deployment needs.
- Understand the role of server rendering, SPA fallback, and pre-rendering.
- Configure environment variables and secrets for production.
- Create a deployment checklist and diagnose common failures.

## 1. First choose what must run in production

Before choosing a host, ask what the deployed application needs to do:

- Does it need server loaders to access a private database on each request?
- Do actions write data to a database?
- Does it need server-side rendering for each request?
- Are all routes static, pre-rendered, or client-only?
- Is there already a separate backend API?

Your answers determine whether a static file server is enough or whether a runtime server is required.

## 2. Static hosting

Static hosting serves built files such as HTML, JavaScript, CSS, images, and pre-rendered pages. It does not execute React Router server loaders or actions at request time.

A common static deployment uses Framework Mode SPA output (`ssr: false`) or pre-rendered pages. The deployed files usually come from `build/client`, but check the actual output and template instructions for your project.

Static hosting is a good fit when:

- The app is a client-rendered SPA.
- Public pages are pre-rendered at build time.
- A separate API handles runtime data and mutations.
- Your app does not need a React Router server for each request.

If you deploy an SPA, configure the host to serve the built `index.html` for valid application paths that do not match a real file. Otherwise, in-app navigation can work while a direct visit to `/settings` returns a host-level 404.

## 3. Full-stack hosting

Full-stack hosting runs the built server application as well as serving client assets. It is needed when the app uses runtime server rendering, server loaders/actions, server middleware, or private server resources.

The production build may include:

```text
build/
├── client/   # browser assets, static files, pre-rendered documents
└── server/   # server-side application bundle (when the setup uses one)
```

The exact output depends on rendering strategy, adapter, and template. A full-stack host must support the runtime expected by the chosen adapter, such as Node.js or a platform-specific runtime. Follow that adapter's deployment guide rather than copying commands from a different host.

## 4. Build and start commands

Use the scripts generated for your project. A typical production workflow is:

```bash
npm ci
npm run typecheck
npm run build
npm run start
```

Not every project has every script, and `npm run start` may require a specific server adapter. Read `package.json` and the template README. Do not assume that `npm run dev` is a production command.

Before deployment, inspect the build output for errors. For a full-stack app, run the production start command locally if the template supports it. For a static app, test the built client directory using a static server configured like the intended host.

## 5. Set production environment variables

Production credentials belong in the hosting platform's protected environment or secret settings. Common examples include:

```text
DATABASE_URL=...            # server-side only
SESSION_SECRET=...          # server-side only
PUBLIC_API_BASE_URL=...     # may be public if it contains no credential
```

The names shown are examples. Use the names your application expects. Never commit real secrets into `.env`, source code, build logs, or README examples. A value compiled into browser JavaScript is public regardless of its environment-variable name.

Validate required configuration at server startup so a missing secret produces a clear error instead of a partially working app. Configure a different secret and database for staging and production, and rotate credentials according to the service's process.

## 6. Rendering strategy changes the host requirements

| Strategy | What the host must do |
| --- | --- |
| SSR | Run the server app for document requests and serve client assets. |
| SPA Mode | Serve the client build and rewrite valid app routes to the SPA HTML fallback. |
| Static pre-rendering with SSR | Serve generated files and use a runtime server for routes not pre-rendered or requests that need runtime behavior. |
| Static pre-rendering with `ssr: false` | Serve generated documents plus the appropriate SPA fallback for remaining client routes; there is no runtime React Router server for actions. |

Check the rendered path behavior, not just the first page. Pre-rendered pages, `.data` requests, assets, and SPA fallbacks can have different host routing rules.

## 7. Database and migrations

If the production server uses a database, deployment must ensure:

- The database is reachable from the runtime.
- Credentials are present only in the server environment.
- Schema migrations are run in a planned, repeatable way.
- The app handles temporary database failures safely.
- Backup and restore procedures exist for important data.

Do not run destructive schema changes as an unreviewed side effect of every server startup. Use the migration approach recommended by your database toolkit and hosting platform.

## 8. Static paths, direct routes, and assets

Test URLs as a visitor will use them:

1. Open the root page.
2. Navigate through links to a nested route.
3. Copy that nested URL into a new browser tab.
4. Refresh the nested route.
5. Open an unknown route and verify your app's not-found behavior.
6. Inspect the browser network panel for missing JavaScript, CSS, images, or data requests.

If the host returns a 404 before the app loads, configure its fallback. If the app loads but cannot find data, inspect API URLs, environment settings, authentication cookies, CORS, and server logs.

## 9. Production checks after deployment

After publishing a new build:

- Check that the homepage and important nested routes load.
- Test sign-in and sign-out using a test account.
- Submit a form that reads or changes data.
- Check that unauthorized users cannot read protected content.
- Inspect browser and server logs for errors.
- Confirm metadata and assets load as expected.
- Verify HTTPS and cookie security settings.
- Check a deployment rollback path and data migration compatibility.

Use a staging environment for changes that affect database schema, sessions, authentication, or production data handling.

## 10. Common deployment failures

| Symptom | Likely area to inspect |
| --- | --- |
| Valid nested SPA route returns a host 404 on refresh | Static-host rewrite or SPA fallback. |
| Build passes but server startup fails | Runtime/adapter mismatch, missing server dependency, or bad start script. |
| Login works locally but not over production HTTPS | Cookie `secure`, domain, `sameSite`, proxy, or host configuration. |
| Server says a secret is missing | Production environment variable name or value is not configured. |
| Page renders but API requests fail | API origin, CORS, authentication, or network configuration. |
| Public pages show stale content | Pre-rendered files need a rebuild or runtime data strategy. |
| CSS or images return 404 | Incorrect public path, asset output, or host routing. |
| One deployment works but another uses old assets | Cache/CDN invalidation or mismatched client/server build versions. |

Read the first useful server error and browser network failure. Avoid changing multiple host settings at once; deploy one diagnostic change and retest.

## 11. Common mistakes

| Mistake | Better approach |
| --- | --- |
| Deploying `build/server` to a static-only host | Use a runtime-capable host or choose static/SPA output. |
| Deploying only client files when runtime actions are required | Deploy the server bundle and its adapter/runtime too. |
| Serving SPA output without a fallback rewrite | Send valid client routes to the SPA HTML file. |
| Using the development server in production | Build and start with the production scripts or host adapter. |
| Committing credentials for a deployment to read | Configure protected environment variables in the host. |
| Assuming every host uses the same output paths | Follow your template and adapter documentation. |
| Testing only `/` | Test nested route reloads, forms, assets, and not-found behavior. |
| Changing the database schema without a migration plan | Apply reviewed, repeatable migrations with backup/rollback considerations. |

## 12. Practice exercises

### Exercise 1: Choose static or full-stack hosting

An app needs a private server loader to query a database on each request. Is a static file host alone enough?

**Answer:** No. It needs a runtime server or another backend API that can access the database securely.

### Exercise 2: SPA refresh failure

`/products/tea` works from an in-app link but returns 404 when refreshed. What should you check first?

**Answer:** The static host's rewrite or SPA fallback to the built `index.html`.

### Exercise 3: Keep a secret private

Where should `SESSION_SECRET` be configured for production?

**Answer:** In protected server-side environment or hosting secret settings, not in Git or client code.

### Exercise 4: Runtime actions

Can a static file server run a React Router server `action` when a visitor submits a form?

**Answer:** No. A static host serves files but does not execute runtime actions. Use an API/backend or full-stack host.

### Exercise 5: Start command

Should `npm run dev` usually be the production start command?

**Answer:** No. It is for development. Use the project's production build and start commands or its deployment adapter.

## 13. Challenges with solutions

### Challenge A: Pick a deployment architecture

Your app has public documentation pages, a private dashboard, and a database. Suggest an architecture.

**Example answer:** Pre-render public documentation pages. Serve the private dashboard through a full-stack runtime server or static SPA backed by a protected API. Keep database access and secrets server-side, and ensure the dashboard's data requests enforce authentication and authorization.

### Challenge B: Write a deployment checklist

List five checks you would do before marking a release ready.

**Example answer:** Run type checking; build successfully; configure production secrets; test direct navigation and reload of nested routes; test a form mutation with a test user; verify server logs and HTTPS cookies. Any five concrete checks are acceptable.

### Challenge C: Diagnose an incomplete deployment

The root page loads, but forms fail with a network error. What would you inspect?

**Example answer:** Check whether the deployment includes a runtime server or the required API, inspect the browser network request URL and response, confirm host routing for data/action requests, verify environment variables and authentication cookies, and review server logs.

## Chapter recap

- Static hosting serves built files; full-stack hosting also runs server route code.
- Choose hosting based on loaders, actions, SSR, APIs, and pre-rendering needs.
- SPA deployments need a fallback for valid client-side routes.
- Production secrets belong in protected host configuration.
- Test nested paths, forms, authentication, assets, and error behavior after deployment.
- Follow the generated template and adapter instructions for exact build and start commands.

## Further reading

- [Deploying React Router](https://reactrouter.com/start/framework/deploying)
- [SPA Mode](https://reactrouter.com/how-to/spa)
- [Pre-Rendering](https://reactrouter.com/how-to/pre-rendering)
- [Rendering Strategies](https://reactrouter.com/start/framework/rendering)

## What's next

Chapter 047 covers performance, caching, and choosing when route data should be revalidated.
