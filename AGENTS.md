# Context

This project is a template for a Bittensor subnet project. It is meant as a starting point for new projects,
containing the necessary knowledge and structure to quickly bootstrap a new subnet. As an agent, use this
template and modify it as needed. Once you start developing it, update this notice to reflect what the actual
project is about and keep its template origin as a short note.

## Repository layout

This is a monorepo with two **independent** uv projects plus shared local-development tooling:

- `validator/` — Nexus-based subnet validator (own `pyproject.toml`, `uv.lock`, `.venv`); also holds the
  production `Dockerfile`
- `miner/` — Bittensor subnet miner (own `pyproject.toml`, `uv.lock`, `.venv`)
- `localnet/` — Local subtensor + pylon + bootstrap + miner fixtures for end-to-end development
- `installer/` — Copier-templated validator installer scripts (`install.sh.jinja`,
  `update_compose.sh.jinja`, `README.md.jinja`); rendered by `copier copy` when adapting the template
- `envs/deployed/` — Copier-templated production `docker-compose.yml.jinja` (validator + pylon);
  the rendered repo is promoted on the `deploy-config-production` branch, with this compose file and the
  installer scripts as the operator-critical files
- `.github/workflows/` — Copier-templated CI; `build-validator.yml.jinja` builds and pushes the validator
  image to a registry on push to `deploy-build-*` branches
- `copier.yml` — Copier question schema for adapting this template to a concrete subnet
- `knowledge/` — Bittensor / Nexus / localnet domain knowledge
- `docs/` — additional documentation

There is **no** top-level Python project and **no** uv workspace. Run `uv sync` inside `validator/` or `miner/`
before working on it. There is no global `uv run` from the repo root.

Developer quickstart for the end-to-end dev environment (subtensor + pylon + validator + miner): see
`localnet/README.md`.

Ruff and basedpyright config is duplicated between `validator/pyproject.toml` and `miner/pyproject.toml`. When
changing tooling config, keep both in sync.

## Adapting this repository to a new subnet

This template has to be adapted to an actual project at some point. When starting out, refer to the
knowledge/tasks.project-bootstrap.md file. It contains workflows for:

- Bootstrapping the template
- Designing the subnet
- Implementing the validator
- Setting up localnet
- Adapting this repository to a new subnet
- Generally bootstrapping the project

If your task involves any of these, or the task is not clear, but it appears we are not done with the adapting
yet, adhere strictly to the workflow described in that file and get that done first.

Part of adapting is replacing the example stories in USER_STORIES.md with the subnet's real ones.

## User Stories

[USER_STORIES.md](USER_STORIES.md) describes what the subnet's users can do: miners, validator operators, the
subnet owner, and consumers of what the subnet produces, if it has any. [README.md](README.md) describes what the
project is and how to set it up, run, deploy and develop it. `subnet_design.md` holds the incentive mechanism. Each
fact lives in one file: README.md may list features in a few lines and link to USER_STORIES.md, but never restates
them. Setup, configuration, deployment, operational runbooks, CLI/API reference and scoring formulas never go into
USER_STORIES.md. Anything a person notices, such as rewards, weights set on chain or an alert, belongs in the story of
whoever notices it; what nobody notices, such as internal actors and retries, goes into README.md or docs, or stays in
the code.

A story is "As a <role>, I can <outcome>, so that <benefit>", followed by at most about five acceptance criteria in
user terms. Leave out endpoints, synapse, field and class names, storage, protocols, retry counts, timeouts, metrics and
other implementation detail; the code and tests hold that. A story fits on one screen.

Add or change a story only for a big or important change:

- a new user-facing capability or workflow
- a significant new piece of functionality, such as a new task type, integration or role
- a change to, or removal of, what an existing story promises

Bug fixes, refactors, internal or infrastructure work, performance, styling or wording tweaks, small options and edge
cases inside an existing story do not touch USER_STORIES.md. When unsure, leave the file alone and name the candidate
story in the PR description so a human can decide.

Before implementing features or changing behavior, read [USER_STORIES.md](USER_STORIES.md) and compare it with:

