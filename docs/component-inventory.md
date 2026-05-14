# Component Inventory — Todo App

> **BMAD persona:** Architect
> **Status:** Approved
> **Owner:** ashliegh.wick@nearform.com
> **Source of truth for:** screens, components, user flows, state model, interaction states, design decisions

## 1. Screens & views

This is a single-screen application. The screen has two **views** (list, calendar) and four UI **state variants** (populated, empty, loading, error). The two axes compose: e.g., "calendar view, empty variant" is the message "No tasks on this day".

| View      | Variant   | Trigger                                                                   |
|-----------|-----------|---------------------------------------------------------------------------|
| List      | Populated | View toggle = list; one or more todos exist                               |
| List      | Empty     | View toggle = list; zero todos exist                                      |
| List      | Loading   | Initial mount, ~700ms simulated fetch                                     |
| List      | Error     | Simulated failure (triggered by demo pill)                                |
| Calendar  | Populated | View toggle = calendar; selected day has one or more todos                |
| Calendar  | Empty     | View toggle = calendar; selected day has zero todos                       |
| Calendar  | Loading / Error | Same triggers as list view; scrubber is hidden in these states †   |

† In the loading and error variants only the `ListSection` swaps — the app chrome (Header, TodoInput, Footer) and the view toggle remain rendered. The `ScrubberSection` is hidden (not "replaced") so the surrounding layout doesn't shift when the prototype recovers.

The two views share the same chrome (Header + Input + Footer) and the same state variants. The `ScrubberSection` appears only in calendar view and only when not loading/errored. The `ListSection` is the single switching point for the four state variants.

## 2. Component hierarchy

```
App
├─ Header
│   ├─ Title ("Hi Ashliegh 👋")
│   ├─ CounterMeta (view-aware copy)
│   └─ HeaderActions
│       ├─ ViewToggle          ← list / calendar
│       └─ ThemeToggle          ← light / dark
├─ TodoInput
│   ├─ TextInput
│   └─ AddButton
├─ ScrubberSection              (visible only in calendar view, when not loading/errored)
│   ├─ ScrubberHeader (date label + task count)
│   ├─ ScrubberNav (prev)
│   ├─ ScrubberDays
│   │   └─ DayPill[]            ← day number + day-of-week, today-dot, selected pill
│   └─ ScrubberNav (next)
├─ ListSection                  ← single switching point for state variants
│   ├─ TodoList                 (Populated variant)
│   │   └─ TodoItem[]
│   │       ├─ Checkbox
│   │       ├─ TodoBody
│   │       │   ├─ TodoText
│   │       │   └─ TodoMeta     ← view-aware (relative time vs clock time)
│   │       └─ DeleteButton
│   ├─ EmptyState               (Empty variant — view-aware copy)
│   ├─ LoadingState             (Loading variant — skeleton cards)
│   └─ ErrorState               (Error variant — icon, message, RetryButton)
└─ Footer
    ├─ FooterLabel
    └─ DevToggles
        ├─ SimulateLoadingPill
        └─ SimulateErrorPill

(Hidden) LiveRegionAnnouncer    ← speaks add/complete/delete actions
```

**Architectural rules:**

- `ListSection` is the only component that branches on **state variant** (loading / empty / error / populated).
- The two **views** (list, calendar) compose with the state variants but do not branch the state-variant logic. They only change two things: whether `ScrubberSection` is rendered, and what gets filtered into the list.
- Header, TodoInput, and Footer are always rendered regardless of view or variant.

## 3. User flows

### 3.1 Create a todo

1. User focuses TextInput
2. User types task text
3. AddButton transitions from disabled → enabled as soon as input has non-whitespace content
4. User submits via Enter or AddButton click
5. New todo is prepended to the list, input is cleared, focus returns to input
6. CounterMeta updates immediately

### 3.2 View todos

1. App mounts → LoadingState renders for ~700ms (simulated fetch)
2. On resolution, populated TodoList renders with seeded mock data
3. CounterMeta shows remaining-vs-total

### 3.3 Mark complete (and unmark)

1. User clicks the Checkbox on a TodoItem
2. Checkbox toggles between unchecked and checked (with an SVG draw-on animation, gated by `prefers-reduced-motion`)
3. TodoText is rendered in a muted color and the card gains a soft tinted surface when completed — no strikethrough (deliberately removed in the polish pass)
4. CounterMeta updates immediately
5. The action is reversible — clicking again unmarks

### 3.4 Delete

1. User hovers a TodoItem (desktop) — DeleteButton fades in
   - On touch devices, DeleteButton is always visible
2. User clicks the DeleteButton
3. The item is removed from the list immediately
4. If it was the last item, the view transitions to EmptyState

### 3.5 Recover from error

1. ErrorState renders with an alert icon, message, and a "Try again" RetryButton
2. User clicks RetryButton
3. App clears the error, briefly shows LoadingState, then returns to the previous list (todos are preserved across retry)

### 3.6 Switch to calendar view

