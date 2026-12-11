# Helpers

`src/helpers/` contains pure utility functions, the API client, route guards, and custom hooks.
Before writing a new utility, check here first.

---

## Utility modules

### `string.ts`
String and HTML processing. Most-used functions:

| Function | Purpose |
|----------|---------|
| `getShortText(text, maxLen)` | Truncate with ellipsis |
| `toPdfFileName(name)` | File name for a saved PDF: trimmed, `.pdf` added unless it already ends with it, `Document.pdf` for an empty name. `templates/GeneratePDF` applies it to every download, because a browser adds the extension itself only to a name without a dot (sc-49277) |
| `removeHtmlTags(html)` | Strip HTML to plain text |
| `encodeTextFromQuillInput(html)` | Quill rich text → plain text |
| `addStylesToEmailMessage(html)` | Add inline CSS to email images/paragraphs |
| `convertToSMS(html)` | Editor HTML → SMS text: paragraphs and `<br>` become `\n` (an empty paragraph is a blank line), tokens become shortcodes, `&nbsp;` a space. Emoji are kept |
| `convertPlainTextToQuill(text)` | Plain text → editor paragraphs, one `<p>` per line. `QuillInput` with `multiline` already applies it to a plain-text `value` that has line breaks, so SMS composers pass the stored body as is |
| `convertToEmailBody(html)` | Prepare HTML for email body with styles |
| `convertToEmailBodyWithSignature(html, sig)` | Append signature |
| `convertToEmailSubject(text)` | Prepare plain text for email subject |
| `generateApplicationFormLink(...)` | Build applicant portal URL |
| `getCompensation(min, max, currency)` | Format salary range string |
| `addComas(number)` | Format number with thousands separators |
| `convertCompanyNameToSubDomain(name)` | Clean name for subdomain use |
| `nocacheUrl(url)` | Add cache-busting `?t=` param |
| `toHHMMSS(seconds)` | Format seconds as HH:MM:SS |
| `toComparablePhone(phone)` | Digits-only key for comparing phone numbers in any format; a ten-digit number gets the US `1` (the back end's suppression canonicalisation) |
| `toComparableEmail(email)` | Trimmed, lower-cased key for comparing email addresses the way the back end does |
| `isRichTextEmpty(html)` | `true` for a missing value or editor markup with no visible text and no image, iframe or video (`<p><br></p>`, `<p>&nbsp;</p>`); the one emptiness check for Quill values |
| `cleanInvisibleChars(value)` | Single-line text pasted from Word, a web page or an email → the same text without invisible characters: NBSP and every other space-like character (tab, line breaks, `\p{Zs}`) become a plain space, then control and format characters (`\p{Cc}`, `\p{Cf}`: zero-width space, BOM, soft hyphen, bidi marks) and the combining grapheme joiner U+034F are removed — except U+200D between two emoji, so a joined emoji (👩‍💻) stays one — and only then `&nbsp;` / `&#160;` / `&#xA0;` become a plain space, so an entity split by a hidden character is caught and a second pass changes nothing. Does not trim or collapse spaces, so it is safe as an AntD `Form.Item normalize` while the user types. `null` / `undefined` → `''` |
| `normalizeSingleLineText(value)` | `cleanInvisibleChars` plus runs of spaces collapsed to one and a trim — the value to send and to load into a form. Used for the job post title (sc-24499) in every form that sends `jobpost_title`: put `normalize={cleanInvisibleChars}` on the field and send `normalizeSingleLineText(value)` |
| `convertTextToNote(text, users)` | `AddNote` field text → the note that is sent: trimmed, `@full name email` mentions and `(::start old::)` mentions of former users turned into `<span data-id="ID">Name</span>`; the inverse of `convertNoteToText`. Measure note length on its result |
| `convertToPlainText(html, { keepBlankLines }?)` | Editor HTML → plain text: paragraphs and `<br>` become `\n`, tokens become shortcodes, `&nbsp;` a space, the ends trimmed. By default three or more newlines collapse to two (one blank line at most). With `keepBlankLines`, a `<br>` right before `</p>` / `</div>` and whitespace between block tags are dropped, so each empty paragraph is one blank line, and nothing collapses: the question text of the one-way interview builder (`editorHtmlToQuestionText`) |

### `text.ts`
Clipboard:

| Function | Purpose |
|----------|---------|
| `copyTextToBuffer(text, message?)` | Copy to the clipboard and show a success toast (default *Copied*) |
| `writeTextToClipboard(text)` | Copy to the clipboard without a toast — for controls that confirm the copy in place (a Copy → Copied tooltip). Rejects when the browser refuses clipboard access; the caller shows the error |

### `codeInput.ts`
Cell logic of `templates/CodeInput` (the six-cell PIN field of the 2FA and guest code screens). All three return a new array and leave the input untouched:

| Function | Purpose |
|----------|---------|
| `keepDigits(value)` | Only the digits of a typed, pasted or autofilled value (`'123 456'` → `'123456'`) |
| `fillCodeCells(cells, startIndex, chars)` | Put `chars` into the cells from `startIndex` to the right; what does not fit after the last cell is dropped |
| `clearCodeCell(cells, index)` | Empty one cell (Backspace) |

### `dayjs.ts`
The configured `dayjs` instance (plugins: `utc`, `timezone`, `customParseFormat`, `advancedFormat`, `isSameOrBefore`, `isSameOrAfter`) and the `Dayjs` / `DateInput` types. Always import dates from here — ESLint blocks `dayjs`, `moment` and `moment-timezone` everywhere else (moment was removed in sc-40180).

```typescript
import dayjs, { Dayjs } from 'helpers/dayjs';
```

`dayjs` is immutable: `d.add(1, 'day')` returns a new object, so always use the result. There is no object form of `.set({...})` and no plural getters (`.hours()`) — use `.hour(h).minute(m)` / `.hour()`.

### `date.ts`
Date formatting and time zones. Server date-times (`LocalDateTime`, no offset) are UTC.

| Function | Purpose |
|----------|---------|
| `getTimeWithTimeZone(date)` | Server value → local `Dayjs`: no offset = UTC, an explicit `Z` / offset is kept, a date-only value stays on its day (parsed strictly — `2024-02-30` is invalid). Non-string input is passed through `dayjs()`. Used by the date-format hooks |
| `parseServerDate(date)` | The string part of `getTimeWithTimeZone` |
| `parseCalendarDate(date)` | A calendar day the back end stores as midnight (`2027-02-16T00:00:00`, `2027-02-16`, or with `Z`) → UTC-mode `Dayjs` on that same day in every browser zone; `undefined` when empty. Use it for day-only fields such as an employee's `next_review_date` — `getTimeWithTimeZone` reads that midnight as a UTC instant and shows the previous day west of UTC, and `dayjs(value).utc()` shows the previous day east of UTC |
| `toCalendarDate(date)` | The local day of a picked or computed `Dayjs` → UTC midnight of that day, the value to send for a day-only field (`parseCalendarDate` reads it back as the same day). Unlike `convertUtcToLocalDate`, it does not depend on the time of day or on today's DST offset |
| `getMonthDayYearFormatted(date)` | Format to "MMM DD, YYYY" |
| `getFormattedDateDB(date)` | Format for DB storage (`YYYY-MM-DD`) |
| `parseDateAnswer(value)` | A free-text answer (screening questions) → local `Dayjs` when it is exactly `YYYY-MM-DD` (same calendar day, impossible dates rejected) or a full ISO timestamp; `undefined` for anything else. Pass the result to `useDateFormat`'s `getFormattedDate` and fall back to the raw answer |
| `convertUtcToLocalDate(utc)` | Convert UTC → user's local timezone |
| `toTimeZone(date, tz)` | UTC instant shown in `tz` (exact even on DST nights — see below); an empty or unknown zone falls back to the browser zone instead of throwing |
| `parseInTimeZone(value, tz)` | Replacement for `moment.tz(value, tz)`: an ISO string with `Z` / offset is converted to `tz`, a plain string is read as wall-clock time in `tz` |
| `formatUtcInTimeZone(utc, tz, format)` | Format UTC in a specific timezone (local when the zone is unknown). `z` prints Intl short names (`CST`, `GMT+2`) |
| `isValidTimeZone(tz)` | Whether `Intl` knows the zone — `dayjs().tz(zone)` throws `RangeError` on an unknown one |
| `getStrTimeZone(tz)` | Timezone string with UTC offset, e.g. `(GMT-06:00) America/Chicago` |
| `getTimeZoneOptions()` | Options for `templates/SelectTImeZone` and the Sequences forms: `{ label, offset, value }` sorted by real offset (half-hour zones included). Built once on first call from `constants/timeZones.ts` (a snapshot of IANA names, kept so `US/*` and values saved on the backend stay selectable) |
| `getCurrentTimeZone()` | User's current timezone (`dayjs.tz.guess()`) |
| `getMeetingDateFormatted(date)` | Meeting-specific display format |
| `getTimePeriod(from, to)` | Human-readable date range |
| `getActiveDays(start, end)` | Days between activation and archival |
| `disabledPastDate` / `disabledPastDateAndCurrent` | `disabledDate` helpers for `templates/DatePicker` (`Dayjs`) |

Never call `.tz()` directly — go through `toTimeZone` / `parseInTimeZone` / `formatUtcInTimeZone`. dayjs `.tz()` parses the target wall clock as browser-local time, so a wall-clock time inside the browser's own spring-forward hour moves by an hour, instant included. The helpers compute the offset with `Intl` and pin the wall-clock fields: the result is exact for formatting (`z` included), comparisons and `valueOf()`. Date maths chained on such a value (`.add()`, `.startOf()`) is rebuilt by dayjs from browser-local time and can still shift inside that hour — do the maths on the instant (or in UTC) and convert last. The helpers write dayjs private fields, which is why `dayjs` is pinned to an exact version: re-run the DST gap tests in `helpers/date.test.ts` when upgrading it.
| `getTodayInUsCentral()` | Today's calendar date in `America/Chicago` as a local `Dayjs` — every Indeed campaign date is US Central |

### `time.ts`
UTC↔local conversion for scheduling:

| Function | Purpose |
|----------|---------|
| `timeToMinutes(time)` | "HH:MM" → minutes from midnight |
| `minutesToTimeValue(minutes)` | Minutes from midnight → "HH:MM:SS" (inverse of `timeToMinutes`) |
| `formatClockDuration(seconds)` | Seconds → stopwatch text "0:35", "12:05", "1:02:09" (rounds, clamps negatives to 0); for short durations such as monitoring flags. For "14 min" / "1 hr 5 min" use `formatDuration(minutes)` from `recurrence.ts` |
| `parseTimeOfDay(time)` | `HH:mm:ss` or `HH:mm` → `Dayjs` today (dayjs with `'HH:mm:ss'` alone rejects `HH:mm`) |
| `parseDateTimeInTimeZone(date, time, tz)` | Replacement for `moment.tz(str, fmt, tz)` / object input: wall-clock date + time in `tz`; on the fall-back night it takes the earlier of the two times, like moment; unknown zone → UTC |
| `parseTimeOfDayInTimeZone(time, tz)` | `parseDateTimeInTimeZone` on the current UTC date |
| `utcSlotToLocal(date, time, tz)` | UTC time slot → `tz` (via `toTimeZone`; `24:00:00` rolls to the next midnight) |
| `convertFreeRangesToTimezone(ranges, tz)` | Convert availability ranges, handles cross-midnight splits |

### `availability.ts`
Weekly availability (`DayAvailabilityAPI[]`) shared by General settings, scheduling links and templates:

| Export | Purpose |
|--------|---------|
| `DAYS_OF_WEEK`, `DAY_LABELS`, `DAY_NAMES` | Mon→Sun order, short ("Mon") and full ("Monday") labels |
| `DEFAULT_TIME_SLOT`, `INITIAL_AVAILABILITY` | 09:00–16:30, Mon–Fri enabled |
| `formatTimeSlot(slot)` | `"9:00 AM–4:30 PM"` for display |
| `normalizeAvailability(days)` | Always 7 days, missing `time_slots` → `[]`, slots sorted — run before sending to the API |
| `stripTimeSlotIds(days)` | Drop slot ids before PUT |

The editor UI lives in `views/AvailabilityEditor` (mount inside any AntD `Form`, `name` prop = field path); validation rules are `getTimeSlotStartRules` / `timeSlotEndRules` / `timeSlotOverlapRule` in `rulesFields.ts`.

### `scheduledInterviews.ts`
A candidate's scheduled interview bookings (`SchedulingEventAPI`). Pass `now` (ms) from `useRecheckWhenInterviewEnds`, so every check of one render uses the same clock reading:

| Function | Purpose |
|----------|---------|
| `isUpcomingScheduledInterview(event, now)` / `isPastScheduledInterview(event, now)` | `SCHEDULED` with a readable end at or after `now` / the end is before `now` |
| `groupScheduledInterviews(events, now)` | `{ upcoming, past }`: upcoming soonest first; the rest (cancelled, unreadable end included) newest first |
| `getNextScheduledInterviewEnd(events, now)` / `getDelayUntilAfter(time)` | The soonest end of an upcoming booking, `null` when none / the timer delay from the current time to 1 ms after it, capped at the `setTimeout` maximum |

### `regexp.ts`
All project regex patterns — import from here, do not duplicate:

| Export | Matches |
|--------|---------|
| `passwordRegexp` | 8–30 chars, uppercase, number, special char |
| `emailRegex` | Email format |
| `urlRegexp`, `urlRegexpHttp` | URLs (with/without protocol) |
| `postlaCodeRegexp` | US postal codes |
| `dateOnlyRegexp` | `YYYY-MM-DD` without time |
| `dateTimeWithOffsetRegexp` | Date-time ending with `Z` or a `±hh:mm` offset |
| `emptyHtmlRegexp` | Empty HTML tags/paragraphs |
| `imageRegexp` | Image file URLs |
| `currencySymbolPayRegex` | "$50,000/year" patterns |
| `currencyCodePayRegex` | "USD 50000 annually" patterns |
| `salaryKeywordPayRegex` | "Salary: $120,000" patterns |
| `salaryKeywordWithPeriodPayRegex` | "Rate: 48.37 per hour" patterns |
| `dataImageUriRegexp` | An embedded `data:image/…` src anywhere in editor HTML (stateless, no `g`) |
| `dataUriRegexp` | Mime type and base64 payload of one `data:` URI |
| `nbspEntityRegexp` | The `&nbsp;`, `&#160;` and `&#xA0;` entities as literal text, any case |
| `spaceLikeCharsRegexp` | Characters that look like a space or break a line: `\p{Zs}` (NBSP, thin and ideographic spaces), tab, CR, LF, VT, FF, NEL, U+2028, U+2029 |
| `invisibleCharsRegexp` | Control and format characters (`\p{Cc}`, `\p{Cf}`) and the combining grapheme joiner U+034F |
| `emojiBeforeJoinerRegexp`, `emojiAfterJoinerRegexp` | An emoji (with an optional U+FE0F or skin tone) right before / right after a zero-width joiner — how `cleanInvisibleChars` decides to keep U+200D |
| `repeatedSpacesRegexp` | Two or more plain spaces in a row |

### `rulesFields.ts`
AntD `Form` validation rule builders — **always use these instead of writing inline rules**.

Usage pattern:
```typescript
import { emailRules, passwordRules, phoneRules, urlWithProtocolRules } from 'helpers/rulesFields';

<Form.Item name="email" rules={emailRules()}>
<Form.Item name="password" rules={passwordRules()}>
<Form.Item name="phone" rules={phoneRules()}>
```

Contains rule builders for: email, password, phone, URL, postal code, company name (async uniqueness check), subdomain (async uniqueness check), LinkedIn ID, job description, screening questions, SMS templates, template tokens, benefits, status names, Indeed campaign budget (`indeedBudgetRules`) and restart dates (`getIndeedRestartStartDateRules`, `getIndeedRestartEndDateRules`), Resume Scoring Criteria (`resumeScoringJobDescriptionRules` — required, no length cap; `scoringInstructionsRules(required)` — 10 000 characters of the HTML that is sent, as the back end counts; `resumeScoringTemplateTitleRules(label)` — required, 255), note length (`noteLengthRule(max, toNote)` — `toNote(value).length` in UTF-16 units, as Java `@Size` counts, an emoji is 2; `NOTE_MAX_LENGTH` 2 500 for scorecard, interview-question and employee notes, `CANDIDATE_NOTE_MAX_LENGTH` 5 000 for candidate notes, `NOTE_COUNTER_THRESHOLD_RATIO` 0.8 for the `AddNote` counter).

`jobDescriptionRules(label)` also rejects a description that still contains a `data:image` embed, on submit only (`imageUploadPendingMessage`) — the editor's `useImageAutoUpload` normally replaces such embeds before the user can save.

`getDueDateInterviewLinkRule(interviewId, interviewName, dueDatePath = 'due_date')` — body rule of a one-way interview email with a due date: while the due date field has a value, the body must hold that interview's link token, bare or labelled (`{{candidate_interview_<id>_url}}`, `{{candidate_interview_<id>_url::label}}`). The message comes from `getDueDateInterviewLinkMessage(interviewName)`. Give the body field `dependencies={['due_date']}`, so picking or clearing the date checks it again.

`getTodayOrLaterDateRules(label, message)` — a required date that is today or later (`disabledPastDate` of `helpers/date`); a past day fails with `message`. Used by the Change due date modal of the one-way card.

When you need form validation — check `rulesFields.ts` first. If the rule doesn't exist yet, add it there.

### `schedulingLinkFields.ts`
Shared by the scheduling link editor and the scheduling-link template editor, so both treat rich text and failed saves the same way:

| Function | Purpose |
|----------|---------|
| `richTextToPayload(value)` / `plainTextToPayload(value)` | Quill HTML with token chips → the string the back end stores (styled email HTML / plain text) |
| `interviewDetailsToPayload(details)` / `interviewDetailsToForm(details)` | Round-trip of `location_value`, `interview_name`, `interview_description` between the API and the form |
| `interviewDetailsWithoutRichText(details)` | First-pass form values with the rich-text fields blanked, so Quill mounting does not mark the form dirty |
| `scrollToFirstFormError(form, error)` | Smooth scroll to the first field of an AntD `validateFields` rejection |
| `handleSchedulingSaveError(form, error)` | The `catch` of an editor's Save: validation errors → toast *Please fix the highlighted fields before saving.* and a scroll on the next tick (after collapsed blocks expand); a superseded validation (`errorFields: []`) → nothing; an axios error → nothing (`handleError` already toasted); anything else → toast *Couldn't save your changes. Please try again.* |

Never leave the `catch` of a form Save empty or scroll-only: a Save that ends without a request must always tell the user why. To open a collapsed block that holds an invalid field, render `templates/FormErrorWatcher` (`names`, `onError`) inside the form.

### `image.ts`
Images that go through the rich-text editor (`templates/EmailEditor`):

| Function | Purpose |
|----------|---------|
| `getImageFileErrors(file)` | Format (`IMAGE_FORMAT_LIST`) and size (`IMAGE_MAX_SIZE_MB` = 5) errors for an editor image, `[]` when allowed; the one check for the Image button and for pasted or dropped files |
| `dataUriToFile(dataUri, name?)` | A base64 `data:` URI → `File` (mime kept, generated `image-<ts>.<ext>` name), `null` when it is not base64 |

### `storage.ts`
localStorage / sessionStorage with JSON serialization:

```typescript
import { getLocalStorage, getSessionStorage } from 'helpers/storage';
import { getStringLocalStorage } from 'helpers/storage'; // raw string, no JSON parse

getLocalStorage<MyType>('key')       // parses JSON, returns T | null
getSessionStorage<MyType>('key')     // same for sessionStorage
getStringLocalStorage('key')         // raw string value
```

Never call `localStorage.getItem` / `JSON.parse` directly — use these helpers.

### `candidates.ts`
Candidate utilities:

| Function | Purpose |
|----------|---------|
| `sortByPriority(a, b)` | Sort emails/phones so the primary one comes first |
| `getSmsConsentBlock(status, isA2PRegistrationFinished, isTwilioSuppressed?)` | Why SMS is blocked for a candidate, or `null` when texting is allowed. Twilio suppression wins over every status; `OPTED_OUT` always blocks; `DECLINED` blocks but allows recording consent (`canRequestConsent`); `PENDING` blocks only for A2P-registered companies |
| `getSmsConsentBlockedCandidates(candidates, isA2PRegistrationFinished)` | Same rule applied to a list — used by bulk SMS/sequence widgets |
| `getSmsSendRefusal(error)` | Maps a **400** from the SMS send endpoint with a consent token in `data.message` (`twilio_suppressed`, `opted_out`, `sms_declined`, `sms_consent_pending`) to the same `SmsConsentBlock` as `getSmsConsentBlock`; `null` for any other error. Use it instead of showing the raw token |
| `isTwilioSuppressedPhone(phone, isTwilioSuppressed, suppressedPhones?)` | Whether the Twilio block covers this number: `false` when the candidate flag is off; every number when the back end gives no `twilio_suppressed_phones`; otherwise only the listed numbers (`toComparablePhone`). Pass the result to `getSmsConsentBlock` / `useSmsConsentBlock` for the selected number |
| `isEveryPhoneTwilioSuppressed(phones, isTwilioSuppressed, suppressedPhones?)` | The same check for all of the candidate's phones — whether an SMS entry point (the **Send text** opener) must be disabled; falls back to the flag when the phones are not loaded |

Single-candidate components should use the `useSmsConsentBlock` hook instead of calling
`getSmsConsentBlock` directly — it reads the A2P registration state from Redux.

### `candidateProfileTabs.ts`
The candidate profile's two tab columns (`views/CandidateProfile/CandidateProfile`) and the candidate drawer keep the tab the user picked while the markers reload:

| Export | Purpose |
|--------|---------|
| `keepPickedProfileTabs(picked, defaults, tabs)` | `{ activeTabs, picked }`: a column keeps its picked tab while that tab is still visible in it, else takes the default; picks that no longer apply are dropped |
| `currentProfilePicks(selection, candidateId, urlTab)` | `selection` is the recorded `ProfileTabSelection` (`{ candidateId, picked, urlTab }`); returns its `picked` (`PickedProfileTabs`: optional `left`, `right`), or `{}` once the candidate or the `tab` URL parameter changed |
| `profileColumnOf(columnsType)` | `left`; anything else is `right` |
| `keepPreviewTab(current, defaultTab, keepCurrent, visibleTabs)` | The candidate drawer (`views/CandidateProfile/components/Tabs/CandidatePreviewTabs`) after its defaults run again: `current` while `keepCurrent` (same candidate, no Assessments reveal) and it is among `visibleTabs`, else `defaultTab` |

Types: `ProfileColumnTabs`, `ProfileColumn`, `PickedProfileTabs`, `ProfileTabSelection`.

### `bulkMessaging.tsx`
The per-candidate result of `POST …/candidate/messaging/bulk` (`BulkMessageResult[]` from `interfaces/messagingCandidate`): `value` is `['OK']`, `'OK'` or the list of reasons why the assessments were not assigned. The back end sends the email to every candidate either way.

| Function | Purpose |
|----------|---------|
| `getBulkMessageFailures(results)` | The candidates that are not OK as `{ company_jobposting_candidate_id, name, errors }`; `name` falls back to `Candidate <id>` |
| `notifyBulkAssessmentFailures(failures)` | One `notification.warning` that stays open (`duration: 0`) under the fixed key `BULK_FAILURES_NOTIFICATION_KEY`: *Assessments were not assigned to N candidates* with every failed candidate in `templates/BulkAssessmentFailures` (a **Name:** reasons line each, scrollable from 240px). A second failed batch replaces it; an empty list closes it |

### `jobPost.ts`
Job post utilities:

| Function | Purpose |
|----------|---------|
| `checkCanPostedJob(description)` | Returns true if description is long enough to post (>100 chars) |
| `hasExplicitPayInDescription(description)` | Detects salary/rate mentions in job description HTML |
| `isUserAssignedToJobPost(managers, userId)` | True when the user is in the job's managers list |
| `buildDefaultNotifications(types, userIds)` | `JobPostNotification[]` for the given type codes, every type with the same recipients |
| `getNotificationRecipients(notifications, type)` / `setNotificationRecipients(notifications, type, userIds)` / `removeNotificationType(notifications, type)` | Read, replace or drop one type's recipients in the job's `notifications` |
| `addRecipientToNotifications(notifications, userId)` / `removeRecipientFromNotifications(notifications, userId)` | Add a manager to every enabled type / remove them from all types (keeps the form in sync with the Managers section) |
| `sanitizeNotifications(notifications, managerIds)` | Keep only recipients that are managers — the back end rejects others with 400 |
| `getJobPostLocation({ jobpost_city, jobpost_state, jobpost_country })` | Location line of a job post as `city, state, country` from the parts that are present (nulls allowed), or `Remote` |
| `applyOwnNotificationTypes(notifications, { user_id, job_notification_types, user_notification_types })` | The job's `notifications` after one user saved their own set: one entry per type of `job_notification_types`, that user added to or removed from each, other recipients kept |

### `pipelineStatuses.ts`
Moving a job's candidates to another pipeline (Processing → **Update pipeline**, sc-48603):

| Function | Purpose |
|----------|---------|
| `mapStatusTransfers(sources, targets)` | `{ [company_jobposting_status_id]: target status_name }` for every current status: the target with the same name (exact after trimming, then ignoring case), else the `new_candidate` target, else the first one; `{}` while `targets` is empty. The value is the target's exact name — `POST …/statuses/init` matches `new_status_name` by `TRIM(status_name)` |

For **Use default pipeline** the targets are the statuses of the company's default job posting template (`getDefaultJobPostingTemplateAPI` in `store/slices/jobPostingTemplates/api`), not Templates → Statuses: that is what the back end copies. Without a default template, or on the template itself, the back end keeps the pipeline, so the targets are the job's own statuses.

### `urlBuilders.ts`
Scoped links (the `/c/…` or `/cg/…/c/…` prefix comes from `buildPath`):

| Function | Purpose |
|----------|---------|
| `generateJobPostPath(companyId, jobId, template?)` | A job post page; `companyId` may be `undefined` to use the current scope |
| `generateCandidatePath(companyId, jobId, candidateId)` | A candidate profile `/c/:cid/jp/:jid/candidate/:id` |
| `generateResumeScoringCriteriaPath(companyId, jobId)` | Find and Evaluate Talent of the job with `?action=resume_scoring_criteria`, which opens the Resume Scoring Criteria editor |

### `indeedSponsorship.ts`
Indeed sponsored-campaign display and the restart form (sc-45559):

| Function | Purpose |
|----------|---------|
| `formatIndeedBudget({budget_onetime_limit, budget_monthly_limit})` | `$150 total budget` / `$300 monthly budget`, `null` without a budget |
| `formatIndeedPeriod({start_date, end_date, duration_days?})` | `Sep 12, 2026 – Oct 12, 2026 (30 days)` / `Since …, no end date` |
| `getIndeedReasonCopy(reason)` | Plain-language copy of a `non_spending_reasons` entry (`INDEED_REASON_COPY`), falls back to Indeed's description |
| `getRedReasons(reasons)` / `getRestartableReason(reasons)` | Reasons that stop spending (`INDEED_RED_REASONS`) / the first one a restart fixes (`INDEED_RESTARTABLE_REASONS`, never a pause) |
| `toIndeedRestartFormValues(values, type)` / `buildIndeedRestartBody(...)` / `getIndeedRestartEndDateKey(values)` | `restart-defaults` → form values → `POST …/campaign/restart` body; a target end date stays a target |
| `getIndeedStoppedReasonType(stopped)` / `getIndeedStoppedReasonCopy(stopped)` | The reason to show for an `indeed_sponsorship_stopped` object (sc-47999): a restartable one first (`INDEED_STOPPED_REASON_PRIORITY`), then the account budget; copy is `null` for an unknown reason |
| `isIndeedStoppedRestartable(stopped)` | Whether Restart can help; `false` when the only reason is `ACCOUNT_MONTHLY_BUDGET_HIT` |
| `getIndeedStoppedFacts(stopped)` | `$200 monthly budget · Since Nov 12, 2026, no end date`, empty string without data |

Any surface quoting an Indeed budget or duration renders `templates/IndeedDisclaimer` (`variant="compact"` in tight spots).

The stopped state itself comes from the `indeedStoppedCampaigns` slice: `useStoppedIndeedCampaigns()` loads the company list for the global banner (once per company, again when marked stale or older than 10 minutes), `useIndeedSponsorshipStopped(jobId, fallback)` gives the state of one job — the loaded list wins, the job's own `indeed_sponsorship_stopped` field is the fallback. After a successful restart show the toast with `helpers/hooks/useIndeedRestartNotice`.

### `smartFitScore.ts`
Indeed Smart Fit Score (0–100) of an Indeed applicant (sc-46409). Copy and the field name are in `constants/indeed.ts` (`SMART_FIT_SCORE_*`):

| Function | Purpose |
|----------|---------|
| `formatSmartFitScore(score)` | The score rounded to a whole number as a string (`87.12` → `87`, `64.5` → `65`, `0` → `0`); `null` for `null`, `undefined`, `NaN`, `Infinity` or a value outside 0–100. A missing score is never shown as `0`: render nothing or `SMART_FIT_SCORE_EMPTY` (`–`) |
| `withSmartFitScoreField(fields, isGuest)` | Adds `smart_fit_score` to a `view/custom` field list for a company user; returns the list unchanged for a guest (the guest endpoint always returns `null` and answers 400 on fields an older back end does not know) |
| `withoutUnknownSmartFitScore(candidate)` | Drops `smart_fit_score` from a list row when it is `null` or `undefined`, keeps a number (`0` included). `CandidateProvider` applies it to the incoming row, so the profile asks `view/custom` for the score: the rows of **Candidates** (`/api/common/search/internal`) and of saved candidate lists always carry `smart_fit_score: null` (sc-48386) |

The badge itself is `templates/SmartFitScore` (`score` prop, renders nothing without a score). In the job's candidate list the column and the minimum-score filter are shown by `selectIsSmartFitScoreAvailable` from `store/slices/jobPostsCandidates`: the job has scored candidates (`has_smart_fit_scores`), or the list is sorted or filtered by the score.

### `indeedStoppedBanner.ts`
Per-user close of the "Indeed sponsorship has stopped" banner, kept in `localStorage` under `indeed_sponsorship_stopped_dismissed:{userId}:{companyId}` (sc-47999):

| Function | Purpose |
|----------|---------|
| `readIndeedStoppedBannerDismissal(userId, companyId)` | Stored `{ since }` or `null`; never throws when the storage is unavailable |
| `saveIndeedStoppedBannerDismissal(userId, companyId, items)` | Stores the latest `since` of the items the user saw and returns it |
| `isIndeedStoppedBannerDismissed(items, dismissal)` | `true` until an item with a later `since` appears |
| `getLatestIndeedStoppedSince(items)` | Latest `since` of a list, `null` when none |

### `jobBoardRepublication.ts`
Job-board republication after unpause (sc-43517):

| Export | Purpose |
|--------|---------|
| `getJobBoardRepublicationBoards(items, pendingSince, publishedCodes, now)` | Per-board UI state `pending` / `stuck` / `failed`; drops `published` entries and boards already live (a manual Publish leaves the entry `failed`) |
| `getJobBoardRepublicationErrorText(message, boardName)` | Known backend messages as they are, `Required field is empty` and `Job posting is not eligible for Indeed sync` explained, raw provider errors → generic retry text |
| `getJobBoardRepublicationRetryKey(jobId, code)` | Key of the `retrying` map in the `jobBoardRepublication` slice |
| `JOB_BOARD_REPUBLICATION_POLL_MS` / `…_STUCK_ON_PAGE_MS` / `…_STUCK_SINCE_UPDATE_MS` | 5 s polling; `pending` counts as stuck after 60 s on the page, or 2 min since `updated_at` when the backend sends it |

Components use `useJobBoardRepublication(jobId, { enabled, onSettled })` from `store/slices/jobBoardRepublication`, not these helpers directly.

### `mobileAuth.ts`
OAuth hand-off from myAccount to the Discovered mobile app (`/access-to/:instance` with a mobile `state`):

| Function | Purpose |
|----------|---------|
| `isMobileAuthState(state, allowExpoGo = IS_DEV)` | `state` is the app deep link (`discovered://…`); `exp://` (Expo Go) is accepted only on dev/stage |
| `buildMobileAuthRedirect(state, params)` | Appends `params` to the deep link with `?` or `&` |

The page only forwards `code` (or the provider `error`) to the app — the app calls `/api/auth/login/social` itself so the refresh token is bound to its own `DeviceID`.

### `storageRedirect.ts`
Return to a storage file after the login:

| Function | Purpose |
|----------|---------|
| `captureStorageRedirect(search)` | Remembers the `redirect_to` target the `/storage` proxies send a signed-out browser to (`localStorage` key `storage_redirect_to`); only relative storage proxy paths are accepted, so it is no open redirect. Called once at boot in `src/index.tsx` |
| `takeStorageRedirect()` | Reads and forgets the remembered file; `finalizeLogon` opens it instead of reloading the page |
| `clearStorageRedirect()` | Forgets the remembered file without opening it — for a page whose login must return to itself (the AI tool approval page) |

### `loginRedirect.ts`
Return to the requested page after the login:

| Function | Purpose |
|----------|---------|
| `LOGIN_REDIRECT_PARAM` | `redirect_to` — the query parameter of the login page `/` that carries the page a signed-out user asked for |
| `getLoginRedirect(search, allowedPaths)` | The `redirect_to` target as `pathname + search + hash`, or `null` when it leaves the app origin or its path matches none of `allowedPaths`. `authWrapper.ts` passes every guarded route pattern plus `LEGACY_PATHS`, so `/storage/...` files stay with `storageRedirect.ts` |

### `companySignIn.ts`
Tells the backend which company a fresh sign-in entered (sc-48181, MGMT MCP `no_login`). The login, PIN verify, social and payroll responses may carry `company_sign_in_token`; the first explicit pick in the company picker sends it with that company.

| Export | Purpose |
|--------|---------|
| `captureCompanySignInToken(token?)` | Keeps the token for this tab only (`sessionStorage` key `company_sign_in_token`) with a 10-minute expiry; a sign-in without a token drops the previous one. Called in `successLogon` |
| `takeCompanySignInToken()` | Reads and forgets the token; `null` when it is missing or expired |
| `clearCompanySignInToken()` | Forgets the token without sending it — a company group was picked first |
| `submitCompanySignIn(companyId)` | Takes the token and sends `POST /api/auth/login/company` `{ company_id, company_sign_in_token }` with a 2-second timeout; never throws and shows nothing. No token — no request |

Only `CompanyListComponent` (**Select**, **Open in new Tab**) calls `submitCompanySignIn`. The single-company auto-entry, `redirect_to` returns and company switching send nothing: switching opens the same picker, and the token is already gone by then. `clearSession` drops the token with the rest of `sessionStorage`.

### `aiToolsAuthorization.ts`
OAuth request of an AI tool (User MCP):

| Function | Purpose |
|----------|---------|
| `getAiToolsAuthorizationRequest(search)` | The authorization request an AI tool put in the query string (`client_id`, `redirect_uri`, `response_type`, `scope`, `resource`, `code_challenge`, `code_challenge_method`, optional `state`), or `null` when a required parameter is missing. Values are passed on untouched — `client_id` can be an HTTPS URL of up to 512 characters. Used by the approval page (`/ai-tools/authorize`) and by the root fallback in `src/index.tsx` |

### `wrapShortCodes.ts`
Token system for email/SMS templates:

| Function | Purpose |
|----------|---------|
| `replaceTokensToHtml(str, additionalTokens?)` | Converts `{{token_code}}` shortcodes → HTML span elements for Quill editor |
| `replaceHtmlTokens(str)` | Converts Quill HTML token spans back → `{{token_code}}` shortcodes |
| `hasUrlToken(message)` | Checks if message contains any URL-type tokens |

### `mentions.ts`
`@Name` mentions in notes and comments. Stored markup is `<span data-id="7">Ann</span>`; a user is a `MentionUser` (`{ user_id, full_name }`), a type exported by `helpers/mentions`. A mention ends at a word boundary, so `@Ann` leaves `@Annabel` alone, and longer names are matched first.

| Export | Purpose |
|--------|---------|
| `handleTabPress` | `onKeyDown` of an AntD `Mentions` textarea (`templates/AddNote`): Tab picks the active option |
| `isMentionsDropdownOpen()` / `clickActiveMentionOption()` | Whether an AntD `Mentions` dropdown is open / picks its active option, for an editor's own Enter or Tab handling |
| `mergeMentionUsers(...lists)` | The lists flattened, the first entry of each `user_id` kept |
| `extractMentionedUsers(markup)` | The users of the mentions in stored markup |
| `mentionMarkupToText(markup, users?)` / `mentionTextToMarkup(text, users)` | Markup → `@Ann`, with the current name of a known user / `@Ann` → markup; unknown names stay plain text |
| `splitMentionSegments(markup)` / `splitMentionText(text, users)` | Text and mention runs (`MentionSegment`) for rendering without `innerHTML`: from stored markup / from plain text and the given users (markup in it stays text). Recorded-interview comments render with `splitMentionText` |
| `placeMentions(text, users, mentionedUserIds)` | `PlacedMention[]` (`{ userId, start, length }`, the `@` included) of a saved comment: each `@Name` gets a saved id of a user with that name, so two people with one name stay apart |
| `moveMentions(mentions, previous, next, caret?)` | The placements after an edit of the text: moved past the edit, dropped when the edit touched them |
| `repickMentionText(before, picked, mention, caret)` | `{ text, start, caret? }` after a pick from the dropdown: a name picked again from inside a mention replaces the old one instead of being added to it |
| `resolveMentionedUserIds(text, users, placed)` | The `mentioned_user_ids` to send: a name only one user has counts by itself, a shared name only where it is placed |

Types: `MentionUser`, `MentionSegment`, `PlacedMention`.

### `permission.ts`
Label generators for permission UI:
```typescript
getLabelPermission(isAll, count, suffix)       // "All Jobs" / "3 Jobs" / "No Jobs"
getLabelPermissionCompany(isAll, count)         // "All Companies" / "2 Companies"
```

### `components.ts`
Small React/DOM helpers:
```typescript
getPopupContainer   // AntD Select prop — keeps dropdown inside parent, prevents z-index issues
stopPropagationOnly // e.stopPropagation() only — use on wrappers around AntD Modal/portals: preventDefault there breaks checkboxes inside
stopPropagation     // stopPropagationOnly + e.preventDefault()
preventDefaultDrag  // drag event stopper
keepScrolledIntoView // (element, duration = 3000) → stop(); scrolls the element into view and again whenever a sibling section above it resizes (late-loading content), until `duration`, the user's own wheel/touch/key scroll, or stop()
```

### `dom.ts`
```typescript
isElementDisplayed(element) // false for null, or when the element or an ancestor has display: none (a hidden tab panel)
pauseMediaWithin(root)      // pauses every audio and video inside root; null does nothing (a panel that is left)
```

### `object.ts`
```typescript
deepCopyObject(value) // a deep copy through JSON: functions and undefined fields are dropped, dates become strings
isRecord(value)       // type guard to Record<string, unknown>: a non-null object that is not an array; read unknown JSON with it instead of a local copy
```

### `ClientApi.ts`
Axios instance with auth headers, interceptors, and build-version tracking.
**Always import this, never import `axios` directly:**
```typescript
import ClientApi from 'helpers/ClientApi';

const response = await ClientApi.get<ApiResponse<MyType>>('/api/...', { params });
const response = await ClientApi.post('/api/...', body);
```

### `socketHelpers.ts`
Shared pieces of the STOMP sockets (`sockjs-client` + `stompjs`). Since sc-48303 the scheduler requires the user's JWT on `CONNECT`.

| Export | Purpose |
|--------|---------|
| `getSocketConnectHeaders()` | `{ Authorization: 'Bearer <session_key>' }` from `tokenManager`, read on every call so a refreshed key is used; `{}` without a session key. Pass it to every `stompClient.connect(getSocketConnectHeaders(), onConnect, onError)`, never `{}` |
| `getSocketSessionId(socket)` | SockJS session id from the transport url; goes into the message body as `session_id` |
| `getStompErrorCode(error)` | Code of a refused `CONNECT`: the `message` header of a STOMP `ERROR` frame (`token_expired`, `unauthorized`) or the `code` of a `SocketError`; `null` for a lost connection or any other value. Compare with `STOMP_TOKEN_EXPIRED` / `STOMP_UNAUTHORIZED` |
| `toSocketError(error)` | Turns what the `stompjs` error callback gives (an `ERROR` frame, or the text `Whoops! Lost connection…`) into an `Error`: `SocketError('STOMP <code>', code)` for a frame, `SocketError(text)` for a text; an `Error` is returned as it is. Reject socket promises with it, never with the raw frame: a raw frame reaches Sentry as an unhandled rejection without a stack |
| `SocketError` | `Error` with `code: string \| null` |

`stompClient.connect(headers, …)` reads the headers when it is called, but `stompjs` sends them only after the WebSocket opens: a key refreshed in between is not used. So the long-lived socket (`managerForApplicationSocket`) calls `await tokenManager.ensureFreshSessionKey()` before every `CONNECT`, the first one included: it refreshes the key when `session_key_expires_at` is within five minutes (a page opened after a break, a tab that slept past the proactive refresh) and returns the stored key otherwise or when the refresh fails. When the scheduler still refuses the `CONNECT` as `token_expired`, the socket refreshes the key once (only if nobody has replaced it meanwhile) and connects one more time; `unauthorized` is not retried until the key changes. A socket does not connect at all without a session key (candidate-list guests, signed out).

`tokenManager.refresh()` does not store its result when the refresh token in storage is no longer the one it sent (a sign-out or another sign-in while the request was in flight): it rejects with `Session changed during token refresh`, so a late answer cannot bring a signed-out session back. `ensureFreshSessionKey()` then returns whatever key is stored, `null` after a sign-out.

`stompjs` calls the error callback twice for a refused `CONNECT` (the `ERROR` frame, then the lost-connection text when the server closes the socket), and again whenever an open connection drops. A callback must settle only the promise of its own attempt and must not reset shared connection state. Every `connectSocket(...)` call needs a `.catch`. A connection attempt can be pending for seconds (key refresh, handshake): `disconnect()` cancels it, a cancelled attempt resolves with `null` and creates no socket, and `connectSocket` shares the pending promise only for the same params.

### `forActions.ts`
Error handling and access data for API calls:

| Function | Purpose |
|----------|---------|
| `runWithAccessData(fn)` | Run `fn` with the effective `{ company_id, company_group_id }` of the URL scope; shows *Full authentication is required…* and returns `undefined` when there is no scope |
| `getErrorMessage(error, fallback?)` | `data.full_message` → `data.message` → `result_text` (not `failure`/`Success`) → top-level `message` (not on 401/419) → `fallback` (default *Some error occurred*) — for showing an error in place instead of a toast. Pass `''` as fallback when the caller has its own default text |
| `getErrorStatus(error)` | HTTP status, or `undefined` without a response |
| `getErrorData(error)` | The error envelope's `data` (`message`, `full_message`, `code`, plus `attempts_left`, `retry_after_seconds`, `retry_after_minutes` on login 2FA errors) — for backend codes such as SMS refusal tokens |
| `isRequestError(error)` | `true` for an axios error — tells a request failure (already toasted by `handleError`) from a local validation `Error` |
| `parseBlobError(error)` | For `responseType: 'blob'` requests: turns a JSON error body back into an object before `getErrorMessage` |
| `handleError(error, fallback?)`, `showError(error, fallback?)` | Error toast with `getErrorMessage(error, fallback)`: `fallback` replaces *Some error occurred* when the request failed without a response (aborted, offline) or the response carries no message; a back-end message still wins. No toast for 401/419, a guest losing its session or the rest of a denied-scope burst, with or without `fallback`. `handleError` only calls `showError` |

All helpers take `error: unknown`. Types live in `interfaces/common.ts`: `ApiResponse<T>`, `PageData<T>`, `ResponseSearch<T>` (= `ApiResponse<PageData<T>>`), `ApiErrorData`, `ApiErrorBody`, `QueryError`.

Rules:
- Never read `error.response…` directly (`get(error, 'response.data.data.message')`, `(error as …).response?.status`) and never show the axios `error.message` — use the helpers above.
- Request generic is `ApiResponse<T>` (the backend envelope), never `AxiosResponse<T>`; endpoints that return a raw body keep their own type.

### `accessDataThunk.ts`
`runWithAccessData` for a thunk that must not end fulfilled without a request:

| Export | Purpose |
|--------|---------|
| `runWithAccessDataOrReject(rejectWithValue, fn)` | Runs `fn` with the access data; without a scope rejects with `MISSING_ACCESS_DATA` and sends nothing |
| `runWithCompanyIdOrReject(rejectWithValue, fn)` | Company-only endpoints: `fn` gets `{ company_id }`; in a company-group scope rejects with `MISSING_COMPANY_ID` and sends nothing |

```typescript
async (arg, { rejectWithValue }) =>
  runWithCompanyIdOrReject(rejectWithValue, async ({ company_id }) => { … })
```

### `readAllPages.ts`
`readAllPages(readPage, keyOf?)` — every page of a paged endpoint (`PageData<T>`): page 0 first, then the remaining pages in parallel, the items in page order. With `keyOf`, the first row of each key is kept (a row repeated across a page boundary). One failed page rejects the whole read.

### `loginMfa.ts`
Login 2FA (sc-46832): the code is bound to the `mfa_token` that `/api/auth/login` returns.

| Export | Purpose |
|--------|---------|
| `parseLoginMfaError(error)` | `{ code, message, isSignInLost, retryAfterSeconds }` from a `pin/request` / `pin/verify` error. `isSignInLost` is `true` for `MFA_TOKEN_INVALID` and `LOGIN_PAUSED` (send the user back to the password form); `message` gets *N attempts left.* appended for `INVALID_PIN` |
| `getResendDelay(sendCount)` | Seconds before the next *Send again*, by the number of codes already sent (the first one comes from `/login`): 30, 30, then 300 — the same schedule as the backend cooldown |
| `MAX_PIN_SENDS` | 5 codes per sign-in; after that the backend answers `MFA_TOKEN_INVALID` |
| `LOGIN_MFA_ERROR` | The backend codes: `INVALID_PIN`, `LOGIN_PAUSED`, `MFA_TOKEN_INVALID`, `PIN_RESEND_COOLDOWN` |

Branch on `code`, never on the message text. A 401 from these endpoints is not toasted by `handleError`, so show `message` explicitly.

### `authWrapper.ts`
Route guards (`userIsAuthenticatedRedir`, `userRoleIsAdminRedir`, etc.). A signed-out user is sent to the login with `?redirect_to=` and returned there after sign-in (`loginRedirect.ts`).
**Legacy file — do not modify.** See [routing.md](routing.md) for usage context.

### `componentsWrappers.tsx`
`ErrorBoundary` — wrap a UI block in JSX. On a render error it shows the "Something went wrong." fallback and reports through `reportBoundaryError`. A failed dynamic import (a chunk from an older deploy) calls `reloadForStaleBuild()` — one reload per minute per tab — and shows the **Reload** modal when that reload is not allowed. Pass `resetKey` (tab, route, step) to clear the error when the key changes.

### `staleBuild.ts`
`isChunkLoadError(error)` — a failed dynamic import or CSS preload. `reloadForStaleBuild()` — reloads unless another reload happened within a minute or `sessionStorage['stale_build_reload_at']` cannot be written; returns `false` when it did not reload.

### `errorStatus.ts`
`getErrorResponse(error)`, `getErrorStatus(error)` — dependency-free readers of the axios response, shared by `forActions.ts` and the monitoring layer.

`isNotFoundOrForbiddenStatus(status)` — `true` for 404 and 403: the entity is missing or not the user's to open. A page that shows its own *Not Found* state branches on it instead of toasting (sc-47389, job post page).

### `spaviaReport.ts`
Display rules of the company-group monthly report (`views/SpaviaReport`, contract `THT-docs/docs/api/spavia-reporting.md`, sc-45123). Pure, no React; the types come from `store/slices/spaviaReport`. Report components format every figure through these helpers, never inline. Texts, labels, order, `display_name`, `figure` and `figure_label` come from the server and are rendered as sent; the frontend's own copy is in `views/SpaviaReport/constants.ts`, the calendar-date helpers (`formatReportDate`, `formatMonthKey`, `getNextMonthKey`) in `views/SpaviaReport/helpers.ts`.

| Export | Purpose |
|--------|---------|
| `EMPTY_VALUE` (`—`), `UNAVAILABLE_VALUE` (`N/A`) | A dash: nothing to measure in the period. `N/A`: the figure isn't available yet. A missing value is never shown as 0 |
| `formatCount(value)` / `formatPct(value)` / `formatDays(value)` | `1,083` / `42%` / `15.1d`; `—` for `null` or `undefined` |
| `formatScore(value)` | A rating to one decimal (`3.0`) |
| `formatFirstReply(hours)` | `47h` below 48 hours, days to one decimal from 48 (`2d`, `2.2d`) |
| `splitParagraphs(text)` | Server text split on blank lines, trimmed, empty parts dropped; `[]` for `null` |
| `getMeasureDisplay(measure, format, { zeroAsEmpty? })` | `{ text, kind }` of a `SpaviaMeasure`: `unavailable` → `N/A`; `available` with a number → `format(value)` (0 → `—` with `zeroAsEmpty`); anything else → `—`. Components render a measure with `views/SpaviaReport/components/MeasureValue`, which adds the N/A tooltip |
| `isFirstReplySlow(measure)` / `isOldestWaitLong(measure)` / `isNoShowHigh(measure)` | Red-figure thresholds, only for available values: over 24 hours / over 14 days / 35% and over |
| `hasUnavailable(...measures)` | Any of the measures (or action lists) has status `unavailable`: the section shows the N/A note (`UnavailableNote`) |
| `getScoreBand(value)` | `high` from 2.5, `mid` from 2.2, `low` below |
| `getBarWidthPct(value, max)` | Bar width in percent clamped to 0–100; 0 for `null` or `max <= 0` |
| `getMaxComparisonRate(rows)` | Largest hire rate of either group over the `available` rows, 0 when none: the one scale for every comparison bar |
| `getGroupCountsLine(row)` | `22 with · 8 without`, `N/A` for an unknown count |
| `getTopPerformersLine(row)` | `5 of 5 top performers`; `null` when there are no top performers or the number is unknown |
| `getTimeToHireLine(row)` | `Median time to hire: 15.1d with, 28.1d without`, the one-sided forms (`15.1d with. No hires without.`), `null` when neither group hired |
| `getWithheldMessage(row)` | `Not enough locations to compare: only N have this habit` and the `without` and both-groups forms, by `row.reason`; the verb agrees with a single location (`only 1 has this habit`, `only 1 is without it`); the bare prefix for any other reason |
| `getChange(current, prior)` | `{ direction: 'up' \| 'down' \| 'same', pct }`: the change in percent to one decimal, `null` from a prior 0; a change that rounds to 0 is `same` |
| `getHiresCaption(hires, prior, periodLabel)` / `getApplicantsCaption(applicants, prior)` | Network tile captions: `Up 24% from September`, `Same as September`, `Up from 0 in September`, `in <periodLabel>` without a prior / `from 1,083 applicants, down 6.6%`, `null` when applicants are unknown |
| `formatMonthRange(firstKey, lastKey)` | `YYYY-MM` keys → `May to September 2026`, `December 2025 to October 2026`, `October 2026` |
| `getHiresTrendMonths(months)` | The months of `network_health.hires_by_month` to draw. The API always sends 12 months, zero months included; the result starts at the first month with hires and runs to the end, so later zero months and the selected month stay; `[]` when no month has hires, and the chart then shows its empty text. The input is not changed |
| `getLastLoginLabel(lastEntryAt, coverageStatus, tz, dateFormat)` | `last login <date>` in the report zone; without a date `never logged in` only when coverage is `complete`, otherwise `last login unknown` |
| `getTenureLabel(tenureDays, createdDate, dateFormat)` | `835 days on Discovered (since 06/17/24)` (`1 day`); `Days on Discovered N/A` when either value is `null` |
| `filterScorecards(locations, filter, query)` | Scorecards of one group (`filter` is `'all'` or a `SpaviaGroupKey`) whose `name` contains the trimmed query, case-insensitive |
| `countScorecardsByGroup(locations, query)` | Query matches for `all` and each group key: the filter chip counts follow the search |
| `getNoMatchMessage(query, groupLabel?)` | `No locations match "x".`, `No locations match "x" in <group>.`, `No locations in <group>.`, `No locations.` |
| `getAnalysisParts(analysis)` | Analysis parts in server order as `{ key, heading, paragraphs }`, the correlation disclaimer appended once to `shared_habits` (or to the last part); the input is not changed |
| `getGroupReportLabel(groupName?)` | `<group name> Report`, `Report` while the name is missing: the menu button and the Users report-access toggle |

Result types: `MeasureDisplay`, `MeasureDisplayOptions`, `ScoreBand`, `Change`, `ScorecardFilter`, `ScorecardCounts`, `AnalysisPartView`.

### `spaviaReportShape.ts`
`isSpaviaReport(value)`: `true` when `value` is an object and every top-level section of the group report contract is an object: `brand`, `period`, `header`, `executive_summary`, `network_health`, `comparisons`, `recommended_actions`, `scorecards`, `analysis`, `export`. Only the sections are checked, not the fields inside them. `getSpaviaReport` rejects anything else with `status: null` and no toast: `null`, and the earlier payload (`network_kpis`, `trend`, `locations`, `narrative`, no `header`) that a backend without the current contract still returns. The page then shows its load error with a retry instead of crashing. Separate from `spaviaReport.ts` on purpose: that module's imports reach `reducers`, and the slice importing it would break its own load order.

`getSpaviaBuildState(value)` (sc-48916): `{ status, reason, retryAfterSeconds }` when the answer has `build_status` `generating` or `failed` (the report is still being built in the background, or its build failed; the report blocks are then `null`), otherwise `null`. `null` also for `ready`, for an answer without `build_status` (a backend before sc-48915) and for an unknown value, so those go through `isSpaviaReport`. `reason` is `failure_reason` only on `failed` and only when it is `build_failed`, `statement_timeout` or `lease_expired`, else `null`. `retryAfterSeconds` is `retry_after_seconds` when it is a positive finite number, else 5 for `generating` and 60 for `failed`. `getSpaviaReport` calls it before `isSpaviaReport` and stores the state in `spaviaReport.build`; `useSpaviaReport` polls on `generating`.

### `exportReportPdf.ts`
Client-side PDF of a report page (the back end has no export endpoint), Letter portrait. Pages use it through `views/Reporting/components/ReportPdfButton` (or `ReportExportButtons` in CSS reporting), which shows `templates/BlockingOverlay` and the failure toast.

| Export | Purpose |
|--------|---------|
| `exportReportPdf({ element, fileName, margin? })` | One-canvas path (`html-to-pdf-js`) for the CSS dashboards: rasterizes the whole element once and slices the bitmap into pages, pushing headings, `tr` and `[data-report-avoid-break]` past a page edge. Saves `<fileName>.pdf`. Fine for a few pages; a long document runs into the browser's canvas height limit |
| `prepareReportPrint({ element, margin? })` | Print path for long reports (`ReportPdfButton print`, the group report, sc-49323): lays the live element out for the page and resolves with a function that restores the screen layout. For a `null` element the function does nothing. The caller prints a copy of the element with the browser's print engine (`react-to-print`) and calls the restore function when the print dialog closes or printing fails |
| `getReportPrintPageStyle(margin?)` | CSS for the print frame of that path: `@page` Letter portrait with the margin, a white page, backgrounds printed without the user's "Background graphics" option (`print-color-adjust: exact`), no shadows (the macOS PDF engine draws a blurred shadow as a grey frame), and the two page-break attributes below |
| `AVOID_BREAK_ATTRIBUTE`, `KEEP_WITH_NEXT_ATTRIBUTE`, `PRINTING_ATTRIBUTE` | Names of the attributes below |

`margin` is in inches (default 0.6; the group report passes `PDF_MARGIN_IN`); `exportReportPdf` takes `fileName` without `.pdf` and does nothing for a `null` element. In both paths the element is first laid out at the printable width so charts redraw at page size. These attributes drive the export; all of them work in both paths except `data-report-keep-with-next`:

| Attribute | Put on | During the export |
|-----------|--------|-------------------|
| `data-report-no-print` | Toolbars, filters, toggles, buttons, info tips | Hidden |
| `data-report-print-only` | Content for the PDF only (the CSS print meta line), hidden on screen by its own inline `display: none` | Shown with `display: block`, then restored; the attribute alone does not hide anything |
| `data-report-printing` | Set by the exporter on the exported element | Lets styles change the print layout: `:global([data-report-printing]) …` in the module |
| `data-report-avoid-break` | A block | Not cut by a page edge when it fits on one page (`break-inside: avoid` in the print path) |
| `data-report-keep-with-next` | An element that must stay with the next block (a section heading) | Print path only: `break-after: avoid`. Ignored by `exportReportPdf` |

The print path gives a vector PDF (text can be selected and searched) through the browser's print dialog: the user picks **Save as PDF**, and the suggested name is the `fileName` of `ReportPdfButton`. Do not rasterize a long report: the paged `html2canvas` export this replaced took 11 minutes and produced a 96 MB file for a group of 1005 locations. Content outside an avoid-break block can be cut by a page edge, and so can a block taller than a page. Anything more the PDF needs (every group, every list expanded, filters ignored) is the page's own print mode: switch it on in the button's `onBeforeExport` with `flushSync`, so it is rendered before the layout is measured, and off in `onAfterExport` (see `views/SpaviaReport/SpaviaReport.tsx`).

### `reportError.ts`
Statuses of the reporting endpoints that get their own screen (`views/Reporting/components/ReportStateScreen`, with `onRetry`) instead of an error toast:

| Export | Purpose |
|--------|---------|
| `REPORT_STATUS_NO_ACCESS` (403) | The group or the per-user report feature is off |
| `REPORT_STATUS_NOT_FOUND` (404) | The selected cohort or account is gone or belongs to another group |
| `REPORT_STATUS_PAUSED` (503) | The reporting kill switch is on |
| `getReportErrorStatus(error)` | HTTP status of a failed request, `null` without a response |
| `isReportScreenStatus(status)` | `true` for the three statuses above |

A report thunk calls `handleError` only when `!isReportScreenStatus(status)` and passes the status on through `rejectWithValue`; the page decides which of the screens it renders. A 200 answer that holds no report, or a report without the shape of the current contract (`isSpaviaReport` for the group report), is rejected with `status: null` and no toast; the page shows its generic load error with a retry.

---

## Monitoring (`helpers/monitoring/`)

Error monitoring behind a vendor-neutral facade; Sentry is the first provider (sc-46855). Errors only: no tracing, no session replay. Without `VITE_SENTRY_DSN` at build time no Sentry provider is registered and the SDK is dropped from the bundle. Full description: THT-docs `docs/monitoring/sentry-frontend.md`.

Import from `helpers/monitoring` only. `@sentry/*` is an ESLint error outside `helpers/monitoring/providers/`.

| Export | Purpose |
|--------|---------|
| `reportError(error, context?)` | A caught failure that is a real error. `context`: `level`, `tags`, `extra`, `fingerprint` |
| `reportMessage(message, context?)` | A notable non-error event; rare |
| `addMonitoringBreadcrumb({ category, message, data? })` | Context that explains a later error, such as a state change before a failure |
| `reportApiError(error)` | Called by the `ClientApi` response interceptor only: reports status ≥ 500 outside the expected 503s, grouped by normalized endpoint, throttled per endpoint and status |
| `reportHttpFailure(error, { method, url, status })` | For raw `fetch` calls that bypass `ClientApi` (token refresh) |
| `reportBoundaryError`, `reportStaleBuild` | Called by `ErrorBoundary` only |
| `setMonitoringUser`, `clearMonitoringUser` | Driven by `hooks/useMonitoringUser` (mounted in `AppComponent`) and `clearSession()`; do not call them from features |

Rules:
- Do not report what `ClientApi` already reports: never call `reportError` for an axios error in a `catch`. `handleError` and `showError` do not report.
- Expected states are not errors: 4xx, validation, cancellation, kill switches. An expected 5xx state goes into `EXPECTED_FAILURES` in `monitoring/apiErrors.ts`.
- Never put emails, names, tokens or URLs with query strings into `tags`, `extra` or messages — use ids. `monitoring/scrub.ts` is a safety net, not permission.
- Initialisation is the first import of `src/index.tsx` (`helpers/monitoring/init`); do not initialise anywhere else.
- The off switch for an environment is a disabled client key in Sentry, not a flag in code: after a 401 or 403 from Sentry the transport (`providers/sentryTransport.ts`) sends nothing for that DSN for one hour, remembered in `localStorage` under `monitoring:sentry-rejected` (sc-47464).
- A new provider is a file in `providers/` plus a line in `createMonitoringProviders()` (`config.ts`); application code does not change.

---

## Recorded interviews (`helpers/recordedInterviews/`)

One-way interview redesign, recorded answers (epic 45130). Contract: THT-docs `docs/api/recorded-interviews.md`, base path `/api/v2/myaccount/recorded-interviews`. No React; the types come from `store/slices/recordedInterviewDefinitions/types`, `store/slices/recordedInterviewTemplates/types` and `store/slices/recordedInterviews`. The recruiter setup (builder, Processing, to-do, templates, Send due date) renders the redesign only when `useRecordedInterviewRedesignEnabled().enabled` (see Hooks); otherwise today's flow runs untouched. The candidate card's Interview tab is the exception: its redesigned layout shows for every company in company context, switch on or off. There the switch off removes Re-issue and Allow more formats from the one-way cards, keeps today's question text and today's search over the stored question text in the interview items, and drops the due date from the Send dialog opened from the tab (see the hook's row). Guests and the company-group context keep today's Interview tab.

### `errors.ts`
Reading a failed recorded-interview request. Branch on the parsed code, never on the toast alone.

| Export | Purpose |
|--------|---------|
| `getRecordedInterviewError(error)` | `{ status, code, message, fieldErrors, currentVersion }` from any object whose `response` is an object: an axios error, or a plain object shaped like one (`isAxiosError` is not checked then). `status` is `response.status`; from the envelope `response.data.data` come `code`, `full_message` / `message` (else a `response.data.result_text` other than `failure` and `Success`), `field_errors` (`{ field, message, code }`) and `current_version`; a missing or non-object envelope gives `code: null`, `fieldErrors: []` and `currentVersion: null` with the status kept, and `message` still comes from a `response.data.result_text` other than `failure` and `Success` (e.g. `'Access denied'`). Without an object `response`, `isAxiosError === true` (a network error) gives the empty result (`status: null`, `code: null`, `message: ''`, `fieldErrors: []`, `currentVersion: null`) and anything else gives `null`, as does a value that is not an object |
| `RECORDED_INTERVIEW_ERROR_CODES`, `RecordedInterviewErrorCode` | The codes the API sends. `VERSION_CONFLICT` → refetch and tell the user the item changed; `REDESIGN_OFF` → message and back to today's flow; `INVALID_INPUT` / `SETTINGS_CONFLICT` → `fieldErrors` shown at the field; `ANSWERS_EXIST` → an unassign refused because the candidate already answered |
| `getRecordedInterviewCodeMessage(code)` | Our copy of a code from `RECORDED_INTERVIEW_ERROR_MESSAGES` (assets and uploads, not found, storage, reused request id, assignment codes); `null` for a code without copy |
| `getRecordedInterviewErrorMessage(error)` | The code's copy, else the server message, else `''` |
| `INTERVIEW_SAVE_FAILED_MESSAGE`, `TEMPLATE_SAVE_FAILED_MESSAGE` | The PRD texts of a failed save, *The interview could not be saved. Review the settings and try again.* / *The template could not be saved. Review the settings and try again.*: the `fallback` of `handleError` / `showError` in `validateRecordedInterviewDefinition` and `saveRecordedInterviewDefinition`, in `saveRecordedInterviewTemplate`, in the builder's inline save path (`views/RecordedInterviewBuilder/hooks/useBuilderDraft.ts`, whose `VALIDATION_FAILED_MESSAGE` / `TEMPLATE_VALIDATION_FAILED_MESSAGE` are these constants) and in *Save as new template*. Import them, never repeat the text |
| `fieldErrorsByPath(fieldErrors)` | `fieldErrors` → `{ [field]: message }`, the first message of each path kept |
| `joinUniqueErrorMessages(errors)` | The non-empty messages of a `{ key: message }` map without duplicates, joined with a space: one line for the field errors that have no field on the screen (the builder's `otherErrors` from `splitDraftFieldErrors`) |

### `pendingBackend.ts`, `devMocks.ts`
Features the UI is built for but the backend does not serve yet. `RecordedInterviewPendingFeature`: `followups`, `retry_processing`, `summary`; `RECORDED_INTERVIEW_PENDING_BACKEND` holds the flag of each, set to `false` when its endpoint ships. Media, attachments, templates, no deadline, recorded voice, unassign, allowed formats, downloads and Preview as candidate are live and use no dev mocks.

| Export | Purpose |
|--------|---------|
| `isRecordedInterviewFeatureAvailable(feature)` | `true` when the backend serves the feature or dev mocks are on: the UI of a pending feature renders only behind it |
| `isRecordedInterviewFeaturePending(feature)` | The flag itself |
| `areRecordedInterviewDevMocksEnabled()` | Dev build only (`import.meta.env.DEV`) and `localStorage` `recorded_interview_dev_mocks` (`RECORDED_INTERVIEW_DEV_MOCKS_KEY`) set to `1` |
| `withRecordedInterviewDevMock(feature, request, fixture)` | The only way a pending feature reaches the network (`devMocks.ts`): runs `request` once the feature is no longer pending; while it is pending, returns `fixture()` after 300 ms with dev mocks on and throws `Error('PENDING_BACKEND')` (`RECORDED_INTERVIEW_PENDING_BACKEND_ERROR`) otherwise |

### `definitionDraft.ts`
The builder's editable copy of a definition, `BuilderDraft`. Questions and options carry a client `key` (uuid) for React keys, drag and field errors; positions come from the order.

| Export | Purpose |
|--------|---------|
| `definitionToDraft(definition, jobPostId)` | A definition → draft, questions and options sorted by `position`; `intro_video_url` and `outro_video_url` go through `toLegacyVideoUrl`, so a legacy link the server reads as `""` is no video in the builder (no legacy player, no Replace-only hint). Every read into the draft passes here: the interview, a template in template mode and a *Use a template* source (through `copyDefinitionAsDraft`). `null` → a new draft: recorded video, review before submit on, deadline `NEW_DEFINITION_DEADLINE_DAYS` (14), one empty open question |
| `toLegacyVideoUrl(url)` | A legacy intro or outro link as the draft keeps it: `null` for `""`, `null` or a missing value, else the link unchanged. Until the backend stops reading such links as `""`, a template save with one empty and one real link fails ("Legacy video URLs are read-only") |
| `draftToDefinitionPayload(draft)` / `getDraftSnapshot(draft)` | Draft → definition with `position` from the order / its JSON, compared to detect unsaved changes |
| `copyDefinitionAsDraft(definition, jobPostId)` | Another interview or a template as a draft: definition id, version, question ids and option ids are dropped; video asset ids, attachments and the legacy video links (`intro_video_url`, `outro_video_url`, `question_video_url`) are kept (an empty intro or outro link becomes `null`, as in `definitionToDraft`). *Use a template* replaces the whole draft with it, name included, and keeps the edited interview's id, version and job. Validate and save then add `source_interview_template_id` or `source_interview_definition_id` to the body, and the definition carries the source's `intro_video_url` and `outro_video_url` exactly as the source has them, `""` included (the server requires an exact match; a replaced video sends its asset id, which wins). Questions go out with `question_video_asset_id` only: a copied `question_video_url` stays in the draft (it counts in `hasQuestionVideo`) but is not in the request |
| `createEmptyQuestionDraft(type = 'open')` / `createEmptyOptionDraft()` | A new question (multiple choice starts with two empty options) / option, with a fresh key |
| `moveDraftQuestion(draft, from, to)` | Reorder; the same draft for a move that is out of range or changes nothing |
| `hasQuestionVideo(question)` | The question has a video asset id or a legacy video link |
| `hasDraftQuestions(draft)` | Looks at the questions only. `true` when the draft has more than one question, or when its one question differs from a new starter question in its text (trimmed: whitespace only counts as empty), options, attachments, question video (asset id or legacy link), `question_id`, type, minimum length, prep time, tries limit or follow-ups. `false` for no question or a single untouched starter question. Interview-level edits (name, formats, settings, intro and outro, deadline) do not change the result. *Use a template* asks for the replace confirmation when it is `true` and replaces the draft at once otherwise |
| `getDraftConflicts(draft, capabilities)` | Settings that cannot go together, as `{ questionKey, kind, message }`: prep time with a question video (`prep_with_video`), prep time with tries other than 1 (`prep_with_tries`), a format the company does not offer (`format_not_offered`, `questionKey: null`). Conflicts are flagged and block Continue, never fixed silently |
| `getBuilderBlockedReason(draft, conflicts, fieldErrors, mode = 'interview')` | The first validation problem of the draft, in this order: no format (`NO_FORMAT_REASON`), no question (*Add at least one question.*), no name (`NAME_REQUIRED_REASONS[mode]`), questions with a problem (*1 question needs attention.*, *3 questions need attention.*, counted by `countQuestionsNeedingAttention`), a deadline outside 1 to 365 days (`DEADLINE_RANGE_REASON`), a `format_not_offered` conflict (its message), any other field error (*Fix the highlighted fields.*); `null` when the draft passed these checks, which alone does not allow saving. `useBuilderDraft` passes the entry's `mode` (`RecordedInterviewBuilderMode`) and gives its read-only message instead while the builder is read-only; `RecordedInterviewBuilder` falls back to the upload or recorder reason (`mediaBlockedReason`) when the draft reason is `null`, and `ActionBar` disables **Submit** (interview mode) or **Save template** (template mode) with the combined reason |
| `getQuestionProblem(question, conflicts, fieldErrors)` | The warning under a question's row in the builder list, the first that applies: *Write the question.* (no visible text; text stored as HTML is read through `convertToPlainText`), *Add at least two options.* (fewer than two filled options), *This question has an empty answer option.*, the `prep_with_video` conflict (*Prep time and a question video can't be used together. Remove one.*), the `prep_with_tries` conflict (*Questions with prep time allow one try. Set tries to 1.*), else the question's first field error (`getFieldErrorUnder` at `questions.<key>`); `null` when none |
| `countQuestionsNeedingAttention(draft, conflicts, fieldErrors)` | How many questions of the draft have a `getQuestionProblem` |
| `MAX_DEADLINE_DAYS`, `isDeadlineInvalid(days)` | 365 / `true` for a value that is not `null` and not a whole number from 1 to 365 (`null` is *No deadline*) |
| `NO_FORMAT_REASON`, `NAME_REQUIRED_REASONS`, `DEADLINE_RANGE_REASON` | *Choose at least one way to answer.* / `{ interview: 'Enter the interview name.', template: 'Enter the template name.' }` / *Set the deadline between 1 and 365 days.*: shared by `getBuilderBlockedReason`, the builder header's name field and Save as template, import them rather than repeat the text |
| `summarizeQuestionMeta(question)` | `QuestionMeta` `{ items, hasPrep, hasVideo }` of a question row in the builder list (the row joins `items` with ` · ` after a camera icon for `hasVideo` and a clock icon for `hasPrep`). An open answer: `At least 30 sec` (only with a minimum), `20 sec prep` (only with prep), the tries (`One try` with prep and one try, else `1 try`, `3 tries`, `Unlimited tries`), `Question video`, `2 attachments`. Multiple choice: `Multiple choice`, `3 options` (filled options only), then the video and attachments; `hasPrep` is `false` |
| `formatTriesCount(tries)` | `1 try`, `3 tries`: the tries select of the question editor |
| `summarizeQuestion(question)` | One line of a question's settings: `Open answer · Min 1 min · 1 try · 30 sec prep · 1 attachment`, `Multiple choice · 3 options`. The builder's question rows show `summarizeQuestionMeta` instead |
| `getQuestionFieldKey(questionKey, field?)` / `getOptionFieldKey(questionKey, optionKey, field?)` | Field-error keys by client key: `questions.<key>.text`, `questions.<key>.options.<key>.text` |
| `mapFieldErrorsToDraft(fieldErrors, draft)` | Server paths (`definition.questions[1].options[0].text`) → those keys |
| `splitDraftFieldErrors(fieldErrors, draft)` | `{ fieldErrors, otherErrors }`: errors on a field the builder edits, and the rest. `followup_limit` counts as editable only while `followups` is available |
| `getFieldErrorUnder(fieldErrors, key)` / `omitFieldErrors(fieldErrors, prefixes, exactKeys?)` | The first error at or under a key / the map without the errors at or under the prefixes and at the exact keys (the same object when nothing matches), used when a field is edited |

### `questionEditing.ts`
Question text in the builder and on read-only screens, and the answer type in the builder. A question's text is plain text with `{{token}}` shortcodes; the editor shows it as Quill HTML with token spans.

| Export | Purpose |
|--------|---------|
| `questionTextToEditorHtml(text)` / `editorHtmlToQuestionText(html)` | Plain text (or the HTML of older flows) → editor HTML / editor HTML → plain text with NBSP as a space, trailing spaces of each line and the ends trimmed; each empty paragraph stays a blank line (`convertToPlainText` with `keepBlankLines`), so a reopened question keeps its spacing |
| `questionTextToPlain(text)` | HTML stored by older flows → plain text; plain text is returned as is. Text counts as HTML only when it holds a complete structural tag (`<p>`, `<br>`, `<div>`, `<table>`, `<ul>`, `<ol>`, `<h1>`–`<h6>`, attributes allowed), so `a <b> c` or `x < y > z` stay plain |
| `questionTextToDisplayHtml(text)` | A stored question text (plain, or the HTML of older flows; `null` → `''`) → display HTML for `dangerouslySetInnerHTML`: markup shown as text, line breaks as `<br>`, tokens as chips, a space after a chip that a letter or digit follows directly |
| `escapeHtml(text)` | Escapes `&`, `<`, `>`, `"` and `$`: any other text that goes into display HTML |
| `highlightDisplayHtml(html, search, wrap)` / `displayHtmlHasMatch(html, search)` | Wraps each match of `search` in the text of display HTML with `wrap(match)` (tags and character entities are never split; the search is escaped like the text; an empty search changes nothing) / whether there is such a match, so a filter and its highlight agree |
| `normalizeQuestionText(text)` | The text after a round trip through the editor, as the builder saves it; imported questions go through it |
| `questionTextToPreview(text)` | Tokens → `[Token name]` for a read-only line |
| `QUESTION_TEXT_EXCLUDED_TOKENS` | Tokens a question cannot use: links, estimated length, signature, current year |
| `getOpenQuestionSettings(question)` / `getOpenQuestionPatch(kept?)` / `getMultipleChoicePatch(keptOptions?)` | Switching the answer type: the open-answer settings to keep / the patch back to an open answer with them / the patch to multiple choice, filled up to `MULTIPLE_CHOICE_MIN_OPTIONS` (2) options, with the open-answer settings reset |
| `summarizePlanQuestion(question)` | The settings line of a question in a sent interview's plan (`RecordedInterviewPlanQuestion`, the question plan of the candidate card's Interview tab), by the rules of `summarizeQuestionMeta`: `At least 15 sec · Unlimited tries`, `20 sec prep · One try · Question video · 1 attachment`, `Multiple choice · 3 options` |
| `QUESTION_OPTION_MAX_LENGTH` | 500 characters per answer option |

Never put raw question text into `dangerouslySetInnerHTML`: render it through `questionTextToDisplayHtml` (on one line, `questionTextToLineHtml` of `answerBrowser.ts`) and escape any other text with `escapeHtml`.

### `format.ts`, `interviewSettings.ts`, `templateSummary.ts`
Labels and the summary lines of the builder (`templates/CollapsibleSettingsRow`, Save as template), the template tiles and *Use a template*:

| Export | Purpose |
|--------|---------|
| `RECORDED_FORMAT_LABELS`, `formatRecordedFormats(formats)` | `Recorded video`, `Recorded voice`, joined with `, ` |
| `RECORDED_FORMAT_SHORT_LABELS`, `formatRecordedFormatsShort(formats)` | `Video`, `Voice`, joined with `, `: the format tiles of the builder, the interview picker rows, the one-way automation block in Processing and the style row summary |
| `QUESTION_TYPE_LABELS` | `Open answer`, `Multiple choice` |
| `formatDeadlineDays(days)` | `14 days`, `1 day`; `No deadline` for `null` |
| `formatDeadlineLabel(days)` | `14-day deadline`, `1-day deadline`; `No deadline` for `null`: the deadline of a template tile and of a *Use a template* row |
| `describeIntroOutroVideo(hasIntro, hasOutro)` | `Intro and outro video`, `Intro video`, `Outro video`; `null` for neither, so a caller adds its own fallback (`summarizeTemplateContents` says `No intro or outro video`, the replace confirmation says `None`, a tile and a source row leave the label out) |
| `RECORDED_FORMATS`, `toggleRecordedFormat(formats, format, checked)` | Formats in display order / the list after a checkbox change, always in that order (`interviewSettings.ts`) |
| `SettingsSummary` | `{ text, invalid }`: a settings row summary that can be an error; pass `invalid` to the row's `invalid` (`interviewSettings.ts`) |
| `summarizeStyleAndFormats({ allowed_formats })` | `SettingsSummary`: `Recorded answers: Video, Voice`; no format → `Choose at least one way to answer`, `invalid: true` |
| `summarizeIntroOutro(draft)` | `Intro: text and video · Outro: none`; each side `text and video`, `text`, `video` or `none` |
| `summarizeDeadline({ deadline_days })` | `SettingsSummary`: `14 days after it's sent`, `No deadline`; a value `isDeadlineInvalid` rejects → `Set between 1 and 365 days`, `invalid: true`. The one-way automation block in Processing shows its `text` |
| `summarizeReview({ review_before_submit })` | `On` / `Off` |
| `getTemplateNameFromInterview(name)` | The interview name cut to `TEMPLATE_NAME_MAX_LENGTH` (200), the default template name (`templateSummary.ts`) |
| `TEMPLATE_SOURCE_LEGACY_VIDEO_REASON` | Why Save as template is disabled after *Use a template* applied a template and the draft holds a legacy intro or outro link: `Submit the interview first, then save it as a template.` A media reason, when there is one, is shown instead (`templateSummary.ts`) |
| `summarizeTemplateContents(draft)` | What a template saved from the draft keeps, one line each: questions with their settings, answer formats, intro and outro video, question videos, attachments, deadline, review before submitting |

### `interviewSources.ts`
*Use a template* in the builder (interview mode): the rows of its three sources (Templates, This job, Other job posts), the source read in full after a pick, and the replace confirmation. Labels come from `format.ts`.

| Export | Purpose |
|--------|---------|
| `summarizeInterviewSource(item)` | The row line of a template or definition list item: `3 questions · Recorded video · Intro video · 14-day deadline`; no video label when there is no video, `No deadline` for `null` |
| `templateToSourceRow(item)` / `definitionToSourceRow(item, withJobTitle)` | A template list item / a definition list item → `InterviewSourceRow` `{ key, kind, id, name, jobTitle, summary }`, keyed `template-<id>` / `definition-<id>`. `jobTitle` is the item's `jobpost_title` only with `withJobTitle` (Other job posts), else `null` |
| `getTemplateSourceDefinition(detail)` | The definition of a template detail, a blank `interview_name` replaced by the template name |
| `toDefinitionSource(kind, id, definition)` | The `DefinitionSource` `{ kind, id, intro_video_url, outro_video_url }` (links as the source has them, `null` when absent) that `applySource` keeps with the draft and validate and save take as `source` |
| `describeReplacedDraft(draft)` | The label and value pairs of the replace confirmation, from the current draft: name (`No name`), questions, answer formats and settings (`No answer format`), intro and outro video (`None`), deadline (`formatDeadlineDays`) |
| `InterviewSourceRow`, `InterviewSourceRead`, `ReplacedDraftItem` | A source row; `{ row, source, definition }` once the picked source is read; one `{ label, value }` line of the confirmation |

### `dueDate.ts`
Due date of a sent interview:

| Export | Purpose |
|--------|---------|
| `getRecruiterTimeZone()` | The browser's zone when it is valid, else `UTC` (`FALLBACK_RECRUITER_TIME_ZONE`) |
| `isDueDateSelectable(date, now)` | Only days after today, compared as `YYYY-MM-DD` |
| `defaultSendDueDate(currentDueDate, deadlineDays, now)` | The current due date while it is still selectable, else today plus the interview's deadline days, else `null` (no deadline) |
| `toDueDatePayload(date)` | `YYYY-MM-DD` |

### `builderAssets.ts`
Intro, outro and question videos (MP4, WebM) and question attachments (PDF, PNG, JPEG, narrowed by the types the server allows):

| Export | Purpose |
|--------|---------|
| `RECORDED_INTERVIEW_VIDEO_ACCEPT` | `.mp4,.webm` for the file input |
| `getVideoFileError(file, maxBytes)` / `getAttachmentFileError(file, maxBytes, contentTypes)` | The check before an upload: the extension decides the type, a reported MIME type that contradicts it is rejected (`audio/webm` counts as `video/webm`; an empty or `application/octet-stream` type is not checked), then the size; `null` when the file is fine |
| `getAssetContentType(file)` | The content type to send: by extension, else the reported type, else `application/octet-stream` |
| `getRecordedVideoFile(blob)` | A recording → `recording.webm` (or `recording.mp4` for an MP4 blob) |
| `isRecordingStreamLive(stream)` | The camera stream still has a live video track |
| `revokeLocalPreviewUrl(url)` | Revokes `blob:` URLs only |
| `isPreviewExpired(expiresAt)` | A signed preview URL is past its `expires_at` |
| `getAssetErrorCodeMessage(errorCode)` | Copy of an asset's processing `error_code` (`FILE_MISMATCH`, `INVALID_SIGNATURE`, `INVALID_ATTACHMENT`, `INVALID_VIDEO`, `CONVERSION_FAILED`), a generic text otherwise |
| `getRecordedInterviewAssetErrorMessage(error)` | A failed upload request: the code's copy, else the first field error, else the server message, else a generic text |
| `describeContentTypes(types)` / `formatMegabytes(bytes)` / `isImageContentType(type)` | `PDF, PNG or JPEG` / `25 MB` / `image/*` |

*Choose from uploaded* (intro, outro and question video, `views/RecordedInterviewBuilder/components/ChooseUploadedVideoModal`) lists the company's earlier uploads with `listRecordedInterviewAssets({ purpose, keyword, page })` from `store/slices/recordedInterviewDefinitions`: `GET /api/v2/myaccount/recorded-interviews/assets/list` with `definition_scope=company`, the purpose, `keyword` only when it is not empty, `page` (from 0) and 25 per page. It resolves with `PageData<RecordedInterviewAssetListItem>` (`asset_id`, `file_name`, `purpose`, `status`, `playback_url`) and rejects with the axios error when the request fails; without a company scope it rejects with `Error('ASSET_NO_SCOPE')` (compare `error.message`; the constant is not exported from the slice entry). The paging and search state is the modal's `hooks/useUploadedVideos.ts`.

### `importedQuestions.ts`
Questions brought into the builder from interview guides and Kingsley:

| Export | Purpose |
|--------|---------|
| `toImportedGuides(prefix, sources)` | Guide sources → `{ key, name, description, questions }` for the picker: the name is `template_name`, else `interview_name`, else `Untitled guide`; a guide that is not a template is described by its job title; empty questions and guides are dropped |
| `guideQuestionsToDrafts(questions)` / `kingsleyQuestionsToDrafts(data)` | Picked texts / Kingsley's `interview_questions` sorted by `question_order` → new open questions, text through `normalizeQuestionText`, empty ones dropped |
| `mergeKingsleyQuestions(current, proposed, mode)` | Kingsley's proposal merged into the draft's questions, `KingsleyMergeResult` `{ questions, kept, added, removed }`; texts are compared after `normalizeQuestionText`. `replace`: the proposal in its order, where a proposed question with the text of a current one is that current question object (its settings, video and attachments kept; each current question matches once), and `removed` counts the current questions left out. `append`: the current questions, then the proposed ones whose text is not there yet (a repeat inside the proposal is dropped too); `removed` is 0. `KingsleyMergeMode`: `replace`, `append`. The proposal under the Kingsley panel (`views/RecordedInterviewBuilder/components/KingsleyPanel/components/KingsleyProposal`) builds its *Replace all questions* and *Add to the end* lists with it and marks a kept question by object identity |

### `kingsleyContext.ts`
The builder's Kingsley side panel (`views/RecordedInterviewBuilder/components/KingsleyPanel`, `KingsleyChat` with `functionType="create_interview_guide"`):

| Export | Purpose |
|--------|---------|
| `buildKingsleyStage({ interview_name, questions })` | The `current_stage` sent with every message (`buildRequestExtras`): the JSON text `{"interview":{"interview_name":…,"questions":[{"question_order":1,"question_text":…}]}}`, each question as plain text (`questionTextToPlain`), trimmed |
| `getKingsleyPlacementId({ mode, jobPostId, templateId })` / `UNSAVED_KINGSLEY_PLACEMENT_ID` | The chat's `placement_id` (`KingsleyPlacementSource`): `company_jobposting_id::<jobPostId>` in interview mode, `recorded_interview_template_id::<templateId>` in template mode; `company_jobposting_id::0` when there is no job or the template is not saved yet |

### `processingBuilder.ts`, `toDoCreatorState.ts`
Round trips to the builder from screens that keep their own state, on top of `useOpenRecordedInterviewBuilder`:

| Export | Purpose |
|--------|---------|
| `getProcessingBuilderEntry({ companyJobPostingId, definitionId, statusId, automationId, pathname })` | The builder entry from Processing: returns to `<pathname>?status_id=<id>` with `{ statusId, automationId }` as its context |
| `readProcessingBuilderContext(result)` | That context from a builder result; `null` for a result of another origin |
| `ONE_WAY_INTERVIEW_AUTOMATION_CODE` | `one_way_interview` |
| `getToDoCreatorBuilderEntry(state, returnPath)` | The builder entry from the to-do list link creator, the creator's state serialised into the context |
| `readToDoCreatorReturn(location, companyJobpostingId)` | `{ state, pickedInterviewId }` after the builder: the creator state, checked field by field (`null` when anything is off or the job differs), and the saved interview, else the one picked before |
| `serializeToDoCreatorState(state)` / `restoreToDoCreatorState(value)` | The state as plain JSON / back, with the checks |

Components load and save through the slice hooks, not through thunks: `useRecordedInterviewDefinition(definitionId)`, `useRecordedInterviewDefinitionsList(companyJobpostingId, keyword?, enabled?)` (`items`, `total`, `loading`, `failed`, `reload`, `refresh`) and `useRecordedInterviewDefinitionActions()` (`validate`, `save`, `archive`, `readSource(definitionId)`, `preview(definition)`, `resetList()`) from `store/slices/recordedInterviewDefinitions`; `useRecordedInterviewTemplates({ keyword })` (paged list with `loadMore`, `reload`, `refresh`, `duplicate`, `remove`), `useRecordedInterviewTemplate(interviewTemplateId)` and `useRecordedInterviewTemplateActions()` (`save`, `read(interviewTemplateId)`, `refreshList()`) from `store/slices/recordedInterviewTemplates`; `useRecordedInterviewAssignments(companyJobpostingCandidateId)` from `store/slices/recordedInterviews`. `useRecordedInterviewTemplateActions().save(body)` creates a template, or updates one when `body` carries `interview_template_id` and `expected_version`; every call sends a new `request_id`. It resolves with the saved template and rejects with the axios error; a 400 or 409 shows no toast, so the caller reads it with `getRecordedInterviewError` and shows the field errors inline (Save as template, the builder in template mode). On the list hooks, `reload` reads page 0 of the hook's own query again (job and keyword for definitions, keyword for templates). `refresh` forces a fresh read of the list after a picked source turned out to be missing. `readSource` reads a definition in full without making it the open one; `read` reads a template detail through the thunk of `useRecordedInterviewTemplate`, so the slice stores it as the current template (a 404 marks it missing). Both resolve with the result and reject with the axios error (*Use a template*). `resetList()` drops the stored definitions list, so the next list hook that mounts reads it again. `refreshList()` does what the templates list `refresh` does. `preview(definition)` posts the definition (`toDefinitionPayload` with the legacy video URLs) to `POST /api/v2/myaccount/recorded-interviews/preview`, then reveals every prep question with `POST …/preview/questions/start`, all in parallel, and merges them in (`previewBody.ts`); it resolves with the candidate body (`InterviewPreviewBody`), or `undefined` without a company scope, and rejects with the axios error without a toast (read it with `getRecordedInterviewError`).

### `automationTile.ts`
The one-way interview tile among the automations of a status in Processing (`AllAutomation`, `RecommendedAutomation`):

| Export | Purpose |
|--------|---------|
| `getAutomationTileText(automationCode, serverText, isRedesignEnabled)` / `ONE_WAY_INTERVIEW_TILE_TEXT` | *Let candidates answer your questions on their own time* for `one_way_interview` (`ONE_WAY_INTERVIEW_AUTOMATION_CODE`) while the redesign switch is on; the server's text for any other tile or with the switch off |

The helpers below serve the candidate card's Interview tab (`views/CandidateProfile/components/Interview`).

### `assignmentStatus.ts`
An assignment's chip, summary line and order:

| Export | Purpose |
|--------|---------|
| `getAssignmentDisplayStatus(assignment)` / `ASSIGNMENT_DISPLAY_STATUS_LABELS` | `unassigned`; `submitted` → `completed`; pending uploads → `uploading`; `is_past_due` → `past_due`; else the server status (`not_sent`, `sent`, `in_progress`) / their labels (`Not sent` … `Unassigned`) |
| `formatAssignmentDate(value)` / `formatAssignmentDueDate(assignment)` | `MM/DD/YY` (`ASSIGNMENT_DATE_FORMAT`), read with `parseServerDate` (a date-only value is that day, a time without an offset is UTC, shown in the local zone) / `due_date`, else `due_at`, in that format; `null` without a due date |
| `formatAssignmentDateTime(value)` / `ASSIGNMENT_DATE_TIME_FORMAT` | `11/21/26, 3:05 PM` (`MM/DD/YY, h:mm A`), read like `formatAssignmentDate`: the times of the card's steps (`AssignmentSteps`) |
| `formatAssignmentSummary(assignment)` | By the server status: `3 questions` when not sent; `3 questions · Submitted 11/21/26` when submitted; else `3 questions · Sent 11/20/26 · Due 12/01/26`. A missing date is left out |
| `sortAssignmentsForDisplay(assignments)` | Not sent first, then the newest `sent_at`, then the highest id; the input is not changed |
| `getNewestSubmittedAssignmentId(assignments)` | The submitted assignment with the latest `submitted_at`, `null` when none: the card a link to the submitted interview opens |
| `withoutWriteActions(assignment)` / `ASSIGNMENT_WRITE_ACTIONS` | The assignment without send, change due date, allow formats, comment, re-issue and unassign in `allowed_actions`: a read-only view (`templates/ReadOnlyScope`) |
| `withUnassignedSendAction(assignment)` | An unassigned assignment with `send` added to `allowed_actions` (the server allows only `view` there); any other assignment, or one that already has `send`, is returned as it is. The Interview tab (`OneWayInterviews`) applies it before `withoutWriteActions`, so a locked candidate or a read-only company still gets no Send. *Send via email* on an unassigned card first assigns the interview again (`POST …/assignments`, `assignAgain(requestId)` of `useRecordedInterviewAssignmentCommands`), then sends the email |

### `answerBrowser.ts`
The answer browser of a card: questions, answers and the submission picker.

| Export | Purpose |
|--------|---------|
| `formatLegacyNote()` | The fixed note on a legacy submission: `Recorded before this update: one recording per question, no follow-ups, and comments without times.` |
| `getCandidateFirstName(firstName, fullName)` | The first name, else the first word of the full name, else `The candidate` |
| `questionTextToLineHtml(text)` | `questionTextToDisplayHtml` on one line: line breaks become spaces |
| `isAssignmentNotStarted(assignment)` | Not unassigned, no `started_at`, and no submission yet or still `not_sent` / `sent` |
| `sortByPosition(items)` | A copy sorted by `position` |
| `getAcceptedAnswer(answers, questionId)` | The question's accepted top-level answer (not a follow-up), `null` when none |
| `isMultipleChoiceAnswer(question, answer)` | A multiple-choice question, or an answer with a selected option |
| `describeAnswer(question, answer, commentCount = 0)` | `Not answered yet`, `Multiple choice`, the duration (`1:05`), else the format label, else `Answered`; an answer with comments adds ` · 2 comments` |
| `getSubmissionChoices(assignment, submissions)` / `CURRENT_SUBMISSION_CHOICE` | The submission picker: `Current` first (its id, else `0`), then earlier submissions newest first as `Replaced 11/20/26` or `Unassigned 11/20/26`. An unassigned assignment has no `Current` |
| `getReadErrors({ contentShown, answersShown, listFailed, detailFailed })` | The read-error lines. While nothing is shown: `The answers couldn't be loaded.` when either read failed (`listFailed` or `detailFailed`). With content shown: `Earlier submissions couldn't be loaded.` when `listFailed`, and `These answers couldn't be refreshed and may be out of date.` when `answersShown` and `detailFailed`. `[]` when none applies, so a first load shows no error |

### `answerPlayback.ts`
The answer player:

| Export | Purpose |
|--------|---------|
| `RECORDED_INTERVIEW_PLAYBACK_SPEEDS`, `formatPlaybackSpeed(speed)` | 0.5, 0.75, 1, 1.25, 1.5, 2 / `1.5x` |
| `isRecordedInterviewPlaybackSpeed(speed)` | 0.5 to 2 in steps of 0.25: a rate set through the browser's own controls is kept only when it passes |
| `getTimelinePercent(positionMs, durationMs)` | Position on the timeline, 0 to 100; 0 without a duration |
| `getMediaDurationMs(seconds, fallbackMs)` | The media element's `duration` in ms when it is finite and positive, else `fallbackMs` (the answer's `duration_ms`), else 0 |
| `findActiveSegmentIndex(segments, currentMs)` | The transcript segment playing now: the last one started at or before `currentMs`, while `currentMs` is before its `end_ms`; -1 otherwise |

