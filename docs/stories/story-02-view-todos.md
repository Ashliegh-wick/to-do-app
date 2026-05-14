# Story 02 — View my list of todos

> **As a** user
> **I want** to see my current list of todos clearly when I open the app
> **So that** I know what is outstanding without any setup or navigation

**Epic:** [Personal Todo Management](./epic-personal-todo.md)
**Status:** Done
**Depends on:** —

## Acceptance criteria

1. **List is the central element on the screen.** On load (after the loading state resolves), the list of todos sits prominently below the input row. In calendar view, a date scrubber sits between the input row and the list — see [Story 08](./story-08-calendar-view.md).
2. **Each row shows text, status, and timestamp.** Every TodoItem renders: the todo's text, its completion checkbox, and a creation timestamp. The timestamp format is view-aware — relative ("just now", "5 minutes ago", "2 days ago") in list view; absolute time-of-day ("Created at 2:30 PM") in calendar view. See Story 08 AC#9 for the override.
3. **Completed vs active is distinguishable at a glance.** Completed todos render with a muted text color and a soft tinted "completed" surface; active todos render with full-strength text on the default card surface. The checkbox is filled with the accent color and a white check glyph when completed. No strikethrough is used — the muted surface alone signals "done" (the strikethrough was removed in the polish pass; see Component Inventory §7 decision #23).
4. **The header shows a task counter.** Whenever one or more todos exist, the header displays "1 task to do" / "N tasks to do" in list view, or "All done — nice work" when every todo is complete. (Calendar view substitutes "1 task on this day" / "N of M on this day" — see Story 08 AC#11.)
5. **Responsive layout.** On screens ≤520px wide, the container fills the viewport with reduced padding; on wider screens, the container is 540px wide and centered. No horizontal scrolling at any width down to 320px.
6. **Long todo text wraps.** A long description wraps onto multiple lines within the row; it does not overflow the container.
7. **Order is stable.** Re-renders do not re-shuffle existing todos; new ones appear at the top, others maintain their relative order.
8. **Mock data is seeded for first-load demonstration.** The initial load seeds 3–4 example todos (mixed completed and active) so the populated state is immediately visible.

## Design decisions

- **Relative timestamps over absolute (in list view).** Rationale: "5 minutes ago" gives more useful at-a-glance information than "14:32" for personal tasks. In calendar view this rule flips, because every visible card is from the same day and absolute time becomes the more informative format (see Story 08).
- **Completed items stay in place.** Rationale: PRD excludes filtering/sorting; visual styling is enough to distinguish status without re-arranging the user's mental ordering.
- **No strikethrough on completed text.** Rationale: with the card-per-task layout, a tinted "completed" surface plus muted text color is sufficient; an added strikethrough competed visually and made lists with many completed items feel heavy. Removed in the polish pass.
- **One container, one max-width.** Rationale: keeps reading width comfortable on large displays; avoids the list sprawling across an ultrawide monitor.
- **Hover background on rows.** Rationale: signals interactivity without changing the resting state.

## UI states involved

- TodoList: populated
- TodoItem: idle, hover, completed
- Header CounterMeta: visible whenever todos > 0; view-aware copy (see Story 08 for calendar variant)
- ViewToggle: in the header alongside the theme toggle (see Story 08)

## Out of scope

- Filtering by status
- Sorting (date, alphabetical, manual)
- Bulk actions
- Search
