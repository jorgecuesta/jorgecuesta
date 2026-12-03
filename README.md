# Jorge S. Cuesta

Platform and infrastructure engineer. Writing code since 2011, leading engineers since 2014.
Go, Kubernetes, PostgreSQL. Remote from the Dominican Republic (UTC-4).

Earlier: manufacturing platforms at Western Digital, device diagnostics at Cisco, and five and a half years leading microservice teams at Okkralabs on Python, Node.js, Docker, Kubernetes, GCP and AWS.

Most of my work lives in organization repositories, so here is what is mine in each.

## Pocket Network Foundation — Platform and Infrastructure Engineer, Nov 2025 to present

I run the platform behind the network's public RPC service: the gateway, the metering, and the indexer that serves the public data endpoint. It carries 5–6k requests per second in production today. The Foundation's public 2026 roadmap names me on the gateway, load balancing and RelayMiner workstreams. I am a contractor, not an employee, which is its own answer about how much of this is mine.

- **[sauron](https://github.com/pokt-network/sauron)** — the gateway and load-balancing layer in front of RPC traffic: upstream routing, failover, and health checks that catch the failure that actually matters, which is an upstream answering 200 with a block ten minutes stale.
  *Used at* `api.pocket.network`, serving the free and metered tiers.
- **budgetkit** (private) — the metering and billing behind Pocket API: per-key quotas, usage accounting, and off-chain counters reconciled against on-chain settlement, across a free tier and a paid tier billed in POKT or EVM coins. Measured at 25k requests per second on a single pod, against 5–6k in production, so the metering is not the thing that falls over first.
  *See it at* [console.api.pocket.network](https://console.api.pocket.network). CLI and docs are public in [pocket-api-cli](https://github.com/pokt-network/pocket-api-cli).
- **[pocket-relay-miner](https://github.com/pokt-network/pocket-relay-miner)** — the protocol's relay miner ran as a single process and was at its ceiling. I removed the shared state so it runs as independent workers, and published the high-availability reference architecture that goes with it.
  *Run by* Pocket Network supplier operators, on their own infrastructure.
- **[pocketdex](https://github.com/pokt-network/pocketdex)** — the ecosystem's indexer. Schema and query design at terabyte scale, and a data migration with verified parity and no downtime: I built the verification before the migration and proved row-level parity across every block before anything depended on the result.
  *See it at* [data.pocket.network](https://data.pocket.network) — the GraphQL endpoint and playground it serves.
- **[igniter](https://github.com/pokt-network/igniter)** — staking operations for node runners, with Temporal workflows behind the long-running operations so a failed stake can be retried rather than reconciled by hand.
  *See it at* [staking.pocket.network](https://staking.pocket.network).
- **[poktroll](https://github.com/pokt-network/poktroll)** — RelayMiner pull requests to the protocol itself (Cosmos SDK, Go), plus Helm charts and operator tooling.

## PNYX AI — Co-Founder & CTO, Dec 2025 to present

A side venture with three co-founders, pre-launch, run outside my main hours. An LLM routing platform: users define routing profiles across local models and their own API keys, a remote layer picks the destination model per request from benchmark data, and a privacy filter running locally strips sensitive data before it leaves the machine. I own engineering and DevOps; my co-founders own the research and the product.

## POKTscan — Co-Founder & CTO, 2021 to 2026

Led a distributed engineering team for five years. Built the gateway in Go, the block explorer and its indexing strategy, the stake service on multi-region Kubernetes, and Soothe Vault. POKTscan wound down in April 2026 when its funding agreement concluded; part of the engineering team, me included, moved to the Foundation.

## My own

- **[alertmanager-discord-bridge](https://github.com/jorgecuesta/alertmanager-discord-bridge)** — Alertmanager webhooks into readable Discord embeds: one colour-coded alert showing what broke, where, and since when. Standard library only, distroless, signed releases with SBOM and provenance. Small on purpose. I got tired of unreadable alerts at 3am.

## Stack

Go, TypeScript, Python · Kubernetes, Helm, ArgoCD, HAProxy, Cloudflare · PostgreSQL, MongoDB, Redis/Valkey · Prometheus, Grafana, Alertmanager · Temporal, NATS, GraphQL, Cosmos SDK · GCP, AWS · signed releases with SBOM and provenance in CI

## Elsewhere

[LinkedIn](https://www.linkedin.com/in/jorge-s-cuesta/) · Open to platform, infrastructure or backend roles. Remote, UTC-4. Full-time or contract.
