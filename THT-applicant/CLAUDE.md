# CLAUDE.md — Project Guidelines

## Detailed rules

Read the relevant file before writing code:

- Working on any component → [Component structure & code order](.claude/rules/components.md)
- Creating or editing Redux code → [Redux structure](.claude/rules/redux.md)
- Adding routes or working with SSR → [Routing & SSR](.claude/rules/routing.md)
- Using or adding a helper/utility → [Helpers reference](.claude/rules/helpers.md)

## Language

- Code, comments, variable names, text in components (placeholder, label, tooltip) — English only

## Stack

- **Next.js** 13.0.5 — file-based routing, SSR via `getServerSideProps`
- **React** 18.2.0 — functional components only, `FC<Props>` typing
- **TypeScript** 5.3.3 — `strict: true`, use `type` not `interface`
- **Redux** — legacy only: `redux` + `redux-thunk`, switch-case reducers. No `@reduxjs/toolkit`
- **Ant Design** 3.26.5 — icons via `Icon` component, `Form.create()` HOC
- **Dates** — `dayjs` via `@src/helpers/dayjs` (never `moment` / `moment-timezone`; moment is only inside `@src/helpers/momentAdapter` for antd 3 pickers). Pickers and calendars come from `@components/templates/DatePicker`
- **Axios** — via `helpers/ClientApi` wrapper, never import axios directly

## TypeScript conventions

- Always use `type` instead of `interface`
- Prefer explicit return types on hooks and complex functions
- Use `FC<Props>` for components
- `LoadStatus = 'loading' | 'loaded' | 'not loaded' | 'error'` is the standard loading state type
- tsconfig target is `es2022`
- `@types/react` is 18 — `FC<Props>` has no implicit `children`, declare `children?: ReactNode` in Props when needed
- `allowJs: false` — all source in `src/`, `components/`, `pages/`, `page_helpers/` is `.ts` / `.tsx`; never add new `.js` / `.jsx` files there (only root configs `next.config.js`, `postcss.config.js`, `.eslintrc.js` stay JS)
- `antd-react18.d.ts` patches antd 3 typings for `@types/react` 18 (`React.SFC`, missing `children`) — extend it instead of casting; delete it with the antd 4 upgrade (sc-40233)

## Imports

- Use path aliases: `@src/`, `@components/`, `@styles/`, `@pages/`, `@public/`
- Order: React → external packages → Redux → types → internal helpers → relative components → styles
- Never use relative paths that go up more than 2 levels — use aliases instead

## Component conventions

- Functional components only, no class components
- `forwardRef` when DOM access is needed — always set `displayName`
- Props: intersection with HTML attributes when wrapping a DOM element
- Use `classnames` for conditional classes
- Styles: CSS Modules (`.module.scss`), never inline styles except for dynamic values

## Redux — all code is legacy

All Redux code uses the legacy pattern (manual action constants, switch-case reducers, thunks):

```
src/
  actions/          action creators with redux-thunk
  reducers/         switch-case reducers
  store/
    configureStore.ts   store bootstrap + next-redux-wrapper HYDRATE
    slices/             also uses legacy pattern — switch-case, NOT RTK
  selectors/        reselect selectors
```

There is no `@reduxjs/toolkit` in this project. Do not use `createSlice` or `createAsyncThunk`.

When writing new Redux code, follow the existing switch-case pattern in the nearest similar slice.

## Redux — accessing state

```typescript
import { useAppDispatch } from '@src/hooks/useAppDispatch';
import { useSelector } from 'react-redux';
import type { RootState } from '@src/store/configureStore';
```

Always use `useAppDispatch` — never raw `useDispatch`. For selectors, use `useSelector` typed with `RootState`.

## API calls

- Always go through `helpers/ClientApi` (Axios instance with auth headers)
- Error handling via `handleError` from `helpers/forActions`
- Import as: `import ClientApi from '@src/helpers/ClientApi'`
- Feature-specific API functions live in `src/api/` — use those instead of calling ClientApi directly in components

## Ant Design

- Import components from `antd` directly: `import { Button, Form, Table } from 'antd'`
- Exception: `DatePicker`, `RangePicker`, `Calendar` come from `@components/templates/DatePicker` (Dayjs in and out) — see [components.md](.claude/rules/components.md)
- Import icons from `antd` using the `Icon` component: `import { Icon } from 'antd'` then `<Icon type="close" />`
- Forms: use `Form.create()` HOC pattern (v3 style)
- Do not use `@ant-design/icons` — that package belongs to Ant Design v4+
- `styles/global.scss` turns every spinning `<Spin>` into a fixed full-page overlay — use `<Spin>` only as a page or section loader; for an inline indicator next to text use `<Icon type="loading" />`

