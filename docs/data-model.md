# Data model

The map document is the center of Journease. This is a draft of schema version 1. It will be refined in Phase 0 by rebuilding real blueprints as fixtures, and the JSON Schema generated from the `core` package becomes the authority once it exists.

## Design goals

- **Easy to manipulate.** A script or a person with a text editor should be able to add a node or reorder a flow without understanding the whole file.
- **Normalized.** Each entity is stored once, keyed by ID. Relationships are ID references. Order is held in explicit arrays.
- **Meaning separate from presentation.** What happens, when, and to whom lives in the entities. Zoom, free-form positions, and filters live in views.
- **Diffable and mergeable.** Stable IDs and keyed collections produce small, readable diffs in version control and make patch-based sync practical.
- **Extensible without forking the schema.** Custom node kinds and custom properties are data, not schema changes.
- **Versioned.** Every document states its schema version, and older documents are migrated forward when opened.

## Shape of a document

One map is one JSON file, saved as `<name>.journease.json`.

```json
{
  "$schema": "https://zacksimon.github.io/Journease/schema/v1.json",
  "schemaVersion": 1,
  "id": "map_8f3k2n",
  "meta": {
    "title": "Cafe order ahead",
    "description": "Ordering a drink in the app and collecting it in store.",
    "createdAt": "2026-12-05T10:00:00Z",
    "updatedAt": "2026-12-05T10:42:00Z",
    "tags": ["retail", "mobile"]
  },

  "actors": {
    "actor_customer": { "name": "Customer", "type": "customer" },
    "actor_barista": { "name": "Barista", "type": "staff" }
  },

  "kinds": {
    "customer-action": { "label": "Customer action", "builtIn": true },
    "frontstage-action": { "label": "Frontstage action", "builtIn": true },
    "backstage-action": { "label": "Backstage action", "builtIn": true },
    "system": { "label": "System", "builtIn": true },
    "pain-point": { "label": "Pain point", "builtIn": true,
      "properties": { "severity": { "type": "number", "min": 1, "max": 5 } } }
  },

  "lanes": {
    "lane_customer": { "name": "Customer actions", "layer": "customer", "actorId": "actor_customer" },
    "lane_front": { "name": "Staff, visible", "layer": "frontstage", "actorId": "actor_barista" },
    "lane_back": { "name": "Staff, behind the scenes", "layer": "backstage" },
    "lane_systems": { "name": "Systems", "layer": "support" },
    "lane_pain": { "name": "Pain points", "layer": "insight" },
    "lane_emotion": { "name": "Emotion", "layer": "customer", "type": "track", "aspectId": "aspect_emotion" },
    "lane_channel": { "name": "Channel", "layer": "evidence", "type": "track", "aspectId": "aspect_channel" },
    "lane_duration": { "name": "Duration", "layer": "insight", "type": "track", "aspectId": "aspect_duration" }
  },
  "laneOrder": ["lane_channel", "lane_customer", "lane_emotion", "lane_front", "lane_back",
                "lane_systems", "lane_pain", "lane_duration"],

  "phases": {
    "phase_order": { "name": "Order", "momentIds": ["moment_browse", "moment_pay"] },
    "phase_collect": { "name": "Collect", "momentIds": ["moment_arrive", "moment_pickup"] }
  },
  "phaseOrder": ["phase_order", "phase_collect"],

  "aspects": {
    "aspect_emotion": { "name": "Emotion", "type": "score", "min": -2, "max": 2 },
    "aspect_channel": { "name": "Channel", "type": "choice",
      "options": ["app", "in-person", "email", "phone"] },
    "aspect_duration": { "name": "Duration", "type": "duration" }
  },

  "moments": {
    "moment_browse": { "name": "Choose a drink",
      "values": { "aspect_emotion": 1, "aspect_channel": "app", "aspect_duration": "PT2M" } },
    "moment_pay": { "name": "Pay",
      "values": { "aspect_emotion": 0, "aspect_channel": "app", "aspect_duration": "PT30S" } },
    "moment_arrive": { "name": "Arrive",
      "values": {
        "aspect_emotion": { "value": -1, "note": "No sign of whether the order is ready" },
        "aspect_channel": "in-person", "aspect_duration": "PT4M" } },
    "moment_pickup": { "name": "Pick up",
      "values": { "aspect_emotion": 2, "aspect_channel": "in-person" } }
  },

  "nodes": {
    "node_browse": { "kind": "customer-action", "title": "Browse the menu in the app",
      "laneId": "lane_customer", "momentId": "moment_browse" },
    "node_pay": { "kind": "customer-action", "title": "Pay in the app",
      "laneId": "lane_customer", "momentId": "moment_pay" },
    "node_payments": { "kind": "system", "title": "Payment provider",
      "laneId": "lane_systems", "momentId": "moment_pay" },
    "node_make": { "kind": "backstage-action", "title": "Make the drink",
      "laneId": "lane_back", "momentId": "moment_arrive" },
    "node_handoff": { "kind": "frontstage-action", "title": "Call the name and hand over the drink",
      "laneId": "lane_front", "momentId": "moment_pickup" },
    "node_collect": { "kind": "customer-action", "title": "Collect the drink",
      "laneId": "lane_customer", "momentId": "moment_pickup" },
    "node_wait": { "kind": "pain-point", "title": "Unsure whether the order is ready",
      "laneId": "lane_pain", "momentId": "moment_arrive",
      "props": { "severity": 4 }, "tags": ["waiting"] }
  },

  "flows": {
    "flow_happy": {
      "name": "Order ahead, happy path",
      "actorId": "actor_customer",
      "color": "#2f7d6d",
      "path": ["node_browse", "node_pay", "node_collect"]
    },
    "flow_barista": {
      "name": "Barista fulfilment",
      "actorId": "actor_barista",
      "path": ["node_make", "node_handoff"]
    }
  },

  "links": {
    "link_1": { "from": "node_payments", "to": "node_pay", "kind": "supports" },
    "link_2": { "from": "node_make", "to": "node_handoff", "kind": "triggers" },
    "link_3": { "from": "node_handoff", "to": "node_collect", "kind": "supports" }
  },

  "views": {
    "view_blueprint": { "name": "Blueprint", "type": "grid" },
    "view_customer": { "name": "Customer flow", "type": "grid",
      "filter": { "flowIds": ["flow_happy"] } }
  }
}
```

