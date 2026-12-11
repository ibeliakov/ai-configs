# Routing & SSR

## How routes work

THT-applicant uses **Next.js 13 file-based routing** — there is no `routeItems.js` or `Router.tsx`.

Routes are created by adding files to the `pages/` directory:

```
pages/
  index.tsx              → /
  404.tsx                → custom 404
  _app.tsx               → app wrapper (do not restructure)
  _document.tsx          → HTML document (do not modify unless needed)
  application-form/
    index.tsx            → /application-form
  interview/
    [hash].tsx           → /interview/:hash   (dynamic route)
  interview-preview.tsx  → /interview-preview (client only)
```

## Adding a new route

1. Create `pages/my-route/index.tsx` (preferred for multi-file routes) or `pages/my-route.tsx`
2. Add a path constant to `src/constants/`:
   ```typescript
   // src/constants/urlPath.ts (or similar)
   export const PATH_MY_ROUTE = '/my-route';
   ```
3. Use the constant in `<Link href={PATH_MY_ROUTE}>` — never hardcode path strings

**Do not modify `pages/_app.tsx` to register routes** — file placement is the registration.

## SSR with next-redux-wrapper

Pages that need server-side data use `wrapper.getServerSideProps`:

```typescript
import { wrapper } from '@src/store/configureStore';

export const getServerSideProps = wrapper.getServerSideProps(
  (store) => async (context) => {
    await store.dispatch(someAction());
    return { props: {} };
  }
);
```

### Subdomain extraction

The applicant portal is subdomain-based. Extract subdomain in `getServerSideProps`:

```typescript
export const getServerSideProps = wrapper.getServerSideProps(
  (store) => async ({ req, query }) => {
    const host = req?.headers?.host ?? '';
    const subdomain = host.split('.')[0]; // or from query.subdomain in dev
    // ...
    return { props: { subdomain } };
  }
);
```

In development, subdomain may come from query params (`?subdomain=...`).

## One-way interview routes

### `/interview/[hash]`
The page decides between today's interview and the recorded answers of the redesign by the assignment's `flow`. The decision is in `page_helpers/recordedInterviewPage.ts`, so it is tested without Next.js (`pages/` is outside the vitest include):

- `getServerSideProps` reads `GET /api/candidate/interview/settings` (`getInterviewSettings`) and passes it to `resolveInterviewPage(hash, query, { readSettings, reportError })`, which returns an `InterviewPageDecision`: `recorded` when `flow` is `recorded_v1` (with `privacyAccepted` from `privacy_policy_viewed` and `cameFromToDo` from `isFromToDo(query)`), `legacy` for anything else, `check` (with a new `checkId`) when the read fails, after `reportError`.
- `toInterviewPageProps(hash, decision)` makes the page props (`InterviewPageProps`): `recorded` renders `components/pages/RecordedInterview`, `check` renders `components/pages/InterviewLinkCheck` (reads the root in the browser and then shows the recorded flow; for a legacy root that is not `available` (unassigned, not sent again, inactive, disabled) the same unavailable screen as the recorded flow (sc-49653); else today's invalid-link page), `legacy` renders today's `components/pages/Interview` unchanged. An error outside the decision gives `empty` (`components/pages/Empty`).
- Each recorded page is keyed by the hash, so another link mounts a fresh page.
- Only recorded links built by the to-do list carry `?from=to-do` (`buildInterviewHref`); emails and SMS keep `?track_code=` and never carry `from`.

### `/interview-preview`
Preview as candidate from the myAccount interview builder. `pages/interview-preview.tsx` loads `components/pages/InterviewPreview` with `next/dynamic` and `ssr: false`: no SSR, no API read. The page needs `?session=<id>` and then gets the body in two ways:

1. Stored body first: `readStoredPreviewBody(session)` returns the body kept in `sessionStorage` when it passes `isPreviewBody`. With one, the preview starts at once, without `window.opener` and without a message: a reload of the preview tab works after the builder tab is closed.
2. Handshake otherwise: the builder tab as `window.opener` and a known builder origin (`getAllowedOpenerOrigin`) are required. The page posts `tht-ri-preview:ready` to that origin and waits up to 20 s. `tht-ri-preview:body` is stored for reloads and starts the preview; `tht-ri-preview:error` shows its message; no answer in 20 s says that the builder did not send the interview.

Without a session, or without a stored body and an opener or origin, it says to open the preview from the builder. The flow runs on `createPreviewApi(body)`; nothing is sent to the candidate API.

## `/integrity-first-report/[report_key]`
The Integrity First report link that iCIMS receives (sc-49984). The page has a plain `getServerSideProps` (no `wrapper`, no `initAuthTokenOnPageLoad`, so no applicant token and no device tracking); the decision is in `page_helpers/integrityFirstReportPage.ts`:

- `resolveIntegrityFirstReportPage(reportKey, getMyAccountOrigin())`: a numeric key is a legacy id link and gets a 307 to `<myAccount origin>/integrity-first-report/<id>`, where the user signs in and the report is read with Bearer; a numeric key without a myAccount origin is an error, reported to Sentry; any other key is a hash.
- A hash is read on the server with `getIntegrityFirstReportByHash(hash, relay)`; the browser makes no API call, and `/api/candidate/report` is not in `apiPathList.ts`. `toIntegrityFirstReportProps` keeps only the fields the page renders: `report`, `unavailable` (API 400, 401, 403, 404, 410 or an empty body; the response status is set to 404) or `error` (reported with `reportServerError`).
- `next.config.js` sends `Referrer-Policy: no-referrer` and `X-Robots-Tag: noindex` for the route; `monitoring/scrub.ts` masks the key (`TOKEN_ROUTES`).

## Special Next.js files

| File | Purpose | Rule |
|------|---------|------|
| `pages/_app.tsx` | Redux Provider, auth token sync, device tracking | Do not restructure |
| `pages/_document.tsx` | HTML `<head>`, fonts, meta | Modify only for document-level changes |
| `pages/404.tsx` | Custom 404 page | Modify only when explicitly asked |

## Pages vs Views vs Templates

**`components/pages/`** — page-level shells:
- Rendered by Next.js route files in `pages/`
- Import one or more `views/` components
- Handle route params, query strings
- Minimal logic — mostly composition and layout

**`components/views/`** — feature components:
- Not directly route-registered
- Contain business logic, connect to Redux
- Compose `templates/` components

**`components/templates/`** — reusable presentational components:
- No Redux, no business logic
- Receive everything via props

Rule: templates → views → pages. Never the other way around.

## Navigation

Use Next.js `<Link>` for internal navigation:
```typescript
import Link from 'next/link';
import { useRouter } from 'next/router';

// declarative
<Link href={PATH_MY_ROUTE}>Go somewhere</Link>

// programmatic
const router = useRouter();
router.push(PATH_MY_ROUTE);
```

Never use `<a href>` for internal routes.
