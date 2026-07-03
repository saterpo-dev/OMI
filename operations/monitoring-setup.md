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

## Phase 2: MeshCore Monitoring (WiFi TCP — zero USB)

### Soluzione: Companion WiFi TCP nativo

MeshCore Companion firmware (`companion_radio_wifi`) su ESP32/ESP32-S3 espone un server TCP
sulla rete WiFi locale. MeshMonitor si connette direttamente via LAN — nessun cavo USB al server.

**Hardware:** Heltec V4 (ESP32-S3) — supporta WiFi TCP nativamente.
**Radio designata:** HV401-PO (IU5VMI-CLI-HV401-PO)

### Setup

1. **Flash firmware WiFi companion su HV401-PO:**
   - Build flags: `WIFI_SSID="<rete-casa>"`, `WIFI_PWD="<password>"`, `TCP_PORT=5000`
   - Firmware: MeshCore `companion_radio_wifi` (v1.16.0+)
   - Il dispositivo si connette al WiFi e ascolta su TCP :5000

2. **Posizionamento:**
   - Alimentato (USB-C, no batteria), in portata della rete MeshCore
   - Connesso al WiFi casa (192.168.0.0/24)
   - IP statico assegnato via DHCP reservation su pfSense

3. **Configurare MeshMonitor:**
   - Dashboard → Sources → Add Source → MeshCore → TCP
   - Host: `192.168.0.X` (IP del Heltec V4)
   - Port: `5000`
   - MeshMonitor 4.5.1+ supporta aggiunta TCP da UI senza restart

4. **Docker Compose alternativa (env-var bootstrap):**
```yaml
services:
  meshmonitor:
    environment:
      - MESHCORE_ENABLED=true
      - MESHCORE_TCP_HOST=192.168.0.X
      - MESHCORE_TCP_PORT=5000
```

### Validazione

- Nodi MeshCore visibili nella dashboard MeshMonitor
- Telemetria (RSSI, battery, GPS) che fluisce
- Contacts e neighbours popolati

### Note

- Solo Companion class supporta TCP. Repeater è USB-only.
- La libreria Python `meshcore` (richiesta da MeshMonitor) supporta `TCPConnection`.
- RAK4631 (NRF52) NON supporta WiFi — solo Heltec V4 / ESP32-based boards.
- Alternativa fallback: `ser2net` su qualsiasi host con USB → TCP bridge (se WiFi non raggiungibile).

## Phase 3: Reticulum Monitoring (TCP, zero hardware)

### Architettura

Reticulum in Toscana non ha nodi LoRa attivi (nodi Italia: Salerno, Brescia, Treviso, Genova).
Strategia: monitoring via TCP della rete globale + watcher automatico per sapere quando attivarsi.

### Setup

1. **Deploy `rnsd` su services-hub (Docker):**
```yaml
services:
  reticulum:
    build: ./reticulum
    volumes:
      - reticulum-data:/root/.reticulum
```

Config `~/.reticulum/config`:
```ini
[reticulum]
  enable_transport = yes

[interfaces]
  [[RNS Testnet Dublin]]
    type = TCPClientInterface
    enabled = yes
    target_host = dublin.connect.reticulum.network
    target_port = 4965

  [[RNS Testnet Frankfurt]]
    type = TCPClientInterface
    enabled = yes
    target_host = frankfurt.connect.reticulum.network
    target_port = 4965
```

2. **rns-mesh-observer** nello stesso container — espone REST API per topologia e peer.

3. **Cron watcher "Reticulum Italia"** (Python, giornaliero):
   - Scrape rns.fyi / rmap.world per nodi italiani
   - Calcolo distanza geografica da Prato (43.88°N, 11.10°E)
   - Alert email se: nuovo nodo entro 150km, o corridoio Bologna-Firenze attivo
   - Logica deterministica, zero token LLM

### Evoluzione → LoRa locale

Quando il watcher segnala il momento:
- Flash RAK4631 con RNode firmware (`rnodeconf --autoinstall`)
- Collegare USB a host dedicato (Pi o services-hub con USB passthrough)
- Aggiungere `RNodeInterface` alla config Reticulum (freq 869.525 MHz, BW 125 kHz, SF 8)
- Diventare il primo nodo Reticulum LoRa in Toscana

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