1. User clicks the calendar icon in the ViewToggle
2. `state.view` becomes `"calendar"`, `state.selectedDate` resets to today
3. ScrubberSection appears between TodoInput and ListSection
4. ListSection filters to todos whose `createdAt` falls on `state.selectedDate`
5. CounterMeta switches to view-aware copy ("N of M on this day")
6. TodoMeta switches from relative time to clock time
7. Selected view is persisted to `localStorage` under the key `todo:view`
8. A subtle view-mount fade plays on the swapped section, gated by `prefers-reduced-motion`

### 3.7 Pick a day in the calendar

1. User clicks a DayPill in the ScrubberDays strip, or the prev/next ScrubberNav
2. `state.selectedDate` updates
3. ScrubberDays re-renders centered on the new selection
4. ListSection re-filters to the new day; CounterMeta and ScrubberHeader update

## 4. State model

A single root state object owns everything the UI renders from. There is no derived state stored — anything computable (counter, empty-vs-populated branching, filtered list) is computed at render time.

```ts
type Todo = {
  id: string;
  text: string;
  completed: boolean;
  createdAt: number; // epoch ms
};

type AppState = {
  todos: Todo[];
  loading: boolean;
  error: string | null;
  view: "list" | "calendar";   // persisted to localStorage
  selectedDate: Date;          // calendar view's currently-selected day; defaults to today on view entry
};
```

**Mutations** (all synchronous, all trigger an immediate re-render):

| Mutation     | Effect                                                        |
|--------------|---------------------------------------------------------------|
| `addTodo`    | Prepends a new Todo to `state.todos`; if in calendar view on a non-today day, also resets `selectedDate` to today so the new todo is visible |
| `toggleTodo` | Flips `completed` on the matching Todo                        |
| `deleteTodo` | Filters the matching Todo out of `state.todos` (after exit animation) |
| `initialLoad`| Sets `loading: true`, then after ~700ms seeds `todos` & clears `loading` |
| `simError`   | Sets `error` to a string, `loading: false`                    |
| `retry`      | Clears `error`; preserves `todos`; re-shows loading briefly   |
| `setView`    | Updates `state.view` and persists to `localStorage` under `todo:view`; resets `selectedDate` to today when entering calendar view |
| `pickDay` (DayPill click / ScrubberNav prev / ScrubberNav next) | Updates `state.selectedDate`. Implemented as three inline event handlers in `todo-app.html` rather than a single named function; treat them collectively as the `pickDay` mutation. Prev/next shift by exactly one day |

**Derived selectors** (computed at render time, not stored):

- `getVisibleTodos()` — returns `state.todos` in list view; returns todos filtered by `isSameDay(createdAt, selectedDate)` in calendar view.

## 5. Interaction states

Every interactive element has its full set of states defined and visually distinct.

### TextInput
| State          | Visual                                                       |
|----------------|--------------------------------------------------------------|
| Idle           | Neutral border on the row, placeholder text                  |
| Focus-within   | Row gains accent border + soft accent halo                   |
| Disabled       | Row dimmed; input non-interactive (during loading/error)     |

### AddButton
| State    | Visual                                                       |
|----------|--------------------------------------------------------------|
| Idle     | Accent fill, white text                                      |
| Hover    | Darker accent                                                |
| Active   | Darkest accent + 1px translateY                              |
| Disabled | 40% opacity, `cursor: not-allowed` (when input empty or loading/error) |

### Checkbox
| State   | Visual                                                        |
|---------|---------------------------------------------------------------|
| Idle    | 1.5px neutral border, transparent fill                        |
| Hover   | Border becomes accent color                                   |
| Checked | Accent fill + white check glyph                               |

### TodoItem
| State     | Visual                                                       |
|-----------|--------------------------------------------------------------|
| Idle      | Card surface with subtle shadow                              |
| Hover     | Faint background tint, DeleteButton fades in (desktop only)  |
| Completed | Muted text color + tinted "completed" surface; checkbox fills with accent and shows the check glyph. No strikethrough (deliberately removed) |
| Exiting   | Brief ~200ms fade-out + height-collapse before removal, gated by `prefers-reduced-motion` |

### DeleteButton
| State        | Visual                                                    |
|--------------|-----------------------------------------------------------|
| Hidden       | `opacity: 0` (desktop default, when row not hovered)      |
| Visible      | `opacity: 1` (row hover, or always on touch devices)      |
| Hover        | Danger-soft background, danger color icon                 |
| Active       | 1px translateY                                            |
| Focus-visible| Visible regardless of row hover (keyboard accessibility)  |

### RetryButton & Dev Pills
Reuse the primary button and ghost-pill specs respectively. Same hover/active/disabled rules apply.

## 6. Layout & responsive rules

| Breakpoint   | Behavior                                                                 |
|--------------|--------------------------------------------------------------------------|
| ≥ 521px      | 560px max-width centered container, 48px top/80px bottom padding         |
| ≤ 520px      | Full-width with 14px horizontal padding, reduced top padding, footer stacks vertically |
| Touch (any)  | DeleteButton always visible (no hover-reveal)                            |

