# PROJECT_JOURNAL.md — OMI (Open Mesh Infrastructure)

---

## 6 Luglio 2026 (sera) — Sprint WP completato: 3 white paper scritti

**Sessione:** Scrittura completa dei tre documenti white paper enterprise, con tutto il materiale della chat ChatGPT integrato.

### Documenti prodotti

1. **`docs/WHITE_PAPER_OMI_IT.md`** (versione territorio, ~12 pagine)
   - Target: ARI, comuni, province, proprietari siti, Protezione Civile, volontari
   - Apre con il Paradosso della Corsica riscritto correttamente: hotel San Florent, golfo, 200km, ACK mancanti (non hop insufficienti), tono professionale da CTO
   - Sezione monitoring dettagliata: 7 agenti AI nominati con funzione, MeshMonitor, Digital Twin, 3 livelli telemetria hardware, esempi concreti di output
   - Scope: completare Toscana → sperare regioni limitrofe → nazionale. Zero Europa.
   - Siti: non elencati, scritto che sono gia noti (stessi dei ripetitori radio/TV)
   - Partecipazione: invito aperto semplice, nessun livello, nessun portale
   - Contatto: s.terranova@icloud.com

2. **`docs/WHITE_PAPER_OMI_IT_TECH.md`** (versione tecnica italiana, ~10 pagine)
   - Target: universita, centri di ricerca, ingegneri, partner tecnici nazionali
   - Schema DB normalizzato con campi e tipi
   - Modello ITM + SRTM: parametri, output, opportunita calibrazione
   - 7 agenti AI con tabella I/O/periodicita
   - Digital Twin: schema JSON completo di esempio
   - Nodo V3: diagramma ASCII architettura, INA3221 triple-channel, capacita remote
   - 8 temi tesi per livello (triennale/magistrale/PhD)
   - Compatibilita finanziamenti: Horizon Europe, PRIN, POR FESR, ESA
   - Appendice con riferimenti tecnici (ITM paper, SX1262, SRTM, TimescaleDB)

3. **`docs/WHITE_PAPER_OMI_EN.md`** (International Partnership, ~10 pagine)
   - Target: hardware vendor internazionali, community open source, universita estere
   - Introduce OMI da zero (non assume conoscenza pregressa)
   - 7-layer architecture spiegata
   - AI NOC con 7 agenti
   - Hardware Reference Architecture (3 classi + V3 schematic)
   - OMI Certification Lab + Antenna Qualification Program
   - Partnership levels: Evaluation / Technical / Strategic
   - Lista manufacturer rilevanti (RAK, Heltec, Seeed, Waveshare, Semtech, Nordic, Panasonic, ALFA, Taoglas)
   - Sezione community open source: come contribuire, governance RFC
   - Contatto: s.terranova@icloud.com

### Direttive chiave di Tore incorporate

- Tono: servizio pubblico, concreto, non commerciale, non megalomane, professionale, dettagliato
- Versione EN deve comunque fare introduzione completa (non dare per scontato che conoscano OMI)
- Versione tecnica italiana separata per universita (non dire "per voi parliamo solo in inglese")
- Email personale icloud.com — zero riferimenti aziendali ACS
- Questi documenti sono critici: vanno scritti PRIMA di qualsiasi riga di codice
- Ogni info e direttiva deve essere memorizzata in MCP, journal, TODO

### Prossimi step

- Review di Tore sui 3 documenti
- Eventuali correzioni/integrazioni
- Sprint 0b (monitoring infrastructure) quando i WP sono approvati

---

## 6 Luglio 2026 — Recupero integrale materiale ChatGPT + preparazione riscrittura white paper

**Sessione:** Recupero, analisi e memorizzazione della conversazione completa ChatGPT (vacanza Corsica, 10 parti) per uso come base del white paper enterprise.

### Materiale recuperato e salvato

