# Jorge S. Cuesta

Backend and systems engineer. Writing code since 2011, leading engineers since 2014.
Go, PostgreSQL, distributed systems. Remote from the Dominican Republic (UTC-4).

Open to backend, systems or platform roles. Full-time or contract.

Earlier: manufacturing platforms at Western Digital, device diagnostics at Cisco, and five and a half years leading microservice teams at Okkralabs on Python, Node.js, Docker, Kubernetes, GCP and AWS.

Most of my work lives in organization repositories, so here is what is mine in each. Each public entry links my commits or merged pull requests there, so the claim can be checked.

## Pocket Network Foundation — Senior Software Engineer, Platform, Protocol & Infrastructure, Nov 2025 to present

I run the platform behind the network's public RPC service: the gateway, the metering, and the indexer that serves the public data endpoint. It carries 5–6k requests per second in production today. The Foundation's [public roadmap](https://pocket.network/roadmap/) names me on the gateway, load balancing and RelayMiner workstreams.

- **[sauron](https://github.com/pokt-network/sauron)** — the gateway and load-balancing layer in front of RPC traffic: upstream routing, failover, and health checks that catch the failure that actually matters, which is an upstream answering 200 with a block ten minutes stale.
  *Used at* `api.pocket.network`, serving the free and metered tiers.
  *Mine:* 147 of its 151 commits — [commit list](https://github.com/pokt-network/sauron/commits?author=jorgecuesta).
- **budgetkit** (private) — the metering and billing behind Pocket API: per-key quotas, usage accounting, and off-chain counters reconciled against on-chain settlement, across a free tier and a paid tier billed in POKT or EVM coins. Measured at 25k requests per second on a single pod, against 5–6k in production, so the metering is not the thing that falls over first.
  *See it at* [console.api.pocket.network](https://console.api.pocket.network). CLI and docs are public in [pocket-api-cli](https://github.com/pokt-network/pocket-api-cli).
- **[pocket-relay-miner](https://github.com/pokt-network/pocket-relay-miner)** — the protocol's relay miner ran as a single process and was at its ceiling. I removed the shared state so it runs as independent workers, and published the high-availability reference architecture that goes with it.
  *Run by* Pocket Network supplier operators, on their own infrastructure.
  *Mine:* 337 of its 359 commits — [commit list](https://github.com/pokt-network/pocket-relay-miner/commits?author=jorgecuesta).
- **[pocketdex](https://github.com/pokt-network/pocketdex)** — the ecosystem's indexer. Schema and query design at terabyte scale, and a data migration with verified parity and no downtime: I built the verification before the migration and proved row-level parity across every block before anything depended on the result.
  *See it at* [data.pocket.network](https://data.pocket.network) — the GraphQL endpoint and playground it serves.
  *Mine:* 72 of its 156 commits, the largest share — [commit list](https://github.com/pokt-network/pocketdex/commits?author=jorgecuesta).
- **[igniter](https://github.com/pokt-network/igniter)** — staking operations for node runners, with Temporal workflows behind the long-running operations so a failed stake can be retried rather than reconciled by hand.
  *See it at* [staking.pocket.network](https://staking.pocket.network).
  *Mine:* the CI/CD pipeline from pull request to production, the Kubernetes overlays and the Docker Compose stacks, plus fixes and refactors in the middleman and provider workflows — [merged pull requests](https://github.com/pokt-network/igniter/pulls?q=is%3Apr+author%3Ajorgecuesta+is%3Amerged).
- **[poktroll](https://github.com/pokt-network/poktroll)** — the RelayMiner lived inside the protocol monorepo. I worked on it there until I rebuilt it as its own service, plus CLI commands for submitting transactions, Helm charts and operator tooling.
  *Mine:* [merged pull requests](https://github.com/pokt-network/poktroll/pulls?q=is%3Apr+author%3Ajorgecuesta+is%3Amerged).

## PNYX AI — Co-Founder & CTO, Dec 2025 to present

A side venture with three co-founders, pre-launch, run outside my main hours. An LLM routing platform: users define routing profiles across local models and their own API keys, a remote layer picks the destination model per request from benchmark data, and a privacy filter running locally strips sensitive data before it leaves the machine. I own engineering and DevOps; my co-founders own the research and the product.

- **[pocket-ml-testbench](https://github.com/pnyxai/pocket-ml-testbench)** — a test bench that scores the machine-learning suppliers staked on Pocket Network, with its apps coordinated by Temporal.
  *Mine, since 2024:* the Go requester, which is the app that performs the relays, the Pocket RPC package and the initial Temporal workflow code — [merged pull requests](https://github.com/pnyxai/pocket-ml-testbench/pulls?q=is%3Apr+author%3Ajorgecuesta+is%3Amerged).

## POKTscan — Co-Founder & CTO, 2021 to 2026

Led a distributed engineering team for five years. Built the gateway in Go, the block explorer and its indexing strategy, the stake service on multi-region Kubernetes, and Soothe Vault. POKTscan wound down in April 2026 when its funding agreement concluded; part of the engineering team, me included, moved to the Foundation.

## My own

- **[alertmanager-discord-bridge](https://github.com/jorgecuesta/alertmanager-discord-bridge)** — Alertmanager webhooks into readable Discord embeds: one colour-coded alert showing what broke, where, and since when. Standard library only, distroless, signed releases with SBOM and provenance. Small on purpose. I got tired of unreadable alerts at 3am.
- **[touchkey-notify](https://github.com/jorgecuesta/touchkey-notify)** — a Windows notification that says "touch your security key" while `gpg` inside WSL waits for it. Without it a signed `git commit` shows nothing on screen and then fails with a timeout.

## Stack

Go, TypeScript, Python · PostgreSQL, MongoDB, Redis/Valkey · Temporal, NATS, GraphQL · Kubernetes, Helm, ArgoCD, HAProxy, Cloudflare · Prometheus, Grafana, Alertmanager · GCP, AWS, Cosmos SDK · signed releases with SBOM and provenance in CI

## Elsewhere

[LinkedIn](https://www.linkedin.com/in/jorge-s-cuesta/)
