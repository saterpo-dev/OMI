# OMI Architecture — Technical Design Document

## Design Philosophy

OMI is a **meta-framework**. It doesn't transmit a single packet. It observes, analyzes, recommends, coordinates, and routes across the systems that do.

This distinction is critical: OMI has no protocol-specific dependencies at its core. When a new radio technology emerges, OMI gains a new transport module — the framework itself remains unchanged.

## 7-Layer Model

```
┌─────────────────────────────────────────────────────────────────────┐
│  L6 — COMMUNITY & GOVERNANCE                                        │
│  RFC process, certification program, open data, partnerships,        │
│  portal, university research interface                               │
├─────────────────────────────────────────────────────────────────────┤
│  L5 — COMMAND & CONTROL                                              │
│  NOC dashboard, TAK Server (SA overlay), Network-as-Code,            │
│  OMI Public API, regional instance management                        │
├─────────────────────────────────────────────────────────────────────┤
│  L4 — AI AGENTS                                                      │
│  Network Analyst, Anomaly Detector, Coverage Predictor,              │
│  Placement Optimizer, Configuration Advisor, Hardware Certifier,     │
│  Report Generator, Transport Adapter Agent                           │
├─────────────────────────────────────────────────────────────────────┤
│  L3 — INTELLIGENCE & OPTIMIZATION                                    │
│  RF Analytics (ITM/Longley-Rice + SRTM), Cross-Transport Routing    │
│  Engine, Regional Optimizer, Anomaly Detection, link-budget calc     │
├─────────────────────────────────────────────────────────────────────┤
│  L2 — MONITORING & TELEMETRY                                         │
│  MeshMonitor (Meshtastic/MeshCore), RNS Observer (Reticulum),        │
│  Generic SNMP/API collectors, Time-Series DB (PostgreSQL +           │
│  TimescaleDB), normalized telemetry schema                           │
├─────────────────────────────────────────────────────────────────────┤
│  L1 — TRANSPORT MODULES (plug-in drivers)                            │
│  Meshtastic, MeshCore, Reticulum, DMR, D-STAR, C4FM, P25,           │
│  Packet Radio (AX.25), WiFi HaLow (802.11ah), nRF mesh,             │
│  [future: anything implementing the OMI Transport Interface]         │
├─────────────────────────────────────────────────────────────────────┤
│  L0 — PHYSICAL INFRASTRUCTURE                                        │
│  Sites (rooftops, towers, hilltops, poles), power (solar/mains),     │
│  antennas (omni/directional), enclosures, permits/authorization      │
└─────────────────────────────────────────────────────────────────────┘
```

## Layer Interactions

```
L6 publishes standards and RFCs → L5 implements them as system rules
L5 exposes APIs and dashboards → operators interact here
L4 AI agents consume L2/L3 data → produce recommendations pushed to L5
L3 analytics process normalized telemetry → feed L4 with computed insights
L2 collects from ALL L1 modules → normalizes into unified telemetry stream
L1 protocols run independently → L2 observes without interference
L0 physical reality → constrains everything above
```

Critical principle: **L2 and above are protocol-agnostic.** Only L1 transport modules and the collector layer of L2 have protocol-specific code.

---

## L1 — Transport Module Interface

Every radio protocol supported by OMI is represented as a transport module implementing a standard interface. See [TRANSPORT_MODULE_SPEC.md](TRANSPORT_MODULE_SPEC.md) for the complete SDK.

### Module Capabilities Declaration

Each module declares:
- **Identity:** name, version, protocol type, frequency band
- **Capabilities:** payload size, range, latency, encryption, relay support, power consumption
- **Telemetry sources:** how to collect data (MQTT, TCP, serial, HTTP API, SNMP)
- **Metrics provided:** what the module can report (RSSI, SNR, hops, battery, position, etc.)
- **Actions:** what can be commanded (restart, config update, channel change, etc.)

### Module Registry (planned)

