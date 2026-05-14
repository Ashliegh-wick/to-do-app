# Story 01 — Add a new todo

> **As a** user
> **I want** to add a new todo by typing a short description and confirming
> **So that** I can capture a task in seconds without having to set anything up

**Epic:** [Personal Todo Management](./epic-personal-todo.md)
**Status:** Done
**Depends on:** —

## Acceptance criteria

1. **Input is visible and focusable on first load.** The text input is present at the top of the screen with the placeholder "What do you want to do?" and can receive keyboard focus immediately.
2. **Empty input disables the Add button.** When the input is empty or contains only whitespace, the Add button shows its disabled state (40% opacity, `cursor: not-allowed`) and submission is prevented.
3. **Typing enables the Add button.** As soon as the trimmed input has non-zero length, the Add button transitions to its enabled (idle) visual.
4. **Submit via Enter and via the Add button both work.** Pressing Enter inside the input or clicking Add commits the new todo identically.
5. **New todo appears at the top of the list immediately.** The list re-renders synchronously — no perceptible delay between submit and the new item appearing.
6. **The new todo has the correct initial state.** Completed = false, createdAt = now, text = the trimmed input value.
7. **After submit, the input is cleared and refocused.** The user can immediately start typing the next task.
8. **The remaining-count meta updates immediately.** The header counter reflects the new total within the same render pass.
9. **Input has a soft max length (200).** Pasting a very long string is truncated to 200 characters by the input's `maxlength` attribute.

## Design decisions

- **Newest first.** The new todo is prepended, not appended. Rationale: matches user mental model — the thing I just added should be at the top of my attention.
- **No confirmation step.** Submission is a single keypress or click. Rationale: friction-free capture is the point of the product.
- **Trim before commit.** Leading/trailing whitespace is removed at submission, so accidental spaces never produce stray-whitespace todos.
- **Focus returns to input.** Rationale: rapid capture of multiple todos is a common pattern.
- **Disabled Add is visible, not hidden.** Rationale: the user always sees the affordance and learns the rule (must type something to add).

## UI states involved

- TextInput: idle, focus-within
- AddButton: idle, hover, active, disabled
- Header CounterMeta: updates on commit

## Out of scope

- Multi-line input
- Markdown or rich text
- Drag-to-reorder, priority on creation, due-date picker
