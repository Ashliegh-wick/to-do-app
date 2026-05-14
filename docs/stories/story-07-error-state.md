# Story 07 — Recover from an error

> **As a** user
> **I want** a clear error message and a way to retry when something fails
> **So that** I can recover without reloading the page or losing trust in the app

**Epic:** [Personal Todo Management](./epic-personal-todo.md)
**Status:** Done
**Depends on:** Story 06 (loading state — retry transitions back through loading)

## Acceptance criteria

1. **Error state replaces the list when an error occurs.** When `state.error` is non-null, the ListSection renders the ErrorState component in place of the list.
2. **Error state has four elements.** A centered icon (alert symbol inside a soft danger-colored circle), a short headline ("Couldn't load your tasks"), a one-line subtext containing the error message, and a primary "Try again" button.
3. **Tone is calm and actionable.** No exclamation marks, no all-caps. The message says what went wrong and offers a path forward in one breath.
4. **"Try again" is a primary button.** Reuses the same idle/hover/active visuals as the Add button — same accent color, same shape, same affordance. Rationale: the user already knows what a primary button looks like in this app.
5. **Clicking "Try again" transitions through loading.** The retry flow clears `error`, sets `loading: true`, and after the simulated fetch resolves back to a populated list. The user sees: error → loading → populated, in that order.
6. **Input is disabled while errored.** Same rule as loading: the user shouldn't be committing changes against a broken state.
7. **The view toggle and date scrubber are non-active during error.** The view toggle remains rendered (so chrome doesn't shift) but the date scrubber is hidden — the ErrorState renders in place of the ListSection regardless of which view is selected. This matches Story 08 AC#14.
8. **The error state is announced.** `role="alert"` on the wrapping element so assistive tech announces it on render.
9. **Error is re-triggerable.** The "Simulate error" footer pill switches the view to the error state immediately, for reviewer inspection.

## Design decisions

- **Recovery is built into the state, not bolted on.** Rationale: the PRD explicitly calls for the error state to feel polished, not placeholder. Always showing a path forward (retry) is part of polish.
- **Danger-soft icon background, not danger-strong.** Rationale: signals "something is wrong" without alarming the user. The error is non-critical (it's just data fetch) — the visual weight should match.
- **Single retry action, not "retry / dismiss / report".** Rationale: every additional option is a decision the user has to make. One clear path forward is the right default.
- **Reuse the primary button visual, don't introduce a "retry button" variant.** Rationale: visual vocabulary stays small.

## UI states involved

- ErrorState: visible when `state.error !== null`
- RetryButton: idle, hover, active (reuses primary button visuals)
- TextInput: disabled
- AddButton: disabled
- ViewToggle: rendered but the ScrubberSection is hidden (Story 08 AC#14)
- `ListSection`: `role="alert"` on the error container

## Out of scope

- Differentiated error types (network vs server vs validation)
- Auto-retry with backoff
- Persistent error banner that stays visible after recovery
- "Report this error" link
