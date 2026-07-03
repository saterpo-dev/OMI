# OMI — Open Mesh Infrastructure

**The world's first open-source framework for monitoring, optimizing, and coordinating packet delivery across ANY radio network.**

OMI doesn't replace existing protocols. It doesn't transmit a single packet. It makes every radio technology work better — and work together.

---

## The Problem

Tens of thousands of radio nodes are deployed across Europe: LoRa mesh (Meshtastic, MeshCore), digital radio repeaters (DMR, D-STAR, C4FM), Reticulum transports, packet radio, and more. But this massive installed base is:

- **Uncoordinated** — every operator deploys independently, no shared optimization
- **Unmonitored** — nodes go offline and nobody notices for weeks
- **Unoptimized** — placement is random, configurations are default, coverage has gaps that simple tuning would close
- **Fragmented** — each protocol lives in isolation, no cross-network intelligence
- **Static** — no mechanism to incorporate new technologies as they emerge

The hardware exists. The community exists. The missing piece is **a framework that unifies all of them**.

## The Solution

OMI is a protocol-agnostic meta-framework that sits above ALL radio networks and provides:

1. **Universal Monitoring** — unified NOC across every protocol, normalized telemetry
2. **Cross-Transport Routing Intelligence** — determine the optimal path for packet delivery across heterogeneous networks
3. **AI-Driven Optimization** — automated recommendations for configuration, placement, and topology
4. **Hardware Certification** — standardized testing program with measured performance data
5. **Regional Methodology** — replicable deployment model exportable to any geography
6. **Open Data & Research** — the first public multi-protocol RF dataset for real-world terrain

## Why OMI is Permanent

Meshtastic may be replaced in 10 years. DMR will evolve. WiFi HaLow will emerge. New technologies we can't name today will appear. **OMI persists because it solves the meta-problem**: how to design, deploy, monitor, optimize, and coordinate ANY communication infrastructure across ANY radio technology at regional and continental scale.

Protocols are modules. The framework is permanent.

## Architecture — 7 Layers

```
┌─────────────────────────────────────────────────────────────────────┐
│  L6 — COMMUNITY & GOVERNANCE                                        │
│  Open standards, RFC process, certification program, open data       │
├─────────────────────────────────────────────────────────────────────┤
│  L5 — COMMAND & CONTROL                                              │
│  NOC dashboard, TAK Server overlay, Network-as-Code, public API      │
├─────────────────────────────────────────────────────────────────────┤
│  L4 — AI AGENTS                                                      │
│  Network Analyst, Coverage Predictor, Configuration Advisor,         │
│  Placement Optimizer, Hardware Certifier, Report Generator           │
├─────────────────────────────────────────────────────────────────────┤
│  L3 — INTELLIGENCE & OPTIMIZATION                                    │
│  RF analytics (ITM), Cross-Transport Routing Engine,                 │
│  Regional Optimizer, Anomaly Detection                               │
├─────────────────────────────────────────────────────────────────────┤
│  L2 — MONITORING & TELEMETRY                                         │
│  MeshMonitor NOC, RNS Observer, generic collectors,                  │
│  Time-Series DB, normalized telemetry schema                         │
├─────────────────────────────────────────────────────────────────────┤
│  L1 — TRANSPORT MODULES (plug-in)                                    │
│  Meshtastic, MeshCore, Reticulum, DMR, D-STAR, C4FM,                │
│  Packet Radio (AX.25), WiFi HaLow, [future: anything]               │
├─────────────────────────────────────────────────────────────────────┤
│  L0 — PHYSICAL INFRASTRUCTURE                                        │
│  Sites, antennas, power systems, enclosures, permits                 │
└─────────────────────────────────────────────────────────────────────┘
```

**Key insight:** Every protocol at L1 is a plug-in module implementing a standard interface. New technologies are added by writing a new module — the framework above L1 remains unchanged.

## Transport Modules (L1)

| Module | Protocol | Installed Base | OMI Priority |
|--------|----------|---------------|--------------|
| `omi-transport-meshtastic` | Meshtastic (LoRa mesh) | Massive (100k+ globally) | Sprint 0 |
| `omi-transport-meshcore` | MeshCore (hybrid routing) | Growing rapidly | Sprint 0 |
| `omi-transport-reticulum` | Reticulum (crypto fabric) | Early adopters | Sprint 1 |
| `omi-transport-dmr` | DMR (BrandMeister, etc.) | Massive (repeaters everywhere) | Sprint 2 |
| `omi-transport-dstar` | D-STAR (Icom) | Established | Sprint 3 |
| `omi-transport-c4fm` | C4FM/Fusion (Yaesu) | Established | Sprint 3 |
| `omi-transport-ax25` | Packet Radio (AX.25) | Legacy but present | Sprint 3 |
| `omi-transport-halow` | WiFi HaLow (802.11ah) | Emerging | Sprint 4+ |
| `omi-transport-future` | Template for anything | — | Always |

