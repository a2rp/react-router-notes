# Chapter 030: Vite Configuration and Development Workflow

## What you will learn

Framework Mode uses Vite to run the development server and build the application. This chapter explains the small amount of configuration you will see most often, what the common commands do, how hot updates help during development, and how to diagnose a few common problems.

You will learn to:

- Recognize the React Router Vite plugin in `vite.config.ts`.
- Understand the purpose of `package.json` scripts.
- Run, stop, and troubleshoot a development server.
- Build the app and distinguish a production build from local development.
- Make safe, small configuration changes.

## 1. Why Vite is involved

Vite is the development and build tool used by React Router Framework Mode. It watches your source files during development, serves the app locally, and prepares optimized output when you create a production build. The React Router plugin lets Vite understand Framework Mode route modules and build steps.

Most learners should begin with the generated project. It already contains a compatible set of packages, configuration, and scripts. You do not need to hand-build the setup just to learn routes.

## 2. Read `vite.config.ts`

A simple React Router configuration often looks like this:

```ts
// vite.config.ts
import { reactRouter } from "@react-router/dev/vite";
import { defineConfig } from "vite";

export default defineConfig({
  plugins: [reactRouter()],
});
```

Read it from the outside in:

1. Import Vite's `defineConfig` helper.
2. Import the React Router Vite plugin.
3. Export a Vite configuration object.
4. Put `reactRouter()` in the `plugins` array.

The plugin connects Framework Mode to Vite. As the app grows, a project might add other Vite options, such as a development server port or a CSS plugin. Keep changes deliberate and consult the documentation for the Vite and plugin versions installed in your project.

### Adding a development server port

You can configure a different local port when needed:

```ts
import { reactRouter } from "@react-router/dev/vite";
import { defineConfig } from "vite";

export default defineConfig({
  plugins: [reactRouter()],
  server: {
    port: 5174,
  },
});
```

Restart the development server after changing its configuration. If the port is already in use, choose another available port or stop the other process. Some Vite configurations can automatically try a different port; read the actual address printed in the terminal instead of assuming a specific one.

## 3. Use the package scripts

Open `package.json` and find its `scripts` object. A generated app commonly has commands similar to:

```json
{
  "scripts": {
    "dev": "react-router dev",
    "build": "react-router build",
    "start": "react-router-serve ./build/server/index.js",
    "typecheck": "react-router typegen && tsc"
  }
}
```

The exact scripts depend on the starter template and installed packages. Treat your own `package.json` and README as authoritative.

| Command | Typical purpose |
| --- | --- |
| `npm run dev` | Start the local development server. |
| `npm run build` | Create production build output. |
| `npm run start` | Start a production server when the template provides one. |
| `npm run typecheck` | Generate route types and check TypeScript, if the script exists. |

`npm run` with no script name lists available scripts. When a script is missing, look at `package.json` before copying a command from a different project.

## 4. The normal edit-and-check loop

Use this simple cycle while learning:

1. Open a terminal at the project root (the folder containing `package.json`).
2. Run `npm install` after cloning or when dependencies have changed.
3. Run `npm run dev`.
4. Open the local URL printed by Vite.
5. Edit a route component and save it.
6. Check the browser and terminal for the result or an error.
7. Stop the server with `Ctrl+C` when you are done.

Vite's development workflow can refresh updated modules without rebuilding the entire app. React Router can also update route data when relevant files change. This fast feedback is useful, but it does not replace a production build or tests.

### Example: edit and verify a route

Suppose your project has `app/routes/home.tsx`:

```tsx
export default function Home() {
  return <h1>Welcome</h1>;
}
```

Change it to:

```tsx
export default function Home() {
  return <h1>Welcome to my recipe app</h1>;
}
```

Save the file. If the dev server is running, check that the browser displays the new heading. If not, check the terminal before changing unrelated files.

## 5. Development and production are different

The development server is for working locally. It favors fast feedback and useful diagnostics. It is not automatically the production deployment server.

A production build compiles the application for the selected rendering and hosting setup. Run the script supplied by the project, commonly:

```bash
npm run build
```

For an app configured with a server, the generated output may include browser assets and server code. For a static or SPA deployment, the output and host requirements are different. Follow the generated template's deployment instructions; Chapter 046 covers deployment choices.

Do not assume that the development server can be exposed as a permanent production server. Build and test the production output using the documented command for your template.

## 6. Environment variables at a glance

Environment variables let you configure an application without hard-coding environment-specific values. A server may read a database URL or private API key from its environment. Keep private values out of source control and out of browser-exposed variables.

