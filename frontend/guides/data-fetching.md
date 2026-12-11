# 🔌 API & data fetching

Server state is **generated, never hand-written**. The OpenAPI document is the contract; Orval turns
it into typed TanStack Query hooks; nobody calls `fetch` directly.

## Orval setup

The API module owns the whole pipeline:

```
modules/api/            # or packages/api in a monorepo
    open-api/           # the OpenAPI documents (committed)
    codegen/            # generated output (committed, never edited)
        <project-name>/
            endpoints.ts
            model/
    fetcher/            # the mutator Orval calls
    components/         # AppQueryProvider, QueryLoader, QueryError
    hooks/              # useInvalidateQuery
    constants/          # query and mutation keys
    index.ts            # re-exports codegen + everything above
```

Generate one namespace per API the app talks to, and build the output config from a factory so the
namespaces cannot drift:

```typescript
type ApiNamespace = '<project-name>' | '<third-party-api>';

const outputDirectory = './src/modules/api/codegen';

const createOutput = (namespace: ApiNamespace) =>
    ({
        target: `${outputDirectory}/${namespace}/endpoints.ts`,
        schemas: `${outputDirectory}/${namespace}/model`,
        client: 'react-query',
        clean: true,
        indexFiles: true,

        override: {
            mutator: {
                path: './src/modules/api/fetcher/fetcher.ts',
                name: fetcherByNamespace[namespace],
            },
        },
    }) as const satisfies Options['output'];

export default defineConfig({
    api: { input: './src/modules/api/open-api/<project-name>-openapi.json', output: createOutput('<project-name>') },
    '<third-party-api>': { input: './src/modules/api/open-api/<third-party-api>-openapi.json', output: createOutput('<third-party-api>') },
});
```

Notes that matter:

- `clean: true` — deleted endpoints disappear instead of lingering as dead hooks.
- `client: 'react-query'` — the generated hooks *are* the query layer, not a layer under it.
- `override.mutator` — every request goes through our own fetcher, so auth, headers and error
  handling exist in exactly one place.
- **Commit the generated code.** CI, typecheck and review all need it, and a diff on `codegen/` is
  the clearest possible signal that the backend contract moved.

Regenerate with a script that also formats, so the diff is real changes and not whitespace:

```jsonc
"generate:api": "orval && prettier --write ./src/modules/api/codegen/**/*.ts"
```

## The fetcher (mutator)

