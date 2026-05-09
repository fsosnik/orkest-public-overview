# Orkest

Orkest is an agentic transactional core for business operations.

It is designed around a simple idea: business modules handle operational state, while agents help understand, coordinate, suggest, and automate work across those modules.

## Positioning

Orkest is not an ERP, and it is not a standalone CRM.

It is a modular operating core for businesses that need:

- activatable business modules;
- agent-assisted workflows;
- operational dashboards;
- auditability and safe automation;
- client-specific implementation packs.

## Core Concepts

- **Core:** shared runtime, identity, module lifecycle, audit, integrations, health, and agent infrastructure.
- **Modules:** reusable business capabilities such as CRM, Sales, Billing, Stock, WMS, Integrations, Purchases, and Audit.
- **Agents:** backend services that use tools, queues, and LLM providers to support operational work.
- **Client packs:** client-specific configuration and integration layers built on top of the core.

## Current MVP

The first implementation is a Didi client pack:

- Didi public/admin remains on its existing Hostinger setup.
- Orkest runs API, agents, queues, and operational services separately.
- The Didi bridge is read-only.
- Demo mode and fallback mode are supported.
- Live mode requires client-specific bridge configuration.

## Technical Shape

The private implementation currently uses:

- TypeScript;
- NestJS;
- React / Vite;
- PostgreSQL;
- Redis;
- Docker Compose;
- Ollama for local MVP agent execution;
- GitHub-based PMO and PR workflow.

## Product Status

Implemented foundations:

- module activation lifecycle;
- audit foundation;
- agent backend foundation;
- Redis queues and DLQ;
- runtime status endpoints;
- Didi read-only bridge;
- product documentation structure.

Planned product work:

- unified core dashboard;
- modules lifecycle page;
- agents operations page;
- PR automation system;
- expanded public-facing product documentation.

## Repository Access

The production implementation is private while the product is being shaped.

This repository is a public overview for technical evaluation, collaboration, and product positioning.

## Built By

Built by Fernando Sosnik / Bridger4u.