## Entities

### Map

The root object. `schemaVersion` is an integer that increases only when the shape changes in a way that needs a migration. `meta` holds descriptive fields that do not affect the model.

### Node

The atomic unit. Required fields are `kind` and `title`.

| Field | Purpose |
| --- | --- |
| `kind` | Key into `kinds` |
| `title` | Short label shown on the map |
| `body` | Longer description (plain text or Markdown) |
| `laneId` | The row the node belongs to |
| `momentId` | The column the node belongs to |
| `props` | Custom properties, validated against the kind's `properties` definition when one exists |
| `tags` | Free-form labels |
| `evidence` | List of attachments: quotes, links, files, and references to captured media |
| `ownerId` | Accountable actor or team (Phase 3) |

A node's place in time and in the blueprint layers (`momentId`, `laneId`) is part of its meaning, so it is stored on the node. Several nodes may share the same lane and moment, and they stack within that cell. A node may omit both, in which case it is "unplaced" and appears in a holding tray on the grid and normally in the graph and table views.

### Kind

A registry of node types. Built-in kinds ship with every new map, and teams can add their own. A kind can define a default lane layer, an icon and color, and typed `properties`. Because kinds are data in the document, a file is self-describing and remains readable by a tool that has never seen a team's custom kinds.

### Lane

A row. `layer` places the lane in the blueprint structure:

| Layer | Typical lanes |
| --- | --- |
| `evidence` | Physical and digital evidence, touchpoints |
| `customer` | Customer actions, thoughts, feelings |
| `frontstage` | Visible staff actions and interfaces |
| `backstage` | Staff actions the customer does not see |
| `support` | Systems, partners, policies |
| `insight` | Pain points, opportunities, metrics |
| `custom` | Anything else |

A lane has a `type`. The default, `cards`, holds nodes. A `track` lane shows one aspect, named by `aspectId`, as one value per moment, and holds no nodes.

The classic blueprint lines are derived rather than stored. The line of interaction sits between `customer` and `frontstage`, the line of visibility between `frontstage` and `backstage`, and the line of internal interaction between `backstage` and `support`. A plain journey map is a document that only uses `customer` and `insight` lanes.

### Phase and moment

The time axis has two levels. `phaseOrder` orders the phases, and each phase holds an ordered `momentIds` array. A moment is one column of the grid. Inserting a step in the experience means inserting one ID into one array, and no node needs to change.

### Aspect and tracked values

