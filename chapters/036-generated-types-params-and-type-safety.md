# Chapter 036: Generated Types, Parameters, and Type Safety

## What you will learn

TypeScript can catch many route mistakes before you run the application. React Router Framework Mode generates types for each route based on your route configuration and module exports. This chapter explains how those generated types work and how to use them for parameters, loaders, actions, and component props.

By the end, you will be able to:

- Import the generated `Route` type for a route module.
- Type loader and action arguments.
- Type the props passed to a route component.
- Run type generation and TypeScript checks.
- Recognize what TypeScript can and cannot prove about external data.

## 1. Why route-specific types help

Imagine a route configured as `products/:productId`. The URL `/products/42` gives the route a `productId` parameter. Without route-specific types, it is easy to mistype `params.productId` as `params.productID` and discover the error only later.

React Router can generate types from the route configuration and module. The generated type describes the route's parameters, data function arguments, and component props. This means the route definition and TypeScript can work together instead of keeping separate handwritten declarations in sync.

## 2. Import the generated `Route` type

For a route module such as `app/routes/products.$productId.tsx`, the generated type is commonly imported like this:

```tsx
import type { Route } from "./+types/products.$productId";
```

The `+types` path is generated. It is not normally a file you write by hand. The route's name in the import must match the generated module name for your route file. Use your editor's auto-import when it finds the right generated type.

## 3. Type loader arguments and route parameters

Use the generated `Route.LoaderArgs` type for a Framework Mode loader:

```ts
import type { Route } from "./+types/products.$productId";

export async function loader({ params }: Route.LoaderArgs) {
  const productId = params.productId;
  return { productId };
}
```

Because the route is `products/:productId`, TypeScript understands that the parameter key is `productId`. Route parameters are strings because they come from the URL. If an ID should be a number, validate and convert it:

```ts
const productId = Number(params.productId);

if (!Number.isInteger(productId) || productId < 1) {
  throw new Response("Invalid product ID", { status: 400 });
}
```

Never assume that a URL parameter is safe just because its route matched. URLs are user input.

## 4. Type route component props

Use `Route.ComponentProps` for the default route component:

```tsx
import type { Route } from "./+types/products.$productId";

export async function loader({ params }: Route.LoaderArgs) {
  const product = await getProduct(params.productId);
  return { product };
}

export default function ProductPage({
  loaderData,
  params,
}: Route.ComponentProps) {
  return (
    <main>
      <h1>{loaderData.product.name}</h1>
      <p>Product code: {params.productId}</p>
    </main>
  );
}
```

The component's props are connected to what the route module exports. If you change the data returned by the loader, type generation can update the inferred `loaderData` type.

## 5. The generated type follows the returned data

For example, if the loader returns:

```ts
export async function loader() {
  return {
    message: "Welcome",
    count: 3,
  };
}
```

then the component can use `loaderData.message` as a string and `loaderData.count` as a number. If you accidentally write `loaderData.count.toUpperCase()`, TypeScript should report a type error because numbers do not have that string method.

This inference is useful, but TypeScript does not validate a remote API response at runtime. If you parse untrusted JSON, validate its shape before treating it as trusted data. Type assertions such as `response.json() as Product` do not check the actual response.

## 6. Type actions and client functions

Framework Mode generates argument types for other route functions as well:

```ts
export async function action({ request, params }: Route.ActionArgs) {
  const formData = await request.formData();
  // Validate each submitted value before using it.
}
```

The generated type tells TypeScript about the function arguments. It does **not** make form input trustworthy. A browser user can change or omit form fields, so the action must check values, authentication, and permission.

Other generated types can include `Route.ClientLoaderArgs`, `Route.ClientActionArgs`, `Route.ErrorBoundaryProps`, and `Route.HydrateFallbackProps`, depending on the route features you use.

## 7. How type generation runs

The React Router Vite plugin keeps route types up to date during the normal development workflow. If you run type checking separately, generate route types before invoking TypeScript:

```json
{
  "scripts": {
    "typecheck": "react-router typegen && tsc"
  }
}
```

Then run:

```bash
npm run typecheck
```

Some projects use multiple TypeScript configuration files. Use the config that includes the application route files. The exact generated starter may already include a typecheck script, so check `package.json` before adding another one.

## 8. Generated files and Git

React Router generates types under `.react-router/`. This directory is managed by the tooling and should normally be listed in `.gitignore`, rather than committed as handwritten application source.

```gitignore
.react-router/
```

