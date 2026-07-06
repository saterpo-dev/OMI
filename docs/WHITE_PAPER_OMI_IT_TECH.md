# OMI — Open Mesh Infrastructure

## Documento Tecnico per Universita' e Partner di Ricerca

**Autore:** Salvatore Terranova — IU5VMI
**Versione:** 1.0
**Data:** Luglio 2026
**Licenza documento:** CC-BY-4.0
**Licenza software:** Apache-2.0
**Contatto:** s.terranova@icloud.com

---

## 1. Abstract

OMI (Open Mesh Infrastructure) e' un framework open source per il monitoraggio, l'ottimizzazione e la coordinazione di reti radio mesh eterogenee. Il progetto tratta i protocolli radio come moduli intercambiabili dietro un'interfaccia normalizzata, consentendo l'analisi unificata di reti che utilizzano stack tecnologici differenti (LoRa, frequency-hopping, crypto-transport).

Questo documento presenta l'architettura tecnica, la pipeline di raccolta e analisi dati, il modello di intelligenza artificiale distribuita, e le opportunita' di ricerca che il framework offre alla comunita' accademica e ai partner tecnici italiani.

---

## 2. Contesto e motivazione scientifica

### 2.1 Lo stato dell'arte

Le reti radio mesh a lungo raggio (LoRa 868 MHz, sub-GHz ISM) hanno raggiunto una massa critica operativa in Europa: Meshtastic conta oltre 100.000 nodi attivi, MeshCore e' cresciuto a migliaia di nodi in meno di un anno, Reticulum sta costruendo una comunita' di sviluppatori e operatori esperti.

Nonostante questa crescita, la letteratura scientifica su reti mesh LoRa in ambiente reale e' carente in tre aree fondamentali:

1. **Dati di propagazione multi-protocollo longitudinali.** I dataset pubblici di misurazioni RF in ambiente operativo reale (non testbed controllato) sono praticamente inesistenti. Le pubblicazioni esistenti si basano su campagne di misura limitate nel tempo (ore, giorni) e nello spazio (singolo link).

2. **Modelli di ottimizzazione distribuita.** La configurazione delle reti mesh e' oggi empirica. Non esistono modelli validati che correlino parametri di rete (hop limit, TX power, selezione nodi preferiti, duty cycle) con metriche di prestazione misurate in condizioni operative.

3. **Interoperabilita' cross-protocol.** Nessun framework pubblico affronta il problema dell'instradamento ottimale tra reti eterogenee che condividono la stessa banda ISM ma utilizzano modulazioni, codifiche e stack di routing incompatibili.

### 2.2 Evidenza sperimentale: il caso Corsica–Prato

Il progetto nasce da un'osservazione empirica documentata: un collegamento LoRa 868 MHz su distanza di 200+ km (Corsica–Toscana) funzionava fisicamente (pacchetti consegnati unidirezionalmente) ma appariva non funzionante a causa di parametri di configurazione sub-ottimali (hop limit insufficiente per percorso multi-relay attraverso dorsale appenninica).

La correzione di due parametri software — senza alcuna modifica hardware — ha ripristinato la connettivita' bidirezionale. Questo caso dimostra quantitativamente il gap tra capacita' fisica della rete e prestazione operativa effettiva, e motiva lo sviluppo di strumenti di analisi e ottimizzazione sistematici.

---

## 3. Architettura a sette livelli

OMI e' strutturato come stack modulare a sette livelli indipendenti:

```
Livello 6 — Comunita'        Governance, standard, dati aperti, RFC
Livello 5 — Controllo        Dashboard, API REST, configurazione remota
Livello 4 — Intelligenza     Agenti AI specializzati, modelli predittivi
Livello 3 — Ottimizzazione   Propagazione RF (ITM), routing graph, simulazione
Livello 2 — Monitoraggio     Raccolta dati normalizzata, time-series DB
Livello 1 — Trasporti        Meshtastic, MeshCore, Reticulum, DMR, ...
Livello 0 — Infrastruttura   Siti fisici, energia, hardware, antenne
```

