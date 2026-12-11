# Chapter 020: Forms, `useSubmit`, and HTML `FormData`

## What you will learn

Forms are one of the web's built-in ways to collect and send user input. React Router's `<Form>` keeps that familiar HTML behavior while connecting submissions to route actions. `FormData` reads the submitted fields, and `useSubmit` is available when code needs to submit a form programmatically.

In this chapter you will learn:

- How `<Form>` differs from a plain HTML `<form>`.
- How field `name` attributes become `FormData` entries.
- How route actions read submitted values.
- When to use `useSubmit` and how it targets an action.
- How GET forms differ from mutation forms.

## 1. Start with standard HTML forms

HTML forms work through named controls and a submit button:

```html
<form action="/search" method="get">
  <label>
    Search
    <input name="q">
  </label>
  <button type="submit">Find</button>
</form>
```

The `name` attribute is important. A control without a name is not included as a named field in the form submission. Submitting with `method="get"` puts the form values in the URL query string, such as `/search?q=router`.

React Router's `<Form>` uses the same HTML form concepts, then enhances the submission through the router when JavaScript is active.

## 2. Use React Router's `<Form>`

Import `<Form>` from `react-router` and choose the route action with its `action` prop. If no `action` is specified, the current route is used.

```jsx
import { Form } from "react-router";

function CreateNoteForm() {
  return (
    <Form method="post" action="/notes">
      <label>
        Note title
        <input name="title" required />
      </label>
      <button type="submit">Create note</button>
    </Form>
  );
}
```

The matching route needs an `action` function. Chapter 019 introduced actions; here we focus on the form payload.

## 3. Read values with `request.formData()`

The action receives a Fetch API `Request`. Call `request.formData()` to get a `FormData` object:

```js
export async function action({ request }) {
  const formData = await request.formData();
  const title = formData.get("title");
  const description = formData.get("description");

  return createNote({ title, description });
}
```

`FormData.get(name)` returns a `FormDataEntryValue` (text or a file) or `null` if there is no matching entry. Check its type before treating it as text:

```js
const titleValue = formData.get("title");
const title = typeof titleValue === "string" ? titleValue.trim() : "";
```

For repeated controls with the same name, use `.getAll()`:

```js
const tagValues = formData.getAll("tag");
const tags = tagValues.filter((value) => typeof value === "string");
```

Always validate form values on the server or in the trusted action layer. Browser HTML validation improves usability, but users can bypass it.

## 4. A complete form and action

```jsx
// routes/notes.jsx
import { Form, useActionData, useLoaderData } from "react-router";

export async function loader() {
  return noteStore.list();
}

export async function action({ request }) {
  const formData = await request.formData();
  const value = formData.get("title");
  const title = typeof value === "string" ? value.trim() : "";

  if (title.length < 2) {
    return { error: "Enter a title with at least two characters." };
  }

  await noteStore.create({ title });
  return { ok: true };
}

export default function NotesPage() {
  const notes = useLoaderData();
  const actionData = useActionData();

  return (
    <main>
      <h1>Notes</h1>
      <Form method="post">
        <label>
          New note
          <input name="title" required minLength={2} />
        </label>
        {actionData?.error && <p role="alert">{actionData.error}</p>}
        <button type="submit">Add note</button>
      </Form>
      <ul>
        {notes.map((note) => <li key={note.id}>{note.title}</li>)}
      </ul>
    </main>
  );
}
```

This example shows the path from an input's `name` to `formData.get`, then through validation and a mutation. After a successful action, the loader revalidates by default so the list can show the new note.

## 5. GET forms for search

Use GET for searches and filters that should be visible in the URL:

```jsx
import { Form } from "react-router";

function SearchForm() {
  return (
    <Form method="get" action="/products">
      <label>
        Search products
        <input name="q" />
      </label>
      <label>
        Category
        <select name="category" defaultValue="all">
          <option value="all">All categories</option>
          <option value="home">Home</option>
          <option value="books">Books</option>
        </select>
      </label>
      <button type="submit">Search</button>
    </Form>
  );
}
```

The browser submits the named values as query parameters, such as `/products?q=lamp&category=home`. The route loader can read them from `new URL(request.url).searchParams`.

Use POST for a create/update/delete operation. A GET request should not perform a mutation; GET URLs can be bookmarked, revisited, prefetched, or crawled.

## 6. Imperative submissions with `useSubmit`

`useSubmit` is an imperative version of `<Form>`. It can submit a form element from an event handler or submit data from code:

```jsx
import { Form, useSubmit } from "react-router";

function LiveFilterForm() {
  const submit = useSubmit();

  return (
    <Form method="get" action="/products">
      <label>
        Filter
        <input
          name="q"
          onChange={(event) => submit(event.currentTarget.form)}
        />
      </label>
    </Form>
  );
}
```

You can also submit a plain object directly:

```jsx
function FinishQuizButton() {
  const submit = useSubmit();

  return (
    <button
      type="button"
      onClick={() => submit(
        { completed: "true" },
        { action: "/quiz/finish", method: "post" },
      )}
    >
      Finish quiz
    </button>
  );
}
```

Use `useSubmit` when submission is triggered by logic that is not a normal form submit button, such as an autosubmit interaction or timer. For ordinary forms, `<Form>` is usually simpler and more accessible.

