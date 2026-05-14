# Story 03 — Mark a todo complete

> **As a** user
> **I want** to mark a todo as complete with a single click or tap
> **So that** I can clearly see what is done versus what is still outstanding

**Epic:** [Personal Todo Management](./epic-personal-todo.md)
**Status:** Done
**Depends on:** Story 02 (view list)

## Acceptance criteria

1. **Every TodoItem has a checkbox.** It sits on the left of the row, vertically aligned with the first line of text.
2. **One click toggles completion.** Clicking an unchecked checkbox marks the todo complete; clicking a checked one un-marks it.
3. **The visual change is immediate.** The text moves to a muted color, the card surface tints to the "completed" surface token, and the checkbox fills with the accent color and shows the check glyph (with an SVG draw-on animation gated by `prefers-reduced-motion`). All of this happens on the same render tick as the click. No strikethrough is applied — see Component Inventory §7 decision #23.
4. **The remaining-count meta updates immediately.** The header counter recalculates within the same render pass.
5. **Checkbox hover state is distinct.** When hovered, the checkbox border becomes accent-colored to signal interactivity.
6. **Checkbox is keyboard-accessible.** The checkbox can receive focus and is announced by screen readers as a checkbox with the correct `aria-checked` value and an `aria-label` that reflects the current action ("Mark as done" or "Mark as not done").
7. **Toggling is reversible.** There is no separate "uncomplete" action; clicking a completed checkbox simply unmarks it.
8. **Touch target meets accessibility minimum.** The clickable area for the checkbox is at least 40px on touch viewports (the box is 20px but sits in a 14px-padded row, giving a 48px tall hit target).

## Design decisions

- **Click-to-toggle, no separate "undo".** Rationale: simplicity and reversibility in one gesture.
- **Muted + tinted surface, not strikethrough.** Rationale: the PRD calls for completed tasks to be visually distinguishable, not hidden. Keeping them visible — and clearly muted — lets the user see what they've accomplished. The strikethrough was removed in the polish pass because, with the card-per-task layout, it competed visually and felt heavy when many items were complete. The combination of muted text + tinted surface + filled checkbox is sufficient.
- **Checkbox is the only completion affordance.** Rationale: avoiding a separate "Mark complete" button keeps the row clean and the gesture obvious.
- **Accent color (charcoal) for the checked state.** Rationale: the accent is the app's single "interactive feedback" color; using it here makes completion read as a positive action. The accent was charcoal after the inspiration pivot — see Component Inventory §7 decision #10.
- **Behaviour is identical in list and calendar views.** Rationale: the completion gesture is part of the TodoItem, not the surrounding view; no view-specific overrides apply.

## UI states involved

- Checkbox: idle, hover, checked
- TodoItem: idle ↔ completed
- Header CounterMeta: updates on toggle

## Out of scope

- Bulk-complete (mark all)
- Auto-archive of completed items after a delay
- Confetti, haptic feedback, or sound on completion
