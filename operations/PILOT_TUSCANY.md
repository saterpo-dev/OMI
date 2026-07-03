# OMI Pilot: Tuscany Region

## Overview

The Tuscany pilot is OMI's first regional deployment. It serves as proof-of-concept for the entire framework: monitoring, optimization, AI analysis, and cross-transport coordination.

**Region:** Prato → Montalbano ridge → Valdarno → Tyrrhenian coast → Corsica (cross-sea validation)
**Operator:** IU5VMI (Salvatore Terranova)
**Timeline:** July 2026 — ongoing
**Status:** Sprint 0 (infrastructure setup)

## Geographic Context

```
Corsica (FR)     Tyrrhenian Sea     Coast     Montalbano    Prato Plain
  ~~~              ~~~              ~~~       (300-641m)    (50-100m)
  CLI5         200+ km LoS          |          PON1/2        PON3/4
  (test)                             |          RPT01/2       CLI1-6
                                     |
                                  Gateway
```

**Terrain challenges:**
- Prato sits in a radio shadow (Montalbano SW, Calvana NE)
- Dense urban environment raises noise floor
- Montalbano ridge is the key relay point for coastal/international traffic
- Proven: Corsica→Prato traffic confirmed despite initial "invisibility" perception

## Active Networks

### Meshtastic (LoRa 868 MHz)

| Node | Hardware | Location | Role | Status |
|------|----------|----------|------|--------|
| PON1 | RAK 1W | Collina (sito 1) | CLIENT_BASE repeater | Config OK, installato |
| PON2 | RAK 1W | Collina (sito 2) | CLIENT_BASE repeater | Config OK, installato |
| PON3 | Heltec V4 | Tetto ufficio | CLIENT_BASE | Operativo |
| PON4 | Heltec V4 | Tetto casa | CLIENT_BASE | Operativo |
| CLI1 | Station G2 | Mobile (auto/borsa) | CLIENT | Operativo |
| CLI2 | RAK4631 WBlock | Ufficio (fisso) | CLIENT + gateway | Operativo |
| CLI3 | T_ECHO | Casa (fisso) | CLIENT | Operativo |
| CLI4 | RAK4631 WisMesh | Mobile | CLIENT | Operativo |
| CLI5 | Heltec V4 | Mobile | CLIENT + MQTT GW | Operativo |
| CLI6 | Heltec V4 | Mobile | CLIENT | Operativo |

**Regional visibility:** 80+ nodes osservabili dal network (Toscana + oltre)

### MeshCore (hybrid routing, 869.618 MHz)

| Node | Hardware | Location | Role | Status |
|------|----------|----------|------|--------|
| RPT01-PO | RAK 1W | Tetto casa | Repeater | Configurato, da installare |
| RPT02-PO | RAK 1W | Tetto ufficio | Repeater | Configurato, da installare |
| HV401-PO | Heltec V4 | Mobile | Companion | Da configurare TX 17 |
| CLI-WM-PO | RAK4631 WisMesh | TBD | Companion (candidato booster) | TBD |
| CLI-WB-PO | RAK4631 WisBlock | TBD | Companion (candidato booster) | TBD |

### Reticulum

| Component | Status | Notes |
|-----------|--------|-------|
| WireGuard backbone | Pianificato | Prerequisito: pfSense casa config |
| TCPServerInterface | Pianificato | 10.99.0.1:4242 |
| LoRa transport | Futuro | Via radio condivisa con Meshtastic/MeshCore |

## Infrastructure (OMI Services)

| Service | Host | Role | Status |
|---------|------|------|--------|
| MeshMonitor | services-hub (192.168.0.11) Docker | NOC L2 | Da deployare |
| MQTT Broker | HA (192.168.0.151:1883) | Telemetry transport | Attivo |
| PostgreSQL + TimescaleDB | services-hub | TSDB | Da deployare |
| OMI API | services-hub | L5 REST interface | Sprint 1 |
| AI Agents | services-hub + Mac Studio | L4 inference | Sprint 2 |
| TAK Server | atak-core (192.168.0.22) | L5 SA overlay | Attivo (lab) |

## Pilot Phases

### Phase 1: Monitor (Sprint 0b — Luglio 2026)

**Goal:** Telemetria unificata attiva per Meshtastic + MeshCore