### `transcript.ts`
The full transcript of a submission (view, search and `.txt` download) and the card's dates:

| Export | Purpose |
|--------|---------|
| `buildFullTranscript(answers, questions)` | One `FullTranscriptEntry` per question in position order: `Question 1`, the question as a plain line and as display HTML, and the answer: the accepted answer's transcript (else its segments joined), the chosen option, `Not answered` or `Transcript not available` (`TRANSCRIPT_NOT_ANSWERED`, `TRANSCRIPT_NOT_AVAILABLE`, `answerKind: 'missing'`) |
| `questionTextToTranscriptLine(text)` | The question as plain text on one line, tokens as `[Token name]` |
| `fullTranscriptToText(entries)` | The file text: `Question 1: <question>` and the answer on the next line, blocks separated by a blank line |
| `highlightFullTranscript(entries, search)` | `{ entries, matchCount }`: each entry gains `headingHtml` and `answerHtml` with every match of the trimmed search in `<mark>` (`highlightDisplayHtml`), counted |
| `formatTranscriptMatchCount(count)` | `No matches`, `1 match`, `3 matches` |
| `getTranscriptFileName(candidateName, interviewName)` / `downloadTranscriptText(text, fileName)` | `Ann Lee - Intro - transcript.txt` (`Candidate` without a name) / saves the text as UTF-8 with `file-saver` |
| `expectsRecordedAnswers(assignment)` / `hasRecordedAnswers(answers, questions)` | The interview can have recordings (legacy flow, or any open question) / some question has an accepted answer that is not a choice: *Download all* shows by them |
| `formatInterviewDates(assignment)` | `Sent 11/20/26 · Started 11/21/26 · Completed 11/21/26`, missing dates left out |

