# Analisi ChatGPT — Corsica / Dorsale / OMI Vision

> Materiale estratto dalla conversazione ChatGPT durante vacanza Corsica (Giugno-Luglio 2026).
> Questo file serve come riferimento per il white paper e la pianificazione OMI.
> NON è documentazione pubblica — è materiale grezzo di riferimento interno.

---

## 1. Strategia siti e partner

### Tralicci operatori mobili (Cellnex, INWIT) — POCO REALISTICO
- Affittano solo a operatori TLC, WISP, enti
- Richiedono progetto, certificazioni, assicurazione, accesso regolamentato
- Canoni centinaia/migliaia euro/mese — fuori scala

### Siti radioamatoriali — SOLUZIONE MIGLIORE
Molti ripetitori VHF/UHF sono su: rifugi, serbatoi acquedotto, edifici comunali, sedi associazioni, piccoli tralicci privati, postazioni condivise fra radioamatori. Se il progetto è presentato come rete mesh sperimentale + infrastruttura emergenza + open source → molto più facile trovare ospitalità.

### Proprietari privati — OTTIMA OPZIONE
Agriturismi, aziende agricole, ville collina, ristoranti, B&B. Accettano volentieri se: apparato piccolo, pochi watt, manutenzione a carico nostro, magari si lascia copertura LoRa o nodo personale.

### Comuni
Torri piezometriche, edifici pubblici, sedi Protezione Civile, magazzini comunali. Con progetto ben scritto + coinvolgimento PC/radioamatori → autorizzazione ottenibile.

### Strategia fondamentale
NON cercare "un traliccio" — cercare UN PARTNER. Esempio: radioamatore che già gestisce ripetitore sul Montalbano → proporre di ospitare Meshtastic Router + MeshCore Router. Consumo pochi watt, ingombro minimo, manutenzione a carico nostro.

### Dorsale regionale con gestori
- Nodo Calvana → IU5VMI
- Nodo Montalbano → ospitato da radioamatore
- Nodo Monte Serra → altro gestore
- Nodo Monte Pisano → altro
- Nodo Amiata → altro
Ognuno ospita due piccoli router (MeshCore + Meshtastic). Dorsale regionale in pochi mesi.

### Siti noti
I siti migliori sono già noti perché utilizzati per ripetitori radioamatoriali o TV. Non serve ricerca nella prima fase, solo definire se una zona è già coperta o necessita di un nuovo repeater.

---

## 2. Repeater Montalbano — Analisi coordinate

- **Coordinate:** 43.7995 N, 10.9736 E (zona Pietramarina / San Baronto)
- **Contact Type:** Repeater (configurato come repeater, non client)
- **Path:** Flood (flooding rete MeshCore, non percorso statico)
- **Distanza rilevata:** 182 km dalla Corsica (conferma ricezione advert in Corsica)

### Schema dorsale identificato
```
Prato (tetti casa/ufficio)
    │
    ▼
Poggio Castiglioni (NUOVO repeater IU5VMI)
    │  ← link da verificare
    ▼
Repeater Montalbano (ESISTENTE, 43.7995/10.9736)
    │
    ▼
Resto della rete (costa, tirreno, Europa)
```

### Test prioritario
Portare a Poggio Castiglioni: companion MeshCore + antenna esterna su palo telescopico.
- Aspettare advert
- Verificare se compare Montalbano
- Misurare RSSI/SNR
- Provare transito traffico pubblico

### Conclusione
Se da Poggio Castiglioni si vede il repeater Montalbano E contemporaneamente i nodi di Prato → Poggio Castiglioni è il sito giusto. Potrebbe bastare UN SOLO SITO NUOVO.

---

## 3. Hardware e batterie — Decisioni consolidate

### Batterie attuali (NON cambiare)
- **Panasonic NCR18650GA** — tra le migliori celle 18650
  - Capacità reale: ~3450-3500 mAh
  - Ottimo comportamento bassi assorbimenti
  - Bassissima autoscarica
  - Elevata affidabilità
- **3 celle in parallelo:** ~10.5 Ah, ~38-39 Wh
- **RAK4631 come repeater:** consumo medio 70-120 mA
- **LiFePO4 NON necessarie** — sistema già funzionante da 2 anni

### Miglioramenti possibili (non urgenti)
1. **Portabatterie:** celle saldate a punti o holder industriali Keystone (vs ossidazione contatti)
2. **Telemetria:** tensione, corrente pannello, temperatura box, umidità
3. **Meccanica:** standardizzare tutto (stesso box, staffa, pannello, antenna, pressacavi)
4. **Connettore servizio esterno:** USB-C o magnetico protetto per firmware/log/alimentazione temporanea senza aprire box

### Filosofia
"Non costruisci ogni nodo diverso. Costruisci una piattaforma." — approccio WISP professionale.

---

## 4. Telemetria — 3 livelli