Hit targets are at least 40px in the smaller breakpoint. The Input row, Checkbox, and DeleteButton all sit on or above that threshold.

## 7. Design decisions

| # | Decision                                                                   | Rationale                                                                                          |
|---|----------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------|
| 1 | Single-screen architecture with two views                                  | Four core actions fit comfortably on one surface; the calendar view is a second lens on the same data, not a separate screen with its own routing |
| 2 | `ListSection` is the only state-branching component                        | Keeps state logic in one place; Header / Input / ScrubberSection / Footer stay stable so the app's chrome never "flickers" between states |
| 3 | Counter shows view-aware copy ("N tasks to do" / "All done — nice work" in list view; "N of M on this day" / "No tasks on this day" in calendar view) | Single glance, single sentence — reinforces the at-a-glance status requirement; the calendar variant is denser because the user is scoped to one day |
| 4 | New todos are prepended (newest first)                                     | Matches user mental model — the thing I just added should be the thing I'm looking at              |
| 5 | Completed todos remain in-list rather than moving to a separate section    | The PRD excludes filtering/sorting; muted text + tinted card is enough visual distinction          |
| 6 | Delete is hover-revealed on desktop, always-visible on touch               | Reduces visual noise on desktop while remaining discoverable; touch has no hover so always-on      |
| 7 | Loading uses skeleton cards, not a spinner                                 | Skeletons preserve layout and feel faster; spinners are vague                                      |
| 8 | Error state offers an actionable "Try again", not just an explanation; retry preserves existing todos | Recovery is part of the experience; users should not lose data on a failed reload     |
| 9 | Dev pills in the footer let reviewers re-trigger loading/error             | UI states need to be demonstrable without manipulating data; pills are unobtrusive and clearly labelled as demo controls |
| 10| Charcoal accent (was indigo) — single "high-emphasis" color for interactive feedback | Reduces visual vocabulary; one color means "interactive" so the user learns it once         |
| 11| Each todo is its own card (was a row in a shared container)                | Inspiration pivot: gives each task a sense of containment and makes the populated list feel less institutional |
| 12| Warm cream background + softer pastel surfaces                             | Inspired by the reference UI; reads as friendlier without being playful or childish                |
| 13| Vanilla JS + single HTML file rather than a framework                      | Reviewability — every line of the prototype is readable in one file with no build step             |
| 14| All theming via CSS custom properties (tokens)                             | Made the indigo → charcoal pivot and the dark-mode addition a token swap, not a rewrite            |
| 15| Theme and view preferences persist via `localStorage`; todos do not        | Theme/view are usability preferences; todos are data (and "backend out of scope" means in-memory)  |
| 16| Calendar view filters by **creation date**, not a separate **due date** field | Stays within the PRD's data-model bounds; due-date as a distinct concept is a v2 decision      |
| 17| Calendar scrubber shows 7 days centered on the selected day                | Matches the inspiration pattern; full month grid would dominate the screen and require a separate page |
| 18| Scrubber prev/next moves the selected day by 1, not by 7                   | Most common navigation is "yesterday" or "the day before that". Moving a full week would skip past the most relevant days |
| 19| "Today" is indicated by a small accent dot below the day pill when not selected | After the user scrubs away, the dot gives them an anchor point to return to. A single dot is the smallest viable affordance |
| 20| Adding a todo while viewing a past day auto-jumps the view to today        | The alternative (disabling the input or silently misfiling the new todo) confuses the user; auto-jump should be announced to the live region |
| 21| All motion is gated behind `prefers-reduced-motion: no-preference`         | Reduced-motion users get instant transitions; treating this as polish rather than spec was the original mistake |
| 22| Focus-visible rings are stronger than focus rings (3px halo + 4px solid)   | Keyboard users need an obvious indicator; mouse users don't see it (so it doesn't compete with hover) |
| 23| Completed todos use a muted surface + muted text, **not** a strikethrough | The strikethrough was removed in the polish pass — it competes visually with the card surface and looks heavy when many items are completed; the muted surface alone reads as "done" |

## 8. Future extensibility

The component architecture deliberately leaves room for the v2 features the PRD names as out-of-scope:

| Future feature              | What the architecture already supports                                            |
|-----------------------------|------------------------------------------------------------------------------------|
| Priorities                  | The `Todo` type can take additional fields; `TodoItem` can render a priority badge |
| Separate due-date field     | Calendar view's filter selector swaps from `createdAt` to `dueDate`; data model gets an optional field |
| Full month grid view        | A third view in the ViewToggle; reuses `state.selectedDate`                       |
| Filtering / sorting         | A `FilterBar` slots above `ListSection`; the rendering branch already lives there  |
| Persistence                 | A storage adapter would wrap the mutations; the rest of the app is unchanged       |
| Auth                        | A `UserMenu` slots into HeaderActions; state would gain a `user` field             |

No code in v1 should make any of these harder.
