# Epic: Personal Todo Management

> **BMAD persona:** Scrum Master
> **Status:** Active
> **Source artifacts:** [Project Brief](../project-brief.md), [Component Inventory](../component-inventory.md)

## Epic statement

> As an individual managing my own personal tasks, I want a simple, immediate surface for capturing, viewing, completing, and removing todos, so that I can keep track of what's outstanding without managing a tool.

## Why this epic exists

Personal task management today is fragmented across notes apps, sticky notes, and inbox flagging. Each option has friction: notes apps are too freeform, paper doesn't survive, email flagging conflates "to read" with "to do." This epic delivers a single, opinionated surface for the four actions that matter, with no onboarding cost.

## Scope

In:

- Create, view, complete, and delete todos
- All meaningful UI states (populated, empty, loading, error) treated as first-class
- Responsive behavior across desktop and mobile
- A secondary calendar view that lets the user see todos one day at a time, using existing creation dates (no new data fields)

Out (v1):

- Accounts, persistence, priorities, deadlines (as separate fields), notifications, collaboration
- Filtering / sorting beyond the day-at-a-time calendar view
- Full month grid, future-dated todos, drag-to-schedule

## Stories in this epic

| #   | Story                                              | Status   |
|-----|----------------------------------------------------|----------|
| 1   | [Add a new todo](./story-01-add-todo.md)           | Done     |
| 2   | [View my list of todos](./story-02-view-todos.md)  | Done     |
| 3   | [Mark a todo complete](./story-03-complete-todo.md)| Done     |
| 4   | [Delete a todo](./story-04-delete-todo.md)         | Done     |
| 5   | [See an empty state when I have no todos](./story-05-empty-state.md) | Done |
| 6   | [See a loading state while data is fetched](./story-06-loading-state.md) | Done |
| 7   | [Recover from an error](./story-07-error-state.md) | Done     |
| 8   | [Switch to a calendar view of my todos by day](./story-08-calendar-view.md) | Done |

## Definition of Done (epic)

- All eight stories' acceptance criteria pass
- Prototype runs by opening a single HTML file with no build step
- Layout works across desktop and mobile (≤520px) without horizontal scrolling
- Every interactive element has hover, active, and disabled states defined
- Reviewers can trigger each UI state without manipulating data
- README documents the BMAD + AI workflow used to produce this artifact set
