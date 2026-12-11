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
1. Redux          — useAppDispatch, useAppSelector + selectors
2. Refs & data hooks — useRef, hooks that read/transform data (useEditor, useFiles, useCompanyList...)
3. useState
4. Plain variables — no memoization
5. useMemo
6. Callbacks & handlers
7. useEffect
8. Event/effect hooks — hooks whose main logic is side effects or event subscriptions (useWindowOnEvent...)
9. Early returns
10. return JSX
```

**The rule for hooks position:** if a hook's primary purpose is reading or transforming data, it goes near the top (after Redux). If its primary purpose is handling events or triggering effects — it goes after `useEffect`, because it depends on handlers and state defined above.

Example:
```typescript
const MyComponent: FC<Props> = ({ id }) => {
  // 1. Redux
  const dispatch = useAppDispatch();
  const items = useAppSelector(selectItems);

  // 2. Refs & data hooks
  const listRef = useRef<HTMLDivElement>(null);
  const { editor, getEditor } = useEditor();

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
    dispatch(loadItems(id));
    return () => dispatch(clearItems());
  }, [id, dispatch]);

  // 8. Event/effect hooks
  useWindowOnEvent('resize', handleResize, [], true);

  // 9. Early returns
  if (!items.length) return null;

  // 10. Render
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

Do **not** split just because JSX is long. A large form where all parts are tightly coupled (shared form instance, cross-field validation) can and should stay as one component. Split when sections are independently meaningful.

Subcomponents go into `components/` and follow the same folder structure.
They are imported by the parent — never the other way around.

## Styles

- CSS Modules (`.module.scss`) for all new components
- Every `.module.scss` file must start with `@import 'assets/styles/custom/variables'`
- Colors and other design tokens must be taken from `assets/styles/custom/variables`, not hardcoded. A color that has no variable yet gets a new one in `variables.scss`, never a hex, `rgba(...)` or named color in a module or in TSX
- Colors that have to stay in JS (AntD color props such as `Progress strokeColor` / `Tag color` / `twoToneColor`, chart and canvas colors, HTML strings built for the back end) come from `assets/styles/custom/tokens.module.scss`: `import tokens from 'assets/styles/custom/tokens.module.scss'`. Add a key to its `:export` block instead of writing a literal
- Use `classnames` for conditional classes
- For `display: flex` layouts, use the `ElementsBox` component instead of HTML elements with inline or class-based flex styles
- Inline styles only for dynamic CSS values (e.g. `style={{ width: value }}`)
- Do not override Ant Design styles with inline styles — use Less variables
- Use `ElementsBox` component instead of HTML elements with `display: flex` (inline or class styles)
- Every `.module.scss` file must start with `@import 'assets/styles/custom/variables';`

## Redux

Always use typed hooks — never raw `useSelector`/`useDispatch`:
```typescript
import { useAppSelector, useAppDispatch } from 'helpers/hooks/useAppStore';
```

If the component has no Redux connection, skip section 1.

## Ant Design

```typescript
import { Button, Form, Modal } from 'antd';
import { CloseOutlined } from '@ant-design/icons';
```

### Date pickers and calendars — `templates/DatePicker`, `templates/Calendar`

