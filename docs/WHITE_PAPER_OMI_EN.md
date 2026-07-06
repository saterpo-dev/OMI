# OMI — Open Mesh Infrastructure

## International Partnership White Paper

**Author:** Salvatore Terranova — IU5VMI
**Version:** 2.0
**Date:** July 2026
**Document license:** CC-BY-4.0
**Software license:** Apache-2.0
**Contact:** s.terranova@icloud.com

---

## 1. Executive Summary

OMI (Open Mesh Infrastructure) is an open-source framework for monitoring, optimizing, and coordinating heterogeneous radio mesh networks. It treats radio protocols as interchangeable transport modules behind a normalized interface, enabling unified analysis, cross-protocol routing, and AI-driven optimization regardless of the underlying technology.

The project operates a pilot network in Tuscany, Italy — 10+ owned infrastructure nodes, 80+ visible regional nodes, validated bidirectional communication over 200+ km (Corsica–Tuscany, multi-relay, across the Apennine mountains) — and is building the tooling and methodology to make any LoRa mesh network perform at its theoretical maximum.

This document presents OMI to international technology partners, hardware manufacturers, and open-source communities. It describes the framework architecture, the hardware reference design, the certification program, and the partnership opportunities available.

---

## 2. The Problem OMI Solves

### 2.1 A fragmented ecosystem

Over 100,000 Meshtastic nodes are active worldwide. MeshCore has grown to thousands of nodes within months of launch. Reticulum is building a dedicated community of developers and operators. LoRa mesh networks are no longer experimental — they are operational infrastructure.

Yet every network operates in isolation:

- **Protocol silos.** Meshtastic cannot communicate with MeshCore. Neither interfaces with DMR repeaters or Reticulum transport. Multiple technologies cover the same geography, invisible to each other.
- **No monitoring.** When a solar-powered repeater fails — battery depleted, firmware crash, antenna disconnected — weeks pass before anyone notices. No alerting, no dashboard, no health metrics.
- **No optimization.** Most nodes run factory defaults. Parameters like hop limit, TX power, preferred node selection, and forwarding mode are never tuned. Networks operate at 30% of their physical capacity.
- **No coordination.** Operators install where convenient, not where needed. Coverage maps show presence, not performance. Some areas have five overlapping nodes; others have none.

### 2.2 The founding observation

In summer 2026, from Corsica (200+ km across open sea and the Apennine ridge), LoRa packets successfully reached Tuscany through a multi-relay path. However, the network appeared non-functional because acknowledgements could not complete the return path — the default hop limit of 3 was exhausted before reaching the final destination.

Two software parameter changes — zero hardware cost — restored full bidirectional connectivity.

This observation crystallizes OMI's thesis: **the cheapest node is the one you don't need to install because you optimized the existing ones.**

---

## 3. What OMI Is

OMI is not a radio protocol. It is not a product. It is not a company.

OMI is a **meta-framework** that sits above all radio mesh networks and provides:

1. **Unified monitoring** — single dashboard for all protocols, normalized metrics
2. **Intelligent optimization** — AI-driven analysis that identifies sub-optimal configurations and recommends improvements
3. **Cross-protocol routing** — future capability to route packets across different protocol networks via the best available path
4. **Open datasets** — the first public longitudinal RF propagation dataset from real-world multi-protocol mesh networks in European terrain
5. **Hardware certification** — standardized testing methodology for antennas, batteries, solar panels, and complete nodes

### 3.1 Seven-layer architecture

```
Layer 6 — Community         Governance, standards, open data, RFC process
Layer 5 — Control           Dashboard, REST API, remote configuration
Layer 4 — Intelligence      Specialized AI agents, predictive models
Layer 3 — Optimization      RF propagation (ITM), routing graph, simulation
Layer 2 — Monitoring        Normalized data collection, time-series DB
Layer 1 — Transports        Meshtastic, MeshCore, Reticulum, DMR, ...
Layer 0 — Infrastructure    Physical sites, energy, hardware, antennas
```

