# AGENTS.md — OMI (Open Mesh Infrastructure)

> Questo workspace segue le **policy ACS Infrastructure**.
> **Fonte autorevole (leggere PRIMA di qualunque azione):**
> `~/Projects/acs-infra/docs/POLICY_AGENTI.md`

---

## 1. Identita' progetto

- **Nome:** OMI — Open Mesh Infrastructure
- **Tipo:** Framework open-source globale per monitoring, ottimizzazione e coordinamento di reti radio multi-protocollo.
- **Scope:** Meta-framework protocol-agnostic che unifica Meshtastic, MeshCore, Reticulum, DMR, D-STAR, C4FM, AX.25, WiFi HaLow e qualsiasi futuro protocollo radio in un sistema intelligente di consegna pacchetti.
- **Repository:** `saterpo-dev/OMI` (privato, futuro pubblico Apache-2.0)
- **Operatore:** IU5VMI (Salvatore Terranova)
- **Persona AI:** nessuna

---

## 2. Server target

| Alias SSH | Host / IP | OS | Ruolo | Note |
|---|---|---|---|---|
| `services-hub` | 192.168.0.11 | Ubuntu LXC | OMI Core Instance (MeshMonitor, TSDB, API, AI agents) | Proxmox LXC 111, 8 core, 8 GB RAM |
| `proxmox-home` | 192.168.0.5 | Proxmox VE | Hypervisor | Host per services-hub |
| `ha-home` | 192.168.0.151 | Alpine (HA OS) | MQTT broker (telemetry transport) | VM 103 |
| `atak-core` | 192.168.0.22 | Ubuntu | TAK Server (L5 SA overlay) | VM 104 |
| Mac Studio ufficio | localhost | macOS | Ollama inference (AI compute) | M1 Max |

---

## 3. Classificazione dati

- **Sensibilita':** `internal` (telemetria radio, posizioni nodi, config). Destinato a diventare `public` (open data) per la maggior parte.
- **Dati personali:** posizioni geografiche degli operatori (anonimizzabili). Callsign radioamatoriali (pubblici per legge).
- **Conseguenze esposizione:** basse (dati destinati alla pubblicazione). Chiavi PSK canali privati: `confidential` (mai in repo).

---

## 4. Stack tecnico

- **Linguaggi:** Python 3.12 (AI agents, API, collectors), TypeScript (portal futuro)
- **Framework:** FastAPI (OMI API), MeshMonitor (NOC)
- **Database:** PostgreSQL + TimescaleDB (telemetria), pgvector (RAG AI)
- **AI:** Groq (cloud), Ollama su Mac Studio (locale)
- **Monitoring:** MeshMonitor 4.x (Meshtastic/MeshCore), rns-mesh-observer (Reticulum)
- **Propagation:** ITM/Longley-Rice + SRTM 30m
- **Container:** Docker Compose su LXC services-hub

---

## 5. Documenti operativi

- `TODO_MASTER.md` — task aperti, roadmap Sprint 0-7+
- `PROJECT_JOURNAL.md` — cronaca operativa
- `README.md` — pitch pubblico (inglese)
- `docs/VISION.md` — white paper 20-year thesis
- `architecture/ARCHITECTURE.md` — design tecnico 7-layer
- `architecture/TRANSPORT_MODULE_SPEC.md` — SDK moduli trasporto v1.0
- `operations/PILOT_TUSCANY.md` — piano pilota regionale
- `operations/monitoring-setup.md` — guida deploy MeshMonitor
- `field-tests/case-study-000-corsica-paradox.md` — case study fondativo

---

## 6. Correlazioni

- **Meshtastic:** `~/Projects/Meshtastic` — rete LoRa mesh, nodi PON/CLI
- **MeshCore:** `~/Projects/MeshCore` — rete hybrid-routing, repeater RPT
- **Reticulum:** `~/Projects/Reticulum` — crypto transport fabric
- **Atak:** `~/Projects/Atak` — TAK Server, situational awareness (L5)
- **HomeAssistant-home:** `~/Projects/HomeAssistant-home` — MQTT broker, gateway Meshtastic
- **DigitalBrain:** `~/Projects/DigitalBrain` — pattern architetturale AI agents (reference)

---

## 7. Eccezioni rispetto a POLICY_AGENTI.md

- **§3 Staging→Produzione:** OMI e' un progetto open-source con infrastruttura self-hosted su Proxmox casa. Non esiste staging separato. Modifiche testate localmente (Docker Desktop Mac), poi deployate su services-hub.
- **§4.1 Modello sicurezza:** services-hub accesso via `tore` (ProxyJump). Futuro: `agent-ops` quando in calendario acs-infra.
- **Deploy:** `git pull` su services-hub + `docker compose up -d`. Nessun wrapper agent-deploy necessario (progetto personale/open-source).

---

## 8. Ultimo aggiornamento

- **Data:** 3 Luglio 2026
- **Stato:** Sprint 0a completato (fondazione framework). Sprint 0b prossimo (infrastruttura monitoring).
