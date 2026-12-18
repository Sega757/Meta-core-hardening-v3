# META-CORE — Telemetry Layer & Executable Reference Core

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25356635.svg)](https://doi.org/10.5281/zenodo.25356635)
[![License: Apache-2.0](https://img.shields.io/github/license/Sega757/Meta-core-hardening-v3)](LICENSE)
[![Citation](https://img.shields.io/badge/Citation-CFF-blue)](CITATION.cff)

**A portable agent-engine reference implementation focused on deterministic state transitions, auditable execution, event-driven telemetry, and verifiable safety boundaries.**

META-CORE is a hybrid engineering repository containing:

- An **executable telemetry layer** for collecting, validating, and observing agent lifecycle events.
- An **executable reference core** implementing selected safety and state-management mechanisms.
- An **architecture specification** documenting the broader system design, architectural decisions, and planned execution components.

The repository deliberately distinguishes implemented and tested functionality from components that remain at the specification or roadmap stage.

---

## Project Status

| Component | Status | Description |
|---|---|---|
| Telemetry Transponder | Implemented | Validated, serialized event ingestion with atomic append |
| Telemetry Observer | Implemented | Trace analysis, lifecycle monitoring, anomaly indicators |
| Log synchronization | Implemented | Batched Git synchronization with locking and retry |
| Log rotation | Implemented | Lock-coordinated copy-and-truncate rotation |
| Canonicalization and hashing | Implemented | RFC 8785 JCS and SHA-256 integrity primitives |
| Loop protection | Implemented | LoopCircuitBreaker and execution safeguards |
| Capability tokens | Implemented | HMAC-based token validation |
| Knowledge Object storage | Implemented | Append-only versioned SQLite storage and integrity checks |
| State ledger | Implemented | Token verification, CAS transitions, replay protection, transactional outbox |
| Context allocation | Implemented | Waterfilling-based context budget allocation |
| Observability reference core | Implemented | TraceDAG and robust runtime anomaly detection |
| Configuration validation | Implemented | Fail-fast configuration and gateway manifest checks |
| Flow-Core / Chronos V3 | Architecture / roadmap | Broader system components documented separately |
| Node.js Execution Plane | Architecture / roadmap | Not part of the currently executable reference core |

**Important scope boundary:** the reference core is an executable implementation of selected architectural decisions (ADR-0011 through ADR-0016). It is not yet integrated into a complete autonomous agent runtime. The broader architecture is documented in `docs/ARCHITECTURE.md`.

---

## Core Design Principle

> A core does not report its state to a specific recipient. It publishes a fact through the Transponder. Any component that needs state reads the event stream.

This separates event production from observation and synchronization.

```text
                  Agent / ADK Node
                         |
                         v
                 telemetry/transponder.py
                         |
                  flock + fsync append
                         |
                         v
                  event_stream.jsonl
                         |
          +--------------+--------------+
          |              |              |
          v              v              v
       Observer       Rotation      Log Sync
       (read-only)    (archive)     (batched Git)
          |              |              |
          v              v              v
       Health /       .gz archive    Remote repository
       Diagnostics
```

The Transponder is intentionally independent of network access and Git operations. Event ingestion remains local; synchronization is handled by a separate process.

---

## Architecture

The repository is organized around two executable areas and a separate architecture specification.

### 1. Telemetry Layer

The telemetry subsystem provides a lightweight event transport and observation mechanism.

| Path | Responsibility |
|---|---|
| `telemetry/transponder.py` | Event validation, schema enforcement, enrichment, atomic append, CLI and Python API |
| `telemetry/observer.py` | Passive event-stream analysis, trace trees, handoff depth, cycles, orphan spawns, stale-core detection |
| `telemetry/log_sync.sh` | Batched Git synchronization, locking, exponential backoff, error logging |
| `telemetry/rotate.sh` | Lock-coordinated log rotation and gzip archival |
| `schemas/event_bus_payload.v1.json` | JSON Schema 2020-12 event contract |
| `deploy/systemd/` | systemd services and timers for periodic observation and synchronization |
| `examples/demo.py` | Multi-core handoff and spawn demonstration |

**Telemetry properties:**

- Local event ingestion.
- Schema-validated event payloads.
- Append-oriented event storage.
- Coordinated concurrent writes using `flock`.
- Durable append behavior using `fsync`.
- Passive observation without modifying the event stream.
- Separation of event production from remote synchronization.
- Configurable log rotation and archival.

The telemetry layer requires no third-party Python packages.

### 2. Executable Reference Core

The `src/` directory contains executable reference implementations for selected safety-related architectural decisions.

| Path | Responsibility |
|---|---|
| `src/control/validator.py` | RFC 8785 canonicalization, SHA-256 hashing, LoopCircuitBreaker, HMAC capability tokens, packet validation |
| `src/data/schema.sql` | SQLite schema, append-only Knowledge Object constraints, trusted views and integrity-related triggers |
| `src/data/store.py` | Knowledge Object persistence, restricted readers, state access and audit operations |
| `src/execution/state_ledger.py` | Capability verification, compare-and-swap state transitions, replay protection and transactional execution outbox |
| `src/observability/observer.py` | TraceDAG, RuntimeAnomalyDetector and Tier 1 observability |
| `src/config.py` | Fail-fast configuration, restricted YAML parsing and gateway manifest validation |
| `src/reasoning/context_budget.py` | Waterfilling-based context allocation with an inelastic reserve |

#### Deterministic validation

The reference core uses canonical JSON serialization based on RFC 8785 (JCS) before computing cryptographic hashes.

This provides a consistent representation for structured data before integrity checks and token-related operations.

#### State integrity

The SQLite-backed data layer implements append-oriented Knowledge Objects, versioned state records and database-level constraints.

The execution ledger provides compare-and-swap (CAS) transitions and replay protection. An execution intent is recorded through a transactional outbox mechanism.

#### Loop protection

`LoopCircuitBreaker` implements execution safeguards intended to detect and stop repeated or non-progressing execution patterns.

#### Context allocation

The context allocator uses a waterfilling strategy to distribute an available context budget while preserving a reserved allocation for inelastic requirements.

#### Observability

The reference observability implementation includes:

- Trace and span relationships.
- Durable trace-event integration.
- Runtime anomaly indicators.
- Modified Z-score / MAD-based detection.
- Huber-based robust estimation.
- Cold-start handling.

These mechanisms provide diagnostic signals; they should not be interpreted as a guarantee that every operational anomaly or unsafe behavior will be detected.

---

## Architecture Decisions

The broader architecture is documented through Architecture Decision Records (ADRs).

- `ADR-0001` through `ADR-0016` document the main architectural decisions.
- `docs/open-questions.md` tracks unresolved questions and their current status.
- The executable reference core implements selected decisions from `ADR-0011` through `ADR-0016`.

The telemetry subsystem also has its own early implementation decisions, numbered separately:

| Decision | Rationale |
|---|---|
| No Git operations inside the Transponder | Prevents network latency, Git failures and synchronization contention from affecting event ingestion |
| Conditional trace identifiers | Lifecycle and heartbeat events may omit trace context; execution events receive a root span when needed |
| Copy-and-truncate rotation under the writer lock | Coordinates rotation with active append operations |

The architecture documentation is the source of truth for the intended system design. Implementation status is described separately in the project status section.

---

## Event Contract

The telemetry event contract is defined in:

`schemas/event_bus_payload.v1.json`

The current event schema uses JSON Schema 2020-12.

### Required fields

| Field | Description |
|---|---|
| `schema` | Event schema version |
| `event_id` | Unique event identifier |
| `core_id` | Identifier of the emitting core |
| `event` | Event type |
| `timestamp` | Event timestamp |

### Supported event types

```text
CORE_STARTED
CORE_STOPPED
HEARTBEAT
STEP_STARTED
STEP_COMPLETED
STEP_FAILED
SPAWN_REQUESTED
SPAWN_COMPLETED
FATAL_ERROR
```

Execution-related events (`STEP_*` and `SPAWN_*`) carry trace and span identifiers. When the caller does not provide them, the Transponder can generate a root span.

Optional payload objects include:

- `data`
- `context_diff`
- `guardrail_state`
- `metrics`

The schema is versioned independently of the broader architecture.

---

## Requirements

### Telemetry Layer

- Python 3.10+
- Bash
- Git
- Linux or macOS
- `flock` support from util-linux or the operating system
- POSIX-compatible file locking through `fcntl`

The telemetry subsystem uses Python standard-library functionality.

### Executable Reference Core

- Python 3.12
- SQLite 3.35+
- Pydantic 2.6+

Optional cross-check dependencies:

- `jsonschema`
- `PyYAML`

Some optional validation tests are skipped when their corresponding dependencies are unavailable.

---

## Quick Start

Clone the repository:

```bash
git clone https://github.com/Sega757/Meta-core-hardening-v3.git
cd Meta-core-hardening-v3
```

### 1. Install dependencies

```bash
make install
```

The `src/` reference core requires the packages specified in `requirements.txt`. The telemetry layer itself does not require third-party Python packages.

### 2. Run tests

```bash
make test
```

The currently documented test suite contains:

- 14 telemetry tests.
- 150 reference-core tests.
- 164 tests in total.

### 3. Validate configuration

```bash
make check-config
```

This checks the gateway manifest against the configuration rules associated with ADR-0012.

### 4. Configure the environment

```bash
cp .env.example .env
```

Set `META_CORE_HMAC_SECRET` before running components that require capability-token signing or verification.

The secret is intentionally left empty in the example configuration. Do not commit real credentials or production secrets.

### 5. Run the demonstration

```bash
make demo
```

The demonstration emits sample events and runs the telemetry observer.

---

## Telemetry Usage

Set the core identifier and event log path:

```bash
export CORE_ID=core-001
export EVENT_LOG_PATH=telemetry/event_stream.jsonl
```

Emit an event through the CLI:

```bash
python3 telemetry/transponder.py \
  '{"event":"STEP_COMPLETED","execution_step":"18/42","data":{"status":"success"}}'
```

Run the observer:

```bash
python3 telemetry/observer.py --json
```

### Python API

```python
from telemetry.transponder import emit

emit({
    "event": "STEP_STARTED",
    "core_id": "core-001",
    "trace_id": tid,
    "span_id": sid,
    "parent_span_id": parent,
})
```

The Transponder validates and enriches events before appending them to the configured event stream.

---

## Deployment with systemd

The repository includes systemd service and timer definitions under:

`deploy/systemd/`

A basic deployment layout can be prepared as follows:

```bash
sudo cp -r . /opt/meta-core
sudo useradd -r metacore
sudo chown -R metacore:metacore /opt/meta-core
sudo cp deploy/systemd/* /etc/systemd/system/
sudo systemctl daemon-reload
```

Enable the periodic jobs:

```bash
sudo systemctl enable --now log-sync.timer observer.timer
```

The observer uses exit codes to communicate operational status:

| Exit code | Meaning |
|---|---|
| `0` | OK |
| `1` | WARN |
| `2` | CRITICAL |

An operator may connect the critical observer state to an external kill-switch or incident-response mechanism through systemd failure handling.

**Deployment note:** review service definitions, file permissions, environment variables, Git credentials and systemd execution restrictions before using this configuration on a production host.

---

## Security Model

META-CORE is designed around explicit validation boundaries, constrained state transitions and auditable execution records.

Implemented reference mechanisms include:

- RFC 8785 canonical JSON processing.
- SHA-256 integrity hashing.
- HMAC-based capability-token validation.
- Compare-and-swap state transitions.
- Replay protection.
- Append-oriented state persistence.
- SQLite transaction boundaries.
- Configuration validation with fail-fast behavior.
- Concurrent telemetry write coordination.
- Passive event-stream observation.

### Security boundaries and limitations

The repository is an engineering reference implementation, not a security certification.

In particular:

1. The executable reference core is not yet integrated into a complete autonomous agent runtime.
2. The broader Flow-Core, Chronos V3 and Node.js Execution Plane remain architectural or roadmap components unless explicitly implemented elsewhere in the repository.
3. HMAC capability tokens depend on the protection of the shared secret and do not provide asymmetric identity separation.
4. Local event persistence and hash verification do not independently guarantee tamper resistance against an attacker with sufficient privileges over the host.
5. Production deployments require an explicit threat model, secret-management strategy, access-control review and independent security testing.

See `SECURITY.md` for the project's security reporting policy.

---

## Repository Structure

```text
Meta-core-hardening-v3/
├── config/
├── deploy/
│   └── systemd/
├── docs/
│   ├── decisions/
│   ├── ARCHITECTURE.md
│   └── open-questions.md
├── examples/
├── schemas/
│   ├── event_bus_payload.v1.json
│   └── decision_packet.schema.json
├── src/
│   ├── control/
│   ├── data/
│   ├── execution/
│   ├── observability/
│   ├── reasoning/
│   └── config.py
├── telemetry/
│   ├── transponder.py
│   ├── observer.py
│   ├── log_sync.sh
│   └── rotate.sh
├── tests/
├── CITATION.cff
├── LICENSE
├── Makefile
├── requirements.txt
├── SECURITY.md
└── README.md
```

---

## Roadmap

The architecture documentation tracks the broader META-CORE design.

Areas of further development include:

- Integration of the reference core into a running agent runtime.
- Flow-Core orchestration and lifecycle management.
- Chronos V3 execution coordination.
- A dedicated Node.js execution-plane implementation.
- Expanded cross-component verification.
- Additional security testing and deployment hardening.
- External audit and independent reproducibility of critical guarantees.

Roadmap items are not claims of current implementation. Their status is maintained in the architecture documentation and open-questions register.

---

## Reproducibility and Verification

The repository provides executable tests and configuration checks intended to make selected architectural mechanisms independently inspectable.

To reproduce the currently documented test suite:

```bash
make install
make test
make check-config
```

For deployment-related validation, also inspect the systemd definitions and run the telemetry demonstration in the target operating-system environment.

Test results apply to the tested implementation and environment. They should not be interpreted as proof of the security of the entire proposed architecture.

---

## Citation

If you use META-CORE, its reference implementation, or its architecture in research or engineering work, please cite the archived release.

**DOI:** [10.5281/zenodo.25356635](https://doi.org/10.5281/zenodo.25356635)

The DOI identifies the archived software release. The version-independent DOI is:

[10.5281/zenodo.25356634](https://doi.org/10.5281/zenodo.25356634)

Citation metadata is maintained in [`CITATION.cff`](CITATION.cff).

---

## License

META-CORE is distributed under the **Apache License 2.0**.

See [`LICENSE`](LICENSE) for the full license text.

---

## Author

**Sergey Bogdanov**

ORCID: [0009-0002-6923-2160](https://orcid.org/0009-0002-6923-2160)

Repository: [github.com/Sega757/Meta-core-hardening-v3](https://github.com/Sega757/Meta-core-hardening-v3)

For questions, technical discussion, bug reports and proposed improvements, use the repository's GitHub Issues and Pull Requests.