### 3.1 Interfaccia del modulo di trasporto (L1)

Ogni protocollo integrato espone un'interfaccia normalizzata che fornisce:

- Lista nodi con coordinate, ruolo, firmware version
- Metriche per-link: RSSI (dBm), SNR (dB), packet delivery ratio
- Topologia: grafo dei vicini (neighbor info)
- Telemetria dispositivo: tensione batteria, temperatura, uptime
- Stato routing: hop count, percorso

Il modulo puo' essere passivo (solo lettura telemetria broadcast) o attivo (capacita' di iniettare configurazioni). OMI fase 1 opera esclusivamente in modalita' passiva.

### 3.2 Data pipeline (L2)

```
Nodo radio → Telemetria broadcast/MQTT → Collector → Normalizzazione
    → PostgreSQL + TimescaleDB (hypertable per nodo, retention 2 anni)
    → Materialized views per aggregazioni orarie/giornaliere
```

Schema normalizzato (estratto):

| Campo | Tipo | Descrizione |
|-------|------|-------------|
| `ts` | timestamptz | Timestamp campione |
| `node_id` | text | Identificativo univoco nodo |
| `protocol` | enum | meshtastic, meshcore, reticulum |
| `peer_id` | text | Nodo peer (per metriche link) |
| `rssi_dbm` | float4 | Potenza segnale ricevuto |
| `snr_db` | float4 | Rapporto segnale/rumore |
| `hop_count` | int2 | Salti verso peer |
| `pdr` | float4 | Packet Delivery Ratio (finestra 1h) |
| `v_bat` | float4 | Tensione batteria (V) |
| `v_solar` | float4 | Tensione pannello solare (V) |
| `i_load_ma` | float4 | Corrente di carico (mA) |
| `temp_c` | float4 | Temperatura interna (°C) |

Retention policy: dati grezzi 90 giorni, aggregati orari 2 anni, aggregati giornalieri indefiniti.

### 3.3 Modellazione RF (L3)

Per la predizione di copertura e la pianificazione, OMI utilizza il modello **Irregular Terrain Model (ITM / Longley-Rice)** con dati altimetrici SRTM a risoluzione 30m.

Parametri del modello:
- Frequenza: 868.0 MHz (EU ISM sub-GHz)
- Altezze antenna: configurabili per nodo (tipico 5-15m per infrastruttura, 1.5m per client)
- Profilo terreno: estratto da SRTM lungo il great-circle path
- Clutter: modelli statistici per foresta, urbano, suburbano
- Polarizzazione: verticale
- Percentuale tempo/locazione/situazione: configurabile per scenario (tipico 50/50/50 per planning, 90/90/90 per worst-case)

Output: loss prediction (dB) per ogni coppia nodo-nodo, confrontata con misurazioni reali per calibrazione continua del modello.

**Opportunita' di ricerca:** calibrazione ITM con dataset OMI multi-mese per terreno toscano (collinare, pianura alluvionale, costa); confronto con modelli alternativi (Okumura-Hata, COST-231).

---

## 4. Sistema di intelligenza distribuita (L4)

### 4.1 Architettura degli agenti

Il livello di intelligenza e' composto da sette agenti specializzati che operano sul database unificato. Ogni agente e' un processo indipendente con input/output definiti.

| Agente | Input | Output | Periodicita' |
|--------|-------|--------|--------------|
| RF Agent | RSSI, SNR, PDR per-link | Classificazione qualita' link, trend, alert degrado | Continua |
| Routing Agent | Grafo topologico, hop count, latenza | SPOF detection, ridondanza, suggerimenti percorsi | Ogni 15 min |
| Energy Agent | V_bat, V_solar, I_load, temperatura | SoC stimato, autonomia residua, alert pre-failure | Ogni 5 min |
| Topological Agent | Grafo completo, coordinate, altimetria | Mappa copertura, gap analysis, espansione ottimale | Giornaliera |
| Predictive Agent | Serie storiche complete | Previsione guasti 30/60/90 giorni | Giornaliera |
| Planning Agent | Gap analysis + ITM predictions + vincoli | Raccomandazioni installazione nuovi nodi | Su richiesta |
| Maintenance Agent | Output tutti gli agenti | Calendario manutenzione, priorita' interventi | Settimanale |