### Livello 1 — Telemetria integrata sui nodi esistenti
- **MAX17048** — fuel gauge batteria Li-Ion 1S (tensione, %, stima residua). Supportato Meshtastic.
- **INA226** — corrente, tensione, potenza. Supportato Meshtastic.
- **BME280/BME680** — temperatura, umidità box. Supportato Meshtastic I2C.
  - Per RAK: RAK1906 BME680 WisBlock
  - Per Heltec V4: BME280 I2C 3.3V

### Livello 2 — Nodo dorsale (Poggio Castiglioni fase 2)
- **INA3221 triple channel:** pannello + batteria + carico (diagnostica energetica completa)
- MeshMonitor collegato
- Valutazione accesso remoto

### Livello 3 — Nodo Enterprise (solo siti chiave)
```
Raspberry Pi Zero 2W / Pi 4 / CM4
   ├── modulo LoRa SX1262 via SPI
   ├── modem 4G/LTE USB o HAT
   ├── watchdog hardware
   ├── telemetria INA3221
   ├── accesso remoto VPN
   └── eventuale nodo MeshMonitor locale
```
Questo permette: accesso remoto via 4G, aggiornamenti firmware senza andare sul sito, raccolta log, test automatici, bridge/monitoring, watchdog e riavvio remoto.

### Poggio Castiglioni — Piano per fasi
- **Fase 1:** nodo RAK/Heltec V4 + 3×NCR18650GA + Waveshare MPPT + MAX17048 + BME280. Niente Raspberry.
- **Fase 2:** + INA226/INA3221 + collegamento MeshMonitor + valutazione accesso remoto
- **Solo siti chiave:** Raspberry Pi + SIM + VPN + watchdog

---

## 5. AI Network Operations Center — Architettura

### Flusso
```
Nodo Mesh → MeshMonitor → Database Storico → AI Engine → Dashboard → Alert
```

### Agenti AI specializzati

| Agente | Funzione |
|--------|----------|
| **RF Agent** | RSSI, SNR, stabilità, qualità link, predizione degrado radio |
| **Routing Agent** | Topologia, hop, ridondanza, congestione. Suggerisce nuovi punti installazione |
| **Energy Agent** | Batterie, pannelli, consumi, temperature, autonomia. Predice manutenzione |
| **Topological Agent** | Grafo rete continuo, nodi critici, SPOF, link deboli, opportunità espansione |
| **Predictive Agent** | Storico → previsione perdita copertura, degrado batterie/pannelli, nodi instabili |
| **Planning Agent** | Suggerisce nuovi siti, nuove dorsali, ottimizzazione copertura |
| **Maintenance Agent** | Predice guasti, programma manutenzione preventiva |

### Esempio output atteso
```
"Il nodo Poggio Castiglioni presenta un incremento del 18% del consumo medio
nelle ultime tre settimane. La probabilità di guasto della batteria entro 90
giorni è stimata elevata. Si consiglia un intervento programmato durante la
prossima manutenzione."
```

```
"L'installazione di un nuovo nodo nell'area di Pietramarina aumenterebbe la
resilienza della dorsale del 27% eliminando l'attuale single point of failure
sul collegamento Montalbano–Empolese."
```

### Digital Twin
Ogni nodo fisico ha gemello digitale: coordinate, quota, hardware, firmware, configurazione, foto, consumi, storico, manutenzioni, qualità collegamenti. L'AI lavora sul Digital Twin.

### Regole AI
- Nessuna azione distruttiva autonoma
- Nessuna modifica firmware automatica senza approvazione
- L'operatore mantiene SEMPRE il controllo
- Log completo di ogni suggerimento e decisione

---

## 6. LoRaWAN vs Mesh — Perché NON comprare gateway LoRaWAN

- RAK2287 (SX1302) è un concentratore LoRaWAN, NON un nodo mesh
- Filosofia diversa: gateway → Internet → server vs. nodo → nodo → nodo (mesh pura)
- Chip diverso: SX1302 (gateway) vs SX1262 (mesh)
- Consumo troppo alto per alimentazione solare
- Costo troppo alto (250$ = 2 nodi completi)

### Architettura corretta (nostra)
Separazione completa:
- **Livello radio:** RAK4631 / Heltec
- **Livello elaborazione:** Pi Zero 2W
- **Livello connettività:** LTE + VPN
- **Livello AI:** MeshMonitor + agenti

### Nodo V3 Enterprise
```
Radio LoRa (RAK4631/Heltec V4)
   + Pi Zero 2W
   + LTE modem
   + VPN
   + Telemetria (INA3221)
   + AI Edge Agent
   + Digital Twin
   + OTA
   + Watchdog
```
"Non progettare un Nodo Mesh. Progettare un Edge Node."

---

## 7. Draft Visione Strategica 0.1 — Punti chiave

### Vision
Prima infrastruttura radio mesh open source, distribuita, resiliente e protocol-agnostic.
OMI NON è una rete. OMI è una PIATTAFORMA.

