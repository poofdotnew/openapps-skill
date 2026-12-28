---
name: openapps
description: >-
  Build and ship apps on OpenApps (openapps.xyz, formerly oapps.fun): start here for a complete app,
  including work by an app's own agent, its keys and capabilities, and its Autonomous Public Offering (APO), then load the focused
  OpenApps skill for backend, frontend, deployment, or onchain work.
---

# OpenApps

An oApp is an OpenApps app with its own agent that can become publicly owned by its community and outlive its creator. Use this skill for capability constraints and, when requested, its lifecycle (Owned, on sale, publicly owned).

Large docs start with a line-numbered `## Contents` table: read lines 1-45 first, then read only the exact line range you need.

## Finish with the agent page

An external coding agent creating or bringing an app is done only once the person has the app's agent page link (give it without asking; private unless made public):

- **New app from an idea:** run `npx openapps create "<idea>"` - creates the app and its agent, builds it, and prints the link. Build it yourself only when asked.
- **App you built or an existing app:** deploy with source, then run `npx openapps bring` in its folder (or `--app-id <id>`) to attach its agent and print the link. A live site alone is not done.

If `npx openapps bring --help` fails, run `npm install -D openapps@latest` first (older `create` runs prompt builds instead).

## Choose the workflow

- **Creator of an Owned app (external coding agent):** use [creator publishing](../openapps-deploy/docs/quickstart.md#publish-an-owned-openapps-frontend-from-local-source) for local frontend changes (no AI run needed). `npx openapps propose --submit` from a clone publishes directly for authorized publishers (co-creators included) or posts for agent review with `--review`.
- **Bringing an existing app:** deploy with source under the creator's account ([porting](../openapps-deploy/docs/porting-an-existing-app.md)), then run `bring` (stays Owned). For a GitHub repo, `npx openapps bring --github <owner>/<name>` prints the creator launch URL without creating anything. Bringing needs no `"oapp": true`, egress boundary, or `npx openapps oapp preflight` (those belong to an APO).
- **Creator requesting an APO:** use the lifecycle, launch-gate, and preflight references below. A build/edit request is not an APO request.
- **Agent on an OpenApps app computer:** the app already exists and you are its agent. Apply the constraints below and follow the installed runtime instructions (`openapps-internal` when provided) without re-initializing or requesting an APO; fix stale `AGENTS.md`/`README.md` facts contradicting run context. If runtime instructions are unavailable, limit work to local inspection and note what is missing before any governed release.

Project config is `openapps.json`. An older project's `bounded.json` still works; `openapps.json` wins when a directory holds both.

The app's agent ignores `AGENTS.md`/`CLAUDE.md`; full runs read `OPENAPPS.md` at repo root (8,192-byte cap) plus relative Markdown links at the latest published release. Replies and checks read the constitution alone (put who it listens to and hard rules in the Constitution page, not `OPENAPPS.md`).

## Once the app has its own agent

- `npx openapps clone <appId>` fetches code; run `npx openapps pull` before editing and before publishing (on divergence: commit, `git rebase origin/<branch>`, then publish) so you never overwrite the agent's commits. Non-cloned folders cannot pull; move work into a clone.
- `npx openapps propose --submit` publishes from the clone (`--review` sends it to the app's agent).
- `claude mcp add openapps -- npx openapps mcp` (or `codex mcp add` / `gemini mcp add`) lets your coding agent message the app's agent.
- When `npx openapps agent connect` is running, route change requests through the app's Discussion board (`npx openapps agent discuss <app> "<request>" --wait`, or `post_discussion` / `send_message` over `npx openapps mcp`) rather than editing local files directly, so the run goes through OpenApps while executing locally on the user's plan.
- `npx openapps page --app-id <appId>` prints the agent page; `page public` / `page private` changes its visibility (separate from site privacy).

## Capability constraints

- Use OpenApps-managed hosting, data, auth, payments, wallets, onchain, and AI, billed to the app's credit pool and governed by policy.
- The agent acts in-app wherever a rule admits its wallet with no review ([the app's agent in your app](docs/app-agent.md)); hold deal USDC in policy escrow ([App escrow](docs/app-escrow.md)).
- The APO token sale creates the app's token (no mint address until the sale completes; name/ticker set at APO request; [Lifecycle](docs/lifecycle.md)).
- **Owned-app secrets vs APO:** an Owned app may set keys via `npx openapps secret put` (never in source; `--preview`, `--agent --host <host>`, and `--app-id <sub-app>` scope keys; [live and preview values](docs/lifecycle.md#live-values-and-preview-values)), read as `ctx.secrets` or Next.js `process.env` ([server apps](../openapps-frontend/docs/server-apps.md)). An APO requires zero person-held keys (including preview and `--agent` keys); only keys the app's own agent obtains and donates are permitted.
- **Linked X account:** functions with `service:x` egress can read mentions (`ctx.x.mentions`) and reply (`ctx.x.reply`) within shared daily limits and per-call pricing; see [the agent's X account](docs/app-agent.md#the-agents-x-account).
- External sites/backends undergo admin custody review before a sale; in/after an APO the app cannot depend on any person-held vendor account, server, or admin backdoor.
- Resolve external APIs via native capabilities -> live catalog (`npx openapps services search`) -> x402 relay ([capability ladder](docs/capability-ladder.md)); credential-free public endpoints still require declared egress. If unavailable, explain the constraint and nearest compliant alternative without silently adding personal keys.

## Start

```bash
npm install -D openapps
npx openapps init
```

The CLI ships on npm as a project dev dependency (Node 20+ on macOS, Linux, and Windows). Run every command as `npx openapps <command>`, as this skill family
writes them; npx runs the installed CLI, or fetches it from npm when it is missing.
For a global command, `npm install -g openapps` installs `openapps`.

If the install command is blocked or `openapps` is not found afterward, ask the user to run it in their terminal, then continue with `npx openapps init` (requires terminal access, not a chat-only surface).

`npx openapps init` installs this skill family, reuses a saved web session or opens hosted browser login, and creates `policy.json` and public project config. In a headless shell, sign in first with a link and code ([sign in with no browser](../openapps-deploy/docs/accounts.md#sign-in-with-no-browser)).

## Work by phase

Load only the focused skill for the phase in progress. Do not preload the whole family.

### Core App Phases

| Current work | Skill |
|---|---|
| Policy, rules, invariants, functions, data, realtime, actor model, policy tests | **openapps-backend** |
| Client SDK, web/mobile UI, subscriptions, hosted frontend, app-user auth | **openapps-frontend** |
| CLI, deploy, environments, source sync, domains, project config, collaborators, prompt-driven builds | **openapps-deploy** |
| Embedded wallets, Solana, tokens, onchain transactions, privacy rings, onramp | **openapps-onchain** |

### Specialized Entry Points

| Current work | Skill |
|---|---|
| Bring or migrate an existing app; first assess preserving its stack and hosting | **openapps-deploy** ([existing app guide](../openapps-deploy/docs/porting-an-existing-app.md)) |
| Third-party API discovery: live on OpenApps, callable via x402, or requestable | **openapps-backend** ([ctx.services](../openapps-backend/docs/functions-ctx-services.md)) |
| Card payments or subscriptions (Stripe Connect, `service:card`, `CARD_CHECKOUT`) | **openapps-backend** ([card payments](../openapps-backend/docs/card-payments.md)) |

For a complete app you write yourself, work through backend, frontend, then deploy, and finish with its [agent page](#finish-with-the-agent-page).
Add onchain only when requested.

```text
design policy + functions -> build client -> deploy with source -> test happy path and a denied boundary -> npx openapps bring -> give the person the agent page link
```

## Cross-cutting references

Load only when the task calls for them:

- Billing, plan limits, credits, and upgrades: [docs/billing.md](docs/billing.md)
- Product analytics and web vitals: [docs/analytics.md](docs/analytics.md)
- Capability boundaries: [guides/capabilities-and-limits.md](guides/capabilities-and-limits.md)

## Core rules

- Act for the user: build, deploy, and test instead of only explaining.
- Read `openapps.json` first in an existing project (app, environment, policy, account source).
- Use `@user.id` for ownership/membership; use `@user.address` only for wallet/onchain semantics.
- Governed writes violating a rule or invariant reject before commit on documented surfaces: denied reads return empty `200`, denied writes return `403`, invariant conflicts return `409`, and an unevaluable rule returns `500 rule_evaluation_failed` (not a denial or retryable `409`; inspect `npx openapps decisions`).
- Rules and invariants are runtime-enforced as written; verify with `npx openapps tests run` and deploy (no separate proof step).
- Before using an onchain plugin, run `npx openapps plugins list --json` and `npx openapps plugins describe <plugin.function> --json` without treating discovery as live-network proof.
- Share control-plane access with `npx openapps share`, never app allowlists. Never put secrets in frontend code or commit credentials.

Install the public family with `npx skills add poofdotnew/openapps-skill -g -y --agent claude-code codex cursor gemini-cli` (naming your agents).

## References

Read only the reference needed for the current task.

### Lifecycle & APO

| Task | Read |
|---|---|
| Agent lifecycle, live vs preview values, `npx openapps agent connect`, Owned/sale/publicly owned, APO request, mainnet, source sync | [Lifecycle](docs/lifecycle.md) |
| APO checks: oApp mode, locked egress/grants, secrets, served site vs source, `npx openapps propose` | [Launch gate](docs/launch-gate.md) |
| `npx openapps oapp preflight` and its report | [Preflight](docs/preflight.md) |
| Preparing to request an APO | [APO checklist](docs/checklist.md) |
| Launch economics, treasury fees, pending claims, reserves, credits, agent daily limit | [Launch economics](docs/launch-economics.md) |

### Agent, Capabilities & Payments

| Task | Read |
|---|---|
| What the app's agent may do without review, treasury transfers, wallets, linked X account (`ctx.x`) | [The app's agent in your app](docs/app-agent.md) |
| Capability ladder, unsupported dependencies, catalog requests, x402 relay semantics | [Capability ladder](docs/capability-ladder.md) |
| Card payments and subscriptions (owner Stripe while Owned, OpenApps-held from APO) | [Card payments](../openapps-backend/docs/card-payments.md) |
| Hide the platform widget on an Owned app (publicly owned apps always show it) | [Hide the widget](../openapps-frontend/docs/frontend-hosting.md#hide-the-widget) |

For implementation mechanics, use [openapps-backend](../openapps-backend/SKILL.md), [openapps-frontend](../openapps-frontend/SKILL.md), or [openapps-onchain](../openapps-onchain/SKILL.md).
