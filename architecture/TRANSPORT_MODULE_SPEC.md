# OMI Transport Module Specification v1.0

## Overview

An OMI Transport Module is a plug-in that integrates a specific radio protocol into the OMI framework. Each module implements a standard interface that allows OMI's monitoring, optimization, and routing layers to work with any protocol without modification.

This document defines the interface contract that all transport modules must implement.

## Module Structure

```
transport-modules/
└── <protocol-name>/
    ├── manifest.yaml          # Module declaration (required)
    ├── collector.py           # Telemetry collector (required)
    ├── actions.py             # Command interface (optional)
    ├── normalizer.py          # Protocol → OMI schema mapper (required)
    ├── tests/
    │   ├── test_collector.py
    │   └── test_normalizer.py
    └── README.md              # Module documentation
```

## Manifest (manifest.yaml)

Every module must declare its capabilities:

```yaml
omi_transport_module: "1.0"

module:
  id: "meshtastic"
  name: "Meshtastic LoRa Mesh"
  version: "1.0.0"
  author: "OMI Contributors"
  license: "Apache-2.0"
  protocol_version: "2.7.x"
  homepage: "https://meshtastic.org"

radio:
  type: "lora_mesh"
  frequency_mhz: 868.0
  band: "EU_868"
  modulation: "LoRa"
  bandwidth_khz: 250
  spreading_factor: 11
  coding_rate: "4/8"

capabilities:
  max_payload_bytes: 228
  max_range_km: 250
  typical_range_km: 5-15
  typical_latency_ms: 500-5000
  bidirectional: true
  encryption: "AES-256-CTR (PSK or PKC)"
  supports_relay: true
  supports_store_forward: true
  max_hops: 7
  power_consumption: "low"
  position_reporting: true
  neighbor_discovery: true

telemetry_sources:
  - id: "mqtt"
    type: "mqtt"
    description: "Subscribe to Meshtastic MQTT gateway"
    config:
      topics:
        - "msh/+/2/json/+/+"
      default_port: 1883
    priority: 1

  - id: "tcp"
    type: "tcp"
    description: "Direct TCP to WiFi-enabled node"
    config:
      default_port: 4403
      protocol: "meshtastic_serial_over_tcp"
    priority: 2

  - id: "serial"
    type: "serial"
    description: "USB serial connection to node"
    config:
      baud: 115200
      requires_usb: true
    priority: 3
    note: "Not recommended for VM/LXC deployments"

metrics_provided:
  - id: "rssi"
    type: "numeric"
    unit: "dBm"
    description: "Received Signal Strength Indicator"
  - id: "snr"
    type: "numeric"
    unit: "dB"
    description: "Signal-to-Noise Ratio"
  - id: "hop_count"
    type: "integer"
    description: "Number of hops from origin"
  - id: "airtime_utilization"
    type: "percentage"
    description: "Channel utilization percentage"
  - id: "battery_level"
    type: "percentage"
    description: "Node battery level"
  - id: "voltage"
    type: "numeric"
    unit: "V"
    description: "Battery voltage"
  - id: "position"
    type: "geo_point"
    description: "Latitude/Longitude/Altitude"
  - id: "neighbor_list"
    type: "node_list"
    description: "Known neighbors with signal quality"
  - id: "temperature"
    type: "numeric"
    unit: "celsius"
    description: "Device temperature"

actions:
  - id: "restart_node"
    description: "Reboot the node"
    requires_admin: true
    risk: "medium"
  - id: "update_config"
    description: "Push configuration changes"
    requires_admin: true
    risk: "medium"
  - id: "set_channel"
    description: "Change channel configuration"
    requires_admin: true
    risk: "high"
  - id: "request_position"
    description: "Request position update from node"
    requires_admin: false
    risk: "low"
  - id: "traceroute"
    description: "Trace packet path to destination"
    requires_admin: false
    risk: "low"

gateway_capabilities:
  bridge_to_ip: true
  bridge_method: "mqtt"
  supports_multi_subscriber: true
  note: "Standard MQTT allows multiple consumers on same broker"
```

## Collector Interface (collector.py)

```python
from abc import ABC, abstractmethod
from typing import AsyncIterator
from dataclasses import dataclass
from datetime import datetime


@dataclass
class RawTelemetryEvent:
    """Raw event from a transport module before normalization."""
    timestamp: datetime
    source_id: str          # protocol-native node ID (e.g., "!a2eb61fc")
    event_type: str         # protocol-specific event type
    payload: dict           # protocol-specific data


class TransportCollector(ABC):
    """Base class for all OMI transport module collectors."""

    @abstractmethod
    async def connect(self, config: dict) -> None:
        """Establish connection to telemetry source.
        
        Args:
            config: Source-specific configuration from manifest telemetry_sources
        """
        ...

    @abstractmethod
    async def stream(self) -> AsyncIterator[RawTelemetryEvent]:
        """Yield raw telemetry events as they arrive.
        
        This is a long-running async generator. It should handle
        reconnection internally and never terminate unless disconnect() 
        is called.
        """
        ...

    @abstractmethod
    async def disconnect(self) -> None:
        """Clean shutdown of the collector."""
        ...

    @abstractmethod
    async def health_check(self) -> bool:
        """Return True if the collector is receiving data."""
        ...
```

## Normalizer Interface (normalizer.py)