The source of truth is your route configuration and route module. The generated types can be recreated from those files. If imports from `./+types/...` fail, start the dev server or run the project's type-generation command, and check the `tsconfig` setup described in the official guide.

## 9. Type safety has limits

Generated types describe the structure React Router can infer from your app. They do not guarantee:

- A database record exists.
- A user is authorized to access that record.
- A form field is present or valid.
- A JSON response from an external API has the shape you expected.
- A `params` string represents a valid numeric ID.

Use runtime checks where values cross trust boundaries: URL parameters, form data, cookies, external API responses, database results, and user identity. A type can help make the checked result safe to use, but the check itself still matters.

## 10. Common mistakes

| Mistake | Better approach |
| --- | --- |
| Writing a broad `any` type for every route prop | Use the generated `Route.ComponentProps` for that route. |
| Guessing the generated type path | Use the route module's generated `./+types/...` path or editor auto-import. |
| Editing files in `.react-router/` | Change route configuration or module source and regenerate types. |
| Running `tsc` before route types exist | Run `react-router typegen` first, usually through the `typecheck` script. |
| Believing a type assertion validates API JSON | Parse and validate the response at runtime. |
| Treating route params as numbers | URL params are strings; parse and validate them. |
| Assuming a typed action makes submitted data safe | Validate every submitted value on the server. |
| Committing generated types to avoid setup problems | Ignore generated output and make sure the project can regenerate it. |

## 11. Practice exercises

### Exercise 1: Select the type

Which generated type belongs on a Framework Mode loader's arguments?

**Answer:** `Route.LoaderArgs`.

### Exercise 2: Parameter value

For the route `orders/:orderId`, what is the TypeScript type of `params.orderId`?

**Answer:** It is a string, because the value came from a URL segment.

### Exercise 3: Component props

What generated type can type a route's default component props?

**Answer:** `Route.ComponentProps`.

### Exercise 4: Runtime data

Does `await response.json() as Product` validate that the server actually returned a valid `Product`?

**Answer:** No. A type assertion only tells TypeScript what you claim the value is. Validate external data at runtime.

### Exercise 5: Generated folder

Should `.react-router/` normally be edited by hand?

**Answer:** No. It is generated output. Edit the route source and regenerate the types instead.

## 12. Challenges with solutions

### Challenge A: Type a product loader

For a route `products/:productId`, write a typed loader that returns a product's ID and name, then use those values in a typed component.

**One solution:**

```tsx
import type { Route } from "./+types/products.$productId";

export async function loader({ params }: Route.LoaderArgs) {
  const product = await getProduct(params.productId);
  if (!product) throw new Response("Not found", { status: 404 });
  return { id: product.id, name: product.name };
}

export default function ProductPage({
  loaderData,
}: Route.ComponentProps) {
  return <h1>{loaderData.name} ({loaderData.id})</h1>;
}
```

The `getProduct()` implementation is application-specific. Validate the parameter and enforce any access rules in the real loader.

### Challenge B: Validate a numeric parameter

Convert `params.invoiceId` to a positive integer and reject invalid input.

**One solution:**

```ts
const invoiceId = Number(params.invoiceId);

if (!Number.isInteger(invoiceId) || invoiceId <= 0) {
  throw new Response("Invalid invoice ID", { status: 400 });
}
```

The conversion does not replace authorization: after the ID is valid, the loader must still verify that the current user can view that invoice.

### Challenge C: Add a typecheck script

Add a `typecheck` script that generates route types before TypeScript runs.

**Answer:** Add this entry to `package.json`'s `scripts` object, preserving its other scripts:

```json
"typecheck": "react-router typegen && tsc"
```

Then run `npm run typecheck`. If your template uses a specific `tsconfig` or command, follow that template's instructions.

## Chapter recap

- Framework Mode generates route-specific types from route configuration and route-module exports.
- Use `Route.LoaderArgs`, `Route.ActionArgs`, and `Route.ComponentProps` for common function signatures.
- URL parameters remain strings and need runtime validation when they represent IDs or constrained values.
- Generated types improve compile-time feedback but do not validate form, database, or external API data at runtime.
- Generate types before standalone TypeScript checks, and keep generated `.react-router/` output out of normal source control.

## Further reading

- [React Router Type Safety](https://reactrouter.com/explanation/type-safety)
- [Route Module Type Safety](https://reactrouter.com/how-to/route-module-type-safety)
- [Route Module API](https://reactrouter.com/start/framework/route-module)

## What's next

Chapter 037 explains server rendering, hydration, and how to avoid browser-only code running on the server.