Only Layer 1 knows individual protocols. Everything above works on normalized data. When a new technology emerges (WiFi HaLow, LoRa 2.4 GHz, anything else), a single new L1 module makes the entire framework compatible immediately.

### 3.2 Protocol as plugin

Each integrated protocol exposes a normalized interface providing:

- Node list with coordinates, role, firmware version
- Per-link metrics: RSSI (dBm), SNR (dB), packet delivery ratio
- Topology: neighbor graph
- Device telemetry: battery voltage, temperature, uptime
- Routing state: hop count, path

The framework is protocol-agnostic by design: it does not favor any technology. Protocols compete on merit; OMI measures the results.

---

## 4. AI Network Operations Center

### 4.1 Architecture

OMI's intelligence layer consists of seven specialized agents operating on a unified time-series database (PostgreSQL + TimescaleDB):

| Agent | Function | Output |
|-------|----------|--------|
| RF Agent | Link quality classification, trend analysis, degradation alerts | Per-link health score, RSSI/SNR trend, weather correlation |
| Routing Agent | Topology analysis, SPOF detection, redundancy assessment | Critical node identification, path alternatives |
| Energy Agent | Solar production, battery SoC estimation, consumption anomalies | Autonomy prediction, pre-failure alerts |
| Topological Agent | Full network graph construction, gap analysis | Coverage map, expansion opportunities ranked by impact |
| Predictive Agent | Multi-variate time-series forecasting | 30/60/90-day failure predictions |
| Planning Agent | What-if simulation using ITM + Digital Twin | New node placement recommendations with expected impact |
| Maintenance Agent | Cross-agent output correlation | Prioritized maintenance calendar |

### 4.2 Digital Twin

Every physical node has a persistent digital counterpart containing: coordinates, altitude, hardware specifications, firmware version, active configuration, installation photos, energy metrics history, maintenance log, link quality history. AI agents operate on the Digital Twin model; conclusions are validated against field measurements.

### 4.3 RF propagation modeling

Coverage prediction and planning use the **Irregular Terrain Model (ITM / Longley-Rice)** with 30m SRTM elevation data. The model is continuously calibrated against real measurements from the network, producing increasingly accurate predictions as data accumulates.

---

## 5. Hardware Reference Architecture

### 5.1 Three hardware classes

| Class | Name | Target | Example Hardware |
|-------|------|--------|-----------------|
| A | Entry | Makers, students, mobile clients | Heltec V4, SenseCAP, LilyGo T-Beam |
| B | Professional | Fixed infrastructure repeaters | RAK 1W + MPPT + 3x18650 + telemetry |
| C | Enterprise (V3) | Remote critical sites, edge NOC | Radio + RPi Zero 2W + LTE + VPN + watchdog |

### 5.2 Node Outdoor V3 — Enterprise Reference Design

The V3 is OMI's reference architecture for critical infrastructure sites:

```
┌─────────────────────────────────────────────┐
│  IP67 ENCLOSURE                             │
│                                             │
│  ┌─────────┐    ┌──────────────────┐        │
│  │ LoRa    │USB │ Raspberry Pi     │        │
│  │ SX1262  │────│ Zero 2W          │        │
│  │ (radio) │    │                  │        │
│  └─────────┘    │ ├─ LTE modem     │        │
│                 │ ├─ WireGuard VPN  │        │
│  ┌──────────┐   │ ├─ HW Watchdog   │        │
│  │ INA3221  │I2C│ ├─ AI Edge Agent │        │
│  │ 3-ch     │───│ ├─ OTA updates   │        │
│  └──────────┘   │ └─ Local logging │        │
│                 └──────────────────┘        │
│  ┌──────────┐                               │
│  │ BME680   │ I2C (temp, humidity,          │
│  └──────────┘      pressure, VOC)           │
│                                             │
│  [MPPT Controller] ←── [6-10W Solar Panel]  │
│    │                                        │
│  [3x Panasonic NCR18650GA — 10.5Ah / 38Wh] │
└─────────────────────────────────────────────┘
```

