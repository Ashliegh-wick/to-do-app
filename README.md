# Todo App — Designer Track (BMAD + AI-Assisted Prototype)

A frontend prototype for a personal Todo application, produced as a Spec-Driven Development exercise. The repo demonstrates the BMAD methodology — Business, Methods, Architecture, Design — by pairing a complete set of design artifacts with a working prototype that follows them.

## Run it

Open `todo-app.html` in any modern browser. No build step, no install.

```
open todo-app.html      # macOS
xdg-open todo-app.html  # Linux
start todo-app.html     # Windows
```

The app boots into a simulated loading state for ~700ms, then shows four seeded todos so all variants of the populated view are visible immediately.

## Repo structure

```
.
├─ README.md                 ← you are here
├─ todo-app.html             ← the prototype (single-file, vanilla JS)
└─ docs/
   ├─ project-brief.md       ← PM persona — problem, scope, success criteria
   ├─ component-inventory.md ← Architect persona — screens, components, flows, state
   └─ stories/
      ├─ epic-personal-todo.md
      ├─ story-01-add-todo.md
      ├─ story-02-view-todos.md
      ├─ story-03-complete-todo.md
      ├─ story-04-delete-todo.md
      ├─ story-05-empty-state.md
      ├─ story-06-loading-state.md
      ├─ story-07-error-state.md
      └─ story-08-calendar-view.md
```

## What the prototype does

Four core actions, available immediately on first load:

- **Create** a todo (type, press Enter or click Add)
- **View** the current list
- **Mark complete** by clicking the checkbox
- **Delete** by clicking the trash icon on a row

Each todo shows text, completion status, and a creation timestamp. Completed todos render as a muted, tinted card with a filled checkbox so status is clear at a glance.

Two views are available, switchable from the icon buttons in the header:

- **List view** — every todo, newest first, with relative timestamps ("3 hours ago")
- **Calendar view** — a date scrubber across 7 days centered on the selected day; the list filters to todos created on that day, and timestamps switch to clock time ("Created at 2:30 PM")

## UI states (all first-class)

| State    | When                              | Trigger for reviewers                            |
|----------|-----------------------------------|--------------------------------------------------|
| Loading  | Initial mount (~700ms simulated)  | Footer pill: **Simulate loading**                |
| Empty    | No todos exist (or none on day)   | Delete every todo, or pick an empty day          |
| Populated| One or more todos                 | Default state after initial load                 |
| Error    | Simulated fetch failure           | Footer pill: **Simulate error**                  |

The footer demo pills exist so reviewers can re-trigger each state on demand without reloading or manipulating data.

## Other polish

- **Dark mode** — respects `prefers-color-scheme`, with a manual toggle persisted to `localStorage`
- **Motion** — items animate in/out, the checkbox draws on its tick, view changes crossfade; all of it gated behind `prefers-reduced-motion: reduce`
- **Accessibility** — visible focus rings, ARIA-labelled controls, live-region announcements for add/complete/delete, keyboard support for the checkbox (Space/Enter) and input (Escape clears)
- **Responsive** — desktop and mobile layouts tested down to 320px, touch-friendly hit targets, hover-revealed delete falls back to always-visible on touch devices

## How BMAD and AI were used together

This project followed the BMAD workflow with AI playing each persona's role:

| BMAD phase | Persona      | Output                              | AI's role                                         |
|------------|--------------|-------------------------------------|---------------------------------------------------|
| Discovery  | PM           | [`project-brief.md`](docs/project-brief.md) | Distilled the PRD into problem / scope / success criteria, surfaced risks and constraints |
| Architecture | Architect  | [`component-inventory.md`](docs/component-inventory.md) | Mapped components, user flows, state model, interaction states, and the design decisions that justify each |
| Story breakdown | Scrum Master | [`docs/stories/`](docs/stories/) | One epic + eight stories, each with UI-focused acceptance criteria and per-story design decisions |
| Implementation | Dev      | [`todo-app.html`](todo-app.html)    | Built the prototype against the stories — every acceptance criterion maps to behavior in the file |
| Verification | QA         | (manual walkthrough)                | Walked each story's acceptance criteria against the running prototype before sign-off |

The artifacts were produced first, then the prototype was built against them. The structure of the HTML file's render functions (`renderList`, `renderEmpty`, `renderLoading`, `renderError`, `renderScrubber`) mirrors the switching rules in the Component Inventory. The interaction-state CSS mirrors the matrix in the inventory and the per-story design decisions.

## What I learned

### From the first BMAD pass