| Module ID | Protocol | Band | Type | Status |
|-----------|----------|------|------|--------|
| `meshtastic` | Meshtastic | 868/915 MHz | LoRa mesh | Active |
| `meshcore` | MeshCore | 869 MHz | Hybrid-routing LoRa | Active |
| `reticulum` | Reticulum | Multi-transport | Crypto fabric | Planned |
| `dmr` | DMR | VHF/UHF | Digital voice/data | Planned |
| `dstar` | D-STAR | VHF/UHF | Digital voice/data | Planned |
| `c4fm` | C4FM/Fusion | VHF/UHF | Digital voice/data | Planned |
| `ax25` | AX.25 | VHF/UHF/HF | Packet radio | Planned |
| `halow` | WiFi HaLow | 900 MHz | 802.11ah mesh | Future |
| `nrf` | nRF mesh | 2.4 GHz | Custom mesh | Future |

---

## L2 — Monitoring & Telemetry

### Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    L2 Monitoring Layer                        │
├──────────────┬──────────────┬──────────────┬────────────────┤
│ MeshMonitor  │ RNS Observer │ DMR Monitor  │ Generic SNMP   │
│ (Meshtastic  │ (Reticulum)  │ (future)     │ /API Collector │
│  + MeshCore) │              │              │                │
├──────────────┴──────────────┴──────────────┴────────────────┤
│              Telemetry Normalization Engine                   │
│              (protocol-specific → OMI standard schema)       │
├─────────────────────────────────────────────────────────────┤
│              Time-Series Database                             │
│              PostgreSQL + TimescaleDB                         │
│              (single source of truth for all protocols)       │
├─────────────────────────────────────────────────────────────┤
│              OMI Telemetry API                                │
│              REST + WebSocket (consumed by L3/L4/L5)          │
└─────────────────────────────────────────────────────────────┘
```

### Normalized Telemetry Schema

Regardless of source protocol, all telemetry is stored in a common schema:

```sql
CREATE TABLE omi_telemetry (
    id              BIGSERIAL PRIMARY KEY,
    ts              TIMESTAMPTZ NOT NULL,
    node_id         TEXT NOT NULL,        -- protocol-prefixed: msht_!a2eb61fc
    protocol        TEXT NOT NULL,        -- meshtastic, meshcore, reticulum, dmr...
    metric_type     TEXT NOT NULL,        -- rssi, snr, battery, position, link_quality
    value_numeric   DOUBLE PRECISION,
    value_json      JSONB,
    source_node     TEXT,                 -- observer/gateway that reported this
    region_id       TEXT DEFAULT 'tuscany'
);

CREATE TABLE omi_nodes (
    node_id         TEXT PRIMARY KEY,
    protocol        TEXT NOT NULL,
    hardware        TEXT,
    firmware        TEXT,
    owner_callsign  TEXT,
    position        GEOGRAPHY(POINT, 4326),
    first_seen      TIMESTAMPTZ,
    last_seen       TIMESTAMPTZ,
    region_id       TEXT,
    config_yaml     JSONB
);

CREATE TABLE omi_links (
    id              BIGSERIAL PRIMARY KEY,
    ts              TIMESTAMPTZ NOT NULL,
    from_node       TEXT NOT NULL,
    to_node         TEXT NOT NULL,
    protocol        TEXT NOT NULL,
    rssi_dbm        REAL,
    snr_db          REAL,
    hop_count       INTEGER,
    latency_ms      INTEGER,
    packet_loss_pct REAL
);
```

### MeshMonitor as Primary NOC

MeshMonitor (Yeraze/meshmonitor) handles Meshtastic + MeshCore:
- Multi-protocol data collection via MQTT and TCP
- PostgreSQL storage for time-series telemetry
- Web dashboard with maps, graphs, alerts
- REST API for programmatic access
- Docker deployment (single command)

### Reticulum Monitoring

Community tools integrated:
- `rns-mesh-observer`: REST/WebSocket API for peer tracking, topology
- `rnstatus`, `rnpath`, `rnprobe`: CLI tools for path analysis
- Custom collector feeding normalized data to OMI TSDB

---

## L3 — Intelligence & Optimization

### RF Analytics Engine

**Propagation Model:** Irregular Terrain Model (ITM / Longley-Rice)
- Input: SRTM terrain data (30m resolution, free), antenna height, TX power, frequency, antenna gain
- Output: predicted signal strength at any point, path loss, diffraction, Fresnel zone analysis
- Validation: compared against actual RSSI from L2 telemetry
- ML correction: trained on real OMI data (model vs measured deviation)

**Link Budget Calculator:**
```
Received Power = TX Power + TX Antenna Gain - Path Loss + RX Antenna Gain
Margin = Received Power - RX Sensitivity
Link viable if Margin > 10 dB (conservative)
```

### Cross-Transport Routing Engine

The core innovation of OMI at L3:

```
Input:
  - Source node (protocol, position)
  - Destination node (protocol, position)
  - Available transports at each geographic point
  - Real-time health of each transport (from L2)
  - Transport capabilities (latency, capacity, reliability)

