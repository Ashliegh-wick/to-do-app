# Story 06 — See a loading state while data is fetched

> **As a** user opening the app
> **I want** to see that the app is loading my todos rather than a blank or empty view
> **So that** I understand the system is working and I'm not looking at the final state

**Epic:** [Personal Todo Management](./epic-personal-todo.md)
**Status:** Done
**Depends on:** —

## Acceptance criteria

1. **Loading state appears on initial mount.** The app boots with `loading: true` and renders the LoadingState for ~700ms before resolving with seeded mock data. This simulates a fetch from a backend.
2. **Loading uses skeleton rows, not a spinner.** Three skeleton rows render in the list container, each with a square checkbox placeholder and a horizontal bar placeholder. One of the rows has a shorter bar to mimic real-content variety.
3. **Skeletons animate.** A horizontal shimmer gradient sweeps across each placeholder roughly every 1.4s to signal that the app is doing work.
4. **The shell (Header, Input, Footer) is rendered as normal.** Only the list area is in the skeleton state — the user can already see the app, just not their data.
5. **Input is disabled during loading.** The text input is non-interactive and the Add button is disabled. Rationale: the user shouldn't be able to commit changes before we've finished loading what was there.
6. **Counter shows a calm "Loading your tasks…" copy.** Rather than hiding the counter or showing a stale number, the header explicitly names what the app is doing. (This supersedes the original "hide the counter" intent; the calm explanatory line tested better than a blank slot.)
7. **The view toggle and date scrubber are non-active during loading.** The view toggle remains rendered (so chrome doesn't shift) but the date scrubber is hidden — the LoadingState renders in place of the ListSection regardless of which view is selected. This matches Story 08 AC#14.
8. **`aria-busy="true"` is set on the list section during loading.** Assistive tech announces the busy state.
9. **Loading is re-triggerable.** The "Simulate loading" footer pill resets the view to loading for ~1.2s, then resolves back to the current data. This lets reviewers see the state without reloading the page.

## Design decisions

- **Skeletons over spinners.** Rationale: skeletons preserve layout and feel faster because the user sees structure immediately. Spinners are an admission of "I don't know what's coming."
- **Three skeleton rows, not one or a full screen.** Rationale: matches a realistic short list. Too many feels like a fake list; too few feels like an error.
- **Vary the bar widths.** Rationale: tiny detail that makes the placeholder feel like real content rather than a stamped pattern.
- **Disable the input while loading.** Rationale: prevents a race where the user adds a todo, then the fetch resolves and overwrites their addition.
- **Demo pill in the footer.** Rationale: the loading state should be inspectable without a page reload. The pill is clearly labelled as a demo control to avoid confusion with production functionality.

## UI states involved

- LoadingState: visible when `state.loading === true`
- TextInput: disabled
- AddButton: disabled
- Header CounterMeta: shows "Loading your tasks…"
- ViewToggle: rendered but the ScrubberSection is hidden (Story 08 AC#14)
- `ListSection`: `aria-busy="true"`

## Out of scope

- Progressive loading (partial render as data arrives)
- Long-loading timeout messaging
- Different skeleton variants per state
