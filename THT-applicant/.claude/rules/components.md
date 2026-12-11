# Component rules

## Folder structure

New components must follow this structure:

```
ComponentName/
  index.ts                  ← re-export only
  ComponentName.tsx
  ComponentName.types.ts
  ComponentName.module.scss
  components/               ← subcomponents (if needed)
  hooks/                    ← hooks specific to this component (if needed)
```

`index.ts` is a barrel — only re-exports, no logic:
```typescript
export { default } from './ComponentName';
```

Existing components that don't follow this structure are old code — do not retrofit them.

## Code order inside a component

```
1. Redux          — useAppDispatch, useSelector + selectors
2. Refs & data hooks — useRef, hooks that read/transform data
3. useState
4. Plain variables — no memoization
5. useMemo
6. Callbacks & handlers
7. useEffect
8. Event/effect hooks — hooks whose main logic is side effects or event subscriptions
9. Early returns
10. return JSX
```

**The rule for hooks position:** if a hook's primary purpose is reading or transforming data, it goes near the top (after Redux). If its primary purpose is handling events or triggering effects — it goes after `useEffect`.

Example:
```typescript
const MyComponent: FC<Props> = ({ id }) => {
  // 1. Redux
  const dispatch = useAppDispatch();
  const items = useSelector((state: RootState) => state.myDomain.items);

  // 2. Refs & data hooks
  const listRef = useRef<HTMLDivElement>(null);

  // 3. State
  const [isOpen, setIsOpen] = useState(false);

  // 4. Plain variables
  const title = items[0]?.name ?? 'Untitled';

  // 5. Memo
  const filteredItems = useMemo(() => items.filter((i) => i.active), [items]);

  // 6. Handlers
  const handleClose = useCallback(() => setIsOpen(false), []);

  // 7. Effects
  useEffect(() => {
    dispatch({ type: 'LOAD_ITEMS', payload: id });
  }, [id, dispatch]);

  // 8. Early returns
  if (!items.length) return null;

  // 9. Render
  return <div ref={listRef}>...</div>;
};
```

## Props typing

Always use `type`, never `interface`. Props live in `ComponentName.types.ts`:

```typescript
// ComponentName.types.ts
type Props = {
  id: number;
  onClose: () => void;
  variant?: 'primary' | 'secondary';
};

export type { Props };
```

When wrapping a native HTML element, extend via intersection:
```typescript
type Props = React.HTMLAttributes<HTMLDivElement> & {
  variant?: 'primary' | 'secondary';
};
```

## Subcomponents

Split into a subcomponent when a section of JSX:
- Has its own local state
- Is logically self-contained (a distinct UI section, not just visual grouping)
- Is reused in more than one place

Do **not** split just because JSX is long. A large form where all parts are tightly coupled can and should stay as one component.

Subcomponents go into `components/` and follow the same folder structure.
They are imported by the parent — never the other way around.

## Styles

- CSS Modules (`.module.scss`) for all new components
- Every `.module.scss` file must start with `@import 'styles/custom/variables'`
- Colors and design tokens must come from `styles/custom/variables.scss`, not hardcoded
- Use `classnames` for conditional classes
- Inline styles only for dynamic CSS values (e.g. `style={{ width: value }}`)
- Do not override Ant Design styles with inline styles — use Less variables

## Candidate flow UI kit

Candidate-facing flows (the assessment today; the one-way interview, application form and to-do list in their redesigns) are built from the shared templates below. Use them instead of writing local headings, buttons, status screens or panels; add a variant to a template when a flow needs one.

