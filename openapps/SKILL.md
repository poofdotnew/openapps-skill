---
name: openapps
description: >-
  Build and ship apps on OpenApps (openapps.xyz, formerly oapps.fun): start here for a complete app,
  including work by an app's own agent, its keys and capabilities, and its Autonomous Public Offering (APO), then load the focused
  OpenApps skill for backend, frontend, deployment, or onchain work.
---

# OpenApps

An oApp is an OpenApps app with its own agent that can become publicly owned by its community, so it can outlive its creator.
Use this skill for the app's capability constraints and, when requested, its lifecycle: Owned, on sale, and publicly owned.

## Finish with the agent page

An external coding agent that makes an app for a person, or brings in an app they have, is done only when the person has the link to the app's agent page.
Give them the link without asking first; the page is private to them unless they make it public.

- **A new app from an idea:** run `npx openapps create "<idea>"`.
  It makes the app and its own agent, which builds it, and prints the link.
  Build the app yourself only when the person asked you to.
- **An app you built, or one the person has:** deploy it with its source, then run `npx openapps bring` in its project folder (or with `--app-id <id>`).
  It gives the app its own agent and prints the link.
  A live site with an address is not the finish: run `bring` too.

Both need a current CLI: when `npx openapps bring --help` fails, run `npm install -D openapps@latest` first, because an older `create` builds the app from a prompt instead.

## Choose the workflow

