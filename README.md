# The Butler — Agentic Butler System

A personal agentic teammate / assistant / butler — "like OpenInterpreter / Hermes, but built to actually work for me."

**This repo is the design artifact, not the running system.** `index.html` is a single-file, zoomable
architecture explorer — its job is to get the design right *before* any implementation code is written.

🔎 **Live explorer (GitHub Pages):** https://kingpinzs.github.io/agentic-butler-system/

## What's in the explorer

- **Architecture tree** — 5 regions: **Me / Interactors**, **The Butler** (gated core: input protection →
  agent layer → harness → output protection), **My World** (my data + tools), **Observation**, **Feedback loop**.
- **Jobs** — 23 jobs across work + life domains (daily brief, inbox, meetings, money & bills, investing,
  family, health, home, travel, people, hobby farm, home repair, income, ideas, lists, shopping, …).
  Click any job to watch its packet flow through the system.
- **Built?** overlay — honest reuse map: green = already exists/reusable, yellow = partial, red = to build.
- **Tech** key — what each part wires to (the real repos/assets it reuses).
- **Comments** — tag any box to annotate or redirect the design.

## How it's meant to be built (reuse, not reinvent)

| Layer | Reuses |
|---|---|
| Autonomous loop engine | the `iris-sandbox` headless-agent cycle (scheduler + rotation + board + learning log) |
| Safety gate | the `dividend-bot` two-gate pattern (hard-allowlist hook + human approval, dry-run-first) |
| Control plane | the `ai-teammate` Nine Gaps (kill-switch, caps, audit ledger, checkpoints) |
| Chat | `lat-chatbot` (one-gateway Next.js base) |
| Tools | the MCP gateway (Gmail/Calendar/Asana/Slack/Zoom/analytics/KG) + browser automation |

## Safety posture

Reads and drafts run autonomously; **every outbound action — send, write, spend, trade, buy, book —
is gated to one-click approval** and earns autonomy per-job (read → draft → auto). Money/investing
jobs are tracking/research/draft only; *I* decide. Not licensed financial advice.

## Status

Design artifact — browser-verified (all job paths and references resolve, console-clean).
Implementation is deliberately deferred until the blueprint is locked.

## View locally

Just open `index.html` in a browser (no build, no install). Scroll to zoom, drag to pan,
click a box to dive in, click a job to trace its path.
