# TODO_MASTER.md — OMI (Open Mesh Infrastructure)

**Ultimo aggiornamento:** 6 Luglio 2026

---

## Sprint 0a — Framework Foundation [COMPLETATO 3 Lug 2026]

- [x] Creare repository con struttura directory completa
- [x] README.md pubblico (inglese) con architettura 7-layer e roadmap
- [x] docs/VISION.md — white paper 20-year thesis
- [x] architecture/ARCHITECTURE.md — design tecnico completo
- [x] architecture/TRANSPORT_MODULE_SPEC.md — SDK moduli trasporto
- [x] operations/PILOT_TUSCANY.md — piano pilota regionale
- [x] field-tests/case-study-000-corsica-paradox.md — case study fondativo
- [x] operations/monitoring-setup.md — guida deploy MeshMonitor
- [x] TODO_MASTER.md + PROJECT_JOURNAL.md + AGENTS.md + LICENSE
- [x] Commit iniziale e push su GitHub

## Sprint WP — White Paper Enterprise [COMPLETATO 6 Lug 2026]

- [x] Recupero integrale materiale ChatGPT Corsica (10 parti, salvato in docs/CHATGPT_CORSICA_ANALYSIS_RAW.md)
- [x] Memorizzazione in MCP (4 entita: dorsale siti, nodo V3, AI architecture, reference doc)
- [x] Riscrittura completa WHITE_PAPER_OMI_IT.md (versione territorio: ARI, comuni, siti, PC, volontari — ~12 pagine)
  - Paradosso Corsica riscritto: hotel San Florent, golfo, ACK mancanti (non hop), 200km, tono professionale
  - Monitoring dettagliato: 7 agenti AI, MeshMonitor, Digital Twin, 3 livelli telemetria
  - Scope: Toscana → regioni limitrofe → nazionale (zero Europa)
  - Siti: non elencati, detto che sono gia noti (radioamatori/TV)
  - Contatto: s.terranova@icloud.com
  - Partecipazione: invito aperto senza livelli strutturati ne portale
- [x] Creazione WHITE_PAPER_OMI_IT_TECH.md (versione tecnica italiana: universita, ricerca, partner nazionali — ~10 pagine)
  - Architettura 7 livelli con schema normalizzato DB
  - Schema data pipeline completo (PostgreSQL + TimescaleDB)
  - Modello RF ITM + SRTM dettagliato
  - 7 agenti con tabella I/O
  - Digital Twin schema JSON
  - Nodo V3 reference design con diagramma
  - Opportunita tesi per livello (triennale/magistrale/PhD) — 8 temi
  - Compatibilita programmi finanziamento (Horizon, PRIN, POR FESR, ESA)
- [x] Riscrittura completa WHITE_PAPER_OMI_EN.md (International Partnership — ~10 pagine)
  - Introduzione completa OMI per chi non conosce il progetto
  - Problema → soluzione → architettura → certificazione → partnership
  - Partnership levels (Evaluation / Technical / Strategic)
  - OMI Certification Lab + Antenna Qualification Program
  - Hardware Reference Architecture (3 classi + V3 schematic)
  - Open-source community contribution guidelines
  - Governance RFC process

## Sprint 0b — Monitoring Infrastructure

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
- [ ] MeshCore gateway via WiFi TCP (Heltec V4 companion_radio_wifi)
  - Flash HV401-PO con firmware companion WiFi (build flags: WIFI_SSID, WIFI_PWD, TCP_PORT=5000)
  - Posizionare alimentato in portata rete MeshCore + WiFi casa
  - IP statico via DHCP reservation pfSense
  - MeshMonitor si connette a tcp://IP:5000 — zero USB
- [ ] Validare ricezione telemetria da entrambi i protocolli
- [ ] 1 settimana di dati baseline continui

## Sprint 1 — Unified Telemetry + Reticulum

- [ ] Reticulum monitoring via TCP (rnsd + rns-mesh-observer su services-hub, connessione testnet globale)
  - Puro software, zero hardware. `rnsd` si connette a dublin/frankfurt.connect.reticulum.network:4965
  - Monitoring: `rns-mesh-observer` fornisce REST API per topologia, peer, stato link
  - **Cron script "Reticulum Italia Watcher"** (Python, giornaliero, su services-hub)
    - Scrape rns.fyi / rmap.world API per nodi italiani
    - Calcolo distanza da Prato, alert se nodo entro 150km o corridoio Bologna-Firenze attivo
    - Notifica email/push quando è il momento di attivare Toscana
    - Zero token LLM — logica deterministica, 50 righe Python
  - LoRa locale: si aggiunge quando il watcher segnala che è il momento (RAK4631 con RNode firmware)
- [ ] TimescaleDB configurato per time-series efficiente
- [ ] OMI Telemetry API v0.1 (FastAPI, endpoint base: nodes, telemetry, links)
- [ ] Raccolta dati 2-4 settimane (tutti i protocolli disponibili)
- [ ] Analisi statistica baseline (RSSI, SNR, uptime, packet loss per link)
- [ ] Field Report #001: baseline Toscana (pubblicazione)

## Sprint 2 — AI Agent v1

- [ ] Network Analyst agent (health scoring continuo)
  - Stack: Python + Groq (llama-3.3-70b) + PostgreSQL
  - Pattern: derivato da DigitalBrain Guardian
- [ ] Anomaly Detector (degradazione, interferenze, nodi morti)
  - Regole deterministiche + LLM per root-cause analysis
- [ ] Prime ottimizzazioni config-driven applicate alla rete Prato
  - hop_limit, TX power, favorites, scope — basate su raccomandazioni AI
- [ ] Misurare miglioramenti (A/B vs baseline Sprint 1)

## Sprint 3 — RF Intelligence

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

## Sprint 4 — Transport SDK + Hardware Certification

- [ ] Transport Module SDK pubblico con documentazione completa
- [ ] Skeleton modulo DMR (se repeater accessibile in zona Prato)
- [ ] Skeleton modulo D-STAR (se disponibile)
- [ ] Hardware Certification Program v1
  - Test standard definiti (TX accuracy, RX sensitivity, thermal, battery)
  - Primi 2 modelli certificati: RAK 1W, Heltec V4
- [ ] Template module `_template/` per sviluppatori esterni

## Sprint 5 — Public Portal + Outreach

- [ ] Portale pubblico (web, hosting TBD)
  - Homepage, live map, regional reports, hardware DB, docs, research
- [ ] Open Data v1 (dataset anonimizzati CC-BY-4.0)
- [ ] White paper finale per partner
- [ ] Outreach: ARI (Associazione Radioamatori Italiani)
- [ ] Outreach: universita' (Firenze, Pisa, Bologna — facolta' TLC/informatica)
- [ ] Outreach: vendor (RAK, Heltec, LilyGo)
- [ ] Outreach: cloud provider (Hetzner, Aruba, AWS)

## Sprint 6 — Scale

- [ ] Seconda regione pilota (proposta da community)
- [ ] Cross-Transport Routing Engine v1
  - Multi-protocol path computation
  - Gateway discovery automatico
- [ ] Federated instance model (regioni connesse a portale globale)

## Sprint 7+ — Future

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
