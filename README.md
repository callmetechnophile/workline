# WORKLINE
### Local-First Autonomous Engineering Platform

[![Python](https://img.shields.io/badge/Python-3.12%2B-blue)](https://python.org)
[![FastAPI](https://img.shields.io/badge/API-FastAPI-009688)](https://fastapi.tiangolo.com/)
[![Next.js](https://img.shields.io/badge/Web-Next.js-black)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6)](https://www.typescriptlang.org/)
[![License](https://img.shields.io/badge/license-Apache--2.0-green)](LICENSE)

WORKLINE is a local-first engineering platform intended to connect requirements analysis, component intelligence, system-level validation, hardware design workflows, and engineering artifact generation in one project-oriented environment.

Its central concept is a portable **`.wl` project representation**: requirements, components, BOM data, design context, and project metadata are organized as inspectable local files rather than being locked inside a remote service.

**Repository:** [github.com/callmetechnophile/workline](https://github.com/callmetechnophile/workline)

---

## Engineering problem

Hardware development is fragmented across component distributors, datasheets, schematic and PCB tools, simulation environments, firmware toolchains, and project-management systems. Information is frequently re-entered manually, and design decisions can lose their connection to the original requirements.

WORKLINE is designed to provide a shared project model and coordinated engineering workflow across these stages.

## Engineering workflow

```mermaid
flowchart TD
    R[System requirements] --> D[Requirements decomposition]
    D --> P[Portable .wl project model]
    P --> C[Component and datasheet intelligence]
    C --> A[Architecture and interconnect planning]
    A --> V[Deterministic engineering checks]
    V --> B[BOM and procurement analysis]
    V --> F[Firmware and EDA artifact workflows]
    B --> O[Reviewable engineering outputs]
    F --> O
```

## Key engineering capabilities described in the repository

- **Requirements decomposition:** convert natural-language requirements into structured mechanical, electrical, thermal, and regulatory constraints.
- **Portable project model:** organize project context in local `.wl` files and directories, including requirements, components, and BOM information.
- **Local retrieval:** use BM25 and local semantic retrieval for project knowledge, with optional Qdrant-backed retrieval.
- **Component intelligence:** integrate component search and datasheet sources, including Octopart/Nexar, arXiv, Crossref, and Semantic Scholar integrations described by the project.
- **Deterministic checks:** evaluate declared constraints such as voltage sequencing, thermal limits, and lifecycle conflicts.
- **Hardware design workflows:** support pin-interconnect planning, netlist-oriented outputs, firmware workflows, and KiCad-related artifact generation.
- **Procurement analysis:** compare multi-vendor component options and landed-cost inputs.
- **Agent coordination:** organize specialist engineering tasks through the project's agent runtime and external adapters.

## Architecture

The repository describes a layered platform:

| Layer | Responsibility |
|---|---|
| Project filesystem | Portable `.wl` project state and engineering artifacts |
| Intelligence and retrieval | Local search, project context, and optional vector retrieval |
| Agent control fabric | Task routing and specialist engineering workflows |
| Validation | Deterministic constraint checks and review gates |
| Artifact workflows | BOM, interconnect, firmware, and EDA-oriented outputs |
| Integrations | External component, research, storage, and runtime services |

The README and repository describe a 27-agent Google ADK domain-agent design. Treat this as the project's declared agent architecture; deployment status and the operational readiness of each integration must be checked against the corresponding implementation and tests.

## Technology stack

- **Application and API:** Python 3.12+, FastAPI
- **Web interface:** Next.js and TypeScript
- **Project intelligence:** local retrieval, BM25, embeddings, optional Qdrant
- **Structured project data:** SurrealDB integration
- **Agent ecosystem:** Google ADK, MCP/A2A-oriented integrations as represented in the repository
- **Cloud integrations:** AWS serverless components and external APIs, where configured

## Local command interface

The repository documents a two-stage command model:

```bash
# Initialize and validate the local runtime
workline --activate

# Operate on the active project
wline status
wline doctor
wline new
wline inspect
wline backup
wline restore project.wlipjt
```

Consult the implementation and CLI help for the current supported command surface.

## Engineering boundaries and status discipline

WORKLINE owns the engineering project model and hardware-design workflow. It is not the host environment manager; controlled tool execution belongs to CUPRUM. Research provenance and cross-domain experiment orchestration belong to CIRCUITS.

Generated BOMs, firmware, PCB outputs, and simulation results must be treated as engineering artifacts requiring validation. A generated artifact is not automatically fabrication-ready or electrically verified. External integrations depend on their credentials, service availability, and configured adapters.

## Repository navigation

Explore the source tree for the application, local intelligence runtime, agent adapters, project model, API, frontend, and deployment configuration. Use the repository's own tests and implementation as the source of truth for feature availability.

**Engineering focus:** hardware systems engineering · agent orchestration · requirements engineering · component intelligence · retrieval systems · deterministic validation · engineering automation