## Prettier / ESLint

```
singleQuote: true
tabWidth: 2
trailingComma: 'es5'
printWidth: 80
jsxSingleQuote: false
```

ESLint warns on `no-console` (only `console.error` / `console.warn` allowed), `@typescript-eslint/no-explicit-any`, `react-hooks/exhaustive-deps` and `@next/next/no-img-element`. Do not add new violations. `next build` runs ESLint, so any rule set to `error` must have zero violations.

Lint the files you changed with `npx eslint <files>`. Never run `npm run lint` to check: it is `next lint --fix` and rewrites files. Type check: `npx tsc --noEmit`.

## Tests

Vitest with jsdom and Testing Library: `vitest.config.mts`, setup in `src/setupTests.ts`.

| Command | Runs |
|---|---|
| `npm test` | Every test once (`vitest run`) |
| `npx vitest run <files>` | The named test files only |
| `npm run test:watch` | Watch mode |
| `npm run test:coverage` | Every test with v8 coverage of `src/**` and `components/**` |

- A test sits next to the code it covers as `<name>.test.ts` / `<name>.test.tsx`, under `src/`, `components/` or `page_helpers/`: `vitest.config.mts` picks tests up only there.
- Import from `vitest`, explicitly, the APIs each test file uses (such as `describe`, `it`, `expect`, `vi`), and no others: there are no globals, `next build` type-checks test files too (`tsconfig.json` includes them; do not exclude them), and an unused import fails ESLint.
- Path aliases (`@src/…`, `@components/…`) and bare imports resolve through `vite-tsconfig-paths`, as in the app.
- The setup gives every test the `@testing-library/jest-dom` matchers, an IndexedDB (`fake-indexeddb`), a `window.matchMedia` stub and `cleanup()` after each test. Styles are not processed (`css: false`).
- Mock a module with `vi.mock('@src/…', () => ({ … }))` and `vi.mocked(fn)`, as in `src/helpers/mediaAccessGuide.test.ts`.

---

## Folder map

```
pages/              Next.js routes (file-based routing)
  _app.tsx          Redux Provider, auth token sync, device tracking
  _document.tsx     HTML document customization
  404.tsx           custom 404
  index.tsx         career page (/)
  [slug]/           dynamic routes

components/         shared component library
  pages/            route-level components
  templates/        reusable presentational components
  views/            feature-level components

src/
  actions/          legacy Redux action creators (redux-thunk style)
  api/              feature-specific API modules
  constants/        app-wide constants, path strings
  helpers/
    ClientApi.ts    Axios instance with auth headers + 401 token refresh
    deviceId.ts     stable DeviceID header value (localStorage 'DeviceID')
    forActions.ts   handleError helper
    storage.ts      localStorage helpers
    regexp.tsx      all project regex patterns
    rulesFileds.ts  AntD Form validation rule builders
    dayjs.ts        configured dayjs instance — the only way to import dayjs
    date.ts         server date parsing, formatting, time zones
    momentAdapter.ts  Dayjs <-> moment for antd 3 pickers (templates/DatePicker only)
    string.ts       string processing utilities
    formated.ts     formatting utilities
    object.ts       object utilities
    list.ts         list/array utilities
  hooks/            custom React hooks
  interfaces/       TypeScript types
  reducers/         legacy switch-case reducers
  selectors/        reselect selectors
  store/
    configureStore.ts store bootstrap + next-redux-wrapper
    slices/           domain reducers (legacy switch-case pattern)
```

## Folder responsibilities

**`components/templates/`** — reusable presentational components used across multiple features.
No business logic, no direct Redux access. Receive everything via props.

**`components/views/`** — feature-level components responsible for a complete piece of functionality.
Connect to Redux, contain business logic, compose templates components.

**`components/pages/`** — page-level shells. Wire up views, handle route params,
define page layout. Minimal logic — mostly composition.

Rule: templates → views → pages. Never the other way around.
Data flows down, events bubble up.

---

## Legacy files — do not modify without explicit instruction

| Path | Description |
|---|---|
| `src/helpers/ClientApi.ts` | Axios instance — edit only for auth/header changes |
| `src/store/configureStore.ts` | Store bootstrap — do not restructure |
