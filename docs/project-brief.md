# Project Brief — Todo App (Designer Track)

> **BMAD persona:** PM
> **Status:** Approved — v1.1
> **Owner:** ashliegh.wick@nearform.com
>
> **Change log**
> - v1.0 — initial brief: four core actions, four UI states, single-file prototype
> - v1.1 — added a secondary calendar view (date scrubber, day-at-a-time filtering on existing creation dates; no new data fields). See [Story 08](stories/story-08-calendar-view.md).

## 1. Problem

People manage personal tasks in a scatter of notes apps, sticky notes, and inboxes. There is no opinionated, low-friction surface for capturing a task, seeing what's outstanding, and clearing it once done. The cost of that friction is small per-task but compounds — tasks fall off, context is lost, and the act of "managing" becomes its own task.

## 2. Target user

A single individual managing their own personal tasks. No team context, no shared lists, no managers reviewing progress. The user is assumed to be comfortable with a standard web UI but should not need any onboarding to use the app.

## 3. Goals

The product must let a user:

- Capture a task in under three seconds from opening the app
- See at a glance what is outstanding versus what is done
- Mark a task complete with a single click or tap
- Remove a task they no longer want to see

The interface must feel instant — every action should reflect in the UI without perceptible delay — and must work equally well on a phone and on a desktop browser.

## 4. Scope (in)

Four core actions, available immediately on first load with no sign-in, onboarding, or tutorial:

- Create a todo (short text description)
- View the current list of todos
- Mark a todo complete (and unmark)
- Delete a todo

Each todo displays its text, completion status, and creation timestamp. The prototype handles all meaningful UI states as first-class — populated, empty, loading, and error — and each interactive element has its full set of interaction states (idle, hover, active, disabled, focus) considered.

**Secondary view (v1.1):**

- A calendar view that filters todos by their existing creation date, one day at a time. A 7-day date scrubber sits between the input row and the list, with prev/next chevrons and a today-dot affordance. A view toggle in the header switches between list view and calendar view; the user's view preference persists across reloads (selected day resets to "today" on each entry).

The calendar view deliberately reuses the existing `createdAt` field rather than introducing a separate due-date field, keeping the data model unchanged.

## 5. Scope (out)

The following are deliberately excluded from v1. The component architecture should not preclude them, but they will not be built or specced at this stage:

- User accounts, authentication, or multi-device sync
- Backend persistence (the prototype uses in-memory mock data)
- Task prioritisation
- A separate due-date field, distinct from creation date
- Filtering or sorting beyond the day-at-a-time calendar view (no search, no priority filters, no multi-day ranges)
- A full month grid, multi-week scrubber, or drag-to-schedule
- Future-dated todos (todos are always created at "now")
- Search
- Notifications or reminders
- Bulk actions
- Collaboration or sharing

## 6. Success criteria

The prototype is considered successful when:

1. All four core flows work end-to-end against mock data
2. All four UI states (populated, empty, loading, error) are polished and not placeholder
3. Every interactive component has hover, active, and disabled states defined
4. Layout adapts cleanly between mobile (≤520px) and desktop viewports
5. The calendar view filters to the selected day's todos using existing creation dates, persists view preference across reloads, and renders day-specific empty / counter copy
6. The BMAD artifacts (this brief, the component inventory, and the user stories) accurately describe what was built
7. A reviewer can read the specs and recognise the running prototype from them

## 7. Constraints & assumptions

- **No backend.** Data is in-memory and resets on reload. This is a deliberate constraint of the prototype, not a limitation to be worked around.
- **No external dependencies.** The prototype is a single self-contained HTML file. No build step, no package manager, no framework. This keeps the deliverable reviewable end-to-end in one file.
- **Modern browsers only.** No IE11, no legacy polyfills. Assumes a current Chromium, Safari, or Firefox.
- **Single user.** Multi-user concerns (auth, permissions, sync) are out of scope and should not influence component design.

## 8. Risks

| Risk                                                                  | Mitigation                                                                                            |
|-----------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| The deliberately minimal scope reads as "incomplete" to a stakeholder | The README and stories explicitly call out what is out of scope and why                               |
| Reviewers see only the happy path and miss the empty / loading / error states | Footer dev pills let a reviewer trigger each state on demand without manipulating data           |
| The prototype's single-file architecture is mistaken for production-readiness | This brief and the README make clear it is a prototype, not a shipping product                   |
| Reviewers don't discover the calendar view from the header icon toggle | The view toggle is in the header's right-hand cluster with `aria-pressed` state; the README walkthrough explicitly calls it out, and view preference persists across reloads so reviewers don't have to re-discover it |

## 9. Next steps

1. Architect produces the **Component Inventory** mapping screens, components, flows, and design decisions
2. Stories are written against the inventory with UI-focused acceptance criteria
3. Prototype is built against the stories
4. A walkthrough validates that the prototype satisfies each story's acceptance criteria