### `activity.ts`
The activity log of an assignment. `dateFormat` is the user's date format, `timeZone` the zone to show:

| Export | Purpose |
|--------|---------|
| `getActivityLabel(entry, dateFormat, timeZone)` | The event's label: a fixed one (`ACTIVITY_EVENT_LABELS`), `Chose recorded voice`, `Formats allowed: Recorded video, Recorded voice`, `Due date changed to <date>` or `Due date removed`; an unknown type is its name in sentence case (`formatActivityName`) |
| `formatActivityTime(occurredAt, dateFormat, timeZone)` | `<date> at 3:05 PM` in the zone (server values are UTC); `''` for an unreadable value |
| `isActivityFailure(entry)` / `ACTIVITY_FAILURE_EVENT_TYPES` | Upload failed, or no microphone when prep ended: shown as a failure |
| `getActivityTechnicalDetails(entry)` | `ActivityTechnicalDetail[]`: one item `{ key, label, value }` per field of the entry's `details` that holds a non-blank string or number, in the order browser, device, microphone, error code (`ACTIVITY_TECHNICAL_DETAIL_LABELS`); `[]` when none. An entry that is not a failure and has no details does not expand |
| `sortActivityNewestFirst(entries)` | By `occurred_at`, then `activity_id`, newest first; the input is not changed |

