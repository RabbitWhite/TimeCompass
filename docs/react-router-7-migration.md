# React Router 6 to 7: migration notes

Written for TimeCompass (Sprint 2 M3, 2026-12-10) and for reuse in Poem Book.
Section 2 applies to any project. Section 3 applies only to projects that, like
TimeCompass, load libraries at runtime through an import map.

## 1. Versions

| Package            | Before                                            | After                  |
|--------------------|---------------------------------------------------|------------------------|
| Router             | react-router-dom `^6.26.0` (installed: 6.30.6)    | react-router `7.18.7`  |
| react              | `^18.3.1` (installed: 18.3.1)                     | `18.3.1`               |
| react-dom          | `^18.3.1` (installed: 18.3.1)                     | `18.3.1`               |
| Runtime import map | react@18, react-dom@18, react-router-dom@6        | exact versions, above  |

Why: react-router-dom 6.30.x is affected by GHSA-x8j4-g9rr-8j87 and other
advisories fixed only in react-router 7.18.3 and later. React stays on 18;
react-router 7.18.7 accepts React 18 or later. It needs Node 20 or later.

## 2. Generic steps

1. Swap the package:

   ```bash
   npm uninstall react-router-dom
   npm install --save-exact react-router@7.18.7
   ```

   In v7, react-router-dom is only a thin re-export of react-router, so import
   from react-router directly.

2. Change the import specifier in every file:

   ```diff
   -import { useNavigate } from 'react-router-dom';
   +import { useNavigate } from 'react-router';
   ```

   `HashRouter`, `Routes`, `Route`, `Navigate`, `useLocation`, `useNavigate` and
   `useParams` are all exported from react-router under the same names.

3. Check the v7 behaviour changes:

   - **Navigations are wrapped in `React.startTransition`.** This matters mainly
     where a page suspends (`React.lazy`, `Suspense`) or code expects navigation
     to render synchronously.
   - **Relative paths inside splat routes** (such as `path="files/*"`) resolve
     differently. Find them by searching for `path=` values that end in `*`.

   Neither affects TimeCompass: it has no splat routes, uses only absolute
   navigation paths, and has no lazily loaded pages.

4. Search for leftovers: `grep -rn react-router-dom src` should find nothing.

## 3. TimeCompass-specific steps

**Import map.** `build-cdn.sh` writes an import map that loads libraries from
esm.sh. Each entry is pinned to the exact version in `package.json`. When a
version changes, change both places together.

**External flag.** The react-router URL carries `?external=react,react-dom`, so
it uses the page's own React. Without it, esm.sh can supply a second React, and
two React instances break Context.

**Stubs retired.** `cdn-types/` held hand-written types for builds without
`node_modules`. CI now type-checks against the installed packages, so the stubs
were removed. The build needs `npm ci` first.

**Service worker and the `react-router-dom` alias.** The service worker fetches
page navigations (`index.html`) from the network first, but serves cached
JavaScript first. On the first visit after a deploy, a returning user can get the
new `index.html`, with the new import map, alongside the old cached JavaScript.
That JavaScript still imports `react-router-dom`. If the new map has no such
entry, the import fails and the page is blank until a reload after the new
service worker takes over.

To prevent this, the map keeps an alias:

```json
"react-router-dom": "https://esm.sh/react-router@7.18.7?external=react,react-dom"
```

It points to the same URL as `react-router`, so both names give one router
instance. It may be removed only in a later release that changes the import map
again. General rule: when renaming or removing an import-map entry, keep the old
name as an alias.

A fresh browser profile cannot show this problem. To test it, load the old build,
let its service worker install, switch the server to the new build, and reload.

## 4. How it is verified

- `npm ci`, `npm ls` and `npm audit` (0 vulnerabilities).
- `tsc -p tsconfig.cdn.json --noEmit` under TypeScript 5.9.3 and 7.0.2, and `tsc -b`.
- `build-cdn.sh` output compared with a build from before the change. Only the 7
  import lines, the import map and the service-worker cache stamp may differ.
- The service-worker critical-file check from CI, and a `vite build`.
- HTTP status of every pinned esm.sh URL.
- A manual browser check before the PR: the upgrade path described in section 3,
  then every page, browser back and a timer.

The raw results are in the mission's evidence file and PR, not in this document.

## 5. Checklist for Poem Book

Poem Book bundles with vite and has no import map, so skip section 3.

- [ ] Node is 20 or later and React is 18 or later.
- [ ] Record a baseline: `npm ls react-router-dom react react-dom`, and a working build.
- [ ] Swap the package and pin it. Check first for a version newer than 7.18.7.
- [ ] Change every `react-router-dom` import to `react-router`.
- [ ] List the router APIs in use and confirm each is exported from react-router.
      If it uses `RouterProvider`, import that from `react-router/dom`.
- [ ] Remove any `future={{ v7_... }}` flags.
- [ ] Look for splat routes, relative links, `React.lazy` and `Suspense` (section 2, step 3).
- [ ] Run the type-check, `npm audit` and `vite build`.
- [ ] In a browser: open every route, use browser back, and check the console.
- [ ] If it has a service worker, also test upgrading from the old build.
