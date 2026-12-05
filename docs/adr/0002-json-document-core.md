# 0002: A normalized JSON document as the core

Status: Proposed
Date: 2026-12-05

## Context

The product is built around nodes that are assigned to flows, with a data representation that is easy to manipulate. The same data needs to drive several views, survive across app versions, and be usable by scripts and AI tools outside the app.

## Decision

Each map is one JSON document with a published, versioned schema, as described in [data-model.md](../data-model.md).

- Entities (nodes, flows, lanes, phases, moments, links, actors, kinds, views) are stored in objects keyed by stable ID, with order held in explicit arrays.
- A flow is an ordered array of node IDs. Flow membership is derived from flows and is not duplicated on nodes.
- Semantic placement (lane and moment) is stored on the node. Presentation state is stored in views.
- All changes go through named operations in a framework-free `core` package. Each operation returns the new document with forward and inverse JSON Patches.
- The schema is defined once in code, and TypeScript types and the JSON Schema file are generated from that definition.

## Alternatives considered

- **Nested tree** (phases containing moments containing nodes). Easy to read at first glance, but moving a node or sharing it between flows means restructuring the tree, and diffs become noisy.
- **Pure graph** (only nodes and edges, with flows as tagged edges). Very flexible, but the blueprint grid, which is the main view, would have to be inferred from layout hints, and a simple reorder becomes several edge edits.
- **CRDT document as the primary format.** Suits real-time editing, but the stored form is opaque and hard to edit by hand. A CRDT can be layered over this model later.
- **Relational store** (SQLite in the browser). Strong querying, but it is a poor fit for a portable single file that people can read and edit.

## Consequences

- Hand edits, scripts, and AI tools can make targeted changes with little context.
- Undo, history, sync, and automation share one mechanism.
- Referential integrity is not guaranteed by the format, so `core` must validate references on load and maintain them in operations.
- Derived lookups (flows through a node, nodes in a cell) need selectors, and may need indexing for large maps.
- Schema changes need migrations and fixtures from the first version onward.