### Principi Fondamentali
1. **Open Source** (hardware, software, firmware, documentazione, schemi, BOM, procedure, radio planning)
2. **Neutralità Tecnologica** (integra protocolli, non ne usa uno solo)
3. **Protocol Agnostic** (infrastruttura non conosce il protocollo, conosce solo il trasporto)
4. **Federazione** (ogni territorio autonomo, dorsali federate → rete nazionale → europea)

### Architettura 5 Layer
- L1 Infrastructure (radio, energia, hardware)
- L2 Transport (MeshCore, Meshtastic, Reticulum, futuri)
- L3 Service (messaggistica, sensori, telemetria, Digital Twin, API)
- L4 Management (MeshMonitor, dashboard, logging, OTA, remote management)
- L5 Intelligence (AI Agents, predictive analytics, planning, decision support)

### Hardware Reference Architecture
- **Classe A (Entry):** SenseCAP, Heltec, LilyGo — maker, università, piccole installazioni
- **Classe B (Professional):** Hardware modulare RAK/Heltec + MPPT + pannello + batterie + telemetria
- **Classe C (Enterprise):** Nodo Outdoor V3 completo con Pi + LTE + VPN + AI Edge + Digital Twin

### OMI Certification Lab
Laboratorio permanente per hardware, firmware, antenne, batterie, pannelli, sensori, software. Ogni componente ottiene qualifica "OMI Certified".

### Antenna Qualification Program
Test standard su: RSSI, SNR, Packet Delivery, Routing, Stabilità, Rumore, comportamento reale. Classificazione.

### Partnership Tecnologiche
RAKwireless, Seeed Studio, Heltec, Waveshare, Semtech, Nordic, Taoglas, ALFA Network — come Technology Partner (non sponsor).

### Protezione Civile
NON sostituzione reti VHF/UHF. Infrastruttura COMPLEMENTARE: messaggistica distribuita, telemetria siti, inoltro multi-hop, sensori ambientali, bassissimo consumo, resilienza senza Internet.

### Manifesto (11 principi)
1. Le comunicazioni resilienti sono un bene comune
2. La collaborazione vale più della competizione
3. La comunità è l'infrastruttura più importante
4. La tecnologia deve rimanere aperta
5. L'AI supporta l'uomo, non lo sostituisce
6. Ogni nodo deve aumentare il valore dell'intera rete
7. La documentazione è parte integrante del progetto
8. L'innovazione deve essere utile
9. La resilienza nasce dalla decentralizzazione
10. La conoscenza condivisa rende la rete più forte
11. Il progetto deve vivere 20 anni (principi > hardware specifico)

---

## 8. Fasi implementative

1. **Costituzione progetto** — vision, mission, principi, architettura (consolidato)
2. **Integrazione progetti esistenti** — Reticulum, DigitalBrain, tool, AI
3. **System Engineering** — progettazione completa Nodo V3 come prodotto industrializzabile
4. **White Paper Enterprise** — settimane, non giorni. Rigoroso, credibile, elegante, tecnicamente inattaccabile
5. **Portale** — cuore operativo del framework (solo DOPO white paper)
6. **Primo sito pilota** — Poggio Castiglioni (laboratorio OMI)

### Regola n.1
Ogni scelta motivata tecnicamente e documentata. Per ogni componente: perché scelto? quali alternative valutate? perché questa è la migliore nel contesto?

---

## 9. Test Preferiti Meshtastic (routing Prato→dorsale)

- Aggiungere BUCC ai **Preferiti** di PON3 e PON4 (CLIENT_BASE sui tetti)
- NON "favorite router" — nell'app si chiama solo "Preferiti"
- **Fase 1:** solo i due CLIENT_BASE (una sola variabile)
- **Fase 2 (se necessario):** anche client che vedono BUCC direttamente
- NON toccare client portatili inizialmente
- Test: traceroute prima e dopo, confronto percorso/hop/riuscita

---

## 10. Analisi progetti esistenti — Ruolo in OMI

| Progetto | Ruolo in OMI | Maturità | Note |
|----------|-------------|----------|------|
| **Meshtastic** | Radio Access Layer operativo | ALTA | Più maturo, già testato e documentato |
| **MeshCore** | Secondo radio layer strategico | MEDIA | Infrastrutturale in costruzione |
| **Reticulum** | Transport fabric alto livello (futuro) | BASSA (operativa) | Non forzare nella fase 1 |
| **ATAK** | Modulo emergenza/operations | MEDIA | Non core, ma ottimo per PC |
| **Home Assistant** | Integrazione opzionale FUORI core | — | Laboratorio personale |
| **Hardware-Resources** | Sorgente autorevole infrastrutturale | ALTA | Non assorbire, ma referenziare |
| **ProjectHub** | Modello organizzativo da riusare | — | TODO_MASTER + PROJECT_JOURNAL |

### Sintesi
OMI non nasce nel vuoto. Nei repository esiste già quasi tutto, ma distribuito in progetti separati con linguaggi diversi. OMI serve a: dare contenitore architetturale unico, separare core/moduli/lab, trasformare documentazione tecnica locale in framework open replicabile.