The count next to *Activity* (`OneWayInterviewCard/components/ActivityLog`) shows by `selectRecordedInterviewActivityLoaded(state, assignmentId)` from `store/slices/recordedInterviews`: `true` once a read of the assignment's activity has succeeded, and a later read, pending or failed, does not reset it (`activityLoaded` of the assignment's data), so the count stays while the log refreshes and when the card opens again; `false` for an assignment not read yet.

### `interviewSubTabs.ts`
The Interview tab's sub-tabs (one-way, scheduled, guides), reordered by drag and saved in `recordedInterviewPreferences`:

| Export | Purpose |
|--------|---------|
| `InterviewSubTabKey`, `isInterviewSubTabKey(key)` | `one_way`, `scheduled`, `guides` (`RECORDED_INTERVIEW_SUB_TABS`) |
| `normalizeInterviewSubTabOrder(order)` | A saved order → each known key once, missing keys appended in the default order |
| `getNavigatedSubTabIndex(key, index, count)` | Keyboard navigation of the tab list: arrows wrap around, `Home` and `End`; `null` for any other key |

### `browserDownload.ts`, `downloadKey.ts`
Recording downloads, used by `useRecordedInterviewDownload` (`store/slices/recordedInterviews`):

| Export | Purpose |
|--------|---------|
| `startBrowserDownload(url, fileName)` | Starts the download of a signed URL through a temporary `<a download>` |
| `getRecordedInterviewDownloadKey(request)` | `assignment:submission:type:answer` (`all` for the zip): tells which download button is pending |

