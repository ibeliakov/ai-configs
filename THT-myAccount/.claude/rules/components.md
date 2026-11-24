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

A settings section with a title, a one-line summary and a body that folds: the interview settings of the recorded interview builder (style and formats, intro and outro, deadline, review) are a stack of these rows.

```typescript
import CollapsibleSettingsRow from 'templates/CollapsibleSettingsRow';

<CollapsibleSettingsRow
  invalid={!!error}
  summary={formatDeadlineDays(draft.deadline_days)}
  title="Deadline"
>
  <Form.Item help={error} validateStatus={error ? 'error' : undefined}>
    …
  </Form.Item>
</CollapsibleSettingsRow>
```

- Props: `title`, `summary` (strings), `invalid?`, `className?` (on the outer element), `children`.
- Starts open. The header is one `button` with `aria-expanded` and `aria-controls`; a folded body gets the `hidden` attribute, so its fields stay mounted and keep their values.
- `invalid` paints the title and summary red and opens a folded row when it changes from `false` to `true`. The header still folds an invalid row, and it stays folded while `invalid` stays `true`: a new error message alone does not reopen it, only `invalid` going back to `false` and then to `true` again.
- The summary is one line cut with an ellipsis, the full text in its `title` attribute. Summary helpers of the builder rows: `summarizeStyleAndFormats`, `summarizeIntroOutro`, `formatDeadlineDays` (`helpers/recordedInterviews/`).
- Rows divide themselves with a bottom border, none after the last one.

## Exports

Default export from `ComponentName.tsx`, re-exported through `index.ts`.
Named exports (types, hooks) are imported directly from their files when needed.
