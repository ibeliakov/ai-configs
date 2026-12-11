# Helpers

`src/helpers/` contains utility functions, the API client, and type helpers.
`src/hooks/` contains custom React hooks.
`src/api/` contains feature-specific API modules.

Before writing a new utility, check here first.

---

## API client

### `helpers/ClientApi.ts`

Axios instance with auth headers, device ID, and token management (on 401 it refreshes the applicant token once and retries the request).

**Always import this, never import `axios` directly:**
```typescript
import ClientApi from '@src/helpers/ClientApi';

const response = await ClientApi.get<ApiResponse<JobPostApplicationForm>>('/api/company/jobs/application/v2', { params });
const response = await ClientApi.post('/api/...', body);
```

The applicant token is a module global: on the server one process shares it between visitors, set by the last `initAuthTokenOnPageLoad`. A request that must not carry it (an anonymous read by a link key) passes `withoutAccessToken: true`: no `X-Access-Token` header and no refresh-and-retry on a 401 (sc-49984).

### `helpers/deviceId.ts`

`DEVICE_ID` — value of the `DeviceID` header sent by `ClientApi`. In the browser it is read from `localStorage['DeviceID']`; when missing, a `uuid` v4 is generated and stored there. On the server it is `00000000-0000-0000-0000-000000000000`. Do not change the `'DeviceID'` key.

### `helpers/forActions.ts`

Error helpers. They take `error: unknown` and read the backend envelope (`ApiErrorBody` in `interfaces/commone.d.ts`):

| Function | Purpose |
|----------|---------|
| `getErrorMessage(error, fallback?)` | `data.full_message` → `data.message` → `result_text` (not `failure`/`Success`) → top-level `message` (not on 401/419) → `fallback` (default *Some error occurred*) |
| `getErrorStatus(error)` | HTTP status, or `undefined` without a response |
| `getErrorData(error)` | The error envelope's `data` (`message`, `full_message`, `code`) |
| `handleError(error)` | antd notification with `getErrorMessage` in the browser, no-op on the server. Also on 401/419 — the applicant has no session logout to hide them behind |
| `parseBlobError(error)` | For `responseType: 'blob'` requests: turns a JSON error body back into an object — `throw await parseBlobError(error)` |
| `toLoggableError(error)` | What SSR `console.error` logs: `{ message, code, method, url, status, result_code, error_code }`. Never log the raw AxiosError — `config.headers` holds the API key and `X-Access-Token` |
| `toLoggableHeaders(headers)` | Request headers for SSR logs — only `host`, `referer`, `user-agent`, `accept-language` |
| `isNetworkError(error)` / `isTransientNotNetworkError(error)` | No response at all / proxy 503 or 429 without `result_code` |

```typescript
import { handleError } from '@src/helpers/forActions';

try {
  const response = await ClientApi.get<ApiResponse<Item[]>>('/api/...');
  return response.data.data;
} catch (error) {
  handleError(error);
}
```

Rules:
- Never read `error.response.data…` directly and never show the axios `error.message` — use `getErrorMessage` / `getErrorStatus` / `getErrorData`.
- Request generic is `ApiResponse<T>` from `@src/interfaces/commone` (the backend envelope), never `AxiosResponse<T>`. Endpoints that return a raw body keep their own type.

---

## Feature API modules (`src/api/`)

Feature-specific API functions. Use these instead of calling ClientApi directly in components or actions.

| Module | Purpose |
|--------|---------|
| `applicatonFormApi.ts` | Application form data fetching and submission |
| `pageSettings.ts` | Page-level settings and configuration |
| `redirectUrl.ts` | URL redirect utilities |
| `feedbackPerformanceApi.ts` | Feedback and performance data |
| `mediaStoreManagerAWS.ts` | Media upload management |
| `deviceTrackingApi.ts` | `trackDeviceEventAPI(goal)` — fire-and-forget GET to the device-tracking endpoint; `goal` is serialised into `request_goal_id` (used for media-access telemetry on the interview page) |
| `assessmentSittingApi.ts` | Monitored assessment sitting (THT-docs `docs/api/assessment-monitoring.md` §6): `openSittingAPI`, `verifyTurnstileAPI`, `setupSittingAPI`, `newPairingCodeAPI`, `heartbeatSittingAPI`, `sendSittingEventsAPI`, `uploadSittingSnapshotAPI` (multipart with an explicit `multipart/form-data` header), `closeSittingAPI`; `closeSittingOnUnloadAPI` and `sendSittingEventsOnUnloadAPI` for a hidden page or `pagehide` (keepalive `fetch`, `sendBeacon` fallback) |
| `assessmentPairingApi.ts` | Paired-phone page (same contract, §8): `checkPairingCodeAPI`, `claimPairingCodeAPI`, `phoneHeartbeatAPI`, `phoneContinueAPI`; `phoneHeartbeatOnHideAPI` sends `visible: false` on hide / `pagehide` the same unload-safe way |
| `recordedInterviewApi.ts` | Candidate side of the one-way interview redesign (THT-docs `docs/api/recorded-interviews.md`, base path `/api/candidate/recorded-interviews`, URLs `PATH_API_RECORDED_INTERVIEW*` in `constants/apiUrl.ts`). `CandidateInterviewApi` is the interface the screens use (`readRoot`, `readAnswers`, `setFormat`, `startQuestion`, `createAttempt`, `rejectAttempt`, `createUpload`, `presignParts`, `listParts`, `completeUpload`, `putPart`, `saveAnswer`, `retryProcessing`, `submit`, `logActivity`, `readPrivacyAccepted`, `acceptPrivacy`); `liveInterviewApi` implements it on `ClientApi` and returns the envelope's `data`. Every write to `/api/candidate/recorded-interviews` (the methods from `setFormat` to `logActivity`, except the read `listParts` and `putPart`) takes `CandidateIds` (`interview_uuid`, `assignment_id`, `submission_id`) and a body with a `request_id`. Three methods are outside that rule and take neither: `readPrivacyAccepted(uuid)` reads `privacy_policy_viewed` from `GET /api/candidate/interview/settings`, `acceptPrivacy(candidateUrlQueryString)` sends only `candidate_url_query_string` to `PUT /api/privacy-policy-notice`, and `putPart(url, headers, blob)` sends a presigned S3 part with `XMLHttpRequest`, not `ClientApi` (only the given URL, headers and blob: anything added breaks the signed request), and resolves with the ETag without quotes; it rejects when the status is not 2xx, the ETag is missing or the upload makes no progress for `PART_UPLOAD_STALL_MS` (30 s). Only the page `components/pages/RecordedInterview` (which provides it) and `useInterviewLinkCheck` import `liveInterviewApi`; everything below the page takes the API from `useInterviewApi()`, so the preview page can provide `createPreviewApi` instead |
| `integrityFirstReportApi.ts` | `getIntegrityFirstReportByHash(hash, relay)` — `GET /api/candidate/report?hash=<hash>` with `withoutAccessToken`, from `getServerSideProps` only (sc-49984); resolves with `{ report }` or `{ status, error }` and never throws |

Requests from the browser go through the same-origin proxy `pages/api/[...all].ts`, so a relative `/api/...` URL also works for `navigator.sendBeacon`.

---

## Utility modules

### `helpers/storage.ts`

localStorage helpers with JSON serialization:

```typescript
import { getLocalStorage, getStringLocalStorage, parseJSON } from '@src/helpers/storage';

getLocalStorage<MyType>('key')   // parses JSON, returns T | null
getStringLocalStorage('key')     // raw string, returns string | null
parseJSON<MyType>(string)        // parses a JSON string, returns T | null
```

Never call `localStorage.getItem` / `JSON.parse` directly — use these helpers. To write a string to localStorage use `setStringLocalStorage(key, value)`.

sessionStorage has the same readers (`getSessionStorage<T>`, `getStringSessionStorage`) plus `setStringSessionStorage(key, value)` and `removeSessionStorage(key)`.

### `helpers/safeStorage.ts`

`safeStorageCall(action, fallback)` — runs a storage call and returns `fallback` (with a `console.warn`) when the browser throws: blocked site data, private mode, quota. Wrap storage access that must never break a flow:

```typescript
import { safeStorageCall } from '@src/helpers/safeStorage';

safeStorageCall(() => getStringSessionStorage(key), null);
```

### `helpers/sittingToken.ts` / `helpers/phoneSession.ts`

Assessment monitoring state kept in sessionStorage through `safeStorageCall`:

- `getStoredSittingToken` / `storeSittingToken` / `clearStoredSittingToken(assignmentId)` — the last sitting token per assignment, sent back as `previous_sitting_token` after a reload
- `getStoredPhoneSession` / `storePhoneSession` / `clearStoredPhoneSession(code)` — the paired phone's `phone_token` and page info per pairing code, so a reload does not claim the code again

### `helpers/sittingItemTime.ts`

Per-question time a monitored sitting reports on `answer` as `paused_ms` / `away_ms`: `startItemTime(itemKey)` when a question is shown (no-op for the same key), `setItemTimeMode('active' | 'paused' | 'away')` (pause wins over away), `readItemTime()` returns both totals up to now, `resetItemTime()`.

### `helpers/snapshot.ts`

`captureSnapshot(stream, { width, maxBytes })` — grabs one frame of a live video stream through a hidden `<video>`, scales it down to `width` (never up) and encodes JPEG at falling quality until it fits `maxBytes`; `null` when the track is not live or nothing fits.

### `helpers/sittingMedia.ts`

Registry of the media streams a sitting keeps open: `setSittingStream('camera' | 'screen', stream | null)` (stops the stream it replaces), `getSittingStream(kind)`, `stopSittingStreams()`.

### `helpers/turnstile.ts`

`loadTurnstile(timeoutMs)` — injects the Cloudflare Turnstile script once (`render=explicit`) and resolves `window.turnstile`; rejects on load error or timeout so the caller can report `turnstile_unavailable`. A later call after a rejection tries again. Typings for `window.turnstile` live in `decs.d.ts`.

`isTurnstileRequired(plan)` — the sitting's `monitoring.turnstile_check` is `true`: a check that can't run blocks setup instead of passing. For the widget itself use `hooks/useTurnstileWidget`.

`isTurnstileKeyMissing(turnstile)` — the sitting plan or the phone code check has a `turnstile` object with an empty `site_key`: the back end has no Turnstile keys, so the setup and the phone page say the check isn't available right now instead of advising a different browser.

### `helpers/displayCount.ts` / `helpers/screenShare.ts`

- `getDisplayCount()` — `1` when `screen.isExtended` is `false`, otherwise `getScreenDetails().screens.length`, never below `2` while `screen.isExtended` is `true` (so it agrees with `hasExtraDisplay()`); `null` when the browser cannot tell
- `hasExtraDisplay()` — `screen.isExtended === true`, without the `getScreenDetails` permission prompt
- `watchDisplays(onChange, pollMs)` — calls `onChange(extended)` now, every `pollMs` and on the `screen` `change` event; returns the unsubscribe function; a no-op where `screen.isExtended` isn't available
- `canConfirmEntireScreen()` — the browser supports the `displaySurface` constraint, so an entire-screen share can be verified
- `requestScreenShare()` — `getDisplayMedia` asking for the entire screen; returns the stream and `entire_screen | window | tab | null` from the track's `displaySurface`
- `isUserCancelled(error)` — the candidate closed the browser's share picker

### `helpers/regexp.tsx`

All project regex patterns — import from here, do not duplicate.

When you need a regex — check `regexp.tsx` first. If it doesn't exist, add it there.

Date patterns: `dateOnlyRegexp` (`YYYY-MM-DD` without time), `dateTimeWithOffsetRegexp` (date-time ending with `Z` or a `±hh:mm` offset).

`htmlTagRegexp` — one HTML tag, `/<[^>]*>/g`, the same pattern as the backend `removeHtmlTags`. It is global, so use it with `replace`, not `test`; for stripping go through `stripHtmlTags` in `string.ts`.

`digitsOnlyRegexp` — a string of digits only, `/^\d+$/` (a numeric id in a path segment).

`takeKeyRegexp` — a take key `<uuid>:<questionId>:<attemptId>` of the recorded interview take store, `/^.+:(-?\d+):(\d+)$/`; the question id may be negative (the unsaved questions of a preview). Read a key through `parseTakeKey` in `recordedInterview/takeStore.ts`.

### `helpers/rulesFileds.ts`

Ant Design v3 `Form` validation rule builders — **always use these instead of writing inline rules**.

```typescript
import { emailRules, passwordRules, phoneRules } from '@src/helpers/rulesFileds';

getFieldDecorator('email', { rules: emailRules() })(...)
getFieldDecorator('password', { rules: passwordRules() })(...)
```

Note: the filename has a typo (`rulesFileds`, not `rulesFields`) — use as-is.

When you need form validation — check `rulesFileds.ts` first. If the rule doesn't exist yet, add it there.

### `helpers/dayjs.ts`

The configured `dayjs` instance (plugins: `utc`, `timezone`, `customParseFormat`, `advancedFormat`) and the `Dayjs` / `DateInput` types.
Always import dates from here — ESLint blocks `dayjs`, `moment` and `moment-timezone` everywhere else.

```typescript
import dayjs, { Dayjs } from '@src/helpers/dayjs';
```

`dayjs` is immutable: `d.add(1, 'month')` returns a new object, so always use the result (`onChange(value.add(1, 'month').date(1))`).

### `helpers/date.ts`

Date formatting and time-zone utilities. Check here before writing date formatting code. Server date-times (`LocalDateTime`, no offset) are UTC.

| Export | Purpose |
|--------|---------|
| `parseServerDate(date)` | Server date-time without offset → local `Dayjs` (read as UTC). A date-only value stays on its calendar day; an explicit `Z` / offset is kept |
| `getTimeWithTimeZone(date?)` | `parseServerDate` that returns `undefined` for an empty value |
| `isServerDatePast(date?, marginMs = 0)` | The server date-time is now or earlier, or less than `marginMs` ahead; `false` for an empty value (the review screen reads a playback URL again shortly before its `expires_at`) |
| `getFormattedDate` / `getFormattedTime` / `getFormattedDateWithTime` | `getTimeWithTimeZone` formatted with `FORMATE_DATE` / `FORMATE_TIME` / `FORMATE_DATE_WITH_TIME` |
| `parseCalendarDate(date)` | Calendar part of a `YYYY[-MM[-DD]]` value (time and offset ignored) — resume job history dates, which can be partial |
| `toTimeZone(date, timeZone?)` | UTC date-time shown in `timeZone`; an empty or unknown zone falls back to the browser zone instead of throwing |
| `getStrTimeZone(timeZone?)` | `(GMT+01:00) Europe/Berlin` label (sent to the backend as `time_zone`) |
| `getCurrentTimeZone()` / `isValidTimeZone(zone)` | Browser zone (`dayjs.tz.guess()`); whether `Intl` knows the zone |

`dayjs().tz(zone)` throws `RangeError` on an unknown zone — during SSR that crashes the page, so zones that come from data go through `toTimeZone`.

Never call `.tz()` directly — go through `toTimeZone`. dayjs `.tz()` parses the target wall clock as browser-local time, so a wall-clock time inside the browser's own spring-forward hour moves by an hour, instant included. The helpers compute the offset with `Intl` and pin the wall-clock fields: the result is exact for formatting (`z` included), comparisons and `valueOf()`. Date maths chained on such a value (`.add()`, `.startOf()`) is rebuilt by dayjs from browser-local time and can still shift inside that hour — do the maths on the instant (or in UTC) and convert last. The helpers write dayjs private fields, which is why `dayjs` is pinned to an exact version: check `toTimeZone` on a DST-gap night of the browser zone when upgrading it (the myAccount copy has tests).

### `helpers/momentAdapter.ts`

`toMoment` / `fromMoment` and `toMomentRange` / `fromMomentRange` (through `.toDate()`; `moment(dayjsObject)` would silently return now). The only file allowed to import `moment` — used by `templates/DatePicker` because antd 3 pickers require moment objects. Do not use it elsewhere; it is deleted with the antd upgrade.

