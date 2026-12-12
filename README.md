# Journease

Deep service mapping, tracking, and visualization.

Journease is a planned browser-based tool for building user journey maps and service blueprints. An experience is modeled as **nodes** assigned to **flows**, stored in an open **JSON document**, and shown through several views (blueprint grid, flow, graph, table).

> **Status: planning.** There is no application code yet. This repository currently holds the product and engineering plans. Work begins with Phase 0 in the [product plan](docs/product-plan.md).

## Why

Journey maps and blueprints are usually drawings. They go stale, they cannot be queried, and they struggle to show more than one path through a service. Journease treats the map as structured data first and a picture second, so one model can drive many views and can be edited by people, scripts, and AI tools alike.

## Core ideas

- **Nodes.** One thing that happens, exists, or is felt at a point in the experience: a customer action, a touchpoint, a backstage task, a system, a pain point.
- **Flows.** Named, ordered paths through nodes. A node can belong to many flows, so shared moments are modeled once and branches become visible.
- **Tracked aspects.** For every moment, record things like emotion, channel, duration, owner, and status, and see each as a track across the whole flow.
- **Mobile first.** Capture a journey on a phone as it happens, with a step-by-step layout designed for touch. Shape, review, and present it on a larger screen with the full grid.
- **An open JSON core.** Each map is a single `.journease.json` file with a published, versioned schema.
- **Google sign-in and cloud storage.** The first version is a local editor. After that, Google sign-in becomes required and maps are stored on a server, likely Firebase. The details are still to be decided.
- **Static hosting.** The app itself is served from GitHub Pages.

A small taste of the format:

```json
{
  "schemaVersion": 1,
  "nodes": {
    "node_pay": { "kind": "customer-action", "title": "Pay in the app",
                  "laneId": "lane_customer", "momentId": "moment_pay" }
  },
  "flows": {
    "flow_happy": { "name": "Order ahead, happy path",
                    "path": ["node_browse", "node_pay", "node_collect"] }
  }
}
```

## Documentation

| Document | What it covers |
| --- | --- |
| [Vision](docs/vision.md) | The widest view of what the product could become |
| [Product plan](docs/product-plan.md) | Scope, phased roadmap, MVP, risks, and open decisions |
| [Requirements](docs/requirements.md) | The user flow and functionality: rapid flow assembly, tracking aspects of each moment, views, sharing |
| [Data model](docs/data-model.md) | The JSON document: entities, rules, operations, versioning |
| [Architecture](docs/architecture.md) | Technical shape, hosting, authentication, storage |
| [SDLC and repository management](docs/sdlc.md) | Branching, pull requests, CI and delivery, releases, testing |
| [Decision records](docs/adr/README.md) | Why significant decisions were made |
| [Contributing](CONTRIBUTING.md) | How to propose and make changes |
| [Changelog](CHANGELOG.md) | What has changed |

## Roadmap at a glance

| Phase | Outcome |
| --- | --- |
| 0. Foundations | Repository builds, tests, and deploys. Schema v1 defined in code. |
| 1. Local editor (MVP) | Quickly assemble flows and track aspects of each moment in the browser, with undo, local saving, and JSON import and export |
| 2. Accounts and cloud storage | Required Google sign-in, maps stored on a server (likely Firebase), sharing, image and PDF export |
| 3. Depth | Graph and table views, links, personas, evidence, opportunities, current and future state |
| 4. Collaboration and ecosystem | Comments, history, real-time editing, integrations, CLI, AI assistance |

Details and exit criteria are in the [product plan](docs/product-plan.md).

## Getting started

Setup instructions will be added with the Phase 0 scaffolding. The intended stack is TypeScript, React, and Vite in a pnpm workspace, described in [architecture](docs/architecture.md#technology-choices).

## License

Journease will be released under the MIT License. The `LICENSE` file is added before outside contributions are accepted, and until then default copyright applies. See the decisions in the [product plan](docs/product-plan.md#decisions).
