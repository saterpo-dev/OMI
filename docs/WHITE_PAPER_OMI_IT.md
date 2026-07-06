# OMI — Open Mesh Infrastructure

## Un'infrastruttura di comunicazione resiliente, aperta e gratuita per il territorio

**Autore:** Salvatore Terranova — IU5VMI
**Versione:** 2.0
**Data:** Luglio 2026
**Licenza documento:** CC-BY-4.0
**Licenza software:** Apache-2.0

---

## 1. Il Paradosso della Corsica

Nell'estate 2026 mi trovavo in vacanza a San Florent, sulla costa settentrionale della Corsica. Avevo con me due piccole radio portatili: una Meshtastic e una MeshCore — dispositivi LoRa a lungo raggio che formano reti mesh senza bisogno di Internet o infrastruttura cellulare.

San Florent si trova in fondo a un golfo circondato da alture. Le condizioni per la propagazione radio non sono ideali: il segnale deve prima uscire dal golfo, attraversare il mare aperto, e raggiungere la costa. Eppure, accendendo le radio dall'hotel, la sorpresa e' stata immediata: decine di nodi apparivano sullo schermo. Nodi in Liguria, Francia meridionale, Svizzera, Germania. Oltre ottanta stazioni Meshtastic visibili, alcune a piu' di 300 chilometri di distanza. Con MeshCore, i ripetitori sulla dorsale del Montalbano — a oltre 200 chilometri attraverso il mare — rispondevano chiaramente.

Ma Prato, la mia citta', dove ho installato personalmente ripetitori sui tetti di casa e dell'ufficio, dove altri nodi operano sulla dorsale collinare del Montalbano, sembrava completamente invisibile. Nessun messaggio di conferma. Nessun segnale di ritorno. Come se la mia rete non esistesse.

La prima reazione, naturale per chiunque lavori con le radio: serve piu' hardware. Piu' ripetitori, posizioni migliori, antenne piu' potenti. Era gia' pronto a pianificare nuove installazioni.

Poi, al rientro a casa, la scoperta.

I messaggi inviati dalla Corsica **erano arrivati**. Tutti. Silenziosamente, senza che nessuna conferma di ricezione tornasse indietro attraverso i 200 chilometri di mare e montagne. La rete funzionava — ma in modo asimmetrico. I pacchetti attraversavano il Montalbano e raggiungevano Prato, ma le conferme di recapito (gli acknowledgement) non riuscivano a compiere il percorso inverso.

La causa non era un problema hardware. Non era un problema di copertura. Era un problema di **configurazione**.

I nodi avevano un limite massimo di salti (hop limit) impostato a 3 — il valore predefinito. Un pacchetto che parte dalla Corsica, transita per la costa ligure, attraversa l'Appennino e arriva al Montalbano ha gia' esaurito tutti i salti disponibili. Non ne resta nessuno per l'ultimo tratto verso Prato. Il messaggio arriva al ripetitore sul crinale — e muore li', a dieci chilometri dalla destinazione finale.

Modificando due parametri — hop limit da 3 a 6, e aggiungendo i nodi critici della dorsale come "preferiti" nel routing — la connettivita' bidirezionale e' emersa istantaneamente.

**Zero hardware nuovo. Zero costi. Due modifiche software.**

Questa scoperta contiene una lezione profonda: il nodo piu' economico e' quello che non devi installare, perche' hai ottimizzato quelli che gia' esistono. E questo tipo di ottimizzazione, oggi, non la fa nessuno in modo sistematico.

---

## 2. Un patrimonio enorme, gestito da nessuno

Negli ultimi tre anni e' successo qualcosa di straordinario, in gran parte sottovalutato.

Decine di migliaia di persone in tutta Europa — radioamatori, appassionati di tecnologia, maker, sperimentatori — hanno installato piccoli nodi radio a lungo raggio sui propri tetti, sui balconi, sulle automobili, in montagna. Nodi che si collegano tra loro autonomamente, senza Internet, senza copertura cellulare, senza abbonamenti.

I numeri sono significativi:

- **Meshtastic** (il protocollo LoRa mesh piu' diffuso): oltre 100.000 nodi attivi nel mondo, decine di migliaia in Europa
- **MeshCore** (routing ibrido, nato nel 2024, crescita rapidissima): migliaia di nodi in pochi mesi dal lancio
- **Reticulum** (fabric crittografico multi-trasporto): comunita' tecnica in forte espansione

L'Italia e' tra i paesi europei piu' attivi. In Toscana, Lombardia, Triveneto, Sardegna, Lazio, Piemonte — ovunque ci sono gruppi di operatori che hanno costruito reti locali funzionanti. Comunicazioni a 200 chilometri e oltre sono state dimostrate con apparecchiature che costano meno di un telefono.

Il fatto che migliaia di cittadini abbiano investito tempo, passione e denaro per costruire queste reti dimostra una cosa chiara: l'interesse esiste, il bisogno esiste, la tecnologia funziona.

Ma queste reti hanno tutte lo stesso limite.

**Sono frammentate.** Ogni protocollo vive isolato. Meshtastic non parla con MeshCore. Nessuno dei due si interfaccia con i ripetitori DMR che i radioamatori usano da decenni. Esistono cinque o sei tecnologie radio digitali che coprono lo stesso territorio — invisibili l'una all'altra.

**Non sono monitorate.** Quando un ripetitore su una collina smette di funzionare — batteria scarica, guasto firmware, antenna scollegata — passano settimane prima che qualcuno se ne accorga. Non esiste un sistema di allerta. Non esiste un cruscotto. Nessuno ha la visione d'insieme.

**Non sono ottimizzate.** La maggior parte dei nodi ha i parametri di fabbrica. Hop limit, potenza di trasmissione, selezione dei nodi preferiti, modalita' di inoltro: tutto lasciato ai valori predefiniti. Il risultato, come dimostra il Paradosso della Corsica, e' che reti perfettamente funzionanti operano al 30% del loro potenziale reale.

**Non sono coordinate.** Ogni operatore installa dove puo', non dove serve. Alcune zone hanno cinque nodi sovrapposti, altre non ne hanno nessuno. Non esiste una mappa delle prestazioni reali — solo mappe di "presenza" che mostrano tutti i nodi che hanno mai trasmesso, inclusi quelli spenti da mesi.

Il risultato complessivo: un enorme investimento collettivo utilizzato in modo inefficiente. Non per colpa di nessuno — semplicemente perche' manca lo strumento che guardi l'insieme.

---

## 3. OMI: il framework che mancava

OMI — Open Mesh Infrastructure — e' quel pezzo mancante.

Non e' un nuovo protocollo radio. Non e' un prodotto commerciale. Non e' un'azienda. Non e' un'associazione che chiede quote di iscrizione.

E' un **framework aperto**: un insieme di strumenti software, metodologie operative e standard tecnici che si pone sopra tutte le reti radio esistenti con un unico scopo — farle funzionare meglio, e farle funzionare insieme.

OMI non trasmette un singolo pacchetto radio. Non sostituisce nulla. Non chiede a nessuno di cambiare cio' che ha. Non compete con nessun progetto esistente. Si limita a osservare, misurare, analizzare e suggerire miglioramenti.

### I principi fondamentali

**Neutralita' tecnologica.** OMI non e' legato a un protocollo. Oggi integra Meshtastic, MeshCore e Reticulum. Domani potrebbe integrare qualsiasi tecnologia emergente. I protocolli sono moduli: cambiano, evolvono, nascono e muoiono. Il framework resta.

**Open source totale.** Software, hardware, documentazione, schemi, procedure, metodologie di misura — tutto aperto, tutto disponibile, tutto modificabile da chiunque. Licenza Apache-2.0: nessun vincolo, nessun copyleft.

**Servizio pubblico.** OMI esiste per il territorio. Per i cittadini, per i volontari, per i servizi di emergenza, per la ricerca. Non ha finalita' commerciali. Non vende nulla. Non raccoglie dati personali. Non ha sponsor che ne condizionino le scelte.

**Federazione.** Ogni territorio mantiene la propria autonomia. Ogni regione costruisce e gestisce la propria infrastruttura. Le reti regionali si collegano naturalmente, formando una rete nazionale distribuita. Nessun controllo centrale. Nessuna dipendenza da un singolo operatore.

### Cosa fa OMI concretamente

**Monitora.** Un cruscotto unificato dove vedere lo stato di salute di tutte le reti presenti sul territorio, qualsiasi sia il protocollo. Quali nodi sono online, quali link funzionano, con che qualita' del segnale, da quanto tempo.

**Analizza.** Raccoglie dati continui e li elabora per identificare problemi, inefficienze, configurazioni errate, nodi degradati, collegamenti instabili.

**Ottimizza.** Sulla base dei dati raccolti, suggerisce modifiche che migliorano la rete senza installare hardware nuovo. Parametri, routing, configurazioni — come nel caso del Paradosso della Corsica.

**Coordina.** Identifica dove servono nuovi nodi (e dove non servono), quali zone sono coperte e quali no, dove un singolo ripetitore risolverebbe un problema che oggi penalizza decine di operatori.

---

## 4. L'intelligenza della rete: il cuore tecnico di OMI

Questa sezione e' per chi vuole capire come funziona il sistema sotto il cofano. Se non siete tecnici, il messaggio e' semplice: OMI non si limita a raccogliere dati — li interpreta in modo intelligente per trasformarli in decisioni operative concrete.

### MeshMonitor: il centro operativo

Alla base di tutto c'e' MeshMonitor — un sistema open source di monitoraggio che raccoglie telemetria da ogni nodo connesso alla rete. Per ogni nodo il sistema registra continuamente: potenza del segnale ricevuto (RSSI), rapporto segnale/rumore (SNR), numero di salti per raggiungere la destinazione, perdita di pacchetti, tempo di attivita', tensione della batteria, temperatura.

Questi dati confluiscono in un database temporale (time-series) che conserva lo storico completo: non solo lo stato attuale della rete, ma la sua evoluzione nel tempo. Giorni, settimane, mesi di misurazioni continue.

### Sette agenti di analisi specializzati

Sopra il database opera un sistema di intelligenza che non e' un singolo algoritmo generico, ma un insieme di **agenti specializzati**, ognuno con un compito preciso:

**Agente RF.** Analizza la qualita' di ogni collegamento radio: potenza, rumore, stabilita' nel tempo, correlazione con condizioni meteorologiche. Identifica i link che si stanno degradando prima che si interrompano.

**Agente Routing.** Studia la topologia della rete: quanti percorsi esistono tra due punti, quali nodi sono critici (se si spengono isolano porzioni di rete), dove c'e' congestione, dove manca ridondanza.

**Agente Energetico.** Monitora l'alimentazione di ogni nodo: produzione del pannello solare, stato delle batterie, consumi anomali, trend di degrado. Prevede quando una batteria dovra' essere sostituita — settimane prima che il nodo si spenga.

**Agente Topologico.** Costruisce e aggiorna continuamente il grafo completo della rete. Individua i punti singoli di guasto (SPOF), i link deboli, le opportunita' di espansione che darebbero il massimo beneficio con il minimo investimento.

**Agente Predittivo.** Utilizzando lo storico accumulato, prevede: perdita di copertura imminente, degrado di batterie o pannelli solari, nodi che stanno per diventare instabili — prima che il problema si manifesti.

**Agente di Pianificazione.** Suggerisce dove installare nuovi nodi per massimizzare il beneficio: non dove "si potrebbe", ma dove i dati dimostrano che servirebbe. Calcola l'impatto sulla resilienza della rete prima dell'installazione.

**Agente di Manutenzione.** Programma la manutenzione preventiva: "Il nodo sul Montalbano ha perso il 12% di capacita' batteria in tre mesi. Suggerimento: sostituzione programmata entro fine ottobre, prima dell'inverno."

### Esempi concreti di output

Non e' teoria. Ecco il tipo di informazione che il sistema produce:

> *"Il nodo Poggio Castiglioni presenta un incremento del 18% del consumo medio nelle ultime tre settimane. La probabilita' di guasto della batteria entro 90 giorni e' stimata elevata. Si consiglia un intervento programmato durante la prossima manutenzione."*

> *"L'installazione di un ripetitore nell'area di Pietramarina aumenterebbe la resilienza della dorsale del 27%, eliminando l'attuale punto singolo di guasto sul collegamento Montalbano–Empolese."*

> *"Il collegamento tra PON3 e il ripetitore BUCC ha perso 4 dB nelle ultime due settimane. Possibile causa: crescita vegetazione stagionale. Verifica visiva consigliata."*

### Digital Twin: il gemello digitale della rete

Ogni nodo fisico ha un corrispondente "gemello digitale" nel sistema: una rappresentazione completa e aggiornata che include coordinate, quota, hardware installato, firmware, configurazione attiva, foto del sito, consumi energetici, storico manutenzioni, qualita' di tutti i collegamenti. L'analisi lavora su questo modello digitale — e le conclusioni vengono poi verificate sul campo.

### La regola fondamentale

L'intelligenza di OMI **suggerisce**. Mai decide autonomamente. Mai modifica configurazioni senza approvazione dell'operatore. Mai esegue azioni potenzialmente distruttive. L'operatore umano mantiene sempre il controllo completo. Il sistema e' uno strumento di supporto alle decisioni, non un pilota automatico.

### Telemetria hardware: tre livelli

Per alimentare questa intelligenza, i nodi della rete possono integrare sensori a diversi livelli di complessita':

- **Livello base:** sensore di tensione batteria e temperatura ambientale. Costo aggiuntivo: pochi euro. Compatibile con qualsiasi nodo esistente.
- **Livello avanzato:** monitoraggio corrente pannello solare, corrente di carico, tre canali di misura indipendenti. Diagnostica energetica completa.
- **Livello enterprise:** computer embedded con connettivita' cellulare e accesso remoto via VPN. Aggiornamenti firmware senza recarsi fisicamente sul sito. Riservato ai nodi in posizioni difficili da raggiungere.

Nessuno di questi livelli e' obbligatorio. OMI funziona anche con nodi privi di telemetria — semplicemente avra' meno dati su cui lavorare per quei nodi specifici.

---

## 5. Dove siamo oggi: il pilota toscano

OMI non e' un'idea su carta. E' un progetto con infrastruttura operativa e risultati misurati.

### Rete attiva

La Toscana e' il primo banco di prova. Oggi sono operativi:

- **4 ripetitori infrastrutturali** propri (RAK 1W e Heltec V4) installati sulla dorsale del Montalbano e sui tetti a Prato
- **6 client radio** personali operativi su Meshtastic e MeshCore
- **Oltre 80 nodi regionali** visibili — operatori indipendenti in tutta la Toscana
- **Comunicazione bidirezionale validata** tra la Corsica e Prato: oltre 200 km attraverso mare e montagne

I ripetitori sono tutti costruiti secondo uno standard hardware uniforme: box IP65 con pannello solare, batterie al litio ad alta capacita' (Panasonic NCR18650GA), controller di carica MPPT, antenna esterna da 3-5 dBi di guadagno. Ogni nodo e' autosufficiente energeticamente e opera senza manutenzione per mesi.

### Strategia di espansione

L'espansione non parte da zero e non richiede esplorazioni complicate. I siti migliori per i ripetitori radio sono **gia' noti**: sono gli stessi utilizzati da decenni per ripetitori radioamatoriali VHF/UHF e per impianti televisivi. Tralicci, cime collinari, edifici strategici dove gia' esistono antenne — sono tutti candidati naturali.

Il lavoro nella prima fase non e' "cercare siti nuovi" ma **definire quali zone sono gia' coperte e quali necessitano di un nuovo ripetitore**. Poi contattare chi gia' gestisce quei siti — radioamatori, associazioni, enti — e proporre la co-locazione di un piccolo apparato mesh.

La filosofia e' semplice: cercare un **partner**, non un traliccio. Un radioamatore che gia' gestisce un ripetitore VHF sul Montalbano e' il candidato ideale per ospitare anche un nodo mesh. Per lui e' un nodo in piu' che non disturba e non consuma. Per la rete e' un collegamento strategico.

### Il percorso: dalla Toscana all'Italia

L'obiettivo immediato e' completare e ottimizzare la rete toscana. La Toscana ha gia' molti nodi sparsi — il lavoro e' renderli un sistema coordinato e monitorato.

La speranza e' che le regioni limitrofe — Liguria, Emilia-Romagna, Umbria, Lazio — trovino la cosa interessante e decidano di replicare il modello. Non c'e' nessuna pretesa di coordinamento centralizzato: ognuno fa la propria rete, OMI offre gli strumenti per farlo bene e per collegare le reti regionali tra loro.

Se questo funziona, il risultato naturale e' una rete nazionale solida e affidabile, nata dal basso, costruita da chi vive il territorio.

---

## 6. A chi serve OMI

### Per le sezioni ARI e i radioamatori

Le sezioni dell'Associazione Radioamatori Italiani sono i beneficiari naturali di OMI. Molte sezioni hanno gia' soci che gestiscono nodi mesh, ripetitori digitali, stazioni APRS.

**Monitoraggio gratuito.** Qualsiasi nodo puo' essere monitorato da OMI. Senza costi, senza obblighi, senza cambiare nulla nella configurazione esistente. Basta collegare la telemetria.

**Dati reali.** Potenza del segnale per ogni collegamento, rapporto segnale/rumore, tempo di attivita', perdita pacchetti. Numeri concreti al posto delle impressioni.

**Ottimizzazione senza spesa.** L'esperienza della Corsica dimostra che i margini di miglioramento sono enormi — e spesso a costo zero. OMI identifica dove e come intervenire.

**Sperimentazione strutturata.** Per chi prova nuove tecnologie, OMI offre un contesto dove i risultati sono misurati, confrontati e documentati. Non sperimentazione isolata — sperimentazione con dati comparativi.

**Riconoscimento.** Ogni nodo monitorato, ogni sito messo a disposizione, ogni miglioramento documentato diventa parte di un report regionale pubblicato. Il contributo di ogni operatore e' visibile.

### Per i comuni e le province

**Comunicazioni di emergenza.** Quando la rete cellulare e' satura o assente — alluvioni, terremoti, incendi boschivi — una rete mesh funziona comunque. Non dipende da Internet, non dipende da ripetitori cellulari, non dipende dall'energia elettrica. I nodi sono autoalimentati a energia solare. E' il complemento naturale ai sistemi di Protezione Civile.

**Zero costo ricorrente.** Nessun canone, abbonamento, licenza d'uso. L'hardware costa poche centinaia di euro per nodo e si autoalimenta. La manutenzione e' minima e gestita dai volontari della comunita'.

**Monitoraggio ambientale.** Sensori IoT (temperatura, umidita', livello corsi d'acqua, qualita' dell'aria) possono trasmettere dati attraverso la rete mesh senza SIM, senza abbonamenti dati, senza copertura cellulare. Ideale per aree rurali, boschive, montane dove il cellulare non arriva.

**Copertura territori non serviti.** Borghi isolati, sentieri escursionistici, aree naturali protette: ovunque la copertura cellulare non arriva, la rete mesh fornisce almeno messaggistica di emergenza e localizzazione GPS.

**Infrastruttura pubblica senza dipendenze commerciali.** I dati sono del territorio. La tecnologia e' di tutti. Nessun fornitore puo' cambiare le condizioni o aumentare i prezzi.

### Per le universita'

OMI genera qualcosa che oggi non esiste: dati reali di propagazione radio multi-protocollo in terreno europeo reale.

**Dataset aperti.** Misurazioni RF continue (RSSI, SNR, qualita' link) in condizioni operative reali, su terreno collinare, pianura, costa, ambiente urbano. Non simulazioni — dati misurati e longitudinali. Formato aperto, licenza CC-BY-4.0.

**Tesi con impatto.** Uno studente di ingegneria delle telecomunicazioni lavora su dati reali, propone ottimizzazioni, ne vede l'effetto misurato sulla rete. Non un esercizio accademico — un contributo operativo.

**Ambito multidisciplinare.** Ingegneria RF, data science, intelligenza artificiale, geografia, pianificazione territoriale, gestione emergenze. Opportunita' per triennali, magistrali e dottorati.

Una versione tecnica dettagliata di questo documento, specificamente rivolta al mondo accademico e della ricerca, e' disponibile separatamente.

### Per i proprietari di siti strategici

Alcuni punti del territorio sono particolarmente preziosi per la copertura radio: cime collinari, edifici alti, tralicci, torri. Chi possiede o gestisce questi siti puo' contribuire in modo determinante ospitando un piccolo ripetitore.

**Apparecchiatura minima.** Un box di 15×10 centimetri, un'antenna sottile, un piccolo pannello solare. Peso complessivo inferiore a 2 chilogrammi.

**Nessun consumo elettrico.** Il sistema e' completamente autoalimentato. Nessun cavo da tirare, nessun contatore da modificare.

**Nessuna emissione percepibile.** La potenza di trasmissione e' equivalente a quella di un telefono cordless domestico. Nessun impatto elettromagnetico significativo.

**Utilita' pubblica.** Ospitare un ripetitore OMI e' come ospitare un defibrillatore sul muro esterno: un servizio alla comunita'. In caso di emergenza, quel nodo potrebbe essere l'unico canale di comunicazione funzionante nella zona.

**Nessun vincolo.** L'apparecchiatura puo' essere rimossa in qualsiasi momento. La proprieta' resta dell'operatore che l'ha installata. Nessun contratto, nessun impegno.

---

## 7. OMI non sostituisce nulla

Questo punto e' importante e va detto con chiarezza.

OMI **non** sostituisce:
- Le reti cellulari (4G/5G)
- Internet (fibra, satellite, TCP/IP)
- Le comunicazioni radioamatoriali tradizionali (HF/VHF/UHF voce)
- I sistemi di radiocomunicazione della Protezione Civile
- Le reti di broadcasting radiotelevisivo

OMI **affianca** tutto questo, fornendo:
- Una rete di backup quando le infrastrutture primarie sono degradate o assenti
- Uno strumento di coordinamento per reti di volontari
- Una piattaforma di sperimentazione per tecnologie emergenti
- Un dataset aperto per la ricerca scientifica
- L'intelligenza che fa cooperare reti radio eterogenee

Non e' una rivoluzione. E' un'evoluzione: rendere utilizzabile in modo sistematico cio' che migliaia di persone hanno gia' costruito spontaneamente.

---

## 8. Come partecipare

OMI e' un progetto aperto a tutti.

Chiunque puo' partecipare nel modo che preferisce: con i propri nodi, con competenze tecniche, con un sito da mettere a disposizione, con idee, o semplicemente con curiosita'.

Non ci sono quote di iscrizione. Non ci sono obblighi. Non serve comprare hardware. Non serve cambiare nulla di quello che avete gia'.

L'unico requisito e' l'interesse.

Per informazioni, proposte di collaborazione, o semplicemente per saperne di piu':

**Email:** s.terranova@icloud.com
**Nominativo radio:** IU5VMI

---

## 9. Chiusura

Migliaia di persone in Italia hanno dimostrato con i fatti che le reti radio mesh funzionano. Hanno investito tempo, passione e risorse per costruire qualcosa di concreto.

OMI non chiede a nessuno di ricominciare da zero. Non propone di sostituire cio' che esiste. Propone di collegarlo, misurarlo, e farlo funzionare meglio.

L'obiettivo e' costruire una rete toscana completa e ottimizzata. Poi condividere il modello con chi lo trova utile: regioni vicine, altre comunita' di operatori, chiunque voglia replicarlo. Una rete nazionale nasce cosi': non dall'alto, ma dalla collaborazione tra chi gia' lavora sul territorio.

Non servono rivoluzioni. Serve collaborazione.

---

*OMI — Open Mesh Infrastructure*
*Il framework che fa funzionare meglio ogni rete radio — e le fa funzionare insieme.*