### `previewHandshake.ts`, `previewBody.ts`
Preview as candidate from the builder (interview mode): the builder opens the applicant page `/interview-preview?session=<uuid>` in a named tab and answers its `ready` message with the candidate body or an error. The messages are the applicant's `previewMessages.ts` protocol; keep both sides in step. The builder hook is `views/RecordedInterviewBuilder/hooks/useInterviewPreview.ts`.

| Export | Purpose |
|--------|---------|
| `PreviewMessage` | `tht-ri-preview:ready` (the tab to the builder), `tht-ri-preview:body` with `body` or `tht-ri-preview:error` with `message` (the builder to the tab); every message carries the `session` |
| `PREVIEW_WINDOW_NAME` | `tht-interview-preview`: one tab, reused by the next preview |
| `getApplicantOrigin(applicantUrl = APPLICANT_URL)` | The origin of an `http` or `https` URL, else `null` (the preview is then not available) |
| `getPreviewUrl(session, applicantUrl = APPLICANT_URL)` | `<applicant>/interview-preview?session=<session>`, trailing slashes dropped, the session encoded |
| `isPreviewReady(event, peer)` | A `ready` message for `peer.session` from `peer.tab` and `peer.origin` (`PreviewPeer`) |
| `toPreviewMessage(session, reply)` | `PreviewReply` (`{ body }` or `{ message }`) → the `body` or `error` message |
| `startPreviewHandshake(peer, timeoutMs = PREVIEW_HANDSHAKE_TIMEOUT_MS)` | Listens for the tab's `ready` and returns `{ reply, stop }`: the first `reply(result)` is posted once both the ready message and the result are there, in either order; later replies are ignored. It stops itself after posting or after `timeoutMs` (60 s); `stop()` before a new preview |
| `getHiddenPreviewQuestionIds(body)` | Ids of the body's questions with a numeric `prep_seconds`: the backend hides their content until `…/preview/questions/start` |
| `revealPreviewQuestions(body, entries)` | Copies `text`, `options`, `attachments` and `question_media` of each revealed question (`RevealedPreviewEntry` `[questionId, question]`, from `PreviewQuestionStart.question`) into the body; a field the reveal leaves out, or an entry without a question, keeps the question as it was |
| `hasMissingPreviewVideo(definition, body)` | The definition sent refers to a video (intro, outro or question `…_video_asset_id`) that the returned body has no URL for (still processing). Questions are matched by `question_id`, or `-(index + 1)` by `position` for an unsaved one, as the backend numbers them; a question the body does not carry is ignored. `useInterviewPreview` then warns with `PREVIEW_VIDEO_PROCESSING_MESSAGE` |

