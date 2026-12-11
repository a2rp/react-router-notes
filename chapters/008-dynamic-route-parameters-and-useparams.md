# Chapter 008: Dynamic Route Parameters and `useParams`

## What you will learn

Many pages share the same layout but show different records: `/products/42`, `/products/99`, or `/users/maya`. Dynamic route parameters let one route pattern handle all those URLs. In this chapter you will learn how to declare a parameter, read it with `useParams`, use it to choose data, validate it, and show a useful not-found state.

By the end, you should be able to:

- Recognize a dynamic segment in a route path.
- Read one or more parameters from the matched URL.
- Remember that URL parameters arrive as strings.
- Use a parameter to look up an item and handle an unknown item safely.
- Build links to detail pages and test the route with several IDs.

## 1. Static routes and dynamic routes

A static route has a fixed path:

```jsx
<Route path="/about" element={<AboutPage />} />
```

It matches `/about`. A dynamic route uses a colon-prefixed name for one URL segment:

```jsx
<Route path="/products/:productId" element={<ProductPage />} />
```

The colon is route-pattern syntax. The word after it becomes the parameter key. The pattern above can match `/products/42` and `/products/blue-mug`; it does not create a route for every product separately.

```text
Pattern: /products/:productId
URL:     /products/42
Value:   productId = "42"
```

Each `:name` matches one segment between slashes. Thus `/products/42/reviews` is not matched by `/products/:productId`; that URL needs an additional route segment.

## 2. Read a parameter with `useParams`

In Declarative or Data mode, import `useParams` from `react-router`. (Older React Router v6 projects commonly import browser APIs from `react-router-dom`; follow the version and setup installed in your project.)

```jsx
import { BrowserRouter, Routes, Route, useParams } from "react-router";

function ProductPage() {
  const { productId } = useParams();
  return <h1>Product: {productId}</h1>;
}

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/products/:productId" element={<ProductPage />} />
      </Routes>
    </BrowserRouter>
  );
}
```

Visiting `/products/42` renders `Product: 42`. `useParams()` returns an object whose property names come from the route pattern. Destructure the property only when its name matches exactly: `:productId` gives `params.productId`, not `params.id`.

The hook must run inside a component rendered under a router. Calling it at module scope or in a component outside `<BrowserRouter>` will fail because there is no router context.

## 3. Use a parameter to find data

The URL tells us which record the page should display. Here is a small in-memory example:

```jsx
import { useParams } from "react-router";

const products = [
  { id: "101", name: "Notebook", price: 4.5 },
  { id: "205", name: "Desk lamp", price: 24.99 },
];

function ProductPage() {
  const { productId } = useParams();
  const product = products.find((item) => item.id === productId);

  if (!product) {
    return <p>We could not find that product.</p>;
  }

  return (
    <main>
      <h1>{product.name}</h1>
      <p>Price: ${product.price.toFixed(2)}</p>
      <p>Product code: {product.id}</p>
    </main>
  );
}
```

Try `/products/101`, `/products/205`, and `/products/999`. The same component is reused; only the parameter and selected product change. Always handle the case where a lookup returns no result. A user can type any URL, and a valid-looking path does not guarantee that the requested record exists.

In a real application, a Data Mode loader or Framework route loader often uses the parameter to request data. We will study loaders in later chapters. The important idea remains the same: use the matched parameter as an identifier, then handle missing or invalid data deliberately.

## 4. Parameters are strings

Even if a URL looks numeric, `useParams` returns text. For `/orders/27`, `orderId` is `"27"`, not the number `27`.

```jsx
const { orderId } = useParams();
const order = orders.find((item) => item.id === orderId); // IDs here are strings
```

If your data uses numeric IDs, convert and validate the parameter:

```jsx
const { orderId } = useParams();
const numericId = Number(orderId);

if (!Number.isInteger(numericId) || numericId < 1) {
  return <p>That order number is not valid.</p>;
}

const order = orders.find((item) => item.id === numericId);
if (!order) return <p>Order not found.</p>;
```

Avoid blindly converting and assuming success. `Number("abc")` becomes `NaN`; checking `Number.isInteger` catches it. The URL is user-controlled input. For database requests, validate on the server too; browser-side checks are useful for the interface but are not a security boundary.

## 5. More than one parameter

A route may identify a nested record using multiple segments:

```jsx
<Route
  path="/categories/:categoryId/products/:productId"
  element={<CategoryProductPage />}
/>
```

For `/categories/home/products/205`, both values are available:

```jsx
function CategoryProductPage() {
  const { categoryId, productId } = useParams();
  return (
    <p>
      Category {categoryId}, product {productId}
    </p>
  );
}
```

Give every dynamic segment a distinct name. Repeating the same name in one path can cause later values to overwrite earlier ones and makes the route confusing.

## 6. Build links to parameterized pages

Use the actual item ID when creating a link:

```jsx
import { Link } from "react-router";

function ProductList({ products }) {
  return (
    <ul>
      {products.map((product) => (
        <li key={product.id}>
          <Link to={`/products/${product.id}`}>{product.name}</Link>
        </li>
      ))}
    </ul>
  );
}
```

