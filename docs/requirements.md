# Product requirements: user flow and functionality

Status: draft for discussion. This document proposes how Journease should behave from the user's point of view. It sits between the [product plan](product-plan.md), which says what ships when, and the [data model](data-model.md), which says how it is stored.

Requirements are suggestions until reviewed. Each has an ID so it can be discussed, cut, or turned into an issue.

## The two outcomes that matter most

1. **Assemble quickly.** A person can get an experience out of their head and into a structured flow at roughly the speed of typing a list.
2. **Track what matters at each moment.** For every step of the experience, the person can record a consistent set of aspects (how the customer feels, which channel, how long it takes, who owns it, how well it works) and see those aspects across the whole flow at a glance.

Everything else in this document supports one of these two.

Both outcomes have to hold on a phone. Journease is designed **mobile first**: each feature is designed for a small touch screen before it is extended for larger screens, so the phone experience is a full one and not a cut-down viewer.

The two form factors have different jobs. **The phone is for capture**: getting a journey down while observing it, walking through it, or talking to someone about it. **Larger screens are for shaping, review, and presentation**: seeing the whole experience, restructuring it, comparing flows, and showing it to others. Everything remains possible on both, and each is optimized for its job.

## What we borrow from existing practice

Journey maps and service blueprints have settled conventions. Journease should feel familiar to people who know them, and it should guide people who do not.

**From journey maps**

| Convention | What it becomes in Journease |
| --- | --- |
| A persona and a scenario with a goal | Map setup: an actor, a scenario, and the customer's goal and expectations |
| Phases across the top | Phases grouping moments |
| Actions, thoughts, and feelings per step | A customer action per moment, plus tracked aspects for thoughts and emotion |
| The emotion curve | A score tracked per moment and drawn as a line |
| Touchpoints and channels | A tracked aspect with a fixed list of channels |
| Pain points and opportunities | Cards placed at the moment they relate to |
| Moments of truth | A flag on a moment that marks it as decisive |
| Ownership and metrics | Tracked aspects for owner and for measured values |

**From service blueprints**

| Convention | What it becomes in Journease |
| --- | --- |
| Physical and digital evidence | A lane above the customer's actions |
| Customer actions | The backbone lane, where flows are assembled |
| Frontstage actions (visible staff and interfaces) | A lane below the line of interaction |
| Backstage actions | A lane below the line of visibility |
| Support processes and systems | A lane below the line of internal interaction |
| Lines of interaction, visibility, and internal interaction | Drawn automatically between layers |
| Vertical arrows showing what supports what | Links between cards in the same or nearby moments |
| Time, policy, and regulation rows | Tracked aspects for duration and for constraints |

**Where the conventions fall short, and what we add**

- Maps usually show one path. Journease supports several flows over shared steps.
- Rows of sticky notes cannot be summed or charted. Tracked aspects are typed, so they can be.
- Maps rarely say how much is known versus assumed. Journease can track confidence per moment.
- Maps go stale. Journease can track a status per moment and show what changed.

## Vocabulary

- **Map**: one experience being described.
- **Flow**: one named path through the experience, for one actor (for example "First order, in the app").
- **Phase**: a large stage of the experience.
- **Moment**: one step in time, shown as a column.
- **Card**: a piece of content placed at a moment in a lane (stored as a node).
- **Lane**: a row. A **card lane** holds cards. A **track** holds one typed value per moment.
- **Aspect**: something tracked at each moment. Each aspect is shown as a track.
- **Backbone**: the lane of customer actions that a flow is assembled along.

## End-to-end user flow

This is the journey of a person using Journease, from arrival to an up-to-date map.

