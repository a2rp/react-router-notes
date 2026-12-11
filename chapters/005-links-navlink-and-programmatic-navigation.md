# Chapter 005: Links, `NavLink`, and Programmatic Navigation

## Goals

By the end of this chapter, you will be able to:

- Use `Link` for navigation within a React Router app.
- Use `NavLink` when a navigation item needs an active state.
- Use `useNavigate` for navigation that follows a programmatic event.
- Choose between router links and normal HTML anchors.
- Make navigation understandable to keyboard and assistive-technology users.

## 1. Use `Link` for an in-app destination

`Link` renders an accessible anchor-like element and lets React Router handle navigation inside the app:

```jsx
import { Link } from 'react-router';

export function ProductSummary({ product }) {
  return (
    <article>
      <h2>{product.name}</h2>
      <Link to={`/products/${product.id}`}>View product</Link>
    </article>
  );
}
```

The destination goes in `to`. For a known route, `Link` preserves useful browser behavior, including keyboard activation, opening in a new tab, and copying the destination. Avoid replacing a normal link with a clickable `<div>` or a button that changes the URL when the actual interaction is navigation.

## 2. Use `NavLink` for navigation menus

`NavLink` knows whether its destination is active, which makes it useful in a menu:

```jsx
import { NavLink } from 'react-router';

export function MainNavigation() {
  return (
    <nav aria-label="Main navigation">
      <NavLink to="/" end>
        Home
      </NavLink>
      <NavLink to="/courses">
        Courses
      </NavLink>
      <NavLink to="/about">
        About
      </NavLink>
    </nav>
  );
}
```

For `NavLink`, React Router adds an active class by default when the route is active. The `end` prop asks it to match the destination as a complete path instead of also treating longer paths below it as active. This is especially helpful for `/`, which otherwise can be considered a prefix of many routes.

You can style the active item with CSS:

```css
nav a {
  color: #334155;
  padding: 0.5rem;
  text-decoration: none;
}

nav a.active {
  color: #0f172a;
  font-weight: 700;
  text-decoration: underline;
}
```

Do not communicate the active state only with color. Add underline, weight, an icon with an accessible label, or another visible cue.

## 3. Style from the active state

When a class name needs custom logic, `NavLink` can receive a callback:

```jsx
<NavLink
  to="/settings"
  className={({ isActive }) =>
    isActive ? 'menu-link menu-link-active' : 'menu-link'
  }
>
  Settings
</NavLink>
```

This keeps active styling tied to the actual router location. Avoid storing a second `activePage` state variable unless the UI has a separate reason for it; duplicate state can drift out of sync with the URL.

## 4. Use `useNavigate` when code needs to navigate

For ordinary user navigation, prefer `Link` or `NavLink`. They provide browser link behavior automatically. Use `useNavigate` when navigation follows an event that is not simply a link click, such as a successful form submission:

```jsx
import { useState } from 'react';
import { useNavigate } from 'react-router';

function SignInForm() {
  const navigate = useNavigate();
  const [error, setError] = useState('');

  async function handleSubmit(event) {
    event.preventDefault();
    setError('');

    const formData = new FormData(event.currentTarget);
    const result = await signIn({
      email: String(formData.get('email') ?? ''),
      password: String(formData.get('password') ?? ''),
    });

    if (result.ok) {
      navigate('/account', { replace: true });
    } else {
      setError('Check your sign-in details and try again.');
    }
  }

  return (
    <form onSubmit={handleSubmit}>
      <label>
        Email
        <input name="email" type="email" autoComplete="email" required />
      </label>
      <label>
        Password
        <input name="password" type="password" autoComplete="current-password" required />
      </label>
      {error && <p role="alert">{error}</p>}
      <button type="submit">Sign in</button>
    </form>
  );
}
```

The code uses a placeholder `signIn` function; a real app must perform authentication through a trusted service and handle network failures. Never log or put the password in the URL. The example uses `replace` so Back does not usually return the user to a completed sign-in form. Choose history behavior based on the expected experience.

## 5. Navigate after an action, not during rendering

Do not call `navigate()` while React is rendering:

```jsx
// Avoid: this can run on every render.
function BadPage() {
  const navigate = useNavigate();
  navigate('/login');
  return null;
}
```

If the current component must redirect because of a condition, use the router's redirect mechanism for route data or a deliberate effect/event-driven flow. Later chapters cover loaders and authentication. A redirect is a navigation result, not a way to secure server data; authorization must be enforced where protected data is served.

## 6. Router link or regular anchor?

Use the right element for the destination:

```jsx
// Another route in this React Router app
<Link to="/help">Help</Link>

// A separate website
<a href="https://reactrouter.com/">React Router docs</a>

// An email destination
<a href="mailto:help@example.com">Email support</a>
```

