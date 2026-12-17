# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

This is the **public Upptime-powered status page** for rustunnel — `status.rustunnel.com`. It is not a service to build or run locally; it is a configuration repo whose state is driven by GitHub Actions and consumed by a Vercel-deployed Next.js status site.

## Parent project

**Parent project:** [rustunnel](../CLAUDE.md) (`../CLAUDE.md`, repo `joaoh82/rustunnel-parent`) — read for the sub-project map, cross-service architecture, **and the global working guidelines** (never-touch-main, task management, pull-request registration, reserved ports, knowledge base). Those guideline sections live only in the parent `CLAUDE.md` — this file does not duplicate them.

### How I fit in

This repo monitors the live endpoints of every other rustunnel sub-project. Sibling services it pings:

| Sibling | What it is | Probed endpoint |
|---------|-----------|-----------------|
| `rustunnel-web/` (web) | Marketing site (Next.js, Vercel) | `https://rustunnel.com` |
| `rustunnel-web/` (platform-api) | Platform API (Rust/Axum, Hetzner) | `https://api.rustunnel.com/health` + `/health/db` |
| `rustunnel/` | Edge tunnel servers (Rust, EU/US/AP) | `https://{eu,us,ap}.edge.rustunnel.com:8443/api/status` |
| `rustunnel/` | Edge synthetic tunnels | `https://synthetic.{eu,us,ap}.edge.rustunnel.com` |

The bootstrap runbook (DNS, Vercel, Postgres token seed for the synthetic tunnels) lives in `rustunnel-private/docs/deployment/status-page-setup.md`.

## How this repo works

This is an **[Upptime](https://upptime.js.org/) instance** — there is no build/test/lint pipeline in the conventional sense. All work happens via GitHub Actions:

- **Source of truth** is `.upptimerc.yml`. Editing it triggers regeneration of the workflow files and downstream artifacts on the next CI run.
- `.github/workflows/*.yml` are **auto-generated** by Upptime's `update-template.yml` job (runs daily). Do not hand-edit them — your changes will be overwritten. Edit `.upptimerc.yml` instead.
- `api/<site>/*.json` and `graphs/<site>/*.png` are **generated artifacts** committed back by CI (response-time, uptime, badges). Never edit by hand.
- `history/<site>.yml` is the **per-check history** appended by the `Uptime CI` workflow every 5 minutes. Each commit on `master` from `upptime-bot` is one probe round.
- `README.md` has auto-generated regions delimited by `<!--start: status pages-->` / `<!--end: status pages-->` and `<!--live status-->` markers. Do not edit between those markers — the `Summary CI` job rewrites them.
- Incidents are tracked as **GitHub Issues** (see `.github/ISSUE_TEMPLATE/`); the status site renders open/closed issues as active/past incidents.
- Deployment: pushes to `master` → GitHub Actions builds the static Next.js site → Vercel serves `status.rustunnel.com` (CNAME set in `.upptimerc.yml` under `status-website.cname`).

### Common changes

- **Add/remove/rename a monitored endpoint** → edit the `sites:` list in `.upptimerc.yml` and commit. CI handles the rest (creates `api/<slug>/`, `history/<slug>.yml`, regenerates README).
- **Tune monitor cadence or workflow schedules** → edit `workflowSchedule:` in `.upptimerc.yml` (note the GitHub Actions free-tier minute budget — `uptime: */5 * * * *` is the floor).
- **Change status-page UI/branding** → edit the `status-website:` and `i18n:` blocks in `.upptimerc.yml`.
- **Force a probe round now** → trigger the `Uptime CI` workflow manually via `workflow_dispatch` (or `gh workflow run "Uptime CI"`).
- **Trigger a template update** → run the `Update Template CI` workflow; it pulls the latest Upptime template into the generated workflow files.

### Things to avoid

- Do not commit changes to `.github/workflows/*.yml`, `api/**`, `graphs/**`, or the auto-generated regions of `README.md` — they will be reverted by the next CI run.
- Do not bypass `[skip ci]` markers in upptime-bot commits — they prevent feedback loops.
- Synthetic tunnel hostnames are special: they need a real rustunnel client running with the seeded synthetic token (see `rustunnel-private/docs/deployment/status-page-setup.md`). A `0.00%` uptime on a synthetic-tunnel row usually means the seed didn't run, not that the edge is down.

## Knowledge Base

Shared with the parent project: see the Knowledge Base section of the parent `CLAUDE.md` (`../CLAUDE.md`, repo `joaoh82/rustunnel-parent`). Entries about this repo go in the parent's `rustunnel` folder; don't create a separate one.