Il contenuto integrale della conversazione ChatGPT (che Tore aveva avuto durante la vacanza in Corsica) e' stato incollato in 10 parti e salvato come riferimento strutturato in:
- `/Users/tore/Projects/OMI/docs/CHATGPT_CORSICA_ANALYSIS_RAW.md` — documento di riferimento interno (non pubblico)

### Contenuto chiave estratto (10 sezioni)

1. **Strategia siti e partner:** tralicci operatori = no; siti radioamatoriali e proprietari privati = soluzione migliore; cercare partner non tralicci; dorsale regionale con gestori diversi per sito
2. **Repeater Montalbano:** coordinate 43.7995N/10.9736E (Pietramarina/San Baronto), tipo Repeater, path Flood, visibile dalla Corsica a 182km; schema dorsale Prato→Poggio Castiglioni→Montalbano→costa
3. **Hardware/batterie:** 3x Panasonic NCR18650GA (10.5Ah/38-39Wh), NON passare a LiFePO4, sistema gia funzionante 2 anni; standardizzare piattaforma come WISP professionali
4. **Telemetria 3 livelli:** L1=MAX17048+INA226+BME280, L2=INA3221 triple, L3=Pi Zero 2W+LTE+VPN (solo siti chiave)
5. **AI NOC:** 7 agenti (RF, Routing, Energy, Topological, Predictive, Planning, Maintenance); Digital Twin per ogni nodo; AI mai nel path critico
6. **LoRaWAN vs Mesh:** gateway LoRaWAN inutile per noi; Nodo V3 = Edge Node (radio + Pi + LTE + VPN + AI + Digital Twin)
7. **Draft Vision 0.1:** architettura 5 layer, principi (open source, neutralita tecnologica, protocol agnostic, federazione), hardware classes A/B/C, Antenna Qualification Program, OMI Certification Lab, partnership tecnologiche, manifesto 11 principi
8. **Fasi implementative:** 6 fasi (costituzione→integrazione→system engineering→white paper→portale→sito pilota); regola n.1 ogni scelta documentata
9. **Test preferiti Meshtastic:** BUCC ai preferiti di PON3/PON4 (solo CLIENT_BASE, una variabile alla volta)
10. **Analisi progetti esistenti:** Meshtastic=radio access layer maturo; MeshCore=secondo layer in costruzione; Reticulum=transport fabric futuro; ATAK=modulo emergenza; HA=fuori core

### MCP Memory aggiornata

4 entita create nel knowledge graph:
- `OMI-ChatGPT-Corsica-Analysis` (reference_document)
- `OMI-Dorsale-Toscana-Siti` (infrastructure_plan)
- `OMI-Nodo-V3-Enterprise` (hardware_design)
- `OMI-AI-Architecture` (software_architecture)

### Feedback critico su white paper precedente (da Tore, 3 Lug 2026)

Il white paper IT scritto nella sessione precedente aveva questi difetti gravi:
1. **Corsica Paradox:** scritto male, contraddizioni (hotel non scoglio, ACK non hop, 200km non 10km, golfo San Florent)
2. **Siti espansione:** NON elencare siti specifici, dire solo che i siti migliori sono gia noti (ripetitori radioamatoriali/TV)
3. **Monitoring:** liquidato in 2 righe con "AI" generico senza dettaglio — serve tutta l'architettura AI (7 agenti, MeshMonitor, Digital Twin)
4. **Email:** usare s.terranova@icloud.com (privata), MAI aziendale (sembrerebbe trappola commerciale)
5. **Scope geografico:** troppo Europa, poco Italia/Toscana — dire che vogliamo completare rete toscana, sperare che regioni limitrofe si uniscano, poi nazionale; Europa non interessa a nessuno
6. **Tono:** sembrava "ragazzo che ha studiato poco", servono professionalita e dettaglio

### Prossimo step

Riscrittura completa WHITE_PAPER_OMI_IT.md usando TUTTO il materiale sopra. Versione EN dopo.

---

## 3 Luglio 2026 — Fondazione progetto (Sprint 0a completato)