Clicking the Notebook link might navigate to `/products/101`, where the route parameter selects that record. For user-provided values that may contain spaces or reserved characters, use a URL-safe path-building method or encode the individual segment. Do not concatenate an arbitrary string that could accidentally introduce extra `/` path segments.

## 7. Optional segments and splats: a short preview

React Router supports optional route segments, such as `:lang?`, and splat routes ending with `/*`. They solve different routing needs and are not a replacement for ordinary identifiers. For example, `/files/*` can match a remainder containing additional slashes. In a splat route the remainder is available under the `"*"` key from `useParams`:

```jsx
const { "*": filePath } = useParams();
```

We will use these specialized matching patterns in later routing work. For a detail page such as `/products/:productId`, keep the pattern explicit and use a descriptive parameter name.

## 8. Common mistakes

| Mistake | Why it causes trouble | Better approach |
| --- | --- | --- |
| Writing `path="/products/productId"` | That is a literal path, not a parameter. | Use `path="/products/:productId"`. |
| Reading `params.id` when path says `:productId` | Parameter keys come from the pattern. | Destructure `productId`. |
| Treating a parameter as a number automatically | URL values are strings. | Parse and validate when numeric data is required. |
| Assuming every ID exists | A user can visit an unknown ID. | Show a not-found message or use a route error strategy. |
| Calling `useParams` outside a routed component | The hook needs router context. | Render the component below the router. |
| Using an ID from the wrong item in a link | The detail page shows the wrong record. | Build each link from that item’s own ID. |

## 9. Practice exercises

Try each task before reading the answer. The answers are included here so this file can be used without a separate workbook.

### Exercise 1: Identify the parameter

For the pattern `"/authors/:authorId/books/:bookId"` and URL `/authors/ana/books/7`, what are the parameter names and values?

**Answer:** `authorId` is `"ana"` and `bookId` is `"7"`. Both values are strings.

### Exercise 2: Fix the route

This route should match `/users/ashish`, but it is written as:

```jsx
<Route path="/users/userId" element={<UserPage />} />
```

What should change?

**Answer:** Add the colon to mark a dynamic segment:

```jsx
<Route path="/users/:userId" element={<UserPage />} />
```

### Exercise 3: Find the bug

The route path is `"/articles/:articleId"`, but the component reads `const { id } = useParams()`. Why is `id` missing, and what is the fix?

**Answer:** The key is named `articleId` in the path. Read it with `const { articleId } = useParams()`.

### Exercise 4: Validate an integer parameter

Write a check that accepts positive whole-number IDs and rejects `"0"`, `"2.5"`, and `"hello"`.

**Answer:**

```js
const id = Number(rawId);
const isValidId = Number.isInteger(id) && id > 0;
```

Use `isValidId` before looking up or requesting the record.

### Exercise 5: Missing record

Your `users.find(...)` call returns `undefined`. What should the detail page do?

**Answer:** Render a clear missing-user message, such as `if (!user) return <p>User not found.</p>;`. In a Data or Framework route, a loader may instead return or throw a not-found response handled by an error boundary.

## 10. Coding challenge: a small course catalog

Create a route `/courses/:courseId`, a list of at least two courses, and a detail component that displays the selected course title and level. Show a friendly message for an unknown course. Include links from the list to each course.

### One possible solution

```jsx
import {
  BrowserRouter,
  Routes,
  Route,
  Link,
  useParams,
} from "react-router";

const courses = [
  { id: "react-basics", title: "React Basics", level: "Beginner" },
  { id: "router-paths", title: "Routing Paths", level: "Beginner" },
];

function CourseList() {
  return (
    <main>
      <h1>Courses</h1>
      <ul>
        {courses.map((course) => (
          <li key={course.id}>
            <Link to={`/courses/${course.id}`}>{course.title}</Link>
          </li>
        ))}
      </ul>
    </main>
  );
}

function CourseDetails() {
  const { courseId } = useParams();
  const course = courses.find((item) => item.id === courseId);

  if (!course) {
    return (
      <main>
        <h1>Course not found</h1>
        <Link to="/courses">Back to courses</Link>
      </main>
    );
  }

  return (
    <main>
      <h1>{course.title}</h1>
      <p>Level: {course.level}</p>
      <Link to="/courses">Back to courses</Link>
    </main>
  );
}

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/courses" element={<CourseList />} />
        <Route path="/courses/:courseId" element={<CourseDetails />} />
      </Routes>
    </BrowserRouter>
  );
}

export default App;
```

Test `/courses/react-basics`, `/courses/router-paths`, and `/courses/no-such-course`. Then add a third course yourself. If your installed React Router version uses a different package import for browser APIs, adjust the imports to match that project’s setup.

## Chapter checklist

- [ ] I can explain why `:productId` is dynamic and `productId` is its parameter key.
- [ ] I can read one or more route parameters with `useParams`.
- [ ] I know parameter values are strings and validate conversions.
- [ ] I handle unknown IDs rather than assuming a record exists.
- [ ] I can create a list link that points to the correct detail URL.

## Further reading

- [React Router: Declarative routing and dynamic segments](https://reactrouter.com/start/declarative/routing)
- [React Router: `useParams` API](https://reactrouter.com/api/hooks/useParams)
- [React Router: URL values](https://reactrouter.com/start/declarative/url-values)