| Step | What the user does | What Journease does |
| --- | --- | --- |
| 1. Arrive | Opens the app | Shows the library. From Phase 2, asks for Google sign-in first, with a sample map visible beforehand. |
| 2. Start | Chooses "New map" and a starting point: journey map, service blueprint, or blank | Creates the map with matching lanes and a default set of tracked aspects |
| 3. Frame | Names the map, and optionally adds the actor, scenario, and goal | Shows these in the map header. All are skippable and editable later. |
| 4. Assemble | Types the steps of the experience one after another, or captures them live on a phone as they happen | Creates a moment and a customer action for each, in order, in the active flow. In capture mode, also records timing, notes, and marks. |
| 5. Shape | Groups moments into phases, reorders, inserts, and removes steps | Keeps flows and tracked values attached to their moments as things move |
| 6. Layer | Adds what happens around each step: frontstage, backstage, systems, evidence | Places cards in the right lane and moment, and draws the blueprint lines |
| 7. Track | Fills in aspects for each moment: emotion, channel, duration, owner, status | Draws each aspect as a track across the map |
| 8. Branch | Adds a variant flow that shares some steps and differs in others | Shows where flows overlap and where they split |
| 9. Annotate | Adds pain points, opportunities, and questions | Places them at their moments and counts them |
| 10. Review | On a larger screen, sorts raw captures, switches focus between flows, turns tracks on and off, reads the summary | Highlights lows, gaps, and hotspots |
| 11. Share | Presents a flow, exports an image or file, or (Phase 2) shares the map | Produces output that matches the screen |
| 12. Maintain | Returns to update statuses, values, and steps as the service changes | Shows what changed since last time (later phase) |

A first-time user should be able to complete steps 2 to 7 for a ten-step experience in about ten minutes, on a phone or on a laptop.

## Functional requirements