An aspect is something recorded at every moment: emotion, channel, duration, owner, status. The [requirements](requirements.md#e-tracking-aspects-of-each-moment) describe the behavior and the suggested catalog.

- `aspects` defines each one: a name, a `type` (`score`, `choice`, `duration`, `number`, `status`, `person`, `flag`, `text`), and type-specific settings such as a range, options, a unit, or a target.
- Each moment stores its readings in `values`, keyed by aspect ID. A reading is either the bare value or an object with `value` and `note`.
- Durations use ISO 8601 form (`PT4M`, `P2D`), so they can be summed.
- A missing key means "not tracked yet", which views show as an empty cell.
- A `track` lane is what places an aspect on the grid. Removing the lane hides the aspect without discarding its values.

Reading the emotion at a moment is one lookup (`moments[id].values[aspectId]`), and filling a track from a script is a loop over `phases` and `momentIds`.

The same type definitions are used for typed fields on node kinds (`kinds[id].properties`), so a pain point's severity and a moment's emotion score validate and render alike.

Values that differ by flow at the same moment are a planned extension: a `flowValues` object on the moment, keyed by flow ID and then aspect ID, which overrides `values` when that flow is in focus.

### Captures

Capture mode on a phone records raw material quickly, and it is refined later. To support that:

- A moment can carry `capturedAt`, the time the step started during capture. Durations can be derived from consecutive times.
- A moment can carry `captures`, a list of raw items: `{ "id", "type": "note" | "mark" | "photo" | "audio", "at", "text"?, "mark"?, "mediaId"? }`.
- A map-level `inbox` holds captures that have not been placed on a moment.
- A moment or value can carry `reviewed: false` until someone has tidied it.
- Sorting a capture turns it into a node (a pain point, a quote, a piece of evidence) or discards it.

Photos and audio are not embedded in the JSON. The document stores a `mediaId` and small metadata (type, size, dimensions or length), and the file itself lives in the storage backend under the same access rules as the map. An exported map can be a plain `.journease.json` without media, or an archive that bundles the media files.

### Flow

A named, ordered path over nodes, stored as `path`, an array of node IDs.

- A node can appear in any number of flows. That is how shared moments are modeled once.
- Variants (failure path, phone channel) are separate flows that reuse the common nodes and differ where the experience differs. Where two flows share a node and then continue to different nodes, the view shows a branch.
- A flow can revisit a node, so loops are expressible.
- A flow can carry an `actorId`. Customer flows and staff flows can then be shown together or separately.
- A flow's order is independent of the column order, so a path can jump backward in time (a customer who returns to an earlier step).

"Which flows is this node in?" is derived by scanning flow paths. It is not stored on the node, so there is a single source of truth.

### Link

A directed, typed relationship between two nodes that is not about sequence within a flow. Starting kinds: `supports`, `triggers`, `depends-on`, `causes`, `addresses` (an opportunity addresses a pain point). On the blueprint grid, `supports` links draw the vertical connections between layers.

### Actor

A person, role, team, or organization involved in the service. Personas extend actors with descriptive fields in Phase 3.

### View

A saved presentation of the map: its type (`grid`, `flow`, `graph`, `table`), filters, and view-specific layout such as free-form positions in the graph view. Deleting every view loses no information about the service itself.

## Rules the model enforces

Validation has two layers: the JSON Schema checks shape, and integrity checks in the `core` package check references.

- Every ID referenced (`laneId`, `momentId`, `kind`, `actorId`, `aspectId`, keys of `values`, IDs in `path`, `from`, `to`, order arrays) must exist.
- Every tracked value matches its aspect's type and settings (range, options).
- Nodes are placed only in `cards` lanes.
- Every lane appears in `laneOrder` exactly once, every phase in `phaseOrder` exactly once, and every moment in exactly one phase.
- Removing an entity cleans up references to it. Removing a node removes it from flow paths and removes its links. Removing a lane or moment unplaces its nodes rather than deleting them.
- Unknown fields are preserved on read and write, so a newer file opened in an older app does not silently lose data.

## Identifiers

IDs are short, random, URL-safe strings with a type prefix (`node_`, `flow_`, `lane_`, and so on). The prefix makes files and logs easier to read, and randomness means two people can create entities offline without collisions. Hand-written files may use readable IDs like the ones in the example, since the only requirements are uniqueness within the document and the allowed character set.

## Operations and patches

All changes go through a small set of named operations in the `core` package, for example `addNode`, `updateNode`, `placeNode`, `removeNode`, `addFlow`, `assignNodeToFlow`, `reorderFlowPath`, `addLink`, `insertMoment`, `setValue`. Some are compound: `appendStep` inserts a moment, adds a customer action in it, and adds that node to a flow as one undoable change, which is what makes rapid assembly a single keystroke.

Each operation takes the current document and returns the next document, together with a forward patch and an inverse patch in JSON Patch form (RFC 6902). This single mechanism provides:

- **Undo and redo**, by applying inverse and forward patches
- **Change history**, as a log of operations
- **Sync**, by exchanging patches instead of whole documents
- **A scripting and AI surface**, since the same operations can be called from a command line tool or an MCP server
- **Safety**, because integrity rules are applied in one place

Editing the JSON by hand remains supported. Imported files are validated, and problems are reported with the path to the offending value.

## Schema versioning and migrations

- `schemaVersion` starts at 1 and is bumped only for changes that an older reader would misinterpret.
- Additive, optional fields do not need a bump.
- Each bump ships with a pure migration function from the previous version and with fixture files for both versions.
- The app migrates on open and writes the current version on save. Before overwriting a file from an older version, it keeps a copy.
- The published JSON Schema for each version stays available at a stable URL.

## Open questions

- Whether `body` should be plain text, Markdown, or a structured rich-text format.
- Whether raw captures stay on the moment after they are sorted, as a record of the original observation, or are replaced by the cards made from them.
- Whether sub-maps (a node that opens another map) are references to other files or nested documents.
- Whether a workspace-level file should hold actors and kinds shared across maps, and how a map stays self-describing if so.
- Whether tracked values belong on moments, as drafted here, or on small nodes in the track lane. Moments are simpler to read and script. Nodes would let a reading belong to a flow without a separate `flowValues` structure.
- Whether flow paths need per-step annotations (for example a condition on a branch), which would turn `path` from an array of IDs into an array of small objects.