**Key capabilities:**
- Remote firmware update (OTA) without physical site access
- Full remote diagnostics via LTE + VPN tunnel
- Hardware watchdog with automatic recovery
- Triple-channel energy monitoring (solar input / battery / load)
- Environmental monitoring (temperature, humidity, pressure, air quality)
- Edge AI agent for local anomaly detection and pre-processing
- Digital Twin synchronization with central NOC

### 5.3 Telemetry sensors

| Sensor | Function | Interface | Min. Class |
|--------|----------|-----------|------------|
| MAX17048 | Li-Ion fuel gauge (voltage + SoC estimation) | I2C | B |
| INA226 | Single-channel current/voltage/power | I2C | B |
| INA3221 | Triple-channel current/voltage (solar + battery + load) | I2C | C |
| BME280 | Temperature, humidity, pressure | I2C | B |
| BME680 | Temperature, humidity, pressure, VOC | I2C | C |

### 5.4 Battery standard

After extensive field testing (2+ years operational), OMI standardizes on:

- **Cell:** Panasonic NCR18650GA (3450 mAh, excellent low-drain performance, minimal self-discharge)
- **Configuration:** 3S parallel (10.5 Ah nominal, ~38 Wh)
- **Rationale:** Proven reliability in outdoor conditions, wide availability, optimal for solar MPPT charging, appropriate form factor for compact enclosures

LiFePO4 was evaluated and rejected for standard nodes: the 12V operating voltage requires additional DC-DC conversion, the cells are physically larger, and the existing Li-Ion solution has 2+ years of proven field reliability without failures.

---

## 6. OMI Certification Program

### 6.1 Antenna Qualification Program

Every antenna used in OMI infrastructure undergoes standardized field testing:

- **Metrics:** RSSI improvement vs. reference antenna, SNR, packet delivery ratio, link stability over 7+ days
- **Conditions:** Real-world deployment (not anechoic chamber), multiple terrain types
- **Output:** Qualification report with measured data, published openly
- **Classification:** OMI Certified / OMI Qualified / Not Recommended

### 6.2 OMI Certification Lab

A permanent testing facility for:

- Antennas (gain verification, radiation pattern, durability)
- Batteries (capacity verification, cycle life, temperature behavior)
- Solar panels (real-world output vs. specifications, degradation monitoring)
- Complete nodes (power consumption, range performance, firmware stability)
- Firmware versions (regression testing, compatibility verification)

All test results are published under CC-BY-4.0. No component receives certification without measured data from real deployments.

### 6.3 Hardware Qualification List (HQL)

A maintained, public list of components that have passed OMI testing:

- Tested and measured (not just "recommended by the community")
- Includes performance data in real conditions
- Updated continuously as new products are tested
- Includes both positive and negative results (transparency)

---

## 7. Partnership Opportunities

### 7.1 For hardware manufacturers

OMI offers hardware manufacturers a unique value proposition:

**Real-world testing at scale.** Your products tested in a permanent outdoor network across diverse terrain (hills, plains, coastal, urban), with continuous monitoring and longitudinal data. Not a one-day demo — months of operational data.

**Published performance data.** Qualification reports that demonstrate your hardware's real-world capabilities with measured numbers. Differentiation from competitors through verified, independent testing.

**Feedback loop.** Direct communication channel with operators who deploy your hardware in demanding conditions. Bug reports, feature requests, and improvement suggestions from power users.

**Co-development.** Opportunity to develop or certify products specifically for the LoRa mesh infrastructure market. Joint reference designs, validation of new products before market launch.

**Community visibility.** Association with an open-source project used by amateur radio operators, researchers, emergency services, and municipalities across multiple countries. Authentic credibility, not paid sponsorship.