Priority uses **Must**, **Should**, and **Could**. Phase refers to the [roadmap](product-plan.md#roadmap).

### A. Library and map setup

| ID | Requirement | Priority | Phase |
| --- | --- | --- | --- |
| LIB-1 | The user can see all their maps, with title, last edited time, and a small preview | Must | 1 |
| LIB-2 | The user can create, rename, duplicate, and delete a map. Delete asks for confirmation and can be undone for a short time. | Must | 1 |
| LIB-3 | A new map starts from a choice of journey map, service blueprint, or blank. The choice only sets starting lanes and tracks, and the user can change them at any time. | Must | 1 |
| LIB-4 | A worked example map is available to open and explore | Should | 1 |
| LIB-5 | Map framing fields: title, description, actor, scenario, customer goal. Only the title is required. | Should | 1 |
| LIB-6 | During setup, the user picks which aspects to track from a short suggested list, with sensible defaults preselected | Should | 1 |
| LIB-7 | The user can save any map as a personal template | Could | 3 |
| LIB-8 | The user can search and sort the library | Could | 2 |

### Mobile-first layout

A wide grid does not fit a phone, so the same map is shown in two layouts. They are two presentations of one map, and the user can do the core work in either.

- **Step layout (small screens, and available everywhere).** The active flow is a vertical list of steps grouped by phase. Opening a step shows that moment as a single scrolling page: its customer action, its tracked aspects as a form, and its cards grouped by lane. Swiping left or right moves to the previous or next moment.
- **Grid layout (larger screens, and available on phones in landscape or by choice).** The full lanes-by-moments view, for seeing the whole experience at once.

| ID | Requirement | Priority | Phase |
| --- | --- | --- | --- |
| MOB-1 | Every Must requirement in sections A to E can be completed on a phone-sized screen (360 pixels wide) with touch alone | Must | 1 |
| MOB-2 | **Step list.** On small screens the default view of a map is the active flow as a vertical list of steps under phase headings, with a compact summary of each step's tracked values | Must | 1 |
| MOB-3 | **Add at the bottom.** A persistent "add step" field sits within thumb reach. The on-screen keyboard's Enter or Next key adds the step and keeps the field focused, so steps can be entered one after another. | Must | 1 |
| MOB-4 | **Moment page.** Tapping a step opens its moment as one page with everything about it, and swiping moves between moments in flow order | Must | 1 |
| MOB-5 | **Touch-sized value entry.** Tracked aspects are set with controls suited to touch: tappable faces or a stepper for scores, chips for choices and status, a duration picker, a toggle for flags | Must | 1 |
| MOB-6 | **Reorder by touch.** Steps are reordered with a drag handle after a long press, and every drag has a menu alternative ("move up", "move to phase") | Must | 1 |
| MOB-7 | **No hover.** Nothing depends on hovering. Every action is reachable by tap, through visible controls or a per-item menu. | Must | 1 |
| MOB-8 | **Touch targets** are at least 44 by 44 points, with primary actions in the lower half of the screen | Must | 1 |
| MOB-9 | **Flow switcher.** The active flow is shown in the header and changed from a sheet that lists all flows | Must | 1 |
| MOB-10 | **Overview on a phone.** A zoomed-out, pannable view of the whole map is available, with pinch to zoom, and tapping a moment opens its page. It is for orientation, and detailed review is designed for larger screens. | Could | 1 |
| MOB-11 | **Tracks as strips.** On small screens a track can be viewed on its own as a horizontal strip across all moments (the emotion line, the channel sequence), which scrolls sideways | Should | 1 |
| MOB-12 | **Adaptive, not separate.** Layout follows the available width, so tablets, split screens, and rotated phones get an appropriate layout without a separate app | Must | 1 |
| MOB-13 | **Paste and share.** Pasting a list of steps works from the mobile clipboard, and exports go through the device's share sheet | Should | 2 |
| MOB-14 | **Installable and tolerant of poor connections.** The app can be added to the home screen, opens quickly, and keeps working with no connection, syncing when it returns. Field capture cannot depend on signal. | Must | 2 |
| MOB-15 | Moved to the capture requirements below (CAP-6 and CAP-7) | | |

### Capture in the field

Capture is the main job of the phone. The situation: the user is observing a service, walking through it themselves, or interviewing someone, with one hand and partial attention. The requirements favor speed and forgiveness over structure, and they leave tidying up for later on a larger screen.

| ID | Requirement | Priority | Phase |
| --- | --- | --- | --- |
| CAP-1 | **Capture mode.** A focused mode for recording a journey as it happens: the current step fills the screen, with one large action to move to the next step | Must | 1 |
| CAP-2 | **One-handed, low attention.** In capture mode, the primary actions (next step, add note, set emotion) are reachable with a thumb and usable at a glance | Must | 1 |
| CAP-3 | **Timing for free.** Capture mode records when each step starts. Duration and wait values are filled in from those times, and the user can correct them later. | Should | 1 |
| CAP-4 | **Quick notes.** A note can be added to the current step in one tap and typed or dictated with the device keyboard. Notes are kept as raw captures on the moment until sorted. | Must | 1 |
| CAP-5 | **Quick marks.** One-tap marks on the current step for the most common observations: emotion, pain point, quote, question, moment of truth | Must | 1 |
| CAP-6 | **Photos.** A photo can be taken or chosen and attached to the current step, for evidence such as signage, screens, forms, and queues | Must | 2 |
| CAP-7 | **Voice notes.** A voice recording can be attached to the current step | Should | 2 |
| CAP-8 | **Name it later.** A step can be created without a title (it gets a time-based placeholder), so the user never has to stop to think of a name | Must | 1 |
| CAP-9 | **Go back without losing place.** The user can jump to an earlier step to add something and return to the current one | Should | 1 |
| CAP-10 | **Unplaced captures.** A note or photo can be captured without choosing a step. It goes to an inbox for the map and can be placed later. | Should | 2 |
| CAP-11 | **Sort on a larger screen.** Raw captures appear on each moment and in the inbox, where they can be turned into cards (pain point, quote, evidence), moved, or discarded | Must | 1 |
| CAP-12 | **Captured versus refined.** Moments and values that came from capture and have not been reviewed are marked, so the user can see what still needs tidying | Should | 1 |
| CAP-13 | **Transcription.** Voice notes are transcribed, and the text is searchable and can be turned into cards | Could | 4 |
| CAP-14 | **Privacy prompt.** Before the first photo or recording, the app reminds the user that they are responsible for consent, and media can be deleted permanently | Must | 2 |

Photos and voice notes are placed in Phase 2 because they need file storage on the backend. Phase 1 capture covers steps, timing, notes, and marks.

### B. Rapid flow assembly

This is the part that has to feel fast.

| ID | Requirement | Priority | Phase |
| --- | --- | --- | --- |
| ASM-1 | **Type and continue.** With a customer action selected, pressing Enter creates the next moment with a new customer action, adds it to the active flow, and places the cursor in it. A ten-step flow can be entered without touching the mouse. | Must | 1 |
| ASM-2 | **Paste a list.** Pasting several lines of text into the backbone creates one step per line, in order | Must | 1 |
| ASM-3 | **Insert anywhere.** The user can insert a step before or after any moment, by keyboard and by a control that appears between columns | Must | 1 |
| ASM-4 | **Reorder.** The user can move a moment left or right, by drag and by keyboard. Its cards and tracked values move with it. | Must | 1 |
| ASM-5 | **Move down the column.** From any cell, the user can move to the cell below or above and start typing to create a card there | Must | 1 |
| ASM-6 | **Inline editing.** Card titles are edited in place. No dialog is needed to create or name a card. | Must | 1 |
| ASM-7 | **Undo and redo** for every change, with standard shortcuts | Must | 1 |
| ASM-8 | **Group into phases.** The user can select a run of moments and group them into a phase, split a phase, and rename it | Must | 1 |
| ASM-9 | **Duplicate.** The user can duplicate a card, a moment with its contents, or a run of moments | Should | 1 |
| ASM-10 | **Multi-select and bulk actions.** Select several cards or moments to move, delete, tag, or set a value on all of them | Should | 1 |
| ASM-11 | **Step list on every screen.** The step list that is the default on phones (MOB-2) is also available as a side panel on larger screens. Editing the list edits the map, which gives a writing-first way to assemble. | Should | 1 |
| ASM-12 | **Command menu.** A searchable menu of every action, opened with a keyboard shortcut | Should | 1 |
| ASM-13 | **Reuse an existing step.** When adding a step to a flow, typing offers matching existing steps, so shared moments are reused, not duplicated | Should | 1 |
| ASM-14 | **Paste a table.** Pasting rows and columns from a spreadsheet fills cells across lanes and moments | Could | 3 |
| ASM-15 | **Draft from a description.** The user describes the experience in a paragraph, and an AI assistant proposes the steps for review | Could | 4 |

### C. Flows and variants

| ID | Requirement | Priority | Phase |
| --- | --- | --- | --- |
| FLOW-1 | A map has at least one flow. The first is created with the map. | Must | 1 |
| FLOW-2 | The user can create, rename, recolor, reorder, and delete flows. Deleting a flow does not delete its steps. | Must | 1 |
| FLOW-3 | One flow is "active" at a time. New steps are added to the active flow. | Must | 1 |
| FLOW-4 | The user can add an existing card to a flow, remove it from a flow, and change its position in the path | Must | 1 |
| FLOW-5 | **Focus.** Selecting a flow highlights its path and dims everything that is not part of it | Must | 1 |
| FLOW-6 | **Branch from here.** From any step, the user can start a variant: a new flow that shares the steps up to that point and continues separately | Should | 1 |
| FLOW-7 | Each card shows which flows pass through it, as small colored markers | Should | 1 |
| FLOW-8 | **Compare.** Two or more flows can be shown together, with shared steps and divergences easy to tell apart | Should | 3 |
| FLOW-9 | A flow can belong to an actor, so customer flows and staff flows can be told apart and filtered | Should | 3 |
| FLOW-10 | A flow can return to an earlier step (a loop), and the path is drawn clearly when it does | Could | 3 |
| FLOW-11 | A branch can carry a short condition label ("if payment fails") | Could | 3 |

### D. Lanes, layers, and cards

| ID | Requirement | Priority | Phase |
| --- | --- | --- | --- |
| LANE-1 | The user can add, rename, reorder, hide, and remove lanes. Removing a lane keeps its cards in a holding tray. | Must | 1 |
| LANE-2 | Each lane belongs to a blueprint layer (evidence, customer, frontstage, backstage, support, insight), and the three blueprint lines are drawn between layers automatically | Must | 1 |
| LANE-3 | A cell can hold more than one card | Must | 1 |
| LANE-4 | A card has a kind, a title, an optional longer description, and tags. The lane sets the default kind, so the user rarely chooses one. | Must | 1 |
| LANE-5 | A detail panel shows everything about the selected card and can be kept open while moving around | Must | 1 |
| LANE-6 | Cards can be dragged between cells, and moved by keyboard | Must | 1 |
| LANE-7 | Lanes can be collapsed to a thin summary row to save space | Should | 1 |
| LANE-8 | **Supports links.** The user can connect a card to the card it supports (for example a system to the staff action that depends on it), and the connection is drawn | Should | 3 |
| LANE-9 | A card can span several moments (a long-running backstage process) | Could | 3 |
| LANE-10 | The user can define their own card kinds with their own fields | Could | 3 |

### E. Tracking aspects of each moment

This is the second core outcome. An **aspect** is a named, typed thing recorded at each moment. Each aspect appears as a track: a row with one value per moment, drawn in a way that suits its type.

| ID | Requirement | Priority | Phase |
| --- | --- | --- | --- |
| TRK-1 | The user can add a track from a list of built-in aspects (see the catalog below), and remove, rename, reorder, or hide it | Must | 1 |
| TRK-2 | **Fast entry along a track.** The user can move along a track with the arrow or Tab keys and set each value with one or two keystrokes (for example typing a number for a score, or the first letter of a choice) | Must | 1 |
| TRK-3 | Each track is drawn according to its type: a line for scores, chips for choices, bars for durations, numbers with units for measures, short text for notes | Must | 1 |
| TRK-4 | A value can carry a short note explaining it (why the emotion is low at this step) | Must | 1 |
| TRK-5 | Empty values are visibly empty, so gaps in what has been tracked are easy to spot | Must | 1 |
| TRK-6 | Tracked values belong to their moment and move with it | Must | 1 |
| TRK-7 | **Moment view.** Selecting a moment opens everything at that moment in one place: its cards in every lane and all its tracked values, editable as a form. It is a full page on phones (MOB-4) and a side panel on larger screens. | Must | 1 |
| TRK-8 | **Per-flow values.** Where flows differ in the same moment (the phone path feels worse than the app path), a tracked value can be set for a specific flow, and the track follows the focused flow | Should | 3 |
| TRK-9 | **Custom aspects.** The user can define their own aspect by choosing a name, a type, and its options or range | Should | 3 |
| TRK-10 | **Targets and thresholds.** A numeric aspect can have a target, and values are marked as meeting or missing it | Should | 3 |
| TRK-11 | **Roll-ups.** Phases and the whole map show summaries per track: total and longest duration, lowest emotion point, count by status, count by channel | Should | 3 |
| TRK-12 | **Overlays.** Any aspect can be used to tint the columns of the map, turning it into a heat map of that aspect | Should | 3 |
| TRK-13 | Fields on cards work the same way as aspects (same types, same editors), so a pain point's severity and a moment's emotion score feel alike to use | Should | 3 |
| TRK-14 | Values can be brought in from a spreadsheet or CSV, matched by moment | Could | 3 |
| TRK-15 | Numeric aspects keep a history of values over time, so a metric's trend at a moment can be seen | Could | 4 |

#### Aspect types

| Type | Entry | Drawn as |
| --- | --- | --- |
| Score | A number in a small range, such as -2 to +2 or 1 to 5 | A line across moments, with points |
| Choice | One or several from a fixed list | Colored chips or icons |
| Duration | A length of time, such as 5 min or 2 days | Bars to scale, with a total |
| Number | A number with a unit, such as %, count, or currency | The value, with an optional bar or target mark |
| Status | One of a short ordered list | A colored dot or band |
| Person or team | A name from the map's actors | A label or avatar |
| Flag | On or off | A marker on the moment header |
| Text | A short free note | Text in the cell |

#### Suggested catalog of built-in aspects

The first group is recommended as on by default for new maps. The rest are available to add.

| Aspect | Type | Why track it | Default for |
| --- | --- | --- | --- |
| Emotion | Score, -2 to +2 | The emotional arc is the most recognized part of a journey map | Journey map, blueprint |
| Channel or touchpoint | Choice: web, app, email, phone, chat, in person, post, other | Shows where the experience happens and where it switches channel | Journey map, blueprint |
| Customer thought or quote | Text | Keeps the customer's voice attached to the step | Journey map |
| Duration | Duration | Shows where time goes, including waits | Blueprint |
| Owner | Person or team | Makes accountability visible, and unowned steps obvious | Blueprint |
| Status | Status: working, needs attention, broken, unknown | A simple health reading for each step that is quick to keep current | Both, optional |
| Moment of truth | Flag | Marks the steps that decide the outcome | Optional |
| Wait before this step | Duration | Separates waiting from doing | Optional |
| Customer goal or expectation | Text | What the customer wants at this point | Optional |
| Confidence | Status: assumed, some evidence, validated | Shows how much of the map is researched versus guessed | Optional |
| Importance to customer | Score, 1 to 5 | With emotion, shows where it is worth investing | Optional |
| Effort for customer | Score, 1 to 5 | A common service measure | Optional |
| Satisfaction or other metric | Number with unit and target | Ties the map to measured performance | Optional |
| Volume or drop-off | Number or % | Shows how many people reach and leave each step | Optional |
| Cost to serve | Number, currency | Supports business cases | Optional |
| Policy or constraint | Text | Records rules that shape the step | Optional |

Pain points, opportunities, and open questions are cards, not tracks, because a moment can have several of each and each one needs its own detail (severity, impact, effort, owner). They get their own lanes in both starting templates.

### F. Reviewing and making sense of the map

| ID | Requirement | Priority | Phase |
| --- | --- | --- | --- |
| VIEW-1 | The main view is a grid: moments as columns under their phases, card lanes and tracks as rows, with frozen headers while scrolling | Must | 1 |
| VIEW-2 | Zoom, pan, and "fit to screen" | Must | 1 |
| VIEW-3 | The user can show and hide lanes and tracks without deleting them | Must | 1 |
| VIEW-4 | **Journey mode and blueprint mode** are presets of which lanes and tracks are visible, over the same map | Should | 1 |
| VIEW-5 | **Summary panel.** Counts of steps, pain points, and opportunities per phase, the lowest emotion points, total duration, steps with no owner, and moments with nothing tracked | Should | 3 |
| VIEW-6 | **Gap checks.** Prompts such as "customer actions with nothing supporting them" and "pain points with no opportunity" | Should | 3 |
| VIEW-7 | Filter by flow, actor, tag, card kind, or tracked value | Should | 3 |
| VIEW-8 | Saved views: a named combination of visible lanes, tracks, focus, and filters | Should | 3 |
| VIEW-9 | Table view of all cards and of all moments with their tracked values, for bulk editing and sorting | Should | 3 |
| VIEW-10 | Graph view of cards and their links | Could | 3 |
| VIEW-11 | Search within a map | Should | 1 |

### G. Presenting, exporting, and sharing

| ID | Requirement | Priority | Phase |
| --- | --- | --- | --- |
| OUT-1 | Export and import the map as a `.journease.json` file | Must | 1 |
| OUT-2 | Export the current view as PNG, SVG, and PDF, matching what is on screen, with the map title and a legend | Must | 2 |
| OUT-3 | **Presentation mode.** Step through the focused flow one moment at a time, showing that moment's cards, tracked values, and attached photos. Designed for laptops, external displays, and screen sharing. | Should | 2 |
| OUT-4 | Share a map with another Google account, with view or edit access | Must | 2 |
| OUT-5 | Export moments and tracked values as CSV, and the map as a Markdown outline | Should | 3 |
| OUT-6 | A read-only link or embed for stakeholders | Could | 4 |

### H. Keeping the map current

| ID | Requirement | Priority | Phase |
| --- | --- | --- | --- |
| KEEP-1 | Every change is saved automatically, and the user can see that it has been saved | Must | 1 |
| KEEP-2 | Each map shows when it was last edited, and (Phase 2) by whom | Must | 1 |
| KEEP-3 | Named versions that can be viewed and restored | Should | 4 |
| KEEP-4 | Current state and future state as two versions of a map, with differences highlighted | Should | 3 |
| KEEP-5 | Comments on cards and moments | Should | 4 |
| KEEP-6 | Opportunities can link to an issue in a tracker and show its status | Could | 4 |

### I. Accounts

| ID | Requirement | Priority | Phase |
| --- | --- | --- | --- |
| ACC-1 | Sign in with Google is required to use the app | Must | 2 |
| ACC-2 | A sample map can be explored before signing in | Should | 2 |
| ACC-3 | Maps made locally in Phase 1 can be imported into the account | Must | 2 |
| ACC-4 | The user can sign out, export all their maps, and delete their account and data | Must | 2 |

## Experience qualities

| ID | Requirement |
| --- | --- |
| UX-1 | **Speed.** Creating a step, moving between moments, and setting a tracked value respond without perceptible delay on a map of 500 cards, on a mid-range phone as well as a laptop |
| UX-2 | **Complete by touch and by keyboard.** Everything in sections A to E can be done with touch alone, and with a keyboard alone. On larger screens, shortcuts are discoverable in the interface. |
| UX-3 | **Nothing is lost.** Deleting structure (a lane, a moment, a flow) never silently deletes content, and every action can be undone |
| UX-4 | **Progressive.** A new map shows few lanes and tracks. More structure is offered as the map grows, not demanded up front. |
| UX-5 | **Readable when shared.** A map exported or presented is understandable by someone who has never used Journease, with a legend for tracks and flows |
| UX-6 | **Accessible.** Color is never the only carrier of meaning (status, flows, and scores also use shape, label, or position), and the grid works with a screen reader |
| UX-7 | **Mobile first.** Each feature is designed for a phone first and then extended for wider screens. A feature is not complete until it works at 360 pixels wide. Wider screens add density and overview, and they do not hold exclusive core features. |

## Acceptance scenarios

These describe the product working as intended, and they can become end-to-end tests.

**1. Ten steps in two minutes (Phase 1)**
Starting from a new journey map, the user types ten step names, pressing Enter after each. Ten moments exist in order, each with a customer action, all in the default flow. On a laptop, the user never used the pointer.

**2. Tracking a flow (Phase 1)**
With the ten steps in place, on a laptop, the user moves to the emotion track and enters a score for each moment using number keys, then moves to the channel track and sets each with a letter key. The emotion line and the channel chips are visible across the map. One moment is left without a channel and is visibly empty.

**3. Turning a journey into a blueprint (Phase 1)**
The user switches to blueprint mode, and frontstage, backstage, and support lanes appear with the three lines between layers. They add a staff action and a system under the fourth step. Switching back to journey mode hides those lanes without losing them.

**4. A variant path (Phase 1)**
At step six the user chooses "branch from here", names the variant "Payment fails", and adds three steps. Focusing the variant highlights steps one to six and the three new steps. Focusing the original highlights the original ten.

**5. Restructuring without loss (Phase 1)**
The user moves step eight to position three and groups steps one to four into a phase called "Discover". The flow order, cards, and tracked values all follow their moments. Undo restores the previous arrangement exactly.

**6. Finding the problem (Phase 3)**
The user turns on the emotion overlay and opens the summary. The two lowest moments are named, one of them has three pain points and no owner, and the gap check lists it.

**7. Mapping on a phone (Phase 1)**
On a phone, the user creates a new journey map and adds eight steps from the bottom field, pressing the keyboard's Next key after each. They open the third step, set its emotion by tapping a face and its channel by tapping a chip, and swipe to the fourth step to do the same. They long-press the last step and drag it to second place. They open the overview, pinch out to see the whole flow with its emotion line, and tap a moment to return to its page. No step required a hover, a right-click, or a physical keyboard.

**8. Capturing a visit (Phase 1)**
Standing in a shop with a phone, the user starts capture mode on a new map and taps "next step" as each thing happens, without naming any step. At the third step they tap the pain point mark and dictate a short note. At the fifth they set the emotion to low. Afterward, on a laptop, the map shows seven steps with durations taken from the capture times, the note and marks on their moments, and all seven flagged as not yet reviewed. The user names the steps, turns the note into a pain point card, and groups the steps into phases.

## Out of scope for these requirements

- Native iOS and Android apps. The mobile experience is the web app.

- Free-form drawing, shapes, and connectors unrelated to the model
- Executable process modeling
- Storing research material itself (transcripts, recordings)
- Live data feeds into metrics (a later integration topic)

## Questions for discussion

1. **Which aspects matter most to you?** The catalog proposes emotion, channel, thought or quote, duration, owner, and status as the first set. If there are specific things you want to track at each moment, they should lead this list.
2. **Is tracking per moment, or per step within a flow?** The proposal is per moment by default, with per-flow values added in Phase 3 for maps where paths feel different at the same point. If your maps usually have several flows that differ a lot, this should come earlier.
3. **How much of the blueprint structure should be visible at the start?** The proposal starts simple (customer actions and a few tracks) and reveals layers on demand. The alternative is to show the full blueprint skeleton from the first screen.
4. **Is "status" a core idea?** Tracking how well each moment works today turns the map into something closer to a living service health view. It could be central to the product or a minor option.
5. **Should measured values change over time?** Keeping a history of a metric per moment (TRK-15) is a significant step toward a monitoring tool, and it is placed late for that reason.
6. **What does a capture session usually look like for you?** The proposal assumes live capture of a journey as it happens (observation, a walkthrough, an interview). If capture is more often after the fact, from memory or notes, then capture mode matters less and fast list entry (MOB-3) matters more.
