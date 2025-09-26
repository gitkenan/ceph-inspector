# Ceph Inspector

**Ceph Inspector** is a lightweight Go-based tool for querying and analyzing Ceph clusters. It fetches cluster status, CRUSH maps, and pool usage data, and exposes them through a CLI and basic HTTP API.

The goal is to provide clear insights into Ceph health and configuration for operators, with optional integrations for observability (Prometheus) and visualization (web dashboard).

---

## ✨ Features (planned milestones)

* **Milestone 1 – Core status:**

  * Fetch `ceph status` output (JSON)
  * CLI command: show cluster health (HEALTH_OK, WARN, ERR)
  * HTTP `/status` endpoint with raw JSON

* **Milestone 2 – CRUSH & pools:**

  * Fetch and parse CRUSH map (`ceph osd crush dump`)
  * Fetch pool usage stats (`ceph df`)
  * CLI/HTTP commands to display structured CRUSH tree and pool summaries

* **Milestone 3 – Checks & monitoring:**

  * Built-in health checks (e.g. OSD down, pool >80% full, replication mismatches)
  * `/metrics` endpoint exposing Prometheus-compatible metrics
  * Unit tests + CI pipeline

* **Milestone 4 – Visualization (optional):**

  * Web dashboard (vanilla JS/React) for CRUSH tree + pool stats
  * Deployable via Docker/Kubernetes

* **Milestone 5 – Stretch (optional):**

  * AI-driven “advice” endpoint that generates human-readable insights from cluster data

---

## 🚀 Getting Started

### Prerequisites

* Running Ceph cluster (local or remote)
* Go 1.22+ installed
* Access to Ceph CLI (`ceph status`, `ceph osd crush dump`, etc.)

### Build & Run (planned)

```bash
git clone https://github.com/<your-user>/ceph-inspector
cd ceph-inspector
go build ./cmd/ceph-inspector
./ceph-inspector status
```

### Run in “sample mode”

If you don’t have a cluster available, you’ll be able to run with bundled JSON files:

```bash
./ceph-inspector status --from-file samples/status.json
```

---

## 📂 Project Structure (current)

```
ceph-inspector/
├── cmd/ceph-inspector/   # CLI entrypoint scaffold
├── internal/server/      # HTTP server packages (internal-only)
├── pkg/cephclient/       # Reusable Ceph status clients and parsers
├── samples/              # Fake Ceph JSON responses for offline work
├── docs/                 # Learning notes and reference material
├── README.md
└── go.mod
```

We documented why this layout exists in `docs/LEARNING.md`. If you are coming from Python, treat `pkg/` as the home for libraries, `cmd/` as scripts, and `internal/` as code meant to stay private to this repo.

---

## 🛠 Roadmap

* [ ] Milestone 1 – Fetch & display Ceph status
* [ ] Milestone 2 – Parse CRUSH & pools
* [ ] Milestone 3 – Health checks + Prometheus metrics
* [ ] Milestone 4 – Optional web dashboard
* [ ] Milestone 5 – Optional AI analysis

---

## 📜 License

Apache 2.0 — see [LICENSE](./LICENSE).

---

## 🤝 Contributing

This is an experimental learning project. Contributions, issues, and suggestions are welcome.
