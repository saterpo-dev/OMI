# OMI — Vision & Strategy

## The 20-Year Thesis

In 2026, the world has tens of thousands of independently deployed radio nodes: LoRa mesh (Meshtastic, MeshCore), digital radio repeaters (DMR with 50,000+ registered repeaters on BrandMeister alone, D-STAR, C4FM/Fusion), packet radio (AX.25), and emerging technologies (Reticulum, WiFi HaLow). But these are all **implementations** — today's answers to a permanent question:

> How do humans communicate when centralized infrastructure is degraded, absent, or insufficient?

And a second question nobody is asking yet:

> How do you make ALL available radio technologies work together as a single, intelligent delivery system?

OMI answers both. It is the **permanent framework** for monitoring, optimizing, coordinating, and routing communications across ANY radio network — today's and tomorrow's.

## The Core Innovation: Protocols as Plug-ins

OMI treats radio protocols the way an operating system treats hardware drivers: as pluggable modules behind a standard interface.

```
Today (2026):
  - LoRa Mesh: Meshtastic, MeshCore
  - Crypto Transport: Reticulum (already multi-transport)
  - Digital Radio: DMR, D-STAR, C4FM/Fusion, P25
  - Packet Radio: AX.25, Dire Wolf
  - Backhaul: WiFi, WireGuard, TCP/IP

Emerging (2027-2028):
  - WiFi HaLow (802.11ah) — sub-GHz, long-range Wi-Fi for IoT
  - LoRa 2.4 GHz — higher bandwidth LoRa variant
  - nRF52/nRF24 custom mesh
  - Satellite IoT (Swarm, Kineis)

Future (2029+):
  - Whatever comes next — OMI doesn't care what it's called
```

The framework doesn't change when a new protocol emerges. A new transport module is written (implementing OMI's standard interface), and the entire optimization/monitoring/routing stack works with it immediately.

## What Makes This Different from Everything Else

| Project | What it does | What it doesn't do |
|---------|-------------|-------------------|
| Meshtastic | LoRa mesh communication | Monitor, optimize, or coordinate with other protocols |
| MeshCore | Hybrid-routing LoRa mesh | Same — single protocol, no cross-network intelligence |
| Reticulum | Multi-transport encrypted routing | Routing only — no monitoring, no AI, no optimization methodology |
| BrandMeister | DMR network linking | Single protocol, no optimization, no open data |
| APRS | Packet radio position/telemetry | Legacy protocol, no AI, no multi-protocol coordination |
| The Things Network | LoRaWAN for IoT | Centralized, not mesh, not multi-protocol |
| **OMI** | **Meta-framework for ALL protocols** | **Doesn't transmit packets — makes everything else transmit them better** |