Steps:
1. Deploy MeshMonitor su services-hub (Docker)
2. Configurare CLI5 come gateway MQTT → MeshMonitor broker
3. Validare ricezione telemetria Meshtastic (80+ nodi regionali)
4. Configurare MeshCore TCP bridge (ser2net su Proxmox host o NUC)
5. Validare ricezione telemetria MeshCore (RPT01/RPT02 + companion)
6. Baseline: 1 settimana di dati continui, verificare completezza

**Success metrics:**
- 90%+ dei nodi noti appaiono in MeshMonitor entro 24h
- Telemetria RSSI/SNR disponibile per ogni link misurato
- Zero gap >1h nella raccolta dati (uptime collector)

### Phase 2: Baseline (Sprint 1 — Agosto 2026)

**Goal:** Field Report #001 con dati quantitativi sulla rete Toscana

Steps:
1. Raccolta dati continua 2-4 settimane
2. Aggiungere Reticulum monitoring (quando WireGuard attivo)
3. Analisi statistica: RSSI medio per link, varianza, uptime, packet loss
4. Identificare top-5 link peggiori (candidati ottimizzazione)
5. Identificare top-5 nodi con config sub-ottimale
6. Scrivere Field Report #001

**Success metrics:**
- Report con almeno 50 nodi caratterizzati
- Almeno 3 raccomandazioni concrete di ottimizzazione (config-only)
- Baseline RSSI/SNR per tutti i link PON↔PON e PON↔CLI

### Phase 3: Optimize (Sprint 2-3 — Settembre-Novembre 2026)

**Goal:** Miglioramenti misurabili senza nuovo hardware

Steps:
1. AI Agent v1 analizza dati baseline
2. Genera raccomandazioni: hop_limit, TX power, favorites, scope
3. Implementa ottimizzazioni su nodi accessibili
4. Misura miglioramenti (A/B con baseline)
5. Coverage Predictor: modello ITM calibrato su dati reali
6. Placement Optimizer: suggerisce posizioni per eventuali nuovi nodi
7. Scrivere Field Report #002 (post-ottimizzazione)

**Success metrics:**
- Almeno 1 link migliorato di >3 dB senza nuovo hardware
- Coverage Predictor con errore <6 dB vs misurazioni reali
- Almeno 2 suggerimenti AI implementati con successo

### Phase 4: Expand (Sprint 4+ — Dicembre 2026+)

**Goal:** Espandere monitoraggio a protocolli aggiuntivi + primo hardware certification

Steps:
1. Integrare modulo DMR (se repeater DMR accessibile in zona)
2. Hardware Certification v1: testare RAK 1W e Heltec V4 formalmente
3. Pubblicare risultati su portale (quando disponibile)
4. Proporre seconda regione pilota (community-driven)

## Key Performance Indicators (KPIs)

| KPI | Target Phase 1 | Target Phase 3 | Target Phase 4 |
|-----|---------------|----------------|----------------|
| Nodi monitorati | 80+ | 100+ | 150+ |
| Protocolli attivi | 2 (Meshtastic + MeshCore) | 3 (+Reticulum) | 4+ (+DMR) |
| Uptime monitoring | >95% | >99% | >99.5% |
| Link caratterizzati | 20+ | 50+ | 100+ |
| Ottimizzazioni applicate | 0 | 5+ | 15+ |
| Miglioramento medio dB | — | >2 dB | >3 dB |
| Field Reports pubblicati | 0 | 2 | 4+ |
| Hardware certificati | 0 | 0 | 2+ modelli |

## Risk Register

| Risk | Impact | Mitigation |
|------|--------|-----------|
| WireGuard non configurabile su pfSense | Blocca Reticulum + cross-site | Tailscale come alternativa temporanea |
| MeshCore MQTT non disponibile in MeshMonitor | Rallenta Phase 1 MeshCore | TCP bridge via ser2net (workaround validato) |
| services-hub risorse insufficienti | Rallenta AI agents | 8 core / 8 GB massivamente over-provisioned |
| MQTT single-point-of-failure (HA) | Perdita telemetria se HA down | MeshMonitor ha broker embedded (failover) |
| Nodi collinari offline (meteo, batteria) | Gap dati in periodi critici | Monitoraggio batteria + alert preventivi |

## Lessons from Case Study #0 (Corsica Paradox)

Applied to pilot design:
1. **Optimize before deploying** — Phase 3 BEFORE Phase 4
2. **Measure reality** — Phase 1 is pure data collection, no assumptions
3. **Configuration > Hardware** — AI Advisor focuses on config changes first
4. **Maps lie** — OMI distinguishes MQTT-presence from RF-reachability
5. **Time-series over snapshots** — continuous monitoring reveals intermittent links