```python
from abc import ABC, abstractmethod
from dataclasses import dataclass
from datetime import datetime
from typing import Optional


@dataclass
class OMITelemetryRecord:
    """Normalized telemetry record in OMI standard schema."""
    ts: datetime
    node_id: str              # OMI-prefixed: "msht_!a2eb61fc"
    protocol: str             # module ID from manifest
    metric_type: str          # from manifest metrics_provided
    value_numeric: Optional[float] = None
    value_json: Optional[dict] = None
    source_node: Optional[str] = None
    region_id: str = "default"


@dataclass
class OMINodeRecord:
    """Normalized node information."""
    node_id: str              # OMI-prefixed
    protocol: str
    hardware: Optional[str] = None
    firmware: Optional[str] = None
    owner_callsign: Optional[str] = None
    latitude: Optional[float] = None
    longitude: Optional[float] = None
    altitude_m: Optional[float] = None


@dataclass
class OMILinkRecord:
    """Normalized link quality measurement."""
    ts: datetime
    from_node: str
    to_node: str
    protocol: str
    rssi_dbm: Optional[float] = None
    snr_db: Optional[float] = None
    hop_count: Optional[int] = None
    latency_ms: Optional[int] = None


class TransportNormalizer(ABC):
    """Converts protocol-specific data to OMI standard schema."""

    MODULE_PREFIX: str  # e.g., "msht" for meshtastic, "mshc" for meshcore

    @abstractmethod
    def normalize_event(self, event: "RawTelemetryEvent") -> list["OMITelemetryRecord"]:
        """Convert a raw event to one or more OMI telemetry records.
        
        A single protocol event may produce multiple OMI records
        (e.g., a Meshtastic position packet contains lat, lon, alt, battery).
        """
        ...

    @abstractmethod
    def extract_node_info(self, event: "RawTelemetryEvent") -> Optional["OMINodeRecord"]:
        """Extract node metadata from an event (if present)."""
        ...

    @abstractmethod
    def extract_link_info(self, event: "RawTelemetryEvent") -> Optional["OMILinkRecord"]:
        """Extract link quality data from an event (if present)."""
        ...

    def make_node_id(self, native_id: str) -> str:
        """Convert protocol-native ID to OMI-prefixed ID."""
        return f"{self.MODULE_PREFIX}_{native_id}"
```

## Actions Interface (actions.py) — Optional

```python
from abc import ABC, abstractmethod
from dataclasses import dataclass
from typing import Optional


@dataclass
class ActionResult:
    success: bool
    message: str
    data: Optional[dict] = None


class TransportActions(ABC):
    """Command interface for a transport module (optional)."""

    @abstractmethod
    async def execute_action(
        self, 
        node_id: str, 
        action_id: str, 
        params: dict
    ) -> ActionResult:
        """Execute an action on a node.
        
        Args:
            node_id: OMI-prefixed node ID
            action_id: Action from manifest actions list
            params: Action-specific parameters
            
        Returns:
            ActionResult with success status and message
        """
        ...

    @abstractmethod
    async def can_reach(self, node_id: str) -> bool:
        """Check if we have a command path to this node."""
        ...
```

## Node ID Convention

All node IDs in OMI are prefixed with the module ID to avoid collisions:

| Protocol | Prefix | Example Native ID | OMI Node ID |
|----------|--------|------------------|-------------|
| Meshtastic | `msht` | `!a2eb61fc` | `msht_!a2eb61fc` |
| MeshCore | `mshc` | `RPT01-PO` | `mshc_RPT01-PO` |
| Reticulum | `rns` | `<hex-hash>` | `rns_<hex-hash>` |
| DMR | `dmr` | `2227001` (DMR ID) | `dmr_2227001` |
| D-STAR | `dstr` | `IU5VMI` | `dstr_IU5VMI` |
| AX.25 | `ax25` | `IU5VMI-7` | `ax25_IU5VMI-7` |

## Module Registration

To register a new transport module with an OMI instance:

1. Place module directory in `transport-modules/<protocol-name>/`
2. Validate manifest: `omi validate-module <protocol-name>`
3. Run collector tests: `omi test-module <protocol-name>`
4. Register with instance: `omi register-module <protocol-name>`
5. Configure telemetry source: `omi configure-source <protocol-name> <source-id>`

## Module Development Workflow

1. Copy `transport-modules/_template/` as starting point
2. Edit `manifest.yaml` with protocol capabilities
3. Implement `collector.py` (connect to telemetry source)
4. Implement `normalizer.py` (convert to OMI schema)
5. Optionally implement `actions.py` (command interface)
6. Write tests against mock data
7. Test against real hardware
8. Submit PR to OMI repository

## Versioning

- Manifest format version: `omi_transport_module: "1.0"` (this spec)
- Module version: semver in `module.version`
- Breaking changes to the spec increment the major version
- Modules targeting older spec versions remain compatible via adapter layer

## Example: Minimal Module (skeleton)

```yaml
# transport-modules/halow/manifest.yaml
omi_transport_module: "1.0"

module:
  id: "halow"
  name: "WiFi HaLow (802.11ah)"
  version: "0.1.0"
  author: "TBD"
  license: "Apache-2.0"
  protocol_version: "IEEE 802.11ah"

radio:
  type: "wifi_mesh"
  frequency_mhz: 900.0
  band: "900_ISM"
  modulation: "OFDM"

capabilities:
  max_payload_bytes: 7991
  max_range_km: 1.0
  typical_range_km: 0.3-0.5
  typical_latency_ms: 10-100
  bidirectional: true
  encryption: "WPA3"
  supports_relay: true
  power_consumption: "medium"

telemetry_sources:
  - id: "snmp"
    type: "snmp"
    description: "SNMP polling of HaLow AP"
    config:
      default_port: 161
      oid_prefix: "1.3.6.1.4.1.xxxxx"
    priority: 1

metrics_provided:
  - id: "rssi"
    type: "numeric"
    unit: "dBm"
  - id: "throughput"
    type: "numeric"
    unit: "kbps"
  - id: "client_count"
    type: "integer"

actions: []

gateway_capabilities:
  bridge_to_ip: true
  bridge_method: "native_ip"
```
