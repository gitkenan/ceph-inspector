# Learning Notes

## Go Module Setup
We initialized the project with `go mod init github.com/you/ceph-inspector`. A Go module is the unit of versioning and dependency management, similar to a Python package managed by `pip`. The module path must match the repository location so `go get` and tooling can resolve imports. The resulting `go.mod` file records this path and will list dependencies as we add them.

## Directory Layout
Go projects often separate entrypoints, reusable packages, and internal helpers. We created three top-level directories:

- `cmd/ceph-inspector/` holds the CLI application. Each subdirectory under `cmd/` produces its own binary; keeping code minimal here encourages clean boundaries.
- `pkg/cephclient/` is for exported packages that could be reused by other modules. Parsing Ceph JSON or wrapping CLI calls will live here so tests can target them directly.
- `internal/server/` stores packages meant only for this module, such as the HTTP server. Go prevents other modules from importing code under `internal/`, which helps enforce encapsulation.

Keeping this structure early reinforces idiomatic Go practices while still feeling familiar to Python developers who are used to `src/` and package modules.

## Sample Data Fixtures
To explore parsing logic without a live cluster, we added JSON fixtures under `samples/` that mirror common Ceph commands:

- `status.json` approximates `ceph status -f json`, including health checks, quorum info, and PG statistics.
- `df.json` represents `ceph df -f json`, providing total capacity and per-pool usage stats for aggregation tests.
- `crushdump.json` mimics `ceph osd crush dump -f json`, detailing devices, buckets, and rules so we can validate CRUSH traversal code.

These files let you iterate on struct definitions and parsers in Go—similar to working with mocked responses in Python—while keeping the data model close to upstream documentation.