| Template | Use for |
|---|---|
| `CandidateFlowLayout` | Page shell: top bar (back button, progress, `status` and `actions` slots, text size), scrolling content card (`variant="flat"` for chat), fixed footer slot, Powered by. `scrollKey` resets the scroll on page changes |
| `CandidateFlowFooter` | Sticky footer actions (`note`, `secondary`, `primary`), rendered through a portal into the layout |
| `FlowButton` | Buttons: `primary`, `secondary`, `danger`, `bar`, `link`; `record` and `stop` (a 56 px red round mark, a white square inside for `stop`, with the label beside it: start and stop of a recording); `size="medium"` (44 px) inside cards |
| `FlowHeading` | Eyebrow, title, lead (`size` `page`, `dialog`, `section`) |
| `FlowStatus` / `FlowLoading` / `FlowDialog` | Status screens (icon or badge in a circle, title, text, actions), loading states, modal dialogs |
| `ChoiceCard` / `ChoiceCardGroup` / `ChoiceMark` | Radio and checkbox options as cards (`row` or image `tile`, icon, description) |
| `StepItem` / `StepList` | Checklists and step rows with a status marker |
| `Callout` | Panels: `neutral`, `brand`, `warning`, `danger`, with title, actions, close |
| `FactList` / `NumberedList` | Icon facts or rules; numbered steps |
| `TroubleshootGuide` | "Fix it step by step" help: steps, actions, optional collapse and problem chips |
| `MediaStage` | Camera, video or image frame with a live/recording chip and an overlay |
| `ImageLightbox` | An image at full size in a dialog (`image: { url, label, cacheBust? }`, open while `image` is not `null`; `onClose`). Pass `cacheBust: false` for a signed URL: by default `MediaFile` adds `?t=` (`nocacheUrl`), which breaks the signature |
| `AudioPlayer` | Voice playback in the candidate flows instead of the browser's controls: a hidden `<audio>`, a round dark-teal **Play** / **Pause** button, a native range slider "Seek" (arrows ±5 s, Home/End, Space plays or pauses, `--progress` fills the track) and the time `0:01 / 0:05`; the root is a `role="group"` named by `label`. `durationMs` is shown until the browser knows the length; a WebM blob with an `Infinity` duration is sought to its end once to read it (hook `useAudioPlayback`). `autoPlay` starts once the length is known, and a blocked start leaves **Play**. Used for a voice take (`RecordingArea`) and a voice answer on review (`ReviewPlayer`) |
| `MicSelect` | Microphone picker: a native `<select>` (`aria-label="Microphone"`, 52 px, 17 px text so iOS does not zoom) over `mics`; a disabled `Choose a microphone` placeholder when `selectedMicId` is not in the list, `No microphone found` and disabled without mics |
| `MicLevelMeter` | Live microphone level (`level` 0–1, `role="meter"`) with `We can hear you` once `heard`, else `Say something to test your microphone`; optional `micName` above it; `size="compact"` |
| `MicFixPanel` | Danger `Callout` when the microphone fails (`reason` `disconnected`, `no_sound`, `not_heard`): the title and text in a `role="alert"` region, `MicSelect`, a compact `MicLevelMeter` without the name, the checks to try, and a retry button when `onRetry` is given (`Try again` / `Record again`) |
| `CameraFixPanel` | Danger `Callout` when the camera stops working: `Your camera stopped working` and `Check the steps below, then try again.` in a `role="alert"` region, the numbered `steps` (`getCameraSteps` in `helpers/recordedInterview/troubleshooting.ts`), and `Try again` when `onRetry` is given. When the microphone is lost as well, show `MicFixPanel` instead |
| `RecruiterMessage` | The recruiter's message in a `Callout`, `signature` as its footer |
| `RecruiterVideo` | The recruiter's video in a `MediaStage`: native controls, `playsInline`, `preload="metadata"`, `label` as the accessible name; `onError` for a broken or expired link (the question video reads a fresh URL once, then shows a message) |
| `DemographicSurveyFields` | The demographic survey questions (controlled `value`/`onChange`, `texts` from the caller) |

Styles for these flows use the `$candidate_*` tokens from `styles/custom/variables.scss` and the mixins from `styles/custom/_candidate-flow.scss` (`flow-sm`, `flow-focus`, `flow-card-padding`, `flow-eyebrow`, `flow-title`, `flow-lead`, `flow-text`, `flow-note`), imported right after the variables:

```scss
@import 'styles/custom/variables';
@import 'styles/custom/candidate-flow';
```

Three more mixins serve the screens of a flow (the recorded interview uses them throughout):

- `flow-screen` — the container of a screen: card padding and a column with a 24 px gap (20 px on phones). Use it for a new screen instead of writing the padding, column and gap again
- `flow-question-text` — question text as the recruiter typed it: line breaks kept (`pre-line`), long words wrapped anywhere
- `flow-stage-height` — the height cap of a camera or video stage: 44 % of the viewport height, 30 % on phones

## Recorded interview screens

The candidate's recorded answers of the one-way interview redesign (`flow: 'recorded_v1'`; a `legacy` link keeps `components/pages/Interview` and `components/views/Interview`, which are not changed). Helpers, hooks and the API are in `helpers.md` ("Recorded interview"); routing in `routing.md`.

```
components/pages/
  RecordedInterview/        ← live page: provides liveInterviewApi, loads the root, InterviewLayout (back link to the to-do list, progress, HeaderActions)
  InterviewPreview/         ← /interview-preview: handshake with the myAccount builder, createPreviewApi, "Preview: nothing is saved" chip
  InterviewLinkCheck/       ← reads the root in the browser when the SSR settings read failed, then RecordedInterview, the unavailable screen (UnavailableStatus) for a legacy link that is not available, or today's invalid-link page
components/views/RecordedInterview/
  RecordedInterviewFlow.tsx ← one screen at a time, by the slice's InterviewScreen
  constants.ts              ← LOADING_TITLE, SAVE_AND_FINISH_LATER, SAVED_SCREEN
  components/
    slots.types.ts          ← props of the screen groups
    InterviewProviders/     ← take store (memory store in the preview), upload queue, camera and microphone
    InterviewLayout/        ← CandidateFlowLayout inside the providers: HeaderActions in the top bar, the back link hidden while useKeepTabOpen()
    HeaderActions/          ← upload status and Save and finish later in the top bar
    EntryScreens/           ← welcome, privacy
    SetupScreens/           ← format choice, device check
    PrepIntro/              ← intro of a question with prep time
    QuestionScreen/         ← recorded question (RecordingArea, useFinalSubmit)
    MultipleChoiceQuestion/
    QuestionMedia/          ← question video and attachments (AttachmentList, ImageLightbox)
    ReviewScreen/           ← review before submit (ReviewRow, ReviewPlayer, useReviewRows)
    StatusScreens/          ← unavailable, past due, saved, upload failed, confirmation (statusTexts.ts); components/UnavailableStatus is the unavailable screen by reason, also used by InterviewLinkCheck
  hooks/
    useFlowProgress.ts      ← progress segments and scroll key for CandidateFlowLayout
    useUploadFailureGate.ts ← opens the upload failed screen from welcome, prep intro, question or review when an upload failed and the slice is not busy
```

