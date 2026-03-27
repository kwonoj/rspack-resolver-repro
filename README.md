# rspack: `#/*` subpath imports resolved through `"exports"` instead of `"imports"`

## Environment

- **rspack**: `@rspack/core@^1.7.10`
- **Node.js**: 20+
- **OS**: macOS / Linux

## Description

When a `package.json` declares both `"imports"` and `"exports"` fields, rspack incorrectly resolves `#/*` subpath import specifiers through the `"exports"` resolution algorithm instead of the `"imports"` resolution algorithm.

Per the [Node.js subpath imports spec](https://nodejs.org/api/packages.html#subpath-imports), specifiers starting with `#` must be resolved via the `"imports"` field of `package.json`, not `"exports"`.

## Reproduction

```bash
cd repro
npm install
npm run build
```

## Expected Behavior

`import('#/main')` in `src/index.ts` should resolve to `./src/main.ts` via the `"imports"` field:

```json
{
  "imports": {
    "#/*": ["./src/*", "./src/*.ts", "./src/*.tsx"]
  }
}
```

The build should succeed.

## Actual Behavior

rspack produces:

```
ERROR in ./src/index.ts
  × Invalid module "#/main" specifier is not a valid subpath for the "exports" resolution of /path/to/package.json
  help: Did you mean './#/main'?
```

rspack is incorrectly routing the `#/main` specifier through the `"exports"` field, which only exposes `"./package.json"`:

```json
{
  "exports": {
    "./package.json": "./package.json"
  }
}
```

## Workaround

Removing the `"exports"` field from `package.json` allows the build to succeed, confirming the `"imports"` resolution itself works — the bug is specifically in how rspack dispatches `#`-prefixed specifiers when `"exports"` is present.

## Analysis

The issue appears to be in rspack's (or `enhanced-resolve`'s) module resolution pipeline. When encountering a `#`-prefixed specifier:

1. ✅ It should check `"imports"` field in the nearest `package.json`
2. ❌ Instead, it appears to check `"exports"` field first (or instead)

This is a deviation from the Node.js resolution algorithm defined in:

- [Node.js Package Imports](https://nodejs.org/api/packages.html#subpath-imports)
- [Node.js ESM Resolution Algorithm](https://nodejs.org/api/esm.html#resolution-algorithm)

The relevant section states:

> If specifier starts with "#", then...
>
> 1. Set packageURL to the result of LOOKUP_PACKAGE_SCOPE(parentURL)
> 2. If packageJSON.imports is not null, let imports = packageJSON.imports
> 3. Let resolved = PACKAGE_IMPORTS_RESOLVE(specifier, imports, packageURL)

At no point should `"exports"` be consulted for `#`-prefixed specifiers.

## Key Observation

The `#/*` pattern (bare hash + slash) appears to be the trigger. Other projects in our monorepo using `#package-name/*` patterns (e.g., `#verity/*`, `#api/*`) do NOT hit this bug — only `#/*` does. This suggests the resolver may be misinterpreting `#/main` as a relative-like specifier due to the `/` immediately following `#`.