- the current code paths you are about to touch
- the new requirements from the user or issue
- any tests that describe the same behavior

If the code, requirements, and user stories disagree, resolve the behavior deliberately instead of preserving stale
documentation. When a change breaks what a story promises, update that story in the same change.

If USER_STORIES.md doesn't exist, is empty or holds only the template's examples once the subnet is past adapting,
inform your handler that they need to add user stories to ensure documentation aligns with code.

# Knowledge base

## Preparing for tasks

Start by discovering the information available in the knowledge base with `find knowledge -type f | sort`
Crucially: Never summarize index files. Never delegate reading indices to agents or exploration tools. During
your tasks and conversations, eagerly read additional files if they could be relevant. After compaction,
re-read indices directly and read relevant files again so as not to forget crucial details.

## Bittensor domain

Whenever Bittensor domain knowledge is required, focus on the Bittensor knowledge files and skip the rest. It
is important to first understand the specifics of the Bittensor ecosystem, work with high-level concepts, and
iterate on the subnet's design rather than jumping straight into implementation details. Designing a subnet is
a complex reasoning process and requires careful consideration on multiple levels.

Contains, among others:

- how to frame subnet ideas into the bittensor ecosystem
- requirements and invariants that must be satisfied by a good subnet design
- theory behind validation, mining, incentives, miner-validator contract
- suggested external integrations and tools in the ecosystem

Index: knowledge/bittensor/INDEX.yaml

Recommended subnet design location: ./subnet_design.md (create when needed)

## Nexus

Nexus is the framework for building Bittensor subnet validators. It replaces the bittensor SDK for validator
development. All validator code runs inside Nexus — it is the complete runtime. You must use Nexus for
implementing the validator.

Nexus provides a large set of reusable components that handle common validator concerns. Before writing any
code, making any decisions, or responding with recommendations — discover what Nexus offers. It will likely
already handle most of the requirements of the subnet you are working on.

The Nexus knowledge base ships with the Nexus package — find it in `validator/.venv` within the installed
Nexus package under `docs/`. Make sure Nexus is installed first by running `uv sync` in `validator/`. Read
`docs/nexus.md` in the Nexus package — it is the grounding document for all validator implementation work.

Whenever working on validator code, double-check compliance with Nexus's best practices, coding guidelines,
requirements, and correct and optimal usage of Nexus components.

Skip reading Nexus KB for higher level tasks that do not touch the code.

### Pylon

Collect or honor `default_mechanism_id` during generation/design (default 0). When implementing
weights, pass `Settings.mechanism_id` (`MECHANISM_ID`) to both `SetWeightsBeatNode`
and `WeightSetterNode`.

Sidecar subtensor communication proxy. Nexus uses Pylon for all subtensor (blockchain) communication. The pylon
client's source code can be found and inspected in `validator/.venv`.

Skip for higher level tasks that do not touch the code.

### Observability

`envs/deployed/docker-compose.yml.jinja` ships a Prometheus-based metrics stack:
`cadvisor` (per-container metrics), `node-exporter` (host metrics), a local
`prometheus` service (image `bittensor_prometheus`) that scrapes `cadvisor`,
the host `node-exporter`, and Pylon's `/metrics` (using the Bearer token from
`PYLON_METRICS_TOKEN`, generated by `installer/install.sh.jinja`), and a
`prometheus-proxy` sidecar that remote-writes to `https://prometheus.bactensor.io`.

The template's validator does **not** expose a `/metrics` endpoint and ships no
project-specific metrics module — this is an intentional blank slate. When you
extend the validator (new payload creators, scorers, nodes, weight setters),
treat metrics as first-class and follow Nexus's own conventions: inspect the
installed Nexus package (`validator/.venv` after `uv sync`, starting from
`docs/nexus.md` and the package sources) to see how Nexus exposes and registers
metrics for its components (actors, engine...), and mirror that
approach when adding observability to your validator. Every new subsystem
should ship with at least one event counter and one latency histogram, named
consistently with the Nexus patterns you find there. If you expose a validator
`/metrics` endpoint, add it into `envs/deployed/docker-compose.yml.jinja`
scrape targets and update `installer/README.md.jinja`.