### `helpers/string.ts`

String and text processing helpers. Check here before writing string manipulation code.

| Export | Purpose |
|--------|---------|
| `stripHtmlTags(html)` | Removes tags with `htmlTagRegexp`; entities (`&nbsp;`, `&amp;`) stay as they are, like on the backend. `''` for an empty value |
| `hasIndexableDescription(html)` | The backend rule for a job description: the plain text after `stripHtmlTags` is longer than 100 characters. Below that the job is left out of the career page, the sitemap and the job board feeds, and `JobDetailsHelmet` marks its page `noindex` without JSON-LD |
| `getEmploymentTypeEnum(code)` | Employment type code → schema.org `employmentType` (`FULL_TIME`, …); `OTHER` for an unknown code, `undefined` for an empty one |
| `getSalaryUnitText(interval)` | `compensation_interval` → JobPosting `baseSalary` `unitText`: `annually` → `YEAR`, `monthly` → `MONTH`, `weekly` → `WEEK`, `daily` → `DAY`, `hourly` → `HOUR`; `undefined` (the key is dropped from the JSON-LD) for an unknown or empty value |
| `replaceEvery(text, search, replacement)` | Replaces every occurrence of a plain substring; the search text is not a pattern and the replacement is inserted as typed (`$&` and `$$` are not special) |

Never call `String.prototype.replaceAll`: Chrome below 85 does not have it and Next.js does not polyfill it, so the call throws for those candidates (sc-48001: the question socket did not connect and per-question time was lost). ESLint blocks it with `no-restricted-properties`; use `replaceEvery`, or `replace` with a global pattern from `regexp.tsx`.

### `helpers/formated.ts`

Formatting utilities (number, currency, display values).

- `getCompensation({ min, max, currency })` — `$50,000.00 - $70,000.00`, a single bound, or `Not specified`
- `getLocationShort({ city, state, country })` — `city, state, Country name`

### `helpers/recordedInterview/toDoEntry.ts`

Links between the candidate's to-do list and a recorded interview (`recorded_v1`).

- `buildInterviewHref(item)` — `/interview/<uuid>`, with `?from=to-do` only for a `recorded_v1` item
- `isFromToDo(query)` — the page was opened from the to-do list (`from=to-do`)
- `isToDoInterviewUnassigned(interview)` — the recruiter unassigned the interview (`unassigned_at` is set; legacy and `recorded_v1` alike). `SelectToDoListComponent` leaves such items out of the cards, the title and the no tasks / all done check (sc-49653)
- `buildToDoListHref(candidateHash)` — `/select-to-do/<hash>`, the candidate's to-do list; the interview store wraps it in `selectToDoListHref`, which is `null` unless the candidate came from the to-do list and the root has `candidate_url_query_string` (the header **To-do list** and the footer **Go to To-Do List**, sc-49633)

### `helpers/object.ts`

Object manipulation utilities.

### `helpers/list.ts`

List and array utilities.

