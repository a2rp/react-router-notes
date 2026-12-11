# Chapter 011: Relative Links and Path Resolution

## What you will learn

Hard-coding every link from the site root works for a small demo, but nested pages often need links such as “back to this section” or “open the next page.” React Router can resolve a link relative to the current route or path.

In this chapter you will learn:

- The difference between absolute and relative destinations.
- How `..` moves up a route or path.
- The difference between the default `relative="route"` behavior and `relative="path"`.
- How to reason through a nested route tree before writing a link.
- How relative navigation applies to `<Link>` and `useNavigate`.

## 1. Absolute and relative destinations

An absolute in-app path begins with `/` and is resolved from the app's root:

```jsx
<Link to="/products">All products</Link>
```

A relative path does not begin with `/`:

```jsx
<Link to="reviews">Reviews</Link>
```

Relative destinations are resolved using the current route context. They are especially useful in nested route sections, where child pages share a parent path.

Do not confuse an in-app absolute path with an external URL. Use a normal `<a href="https://...">` for an external website. React Router's `<Link>` is intended for app navigation.

## 2. A route tree provides context

Consider these nested routes:

```jsx
<Routes>
  <Route path="projects" element={<ProjectsLayout />}>
    <Route index element={<ProjectList />} />
    <Route path=":projectId" element={<ProjectLayout />}>
      <Route index element={<ProjectOverview />} />
      <Route path="tasks" element={<ProjectTasks />} />
      <Route path="settings" element={<ProjectSettings />} />
    </Route>
  </Route>
</Routes>
```

The URL `/projects/alpha/tasks` is rendered by the nested route tree. Inside `ProjectTasks`, a link to `..` uses the matched route hierarchy by default:

```jsx
<Link to="..">Back to project</Link>
```

For this example, the parent route is the project route, so the destination is `/projects/alpha`. This route-aware behavior means you can write reusable components without manually inserting the project ID into every back link.

## 3. Default behavior: relative to the route

React Router's default relative mode is `"route"`. A `..` link goes up one route level, which may remove more than one visible URL segment if one route pattern contains multiple segments.

```jsx
<Link to="..">Parent route</Link>
<Link to=".." relative="route">Parent route, written explicitly</Link>
```

An `index` route and a pathless layout route do not add path segments to the URL and are not treated as ordinary URL segments during relative resolution.

This mode is often the right choice when your link means “go to the parent section in my route tree.” It helps route components stay aligned with the component hierarchy.

## 4. Path-relative behavior

Sometimes you mean “remove exactly one slash-separated URL segment,” even if the current route is declared with several segments. Set `relative="path"`:

```jsx
<Link to=".." relative="path">Up one URL segment</Link>
```

The official Link documentation illustrates a route hierarchy where a parent is `blog` and a child pattern is `blog/:slug/edit`. From a URL such as `/blog/my-post/edit`:

- Route-relative `..` goes up to the parent route, `/blog`.
- Path-relative `..` removes one URL segment, giving `/blog/my-post`.

Choose the mode according to the meaning of the link. If “up” means parent route, use the default. If it means one URL segment, use `relative="path"`.

## 5. More examples

### Relative child destination

If the current route is `/projects/alpha`, this link points to a nested child destination under the current route context:

```jsx
<Link to="tasks">Project tasks</Link>
```

Within the nested route layout, it resolves to the tasks child. When the destination is a clearly site-wide page such as `/help`, an absolute path can be easier to read:

```jsx
<Link to="/help">Help</Link>
```

### Go up, then into a sibling

In a nested project section, route-relative `..` can move back to the project parent before selecting another child:

```jsx
<Link to="../settings">Project settings</Link>
```

Test this in the actual route tree. Relative resolution follows route matches and the path you supply; it is not string concatenation.

### Relative navigation with `useNavigate`

The same relative option is available for programmatic navigation:

```jsx
import { useNavigate } from "react-router";

function BackToProjectButton() {
  const navigate = useNavigate();
  return <button onClick={() => navigate("..")}>Back to project</button>;
}
```

Use declarative `<Link>` for normal clickable navigation when possible. Use `navigate()` when a user action or application event needs to trigger navigation imperatively. For redirects after a loader or action, route-level redirect tools are often a better fit; those are covered later.

## 6. A practical route-tree exercise in code

This simple setup makes the nesting visible:

```jsx
import { BrowserRouter, Routes, Route, Link, Outlet } from "react-router";

function ProjectsLayout() {
  return (
    <main>
      <h1>Projects</h1>
      <nav>
        <Link to="alpha">Open Alpha</Link>
      </nav>
      <Outlet />
    </main>
  );
}

function ProjectLayout() {
  return (
    <section>
      <h2>Project</h2>
      <nav>
        <Link to="tasks">Tasks</Link>{" "}
        <Link to="settings">Settings</Link>
      </nav>
      <Outlet />
    </section>
  );
}

function Tasks() {
  return (
    <div>
      <h3>Tasks</h3>
      <Link to="..">Back to project overview</Link>
    </div>
  );
}

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="projects" element={<ProjectsLayout />}>
          <Route path=":projectId" element={<ProjectLayout />}>
            <Route index element={<p>Project overview</p>} />
            <Route path="tasks" element={<Tasks />} />
            <Route path="settings" element={<p>Project settings</p>} />
          </Route>
        </Route>
      </Routes>
    </BrowserRouter>
  );
}

export default App;
```