Nobody else is building:
- A unified monitoring layer across ALL radio technologies
- AI-driven optimization that works regardless of protocol
- Cross-transport routing intelligence (packet delivery using whatever's available)
- Hardware certification that spans multiple protocols
- A methodology for regional deployment exportable globally

## Protocol Agnosticism as Architecture

OMI's layer model ensures no protocol is privileged:

```
L6: Community & Governance  — protocol-independent (standards, data, publications)
L5: Command & Control       — protocol-independent (dashboard, API, Network-as-Code)
L4: AI Agents               — protocol-independent (analysis works on normalized data)
L3: Intelligence            — protocol-independent (RF physics, routing decisions)
L2: Monitoring              — protocol-aware (collectors per protocol, output normalized)
L1: Transport Modules       — protocol-specific (one module per protocol)
L0: Physical Infrastructure — protocol-independent (sites, power, antennas)
```

Only L1 (Transport Modules) and the lower part of L2 (protocol-specific collectors) know anything about specific protocols. Everything above L2 operates on normalized data. This is why OMI survives any protocol becoming obsolete.

## The Cross-Transport Routing Vision

The ultimate OMI capability: given a packet from point A to point B, determine the optimal delivery path **across multiple heterogeneous networks**.

This is not theoretical. The building blocks exist:
- Reticulum already does multi-transport routing (TCP, UDP, serial, LoRa, I2P)
- Meshtastic has MQTT gateways bridging to IP
- DMR links via BrandMeister across the internet
- MeshCore can expose TCP interfaces

What's missing is the **intelligence layer** that:
1. Knows what transports are available at any geographic point
2. Knows the real-time health of each transport
3. Can compute the optimal route considering latency, reliability, capacity, and cost
4. Can adapt in real-time when a transport degrades

OMI provides this intelligence. It's the "BGP of radio" — except instead of routing between autonomous systems on the internet, it routes between autonomous radio networks in the physical world.

## Value Proposition by Stakeholder

### Community Operators (free, always)
- Free monitoring of existing nodes (any protocol)
- Optimization recommendations based on real telemetry data
- Visibility into regional network health they can't get anywhere else
- Community recognition and gamification (contribution scoring)
- Access to the global dataset for their own analysis

### Hardware Vendors (partnership)
- Real-world field testing at a scale no lab can replicate
- "OMI Certified" label — trusted by the largest multi-protocol radio community
- Performance benchmarks across hundreds of deployment scenarios
- Direct feedback channel from operators deploying their products
- Early adopter access for new products
- Co-marketing through OMI publications and portal

### Universities & Research Institutions (open data + methodology)
- First open multi-protocol RF propagation dataset in real European terrain
- Validated measurement methodology (reproducible, peer-reviewable)
- Student projects with real-world impact and publication potential
- Multi-disciplinary scope: RF engineering, data science, network theory, geography, AI/ML, urban planning
- EU research funding eligibility through structured output (Horizon Europe, ESA)

### Civil Protection & Emergency Services (methodology + training)
- Turnkey regional deployment methodology: survey → deploy → validate in days
- Proven emergency communication fallback, documented and tested
- Interoperability across multiple radio technologies (not locked to one vendor)
- Training programs for volunteer operators (ARI integration)
- Cross-border coordination standard for EU civil protection exercises

### Cloud Providers (infrastructure sponsorship)
- Showcase for edge computing + IoT monitoring at continental scale
- Positive ESG/community impact story (open-source, emergency comms)
- Low compute requirements (telemetry + ML inference, not HPC)
- High visibility in open-source ecosystem and academic citations

### Radio Technology Companies (R&D partnership)
- Real-world validation of new technologies (HaLow, LoRa 2.4G, etc.)
- Comparative data against existing technologies in same terrain
- Integration pathway into largest open radio monitoring framework
- Co-development of OMI transport modules for their products

## The Network Effect (Flywheel)

```
More nodes monitored
  → Better data quality
    → Better AI recommendations
      → Better network performance
        → More operators join
          → More nodes monitored (loop)

More protocols integrated
  → More cross-protocol routing paths
    → Higher delivery success rate
      → More value for every participant
        → More protocols want integration (loop)

More regions deployed
  → Comparative data across geographies
    → Better propagation models
      → Faster new region onboarding
        → More regions deployed (loop)

More publications
  → More university interest
    → More student contributors
      → More research output
        → More publications (loop)
```

This flywheel has no natural ceiling. Unlike a single protocol (which maxes out at its technical limits), OMI grows with every new technology, every new region, every new participant.

## Governance Model

### Technical Steering Committee (TSC)

Initial composition:
- **IU5VMI (Salvatore Terranova)** — Founder, architecture, AI strategy
- TBD — RF Engineering Lead (post-pilot recruitment)
- TBD — Platform/DevOps Lead (post-portal development)
- TBD — Research/Academic Liaison (post-university partnerships)

Operating principles:
- Rough consensus for routine decisions
- RFC process for architectural changes (documented in `rfc/`)
- Apache-2.0 licensing — vendor-friendly, no copyleft restrictions
- Meritocratic contributor advancement
- Transparent decision log

### RFC Process

Major changes (new layers, spec modifications, governance changes) follow:
1. Draft RFC published in `rfc/` with `status: draft`
2. Community comment period (minimum 14 days)
3. TSC review and vote
4. Status changes to `accepted` or `rejected` with rationale

## Financial Sustainability

OMI is free for everyone. Sustainability comes from:

1. **Sponsorships:** cloud providers (infrastructure), hardware vendors (testing program fees)
2. **Grants:** EU Horizon Europe, ESA (satellite integration), national research funding
3. **Consulting:** regional deployment assistance for institutions (Civil Protection, municipalities)
4. **Certification fees:** hardware vendors pay for OMI Certified testing (covers lab costs)
5. **Training:** paid workshops for emergency services and professional operators

Zero advertising. Zero user data monetization. Zero vendor lock-in.

## Timeline to Global Scale

```
2026 H2:   Pilot Tuscany — prove methodology works, first Field Reports
2027 H1:   Italian expansion — 5+ regions, first university partnerships
2027 H2:   EU Alps corridor (CH, AT, DE) — first cross-border deployment
2028 H1:   Pan-European (10+ countries) — standardized, federated instances
2028 H2:   First non-EU deployment (Americas or Asia-Pacific)
2029:      Protocol diversification — WiFi HaLow, satellite IoT, new tech
2030+:     Global platform — hundreds of regions, dozens of protocols
```

This timeline is aggressive but achievable because:
1. The hardware already exists (deployed by individual operators worldwide)
2. The methodology is designed for copy-paste replication
3. Open-source means unlimited contributors once critical mass is reached
4. Zero hardware cost for OMI itself (it leverages existing infrastructure)
5. Each new region validates and improves the methodology for the next

## What OMI Is NOT

OMI does NOT:
- Replace cellular networks (4G/5G/6G)
- Replace the internet (TCP/IP, fiber, satellite)
- Replace amateur radio voice modes (HF/VHF/UHF SSB/FM)
- Replace emergency broadcasting systems
- Replace military communications
- Compete with commercial IoT platforms

OMI COMPLEMENTS all of these by providing:
- A resilient last-mile layer when primary infrastructure is degraded
- A coordination framework for volunteer emergency networks
- A proving ground for next-generation wireless technology
- A citizen-science platform for RF propagation research
- A global open dataset for academic use
- The intelligence layer that makes heterogeneous radio networks cooperate

---

*"The best network is not the one with the most nodes — it's the one where every node is optimally placed, optimally configured, and optimally connected to every other available network."*

— OMI Design Philosophy
