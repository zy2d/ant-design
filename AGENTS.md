# Ant Design v3 (antd 3.11.6) — Agent Instructions

## Cursor Cloud specific instructions

### Overview
This is Ant Design v3.11.6, a React UI component library. Single-package repo (not a monorepo). No databases or external services required.

### Node.js version
Must use **Node.js 14** (`nvm use 14`). The original CI used Node 11, but without a lock file newer transitive dependencies require Node 14+ (for `node:` module prefix support). Node 14 is pre-installed via nvm.

### Dependency compatibility (no lock file)
This repo has **no `package-lock.json`**. Running `npm install` pulls latest compatible transitive deps, some of which are incompatible with the old tooling. After `npm install`, these pinning commands are required:

```
npm install cheerio@1.0.0-rc.12 @types/classnames@2.2.6 @types/minimatch@3.0.3 @types/prop-types@15.5.8 @types/react@16.7.13 @types/node@10.17.60
```

- `cheerio@1.0.0-rc.12` — newer cheerio uses `parse5-parser-stream` which requires `node:stream`, incompatible with Jest 23's module resolver
- `@types/node@10.17.60` — newer versions introduce `NodeJS.Timeout` type conflicts with browser `setTimeout` return type
- `@types/prop-types@15.5.8`, `@types/react@16.7.13`, `@types/classnames@2.2.6`, `@types/minimatch@3.0.3` — newer stub/incompatible versions break TypeScript 3.2 compilation

### Key commands
See `package.json` scripts. Summary:

| Task | Command |
|------|---------|
| Dev server | `npm start` (port 8001) |
| Unit tests (DOM) | `npm test` |
| Unit tests (Node SSR) | `npm run test-node` |
| Lint | `npm run lint` |
| TypeScript check | `npm run tsc` |
| Build dist | `npm run dist` |

### Known issues
- `npm run tsc` fails due to newer `@ant-design/cssinjs` `.d.ts` files (pulled via `bisheng-plugin-antd` → `antd@6.x`) being incompatible with TypeScript 3.2. All errors are from `node_modules/` only; project source compiles fine.
- `npm run lint:es` and `npm run lint:demo` have pre-existing errors in the codebase (not setup-related).
- `components/tree/__tests__/directory.test.js` has an infinite timer recursion issue with newer `rc-tree` dependency.
- Snapshot tests may need updating (`npm test -- -u`) after fresh `npm install` due to minor rendering differences from unpinned dependencies.

### Dev server notes
- `npm start` runs the bisheng documentation site at http://localhost:8001/
- The `generateColorLess.js` script may print a non-fatal TypeError on startup — this does not block the dev server.
- Webpack compilation may take 30-60 seconds on first load.