---

## Hooks (`helpers/hooks/`)

50+ custom hooks. Key ones:

| Hook | Location | Purpose |
|------|----------|---------|
| `useAppSelector` | `hooks/useAppStore.ts` | Typed `useSelector` — always use this |
| `useAppDispatch` | `hooks/useAppStore.ts` | Typed `useDispatch` — always use this |
| `usePermission` | `hooks/usePermission.ts` | Current user's permission level |
| `useQuery` | `hooks/useQuery.ts` | Parse URL query params (`URLSearchParams`) |
| `useCompanyList` | `hooks/useCompanyList.ts` | Company list from Redux |
| `useDebounce` | `hooks/useDebounce.ts` | Debounced value |
| `useEditor` | `hooks/useEditor.ts` | Quill editor ref + helper |
| `useFile` / `useFiles` | `hooks/useFile.ts` | File upload handling |
| `useWindowOnEvent` | `hooks/useWindowOnEvent.ts` | `window.addEventListener` with cleanup |
| `useSmsConsentBlock` | `hooks/useSmsConsentBlock.ts` | SMS consent block for one candidate (`null` = texting allowed) |
| `useUserAccessAvailable` | `hooks/useUserAccessAvailable.ts` | Whether a personal access feature (User API, User MCP) is available to the current user: the current company has the feature, the user has no `disable_*` denial (global or for this company), is assigned to the company as Admin, Editor or Viewer, and is not in group mode. Takes the three feature lists as module-level constants; wrapped by `useUserApiKeyAvailable` (`store/slices/userApiKey`) and `useAiToolsAvailable` (`store/slices/aiTools`) — add a wrapper, do not copy the rule |
| `useNotificationTypes` | `hooks/useNotificationTypes.ts` | Job post notification type catalogue from static data, filtered by the company's services (`{ types, loaded }`) |
| `useBeforeUnloadPrompt` | `hooks/useBeforeUnloadPrompt.ts` | Browser's native leave-page dialog on refresh or tab close while `when` is true; registers no listener otherwise |
| `useRerenderKey` | `hooks/useRerenderKey.ts` | `[key, refresh]` for a `key={…}` remount: `refresh()` changes the key after 100 ms (debounced). With a `target` list the key also changes on mount and on every change of the list, so `useRerenderKey([])` remounts the subtree once right after mount and re-runs its loaders; call `useRerenderKey()` when only `refresh` is needed |
| `useResendCooldown` | `hooks/useResendCooldown.ts` | *Send again* lock counted from an absolute deadline: `{ isCoolingDown, secondsLeft, start(seconds?), reset }`. Used by the login code screen, the guest verification and the Spavia report's failed-build retry (`ReportBuildFailed`) |
| `useInertBackground` | `hooks/useInertBackground.ts` | `(layerRef, active)`: while `active`, the layer joins a module-level stack; every child of `document.body` that does not hold the top layer gets `inert` (elements that were already inert are never touched; children added to `body` while a layer is open are caught by a `MutationObserver` that is disconnected with the last layer), and the focus moves to the layer. When a layer closes, the page stays inert while another layer is open; closing the top layer moves the focus to the layer below, and closing the last one returns it to the element focused before the first. The layer must be portalled to `document.body` and focusable (`tabIndex={-1}`). Used by `templates/BlockingOverlay` (sc-47681) |
| `useListedSelection` | `hooks/useListedSelection.ts` | `(listedIds)` → `[selectedId, setSelectedId]` for a single-choice picker over a filtered list: the selection is cleared as soon as its id leaves `listedIds` (a search or status filter hid the row) and stays cleared when the row comes back; the returned id is never one that is not listed, even in the render before the reset. Used by the Copy / Move Candidate modal (`templates/CandidateTransfer`) and *Copy from existing* / *Create by template* (`views/DuplicateJobPost`) so that **Submit** never uses a job post the user cannot see (sc-48649) — use it instead of a bare `useState` in any new picker with a search |
| `useRecordedInterviewRedesignEnabled` | `hooks/useRecordedInterviewRedesignEnabled.ts` | `{ enabled, loading }` of the one-way interview redesign switch (company feature `ONE_WAY_INTERVIEW_REDESIGN`). `enabled` only in a company context whose feature rows hold the row of the current company (`selectCompanySelectedId`, else the company id of the URL); a company group is always `false`. Loads the features once per company and returns `loading: true` until they are settled for it. The recruiter setup (builder, Processing, to-do, templates, Send due date) branches on it; when it is off, today's code path runs untouched. On the candidate card's Interview tab it does not choose the layout: `Interview.tsx` shows the redesigned one whenever `!isGuest && !isCompanyGroup`, switch on or off. There, with the switch off: the one-way cards drop Re-issue and Allow more formats, the two actions it gates (`useShownAssignment`); the interview items (`InterviewItem`: `Questions`, `InterviewTranscript`) render question text today's way (`replaceTokensToHtml`) instead of through `questionTextToDisplayHtml`; the transcript search of `InterviewTranscript` matches and marks questions in the stored `question_text` instead of in the text shown (`displayHtmlHasMatch`, `highlightDisplayHtml`), so question text holding `{{candidate_first_name}}` matches `first name` only with the switch on and `candidate_first` only with it off; the Send dialog opened from the tab (`SendEmailByType` with `interview_link_status`, from the card's `LiveActions` and from `InterviewItem`) has no due date field, no interview-link body rule and no due date save (`useSendDueDate`). While the switch loads, that dialog keeps Send disabled |
| `useOpenRecordedInterviewBuilder` | `hooks/useOpenRecordedInterviewBuilder.ts` | Returns `(entry) => void`, which pushes the interview builder (`getRecordedInterviewBuilderPath(jobPostId)` of `PATH_RECORDED_INTERVIEW_BUILDER`, `/one-way-interview-builder/:company_jobposting_id?`) with `location.state` = `{ recordedInterviewBuilder: entry }` (key `RECORDED_INTERVIEW_BUILDER_ENTRY_KEY`), entry = `{ jobPostId, definitionId, mode: 'interview' \| 'template', from: 'processing' \| 'todo' \| 'list' \| 'templates', returnPath, backLabel, context?, interviewTemplateId? }`. The builder reads the entry from under that key with `readRecordedInterviewBuilderEntry(location)` (`null` without a string `returnPath` or a known `mode`) and leaves with `returnFromRecordedInterviewBuilder(history, entry, result)`, which pushes `returnPath` with `location.state` = `{ recordedInterviewBuilderResult: payload }` (key `RECORDED_INTERVIEW_BUILDER_RESULT_KEY`), payload = `{ outcome: 'saved' \| 'cancelled', definitionId, isNew, from, context? }` (`from` and `context` default to the entry's; `result` may pass either and then overrides it); the calling screen reads the payload from under that key with `readRecordedInterviewBuilderResult(location)` (`null` without a known `outcome`). A route test builds the state with these wrappers, never the bare entry or payload. `context` carries the caller's own state through the round trip (`helpers/recordedInterviews/processingBuilder.ts`, `toDoCreatorState.ts`) |
| `useSortableMove` | `hooks/useSortableMove.ts` | `(ids, onMove)` → `{ sensors, onDragEnd }` for a `@dnd-kit` sortable list: pointer drag after 8 px and keyboard reordering, `onMove(from, to)` called with the indexes. `getSortableMove(ids, event)` is the pure part. Used by the builder's question list and answer options |
| `useRecheckWhenInterviewEnds` | `hooks/useRecheckWhenInterviewEnds.ts` | `(events)` → the clock reading of this render (`checkedAt`, ms). Re-renders 1 ms after the soonest upcoming booking ends, so a booking moves from Upcoming to Past on its own. Pass `checkedAt` as `now` to the `scheduledInterviews.ts` helpers |
| `usePauseMediaWhenHidden` | `hooks/usePauseMediaWhenHidden.ts` | `(rootRef)`: a `ResizeObserver` on the root; when the root stops being displayed (it or an ancestor gets `display: none`, e.g. a profile tab hidden by `BlockNoneContainer`), every `audio` and `video` inside is paused (`pauseMediaWithin`). Nothing resumes by itself; a real resize pauses nothing; does nothing without `ResizeObserver`. Used by the Interview tab (`InterviewSections`) |

Unsaved-changes guards live in `templates/UnsavedChanges`: `useUnsavedChangesScope()` + `UnsavedChangesProvider` create a nested scope that renders the shared `UnsavedChangesModal` (the `RouterPrompt` modal) for `scope.confirmDiscard(action)`; inputs call `useReportUnsavedChanges(isDirty)` (no-op outside a provider). Dirty means "value differs from the initial value", never "touched".

For Redux-specific hooks, also check `store/slices/<domain>/hooks/` — slice-local hooks live there.

---

## Other subdirectories

| Path | Contents |
|------|----------|
| `helpers/api/` | Low-level API utilities |
| `helpers/sockets/` | WebSocket connection management |
| `helpers/trackingTools/` | Analytics integrations |
| `helpers/eventManager/` | Internal event bus |