A normal anchor can intentionally cause a full document navigation. This is appropriate for external sites, downloads, or when you explicitly need a document request. For app-internal pages, a router link gives client-side routing and keeps route state coordinated.

## 7. Build a reusable menu

```jsx
import { NavLink } from 'react-router';

const items = [
  { to: '/', label: 'Home', end: true },
  { to: '/courses', label: 'Courses' },
  { to: '/help', label: 'Help' },
];

export function SiteNavigation() {
  return (
    <nav aria-label="Main navigation">
      {items.map((item) => (
        <NavLink
          key={item.to}
          to={item.to}
          end={item.end}
          className={({ isActive }) => isActive ? 'nav-item active' : 'nav-item'}
        >
          {item.label}
        </NavLink>
      ))}
    </nav>
  );
}
```

The `key` helps React identify each rendered item. `aria-label` describes the navigation region if the page has more than one navigation area. If your app has a breadcrumb navigation too, label it differently, such as `aria-label="Breadcrumb"`.

## 8. Accessibility checklist

- Use real links for navigation and real buttons for actions.
- Give each link meaningful text; “Learn more” repeated ten times is hard to distinguish.
- Make keyboard focus visible.
- Use an active style that is not color-only.
- Label each navigation region when a page has multiple `<nav>` elements.
- Avoid changing the URL on click handlers attached to non-interactive elements.
- Test Tab, Enter, browser Back, and opening a link in a new tab.

## 9. Common mistakes

### Using `useNavigate` for every link

A normal `Link` provides standard browser affordances. Reserve programmatic navigation for workflows where code decides the next route.

### Using an anchor with `href="/courses"` for every internal path

It may trigger a full page load. Use a router link for an internal route unless a full document navigation is intentional.

### Root menu item stays active everywhere

Add `end` to the root `NavLink` when you only want it active at `/`.

### Styling only by color

Add another active cue so users with color-vision differences can identify the current section.

## 10. Exercises with answers

### Exercise 1: Choose an element

The user clicks “Open settings” and should navigate to `/settings`. What should you use?

**Answer:** Use `<Link to="/settings">Open settings</Link>`. It is user-driven navigation within the app.

### Exercise 2: Choose `NavLink` or `Link`

Which component is more convenient for a sidebar item that should show whether its destination is active?

**Answer:** `NavLink`, because it exposes active state and applies an active class by default.

### Exercise 3: Choose programmatic navigation

After the user completes a sign-in operation, the app should show `/account`. Is `useNavigate` reasonable?

**Answer:** Yes. Navigation is a result of a successful workflow, not a link click. Show errors if sign-in fails and do not put credentials in the destination URL.

### Exercise 4: Root active state

Why might `<NavLink to="/">Home</NavLink>` appear active on deeper pages, and what prop can make it match only the root location?

**Answer:** `/` is a prefix of other paths. Add the `end` prop to require a complete match.

## 11. Challenges with answers

### Challenge A: Build a menu with active styling

Create links for `/`, `/courses`, and `/help`; make Home active only at the root and show the active style with underline and bold text.

**One possible answer:**

```jsx
<nav aria-label="Main navigation">
  <NavLink to="/" end className={({ isActive }) => isActive ? 'active' : ''}>Home</NavLink>
  <NavLink to="/courses" className={({ isActive }) => isActive ? 'active' : ''}>Courses</NavLink>
  <NavLink to="/help" className={({ isActive }) => isActive ? 'active' : ''}>Help</NavLink>
</nav>
```

```css
.active { font-weight: 700; text-decoration: underline; }
```

### Challenge B: Decide when to redirect

A user clicks a “Delete account” button. Should the app navigate away before the server confirms the deletion?

**Answer:** Usually not. Confirm intent, perform the deletion, display an error if it fails, and navigate after success. The server must authorize and validate the destructive operation.

### Challenge C: Improve vague links

Replace the repeated links “Click here” and “More” with descriptive link text for a course list and a help page.

**One possible answer:** Use `Link` text such as “Browse all courses” and “Read the help guide.” Link text should make sense out of context.

## Key takeaways

- Use `Link` for app navigation and `NavLink` when active styling is useful.
- Use `useNavigate` for workflow-driven navigation, not as the default for every clickable destination.
- Use normal anchors for external sites and other document destinations.
- Keep browser affordances, keyboard operation, clear link text, and visible focus.
- Router navigation improves the user experience; it does not replace server-side authorization.

## Further reading

- [React Router: Navigating](https://reactrouter.com/start/declarative/navigating)
- [React Router: `Link`](https://reactrouter.com/api/components/Link)
- [React Router: `NavLink`](https://reactrouter.com/api/components/NavLink)
- [React Router: `useNavigate`](https://reactrouter.com/api/hooks/useNavigate)
- [React: Responding to events](https://react.dev/learn/responding-to-events)
