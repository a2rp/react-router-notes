# Chapter 013: Scroll Restoration and View Transitions

## What you will learn

When people move between pages, two small details affect how the app feels: where the page scrolls to, and whether the content changes abruptly or smoothly. React Router and React offer tools for both.

This chapter introduces:

- Why route navigation can require scroll restoration.
- React Router's `<ScrollRestoration>` in Data and Framework modes.
- Keeping scroll position during some navigations.
- React's `<ViewTransition>` for navigation animations in React 19.3+.
- Reduced-motion support and graceful fallbacks.

## 1. Why scroll position matters

Imagine a user scrolls down a long product list and opens a product. When they return to the list, jumping to the top can make them lose their place. On the other hand, when they navigate to an entirely new page, starting at the top is usually expected.

The browser normally manages scrolling for document loads. A client-side router changes route content without loading a new document, so scroll behavior needs to be considered as part of navigation.

## 2. Built-in `<ScrollRestoration>`

React Router's built-in `ScrollRestoration` emulates browser behavior and restores positions after navigation. It is supported in **Data and Framework modes**. An app should render one instance in its document root.

Framework Mode root example:

```tsx
import { ScrollRestoration, Scripts } from "react-router";

export default function Root() {
  return (
    <html lang="en">
      <head>{/* metadata and styles */}</head>
      <body>
        <div id="app">
          {/* Render the matched route content here. */}
        </div>
        <ScrollRestoration />
        <Scripts />
      </body>
    </html>
  );
}
```

In Data Mode, place it in the document/layout component rendered for the app, following the structure used by your project. Do not mount multiple copies. The component uses browser storage to remember scroll positions and renders a small inline script to avoid a visible scroll jump. If your site has a strict Content Security Policy in Framework Mode, use its `nonce` prop as documented by your setup.

This component is not a built-in feature of plain Declarative mode in the same way. If you use Declarative mode, start with normal browser behavior and implement custom scroll logic only when your app has a clear need.

## 3. Choose a restoration key

By default, scroll restoration is keyed to the location's unique history key. That lets returning to the same history entry restore the position saved for that entry.

You can customize the key. For example, keying by pathname means repeated visits to the same path can share a scroll position:

```jsx
<ScrollRestoration
  getKey={(location) => location.pathname}
/>
```

Use the default unless you have tested a different rule. A pathname-only key can make two visits with different query filters share a position, which may feel wrong for a filtered list. A more specific key could include the query string:

```jsx
<ScrollRestoration
  getKey={(location) => location.pathname + location.search}
/>
```

Think about what counts as “the same page” in your interface: the same history entry, same path, or same path plus filters.

## 4. Prevent a reset for a small UI navigation

If an app uses `<ScrollRestoration>`, a navigation can opt out of resetting scroll for that new location. For example, selecting a tab that only changes a query parameter may leave the user at the same place:

```jsx
<Link to="?tab=details" preventScrollReset>
  Details
</Link>
```

Use this only when preserving the current position is intentional. A new page that should begin at the top should keep the normal reset behavior.

## 5. Add a view transition with React

Current React Router documentation recommends React's `<ViewTransition>` component for navigation animations. It requires React and React DOM 19.3 or later.

Wrap the route outlet in a persistent shared layout:

```jsx
import { ViewTransition } from "react";
import { Link, Outlet } from "react-router";

function SiteLayout() {
  return (
    <>
      <nav>
        <Link to="/">Home</Link>
        <Link to="/about">About</Link>
      </nav>
      <ViewTransition>
        <main>
          <Outlet />
        </main>
      </ViewTransition>
    </>
  );
}
```

Keep the boundary mounted while the route content changes. React Router wraps navigation updates in React transitions by default, which allows React's component to animate the update. Do not disable router transitions if you rely on this behavior. If the installed React or React Router version does not support this feature, the app should still navigate without the animation.

You can begin with the default cross-fade, then add CSS for your design. Keep the effect brief and avoid making users wait for an animation before they can interact.

## 6. Shared elements between routes

For a gallery, you may want the same image to appear to move from a thumbnail into a detail page. Give the matching elements the same unique transition name on each route:

```jsx
// In the gallery card
<ViewTransition name={`photo-${photo.id}`}>
  <img src={photo.thumbnail} alt={photo.title} />
</ViewTransition>

// In the photo detail page, use the same name for that photo
<ViewTransition name={`photo-${photo.id}`}>
  <img src={photo.fullSize} alt={photo.title} />
</ViewTransition>
```

Transition names must correspond to the same visual item and should be unique among simultaneously rendered items. Do not assign the same name to every image in a grid.

## 7. Respect reduced-motion preferences

Some people disable or reduce animation because of motion sensitivity or operating-system preferences. Honor that choice in your CSS:

```css
@media (prefers-reduced-motion: reduce) {
  ::view-transition-group(*),
  ::view-transition-old(*),
  ::view-transition-new(*) {
    animation: none !important;
  }
}
```