See [architecture/TRANSPORT_MODULE_SPEC.md](architecture/TRANSPORT_MODULE_SPEC.md) for the module SDK.

## Cross-Transport Routing

The true innovation: OMI determines the optimal path for packet delivery **across multiple heterogeneous networks**.

```
Example: Corsica → Prato (2026, validated)
  CLI5 (Meshtastic, coastal cliff)
    → Montalbano repeater (Meshtastic relay)
    → Gateway (Meshtastic→Reticulum bridge)
    → Reticulum TCP via WireGuard backbone
    → PON3 (Reticulum→Meshtastic bridge)
    → CLI2 Prato (delivery)

Future: Firenze → rural Mugello
  DMR hotspot (Firenze)
    → BrandMeister TG (DMR network)
    → OMI Gateway (DMR→MeshCore bridge)
    → MeshCore repeater (hilltop)
    → Companion device (delivery)
```

## Current Status

**Pilot Region: Tuscany, Italy** (Prato → Apennines → Tyrrhenian coast → Corsica)

- Meshtastic network: 4 infrastructure nodes + 7 clients, 80+ nodes visible regionally
- MeshCore network: 2 repeaters (RAK 1W) configured, deployment ready
- Reticulum: WireGuard backbone planned, multi-transport design phase
- Field validation: bidirectional messages confirmed Corsica↔Prato (200+ km)
- Founding case study: [The Corsica Paradox](field-tests/case-study-000-corsica-paradox.md)

## Getting Started

### For Network Operators
Deploy an OMI monitoring instance, connect your existing nodes, start collecting data.
→ See [operations/monitoring-setup.md](operations/monitoring-setup.md)

### For Hardware Developers
Submit hardware for OMI certification testing.
→ See [hardware/CERTIFICATION.md](hardware/CERTIFICATION.md)

### For Transport Module Developers
Write a module for a new protocol.
→ See [architecture/TRANSPORT_MODULE_SPEC.md](architecture/TRANSPORT_MODULE_SPEC.md)

### For Researchers
Access open RF propagation datasets and contribute analysis.
→ See [field-tests/](field-tests/)

### For Civil Protection / Emergency Services
Deploy a regional mesh using the OMI methodology.
→ See [operations/PILOT_TUSCANY.md](operations/PILOT_TUSCANY.md)

## Roadmap

| Sprint | Timeframe | Deliverable |
|--------|-----------|-------------|
| **0a** | Jul 2026 | Framework foundation: architecture, transport spec, vision, pilot plan |
| **0b** | Jul 2026 | Monitoring infrastructure: MeshMonitor + Meshtastic + MeshCore |
| **1** | Aug 2026 | Reticulum integration, unified TSDB, Field Report #001 baseline |
| **2** | Sep 2026 | AI Agent v1 (Network Analyst + Anomaly Detector) |
| **3** | Oct-Nov 2026 | Coverage Predictor (ITM), Placement Optimizer |
| **4** | Dec 2026 | Transport Module SDK public, DMR/D-STAR skeletons, Hardware Cert v1 |
| **5** | Q1 2027 | Public portal, open data, university/vendor outreach |
| **6** | Q2 2027 | Second pilot region, Cross-Transport Routing Engine v1 |
| **7+** | 2027-2028 | WiFi HaLow, future protocols, cloud partnerships, European scale |

## Contributing

OMI is open to everyone. Key areas:

- Network operators sharing telemetry data
- RF engineers for propagation modeling
- Software developers (Python, TypeScript)
- Hardware testers with measurement equipment
- Protocol experts for new transport modules
- Translators (we want OMI docs in every EU language)
- Universities for research collaboration

## License

Apache-2.0 — use it, fork it, build on it. Vendor-friendly by design.

## Contact

- **Founder & Maintainer**: Salvatore Terranova / IU5VMI
- **Location**: Prato, Tuscany, Italy
- **Email**: s.terranova@alfacomputersystem.com

---

*OMI: the framework that makes every radio network work better — and work together.*
