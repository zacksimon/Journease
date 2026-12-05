# Vision

This document casts the widest view of what Journease could become. It is intentionally broader than anything we will build soon. The [product plan](product-plan.md) narrows it into phases, and anything here can be cut, reordered, or rewritten as we learn.

## The problem

Journey maps and service blueprints are usually drawn, not modeled. They live as sticky notes on a whiteboard tool, a slide, or a poster. That creates a few recurring problems:

- **They go stale.** A drawing has no connection to the research, metrics, or backlog that would keep it current, so it is accurate on the day of the workshop and drifts afterward.
- **They cannot be queried.** You cannot ask a drawing "which backstage systems support the returns flow?" or "which pain points have no owner?"
- **They do not compose.** A team's onboarding journey and another team's billing journey overlap in reality, but the two drawings share nothing.
- **They flatten variation.** Real services have many paths (new vs. returning customer, web vs. phone, happy path vs. failure), and a single left-to-right picture struggles to show more than one.
- **They are hard to reuse.** Moving a map between tools, or into a document, a ticket, or a script, usually means redrawing it.

## The idea

Journease treats a service experience as **structured data first and a picture second**.

- The smallest unit is a **node**: one thing that happens, exists, or is felt at a moment in the experience (a customer action, a touchpoint, a backstage task, a system, a pain point, a metric).
- Nodes are assigned to **flows**: named paths through the experience. A node can belong to many flows, so shared moments are modeled once, and the places where paths converge and diverge become visible.
- Everything lives in a **plain JSON document** with a published schema. The app is one editor for that document. Scripts, spreadsheets, AI agents, and other tools can be others.
- Journey maps, service blueprints, flow diagrams, and tables are **views** over the same data rather than separate artifacts.

## Who it is for

| Audience | What they need |
| --- | --- |
| Service designers and UX researchers | Build and maintain blueprints quickly, tie them to evidence, and present them well |
| Product managers | See where pain concentrates, connect opportunities to a backlog, compare current and future state |
| Operations and CX leaders | Understand which people, processes, and systems sit behind each customer moment |
| Engineers and architects | See which systems support which flows, and consume the map as data |
| Consultants and agencies | Reuse templates across clients, hand over a file the client owns |
| Workshop participants | Contribute without learning a tool |

## Principles

1. **Data first.** The JSON document is the product's center of gravity. Every feature should read from it and write to it through the same small set of operations.
2. **Open by default.** The file format is documented, versioned, and portable. Users can leave with their data at any time.
3. **One account, your data.** People sign in with Google, and their maps are stored on a server so they are available on any device and can be shared. Users can always export what they have made.
4. **Many views, one model.** A new visualization should not require new data, and new data should show up in every view that can express it.
5. **Structure without rigidity.** Sensible defaults for journey maps and blueprints, with node kinds, lanes, and properties that teams can adapt.
6. **Evidence over opinion.** Make it easy to attach the research, metrics, and artifacts that justify what the map claims.
7. **Mobile first, with a job for each screen.** Features are designed for a phone and touch before they are extended for larger screens. The phone is for capturing a journey where it happens, and larger screens are for shaping, review, and presentation.
8. **Accessible.** A map should be navigable and editable by touch alone or keyboard alone, and readable by assistive technology.

## The widest scope

The capability areas below are grouped by theme rather than priority.

### Modeling

- Nodes with a kind, title, description, tags, and custom properties
- A kind registry with defaults (customer action, touchpoint, frontstage action, backstage action, support process, system, physical evidence, pain point, opportunity, emotion, metric, decision, note) that teams can extend
- Lanes (rows) grouped into blueprint layers, with the lines of interaction, visibility, and internal interaction derived from the layers
- Phases and moments (the time axis)
- Tracked aspects: typed values recorded at every moment (emotion, channel, duration, owner, status, metrics) and shown as tracks
- Flows as ordered paths over nodes, with variants (happy path, failure path, channel-specific path) that share nodes
- Typed links between nodes (supports, triggers, depends on, causes, addresses)
- Actors and personas, with flows and lanes attributable to an actor
- States and scenarios: current state, future state, and proposals, with a visible diff between them
- Nested maps: a node that opens into a more detailed map, and maps that reference shared nodes from a library
- Multi-map workspaces with a shared vocabulary of actors, systems, and kinds

### Views

- Blueprint grid (lanes by moments), the classic service blueprint
- Journey view with an emotion curve
- Flow view: one flow in focus, or several overlaid to compare
- Graph view: free-form node and link canvas for exploring dependencies
- Table view for bulk editing, sorting, and filtering
- Outline view for keyboard and screen reader use
- Focus filters: by flow, actor, kind, tag, phase, or property
- Presentation mode that walks through a flow step by step
- Heatmaps and overlays driven by node properties (pain severity, volume, cost, satisfaction)

### Evidence and insight

- Attach quotes, links, files, and images to nodes
- Metrics on nodes, entered manually at first and fed by integrations later
- Pain points and opportunities as first-class nodes, with severity, reach, and effort
- An opportunity backlog derived from the map, with scoring and ranking
- Coverage checks ("which customer actions have no supporting process?", "which pain points have no opportunity?")
- Ownership: which team or person is accountable for a node, lane, or flow

### Collaboration

- Share links with view, comment, and edit access
- Comments and mentions anchored to nodes
- Version history, named versions, and restore
- Presence and real-time co-editing
- Workshop mode: lightweight contribution, voting, and timers
- Review workflow: propose changes to a map and merge them

### Data in and out

- Import and export the native JSON file
- Export to PNG, SVG, PDF, CSV, and Markdown
- Import from CSV and spreadsheets
- Export to and import from diagram formats such as Mermaid
- Embeddable read-only viewer for wikis and documentation
- A command line tool for validating, converting, and diffing map files
- Git-friendly storage: maps as files in a repository, reviewed through pull requests

### Integrations

- Google Drive: export maps to Drive and import from it
- Issue trackers (GitHub Issues, Jira, Linear): link opportunities to tickets and show status on the map
- Design tools (Figma, FigJam): link or push frames
- Research repositories and note tools: link evidence at the source
- Analytics and survey tools: bring metrics onto nodes
- Webhooks and a small public API surface once a backend exists

### AI assistance

Because the core is structured JSON, language models can read and write maps directly.

- Draft a map from a text description, interview transcripts, or a process document
- Suggest missing backstage and support steps for a customer action
- Summarize a flow, or explain the difference between two versions
- Cluster pain points and propose opportunities
- Answer questions about the map in natural language
- An MCP server so AI agents can query and edit maps through the same operations the app uses

### Platform

- Templates and a starter gallery (retail, SaaS onboarding, healthcare visit, support escalation)
- Theming and brand styling for exports
- Plugins: custom node kinds, views, importers, and exporters
- Offline support and installable app
- Localization
- Organization features (teams, roles, audit log) if the product grows into multi-user accounts

## What Journease is not trying to be

- **A general whiteboard.** Free-form drawing is well served elsewhere. Journease trades some freedom for structure.
- **A process automation or BPMN tool.** Maps describe an experience for understanding and decision making. They do not execute.
- **An analytics platform.** Metrics can be shown on a map, and they are sourced elsewhere.
- **A research repository.** Evidence is linked and summarized on nodes, and the source material lives in tools built for it.

## Signals that it is working

- Someone can go from a blank page to a credible first blueprint in under 15 minutes.
- Maps get edited weeks after they were created, not only on workshop day.
- People manipulate the JSON outside the app (scripts, AI tools, version control) and bring it back without friction.
- A single map answers questions for more than one discipline.