You can also avoid decorative movement entirely for reduced-motion users. Route content and navigation must remain understandable without animation.

## 8. Older router transition APIs

Older React Router examples may show `viewTransition` props on `<Link>` and related APIs, or the `useViewTransitionState` hook. Current docs mark these router-specific transition APIs deprecated in favor of React's `<ViewTransition>` component when using React 19.3+. Existing code and older React versions may still use the legacy approach according to their installed version; do not copy it into a new app without checking the docs for that version.

The browser View Transition feature is an enhancement. Unsupported browsers should still navigate successfully; test the ordinary behavior as well as the animation.

## 9. Common mistakes

| Mistake | Better approach |
| --- | --- |
| Rendering several `ScrollRestoration` instances | Render one instance in the app document root in Data/Framework mode. |
| Expecting built-in restoration in every routing mode | Check your mode; the documented component is for Data and Framework modes. |
| Keying only by pathname without considering query filters | Choose a key that matches the UI's definition of the same page. |
| Preventing scroll reset on every link | Use `preventScrollReset` only for navigation where preserving position helps. |
| Remounting the transition boundary on every route | Keep `<ViewTransition>` in a persistent layout around the outlet. |
| Depending on animation for usability | Ensure navigation remains clear when animation is unavailable or reduced. |
| Using the same shared-element transition name for unrelated items | Use a unique name based on the item identity. |

## 10. Practice exercises

### Exercise 1: Pick a scroll behavior

A long search-results page changes from `?page=1` to `?page=2`. Should you automatically keep the same scroll position or reset it? Explain your choice.

**Answer:** Either can be correct depending on the interface. For a “load next page” interaction, keeping position may help. For a new page of results, returning to the top may be clearer. Make the decision intentionally and test it.

### Exercise 2: Choose a restoration key

Your `/products` page has filters stored in the query string. Should scroll position for `/products?category=books` necessarily be shared with `/products?category=lamps`?

**Answer:** Not necessarily. Use a key that includes `location.search` if each filter view should have a distinct position, or use the default entry key for per-history-entry restoration.

### Exercise 3: Count restoration components

How many `<ScrollRestoration>` components should a single app render?

**Answer:** One, in the app's document root for Data/Framework mode.

### Exercise 4: React version check

What version does the current React Router guide require for React's `<ViewTransition>`?

**Answer:** React and React DOM 19.3 or later, according to the current guide. Check installed versions before using it.

### Exercise 5: Accessibility check

What should happen for a user with `prefers-reduced-motion: reduce`?

**Answer:** Disable or reduce nonessential transition animations. The routes and content should still work normally.

## 11. Coding challenge: a readable gallery

Create a gallery route with several image cards and a detail route. Keep the gallery scroll position when users navigate to a filter tab, use a unique view-transition name for each image, and disable transitions when reduced motion is requested.

### One possible solution outline

```jsx
import { ViewTransition } from "react";
import { Link, Outlet } from "react-router";

const photos = [
  { id: "forest", title: "Forest", thumbnail: "/images/forest-small.jpg" },
  { id: "lake", title: "Lake", thumbnail: "/images/lake-small.jpg" },
];

function GalleryLayout() {
  return (
    <>
      <nav>
        <Link to="?filter=all" preventScrollReset>All</Link>
        <Link to="?filter=nature" preventScrollReset>Nature</Link>
      </nav>
      <ViewTransition>
        <Outlet />
      </ViewTransition>
    </>
  );
}

function Gallery() {
  return (
    <main className="gallery">
      {photos.map((photo) => (
        <Link key={photo.id} to={`/photos/${photo.id}`}>
          <ViewTransition name={`photo-${photo.id}`}>
            <img src={photo.thumbnail} alt={photo.title} />
          </ViewTransition>
          <span>{photo.title}</span>
        </Link>
      ))}
    </main>
  );
}
```

In the detail route, render the corresponding full-size image inside `<ViewTransition name={`photo-${photo.id}`}>`. Add the reduced-motion CSS from this chapter. Then verify that normal navigation still works when you temporarily remove the transition boundary.

## Chapter checklist

- [ ] I understand why client-side navigation needs deliberate scroll behavior.
- [ ] I know `<ScrollRestoration>` belongs to Data/Framework mode and should be rendered once.
- [ ] I can choose a restoration key based on path, query, or history entry.
- [ ] I can keep scroll position for a small query navigation when useful.
- [ ] I can use React's `<ViewTransition>` with a persistent layout and reduced-motion support.

## Further reading

- [React Router: `ScrollRestoration`](https://reactrouter.com/api/components/ScrollRestoration)
- [React Router: View Transitions](https://reactrouter.com/how-to/view-transitions)
- [MDN: `prefers-reduced-motion`](https://developer.mozilla.org/docs/Web/CSS/@media/prefers-reduced-motion)