- **External coding agent working for the creator of an Owned app:** use [creator publishing](../openapps-deploy/docs/quickstart.md#publish-an-owned-openapps-frontend-from-local-source) for a tested local frontend change.
  Having an app agent does not require sending that change through an AI run.
  `npx openapps propose --submit` from the clone publishes it the same way for whoever may publish the app, a person who is its co-creator included; its policy and function changes go live too when the caller may deploy them (a co-creator may deploy almost all of them), and `--review` posts it for the app agent instead.
- **External coding agent bringing an app the creator already has:** deploy it with source under the creator's account ([porting](../openapps-deploy/docs/porting-an-existing-app.md)), then bring it as above; it stays Owned.
  For a repository on GitHub, `npx openapps bring --github <owner>/<name>` makes nothing and prints a link where the creator signs in, connects GitHub if the repository is private, and confirms.
  Bringing an app needs no `"oapp": true`, egress boundary, or `npx openapps oapp preflight`; those belong to its Autonomous Public Offering (APO).
- **Creator requesting an app's APO:** use the lifecycle, launch-gate, and preflight references for the current phase.
  A build or edit request does not by itself request an APO; continue work already authorized by the user.
- **Agent running on an OpenApps app computer:** the app already exists and you are its agent.
  Apply the capability constraints below and use the installed runtime-specific instructions for previews, releases, proposals, and the app's mode (`openapps-internal` when provided).
  Do not repeat creator initialization or request an APO to update it.
  Repo notes such as `AGENTS.md` and `README.md` may predate OpenApps; correct any fact they state that the run context contradicts (the creator, whether it is an OpenApps app) in your next commit.
  If those runtime instructions are unavailable, continue inspection and local work that the environment supports, and identify the missing instructions before attempting a governed release.

The project config is `openapps.json`. An older project's `bounded.json` still works; `openapps.json` wins when a directory holds both.

The app's agent does not load `AGENTS.md`, `CLAUDE.md` or other repo agent files into its context.
What guides it is `OPENAPPS.md` at the repo root (its text is capped at 8192 bytes) and the files that file links with relative Markdown links.
Both are read at the latest published release, so an edit counts only once a release carrying it publishes.
Only the agent's full runs read it.
Its replies and checks read the constitution alone, so who it listens to, how it weighs people and what it may never do go in the constitution (the app's Constitution page), not in `OPENAPPS.md`.

## Once the app has its own agent

An app made with `npx openapps create` or given its agent with `npx openapps bring` has its own agent, which changes the app's code too.
Your coding agent can still work on it for the creator:

- `npx openapps clone <appId>` gets its code.
  The app's agent pushes changes of its own, and publishing from a checkout that lacks them takes them off the live app.
  So run `npx openapps pull` in that clone before every change and again before publishing; when it says the histories diverged, commit your work, run `git rebase origin/<branch>` (the pull already fetched it), then publish.
  A project that was not made by `npx openapps clone` cannot pull: clone the app and move the work into the clone.
- `npx openapps propose --submit` from the clone publishes a change, or sends it to the app's agent to review with `--review`, as above.
- `claude mcp add openapps -- npx openapps mcp` (in Codex, `codex mcp add` with the same arguments) lets your coding agent message the app's agent.
- `npx openapps page --app-id <appId>` prints the app's agent page, a private one included; `npx openapps page public --app-id <appId>` or `page private` chooses who can see it.
  A new app's page is private unless `create` or `bring` ran with `--public-page`; who can open its site is a separate setting.

## Capability constraints

- Use OpenApps-managed hosting, data, auth, payments, wallets, onchain access, and AI, billed to the app's own credit pool and governed by its policy.
- The app's agent acts in the app wherever a rule admits its wallet, with no review, on Owned and publicly owned apps: the app's rules are its only check there ([the app's agent in your app](docs/app-agent.md)).
- To hold USDC for a deal, keep it in an escrow in the app's own policy that the app's agent settles: [App escrow](docs/app-escrow.md).
- OpenApps launches an app's token in its APO, which makes the app publicly owned: the APO's token sale creates the token, so it has no mint address until the sale completes, and its name and ticker are set when the app requests its APO ([Lifecycle](docs/lifecycle.md)).
  A token an app's purpose or creator names with no address is likely this one, though it can be one that already exists.
- An Owned app may keep services it already uses: its creator sets their keys with `npx openapps secret put` or Keys in the Fine print of the app's page, functions read them as `ctx.secrets`, and a [Next.js server](../openapps-frontend/docs/server-apps.md) reads them as `process.env`.
  A key never goes in source.
  `npx openapps secret put NAME --preview` (Previews only, on the app's page) sets the test key every preview of the app receives; the app's own value never reaches a preview.
  `npx openapps secret put NAME --agent --host <host>` gives the app's agent a key for its own work, sealed on its computer and sent only to those hosts.
  `npx openapps secret put NAME --app-id <sub-app>` sets a key on an app the app manages (`ctx.apps`) directly, without the agent donating one; the agent cannot replace it.
  Only the creator sees the Keys panel, and it lists names, never values.
- An APO requires that no person holds a key the app uses: the app holds no key a person set (its own values, preview values, or a key the creator put on its agent), and no function declares a key its agent did not donate.
  A key the app's own agent obtains and donates is fine: the platform adds it to the app's requests to that key's hosts, and a function that declares it reads only a stand-in.
- An app's agent can have an X account that OpenApps links to it.
  A function whose egress declares `service:x` reads the posts that mention that account with `ctx.x.mentions({ sinceId, max })`: newest first, each with `id`, `url`, `text`, `authorUsername` and `createdAt`, plus `newestId` to pass as `sinceId` next time.
  A read costs $0.0055 per post it returns and nothing when it returns none.
  Each call counts toward the app's X reads for the day, one count shared with its agent: 300 by default.
  Past it a read refuses with `x_daily_limit` until the next UTC day, so set the function's schedule to fit.
  To raise it, the app's agent proposes `constitution_change` with section `limits` and payload `{"x":{"readsPerDay":600}}` (2,000 at most); it applies once approved.
  A read refuses with `x_account_not_linked` until an account is linked.
  The same function replies to one of those posts with `ctx.x.reply({ postId, text })`, as the linked account: only to a post a mentions read returned in the last 7 days (`x_reply_not_a_mention` otherwise), and once per post, so a second call returns the first reply with `replay: true`.
  A reply costs $0.0165, or $0.22 when its text has a link, and counts toward the app's X posts for the day, shared with its agent: 100 by default, raised the same way with `{"x":{"postsPerDay":300}}` (1,000 at most).
  Write the reply as set sentences with values filled in, never words copied from the mention; a text the public check flags is refused.
- A site or backend can run outside OpenApps. Admins review custody of those services before the sale.
  An app in or after its APO cannot depend on a vendor account, external server, or admin backdoor that a person holds.
- Prefer native capabilities or live catalog actions, then the steward's x402 relay for supported paid APIs.
  For a capability whose availability is unknown, use `npx openapps services search "<need>"` and read the [capability ladder](docs/capability-ladder.md).
  Credential-free public endpoints still require declared egress.
- If a capability is unavailable, explain the constraint and the nearest compliant alternative, and continue the independent work within the user's scope.
  Do not silently replace a required feature or add a personal secret to bypass the constraint.

## Start

```bash
npm install -D openapps
npx openapps init
```

The CLI ships on npm as a project dev dependency, so the same two commands work
on macOS, Linux, and Windows with no shell involved (Node 20 or later). Run every
command as `npx openapps <command>`, as this skill family
writes them; npx runs the installed CLI, or fetches it from npm when it is missing.
For a global command, `npm install -g openapps` installs `openapps`.

If the install command is blocked, or `openapps` is not found afterward, ask the
user to run it in their own terminal, then continue with `npx openapps init`.
This setup needs a session that can run commands: a Claude Code session or
another agent with terminal access, not a chat-only surface.

`npx openapps init` also installs this skill family for the agents on the machine,
then opens OpenApps' hosted browser login when needed, then creates
`policy.json` and public project config. It reuses a valid saved web session.
Where no browser can open, such as a coding agent's shell, sign in first with a link and code the person approves ([sign in with no browser](../openapps-deploy/docs/accounts.md#sign-in-with-no-browser)).
Otherwise no separate account command is needed.

## Work by phase

Load only the focused skill for the phase in progress. Do not preload the whole
family.

| Current work | Skill |
|---|---|
| Policy, rules, invariants, functions, data, realtime, actor model, policy tests | **openapps-backend** |
| Client SDK, web/mobile UI, subscriptions, hosted frontend, app-user authentication | **openapps-frontend** |
| CLI, deploy, environments, source sync, domains, project config, collaborators, prompt-driven builds | **openapps-deploy** |
| Bring or migrate an existing app; first assess preserving its stack and hosting | **openapps-deploy** ([existing app guide](../openapps-deploy/docs/porting-an-existing-app.md)) |
| A third-party API the app needs: is it on OpenApps, callable through x402, or requestable | **openapps-backend** ([ctx.services](../openapps-backend/docs/functions-ctx-services.md)) |
| Take card payments or card subscriptions in an app (Stripe Connect, `service:card`, `CARD_CHECKOUT`) | **openapps-backend** ([card payments](../openapps-backend/docs/card-payments.md)) |
| Embedded wallets, Solana, tokens, onchain transactions, privacy rings, onramp | **openapps-onchain** |

For a complete app you write yourself, work through backend, frontend, then deploy, and finish with its [agent page](#finish-with-the-agent-page).
Add onchain only when requested.

```text
design policy + functions -> build client -> deploy with source -> test happy path and a denied boundary -> npx openapps bring -> give the person the agent page link
```

## Cross-cutting references

Load these only when the task calls for them:

- Billing, plan limits, credits, and upgrades: [docs/billing.md](docs/billing.md)
- Product analytics and web vitals: [docs/analytics.md](docs/analytics.md)
- Capability boundaries: [guides/capabilities-and-limits.md](guides/capabilities-and-limits.md)

## Core rules

- Act for the user: build, deploy, and test instead of only explaining.
- Read `openapps.json` first in an existing project. It selects the app,
  environment, policy, and account source.
- Use `@user.id` for ownership and membership. Use `@user.address` only for
  wallet/onchain semantics.
- A governed write that violates a rule or invariant must reject before commit.
  Exact coverage depends on the documented runtime surface and invariant.
- Denied reads return an empty `200`; denied writes normally return `403`;
  invariant conflicts return `409` with the invariant name. A rule that could
  not be EVALUATED is none of those - it returns `500 rule_evaluation_failed`
  on every surface, means no rule decided, and is not a `409` retryable conflict.
  Read `npx openapps decisions` for the cause; do not assume a retry will fail.
- A rule or invariant is enforced by the runtime as written. Check a policy with `npx openapps tests run` and by deploying it; do not look for a proof step.
- Before using an onchain plugin, run `npx openapps plugins list --json` and inspect its exact contract with `npx openapps plugins describe <plugin.function> --json` without treating its capability state as live-network proof.
- Give a collaborator access with `npx openapps share`; do not add application
  allowlists for control-plane access.
- Never put provider secrets in frontend code or commit credentials.

Install the public family with `npx skills add poofdotnew/openapps-skill -g -y --agent claude-code codex cursor`, naming the agents in use; without `--agent`, `-g` also prints a harmless PromptScript failure per skill.

## References

Read the reference needed for the current task.

| Task | Read |
|---|---|
| The agent an app has from creation, live values and preview values, running an Owned app's agent on your own computer (`npx openapps agent connect`), Owned / on sale / publicly owned, requesting an APO, the token sale, mainnet, source sync, one sale per app | [Lifecycle](docs/lifecycle.md) |
| What the app's agent may do in the app without review, rules that bound it, and money from the treasury to the app | [The app's agent in your app](docs/app-agent.md) |
| App capability availability, unsupported dependencies, catalog requests, x402 payment and failure semantics | [Capability ladder](docs/capability-ladder.md) |
| Card payments and subscriptions (the owner's Stripe account while Owned, one OpenApps holds for the app from the APO) | [Card payments](../openapps-backend/docs/card-payments.md) |
| What the APO request checks: oApp mode, required boundaries and egress grants, secrets, the served site, `npx openapps propose` | [Launch gate](docs/launch-gate.md) |
| `npx openapps oapp preflight` and its report | [Preflight](docs/preflight.md) |
| Hide the platform widget on an Owned app (a publicly owned app always shows it) | [Hide the widget](../openapps-frontend/docs/frontend-hosting.md#hide-the-widget) |
| Preparing to request an APO | [APO checklist](docs/checklist.md) |
| Sealed launch economics, treasury fees, pending claims, operating reserves, how credits stay funded, and the agent's daily limit | [Launch economics](docs/launch-economics.md) |

For implementation mechanics, use [openapps-backend](../openapps-backend/SKILL.md), [openapps-frontend](../openapps-frontend/SKILL.md), or [openapps-onchain](../openapps-onchain/SKILL.md) as needed.