One fetcher per API namespace, built on [`ky`](https://github.com/sindresorhus/ky) **v2** over the
platform `fetch`. The snippets below need v2: ky 1.x passes hook arguments positionally and has no
`error.data`. Create the instance lazily and reuse it:

```typescript
let kyInstance: KyInstance | null = null;

export const api = () => {
    if (!kyInstance) {
        kyInstance = ky.create({
            timeout: 30000,
            // TanStack Query owns retries; ky only re-sends a request after a token refresh
            retry: { limit: 1, methods: [] },
        });
    }

    return kyInstance;
};
```

**Turn off ky's own retries.** By default ky retries `GET`, `PUT` and `DELETE` twice on
408/429/5xx. TanStack Query retries a failed query three times on top of that, so leaving both on
turns one failure into up to twelve requests. `methods: []` switches ky's retries off, and
`limit: 1` leaves room for the one forced retry after a token refresh (below).

The mutator Orval calls builds the query string, sends the body and unwraps the response:

```typescript
const isRawBody = (data: unknown) =>
    data instanceof FormData || data instanceof URLSearchParams || data instanceof Blob;

export const fetcher = async <TData>({ url, method, params, data, headers, signal }: MutatorConfig) => {
    const query = stringify(params, { encode: false, arrayFormat: 'comma', addQueryPrefix: true });

    const response = await api()(`${url}${query}`, {
        method,
        headers,
        signal,
        ...(isRawBody(data) ? { body: data } : { json: data }),
    });

    const text = await response.text();

    return { data: text ? (JSON.parse(text) as TData) : null, response };
};
```

- Build the query with `qs` and append it to the URL yourself. ky's `searchParams` option goes
  through `URLSearchParams`, which encodes the commas of `arrayFormat: 'comma'` as `%2C`.
- Send `FormData`, `URLSearchParams` and `Blob` as `body`, everything else as `json`. `json` runs
  `JSON.stringify`, which turns an upload's `FormData` into `{}`.
- Read the body as text and parse only when there is one. An empty `201` or `202` is a success, and
  `response.json()` would throw on it.
- The mutator returns `{ data, response }` — keeping the raw `Response` means headers (pagination,
  correlation ids) stay reachable without a second mechanism.
- A non-2xx response throws `HTTPError`. Its body is already parsed in `error.data`, so read that,
  not `error.response.json()`.

Auth belongs here, not at call sites: attach the bearer token before the request, and handle `401`
by refreshing once and retrying, or logging out when there is no refresh token:

```typescript
let refreshPromise: Promise<string | null> | null = null;

// Every request that hit the same expired token waits for one refresh
const refreshOnce = () => {
    refreshPromise ??= refreshAccessToken().finally(() => {
        refreshPromise = null;
    });

    return refreshPromise;
};

ky.create({
    // ...
    hooks: {
        beforeRequest: [
            async ({ request }) => {
                const token = await getAccessToken();

                if (token) {
                    request.headers.set('Authorization', `Bearer ${token}`);
                }
            },
        ],
        afterResponse: [
            async ({ request, response, retryCount }) => {
                if (response.status !== 401 || retryCount > 0) {
                    return;
                }

                // logs out and returns null when there is no refresh token
                const token = await refreshOnce();

                if (!token) {
                    return;
                }

                const headers = new Headers(request.headers);
                headers.set('Authorization', `Bearer ${token}`);

                return ky.retry({ request: new Request(request, { headers }) });
            },
        ],
    },
});
```

- **`await` the token.** The storage accessors are async; without `await` the header reads
  `Bearer [object Promise]`.
- **One refresh for everyone.** A screen with three queries gets three 401s at once. With refresh
  token rotation, three parallel refreshes means the first wins and the other two log the user out.
- **`beforeRequest` runs once, not on retries** — that is why the retry carries its own `Request`
  with the new header. The `retryCount > 0` guard stops a refresh loop when the new token is
  rejected too. A forced `ky.retry()` ignores `retry.methods`, so `methods: []` does not block it.

On web with httpOnly cookie auth (see [Secrets & environment](./secrets-and-env.md)) the app never
holds a token: drop both hooks and set `credentials: 'include'` on the instance instead.

In a monorepo, keep the API package free of app-specific knowledge by injecting it at startup:

```typescript
initializeApi({
    baseUrl: process.env.EXPO_PUBLIC_API_ORIGIN,
    getHeaders: getAuthHeaders,
    onUnauthorized: handleUnauthorized,
});
```

## Using the generated hooks

Import from the API module barrel — never from a path inside `codegen/`:

```tsx
import { useGetApiV1Products, usePostApiV1Cart, getGetApiV1ProductsQueryKey } from '~modules/api';
```

Wrap the generated hook in a module hook when there is anything to say about it (an `enabled`
condition, a `select`, defaults). Otherwise use it directly:

```typescript
export const useProducts = (categoryId: number) =>
    useGetApiV1Products({ categoryId }, { query: { enabled: Boolean(categoryId) } });
```

Render with the wrappers rather than early returns — see
[Components & hooks](./components-and-hooks.md#loading-and-error-states-are-components-not-early-returns).

## Query keys

Generated endpoints bring their own keys; use the generated getter and never retype the string:

```typescript
// BAD - a typo here silently invalidates nothing
queryClient.invalidateQueries({ queryKey: ['/api/v1/products'] });

// GOOD
queryClient.invalidateQueries({ queryKey: getGetApiV1ProductsQueryKey() });
```

Queries that are *not* generated (derived, composed, or client-only) get a key from an enum, so the
set of keys is enumerable and greppable:

```typescript
export enum QueryKey {
    CURRENT_LANGUAGE = 'currentLanguage',
    ORDER_SUMMARY = 'orderSummary',
}
```

## Invalidation

Invalidate from the mutation that caused the change — the mutation knows what it invalidated, the
screen does not:

```typescript
usePostApiV1Cart({
    mutation: {
        onSuccess: () => {
            queryClient.invalidateQueries({ queryKey: getGetApiV1CartQueryKey() });
        },
    },
});
```

For non-generated keys use the shared `useInvalidateQuery` hook, which handles both bare keys and
keys with arguments:

```typescript
const { invalidateQuery, invalidateQueries } = useInvalidateQuery();

// keys without arguments
await invalidateQueries([QueryKey.ORDER_SUMMARY, QueryKey.CURRENT_LANGUAGE]);

// keys with arguments
await invalidateQueries([
    [QueryKey.ORDER_SUMMARY, orderId],
    [QueryKey.FILTER_ROW_ITEMS, categoryId],
]);
```

## The query client

One `QueryClient`, created once and provided at the root. Log cache-level failures centrally instead
of adding an `onError` to every call:

```tsx
const isUnauthorized = (error: unknown) => isHTTPError(error) && error.response.status === 401;

export function AppQueryProvider({ children, dehydratedState, queryClientConfig = {} }: AppQueryProviderProps) {
    const [queryClient] = useState(
        () =>
            new QueryClient({
                queryCache: new QueryCache({ onError: (error, query) => logger.error(error, query) }),
                mutationCache: new MutationCache({ onError: error => logger.error(error) }),
                defaultOptions: {
                    queries: {
                        retry: (failureCount, error) => !isUnauthorized(error) && failureCount < 3,
                    },
                },
                ...queryClientConfig,
            }),
    );

    return <QueryClientProvider client={queryClient}>{children}</QueryClientProvider>;
}
```

- **Never retry a `401`.** The fetcher has already refreshed and retried once. Each query retry
  would start a fresh ky call and refresh again.
- Pass a function to `useState`, so the client is created once and not thrown away on every render.

Endpoints with side effects need explicit defaults. If calling an endpoint *does* something — writes
an audit entry, registers a login — it must not refetch on every mount:

```typescript
queryClient.setQueryDefaults(getGetUserContextQueryKey(), { staleTime: Infinity });
```

## Rules

- ❌ Never call `fetch` or a HTTP client directly from a component or feature hook.
- ❌ Never edit anything under `codegen/` — the next generation overwrites it.
- ❌ Never hand-write a query key that a generator already provides.
- ✅ Regenerate and commit `codegen/` whenever the OpenAPI document changes.
- ✅ Keep auth, headers, timeouts and 401 handling in the fetcher, in one place.