- `getNameFromListByCode(list, code)` — `name` of the `{ code, name }` item with that code, `''` when not found
- `toggleExclusiveSelection(selected, value, exclusive)` — multi-select toggle where the `exclusive` values clear every other choice and are cleared by any other choice (assessment `mutual_exclusive` answers, the survey's veteran `NOT_APPLICABLE`)

### `helpers/deviceDetector.tsx`

Device detection helpers (mobile, tablet, desktop).

`checkIsInAppBrowser()` — true for in-app browsers that usually cannot use the camera (iOS WKWebView without the Safari token, Google app, Facebook/Instagram/LinkedIn/Indeed apps, Android WebView). The user-agent patterns live in `helpers/inAppBrowser.ts` (`isInAppUserAgent(userAgent)`), which does not load `device-detector-js`; use it where the parser must not load, such as code that runs on every page.

Assessment sitting device report: `getSittingDeviceType()` (`computer | phone | tablet`; an iPad presenting as a Mac with touch counts as `tablet`), `getSittingDeviceInfo()` (user agent, screen size, touch), `getSittingCapabilities()` (camera, screen share, display count, wake lock).

### `helpers/mediaAccess.ts`

Camera/microphone access diagnostics shared by the one-way interview page:

```typescript
import {
  classifyMediaAccessError,   // getUserMedia error → MediaAccessStatus
  getMediaPermissionStates,   // Permissions API for camera + microphone, 'unknown' when unsupported
  probeMediaDevice,           // getUserMedia for one kind, stream stopped immediately
  canProbeWithoutPrompt,      // probes are allowed only when they cannot open a new prompt
  stopMediaStream,            // stops every track of a stream
} from '@src/helpers/mediaAccess';
```

`MediaAccessStatus`: `ok | pending | dismissed | blocked_camera | blocked_microphone | blocked_both | system_blocked | no_device | busy | ios_audio_reset | in_app_browser | unsupported`.

### `helpers/mediaAccessGuide.ts`

`getMediaAccessGuide(status, cameraOnly?, userAgent?)` — the troubleshooting copy for a `MediaAccessStatus`: `{ title, steps, recheckLabel?, reload?, copyLink? }` with steps for the detected browser and OS, `null` for `ok` / `pending`. Shared by `templates/MediaAccessProblem` (one-way interview) and the assessment camera step (`templates/TroubleshootGuide`). Without `userAgent` the browser comes from the cached `getDeviceInformation()`; with it, from that string (parsed with `device-detector-js`, the last result memoised).

- `detectMediaAccessPlatform(userAgent?)` — `{ browser, os, mobile }`: `browser` is `chrome` (also Edge, Opera, Brave), `firefox`, `safari_mac`, `safari_ios`, `ios_other`, `android` or `other`; `os` is `mac`, `windows` or `other`
- `getSystemPrivacySteps(devices, userAgent?)` — the system privacy settings steps for `camera`, `microphone` or `both`: macOS, Windows, or generic steps for any other OS; the recorded interview adds them to its blocked topic on a Mac or a Windows computer

### `helpers/analyzeVideoAudio.ts`

Sound check of the legacy one-way interview recording (`WebcamCapture`). It reads the local recording, never a storage URL: the storage host redirects to CloudFront without CORS for the applicant.

- `analyzeVideoAudio(media: Blob, sampleDuration = 3)` — plays the first seconds of the recording through a zero-gain Web Audio graph (a `muted` element would feed the analyser silence) and resolves `{ hasAudio, maxVolume }`, the loudest average of the analyser's byte frequency bins (0–255). Rejects when nothing was measured: playback refused, audio context not running, load error, no samples, or no result within `sampleDuration + 5` seconds. Call it inside the click handler, before any `await`: Safari needs the gesture to play with sound
- `measureRecordedVolume(recording, liveVolume, sampleDuration = 3)` — the level for the *No sound* (0) / *Very quiet* (< 20) dialogs: file 0 → 0, otherwise `max(file, live)`; without a recording or when the analysis fails → `liveVolume` plus a `sound_check_failed` monitoring breadcrumb. Never rejects

The recording comes from `useSaveVideoStreamAWS().getRecordedBlob()` (all chunks of the last take, `null` after `resetRecording` / `startRecording`). The recorded-interview flow uses `helpers/recordedInterview/soundAnalysis.ts` instead (dBFS levels of the live microphone).

### `helpers/mediaPlayback.ts`

Helpers of the candidate `AudioPlayer` (template). `toPlaybackMs(seconds)` — a media `duration` in whole ms, `null` for `Infinity`, `NaN`, 0 or a negative value (a `MediaRecorder` WebM blob in Chrome reports `Infinity`). `clampPlaybackMs(ms, durationMs)` — rounds and keeps the position inside 0…length. `keySeekTarget(key, currentMs, durationMs)` — the slider position for ArrowLeft/ArrowDown (−`SEEK_STEP_MS`, 5 s), ArrowRight/ArrowUp (+5 s), Home and End, `null` for other keys or an unknown length. `formatPlaybackTime(currentMs, durationMs, separator = ' / ')` — `0:01 / 0:05` through `formatClock`; pass `' of '` for `aria-valuetext`.

### `helpers/clipboard.ts`

`copyToClipboard(text)` — Clipboard API with a `textarea` + `execCommand('copy')` fallback for WebViews; resolves to `true` when copied.

### `helpers/userCountry.ts`

User country/locale detection utilities.

### `helpers/componentsWrappers.tsx`

`ErrorBoundary` — place it in JSX around a UI block. On a render error it shows the "Something went wrong." fallback, reports through `reportBoundaryError`, and on `ChunkLoadError` asks the user to reload. Pass `resetKey` (tab, route, step): the error clears when the key changes after an error was caught. `pages/_app.tsx` wraps the whole app with `resetKey={router.asPath}`.

```tsx
import ErrorBoundary from '@src/helpers/componentsWrappers';

<ErrorBoundary resetKey={activeTab}>...</ErrorBoundary>
```

### `helpers/monitoring/`

Error monitoring behind a vendor-neutral facade; Sentry (`@sentry/nextjs`) is the first provider (sc-46855). Errors only: no tracing, no session replay. Without `NEXT_PUBLIC_SENTRY_DSN` at build time (and `SENTRY_DSN` on the server) no Sentry provider is registered. The layer keeps its state on `globalThis.__thtMonitoring`, because `instrumentation.ts` is bundled separately from the pages. Full description: THT-docs `docs/monitoring/sentry-frontend.md`.

Import from `@src/helpers/monitoring` only; `@sentry/*` is an ESLint error outside `helpers/monitoring/providers/`. Initialisation lives in `instrumentation.ts` (server) and `instrumentation-client.ts` (browser); do not initialise anywhere else.

| Export | Purpose |
|--------|---------|
| `reportServerError(error, context)` | In every `getServerSideProps` `catch`, before returning `hasError`; skips API 4xx and `ExpectedError` |
| `ExpectedError` | Throw it for an intentional SSR failure (invalid id, paused job post, no data) so it is not reported |
| `reportError(error, context?)` | A caught client failure that is a real error (upload, media recorder). The client drops API 4xx and network, timeout and cancel errors on its own |
| `addMonitoringBreadcrumb({ category, message, data? })` | Expected states that explain a later error (camera denied, no device, device busy) — breadcrumbs, not events |
| `reportErrorPage(context)` | `pages/_error.tsx` only |
| `reportBoundaryError` | Called by `ErrorBoundary` only |
| `setMonitoringUser`, `clearMonitoringUser` | `initClientMonitoring` sets the device id and the `in_app_browser` tag; do not call them from features |
| `CUSTOM_LAYOUT_SCRIPT_URL` | The name given to scripts injected from a company's custom header and footer (`useCustomHeaderFooter`), so their errors are filtered out |

Rules:
- Candidate links are credentials: never put a hash, token, `candidate_url_query_string`, email or file name into `tags`, `extra` or messages. `monitoring/scrub.ts` is a safety net, not permission.
- Do not report expected candidate states (camera permission, validation, an invalid or expired link): use a breadcrumb or nothing.
- A new SSR page calls `reportServerError(error, context)` in its `catch`; intentional throws use `ExpectedError`.
- A new provider is a file in `providers/` plus a line in `client.ts` or `server.ts`; application code does not change.
- The off switch for an environment is a disabled client key in Sentry, not a flag in code: after a 401 or 403 from Sentry the browser transport (`providers/sentryTransport.ts`, used by `sentry.client.ts`) sends nothing for that DSN for one hour, remembered in `localStorage` under `monitoring:sentry-rejected` (sc-47464). The Node server keeps sending.

### `helpers/host.ts`

Host names of the career site. Everything emitted outwards (canonical link, sitemap `<loc>`, robots.txt) goes through `getCanonicalHost` / `getCanonicalOrigin`, which map the legacy `discoveredats.com` host to `discovered.ai`.

`getJobDetailsRedirectUrl({ host, isProd, jobId, jobUrl, query })` — where a job page opened on a wrong subdomain should go, or `null` (sc-47791). The target host comes from the job's `job_url`; the path and the original query string are kept. `null` when the target is the requested host, when on production the target is not a direct subdomain of `discovered.ai`, when the job's company has no subdomain (`job_url` points at `applicant` or has an empty subdomain part), or when `job_url` is missing. Non-production: the same host with `?subdomain=` replaced, and only when the host name has the `applicant` part (`tht-applicant-stage.herokuapp.com`), so `localhost` never redirects.

`getMyAccountOrigin()` — the origin of `NEXT_PUBLIC_MYACCOUNT_DOMAIN` (quotes around the value are dropped), or `null` when it is missing or not an `http(s)` URL. Use it for every link or redirect into myAccount.

### `helpers/ipAccess/`

Deny list for the API routes that pass requests through to the API (sc-49276). Server only: it uses `node:net`, so never import it from a component or from code that runs in the Edge runtime.

`rejectDeniedIp(req, res)` from `ipAccess/ipDeny` — the first statement of every `pages/api/*` handler that proxies to the API (`[...all].ts`, `ws.ts`). When the caller is in `IP_DENY_CIDRS` it answers 403 with no body, logs `Access denied for IP <ip>: <METHOD> <path without query>` and returns `true`; the handler then returns without proxying. With the variable unset, empty or without a valid entry it always returns `false`.

```ts
import { rejectDeniedIp } from '@src/helpers/ipAccess/ipDeny';

if (rejectDeniedIp(req, res)) {
  return;
}
```

| Variable | Meaning |
|----------|---------|
| `IP_DENY_CIDRS` | IPs and CIDRs, IPv4 and IPv6, comma-separated. Unusable entries are skipped and logged once per value as `Ignored invalid IP_DENY_CIDRS entries: …` |
| `SUCURI_HOSTS` | Hosts of this app that are behind Sucuri (production: `*.discovered.ai`). An exact host or `*.domain` for any subdomain |
| `CLOUDFLARE_HOSTS` | Hosts of this app that are behind Cloudflare, same format |

| Export | Purpose |
|--------|---------|
| `getClientAddresses(req)` (`ipAccess/clientAddress`) | The addresses that can be trusted for a request: the peer, plus the visitor when a trusted upstream wrote it. Use it for any new check by client address |
| `normalizeIp(value)` | A valid address or `null`; `::ffff:a.b.c.d` becomes `a.b.c.d` |
| `splitList(value)`, `isListedHost(host, hosts)` | Comma-separated variables and the host match used by the two `*_HOSTS` variables |
| `isCloudflareIp(ip)`, `isSucuriIp(ip)` | Range checks for the peer (`ipAccess/cloudflareIps`, `ipAccess/sucuriIps`) |
| `getRelayAddress(req)` (`ipAccess/clientAddress`) | One address for `x-tht-client-ip`: the Sucuri visitor (the `X-Forwarded-For` entry before the Sucuri node), else `CF-Connecting-IP`, else the peer; `null` without a valid address. Never `X-Sucuri-ClientIP` |
| `RELAY_SECRET_HEADER`, `RELAY_CLIENT_IP_HEADER`, `ORIGIN_SECRET_HEADER` (`ipAccess/relayHeaders`) | `x-tht-relay-secret`, `x-tht-client-ip`, `x-tht-origin-secret`: the only place these names are defined |
| `removeRelayHeaders(headers)` | Deletes every copy of the three headers, whatever the letter case. API routes call it on `req.headers` after `rejectDeniedIp`, also when the feature is off |
| `getRelayHeaders(req)` | The headers to add for a request to the API: `{}` when `API_RELAY_SECRET` is unset, blank or unusable (not visible ASCII, or with a comma; warned once per value, never printed); otherwise the secret plus `x-tht-client-ip` when there is an address |
| `getRelayConfig(req)`, type `RelayConfig` | `{ headers, sensitiveHeaders }` for server-side `ClientApi` calls; `sensitiveHeaders` makes axios drop both headers on a redirect to another origin |
| `getPageHeaders(req)` | The request headers as the JSON string for the `page-headers` header, without the three service headers. Use it instead of `JSON.stringify(context.req.headers)` |

Rules:
- The peer is the last `X-Forwarded-For` entry, the one the Heroku router adds; without the header it is the socket address. Earlier entries, `CF-Connecting-IP` and `X-Sucuri-ClientIP` are written by the client unless the peer is a Cloudflare or Sucuri node **and** the request host is listed for that provider. Never read them directly; call `getClientAddresses`.
- A new API route that proxies to the API starts with `rejectDeniedIp`.
- Do not move the check into a root `middleware.ts`: Next then buffers the body of every non-GET request, and `net.BlockList` does not exist in the Edge runtime.
- The Cloudflare ranges are the same list as in the other front-end servers (MyAccount, THT-proxy, html-reports, the PDF generator); change them together.

Relay headers (sc-49276, part 2): the server proves itself to the API with `API_RELAY_SECRET` and sends the verified visitor address, so that the API can deny and rate-limit by visitor instead of by our dyno.

```ts
export const getServerSideProps = wrapper.getServerSideProps(
  (store) => async (context) => {
    const relay = getRelayConfig(context.req);

    await store.dispatch(getCompanyCareerSettings(subdomain, pageHeaders, {}, relay));
  }
);
```

- Every `getServerSideProps` call to the API passes the relay: create `const relay = getRelayConfig(context.req)` inside `getServerSideProps` and pass it as the last argument of each action creator or API function it calls.
- A new function that can be called during server-side rendering takes `relay?: RelayConfig` as its last parameter and spreads it into the `ClientApi` config (`{ params, ...relay }`); when the call has its own headers, add `...relay?.headers` last inside `headers`.
- Never keep the relay or the address on a module or on `ClientApi`: it is one instance for concurrent renders.
- Browser calls never pass a relay. `relayHeaders.ts` and `clientAddress.ts` import `node:net`: import their values only from `pages/api/*`, from `getServerSideProps`, or from `page_helpers/` used only there. Client modules may use `import type { RelayConfig }` only.
- `initAuthTokenOnPageLoad` adds the relay to the auth-token call itself; the 401 refresh in `ClientApi` reuses the relay of the request that failed.
- A new API route that proxies to the API calls `removeRelayHeaders(req.headers)` and passes `headers: getRelayHeaders(req)` to the proxy. Do not use a `proxyReq` hook for this: http-proxy skips it for requests with an `Expect` header.
- `API_RELAY_SECRET` is a server variable. Never give it a `NEXT_PUBLIC_` name and never log it; log axios errors through `toLoggableError`.

API path list (sc-49280): `pages/api/[...all].ts` forwards to the API only the method + path pairs in `API_PATH_LIST` (`ipAccess/apiPathList`).

```ts
if (rejectDeniedIp(req, res)) {
  return;
}

if (rejectUnlistedApiPath(req, res)) {
  return;
}
```

| Export | Purpose |
|--------|---------|
| `API_PATH_LIST` | `"METHOD /path"` entries: every call the browser sends through `/api`, built from the `apiUrl.ts` constants, plus the job-board feed and email-pixel paths that the API puts into links. A `:param` segment matches one segment of `[A-Za-z0-9_-]` |
| `isListedApiPath(method, path)` | Exact, case-sensitive match of the path without the query string; nothing is decoded, so `%2F`, `..` and `;` never match |
| `getApiPathMode()` | `API_PATH_MODE`: unset or `observe` = log only, `enforce` = refuse. Any other value is `observe`, warned once per value |
| `rejectUnlistedApiPath(req, res)` | Called right after `rejectDeniedIp`. For a path not on the list it logs `API path not allowed (<mode>): <METHOD> <path> host=… ip=… ua="…"`; in `enforce` it answers 404 with no body and `X-Robots-Tag` and returns `true` |

- A new browser call through `/api` gets an entry in `API_PATH_LIST` in the same change, with its method. `apiPathSync.test.ts` fails when a `/api/…` path or `PATH_API_*` constant in the code is not on the list.
- A call made only from `getServerSideProps` goes straight to the API (`NEXT_PUBLIC_API`) and stays off the list; add it to `CALLED_ONLY_IN_GET_SERVER_SIDE_PROPS` in `apiPathSync.test.ts`.
- Keep a path in a constant or a literal starting with `/api/`; a path built from variables in its first segments cannot be checked by the sync test.

API address check (sc-49283): `NEXT_PUBLIC_API` must be `https:`; `http:` is accepted only for `localhost`, `127.0.0.1`, `[::1]`. Anything else (another host, another protocol even on loopback, not a URL, missing) is refused.

| Export | Purpose |
|--------|---------|
| `isSecureApiTarget(value)` (`ipAccess/apiTarget`) | `true` for an accepted address. `relayHeaders.ts` calls it before sending the relay secret; use it for any new check of an upstream address |
| `findApiTargetErrors(env, { required, optional })` | The list of problems: a required name that is missing or `''` is reported, an optional one is skipped. Messages show only `protocol//host` of a value, never its path, query or credentials |
| `exitOnApiTargetErrors(env, spec)` | Logs `Refusing to start: …` per problem and calls `process.exit(1)`. Used only by `instrumentation.ts` |

- `next build` refuses a bad value with `Refusing to build: …` and exit 1: `next.config.js` calls `exitOnApiTargetBuildErrors(phase, …)` from the root `next.apiTarget.js` in `PHASE_PRODUCTION_BUILD` only. `next lint` loads the config in the same phase, so it needs a valid `NEXT_PUBLIC_API` too.
- `next.apiTarget.js` is the CommonJS copy of the rule, because `next.config.js` cannot import TypeScript on Next 13.5. `src/next.apiTarget.test.ts` fails when the two copies differ: change both together.
- Pass the literal `{ NEXT_PUBLIC_API: process.env.NEXT_PUBLIC_API }`, never `process.env`: only the literal is replaced by the inlined build value.
- On Next 13.5 `register()` runs on the first request in production, not at boot; the build check is what keeps a bad value out of a release.

### `helpers/debugLogger.ts`

`isDebugEnabled()` — true in development or when `localStorage.debug_logs` is `'true'`. Gate debug-only logging with it instead of leaving `console.log` in code.

---

## Recorded interview (`helpers/recordedInterview/`, `hooks/recordedInterview/`)

The candidate's recorded-answers flow of the one-way interview redesign (epic 45130), for an assignment with `flow: 'recorded_v1'`; a `legacy` assignment keeps today's `components/views/Interview` untouched. API: `src/api/recordedInterviewApi.ts` (above). Types: `src/interfaces/recordedInterview.ts`. State: the legacy-pattern slice `src/store/slices/recordedInterview/` (serialisable only; its pure screen rules are in `flow.ts`, e.g. `getResumeScreen`, `getResumeQuestionNumber`, `getStartScreen`, and `isSkippedByServer(question, answer, blockers)`: a prep question whose current server state is empty or `failed` while the submit blockers are known and none names it, so the server took it as skipped; the one predicate of the review rows and the question screen). Screens: `components/views/RecordedInterview` (see `components.md`). Recordings, the take store and the upload queue stay outside Redux.

Rules:
- Read a failed command with `getCandidateInterviewError`, never `handleError`: candidate screens show their own message. To show it, hand the error to the slice's `applyCommandError(api, error, scope?)` (`redux.md`), which chooses the screen by the code:
  - `scope` given and no longer current (another session or submission meanwhile) → nothing; the error is only returned.
  - `SUBMISSION_REPLACED` → re-read the root and apply it as a replacement (`REPLACE_RECORDED_INTERVIEW_SUBMISSION`): answers cleared, welcome with the replaced note unless the new root opens on a final screen. The previous submission id is queued in `replacedSubmissionIds` for take cleanup only when it exists, differs from the submission id of the re-read root and is not listed yet; a re-read that returns the same submission queues nothing, so the takes of that submission stay. `InterviewProviders` then removes the local takes of a listed submission or of a submission other than the current one (`selectIsStaleSubmission`) and clears the handled ids (`clearReplacedSubmissions`).
  - `SUBMISSION_IMMUTABLE`, `VERSION_CONFLICT`, `SUBMISSION_VERSION_CONFLICT` → re-read the root (`REFRESH_RECORDED_INTERVIEW_ROOT`); the screen comes from `getRefreshedScreen(state, root)`, in this order: a final entry screen of the new root wins (confirmation for a submitted submission, past due, unavailable); on the `format` screen, when `needsFormat(root)` is now false (the format is locked, e.g. by another tab, or only one format is allowed), navigation goes on through `getStartScreen(…, 'format')`: the device check unless it was done, otherwise the resume screen; in any other case the screen stays and no message is shown. A root of another submission is applied as a replacement (above); a re-read of the same submission with a lower `submission.version` keeps the current root.
  - `PREP_TIME_EXPIRED`, `QUESTION_OUT_OF_ORDER` → re-read the root, then go to `getResumeScreen(root, answers)`, but only when the read is still current and the screen after the re-read is not final (`isTerminalScreen`: unavailable, confirmation, past due).
  - `FLOW_MISMATCH` → reload the page.
  - `DEADLINE_PASSED` → past due. `ASSIGNMENT_UNASSIGNED`, `ASSIGNMENT_NOT_SENT`, `CANDIDATE_INACTIVE`, `ENTITLEMENT_DISABLED`, `INTERVIEW_NOT_FOUND` → unavailable with the reason `unassigned`, `awaiting_send`, `inactive`, `disabled`, `not_found`.
  - Any other code (`NETWORK` and `UNKNOWN` included) → the slice `error`: the network message for `NETWORK`, the generic "Something went wrong. Please try again." otherwise, shown inline by the screen next to its action.
  - A failed re-read is shown by its own code through the past due, unavailable and inline branches above; a re-read that returns a `legacy` root in live mode reloads the page.
- Every write to `/api/candidate/recorded-interviews` sends a `request_id`: a new one per intent, the same one only when that command is retried after an uncertain result (`callCommand`). `acceptPrivacy` (`PUT /api/privacy-policy-notice`, body `candidate_url_query_string` only) and the presigned `putPart` take none: never add one to them.
- Never send the interview UUID, presigned URLs or file names to monitoring.

### `errors.ts`, `commands.ts`

| Export | Purpose |
|--------|---------|
| `getCandidateInterviewError(error)` | `{ code, status, details }`: `NETWORK` (status `null`) without a response; otherwise the envelope `code` when it is a known `CandidateErrorCode`, else `UNKNOWN`. `details` keeps only the fields present: `current_version`, `current_revision`, `due_at`, `prep_deadline_at`, `submit_blockers`, `tries_remaining` |
| `newRequestId()` | A UUID v4 (`crypto.randomUUID`, or `uuid` with `crypto.getRandomValues`) |
| `callCommand(key, command)` | Runs `command(requestId)` and returns `CalledCommand<T>`: `{ ok: true, result }` or `{ ok: false, code, error }`. The request id is kept per `key` while the outcome is uncertain (`NETWORK`, `UNKNOWN`), so a retry of the same intent reuses it; it is dropped after a success or any other error |
| `isUncertainCode(code)` | `NETWORK` or `UNKNOWN`: the server may have applied the command |
| `sameScope(first, second)` | Two `CommandScope`s (slice `session` and `submissionId`) are the same: a late result of an older scope is ignored |

### Texts: `presentation.ts`, `questionTexts.ts`, `recordingTexts.ts`

| Export | Purpose |
|--------|---------|
| `PRIVACY_POLICY_URL` | The privacy policy link of the welcome screen |
| `formatQuestionCount(count)` | `1 question` / `3 questions` |
| `formatProgress(answered, total)` | `2 of 5 answered` |
| `formatQuestionNumber(questionNumber)` | `question 2` with a no-break space, so the number never wraps onto its own line |
| `formatEstimatedTime(seconds)` | `About 4 minutes` (minutes rounded up); `null` for an empty, zero or negative value |
| `formatDueDate(dueAt, timeZone?)` | `Dec 21, 2026` in the zone (through `toTimeZone`); `null` for an empty or invalid value |
| `formatSender(presentation, separator)` | Recruiter and company joined by `separator`, one of them when the other is empty or both are the same |
| `SUBMIT_INTERVIEW_LABEL` | `Submit interview` |
| `formatSeconds(seconds)` | `1 second` / `30 seconds` |
| `formatUploadWaitNote(percent)` | `Finishing your last upload` or `Finishing your last upload, 40%` |
| `formatClock(ms, rounding = 'down')` | `m:ss`; `ClockRounding` `up` for countdowns |
| `formatLength(seconds)` | Whole minutes as `2 minutes`, anything else through `formatSeconds` |
| `formatTriesLeft(remaining, limit)` | `2 of 3 tries left`, `No tries left` |
| `formatPrepCountdown(remainingMs)` | `Recording starts in 0:30` (rounded up) |

### Recording: `mediaFormats.ts`, `soundAnalysis.ts`

| Export | Purpose |
|--------|---------|
| `pickRecorderMimeType(format)` | The first `MediaRecorder` type the browser supports for `recorded_video` (MP4 first, then WebM) or `recorded_voice` (WebM Opus, MP4, Ogg); `null` without `MediaRecorder` or a supported type |
| `RECORDER_BITS_PER_SECOND` | 2.5 Mbit/s for video, 128 kbit/s for voice |
| `toUploadContentType(mimeType)` | The type without codecs, lower case: the `content_type` of the upload |
| `recordingFileName(format, mimeType, questionNumber)` | `question-2.webm` / `.mp4` / `.m4a` / `.ogg`, falling back to WebM for the format |
| `rmsToDbfs(rms)` | dBFS clamped to `MIN_DBFS` (−100) … 0 |
| `createSoundStats()` / `addSoundFrame(stats, dbfs)` | `SoundStats` of one take: frames, frames above `SILENCE_DBFS` (−60), all levels |
| `classifyTake(stats, quietThresholdDbfs)` | `no_sound` when no frame was heard (also for a take that was never measured), `very_quiet` when the 95th percentile level is below the threshold, else `none` |

### `questionMachine.ts`
The pure state machine of one recorded question; `useQuestionFlow` drives it. `QuestionFlowState`: `waiting_previous`, `ready`, `prep`, `recording`, `recorded`, `no_sound`, `mic_fix`, `quiet_confirm`, `accepting`, `done`.

| Export | Purpose |
|--------|---------|
| `createQuestionMachine({ question, redo, waiting, refundPending? })` / `questionMachineReducer(machine, event)` | The initial `QuestionMachine` (starts in `prep` when a started prep has no attempt yet, `waiting_previous` while the previous upload runs) / the next one for a `QuestionEvent`; an event that does not apply returns the same machine |
| `hasPrep(question)` / `prepMsOf(question)` | The question has prep seconds / prep in ms |
| `needsPrep(question, redo)` / `shouldResumePrep(question, redo)` | The prep intro comes first (prep, not a redo, not started) / a started prep with no attempt continues |
| `isRecoverableTake(question)` | A failed upload of a question without prep that can be redone: the try is given back |
| `canStart`, `canStartNow`, `canRecord`, `canRecordAgain(machine, waiting)`, `canUse(machine, quietConfirmed)`, `mustWait(machine, waiting)` | What the screen may offer now |
| `isBusyState(state)` | `prep`, `recording`, `recorded`, `quiet_confirm`, `accepting`: `useQuestionFlow` sets the slice `busy` flag from it, which hides Save and finish later and holds the upload failure gate |
| `durationOf(machine)` | The kept take's duration, `0` without one |

### `takeStore.ts`
Recorded takes on the device, so an answer survives a reload until it is uploaded. IndexedDB `tht-recorded-interview` (chunks stored as `ArrayBuffer`, which fake-indexeddb in tests keeps, unlike a jsdom `Blob`); takes older than 7 days are purged on open.

| Export | Purpose |
|--------|---------|
| `createTakeStore()` | The IndexedDB store; when IndexedDB does not open (private mode, blocked, 5 s timeout) the memory store. A take that later fails to write (quota) moves to memory, and `persistent` turns `false` |
| `createMemoryTakeStore()` | In-memory `TakeStore` with `persistent: false` (the preview, tests) |
| `TakeStore` | `createTake`, `appendChunk`, `finishTake`, `updateTake`, `getTake`, `listTakes(uuid)`, `readBlob`, `readSlice`, `saveUploadPart`, `getUploadParts`, `removeTake`, `purgeOlderThan`; `TakeStatus` `recording` → `saved` → `queued` → `uploading` → `uploaded`, or `failed` |
| `takeKeyOf(uuid, questionId, attemptId)` / `parseTakeKey(takeKey)` | `uuid:question:attempt` / back to `{ questionId, attemptId }` through `takeKeyRegexp` (a negative question id of a preview is kept), `null` for another shape |

When `persistent` is `false`, the screens tell the candidate to keep the tab open until the upload ends.

### `uploadQueue.ts`
Multipart upload of saved takes, one at a time: `createUpload`, presigned parts in batches of 100 (renewed 5 minutes before they expire), `putPart` per `part_size_bytes`, `completeUpload`, then `saveAnswer` with `state: 'accepted'`. Parts already stored are listed and skipped after a reload. A failed step is retried after 1, 2, 4 and 8 s, and the fifth failure fails the item (Retry starts it again). A stopping code (`ASSIGNMENT_NOT_SENT`, `ASSIGNMENT_UNASSIGNED`, `CANDIDATE_INACTIVE`, `ENTITLEMENT_DISABLED`, `INTERVIEW_NOT_FOUND`, `DEADLINE_PASSED`, `SUBMISSION_REPLACED`, `SUBMISSION_IMMUTABLE`) ends the item at once, without the backoff, and calls `onStopped`: `SUBMISSION_REPLACED` and `SUBMISSION_IMMUTABLE` drop it from the queue, the others fail it. Before uploading a resumed take (`resumePending`, `retry(takeKey)`) the queue reads the answers: when the take's answer (`answer_id`) now names another try with a higher `answer_revision`, it reads the root, removes the device copy and passes the root to `onSuperseded`, with no upload and no failed item. When the answers show the take already accepted, it reads the root instead of uploading: an `available` root of the same submission settles the take (`onAccepted` with the root's submission facts); a root that names another submission or is no longer `available` (for example `unassigned` with the same `submission_id`) goes to `onSuperseded`, and the item leaves the queue while the device copy stays. A `VERSION_CONFLICT` from an upload command runs this check once, without a failure count or a wait (Try again allows it once more). Offline it pauses and resumes on `online`.