Processing:
  1. Build graph of all reachable nodes across all protocols
  2. Identify bridge points (gateways between protocols)
  3. Compute multi-hop, multi-protocol paths
  4. Score each path by: reliability, latency, hop count, battery impact
  5. Select optimal path (or top-N alternatives)

Output:
  - Recommended routing path
  - Expected delivery probability
  - Expected latency
  - Required gateway configurations
```

**Example routing decision:**

```
Query: Deliver message from Corsica to Prato (Jul 2026)

Available paths:
  Path A: Meshtastic → Meshtastic → Meshtastic (6 hops, all RF)
    Score: 0.7 (reliable but slow, hop-limited)
  
  Path B: Meshtastic → MQTT gateway → Internet → MQTT gateway → Meshtastic
    Score: 0.95 (fast, reliable, but requires internet backhaul)
  
  Path C: Meshtastic → Reticulum bridge → WireGuard → Reticulum → Meshtastic
    Score: 0.85 (encrypted, resilient, moderate latency)

Decision: Path B (highest score) with Path C as fallback
```

### Regional Optimizer

Analyzes a region's network holistically:
- Identifies coverage gaps (areas with no RF-validated reachability)
- Identifies configuration bottlenecks (hop limits, scope settings, TX power)
- Recommends optimization actions ranked by impact/effort ratio
- Tracks improvement over time (before/after metrics)

---

## L4 — AI Agent Architecture

Derived from DigitalBrain agent pattern, adapted for RF/telecommunications.

### Agent Roster

| Agent | Function | Input | Output | Model | Priority |
|-------|----------|-------|--------|-------|----------|
| **Network Analyst** | Continuous health scoring | L2 normalized telemetry | Health score per node/link/region, trends | Groq (llama-3.3-70b) | Sprint 2 |
| **Anomaly Detector** | Detect degradation before users notice | Time-series, weather, baselines | Alerts with root-cause hypothesis | Groq + deterministic rules | Sprint 2 |
| **Coverage Predictor** | Simulate RF coverage for new deployments | SRTM terrain + antenna specs + TX power | Predicted RSSI map, link viability | ITM compute (local) | Sprint 3 |
| **Placement Optimizer** | Recommend optimal new node locations | Current coverage + gaps + terrain | Coordinates + hardware recommendation | Genetic algorithm + LLM | Sprint 3 |
| **Configuration Advisor** | Optimize existing node settings | Telemetry + topology + protocol capabilities | Config changes (YAML) with expected improvement | Groq | Sprint 3 |
| **Hardware Certifier** | Score hardware from standardized tests | Lab measurements + field data | Certification badge + benchmark data | Deterministic + LLM report | Sprint 4 |
| **Report Generator** | Produce publications | All data sources | Field Reports, white papers, dashboards | Groq/Gemini | Sprint 4 |
| **Transport Adapter Agent** | Generate driver code for new protocols | Protocol documentation + API specs | Skeleton OMI transport module | LLM (code gen) | Sprint 4 |

### AI Stack

```
┌──────────────────────────────────────────┐
│  LLM Layer (reasoning + generation)       │
│  Cloud: Groq (fast), Gemini (fallback)    │
│  Local: Ollama on Mac Studio (sensitive)  │
├──────────────────────────────────────────┤
│  Embedding + RAG                          │
│  PostgreSQL + pgvector                    │
│  Knowledge: RF specs, datasheets,         │
│  historical field reports, protocol docs  │
├──────────────────────────────────────────┤
│  Analytics Engine                         │
│  Python + NumPy + SciPy                   │
│  Propagation (ITM), terrain analysis,     │
│  time-series anomaly detection,           │
│  graph algorithms (routing)               │
├──────────────────────────────────────────┤
│  Data Layer                               │
│  PostgreSQL + TimescaleDB (telemetry)     │
│  MQTT (real-time stream)                  │
│  MeshMonitor API (normalized access)      │
│  OMI Telemetry API (REST + WebSocket)     │
└──────────────────────────────────────────┘
```

---

## L5 — Command & Control

### NOC Dashboard
- Unified view of all monitored networks (all protocols)
- Real-time map with node health color-coding
- Alert management (anomaly notifications)
- Regional health scores
- Link quality matrix

### TAK Server Integration
- Situational awareness overlay for emergency operations
- CoT (Cursor on Target) feeds from OMI nodes
- Civil Protection coordination during events
- Bridge: OMI telemetry → CoT protocol → ATAK clients

### Network-as-Code
All OMI configurations are declarative and version-controlled:

```yaml
site:
  id: omi-pon01-prato
  name: "PRATO NODO 01"
  class: hilltop_repeater
  location:
    lat: 43.8432
    lon: 11.0012
    alt_m: 380
  power:
    type: solar
    panel_w: 20
    battery: "LiFePO4 12V 20Ah"
    autonomy_days: 10
  radios:
    - module: meshtastic
      hardware: rak_1w
      firmware: "2.7.15"
      role: CLIENT_BASE
      config:
        tx_power_dbm: 30
        hop_limit: 6
        channels:
          - name: "OMI-Tuscany"
            psk: "<managed>"
          - name: "Default"
            psk: "AQ=="
    - module: meshcore
      hardware: rak_1w
      firmware: "1.16.0"
      role: repeater
      config:
        tx_power_ui: 22
        agc_reset_interval: 500
        rxgain: true
  monitoring:
    alert_offline_min: 60
    expected_neighbors: ["omi-cli01", "omi-pon02"]
