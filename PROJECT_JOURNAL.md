# PROJECT_JOURNAL.md — OMI (Open Mesh Infrastructure)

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