By default, `useSubmit` performs a navigation submission. If you need a submission that does not navigate, use `useFetcher`/`fetcher.submit`; that is covered in Chapter 023.

## 7. Files and encoding

For file uploads, use a file input and the appropriate form encoding. The action will receive a `File` entry from `FormData`:

```jsx
<Form method="post" encType="multipart/form-data">
  <label>
    Choose a profile image
    <input type="file" name="avatar" accept="image/*" />
  </label>
  <button type="submit">Upload</button>
</Form>
```

```js
const formData = await request.formData();
const avatar = formData.get("avatar");
if (avatar instanceof File && avatar.size > 0) {
  // Validate size and content, then process/store securely.
}
```

File handling requires server-side size, content, and authorization checks. Do not trust the filename or browser-provided content type. We will not build a complete upload pipeline in this chapter.

## 8. Progressive enhancement

React Router's `<Form>` is designed to work with standard form semantics. In Framework/server-rendered apps, a form can provide basic browser behavior before JavaScript loads, then become router-enhanced after hydration. That improves resilience compared with a custom click handler that only works after JavaScript runs.

Use labels, buttons, input types, and native constraints thoughtfully. Keep the action capable of processing the request independently of assumptions that only exist in client state.

## 9. Common mistakes

| Mistake | Better approach |
| --- | --- |
| Forgetting `name` on an input | Add a name so the value appears in `FormData`. |
| Calling `formData.get()` without awaiting `request.formData()` | Await the form data first. |
| Assuming every value is a string | Check whether it is a string or `File`, and handle `null`. |
| Using GET for a database mutation | Use POST or another mutation method. |
| Using POST for a shareable search unnecessarily | Use GET so filters are represented in the URL. |
| Using `useSubmit` for every ordinary form | Prefer `<Form>` for normal user-submitted forms. |
| Trusting browser validation as security | Validate and authorize in the action/server. |
| Treating file names as safe | Validate uploaded file content, size, and permissions on the server. |

## 10. Practice exercises

### Exercise 1: Find the missing form value

An action reads `formData.get("email")`, but the input is `<input type="email">`. Why is the result `null`?

**Answer:** The input has no `name="email"`. Add `<input type="email" name="email">`.

### Exercise 2: Choose GET or POST

Should a product search use GET or POST if the search should be bookmarkable?

**Answer:** GET, so the search values appear in the URL query string.

### Exercise 3: Read repeated fields

The form contains several checkboxes named `topics`. Which `FormData` method reads all their values?

**Answer:** `formData.getAll("topics")`.

### Exercise 4: Validate an unknown value

Why should `formData.get("title")` be checked before calling `.trim()`?

**Answer:** It can be `null` or a `File`, not necessarily a string. Check `typeof value === "string"` first.

### Exercise 5: Pick the right submission API

A user presses a visible “Save” button on a form. Which is clearer: `<Form>` or `useSubmit` from a custom click callback?

**Answer:** `<Form>` is clearer for an ordinary form submission. Use `useSubmit` when code needs to trigger submission imperatively.

## 11. Coding challenge: a book search and add form

Create a `/books` route with a GET search form and a POST add-book form. The GET form should include `q` in the URL. The POST action should read `title` and `author`, reject a blank title, and return a visible error message.

### One possible solution

```jsx
import { Form, useActionData, useLoaderData } from "react-router";

export async function loader({ request }) {
  const url = new URL(request.url);
  const query = (url.searchParams.get("q") ?? "").toLowerCase();
  const books = await bookStore.list();
  return books.filter((book) => book.title.toLowerCase().includes(query));
}

export async function action({ request }) {
  const formData = await request.formData();
  const titleValue = formData.get("title");
  const authorValue = formData.get("author");
  const title = typeof titleValue === "string" ? titleValue.trim() : "";
  const author = typeof authorValue === "string" ? authorValue.trim() : "";

  if (!title) return { error: "A book title is required." };
  await bookStore.create({ title, author });
  return { ok: true };
}

export default function BooksPage() {
  const books = useLoaderData();
  const actionData = useActionData();

  return (
    <main>
      <h1>Books</h1>
      <Form method="get">
        <label>Search <input name="q" /></label>
        <button type="submit">Search</button>
      </Form>
      <Form method="post">
        <label>Title <input name="title" required /></label>
        <label>Author <input name="author" /></label>
        {actionData?.error && <p role="alert">{actionData.error}</p>}
        <button type="submit">Add book</button>
      </Form>
      <ul>{books.map((book) => <li key={book.id}>{book.title}</li>)}</ul>
    </main>
  );
}
```

Attach both `loader` and `action` to the `/books` route. In a real app, enforce permissions and persist the book on a server. Verify that search updates the URL and that a valid create refreshes the list.

## Chapter checklist

- [ ] I can explain how `<Form>` enhances an HTML form.
- [ ] I give form controls names and read them with `FormData`.
- [ ] I choose GET for URL-based search and POST for mutations.
- [ ] I know when to use `<Form>` versus `useSubmit`.
- [ ] I validate input, file uploads, and permissions in trusted code.

## Further reading

- [React Router: `<Form>`](https://reactrouter.com/api/components/Form)
- [React Router: `useSubmit`](https://reactrouter.com/api/hooks/useSubmit)
- [React Router: Actions](https://reactrouter.com/start/data/actions)
