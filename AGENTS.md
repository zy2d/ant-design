# AGENTS.md

## Cursor Cloud specific instructions

### Project Overview
Ant Design v3.11.6 — a React UI component library. Single package (not a monorepo). No Docker or backend services required.

### Node.js Version
This project requires **Node.js 14** (v14.21.3). The environment uses nvm with Node 14 set as default. Always ensure the correct version is active:
```bash
source ~/.nvm/nvm.sh && nvm use 14
```

### Dependency Compatibility (No Lockfile)
This 2018-era project has **no lockfile** (`package-lock.json`). Running `npm install` resolves to latest compatible versions, which causes breakages with several transitive dependencies. After `npm install`, the following packages must be pinned:

```bash
npm install cheerio@1.0.0-rc.12 @types/classnames@2.2.6 @types/minimatch@3.0.3 @types/prop-types@15.5.6 @types/react@16.7.13 react-draggable@4.4.3 --no-save
```

**Why each pin is needed:**
- `cheerio@1.0.0-rc.12` — newer cheerio uses `node:stream` imports which Jest 23's resolver cannot handle
- `@types/classnames@2.2.6`, `@types/minimatch@3.0.3` — newer versions ship without `index.d.ts`, breaking TypeScript
- `@types/prop-types@15.5.6` — newer versions change `oneOf` type signature, incompatible with TypeScript 3.2
- `@types/react@16.7.13` — exact match for the version specified in `package.json`
- `react-draggable@4.4.3` — newer versions use optional chaining syntax (`?.`/`??`) which Webpack/Babel in this project cannot parse

### Key Commands
See `package.json` scripts. Quick reference:
- **Dev server:** `npm start` → http://127.0.0.1:8001 (documentation site with live component demos)
- **Tests:** `npm test` (Jest + Enzyme). First run after fresh install may need `-u` flag to update snapshots.
- **Lint:** `npm run lint` (runs `lint:ts`, `lint:es`, `lint:demo`, `lint:style`)
- **Stylelint:** `npm run lint:style` — passes cleanly
- **ESLint:** `npm run lint:es` — has a few pre-existing errors in the codebase

### Known Limitations
- `npm run tsc` reports errors from `node_modules/@ant-design/cssinjs` (pulled by `bisheng-plugin-antd` → `antd@latest`). These are node_modules-only errors; project source code compiles fine.
- `scripts/generateColorLess.js` errors on startup but does not block the dev server.
- Snapshot tests may need updating (`jest -u`) after fresh `npm install` due to minor attribute differences in resolved dependency versions.