```

### OMI Public API
REST API for external consumers:
- `GET /api/v1/regions` — list monitored regions
- `GET /api/v1/regions/{id}/nodes` — nodes in region
- `GET /api/v1/nodes/{id}/telemetry` — telemetry for node
- `GET /api/v1/regions/{id}/health` — regional health score
- `GET /api/v1/routing/path?from=X&to=Y` — compute cross-transport path
- `POST /api/v1/transport-modules` — register new module

---

## L6 — Community & Governance

### Portal
- Homepage with vision, architecture, how to participate
- Live Map: global view of all monitored nodes (anonymized optional)
- Regional Reports: published Field Reports per region
- Hardware DB: certified hardware with benchmarks
- Documentation: deployment guides, SDK, API reference
- Research: open datasets, published papers
- Community: contributor directory, governance docs

### Certification Program

| Level | Requirements | Badge |
|-------|-------------|-------|
| **OMI Bronze** | Node reports telemetry to OMI instance | Monitored |
| **OMI Silver** | RF measurements verified, config OMI-compliant, 30-day uptime | Validated |
| **OMI Gold** | Reference design, full documentation, stress-tested, recommended | Certified |

### Open Data
- Anonymized telemetry datasets (per region, per protocol)
- RF propagation measurements with terrain correlation
- Link quality statistics (aggregated, privacy-safe)
- Available via API and downloadable archives
- CC-BY-4.0 license for research use

---

## Physical Infrastructure (Tuscany Pilot)

### Current Resources

```
Casa (Proxmox 192.168.0.5):
├── LXC 111 (services-hub, 192.168.0.11) ← OMI Core Instance
│   ├── MeshMonitor (PostgreSQL + web)
│   ├── RNS Observer
│   ├── OMI Telemetry API (FastAPI)
│   └── AI Agent runtime
├── VM 103 (Home Assistant, 192.168.0.151)
│   └── MQTT broker (Meshtastic gateway active)
├── VM 104 (atak-core, 192.168.0.22)
│   └── TAK Server (L5 SA overlay)
└── Radio infrastructure:
    ├── PON4 (Heltec V4, tetto casa, Meshtastic CLIENT_BASE)
    └── RPT01-PO (RAK 1W, MeshCore repeater, da installare)

