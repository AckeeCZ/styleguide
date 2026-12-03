# 🔐 Secure storage

Two storages on React Native, and the choice is about **sensitivity, not convenience**.

| Storage                              | Backed by                       | Use for                                            |
| ------------------------------------ | ------------------------------- | -------------------------------------------------- |
| `expo-secure-store`                  | iOS Keychain / Android Keystore | access & refresh tokens, PINs, anything credential |
| `@react-native-async-storage/…`      | plain file on disk              | language, region, onboarding seen, UI preferences  |

The platform-agnostic half — typed accessors, clearing everything on logout, environment variables —
is in [Secrets & environment](../secrets-and-env.md).

## Secrets go in the Keychain

`AsyncStorage` is an unencrypted file. On a rooted or jailbroken device — and in any local backup —
its contents are readable. **Tokens must not live there.**

```typescript
// BAD - a bearer token in plain text on disk
export const setAccessToken = (token: string) => AsyncStorage.setItem(StorageKey.ACCESS_TOKEN, token);

// GOOD - Keychain / Keystore
import * as SecureStore from 'expo-secure-store';

export const setAccessToken = (token: string) =>
    SecureStore.setItemAsync(SecureStorageKey.ACCESS_TOKEN, token);
```

> ⚠️ Older projects may still keep access and refresh tokens in `AsyncStorage`. Migrate when touching
> the auth module, and use `expo-secure-store` from the start in new projects.

## Things to know about `expo-secure-store`

- Values are strings, max ~2 KB per entry. Store the token, not the whole session object.
- Every call is async, on both reads and writes. Design the auth bootstrap around that — a splash
  screen that waits, not a synchronous read.
- It is unavailable on web. Behind a shared interface, give web its own implementation (an
  httpOnly cookie set by the backend is the right answer there — not `localStorage`).
- Deleting the app clears the Keystore on Android; on iOS, Keychain entries can survive a reinstall.
  Clear tokens explicitly on logout rather than trusting the uninstall.

## Rules

- ❌ Never put a token, password or PIN in `AsyncStorage`.
- ✅ Credentials in `expo-secure-store`, everything else in `AsyncStorage` — both behind accessors.
