# GraphBundles

**The open standard for portable, versioned graph packages.**

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](./LICENSE)
[![Spec: Root Stack v1.0.0](https://img.shields.io/badge/spec-Root_Stack_v1.0.0-6E56CF.svg)](./spec/root-stack.md)
[![Status: early](https://img.shields.io/badge/status-early-orange.svg)](#status)

GraphBundles is an open format and toolchain for packaging graphs and the schemas they conform to. A graph can declare the **stack** it's built on by coordinate and version, and be validated **anywhere** — offline, in CI, or in any registry — with no dependency on a single vendor or platform.

Think **npm/OCI, but for graphs**: a portable bundle, a manifest, a dependency graph of schemas, a package manager, and a conformance checker. The format and tooling are open; hosted platforms (like [GraphHub](#relationship-to-graphhub)) are built on top.

## Why

Structured knowledge — calendars (RFC 5545), config files, taxonomies, capability catalogs like MCP servers — all have implicit graph structure. Today that structure gets re-modeled from scratch in every tool. GraphBundles makes a graph and its schema a **shareable, versioned, verifiable artifact**:

- **Graphs as source code.** Nodes and edges are the code; stacks are the type system.
- **Stacks as dependencies.** A data graph references its schema by coordinate (`org/name@^1.0.0`), like a package import.
- **Content-addressed & offline-first.** Bundles carry an integrity hash, so they can be mirrored, cached, and verified without any registry being online.
- **Conformance is portable.** The same validator runs on your laptop, in CI, and in any hub. A standard is only real if anyone can implement it — so the checker and its test suite are open.

## Core concepts

| Concept | What it is |
|---------|-----------|
| **Root Stack** | The fixed primitive + meta-model everything conforms to: `Node`/`Edge`/`Property` (Labeled Property Graph), namespaced ids, scalar-only property values, the 4-layer model, and the `INSTANCE_OF` / `SUBTYPE_OF` core edges. See [`spec/root-stack.md`](./spec/root-stack.md). |
| **Stack** | A domain schema (L1) — itself just a graph of typed nodes and cardinality-carrying edges. A graph *conforms to* a stack. |
| **Bundle** | A portable, versioned package: a manifest (`graphbundle.json`) + assets + dependency coordinates + integrity hash. |
| **gbm** | The Graph Bundle Manager — resolve, fetch, pin (lockfile), and validate against exact stack versions. |
| **Conformance** | The validator + a language-neutral fixture suite (the TCK) that defines what "conforms" means for every implementation. |

## Repository layout

```
spec/            The standard. root-stack.md (locked v1.0.0) + root_stack.json (machine-readable).
reference/       Reference implementations (Python, stdlib-only) — the executable definition of the spec.
  graphhub-validator/   Conformance checker (root rules R1–R6, stack types, cardinality).
  graphhub-engine/      Conversational build engine (six-tool loop: propose → validate → repair → commit).
conformance/     Fixtures: {input graph, expected result}. The shared test kit every implementation must pass.
```

> Reference impls are being de-branded from their `graphhub-` origins; treat `spec/` as the source of truth.

## Quickstart (reference validator)

```bash
cd reference/graphhub-validator
python3 validate.py --selftest
# grammar (L1) PASS · cal_duncan (L0) PASS · broken FAIL
```

## Status

Early. The **Root Stack spec is locked at v1.0.0** and is language-agnostic. The bundle manifest format and `gbm` are in design (see [issues]). Reference implementations are complete for validation and the build loop; a Go port is underway in downstream consumers.

## Relationship to GraphHub

GraphBundles is the **open standard**. [GraphHub](https://graphhub.com) is a commercial platform — a hosted registry, visual Studio, conversational building, and collaboration — built *on* GraphBundles, and one of many possible registries. The format never locks you to it. This mirrors Git/GitHub and OCI/Docker Hub: the format is a commons, the hub is a product.

## License

[Apache License 2.0](./LICENSE). Permissive by design — build adapters, alternate implementations, and competing registries freely.

See [CONTRIBUTING](./CONTRIBUTING.md), [GOVERNANCE](./GOVERNANCE.md), and the [Code of Conduct](./CODE_OF_CONDUCT.md).