Ufficio (LAN 192.168.1.0/24 + 192.168.19.0/24):
├── Mac Studio M1 Max ← Ollama inference (AI heavy compute)
├── Server staging (192.168.19.3) ← DigitalBrain (pattern reference)
├── CLI2 (RAK4631, gateway fisso)
├── PON3 (Heltec V4, tetto ufficio, Meshtastic CLIENT_BASE)
└── RPT02-PO (RAK 1W, MeshCore repeater, da installare)

Colline Montalbano:
├── PON1 (RAK 1W, ripetitore solare Meshtastic)
└── PON2 (RAK 1W, ripetitore solare Meshtastic)
```

### Connectivity
- WireGuard tunnel casa↔ufficio (prerequisite, to configure on pfSense)
- Tailscale overlay for management access
- MQTT for telemetry transport (HA broker + MeshMonitor embedded)

---

## Scalability Design

### Regional Instance Model

Each region runs its own OMI instance:

```
┌─────────────────────────────────────────────────────────┐
│  OMI Global Portal (openmesh.infrastructure)             │
│  Aggregated dashboards, global dataset, leaderboard      │
├──────────┬──────────┬──────────┬────────────────────────┤
│ Tuscany  │ Lombardy │ Alps-CH  │ ... (more regions)     │
│ instance │ instance │ instance │                         │
│ (self-   │ (self-   │ (self-   │                         │
│  hosted) │  hosted) │  hosted) │                         │
└──────────┴──────────┴──────────┴────────────────────────┘
```

- Each instance: MeshMonitor + PostgreSQL/TimescaleDB + AI agents + OMI API
- Data federation: regions share anonymized aggregates to global portal
- Methodology replication: same tools, same standards, same output format
- Local autonomy: each region self-governs, uses OMI framework freely

### Cloud Evolution Path

```
Phase 1 (now):     Self-hosted on Tore's Proxmox (LXC services-hub)
Phase 2 (pilot):   Dedicated resources on home/office infrastructure
Phase 3 (growth):  Cloud VPS (Hetzner/OVH — EU data sovereignty)
Phase 4 (scale):   Sponsored infrastructure (AWS/Aruba/Google partnership)
Phase 5 (mature):  Federated multi-region, each self-hosted or cloud
```

---

## Technology Stack Summary

| Component | Technology | Rationale |
|-----------|-----------|-----------|
| Telemetry DB | PostgreSQL + TimescaleDB | Time-series optimized, extensions for geo+vector |
| AI inference (cloud) | Groq (llama-3.3-70b) | Fast, cost-effective, good for analysis |
| AI inference (local) | Ollama (Mac Studio) | Sensitive data stays local |
| Embedding/RAG | PostgreSQL + pgvector | Single DB, no external dependencies |
| Monitoring (Mesh) | MeshMonitor | Multi-protocol, Docker, active development |
| Monitoring (RNS) | rns-mesh-observer | REST/WebSocket, topology tracking |
| Propagation model | ITM (Python splat!) | Industry standard, validated, open-source |
| Terrain data | SRTM 30m | Global, free, sufficient resolution |
| API framework | FastAPI (Python) | Async, typed, OpenAPI auto-docs |
| Dashboard | MeshMonitor web + custom | Existing for mesh, custom for unified NOC |
| Situational awareness | TAK Server | mTLS, CoT protocol, ATAK clients |
| CI/CD | GitHub Actions | Standard, free for open-source |
| Container runtime | Docker Compose | Simple, reproducible, LXC-compatible |