### 7.2 What we are NOT asking for

- We are not asking for free hardware (though evaluation units are welcome)
- We are not asking for financial sponsorship
- We are not asking for exclusive partnerships
- We are not asking you to change your products

We are offering: **a permanent, instrumented, real-world testbed for your LoRa products, with published results and a growing community of knowledgeable users.**

### 7.3 Relevant manufacturers

OMI's hardware ecosystem currently includes products from:

- **RAKwireless** — RAK4631 (nRF52840 + SX1262), RAK3401 1W booster, WisBlock ecosystem
- **Heltec** — V4 (ESP32-S3 + SX1262), Wireless Shell
- **Seeed Studio** — SenseCAP product line
- **Waveshare** — MPPT Solar Power Manager, LoRa HATs
- **Semtech** — SX1262 (the transceiver IC in virtually all LoRa mesh devices)
- **Nordic Semiconductor** — nRF52840 (MCU in RAK-based devices)
- **Panasonic** — NCR18650GA battery cells (standardized power source)
- **ALFA Network** — antennas (under qualification testing)
- **Taoglas** — antennas (candidates for qualification)

### 7.4 Partnership levels

| Level | What you provide | What you receive |
|-------|-----------------|-----------------|
| Evaluation | Hardware for testing | Published qualification report, HQL listing |
| Technical | Engineering support, pre-release hardware | Priority testing, co-developed reference designs, joint publications |
| Strategic | Long-term collaboration, joint R&D | Influence on standards, early access to research data, conference co-presentations |

---

## 8. For international open-source communities

OMI is built on and contributes back to the open-source ecosystem:

- **All software:** Apache-2.0, hosted on GitHub
- **All hardware designs:** CERN-OHL-P-2.0 (permissive open hardware license)
- **All documentation:** CC-BY-4.0
- **All datasets:** CC-BY-4.0
- **RFC process:** open to all contributors

### 8.1 How to contribute

- **Code:** monitoring tools, AI agents, protocol modules, visualization
- **Hardware:** reference designs, PCB layouts, enclosure designs
- **Data:** share your network's telemetry through OMI's normalized pipeline
- **Testing:** deploy OMI monitoring on your network, report results
- **Documentation:** translations, tutorials, deployment guides
- **Research:** publications using OMI data, methodology improvements

### 8.2 Governance

OMI follows a transparent governance model:

- **Technical decisions** via RFC process (minimum 14-day discussion period)
- **Meritocratic maintainership** based on sustained contributions
- **No single-vendor control** — the project belongs to the community
- **Decisions documented** — every significant choice has a written rationale

---

## 9. Current Status and Roadmap

### 9.1 Operational infrastructure (July 2026)

- Tuscany pilot: 10+ owned nodes (Class A+B), 80+ visible regional nodes
- Protocols integrated: Meshtastic, MeshCore (Reticulum: planned H2 2027)
- Validated range: 200+ km bidirectional (Corsica–Tuscany, multi-relay)
- Database: PostgreSQL + TimescaleDB, initial data collection active
- AI agents: RF Agent and Energy Agent prototypes operational
- Hardware: standardized Class B node design (2+ years field-proven)

### 9.2 Roadmap

| Period | Milestone |
|--------|-----------|
| H2 2026 | MeshMonitor fully operational, first continuous datasets, first Field Report |
| H1 2027 | Public API v1.0, first datasets published CC-BY-4.0, ITM calibration complete |
| H2 2027 | Node V3 reference design published, second regional pilot, first academic paper |
| 2028 | Framework v1.0 stable, community portal, Reticulum integration mature, international pilots |

---

## 10. Contact

For partnership inquiries, technical collaboration, or general information:

**Email:** s.terranova@icloud.com
**Amateur radio callsign:** IU5VMI
**Location:** Prato, Tuscany, Italy

---

*OMI — Open Mesh Infrastructure*
*The framework that makes every radio mesh network perform better — and makes them work together.*
