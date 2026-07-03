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
