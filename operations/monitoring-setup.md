# OMI Monitoring Stack — Deployment Guide

## Overview

MeshMonitor (Yeraze/meshmonitor) is OMI's primary Network Operations Center.
It provides unified monitoring across Meshtastic, MeshCore, and MQTT from a single dashboard.

**Deployment target:** Docker container on LXC/VM (services-hub or dedicated)

## Source Connectivity Matrix

| Protocol | Connection Method | VM/LXC Compatible | Status (Jul 2026) | Notes |
|----------|------------------|-------------------|-------------------|-------|
| Meshtastic | MQTT broker (embedded or external) | Yes | Production-ready | Primary path. Gateway nodes push to MQTT, MeshMonitor subscribes. |
| Meshtastic | TCP (direct to WiFi node) | Yes | Production-ready | Alternative: direct TCP to node with WiFi (e.g. Heltec V4 with WiFi) |
| Meshtastic | Serial/BLE via bridge sidecar | Requires USB passthrough | Works | Not recommended for VM/LXC deployments |
| MeshCore | TCP companion | Yes (env-var bootstrap) | Works, not UI-friendly | Companion exposes TCP, MeshMonitor connects. Requires physical USB host. |
| MeshCore | USB direct | Requires USB passthrough | Works (UI add-source) | Not recommended for VM/LXC |
| MeshCore | MQTT | N/A | **Planned, not shipped** (as of v4.5) | Future: will be the clean VM path |

## Recommended Architecture for OMI Pilot (Tuscany)

```
┌──────────────────────────────────────────────────────────────┐
│  LXC services-hub (192.168.0.11) — Docker                    │
│                                                               │
│  ┌─────────────────────────────────────────────────────┐     │
│  │  MeshMonitor 4.x (Docker container)                  │     │
│  │  - Web UI: http://192.168.0.11:3000                  │     │
│  │  - Embedded MQTT broker: port 1883                   │     │
│  │  - PostgreSQL: port 5432 (telemetry store)           │     │
│  └────────┬────────────────────────┬────────────────────┘     │
│           │                        │                          │
│    MQTT subscribe            TCP connect                      │
│           │                        │                          │
└───────────┼────────────────────────┼──────────────────────────┘
            │                        │
            ▼                        ▼
┌─────────────────────┐   ┌──────────────────────────┐
│ Meshtastic Gateways │   │ MeshCore TCP Bridge       │
│ (WiFi → MQTT)       │   │ (physical host + USB)     │
│                     │   │                          │
│ CLI5 GWO (ufficio)  │   │ Companion USB on Proxmox │
│  192.168.1.79       │   │  host or dedicated NUC   │
│  → MQTT publish     │   │  exposes TCP :4403       │
│                     │   │                          │
│ CLI8 GW (casa)      │   │ OR: wait for MeshCore    │
│  192.168.0.x        │   │  MQTT in MeshMonitor     │
│  → MQTT publish     │   │  (roadmap, weeks/months) │
└─────────────────────┘   └──────────────────────────┘
```

## Phase 1: Meshtastic Monitoring (immediate, zero hardware)

### Prerequisites
- CLI5 GWO (ufficio) already operational in WiFi
- CLI8 GW (casa) already operational in WiFi
- MQTT broker available (HA at 192.168.0.151:1883 or MeshMonitor embedded)
- VPN casa↔ufficio (for cross-site MQTT, once subnet conflict resolved)

### Steps

1. **Deploy MeshMonitor on services-hub:**
```bash
ssh services-hub
docker pull yeraze/meshmonitor:latest
docker compose up -d
```

2. **Configure Meshtastic gateways for MQTT:**
   - CLI5 GWO: enable MQTT module → broker IP = MeshMonitor embedded broker
   - CLI8 GW: enable MQTT module → broker IP = same (via VPN or bridge)

3. **Add source in MeshMonitor:**
   - Dashboard → Sources → Add Source → MQTT
   - Point to embedded broker or external broker address
   - Configure topic filter for your network

4. **Validate:**
   - Nodes appear on map
   - RSSI/SNR telemetry flowing
   - Message delivery visible

### Expected Result
All Meshtastic nodes visible from CLI5/CLI8 gateways (80+ nodes in Tuscany) appear in MeshMonitor with real-time telemetry. This is the foundation for OMI optimization analysis.

## Phase 2: MeshCore Monitoring (requires TCP bridge or future MQTT)

### Option A: TCP bridge via physical USB host (now)

1. Connect MeshCore companion (e.g. HV401-PO Heltec V4) via USB to Proxmox host or NUC
2. Run TCP-to-serial bridge exposing companion on TCP port
3. Configure MeshMonitor env-var to connect to `tcp://proxmox-ip:4403`

### Option B: Wait for MeshCore MQTT support (cleaner, future)

MeshMonitor roadmap includes MQTT source for MeshCore. When shipped:
1. MeshCore gateway pushes to MQTT (similar to Meshtastic gateway model)
2. MeshMonitor subscribes — identical pattern to Meshtastic
3. Zero USB, fully VM-compatible

**OMI recommendation:** Start with Meshtastic monitoring (Phase 1) immediately. Add MeshCore when MQTT support ships or if TCP bridge is convenient.

## Data Retention & Storage

| Data Type | Retention | Storage |
|-----------|-----------|---------|
| Node positions | Indefinite | PostgreSQL |
| RSSI/SNR telemetry | 90 days raw, aggregated forever | PostgreSQL + time-series |
| Messages | 30 days | PostgreSQL |
| Link quality history | Indefinite (aggregated) | PostgreSQL |
| Alerts/events | 1 year | PostgreSQL |

Estimated storage: ~50 MB/month for 100 active nodes with standard telemetry intervals.

## Integration with OMI AI Agents (Phase 2+)

MeshMonitor's PostgreSQL database is the primary data source for all OMI AI agents:
- Network Analyst queries link quality tables
- Anomaly Detector reads time-series telemetry
- Placement Optimizer combines node positions with coverage gaps
- Report Generator aggregates all data into human-readable output

API access: MeshMonitor REST API provides programmatic access to all collected data.

## Hardware Requirements (services-hub LXC 111)

Current specs: 8 core, 8 GB RAM, Docker ready.

MeshMonitor requirements: minimal (Node.js app + PostgreSQL).
- CPU: 1 core sufficient for 100 nodes
- RAM: 512 MB (app) + 256 MB (PostgreSQL)
- Disk: 5 GB for 1 year of data at 100 nodes

services-hub is massively over-provisioned for this workload. No hardware purchase needed.