#### Distributed tracing

The validator emits OpenTelemetry traces, configured in `validator/src/validator/otel.py.jinja`
(rendered to `otel.py`) and wired in from `main()` right after `configure_logging`. Resource
attributes **deliberately carry no operator hotkey** — the observability proxy adds it downstream;
the structlog processors in `logging_config.py` stamp the same attributes onto every log line so logs
and traces correlate.

Trace export ships **disabled**: the `grafana/alloy` sidecar in `envs/deployed/docker-compose.yml.jinja`
is commented out and the validator runs with `VALIDATOR_OTEL_SDK_DISABLED=true`, because there is no
traces upstream yet. Once enabled, the sidecar tail-samples spans and forwards them to an OTLP/HTTP
upstream (`envs/deployed/alloy/config.alloy.jinja`); it then requires `TRACES_UPSTREAM_*`, as Alloy
crash-loops without an endpoint and credentials. `update_compose.sh` already keeps both
`docker-compose.yml` and `alloy/config.alloy` in sync on operator hosts.

#### Structured logging

The validator logs exclusively via `structlog`. Logging and structlog are configured in
`validator/src/validator/logging_config.py`, tunable via `VALIDATOR_LOGGING_`-prefixed
environment variables.

Optional Sentry reporting (`SENTRY_DSN`) receives structlog events via `structlog_sentry.SentryProcessor`
in the structlog chain; `main.py` drops the stdlib-integration copies of those records so each error is
reported once, with its stacktrace. Pass exceptions as `exc_info=`, not as a pre-rendered string.

Skip for higher level tasks that do not touch the code.

## localnet

Local development environment that allows running a subnet locally, as opposed to testnet or mainnet. KB
contains everything needed to set it up and operate it: templates, recipes, requirements, operational
guidelines, best practices, gotchas, and much more.

Index: knowledge/localnet/INDEX.md Localnet resources: localnet/*

Read when working on or debugging issues during development on localnet. Skip for higher level tasks that do
not touch the code.

## Coding guidelines

Location: knowledge/guidelines.coding-and-qa.md

Conventions, tooling, best practices, QA gates, comments, documentation, and more.

Read when working with any kind of code, be it validator, localnet, or any other code in this repository. Skip
for higher level tasks that do not touch the code.

## Engineering standards

Location: [engineering-standards.md](engineering-standards.md)

Rules for external service boundaries, mocks, factories and tests. Follow them in `validator/` and `miner/`. Each task
should be explicitly checked for correctness in adherence to the engineering standards.

# General hints

- use `uv` instead of `python` for managing dependencies, running scripts, entrypoints, ad-hoc code
    - `uv add ...` / `uv remove ...` / `uv sync` (+ `--all-groups`, `--all-extras`)
    - `uv run --with foo,bar ...` (with temporary dependencies)
    - `uv run python -c '...'` / `uv run some/script.py` (code or script)

# Documentation rules

Keep README.md, AGENTS.md, tests, docstrings, and code up to date and in sync. If one changes, update the
others. Whenever updated, all information, claims, guides, commands, etc. in these files must be verified and
tested. Take great care to avoid drift between these files.

- Keep documentation claims tied to code that exists in the current tree.
- Documentation describes what exists now, not its history. When you remove, retire or replace something, delete
  what the docs say about it; do not add notes that it was retired, removed, renamed or replaced. The commit and the
  pull request record the change.
- Before marking a task as done, make sure the QA gates in knowledge/guidelines.coding-and-qa.md pass.

# Local instructions

After reading this file, read `AGENTS.local.md` if it exists.

`AGENTS.local.md` may contain checkout-specific commands, environment details, and personal workflow preferences. It
must not weaken or contradict the repository-wide requirements in this file and in case of a conflict, always default
to the repository-wide rules and engineering standards.


---

Note: CLAUDE.md and .cursorrules both link to CLAUDE.md - they are all the same file. No need to re-read it.
