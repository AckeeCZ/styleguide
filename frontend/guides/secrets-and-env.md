# 🔑 Secrets & environment

Where a secret is stored depends on the platform; how the app treats it does not. This guide is the
platform-agnostic half:

- **React Native** — credentials go in the Keychain / Keystore, see
  [Secure storage](./react-native/secure-storage.md).
- **Web** — the app should not hold the token at all: an httpOnly cookie set by the backend, never
  `localStorage`. The fetcher then sends `credentials: 'include'` instead of an `Authorization`
  header (see [API & data fetching](./data-fetching.md#the-fetcher-mutator)), and the token
  accessors below do not exist.

## Wrap the storage, don't call it inline

Every key gets a typed accessor in one module, so no component ever types a key string. The example
is React Native's `expo-secure-store`; on another platform only the import and the three calls
change, the accessor names and signatures stay:

```typescript
import * as SecureStore from 'expo-secure-store';

export enum SecureStorageKey {
    ACCESS_TOKEN = 'accessToken',
    REFRESH_TOKEN = 'refreshToken',
}

export const getAccessToken = () => SecureStore.getItemAsync(SecureStorageKey.ACCESS_TOKEN);
export const setAccessToken = (token: string) => SecureStore.setItemAsync(SecureStorageKey.ACCESS_TOKEN, token);
export const removeAccessToken = () => SecureStore.deleteItemAsync(SecureStorageKey.ACCESS_TOKEN);
```

Keys live in an enum, accessors are `get` / `set` / `remove` triples, and the storage library is
imported in exactly one folder. Swapping one storage for another is then a change in one file instead
of a search across the app.

The fetcher reads tokens through these accessors — see
[API & data fetching](./data-fetching.md#the-fetcher-mutator).

## Logout clears everything

Logging out removes every stored secret, resets every Zustand store and clears the query cache.
Anything you forget becomes the next user's data:

```typescript
export const logout = async () => {
    await Promise.all([removeAccessToken(), removeRefreshToken(), removeUserIdent()]);

    useAuthStore.getState().reset();
    queryClient.clear();
};
```

## Environment variables are not secrets

Anything with the framework's public prefix — `EXPO_PUBLIC_`, `NEXT_PUBLIC_`, `VITE_` — is **compiled
into the bundle** and readable by anyone with the app. API origins and public keys are fine; API
secrets, private keys and signing credentials are not — those belong on the backend or in the CI /
build service's secrets (EAS secrets on Expo).

Validate the environment at startup so a missing variable fails immediately and loudly, instead of
surfacing as `undefined` in a URL:

```typescript
export const env = createEnv({
    clientPrefix: 'EXPO_PUBLIC_',
    client: {
        EXPO_PUBLIC_API_ORIGIN: z.url(),
        EXPO_PUBLIC_SENTRY_DSN: z.string(),
    },
    runtimeEnv: {
        EXPO_PUBLIC_API_ORIGIN: process.env.EXPO_PUBLIC_API_ORIGIN,
        EXPO_PUBLIC_SENTRY_DSN: process.env.EXPO_PUBLIC_SENTRY_DSN,
    },
    emptyStringAsUndefined: true,
});
```

Import `env` everywhere instead of touching `process.env` directly, and never commit `.env.local` —
commit a `.env.local.sample` that documents each variable.

## Rules

- ❌ Never put a token, password or PIN in Zustand, `localStorage`, or a query cache that is persisted.
- ❌ Never log a token — not even at `debug` level. Log that a refresh happened, not what it returned.
- ❌ Never read `process.env` outside the env config.
- ✅ One accessor module per storage, keys in an enum.
- ✅ Clear secrets, stores and query cache on logout.
