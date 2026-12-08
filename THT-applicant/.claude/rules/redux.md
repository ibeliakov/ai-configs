# Redux

## All code is legacy pattern

This project uses the **legacy Redux pattern only**. There is no `@reduxjs/toolkit`.

Do not use `createSlice`, `createAsyncThunk`, or any RTK APIs.

## Folder layout

```
src/
  actions/        action creators with redux-thunk
  reducers/       switch-case reducers
  store/
    configureStore.ts   store bootstrap + next-redux-wrapper HYDRATE handling
    slices/             domain reducers (legacy switch-case, NOT RTK)
  selectors/      reselect selectors
```

## Slices (`src/store/slices/`)

Slices today: `applicationQuestions`, `assessmentSitting`, `authToken`, `offerLetter`, `recordedInterview`. A slice folder (pattern: `assessmentSitting`) holds `constants.ts` (action types; `createAction(name)` from `@src/actions/actionConstants` gives `{ request, success, failure }`), `actions.ts` (plain actions and thunks), `reducer.ts` (switch-case), usually `types.ts`, and `index.ts`, which default-exports the reducer and re-exports the actions and types. The reducer is registered in `src/reducers/index.ts`.

### `recordedInterview`
The candidate's recorded answers of the one-way interview redesign (`flow: 'recorded_v1'`, epic 45130). Screens: `components/views/RecordedInterview` (`components.md`); API, helpers and hooks: `helpers.md` ("Recorded interview"). Besides the usual files it has `selectors.ts` and `flow.ts` (pure screen rules), both re-exported by `index.ts` (`constants.ts` is not), and `testFixtures.ts` for tests.

- State (`RecordedInterviewState`): `mode` (`live` or `preview`), `uuid`, `root` and `rootStatus`, `answers` by question id, `privacyAccepted`, `cameFromToDo`, `screen` (`InterviewScreen`, the one screen shown), `deviceChecked`, `busy` (set by the question screen in prep, recording or while a take is decided or accepted; Save and finish later is hidden and the upload failure gate waits), `error`, `session`, `replacedSubmissionIds`. Only serialisable data: recordings, the take store and the upload queue stay outside Redux.
- `initRecordedInterview({ uuid, privacyAccepted, cameFromToDo, mode })` starts a new `session`; thunks compare the `CommandScope` (`session`, `submissionId`, `selectCommandScope`) and drop a result that belongs to an older one.
- Thunks take the API as their first argument (`loadRoot(api)`, `pollRoot(api)`, `loadAnswers(api)`, `startInterview(api)`, `acceptPrivacy(api)`, `chooseFormat(api, format)`, `startQuestion(api, questionId)`, `submitInterview(api, { confirmed })`), so the same thunks run on `liveInterviewApi` and on the preview's in-memory API. A component passes `useInterviewApi()`. `readOutroVideoUrl(api)` reads the root without storing it and resolves its `presentation.outro_video_url` (`null` when the read fails or is no longer current): the confirmation's outro video asks it once for a fresh link when the first one fails, because `pollRoot` does nothing on a final screen.
- `applyCommandError(api, error, scope?)` handles a failed command by its code and returns the parsed error; with a `scope` that is no longer current it does nothing else. `SUBMISSION_REPLACED` re-reads the root as a replaced submission (answers cleared; the previous submission id goes to `replacedSubmissionIds` only when it differs from the re-read one); `SUBMISSION_IMMUTABLE` and the version conflicts (`VERSION_CONFLICT`, `SUBMISSION_VERSION_CONFLICT`) re-read the root, whose final entry screen (confirmation, past due, unavailable) wins over the current one, and on the `format` screen a root that no longer needs a format choice (`needsFormat`) moves on through `getStartScreen` (`getRefreshedScreen`); `PREP_TIME_EXPIRED` and `QUESTION_OUT_OF_ORDER` re-read it and go to the resume screen unless the screen is already final (`isTerminalScreen`); `FLOW_MISMATCH` reloads the page; `DEADLINE_PASSED` goes to past due; `ASSIGNMENT_UNASSIGNED`, `ASSIGNMENT_NOT_SENT` (reason `awaiting_send`), `CANDIDATE_INACTIVE`, `ENTITLEMENT_DISABLED` and `INTERVIEW_NOT_FOUND` go to unavailable; any other code sets the inline `error` (network or generic message). Every branch is listed in `helpers.md` ("Recorded interview", Rules). The slice's thunks call it on failure, and so do the code paths that run a command outside a thunk (`useQuestionFlow`, `useChoiceAnswer`, `InterviewProviders`); candidate commands never call `handleError`.
- Navigation: `goTo(screen)`, `goToNextAfter(questionId)`, `markDeviceChecked()`; the pure rules (start, resume, next screen, `getResumeQuestionNumber`) are in `flow.ts`.
- Selectors: `selectRoot`, `selectScreen`, `selectMode`, `selectBusy`, `selectError`, `selectAnswers`, `selectQuestion(questionId)`, `selectIsFinalQuestion(questionId)`, `selectCandidateIds`, `selectCommandScope`, `selectProgress`, `selectReplacedSubmissionIds`, `selectIsStaleSubmission`.
- Tests build state with `makeRoot`, `makeQuestion` and `makeAnswer` from `testFixtures.ts`.

