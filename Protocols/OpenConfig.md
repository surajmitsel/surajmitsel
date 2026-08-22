# What Is OpenConfig?

**OpenConfig** is a collection of **vendor-neutral YANG data models** used to configure and monitor network devices.

It provides a common data structure for devices from different vendors such as Cisco, Juniper, Arista, and Nokia.

> **OpenConfig is not a protocol.** It is a data model.

---

## Why Is OpenConfig Used?

Without OpenConfig, each vendor may use different commands and data formats.

OpenConfig provides a standard model for:

- Interfaces
- BGP
- OSPF
- VLANs
- Routing instances/VRFs
- QoS
- System configuration
- Hardware and platform information
- Telemetry data

This makes **multi-vendor network automation** easier.

---

## OpenConfig Architecture

```text
Automation Controller
          ↓
   gNMI / NETCONF
          ↓
 OpenConfig YANG Model
          ↓
 Network Device
```

| Component | Purpose |
|---|---|
| **OpenConfig** | Defines the network data model |
| **YANG** | Language used to describe the model |
| **gNMI** | Protocol commonly used with OpenConfig |
| **NETCONF** | Another protocol that can use YANG models |
| **JSON/Protobuf/XML** | Data encoding formats |

---

## Example

An OpenConfig interface configuration may look like:

```json
{
  "name": "Ethernet1",
  "description": "Uplink-to-Core",
  "enabled": true,
  "mtu": 9000
}
```

The automation system can send this configuration using **gNMI** or **NETCONF**.

---

## OpenConfig vs NETCONF

| Feature | OpenConfig | NETCONF |
|---|---|---|
| Type | Data model | Network management protocol |
| Defines | What data looks like | How data is exchanged |
| Format | YANG model | XML messages |
| Transport | Not applicable | Usually SSH, TCP port 830 |
| Example | Interface or BGP model | `<edit-config>` operation |

### Simple Relationship

```text
OpenConfig = What to configure
NETCONF/gNMI = How to configure it
```

---

## Interview Answer

> **OpenConfig is a vendor-neutral set of YANG data models used for multi-vendor network configuration and monitoring. It is not a protocol. Protocols such as gNMI, NETCONF, and RESTCONF use OpenConfig models to exchange structured configuration and telemetry data.**