- The screen is `state.recordedInterview.screen`; move with the slice (`goTo`, `goToNextAfter` and the command thunks of `store/slices/recordedInterview`), never with the router.
- A screen takes the API from `useInterviewApi()`, the take store from `useTakeStore()`, the queue from `useUploadQueue()` and the camera and microphone from `useInterviewMedia()`. It never creates them, so the preview page runs the same screens on its in-memory API and store.
- Screens are built from the kit above and their containers use `flow-screen`.

## Redux

Always use typed dispatch — never raw `useDispatch`:
```typescript
import useAppDispatch from '@src/hooks/useAppDispatch';
import { useSelector } from 'react-redux';
import type { RootState } from '@src/store/configureStore';
```

If the component has no Redux connection, skip section 1.

## Ant Design v3

```typescript
import { Button, Form, Table, Modal } from 'antd';
import { Icon } from 'antd';
```

Icons use the `Icon` component with a `type` string prop:
```typescript
<Icon type="close" />
<Icon type="check-circle" theme="filled" />
```

Do **not** use `@ant-design/icons` — that package belongs to Ant Design v4+.

Forms use the `Form.create()` HOC pattern:
```typescript
const MyForm = Form.create<Props>()(({ form }: Props) => {
  const { getFieldDecorator } = form;
  return (
    <Form>
      <Form.Item>
        {getFieldDecorator('email', { rules: emailRules() })(
          <Input />
        )}
      </Form.Item>
    </Form>
  );
});
```

### Date pickers and calendars — `templates/DatePicker`

Never import `DatePicker`, `Calendar` (or `RangePicker` through `DatePicker`) from `antd`, nor the `antd/lib/calendar/Header` `RenderHeader` type — ESLint `no-restricted-imports` blocks them.
The app works with `Dayjs` only; the template converts to the moment objects antd 3 needs and back.

```typescript
import DatePicker, {
  Calendar,
  RangePicker,
  type CalendarHeaderProps,
  type RangeValue,
} from '@components/templates/DatePicker';

{getFieldDecorator(code, { initialValue: value ? dayjs(value) : null })(
  <DatePicker format={FORMATE_DATE} dropdownClassName="mobile-data-piker" />
)}
<Calendar
  fullscreen={false}
  disabledDate={(day) => day.isBefore(dayjs(), 'day')}
  headerRender={(header: CalendarHeaderProps) => <MyHeader {...header} />}
  onPanelChange={(month) => loadMonth(month)}
  onSelect={(day) => setCurrentDate(day.format(DB_FORMAT_DATE))}
/>
```

- `DatePicker`: `value` / `defaultValue` are `Dayjs | null`; `onChange(date: Dayjs | null, dateString)`; `disabledDate(current: Dayjs)`.
- `RangePicker`: values are `RangeValue` (`[Dayjs | null, Dayjs | null] | null`).
- `Calendar`: `value`, `onSelect`, `onChange`, `onPanelChange(date, mode)`, `disabledDate` and `headerRender({ value, onChange })` all use `Dayjs`.
- Works with `getFieldDecorator` (the template forwards the ref), so form values are `Dayjs`; they serialise through `toJSON` to the same UTC ISO string moment produced.
- Moment-typed antd props the template does not convert (`dateRender`, `disabledTime`, `onOk`, `ranges`, `dateCellRender`, `validRange`, …) are left out of its props type. Add the conversion in the template when one is needed.
- Defaults (format, popup container, locale) are changed in the template, not at call sites.
- When antd is upgraded (sc-40233 / sc-40249), only the template internals change and `src/helpers/momentAdapter.ts` is deleted.

### Use built-in Ant Design features first

Before writing custom logic — check if Ant Design already covers it:

| Task | Correct | Incorrect |
|------|---------|-----------|
| Dynamic form fields | `Form` + manual array in state | Custom state + `.map()` |
| Validation | `getFieldDecorator` `rules` | Manual checks in `onChange` |

## Exports

Default export from `ComponentName.tsx`, re-exported through `index.ts`.
Named exports (types, hooks) are imported directly from their files when needed.