- **The Component Inventory was the highest-leverage artifact.** Writing it forced design decisions (hover-revealed delete on desktop vs always-on for touch, skeletons vs spinners, accent color as the single "interactive" signal) before any code existed. Once those decisions were named, the prototype became a translation exercise rather than a design exercise.
- **UI states as first-class deliverables changed the structure of the code.** Treating empty/loading/error as peers of "populated" pushed the architecture toward a single `ListSection` that branches on state, instead of overlay-style spinners and error banners bolted on top.
- **Acceptance criteria written in the user's voice are easier to verify.** Each story's AC reads as "when I do X, I should see Y" — when walking through the running app, you can literally tick them off.
- **AI is good at producing internally consistent artifacts.** Generating brief → inventory → stories in sequence means each downstream doc references the upstream one correctly.
- **The biggest risk is generating polished-looking docs that the implementation then ignores.** This was mitigated by making every story's acceptance criteria specific enough to fail. "The delete button reveals on row hover (desktop) and is always visible on touch" is a check; "the delete button is intuitive" is not.

### From the polish pass (motion, typography, dark mode, a11y)

- **"Polish" was a label hiding real spec gaps.** Dark mode, motion, and accessibility aren't decorations bolted on at the end — they're product behavior. The story acceptance criteria should have called them out from day one. The polish pass surfaced what the inventory was missing: a token system, an interaction-state matrix that includes focus-visible, and a non-negotiable reduced-motion path.
- **Design tokens paid for themselves.** Because all colors went through CSS variables, swapping to a dark theme and later to a warm-cream palette was a 30-line change rather than a rewrite. Centralising tokens before designing screens is the single highest-leverage move.
- **Reduced motion is not optional.** Building animations without a `prefers-reduced-motion` fallback means shipping a worse experience for anyone whose system is set that way. The simplest implementation — disable all transitions in the media query — is also the most defensible.

### From taking design inspiration mid-build

- **A visual reference is a forcing function for decisions you didn't know you were making.** The inspiration image used soft pastels, card-per-task layout, and a black "high-emphasis" accent. Holding the prototype up against it made obvious what wasn't quite right (a single shared container felt institutional; cool indigo felt unfriendly) — none of which I'd have articulated without the comparison.
- **Stay strict about what you don't borrow.** The inspiration had categories, avatars, time scheduling, and progress rings — all out of scope per the PRD. Pulling visual language without pulling features kept the prototype aligned with its goals while still benefiting from a clearer design direction.

### From adding the calendar view (and updating specs)

- **Spec-first doesn't mean spec-frozen.** The calendar view was originally out of scope. When it became desirable, the right move was: update the brief, update the inventory, write a new story with acceptance criteria, then implement. Not the other way around.
- **The data model decision was the actual product decision.** Choosing to filter by *creation date* rather than introduce a separate *due date* field kept the v1 architecture intact and let the view ship without expanding what a "todo" means. The story's "Design decisions" section is where that trade-off is recorded.
- **New features touch state.** Adding a view introduced `state.view` and `state.selectedDate`, plus the rule that adding a todo while viewing a past day jumps back to today. These are exactly the small behavioural rules that the spec needs to name so the prototype doesn't drift.

### Across the whole thing

- **AI accelerates the gap between design and working code — but only if the names are good.** If your design tokens are vague (`color-1`, `color-2`), so is the code. If your component names are precise (`ScrubberSection`, `DateScrubberDay`, `ListSection`), the implementation writes itself. Vague names beget vague code.

## Scope and out-of-scope

In v1:

- Four core actions (create, view, complete, delete)
- Four UI states (populated, empty, loading, error)
- Two views (list, calendar) with day-at-a-time filtering on existing creation dates
- Dark mode, motion, accessibility, responsive layout

Intentionally excluded (architecture is designed to accommodate but none are built):

- User accounts / authentication
- Backend persistence
- Task prioritisation
- Separate due-date field (distinct from creation date)
- Full month grid, multi-week scrubber, drag-to-schedule
- Filtering / sorting beyond the day-at-a-time calendar view
- Search
- Notifications or reminders
- Bulk actions
- Collaboration

See the [Project Brief](docs/project-brief.md#5-scope-out) for the rationale on each and the [Component Inventory](docs/component-inventory.md#8-future-extensibility) for how the architecture accommodates them.

## Tech

Single self-contained HTML file. Vanilla JS, no framework, no build step, no dependencies. Picked deliberately so a reviewer can read the entire prototype end-to-end in one file.