### 4.2 Stack tecnologico agenti

- **Linguaggio:** Python 3.12
- **Analisi numerica:** NumPy, SciPy, scikit-learn
- **Grafi:** NetworkX (analisi topologica, centralita', betweenness)
- **Propagazione RF:** ITM binding Python (splat! o equivalent)
- **LLM (opzionale, per report natural language):** Groq (Llama 3.3 70B) / Gemini Flash / Ollama locale
- **Orchestrazione:** task scheduler interno (no Celery in fase 1)
- **Output:** JSON structured + natural language report (italiano/inglese)

### 4.3 Digital Twin

Ogni nodo fisico ha un corrispondente oggetto digitale persistente nel database:

```json
{
  "node_id": "!362d5ef4",
  "name": "PRATO NODO 01",
  "protocol": "meshtastic",
  "hardware": "RAK3401 1W + RAK13302",
  "firmware": "2.7.15",
  "coordinates": {"lat": 43.8XXX, "lon": 10.9XXX, "alt_m": 380},
  "antenna": {"model": "5dBi collinear", "height_m": 8},
  "power": {
    "solar_panel_w": 6,
    "battery": "3x NCR18650GA 10.5Ah",
    "mppt": "Waveshare Solar Power Manager"
  },
  "telemetry_hw": ["MAX17048", "BME280"],
  "install_date": "2026-04-23",
  "last_maintenance": "2026-06-15",
  "photos": ["pon1_install_20260423.jpg"],
  "peers": [
    {"node_id": "!69849934", "rssi_avg": -95, "snr_avg": 6.2, "pdr": 0.94}
  ]
}
```

L'agente di pianificazione utilizza i Digital Twin per simulare scenari what-if (aggiunta/rimozione nodi, cambio configurazione) prima di qualsiasi intervento fisico.

---

## 5. Hardware di riferimento

### 5.1 Classificazione nodi (tre classi)

| Classe | Nome | Hardware | Uso | Costo indicativo |
|--------|------|----------|-----|-----------------|
| A | Entry | SenseCAP, Heltec V4, LilyGo | Client, test, universitari | 30-80 EUR |
| B | Professional | RAK 1W + MPPT + 3x18650 + telemetria | Ripetitori infrastrutturali | 150-300 EUR |
| C | Enterprise (V3) | Radio + RPi Zero 2W + LTE + VPN + watchdog + INA3221 | Siti remoti, NOC edge | 400-600 EUR |

### 5.2 Node Outdoor V3 — Architettura Enterprise

Il nodo V3 e' il reference design per siti strategici inaccessibili:

```
┌─────────────────────────────────────────────┐
│  BOX IP67                                   │
│                                             │
│  ┌─────────┐    ┌──────────────────┐        │
│  │ LoRa    │USB │ Raspberry Pi     │        │
│  │ SX1262  │────│ Zero 2W          │        │
│  │ (radio) │    │                  │        │
│  └─────────┘    │ ├─ LTE modem     │        │
│                 │ ├─ WireGuard VPN  │        │
│  ┌──────────┐   │ ├─ Watchdog HW   │        │
│  │ INA3221  │I2C│ ├─ AI Edge Agent │        │
│  │ 3-ch     │───│ ├─ OTA update    │        │
│  └──────────┘   │ └─ Local logging │        │
│                 └──────────────────┘        │
│  ┌──────────┐                               │
│  │ BME680   │ I2C (temp, hum, press, VOC)   │
│  └──────────┘                               │
│                                             │
│  [MPPT] ←── [Pannello 6-10W]               │
│    │                                        │
│  [3x NCR18650GA 10.5Ah 38Wh]               │
└─────────────────────────────────────────────┘
```

**Telemetria V3 (INA3221 triple-channel):**
- Canale 1: corrente pannello solare (produzione)
- Canale 2: corrente batteria (carica/scarica)
- Canale 3: corrente carico (consumo sistema)

**Capacita' remote:**
- Aggiornamento firmware radio OTA
- Lettura log e diagnostica via VPN
- Restart controllato (watchdog hardware + software)
- Sincronizzazione configurazione con NOC centrale
- Edge inference per alert locali (pre-elaborazione prima di inviare al NOC)

### 5.3 Sensori di telemetria per classe

| Sensore | Funzione | Bus | Classe min. |
|---------|----------|-----|-------------|
| MAX17048 | Fuel gauge batteria Li-Ion 1S | I2C | B |
| INA226 | Corrente/tensione singolo canale | I2C | B |
| INA3221 | Corrente/tensione 3 canali (pannello+batt+carico) | I2C | C |
| BME280 | Temperatura, umidita', pressione | I2C | B |
| BME680 | Temperatura, umidita', pressione, VOC | I2C | C |

---

## 6. Opportunita' di ricerca

### 6.1 Dataset aperti

OMI pubblichera' (licenza CC-BY-4.0) i seguenti dataset:

1. **OMI-RF-Tuscany:** misurazioni RSSI/SNR/PDR continue per tutti i link della rete toscana. Formato: Parquet + CSV. Risoluzione temporale: 5 minuti. Primo rilascio: H2 2026.

2. **OMI-Energy:** serie temporali di produzione solare, consumo, SoC batteria per tutti i nodi con telemetria energetica. Correlazione con meteo (temperatura, irraggiamento, nuvolosita').

3. **OMI-Topology:** snapshot periodici del grafo della rete (nodi, link, metriche). Formato: GraphML + JSON.

4. **OMI-Propagation-Validation:** confronto sistematico tra predizioni ITM e misurazioni reali per >50 coppie di nodi su terreno toscano eterogeneo.

### 6.2 Tesi e progetti di ricerca

| Area | Tema | Livello |
|------|------|---------|
| Ingegneria TLC | Calibrazione modelli propagazione LoRa 868 MHz su terreno collinare italiano | Magistrale / PhD |
| Ingegneria TLC | Ottimizzazione hop limit e TX power in funzione della topologia reale | Triennale / Magistrale |
| Data Science | Predizione guasto nodi da serie temporali multi-variata (batteria + RF + meteo) | Magistrale |
| AI/ML | Reinforcement learning per ottimizzazione distribuita parametri rete | PhD |
| Informatica | Routing cross-protocol: algoritmi di instradamento su grafi multi-layer | Magistrale / PhD |
| Geomatica | Analisi GIS di copertura radio vs. modello altimetrico SRTM | Triennale |
| Elettronica | Progettazione nodo V3: energy harvesting, power management, reliability | Magistrale |
| Emergenze | Simulazione performance rete mesh in scenari di crisi (flood, earthquake) | Magistrale |

### 6.3 Infrastruttura per la ricerca

OMI mette a disposizione dei partner accademici:

- **Accesso API** ai dati in tempo reale e storici (autenticazione, rate limiting, documentazione OpenAPI)
- **Nodi fisici** su cui effettuare campagne di misura controllate (configurazione parametri, raccolta dati dedicata)
- **Ambiente di simulazione** con modello ITM + topografia reale per test what-if
- **Infrastruttura di calcolo** per elaborazione dati (server on-premise, non cloud)
- **Co-supervisione tesi** per studenti interessati

### 6.4 Compatibilita' con programmi di finanziamento

I deliverable di OMI (dataset aperti, pubblicazioni peer-reviewed, metodologia riproducibile, open-source) sono compatibili con i requisiti di:

- **Horizon Europe** (cluster 4: Digital, Industry and Space — topic comunicazioni resilienti)
- **PRIN** (Progetti di Ricerca di Interesse Nazionale)
- **POR FESR** regionali (innovazione, smart specialization)
- **ESA** (programmi su comunicazioni IoT e osservazione terra)

---

## 7. Governance tecnica

### 7.1 Standard e certificazione

OMI definisce:

- **Hardware Qualification List (HQL):** lista di componenti testati e certificati per l'uso nell'infrastruttura. Ogni componente ha una scheda con misure oggettive (non dichiarazioni del produttore).
- **Antenna Qualification Program:** ogni antenna viene testata con metodologia standard e classificata in base a RSSI, SNR, PDR, stabilita' in condizioni operative reali.
- **OMI Certification Lab:** laboratorio di test permanente per hardware, firmware, antenne, batterie, pannelli, sensori. Risultati pubblici.

### 7.2 Processo RFC

Le decisioni tecniche significative seguono un processo RFC (Request for Comments) aperto:

1. Proposta pubblicata in formato standard
2. Periodo di discussione pubblica (minimo 14 giorni)
3. Revisione da parte del comitato tecnico
4. Accettazione, modifica o rigetto motivato
5. Implementazione e documentazione

### 7.3 Licenze

| Componente | Licenza |
|------------|---------|
| Software | Apache-2.0 |
| Hardware (schemi, PCB, BOM) | CERN-OHL-P-2.0 |
| Documentazione | CC-BY-4.0 |
| Dataset | CC-BY-4.0 |
| Marchio OMI | uso regolamentato da trademark policy |

---

## 8. Stato attuale e timeline

### 8.1 Infrastruttura operativa (Luglio 2026)

- 4 ripetitori infrastrutturali propri (Classe B) su dorsale Montalbano e tetti Prato
- 6 client radio operativi (Classe A) su Meshtastic + MeshCore
- 80+ nodi regionali Toscana visibili (operatori indipendenti)
- Collegamento bidirezionale validato Corsica–Prato (200+ km, multi-relay)
- Database time-series in fase di popolamento iniziale
- Agenti AI: prototipo RF Agent e Energy Agent operativi

### 8.2 Roadmap tecnica

| Periodo | Milestone |
|---------|-----------|
| H2 2026 | MeshMonitor operativo, primi dataset continui, primo Field Report pubblicato |
| H1 2027 | API pubblica v1.0, primi dataset rilasciati CC-BY-4.0, calibrazione ITM Toscana |
| H2 2027 | Nodo V3 reference design completo, secondo pilota regionale, paper sottomesso |
| 2028 | Framework stabile v1.0, portale community, integrazione Reticulum matura |

---

## 9. Come collaborare

Il progetto accoglie collaborazioni a tutti i livelli:

- **Universita':** accesso ai dataset, co-supervisione tesi, collaborazione su pubblicazioni
- **Centri di ricerca:** campagne di misura congiunte, condivisione infrastruttura
- **Ingegneri e ricercatori indipendenti:** contributi open source, peer review, RFC
- **Studenti:** tesi triennali, magistrali e dottorali su temi OMI

Per proposte di collaborazione tecnica:

**Email:** s.terranova@icloud.com
**Nominativo radio:** IU5VMI

---

## Appendice A — Riferimenti tecnici

- Longley, A.G. and Rice, P.L., "Prediction of Tropospheric Radio Transmission Loss Over Irregular Terrain", NTIA Report 82-100, 1982
- Semtech, "SX1262 Long Range Low Power Transceiver", Rev 1.2, 2021
- Meshtastic Project, https://meshtastic.org (firmware, documentation, protocol spec)
- MeshCore Project, https://meshcore.co.uk
- Reticulum Network Stack, https://reticulum.network
- TimescaleDB, "Time-series data on PostgreSQL", https://timescale.com
- SRTM 30m Global Elevation Data, NASA/USGS

---

*OMI — Open Mesh Infrastructure*
*Framework aperto per il monitoraggio, l'ottimizzazione e la coordinazione di reti radio mesh eterogenee.*