For local development, a project may use a file such as `.env`. Check the starter's conventions and make sure private environment files are ignored by Git. A public client variable is not secret: anything embedded in browser code can be inspected by visitors.

```text
DATABASE_URL=postgres://user:password@localhost/app
PUBLIC_API_BASE_URL=https://api.example.test
```

The names and exposure rules depend on the server, build tool, and hosting adapter. Do not copy a prefix convention from another framework without checking your project. In this example, `DATABASE_URL` should remain server-only; a public API base URL may be safe to expose.

## 7. Common workflow problems

### The command says a package is missing

Make sure the terminal is in the project root and run:

```bash
npm install
```

If the error remains, check `package.json`, the lockfile, and the exact package name. Avoid randomly installing packages into a different directory.

### The port is already in use

Read the terminal output. Stop the other dev server if it belongs to you, or select another port in `vite.config.ts`. Do not kill an unknown process without checking what it is.

### The browser shows an old page

Check that you opened the URL printed by the current terminal, that the correct project is running, and that the edited file belongs to the matched route. Then inspect the terminal and browser console for errors.

### Type generation or type checking fails

Run the type generation/check script provided by the project. Fix the first meaningful error and rerun it. Generated route types can become stale after adding or renaming a route, so make sure the project's type-generation step has run.

### Build works locally but deployment fails

The target host may require a different runtime, environment variables, output directory, or adapter. Compare the host's configuration with the app's selected rendering strategy. Do not assume a static host can execute server-side loaders or actions.

## 8. Configuration habits that save time

- Change one setting at a time and write down why it changed.
- Keep configuration files in the project root unless the documentation says otherwise.
- Use the package manager and lockfile already present in the project.
- Read terminal messages; Vite often prints the actual local URL and the first build error.
- Do not put secrets in `vite.config.ts` if that configuration is bundled into browser code.
- Run the production build before deployment.
- Follow the generated starter README when its scripts differ from examples in a tutorial.

## 9. Practice exercises

### Exercise 1: Find the plugin

In which file will you usually find `reactRouter()` in a Framework Mode project?

**Answer:** In the Vite configuration, commonly `vite.config.ts`.

### Exercise 2: Pick the right command

Which common command starts the local development server: `npm run dev` or `npm run build`?

**Answer:** `npm run dev` starts the development server. `npm run build` creates production output.

### Exercise 3: Find project scripts

You are unsure whether a project has a `typecheck` script. Where should you look?

**Answer:** Open `package.json` and inspect its `scripts` object, or run `npm run` to list available scripts.

### Exercise 4: Keep a value secret

Should a private database password be placed in a React component so the component can query the database?

**Answer:** No. Keep the database credential on the trusted server, load it from a protected environment variable, and have server code access the database.

### Exercise 5: Production behavior

Is a development server the same thing as a production build?

**Answer:** No. Development favors fast feedback. A production build creates output intended for the app's deployment setup.

## 10. Challenges with solutions

### Challenge A: Add a local port

Add port `5174` to a simple Vite configuration.

**Solution:**

```ts
import { reactRouter } from "@react-router/dev/vite";
import { defineConfig } from "vite";

export default defineConfig({
  plugins: [reactRouter()],
  server: { port: 5174 },
});
```

Restart the development server and use the address that it prints.

### Challenge B: Diagnose a stale browser page

You edited a heading but see no change. Give three checks before changing the Vite configuration.

**Example solution:** Confirm the terminal is running the intended project, open the local URL printed by that process, and verify that the edited file is the route matched by the current URL. Then inspect the terminal and browser console for errors.

### Challenge C: Create your own edit loop

Write the steps you will follow to change a route and verify it.

**Example answer:** Start `npm run dev` from the project root, open the printed URL, edit the route file that matches the page, save, inspect the browser and terminal, and stop the server with `Ctrl+C` when finished.

## Chapter recap

- Framework Mode integrates React Router with Vite through the `reactRouter()` plugin.
- `package.json` defines the scripts available in a particular project.
- `npm run dev` is for local development; a build command prepares production output.
- Use the generated starter's README as the authority for project-specific scripts and deployment steps.
- Keep server secrets out of browser code and source control.
- When something fails, read the first terminal error and check the current project and URL before changing configuration.

## Further reading

- [React Router Framework Installation](https://reactrouter.com/start/framework/installation)
- [React Router Quick Start](https://reactrouter.com/tutorials/quickstart)
- [React Router CLI](https://reactrouter.com/api/other-api/dev)
- [Vite Guide](https://vite.dev/guide/)

## What's next

Chapter 031 compares explicit route configuration with file-based route conventions and shows how URL patterns map to route modules.