**Sessione:** Definizione architettura definitiva + creazione repository completo.

### Decisioni architetturali

1. **OMI e' un framework globale multi-transport per la consegna pacchetti radio, NON un progetto mesh.** I protocolli (Meshtastic, MeshCore, Reticulum, DMR, D-STAR, C4FM, AX.25, WiFi HaLow, futuri) sono moduli plug-in. Il framework e' permanente.

2. **Architettura a 7 layer:** L0 Physical → L1 Transport Modules → L2 Monitoring → L3 Intelligence → L4 AI Agents → L5 Command & Control → L6 Community. Solo L1 e parte di L2 hanno codice protocol-specific.

3. **Cross-Transport Routing Engine** (L3): il cuore dell'innovazione. Dato un pacchetto da A a B, OMI determina il percorso ottimale attraversando reti eterogenee. Analogia: "BGP delle radio".

4. **Transport Module Interface v1.0**: specifica SDK completa per integrare nuovi protocolli. Manifest YAML + Collector + Normalizer + Actions (opzionale). Node ID con prefisso protocollo (msht_, mshc_, rns_, dmr_, ecc.).

5. **Licenza Apache-2.0**: vendor-friendly, forkabile, nessun copyleft.

6. **Modello regionale esportabile**: Survey → Monitor → Analyze → Optimize → Expand → Export. Ogni regione e' un'istanza autonoma che federa dati al portale globale.

7. **AI Agent stack** derivato da DigitalBrain: 8 agenti specializzati (Network Analyst, Anomaly Detector, Coverage Predictor, Placement Optimizer, Configuration Advisor, Hardware Certifier, Report Generator, Transport Adapter Agent).

### File creati/aggiornati

- `README.md` — riscrittura completa: pitch global multi-transport, 7-layer diagram, transport module table, cross-transport routing example, roadmap
- `docs/VISION.md` — riscrittura completa: 20-year thesis, protocol-agnostic design, stakeholder value (operators, vendors, universities, civil protection, cloud providers, radio companies), network effect flywheel, governance TSC, financial sustainability, timeline globale
- `architecture/ARCHITECTURE.md` — riscrittura completa: 7-layer technical design, L2 normalized schema (SQL), L3 Cross-Transport Routing Engine con esempio, L4 AI agent roster completo, L5 Network-as-Code YAML, scalability (regional instances + cloud evolution), tech stack summary
- `architecture/TRANSPORT_MODULE_SPEC.md` — NUOVO: SDK completa per moduli trasporto v1.0, manifest YAML con esempio Meshtastic ed esempio HaLow skeleton, Python interfaces (TransportCollector, TransportNormalizer, TransportActions), node ID convention, registration workflow
- `operations/PILOT_TUSCANY.md` — NUOVO: piano pilota regionale, inventario nodi Meshtastic (10) + MeshCore (5), fasi 1-4 con success metrics e KPI, risk register, lezioni da Corsica Paradox
- `operations/monitoring-setup.md` — gia' esistente, valido per Sprint 0b
- `field-tests/case-study-000-corsica-paradox.md` — gia' esistente, validato
- `TODO_MASTER.md` — NUOVO: roadmap Sprint 0a-7+ con task concreti
- `PROJECT_JOURNAL.md` — questo file
- `AGENTS.md` — NUOVO: governance operativa per agenti AI
- `.gitignore` — NUOVO: OS, IDE, Python, Node, secrets, data

### Contesto decisionale

Il progetto nasce dall'osservazione "Corsica Paradox" (Luglio 2026): dalla Corsica, l'operatore IU5VMI ha scoperto che i messaggi arrivavano a Prato nonostante l'apparente invisibilita'. Causa: configurazione sub-ottimale (hop_limit=3, favorites mancanti), non mancanza di copertura. Questo ha dimostrato che **ottimizzare > installare nuovo hardware**.

