# TODO_MASTER.md — OMI (Open Mesh Infrastructure)

**Ultimo aggiornamento:** 3 Luglio 2026

---

## Sprint 0a — Framework Foundation (Luglio 2026) [IN CORSO]

- [x] Creare repository con struttura directory completa
- [x] README.md pubblico (inglese) con architettura 7-layer e roadmap
- [x] docs/VISION.md — white paper 20-year thesis
- [x] architecture/ARCHITECTURE.md — design tecnico completo
- [x] architecture/TRANSPORT_MODULE_SPEC.md — SDK moduli trasporto
- [x] operations/PILOT_TUSCANY.md — piano pilota regionale
- [x] field-tests/case-study-000-corsica-paradox.md — case study fondativo
- [x] operations/monitoring-setup.md — guida deploy MeshMonitor
- [x] TODO_MASTER.md + PROJECT_JOURNAL.md + AGENTS.md + LICENSE
- [ ] Commit iniziale e push su GitHub

## Sprint 0b — Monitoring Infrastructure (Luglio 2026)

- [ ] WireGuard tunnel casa↔ufficio attivo (pfSense)
  - Prossimo step: configurare WireGuard su pfSense casa (192.168.0.254)
  - Endpoint ufficio: pfSense ufficio (192.168.1.254)
  - Network: 10.99.0.0/30, UDP 51820
- [ ] Deploy MeshMonitor su services-hub (LXC 111, Docker)
  - `docker pull yeraze/meshmonitor:latest`
  - PostgreSQL + web UI su porta 3000
- [ ] Configurare CLI5 come MQTT gateway → MeshMonitor broker
  - Attualmente connesso a HA (192.168.0.151:1883)
  - Opzione: MeshMonitor si sottoscrive allo stesso broker HA (multi-subscriber OK)
- [ ] MeshCore TCP bridge per MeshMonitor
  - Opzione A: ser2net su Proxmox host (companion USB → TCP :4403)
  - Opzione B: attendere MeshCore MQTT in MeshMonitor (roadmap upstream)
- [ ] Validare ricezione telemetria da entrambi i protocolli
- [ ] 1 settimana di dati baseline continui

## Sprint 1 — Unified Telemetry + Reticulum (Agosto 2026)

- [ ] Reticulum monitoring integrato (rns-mesh-observer o custom collector)
- [ ] TimescaleDB configurato per time-series efficiente
- [ ] OMI Telemetry API v0.1 (FastAPI, endpoint base: nodes, telemetry, links)
- [ ] Raccolta dati 2-4 settimane (tutti i protocolli disponibili)
- [ ] Analisi statistica baseline (RSSI, SNR, uptime, packet loss per link)
- [ ] Field Report #001: baseline Toscana (pubblicazione)

## Sprint 2 — AI Agent v1 (Settembre 2026)

- [ ] Network Analyst agent (health scoring continuo)
  - Stack: Python + Groq (llama-3.3-70b) + PostgreSQL
  - Pattern: derivato da DigitalBrain Guardian
- [ ] Anomaly Detector (degradazione, interferenze, nodi morti)
  - Regole deterministiche + LLM per root-cause analysis
- [ ] Prime ottimizzazioni config-driven applicate alla rete Prato
  - hop_limit, TX power, favorites, scope — basate su raccomandazioni AI
- [ ] Misurare miglioramenti (A/B vs baseline Sprint 1)

## Sprint 3 — RF Intelligence (Ottobre-Novembre 2026)

- [ ] Coverage Predictor con ITM/Longley-Rice
  - Input: SRTM 30m + parametri antenna + TX power
  - Validazione: confronto con RSSI reali da L2
  - Target errore: <6 dB vs misurazioni
- [ ] Placement Optimizer
  - Algoritmo genetico per posizionamento ottimale nuovi nodi
  - Constraint: terreno accessibile, potenza solare, permessi
- [ ] Configuration Advisor agent
  - Suggerisce config YAML per ogni nodo basate su topologia
- [ ] Field Report #002 (post-ottimizzazione, con metriche before/after)

## Sprint 4 — Transport SDK + Hardware Certification (Dicembre 2026)

- [ ] Transport Module SDK pubblico con documentazione completa
- [ ] Skeleton modulo DMR (se repeater accessibile in zona Prato)
- [ ] Skeleton modulo D-STAR (se disponibile)
- [ ] Hardware Certification Program v1
  - Test standard definiti (TX accuracy, RX sensitivity, thermal, battery)
  - Primi 2 modelli certificati: RAK 1W, Heltec V4
- [ ] Template module `_template/` per sviluppatori esterni

## Sprint 5 — Public Portal + Outreach (Q1 2027)

- [ ] Portale pubblico (web, hosting TBD)
  - Homepage, live map, regional reports, hardware DB, docs, research
- [ ] Open Data v1 (dataset anonimizzati CC-BY-4.0)
- [ ] White paper finale per partner
- [ ] Outreach: ARI (Associazione Radioamatori Italiani)
- [ ] Outreach: universita' (Firenze, Pisa, Bologna — facolta' TLC/informatica)
- [ ] Outreach: vendor (RAK, Heltec, LilyGo)
- [ ] Outreach: cloud provider (Hetzner, Aruba, AWS)

## Sprint 6 — Scale (Q2 2027)

- [ ] Seconda regione pilota (proposta da community)
- [ ] Cross-Transport Routing Engine v1
  - Multi-protocol path computation
  - Gateway discovery automatico
- [ ] Federated instance model (regioni connesse a portale globale)

## Sprint 7+ — Future (2027-2028)

- [ ] WiFi HaLow transport module (quando hardware disponibile EU)
- [ ] Satellite IoT module (Swarm/Kineis)
- [ ] Integrazione nuovi protocolli emergenti
- [ ] Cloud partnership per hosting sponsored
- [ ] Scala europea (10+ paesi)
- [ ] Governance TSC completa (3+ membri)

---

## Backlog (non schedulato)

- [ ] CONTRIBUTING.md con guidelines dettagliate
- [ ] CI/CD pipeline (GitHub Actions: lint, test, docs build)
- [ ] Gamification: contribution scoring per operatori
- [ ] Mobile app per field operators (PWA)
- [ ] Integration con Civil Protection (esercitazioni)
- [ ] Training program per emergency services
- [ ] Multi-language documentation (IT, DE, FR, ES)