| Export | Purpose |
|--------|---------|
| `createUploadQueue(deps)` | `UploadQueue` (`enqueue`, `retry(takeKey?)`, `resumePending()` for takes left `saved`, `queued` or `uploading`, `subscribe`, `snapshot`, `whenDone`, `dispose`). `UploadQueueDeps`: `api`, `store`, `ids()`, `onAccepted(questionId, result)`, `onSuperseded(target, root)` (gets the root it has just read: the submission was replaced, the server holds a newer try of the take, or a take the server already accepted belongs to a root that is no longer `available`; in that last case `root.submission.submission_id` can still equal `target.submission_id`, so read the root's `availability` and do not ignore the call because the ids match), `onStopped?(target, error)` (reports the take that a stopping code ended at once; it does not stop the queue, which goes on with the next waiting take; `InterviewProviders` hands the error to `applyCommandError` when `target` is still the current submission), `online?()` |
| `UploadSnapshot` | `{ state, percent, items }`, state `idle`, `uploading`, `paused`, `failed` or `done`; each item has `takeKey`, `questionId`, `attemptId`, `state`, `percent`. Read it in React through `useUploadQueue` |
| `whenDone(takeKey)` | Resolves once the take is uploaded and accepted; rejects with the item's error, with `TAKE_NOT_QUEUED` for a take that was never enqueued, or with the disposed error after `dispose()` |
| `liveQueueOf(store)` | The queue that is not disposed for a take store, `null` without one |
| `uploadSessionOf(take)` | The `createUpload` body of a take without `size_bytes` (`answer_id`, `answer_revision`, `attempt_id`, `file_name`, `content_type`): the queue adds the size; `useQuestionFlow` opens the session of a prep question's take with it as soon as recording starts |
| `itemsOfTake(items, questionId, attemptId)` | Snapshot items of one take; `attemptId` `null` gives every take of the question |

### Before the questions: `connectionCheck.ts`, `troubleshooting.ts`

| Export | Purpose |
|--------|---------|
| `checkConnection({ timeoutMs = 10000, slowMs = 3000 })` | `ConnectionResult`: `offline` when `navigator.onLine` is false (no request); `failed` when `GET /favicon.ico?ts=` (no cache) times out or rejects; `slow` above `slowMs` or on a `2g` / `slow-2g` connection; else `ok`. Any HTTP status counts as reachable |
| `getTroubleshootTopics({ userAgent, video })` | `TroubleshootEntry[]` (`key`, `title`, `steps`) in the order `blocked` (the `getMediaAccessGuide` steps for that user agent, plus the system privacy steps on a Mac or Windows), `cant_hear`, `camera` (video only), `slow`; phone or computer steps |
| `getCameraSteps(userAgent)` | The steps of the guide's `camera` topic for a phone or a computer: `templates/CameraFixPanel` shows them when the camera stops working on a question |

### Entry and question content: `toDoEntry.ts`, `attachments.ts`

| Export | Purpose |
|--------|---------|
| `buildInterviewHref(item)` | `/interview/<uuid>`, with `?from=to-do` for a `recorded_v1` item only (the to-do list) |
| `isFromToDo(query)` | The query has `from=to-do` (also among repeated values): the screens show the back link to the to-do list |
| `isToDoInterviewUnassigned(interview)` | The to-do item has an `unassigned_at` (ISO string; the backend keeps unassigned interviews in `/api/to-do/candidate` with empty `interview_questions`): the to-do list hides it and does not count it as a task |
| `getToDoInterviewProgress(interview)` | `{ answered, complete, count }` of a to-do item: a `recorded_v1` item is complete only when `completed` (after submit) and counts rows with an `answer_url` before that; a legacy item is complete when every row has an `answer_url` |
| `toQuestionAttachments(attachments)` | `QuestionAttachment[]` (`key`, `name`, `contentType`, `url`) of the attachments that have a `download_url`; name `Attachment` when blank |
| `isImageAttachment(attachment)` / `getAttachmentTypeLabel(attachment)` | `image/*` / `PDF`, `PNG`… from the extension or the content type (at most 5 letters), else `File` |
| `preloadImage(url)` | Resolves when the image loads, rejects when it does not; the attachment list opens the lightbox only after it |
| `downloadFile(url, fileName)` | Fetches the signed URL and saves it under `fileName` through a temporary object URL, whatever the S3 content disposition; rejects on a non-2xx answer |

Signed URLs are used as given, because the `?t=` of `nocacheUrl` breaks the signature: `<MediaFile cacheBust={false} … />`, and for the lightbox `<ImageLightbox image={{ url, label, cacheBust: false }} onClose={…} />` (`cacheBust` is a field of the `image`, not a prop).

### Preview as candidate: `previewApi.ts`, `previewMessages.ts`
`/interview-preview?session=<id>` shows the recruiter's unsaved interview from the myAccount builder (`helpers/recordedInterviews/previewHandshake.ts` there), with nothing saved.

| Export | Purpose |
|--------|---------|
| `PreviewMessage` | `tht-ri-preview:ready` (the preview to its opener), `tht-ri-preview:body` with the root, `tht-ri-preview:error` with a message; every message carries the `session` |
| `parsePreviewMessage(event, expected)` | The message when its `source`, `origin` and `session` match `PreviewSender` and the body passes `isPreviewBody`, else `null` |
| `getAllowedOpenerOrigin()` | `http://localhost:3000` in development, else the origin of `NEXT_PUBLIC_MYACCOUNT_DOMAIN`; `null` when unknown |
| `isPreviewBody(value)` | The value has the shape of a `CandidateInterviewRoot` |
| `readStoredPreviewBody(session)` / `storePreviewBody(session, body)` | The body in `sessionStorage` (`interview_preview_body:<session>`) through `safeStorageCall`, so a reload of the preview tab needs no new handshake |
| `createPreviewApi(body)` | A `PreviewInterviewApi`: `CandidateInterviewApi` in memory with the live rules (versions, redo, tries, prep, upload states and error codes), parts "uploaded" after `PREVIEW_PART_DELAY_MS`, playback from object URLs, submit with confirmation `PREVIEW`; prep questions stay hidden until `startQuestion`. Call `release()` when done: it revokes the object URLs |

### Hooks (`hooks/recordedInterview/`)

| Hook | Purpose |
|------|---------|
| `useInterviewApi()` / `InterviewApiContext` (`interviewApiContext.ts`) | The `CandidateInterviewApi` of the page (live or preview); throws outside the provider |
| `useTakeStore()` / `TakeStoreContext` (`takeStoreContext.ts`) | The `TakeStore` of the page; throws outside the provider |
| `useUploadQueue()` / `UploadQueueProvider` (`useUploadQueue.tsx`) | `{ queue, snapshot }`, the snapshot through `useSyncExternalStore` |
| `useKeepTabOpen()` | `true` while a take kept only in memory (the take store is not `persistent`) is not uploaded yet (any snapshot item not `done`): leaving the page would lose it. `StatusScreens` holds back **Go to To-Do List** and `InterviewLayout` the header **To-do list** by it |
| `useInterviewMedia()` / `InterviewMediaProvider` (`useInterviewMedia.tsx`) | One camera and microphone stream for the whole flow (`video` prop): `{ status, cause, stream, video, micName, micLost, mics, selectedMicId, cameraReady, cameraLost, request, selectMic, recover, release }`; `MediaStatus` `idle`, `requesting`, `ready`, `blocked`, `not_found`, `error`. The chosen microphone is remembered in `localStorage['audioDeviceId']`; `micLost` turns on when the microphone track ends or stays muted, or the chosen microphone leaves the device list; `cameraLost` when the camera track ends or stays muted. `recover(): Promise<boolean>` asks the browser again only for the devices that stopped working (the selected microphone by its exact id, or the remembered or default one; a fresh camera track) and keeps the working track, or runs `request()` when there is no stream; it resolves `true` when the stream then has a live microphone and, for video, a live camera (also when nothing was lost), otherwise `false`. A failed device request sets `cause` only while it is still the current one. When `release()` or another device request (`request()`, `selectMic`) overtakes the request `recover()` makes itself for replacement tracks, `recover()` resolves `false`, stops the tracks that arrive late and leaves the state alone, so `cause` can stay `null` (after `release()` the status is `idle`). A `recover()` started while a `request()` is in progress first waits for it; when `release()` came meanwhile (called directly, or by the provider unmounting or changing `video`), it resolves `false` and asks for nothing, the way `selectMic` drops a choice that waited; a `selectMic` or another `recover()` that starts after the same request does not cancel it. Otherwise it reads the stream again and, when there is none (the request failed), calls `request()` once more. Use `cause` to choose a device message, not as the reason for every `false`. A start, Try again or Record again after a lost device calls it first (`useQuestionFlow`) |
| `useMicLevel(stream)` | `MicLevel`: live `level` (0–1) and `dbfs`, `heard`, `silentFor5s`, `supported`; `startTake()` / `endTake()` collect the `SoundStats` of a take for `classifyTake` |
| `useTakeRecorder(options)` | `MediaRecorder` with 1 s chunks to `onChunk(seq, data)`; `{ recording, elapsedMs, canStop, msUntilStop, start, stop }` with `minMs` / `maxMs`; `onStop(reason, durationMs, complete)` with `StopReason` `user`, `max`, `mic_lost`, `page_hidden` |
| `useQuestionFlow(question, { redo })` | The whole recorded question: prep, attempt, recording, sound check, take kept on the device and queued, Use this answer; `QuestionFlow` (`state`, `triesRemaining`, `prepRemainingMs`, `playbackUrl`, `soundWarning`, `storedOnDevice`, `micLevel`, `start`, `startNow`, `stop`, `recordAgain`, `useAnswer`, `error`…). Holds the screen wake lock while mounted. Messages: `QUESTION_FLOW_MESSAGES` |
| `useWaitForPreviousUpload(questionId)` | `{ waiting, percent }` of the upload of the questions before; polls the root while only the server knows that upload |
| `useChoiceAnswer(question)` | A multiple choice answer: `ChoiceAnswer` (`acceptedOptionId`, `final`, `waiting`, `saving`, `restoring`, `restoreFailed`, `error`, `save(optionId)`, `retryRestore`); when the question already has an answer revision it does not know, reads the answers to show the option chosen before |
| `useAnswerReads()` (default export) | `{ read, reading }`: `GET /answers` into the slice, one read at a time per Redux store; a read asked for while one runs makes it read again, `read()` resolves `false` when the read failed or the scope changed |
| `useServerUploadPoll(active, refresh)` | Calls `refresh` every `SERVER_UPLOAD_POLL_MS` (10 s) while `active` |
| `useInterviewLinkCheck(uuid, checkId)` | `{ result, unavailable, retry }` from a client read of the root, used when the SSR settings read failed (`InterviewLinkCheck`): `result` is `checking`, then `recorded` for a `recorded_v1` root, `unavailable` for a legacy root whose `availability` is not `available` (`unavailable` is then `{ reason, presentation }`, else `null`), `not_recorded` for an `available` legacy root or a read that fails for good, `failed` for a transient read error (`retry` reads again) |

### Test fakes (`src/test/recordedInterviewFakes.ts`)
jsdom has no `MediaRecorder`, `getUserMedia`, `AudioContext` or `URL.createObjectURL`. `installMediaFakes()` stubs all of them plus media `play` / `pause` / `load` and returns `{ mediaDevices, restore }`; with it come `FakeMediaStream`, `FakeMediaStreamTrack`, `FakeMediaRecorder`, `FakeAudioContext`, `setFakeMicAmplitude`, `createFakeStream`, `createFakeChunk`, `mediaError(name)`, `FAKE_MIC`, `FAKE_CAMERA` and `installFakeClock()`. Use them instead of stubbing inline.

---

## Hooks (`src/hooks/`)

| Hook | File | Purpose |
|------|------|---------|
| `useAppDispatch` | `hooks/useAppDispatch.ts` | Typed `useDispatch` — always use this, never raw `useDispatch` |
| `useQuery` | `hooks/useQuery.ts` | Parse URL query params |
| `useWindowSize` | `hooks/useWindowSize.ts` | Window width/height |
| `useUserCountry` | `hooks/useUserCountry.ts` | User's geolocation/country |
| `useDomLoaded` | `hooks/useDomLoaded.ts` | DOM readiness detection |
| `useCustomHeaderFooter` | `hooks/useCustomHeaderFooter.ts` | Custom header/footer settings |
| `useTrackCode` | `hooks/useTrackCode.ts` | Tracking/analytics utilities |
| `useRerenderKey` | `hooks/useRerenderKey.ts` | Force re-render key |
| `useTextSize` | `hooks/useTextSize.ts` | Candidate text size (`normal`, `larger`, `largest`) stored in `localStorage['candidate_text_size']`; used by `templates/CandidateFlowLayout` |
| `useCopyLink` | `hooks/useCopyLink.ts` | Copies the current page link: `{ copied, copyLink }`, `copied` resets after 2 s |
| `useWakeLock` | `hooks/useWakeLock.ts` | Screen wake lock while `active` is true, taken again when the page becomes visible and released on unmount; does nothing without `navigator.wakeLock` or when the request is refused. The named `useWakeLock(active)` returns nothing (the recorded question screen); the default export returns `{ supported, held, request, release }` (`UseWakeLock`, the paired phone page) |
| `useTurnstileWidget` | `hooks/useTurnstileWidget.ts` | Cloudflare Turnstile widget in a container ref: `{ status: 'loading' \| 'ready' \| 'unavailable', retry }`; calls `onToken(token)` and `onUnavailable()` (no site key, script load error or timeout, widget error, unsupported browser); `retry` resets the widget or reloads the script when it never loaded. Used by the assessment setup and the paired phone page |

---

## Legacy files — do not modify

| Path | Note |
|------|------|
| `helpers/ClientApi.ts` | Axios instance — edit only for auth/header changes |
