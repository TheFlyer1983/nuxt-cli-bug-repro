# `/_nuxt/` 404 Error on Dev Server Start

## Bug Description

When starting the Nuxt dev server with a browser tab already open on the page, a 404 error is logged:

```
ERROR [request error] [unhandled] [GET] http://localhost:3000/_nuxt/

at NuxtDevServer.toNodeHandle (node_modules/.pnpm/@nuxt+cli@3.32.0.../dev-KB30iboK.mjs:264:18)

[CAUSE]
{
  status: 404,
}
```

**This is a core Nuxt CLI bug** - it happens with a completely minimal Nuxt project with no additional modules.

## Environment

- Nuxt: 4.3.0
- @nuxt/cli: 3.32.0
- Node: 20.x
- Browser: Chrome (likely affects all browsers)

## Minimal Reproduction

This reproduction contains only:
- `nuxt` as the sole dependency
- No additional modules
- Default configuration

## Steps to Reproduce

1. `pnpm install`
2. `pnpm dev` - Start the dev server
3. Open http://localhost:3000 in browser
4. Stop the dev server (Ctrl+C)
5. Start the dev server again: `pnpm dev`
6. **Observe the `/_nuxt/` 404 error in the terminal**

## Expected Behavior

No error should appear when the dev server starts with a browser tab already open.

## Actual Behavior

The browser's Vite HMR client tries to reconnect when the server comes back up and makes a request to `/_nuxt/` which returns a 404 error.

## Root Cause Analysis

- The **request** comes from Vite's HMR client in the browser trying to reconnect after server restart
- The **error** is thrown by `@nuxt/cli` in `NuxtDevServer.toNodeHandle`
- This is a **Nuxt CLI issue** - the dev server should handle `/_nuxt/` directory requests gracefully instead of throwing an unhandled error

## Notes

- The error does NOT appear if no browser tabs are open when the server starts
- The error is cosmetic and doesn't affect app functionality
- The `/_nuxt/` path is Nuxt-specific (Vite uses `/@vite/` for its own paths)
- **No modules required** - bug occurs with bare Nuxt installation

## Suggested Fix

Nuxt's dev server should either:
1. Handle `/_nuxt/` directory requests gracefully (return 404 silently or redirect)
2. Not throw an unhandled error for this expected browser reconnection behavior
