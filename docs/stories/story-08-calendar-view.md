# Story 08 — Switch to a calendar view of my todos by day

> **As a** user
> **I want** to switch from the flat list to a calendar view that shows my todos one day at a time
> **So that** I can see what I worked on during a specific day rather than scrolling through all of history

**Epic:** [Personal Todo Management](./epic-personal-todo.md)
**Status:** Done
**Depends on:** Story 02 (view list), Story 05 (empty state), Story 06 (loading state — AC#14 specifies the scrubber's behaviour during loading), Story 07 (error state — AC#14 specifies the scrubber's behaviour during error)

## Acceptance criteria

1. **A view toggle is visible in the header.** Two icon buttons sit in the header's right-hand cluster (alongside the theme toggle): a "list" icon and a "calendar" icon. The currently-active view is visually marked (`aria-pressed="true"`, dark accent background).
2. **Switching to calendar view reveals a date scrubber.** When the user activates calendar view, a date scrubber appears between the input row and the list. In list view, the scrubber is hidden.
3. **The scrubber shows a 7-day window centered on the selected day.** Each day shows the day number (padded to two digits) and the three-letter day-of-week abbreviation. The selected day is highlighted as a dark pill (matching the inspiration's selected date treatment). The day that equals "today" — if visible and not selected — shows a small accent-colored dot below it.
4. **The scrubber has prev/next chevrons.** Tapping prev shifts the selected day backward by one; tapping next shifts it forward by one. The 7-day window re-centers on the new selection.
5. **Each visible day is itself a tap target.** Tapping any day in the strip selects that day directly.
6. **The scrubber displays a textual date label and task count.** Above the day strip, the selected day is named ("Today" if it equals today, otherwise the localized "Month Day"), with a count like "3 tasks" / "1 task" / "No tasks".
7. **The list below shows only todos whose creation date matches the selected day.** Same `TodoItem` card visuals as list view; the only difference is what's filtered in.
8. **If the selected day has no todos, the EmptyState renders with day-specific copy.** Title becomes "No tasks on this day" with a sub-message prompting the user to pick another day or switch back to list view.
9. **Todo metadata switches to a time-of-day format in calendar view.** Since all visible cards are from the same day, "Created 3 hours ago" becomes "Created at 2:30 PM" — more useful in context.
10. **Adding a todo from a past or future selected day jumps the selection back to today.** New todos are timestamped at `Date.now()`, so they will only render on "today". Auto-jumping makes the new todo immediately visible rather than disappearing into a different view.
11. **The header counter is view-aware.** In calendar view it reads "1 task on this day" / "2 of 3 on this day" / "No tasks on this day". This supersedes the list-view counter copy from Story 02 AC#4 ("N tasks to do" / "All done — nice work") when the user is in calendar view.
12. **The selected view persists across reloads.** `localStorage` remembers the user's last-used view under the key `todo:view` (with values `"list"` or `"calendar"`), similar to the theme preference. Selected date does not persist — it resets to "today" on each view entry.
13. **Switching views animates.** A subtle view-mount fade applies when transitioning between modes, consistent with the existing list/empty/loading/error transitions.
14. **Loading and error states still apply.** When `state.loading` or `state.error` is true, the scrubber is hidden and the standard loading / error state renders in its place — calendar view does not bypass these.

## Design decisions

- **Use existing creation date, not a new "due date" field.** Rationale: the PRD explicitly excludes deadlines from v1. Filtering on creation date adds the calendar view without expanding the data model, keeping the architecture clean for a possible due-date addition in v2.
- **7-day window, centered on selected day.** Rationale: matches the inspiration's pattern. A full month grid would dominate the screen and require a separate page-style layout; a single-week strip is dense and clear.
- **Prev/next moves by 1 day, not by 7.** Rationale: most common navigation is "yesterday" or "the day before that". Moving by a week would skip past most relevant days.
- **Today is indicated by a dot when not selected.** Rationale: gives the user an anchor point after scrubbing away. A single dot is the smallest viable affordance.
- **Add-while-on-past-day auto-jumps to today.** Rationale: the alternative — disabling the input — feels punitive, and a quiet auto-jump fixes the inconsistency without explanation. Announcing the jump via the live region keeps assistive tech in sync.
- **View toggle uses icon buttons, not text tabs.** Rationale: matches the minimal chrome elsewhere in the app and lets the toggle live in the header without competing with the title for space.
- **Selected view persists; selected day does not.** Rationale: view is a long-lived preference ("I prefer to see things in calendar"); selected day is a transient navigation state and should default to "today" each session.
- **Metadata switches to time-of-day in calendar view.** Rationale: relative timestamps ("3 hours ago") lose meaning when every visible item is from the same day. Absolute clock time is more informative.

## UI states involved

- ViewToggle: each button has idle, hover, and pressed states (`aria-pressed="true"` = active)
- ScrubberSection: hidden in list view; visible in calendar view (unless loading/error)
- Day pill: idle, hover, selected, today-indicator
- ScrubberNav (prev/next): idle, hover, active
- EmptyState: gets day-specific copy variant in calendar view
- Header counter: gets day-specific copy variant in calendar view

## Out of scope

- Full month grid view
- Multi-week scroll
- Drag-to-schedule (changing a todo's date by dragging)
- Future-dated todos (todos are created at "now"; no creation in the future)
- Date range filters (e.g., "this week", "last 30 days")
- A separate due-date field