Never import `DatePicker`, `TimePicker` or `Calendar` from `antd` (ESLint `no-restricted-imports` blocks it). The templates are antd 4 pickers generated for `Dayjs` (`generatePicker` / `generateCalendar` with the rc-picker dayjs config, imported from `antd/es` so they share antd's ConfigProvider):

```typescript
import DatePicker, { RangePicker, type RangeValue } from 'templates/DatePicker';
import Calendar, { CalendarMonthHeader } from 'templates/Calendar';

<Form.Item name="deadline">
  <DatePicker format={dateFormat} disabledDate={disabledPastDate} />
</Form.Item>
<RangePicker value={range} onChange={setRange} />
<Calendar
  fullscreen={false}
  headerRender={({ value, onChange }) => (
    <CalendarMonthHeader value={value} onChange={onChange} titleFormat="MMM YYYY" />
  )}
/>
```

- Values in and out are `Dayjs`; `RangeValue` is a mutable `[Dayjs | null, Dayjs | null] | null` (no readonly-tuple `@ts-ignore`).
- `CalendarMonthHeader` is the shared "‹ Month Year ›" header (`titleFormat`, `disablePrev`, `disableNext`).
- Defaults (format, popup container, locale) are changed in the templates, not at call sites; the antd 5 upgrade (sc-40194) only changes the template internals.
- A value converted to a zone (`toTimeZone`) keeps its wall-clock time in the picker; read the picked day with `.format('YYYY-MM-DD')`. To decide "past / today" in `disabledDate`, compare `format('YYYY-MM-DD')` strings — dayjs `startOf`/`endOf('day')` can be off by an hour on midnight-DST days.

### Use built-in Ant Design features first

Before writing custom logic — check if Ant Design already covers it:

| Task | Correct | Incorrect |
|------|---------|-----------|
| Dynamic form fields | `Form.List` | `useState` + `.map()` |
| Validation | `Form` `rules` | Manual checks in `onChange` |

## Shared templates

### Collapsible settings row — `templates/CollapsibleSettingsRow`

A settings section with a title, a one-line summary and a body that folds: the interview settings of the recorded interview builder (how candidates answer, intro and outro, deadline, review before submitting) are a stack of these rows.

```typescript
import CollapsibleSettingsRow from 'templates/CollapsibleSettingsRow';

const summary = summarizeDeadline(draft);

<CollapsibleSettingsRow
  invalid={summary.invalid || !!error}
  summary={summary.text}
  summaryId={summaryId}
  title="Deadline"
>
  <Form.Item help={error} validateStatus={error ? 'error' : undefined}>
    …
  </Form.Item>
</CollapsibleSettingsRow>

<CollapsibleSettingsRow
  extra={<Switch aria-label="Review before submitting" checked={value} onChange={onChange} />}
  summary={help}
  title="Review before submitting"
/>
```

- Props: `title`, `summary` (strings), `summaryId?` (the `id` of the summary element, for an `aria-describedby` that points at an error summary), `invalid?`, `defaultOpen?` (`true`), `extra?`, `className?` (on the outer element), `children?`.
- The header is one `button` with `aria-expanded` and `aria-controls`: title, summary, the text `Edit` (folded) or `Close` (open) and a chevron. A folded body gets the `hidden` attribute, so its fields stay mounted and keep their values.
- `invalid` paints the summary red. The header opens or closes the row at any time, whether `invalid` is set or not. A change of `invalid` from `false` to `true` opens a folded row automatically; a new error message while `invalid` stays `true` does not.
- Without content (no children, or only `null`, `false` or `''`) the row is plain: no button and no body, the title with the summary under it on the left and `extra` (a `Switch`) on the right. `extra` is shown only in a plain row.
- The summary is one line cut with an ellipsis, the full text in its `title` attribute (a plain row's summary wraps). Summary helpers of the builder rows (`helpers/recordedInterviews/interviewSettings.ts`): `summarizeStyleAndFormats(draft)` and `summarizeDeadline(draft)` return `{ text, invalid }`, `summarizeIntroOutro(draft)` a string.
- Every row has a top border, the first one included.

### Integrity First result — `templates/IntegrityFirstResult`

The body of an Integrity First report: the overall result and the four scales (high risk in red), then Business Impact, or Disclosures when the overall result is high. Props: `summary` (`IntegrityFirstSummary` from `interfaces/integrityFirstReport`, or `null`: no scales, only the empty Business Impact box, as the modal always showed). Used by the candidate's Detailed Summary modal (`templates/IntegrityScore/DetailedSummary`) and the `/integrity-first-report/:id` page (`views/IntegrityFirstReport`, sc-49984); render a report through it, not a copy.

### Status chip — `templates/StatusPill`

A coloured status badge used across the app (reporting, scheduling links, users, template tiles, the one-way interview card).

- Props: `status` (the raw status; its colour comes from `getStatusVariant(status)`), `label?` (the text, else the status with a capital first letter), `variant?` (`success`, `warning`, `danger`, `info`, `accent`, `neutral`: forces the colour), `dot?`.
- `dot` puts a 6px dot in the text colour before the label: the status chip of the one-way interview card on the candidate's Interview tab.

### One-way interview icon — `OneWayInterviewIcon` (`templates/CustomIcons`)

The one-way interview pictogram (`import { OneWayInterviewIcon } from 'templates/CustomIcons'`): an antd `Icon` with an SVG drawn in `currentColor` at `1em`, so colour and size come from the parent's `color` and `font-size`. Props: `Partial<CustomIconProps>` (`className`, `style`, `onClick` …). Used by *One-way interviews* in the Templates menu, the template tiles and the rows of the one-way interview picker; use it wherever a one-way interview is marked.

### Kingsley chat — `views/KingsleyChat`

The Kingsley chat (messages and input) placed inside a page: `functionType`, `placement_id`, `buildRequestExtras` (fields added to every message, e.g. `current_stage`), `onInitChat`, `disabled`, `disabledTooltip`.

- `hideHeader` drops the Kingsley header and adds 16px at the top: for a host that shows its own header (the builder's Kingsley side panel).
- `emptyText` (any node) is shown with the Kingsley logo while the chat has no messages; without it an empty chat shows nothing.
- `disabled` locks the input (tooltip `disabledTooltip`), hides the Kingsley tools and blocks every send, the send icon included: the builder passes its lock.

### One-way interview picker — `views/RecordedInterviewPicker`

The pop-up that picks one of the job's one-way interviews (Processing status setup, the to-do list link creator), 900px wide: `open`, `companyJobpostingId`, `title`, `submitText`, `currentDefinitionId`, `currentLabel`, `initialSelectedId`, `submitting`, `onSubmit(definitionId)`, `onCreateNew(selectedId)`, `onCancel`.

- `eyebrow` is a small line above the title (`One-way interview`), `lead` a line of explanation under it.
- With `onBack`, the left footer button reads **Back** and calls it instead of `onCancel` (the to-do creator returns to its first step); the close icon still calls `onCancel`.

### Automation card — `templates/AutomationView`

The card of a configured status automation in Processing. Required: `automationId` and `companyJobpostingId` (numbers, needed even with `showDelete={false}`; the delete uses them to remove the automation of that job) and `name`. Icon and `name` in the header, **Edit** (`editText`, shown with `onEdit`) and a delete icon with a confirmation (`showDelete`, `deleteWarning` under the question), the details as `children`.

- `extraActions` (a node) goes between **Edit** and the delete icon: *Change interview* on the one-way interview card.
- `deleteLabel` is the `aria-label` and `title` of the delete icon button (*Remove automation* on the one-way interview card).
- `className` goes on the antd `Card` next to its own class.

## Exports

Default export from `ComponentName.tsx`, re-exported through `index.ts`.
Named exports (types, hooks) are imported directly from their files when needed.
