# Case Study #0: The Corsica Paradox

**Date:** July 2026
**Location:** Corsica, France → Prato, Tuscany, Italy
**Operator:** IU5VMI
**Significance:** The founding observation that led to OMI

## The Observation

From a cliff in Corsica, a single operator with basic handheld radios (Meshtastic + MeshCore) could receive:

- **MeshCore:** Nodes from northern Italy, France, Switzerland, Germany (200+ km range)
- **Meshtastic:** Nodes from northern and central Italy, including Tuscany (300+ km with favorable conditions)

Initial perception: **his own city — Prato, 10 km from the nearest repeater — appeared completely invisible.** Two infrastructure nodes on rooftops in Prato, multiple repeaters on the Montalbano ridge: none appeared in real-time. Meanwhile, nodes in Sesto Fiorentino and Firenze (20 km further east) were clearly visible.

## The Plot Twist

Upon returning home, the operator discovered that **messages sent from Corsica had actually arrived in Prato**. The dorsal WAS being crossed — the network worked, but with asymmetric visibility and delays that made it appear broken in real-time.

This makes the case study even more powerful: **the infrastructure was sufficient, but sub-optimal configuration (hop_limit=3, missing favorites, default scope) degraded it to near-uselessness.** A simple configuration change (hop_limit 3→6 + strategic favorites) dramatically improved bidirectional reachability without adding a single new node.

## The Root Cause

### Geography
The Prato-Firenze-Pistoia plain is separated from the Tyrrhenian coast by the Montalbano ridge (max 641m ASL). Repeaters on the Montalbano can "see" the coast, the Valdarno valley, and Florence/Sesto — but Prato sits in a radio shadow on the northwest side of the plain, with:

- Montalbano blocking southwest (toward coast)
- Monteferrato/Calvana blocking northeast
- Dense urban environment raising the noise floor
- Node antennas at rooftop level (15-25m AGL), insufficient to clear terrain obstacles

### Configuration
- **Hop limits:** Packets arriving from 200+ km away reach the Montalbano with 1-2 hops remaining — not enough for the final jump into Prato
- **MeshCore scope/flood:** Regional scope settings may prevent propagation across the ridge
- **MQTT false presence:** Meshtastic maps show "nodes in the area" that are actually MQTT-relayed, not RF-reachable. This creates a false sense of coverage

### The "Map vs Reality" Problem
Public mesh maps (meshmap.net, etc.) display every node that has ever sent a position packet via MQTT. This includes:
- Nodes that are offline
- Nodes that were temporarily in the area (passing cars, hikers)
- Nodes reachable only via internet backhaul, not RF

**OMI distinguishes between "presence on a map" and "verified RF reachability."** This distinction is foundational.

## What This Proves

1. **Optimization beats hardware.** The network crossed the dorsal all along — it just needed proper configuration (hop_limit 3→6, strategic favorites). Zero new hardware required.
2. **Nobody is optimizing.** Thousands of nodes exist with default configurations that artificially limit their potential.
3. **RF propagation is not intuitive.** 10 km can be harder than 200 km depending on terrain — but often the real bottleneck is software, not physics.
4. **Configuration matters more than hardware.** Hop limits, scope settings, flood parameters, favorite nodes can make or break connectivity without touching a single antenna.
5. **Maps lie.** Without real telemetry validation, coverage claims are marketing. Without time-series data, "unreachable" conclusions are premature.
6. **OMI's primary value: optimize before deploying.** The cheapest node is the one you don't need to install because you properly configured the existing ones.

## The Solution (OMI Methodology)

### Step 0: Optimize before deploying
Before installing a single new node, optimize existing infrastructure. In this case, changing hop_limit from 3 to 6 and adding strategic favorites unlocked connectivity that was always physically possible.

### Step 1: Measure reality
Deploy MeshMonitor. Collect real RSSI/SNR/hop data from every link. Identify what actually works vs what the map claims. Time-series data reveals intermittent connectivity that point-in-time checks miss.

### Step 2: Identify bottlenecks (not gaps)
The Corsica→Montalbano→Prato path analysis revealed that the bottleneck was configuration, not coverage. Messages arrived — they were just delayed and asymmetric due to hop starvation.

### Step 3: Model and validate
Use ITM propagation modeling with real terrain data (SRTM 30m) to validate that physical links are possible. Compare model predictions against actual RSSI measurements from Step 1.

### Step 4: Deploy ONLY if necessary
After optimization, if gaps remain, place nodes at modeled optimal locations. Validate against prediction. Feed results back into the model.

### Step 5: Document and replicate
The "Prato optimization" becomes a documented case study. The methodology becomes a template: "How to improve mesh coverage 10x with zero new hardware."

## Candidate Relay Sites (identified during Corsica analysis)

| Site | Elevation | Notes |
|------|-----------|-------|
| Poggio Castiglioni | ~380m | Abandoned ruin (~6m tall) + telecom tower nearby. Best candidate. |
| Artimino | ~350m | Historic village, panoramic position toward both Prato and coast |
| Carmignano alto | ~300m | Good elevation, views confirmed via Meshtastic traceroute |
| San Baronto | ~400m | Montalbano crest, excellent coverage both sides |
| Poggio alla Malva | ~250m | Lower but strategic for closing the valley gap |

## Hardware Used for This Analysis

- **Meshtastic client:** Station G2 (CLI1), stock antenna
- **MeshCore companion:** Heltec V4 (HV401-PO), stock antenna
- **Location:** Coastal cliff, Corsica (~50m ASL, clear line of sight to Italian mainland)
- **Existing infrastructure visible:** 80+ Meshtastic nodes, 15+ MeshCore nodes across 4+ countries

## Conclusion

The Corsica Paradox is not a Prato-specific problem. It exists everywhere in Europe where:
- Mesh nodes are deployed without coordination
- Nobody measures actual RF performance
- Maps create false confidence
- Configuration is left at defaults

**OMI exists to solve this class of problems systematically, at continental scale.**

---

*This case study is the founding observation of the OMI project. Every regional deployment should begin with identifying their own "Corsica Paradox" — the gap between perceived coverage and actual connectivity.*