Open `/projects/alpha/tasks`. The `..` link in `Tasks` goes to the project route's index page. Try changing it to `to="/projects"` and compare the fixed destination with the reusable relative destination.

## 7. A reliable way to debug a relative link

When a relative path surprises you, work through these steps:

1. Write down the current URL.
2. Identify which route components match it, from parent to child.
3. Decide whether “up” means one parent route or one URL segment.
4. Choose the default route-relative mode or set `relative="path"` explicitly.
5. Test direct visits, nested routes, and sibling destinations.

For a quick debug display, `useLocation()` can show the current pathname, while the React Router DevTools or browser address bar can confirm the result after clicking.

## 8. Common mistakes

| Mistake | Better approach |
| --- | --- |
| Assuming `to=".."` always removes one URL segment | It defaults to route-relative behavior. Use `relative="path"` when you specifically need one URL segment. |
| Writing relative paths without considering the route tree | List the matched parent and child routes first. |
| Using relative paths for a site-wide fixed destination | Use a leading slash, such as `to="/help"`. |
| Treating a relative destination as plain string concatenation | React Router resolves it against route/path context. |
| Using `<Link>` for a different website | Use `<a href>` for external links. |
| Relying on a relative link that only works after one navigation path | Test the route by entering its URL directly too. |

## 9. Practice exercises

### Exercise 1: Identify an absolute destination

Which destination is rooted at the app's root: `"settings"` or `"/settings"`?

**Answer:** `"/settings"` is rooted at the app's root. `"settings"` is relative to the current route context.

### Exercise 2: Choose relative mode

Your current matched child route pattern contains multiple URL segments. You want `..` to remove one visible URL segment. What should you add?

**Answer:** Set `relative="path"`, for example `<Link to=".." relative="path">Up</Link>`.

### Exercise 3: Parent route or parent path?

A user is on a project task page and the “Project home” link should go to that project’s route index. Should you generally use an absolute path with a hard-coded project ID or a route-relative link?

**Answer:** A route-relative link such as `to=".."` is usually better in the nested project route, because it reuses the matched project ID and route hierarchy.

### Exercise 4: Route tree reasoning

In the example above, a page is rendered at `/projects/alpha/tasks`. Which route hierarchy concept allows the link to `..` to return to the project route?

**Answer:** The URL is matched by nested parent and child routes. The default route-relative link moves to the parent matched route.

### Exercise 5: External destination

Should `https://example.com` be rendered as an internal `<Link>` or a regular anchor?

**Answer:** Use `<a href="https://example.com">Example</a>` for a normal external website link.

## 10. Coding challenge: nested help center

Create routes for `/help`, `/help/topics/:topicId`, and `/help/topics/:topicId/articles/:articleId`. On the article page add:

- A “Back to topic” link that works for any topic ID.
- A “Help home” link that always goes to `/help`.
- A second link that goes up one URL segment using path-relative behavior.

### One possible solution

```jsx
import { BrowserRouter, Routes, Route, Link, Outlet, useParams } from "react-router";

function HelpHome() {
  return (
    <main>
      <h1>Help topics</h1>
      <Link to="topics/account">Account help</Link>
    </main>
  );
}

function TopicLayout() {
  const { topicId } = useParams();
  return (
    <main>
      <h1>Topic: {topicId}</h1>
      <Link to="articles/password-reset">Password reset article</Link>
      <Outlet />
    </main>
  );
}

function Article() {
  const { articleId } = useParams();
  return (
    <article>
      <h2>Article: {articleId}</h2>
      <p><Link to="..">Back to topic</Link></p>
      <p><Link to=".." relative="path">Up one URL segment</Link></p>
      <p><Link to="/help">Help home</Link></p>
    </article>
  );
}

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="help" element={<Outlet />}>
          <Route index element={<HelpHome />} />
          <Route path="topics/:topicId" element={<TopicLayout />}>
            <Route path="articles/:articleId" element={<Article />} />
          </Route>
        </Route>
      </Routes>
    </BrowserRouter>
  );
}

export default App;
```

Test `/help/topics/account/articles/password-reset`. Because this challenge intentionally compares route-relative and path-relative behavior, click each link and inspect the resulting address. If you change the nesting or route patterns, re-check the expected destination rather than assuming it stayed the same.

## Chapter checklist

- [ ] I can explain the difference between `to="/path"` and `to="path"`.
- [ ] I know `..` defaults to route-relative resolution.
- [ ] I can use `relative="path"` when I mean one URL segment.
- [ ] I can reason about nested parents and children before writing links.
- [ ] I test nested links by opening the nested URL directly.

## Further reading

- [React Router: Link and relative destinations](https://reactrouter.com/api/components/Link)
- [React Router: Navigating](https://reactrouter.com/start/declarative/navigating)
- [React Router: `useResolvedPath`](https://reactrouter.com/api/hooks/useResolvedPath)
