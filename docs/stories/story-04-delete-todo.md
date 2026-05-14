# Story 04 — Delete a todo

> **As a** user
> **I want** to delete a todo I no longer care about
> **So that** my list stays focused on what's relevant

**Epic:** [Personal Todo Management](./epic-personal-todo.md)
**Status:** Done
**Depends on:** Story 02 (view list)

## Acceptance criteria

1. **Each row has a delete affordance.** Every TodoItem includes a trash-icon button at the right edge of the row.
2. **On desktop, delete is hover-revealed.** The button is hidden (`opacity: 0`) at rest and fades in when the row is hovered. This keeps the row visually quiet until the user signals intent.
3. **On touch devices, delete is always visible.** Media query `(hover: none)` forces `opacity: 1`. Touch users have no hover state, so the affordance must be persistent.
4. **Hover and active states are distinct.** When hovered, the button gains a soft danger-color background and a danger-color icon, signalling a destructive action without being aggressive. Active state translates 1px downward on press.
5. **Delete is keyboard-accessible.** The button can receive focus, and when focus-visible it appears even without hover. It has a descriptive `aria-label` naming the task being deleted (e.g. `Delete "Buy groceries"`).
6. **Deletion feels immediate, with a brief exit animation.** Clicking the button plays a short fade-out + height-collapse (~200ms, gated by `prefers-reduced-motion`) before the row is removed from state. There is no confirmation modal. Under reduced-motion preferences, the row is removed synchronously with no animation. (The animation was added in the polish pass; it preserves the feel of immediacy while reducing visual jank when many items are deleted in quick succession.)
7. **Deleting the last todo transitions to empty state.** When the deleted item was the only remaining todo, the view transitions cleanly to the EmptyState rendering (see Story 05).
8. **The remaining-count meta updates immediately.** Header counter reflects the new total within the same render pass.

## Design decisions

- **No confirmation modal.** Rationale: undo is more accessible than confirm-dialog for personal tasks (though undo itself is out of scope for v1). A modal adds friction for the common case to prevent a rare accidental click.
- **Hover-revealed on desktop, always-on on touch.** Rationale: balances visual quiet with discoverability. The PRD explicitly calls for a polished interaction model, and this is a meaningful distinction.
- **Danger-soft hover background, not danger-strong.** Rationale: signals destructiveness without screaming. The full danger color appears only on the icon stroke.
- **Trash icon, not an X.** Rationale: "delete this item" is clearer than the more ambiguous X (which can also mean "dismiss" or "close").
- **Brief exit animation, reduced-motion gated.** Rationale: a synchronous removal feels abrupt when the user is mid-task. ~200ms is short enough that the action still feels instant; gating on `prefers-reduced-motion` ensures motion-sensitive users get the synchronous path.

## UI states involved

- DeleteButton: hidden, visible, hover, active, focus-visible
- TodoItem: hover state reveals DeleteButton on desktop; exiting (during the fade-out animation)
- EmptyState: rendered when the last todo is deleted

## Out of scope

- Undo / restore (not in v1; the architecture allows it later)
- Confirmation dialog
- Swipe-to-delete on mobile
- Bulk delete