Da questa osservazione, la visione si e' espansa: se migliaia di nodi esistono ma nessuno li coordina, serve un framework che unisca TUTTE le reti radio (non solo LoRa mesh) in un sistema intelligente di consegna pacchetti. OMI e' quel framework.

### Stato fine sessione

Sprint 0a: **COMPLETATO** (tutti i file fondamentali scritti).
Prossimo: Sprint 0b (infrastruttura monitoring — WireGuard + MeshMonitor deploy).

---

## 3 Luglio 2026 — Sessione 2: Sicurezza + definizione Sprint 0b operativo

**Sessione:** Fix sicurezza `gh` CLI + definizione concreta prossimi passi implementativi.

### Sicurezza — fix bypass 1Password

1. **Problema identificato:** `gh` CLI aveva un token OAuth nel keyring macOS che consentiva push su GitHub senza autorizzazione biometrica 1Password. Bypass completo del modello di sicurezza.
2. **Fix applicato:** `gh auth logout` — token rimosso dal keyring.
3. **Verifica completa:** nessun altro canale bypass presente (no `GH_TOKEN` env, no `.netrc`, no git credential helper, no `.git-credentials`, no macOS Keychain entry per github.com).
4. **Stato post-fix:** l'unica strada per pushare su GitHub o connettersi ai server è SSH → 1Password IdentityAgent → biometria Tore. Tutti gli host (ufficio + casa) confermati con `IdentityAgent` 1Password.
5. **`gh auth login` non può essere eseguito da un agente** — richiede flusso browser interattivo.

### Decisioni architetturali Sprint 0b

1. **MeshCore gateway WiFi TCP (no USB su Proxmox):**
   - Heltec V4 (HV401-PO) flashato con firmware `companion_radio_wifi`
   - Si connette al WiFi casa, espone TCP :5000
   - MeshMonitor si collega via rete — zero cavi USB sul server
   - Documentato in `operations/monitoring-setup.md` Phase 2 (riscritto)

2. **Reticulum: TCP prima, LoRa dopo:**
   - `rnsd` su services-hub connesso alla testnet globale via TCP (immediato, zero hardware)
   - Cron script "Reticulum Italia Watcher" monitora rmap.world/rns.fyi per nuovi nodi italiani
   - Alert quando nodo appare entro 150km da Prato o corridoio Bologna-Firenze si attiva
   - LoRa locale (RAK4631 con RNode firmware) si aggiunge quando il watcher segnala il momento
   - Decisione: NO agente AI per 4 nodi — logica deterministica sufficiente

3. **Infrastruttura: tutto su services-hub LXC 111 (Docker), zero VM nuove:**
   - LXC 111: 8 core, 8 GB RAM, Docker ready — sovradimensionato per il carico
   - Stack OMI: docker-compose con MeshMonitor + PostgreSQL + Reticulum + watcher
   - Stima risorse: ~1.5 core, ~1.2 GB RAM (margine 80%+)
   - Scalabilità: si aumentano risorse LXC a caldo se necessario
   - VM dedicata solo se Sprint 2 (AI Agents) richiede più risorse — non prima

4. **Rimossi tempi inventati dal TODO_MASTER.md** — gli sprint hanno sequenza logica, il ritmo lo decide Tore.

### Prossima sessione (Sprint 0b implementazione)

Operazioni Tore (fisiche):
- Flashare HV401-PO con firmware MeshCore `companion_radio_wifi` (WIFI_SSID, WIFI_PWD, TCP_PORT=5000)
- Posizionare alimentato in portata rete MeshCore + WiFi casa
- Assegnare IP statico via DHCP reservation pfSense

Operazioni agente (su services-hub, richiede 1Password):
- Deploy docker-compose OMI (MeshMonitor + Reticulum stack)
- Configurare MeshMonitor: source MQTT (Meshtastic GW8) + source TCP (MeshCore HV401-PO)
- Configurare rnsd con connessione testnet TCP
- Scrivere e attivare watcher cron Reticulum Italia
- Validare ricezione telemetria da entrambi i protocolli
