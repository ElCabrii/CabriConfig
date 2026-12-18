---
name: trd
description: Read, draft, update or enforce a repository's TRD.md (Technical Requirements Document), the source of truth for its stack, architecture, API contract, data model, auth, infrastructure and decisions. Use before planning or coding in any repo, when TRD.md is missing, when a change touches architecture, significant dependencies, the data model, hosting or the API contract, and when reviewing such a change.
---

# TRD.md

Every repository has a `TRD.md` at its root. It wins over memory, habit and the default stack: if the code and `TRD.md` disagree, flag it instead of silently following either.

## Read it first

Before planning or writing code in a repo, read its `TRD.md`. Plan within it: the stack, components, contract and data model it describes, and the decisions it logs.

## When it is missing

Only a primary agent (`build`, `plan` or `orchestrator`) drafts one, because the user must approve it.

1. Read the codebase: manifests and lockfiles, entry points, config (`cloudflare.config.ts`, `wrangler.*`, `buf.yaml`, `drizzle.config.*`, `pnpm-workspace.yaml`), the schema, the proto files and the tests.
2. Fill `TRD.template.md` (next to this file). Describe what exists. Where the code is silent, start from the default stack in the global `AGENTS.md`, and list every deviation from it under **Stack** with its reason. Put unknowns under **Open questions** instead of guessing.
3. Start the **Decisions log** with today's date and the decisions the code already shows.
4. Show the full draft to the user and wait for approval. Commit it only after they approve, in its own commit, before other work. A worker that finds no `TRD.md` reports that and stops.

## Keep it current

Update `TRD.md` in the same PR whenever a change touches:

- **Architecture:** components, data flow, a new Worker, Durable Object or queue.
- **Significant dependencies:** frameworks, SDKs, services, databases, auth or crypto libraries, and anything with infrastructure or data-model impact. Small utilities and dev tooling need no entry; list them in the PR body.
- **Data model:** entities, ownership, retention, migrations that change meaning.
- **Hosting and infrastructure:** Cloudflare resources and environments.
- **API contract:** proto packages and services, field changes, auth endpoints.

Add a **Decisions log** line for each: `YYYY-MM-DD — decision — why — alternatives rejected`. In the PR body, add a `TRD.md changes (needs approval)` section that lists each change in one line, so the user can approve them explicitly.

## Review it

A validator requests changes when a PR:

- changes anything in the list above without updating `TRD.md`;
- updates `TRD.md` without a Decisions log entry, or without the PR's `TRD.md changes (needs approval)` section;
- contradicts `TRD.md` (for example a new service or library that it doesn't list), unless the same PR updates it.
