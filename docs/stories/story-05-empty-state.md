# Story 05 — See an empty state when I have no todos

> **As a** user opening the app for the first time, or after clearing my list
> **I want** a clear, welcoming empty state rather than a blank rectangle
> **So that** I understand what to do next and the app feels considered

**Epic:** [Personal Todo Management](./epic-personal-todo.md)
**Status:** Done
**Depends on:** Story 02 (view list — empty is a variant of the list section)

## Acceptance criteria

1. **Empty state replaces the list when zero todos exist.** When the visible-todo set is empty and the app is not loading or errored, the ListSection renders the EmptyState component. In list view this means `state.todos.length === 0`; in calendar view it means no todos match `state.selectedDate`.
2. **Empty state has three elements.** A centered icon (a check mark inside a soft accent-colored circle), a short headline ("Nothing to do"), and a one-line subtext prompting the next action ("Add your first task above to get started."). Calendar view substitutes a day-specific copy variant — see [Story 08](./story-08-calendar-view.md) AC#8 ("No tasks on this day").
3. **The empty state does not look like an error.** Tone is calm and positive, not alarming. Icon uses the accent color, not a warning color.
4. **The input remains fully usable in the empty state.** The user can type and submit a new todo immediately — the empty state never disables the rest of the chrome.
5. **The counter shows a calm, view-aware variant.** When zero todos exist in list view, the counter reads "Nothing on your plate" rather than a numeric form. In calendar view it reads "No tasks on this day" (see Story 08 AC#11). Neither variant uses "0 of 0 remaining", which would be noise.
6. **Centered vertically within the list container, with adequate breathing room.** Padding is 56px top/bottom on desktop, ~44px on mobile.
7. **Transition into and out of empty is graceful.** Adding a todo to an empty list, or deleting the last todo to reach empty, swaps the view in a single render — no flicker. A subtle view-mount fade applies on the swap, gated by `prefers-reduced-motion`.

## Design decisions

- **Positive framing.** Rationale: "Nothing to do" is a small reward for an empty list, rather than implying the user has done something wrong by having no tasks.
- **Icon, not illustration.** Rationale: matches the minimal aesthetic. A bespoke illustration would be inconsistent with the rest of the chrome.
- **One short sentence, not a paragraph.** Rationale: the next action is already visible above (the input row). Empty state copy should orient, not over-explain.
- **No call-to-action button.** Rationale: the input is the call to action; adding a separate "Create a task" button would duplicate the affordance.
- **Two copy variants, view-aware.** Rationale: in calendar view, "Nothing to do" would imply the user has no tasks at all; "No tasks on this day" is correct in context. Story 08 owns the calendar variant so the contract stays in one place.

## UI states involved

- EmptyState (list-view variant): visible when `state.todos.length === 0`
- EmptyState (calendar-view variant): visible when no todos match `state.selectedDate` — see Story 08
- Header CounterMeta: shows the calm "Nothing on your plate" copy (list view) or "No tasks on this day" (calendar view)
- TodoInput: fully usable (idle / focus / typing all available)

## Out of scope

- Onboarding tour or first-run tutorial
- Animated illustration
- Suggested tasks ("Try adding: Buy milk")