## Writing new Redux code

Follow the switch-case pattern from the nearest existing slice. Example:

```typescript
// src/store/slices/myDomain/index.ts

const initialState = {
  items: [] as MyItem[],
  loadStatus: 'not loaded' as LoadStatus,
};

type State = typeof initialState;

export const myDomainReducer = (
  state: State = initialState,
  action: AnyAction
): State => {
  switch (action.type) {
    case MY_DOMAIN_LOAD:
      return { ...state, loadStatus: 'loading' };
    case MY_DOMAIN_LOAD_SUCCESS:
      return { ...state, items: action.payload, loadStatus: 'loaded' };
    case MY_DOMAIN_LOAD_ERROR:
      return { ...state, loadStatus: 'error' };
    default:
      return state;
  }
};
```

Action constants go in the same file or `src/constants/`.

## Action creators

Use redux-thunk style:

```typescript
// src/actions/myDomainActions.ts
import ClientApi from '@src/helpers/ClientApi';
import { handleError } from '@src/helpers/forActions';

export const loadMyDomain = (id: number) => async (dispatch: Dispatch) => {
  dispatch({ type: MY_DOMAIN_LOAD });
  try {
    const response = await ClientApi.get(`/api/my-domain/${id}`);
    dispatch({ type: MY_DOMAIN_LOAD_SUCCESS, payload: response.data.data });
  } catch (error) {
    dispatch({ type: MY_DOMAIN_LOAD_ERROR });
    handleError(error);
  }
};
```

## Accessing state in components

```typescript
import useAppDispatch from '@src/hooks/useAppDispatch';
import { useSelector } from 'react-redux';
import type { RootState } from '@src/store/configureStore';

const dispatch = useAppDispatch();
const items = useSelector((state: RootState) => state.myDomain.items);
```

- Always use `useAppDispatch` — never raw `useDispatch`
- Use `useSelector` from `react-redux`, typed with `RootState`

## next-redux-wrapper

The store is wrapped with `next-redux-wrapper` for SSR support. The `HYDRATE` action synchronizes server-side state to the client.

- HYDRATE handling is in `src/store/configureStore.ts` — **do not break this logic**
- In `getServerSideProps`, always use `wrapper.getServerSideProps` — never create a store manually

## Do not modify

| Path | Note |
|------|------|
| `src/store/configureStore.ts` | Store bootstrap + HYDRATE — do not restructure |
| `src/actions/` | Modify only when the task specifically targets these files |
| `src/reducers/` | Modify only when the task specifically targets these files |
