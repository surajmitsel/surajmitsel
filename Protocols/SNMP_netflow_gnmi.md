These three protocols collect different kinds of network data, so you often use more than one together.

## What each one is

**SNMP (Simple Network Management Protocol)**
- It's the oldest and most universal option, and nearly every device supports it, including switches, PDUs, UPSs, printers and storage arrays.
- It works by **polling**. A manager (the collector) asks the device for values identified by OIDs, which are defined in MIBs. Examples are interface counters, CPU, temperature and fan status.
- The device can also send **traps/informs**, which are unsolicited alerts such as "link down".
- It uses UDP 161 and 162. v1 and v2c send the community string in clear text. **v3** adds authentication and encryption, so use v3 where you can.
- Weaknesses: polling is typically every 1 to 5 minutes, it's inefficient at scale, and it's mostly read-oriented. MIBs are vendor-specific and messy.

**NetFlow (and IPFIX, sFlow, J-Flow)**
- It doesn't report device health. It describes **traffic**: who talked to whom, over which ports and protocols, and how many bytes and packets.
- The router or switch builds **flow records**, which summarize each conversation, and **exports** them to a flow collector. NetFlow v9 and IPFIX (the IETF standard) are the common versions. sFlow is a sampled alternative.
- It's usually UDP, to a port such as 2055 or 4739.
- It answers questions like "what is eating my WAN link?", "which hosts are talking to this IP?" and "is there a DDoS or data exfiltration?"
- It tells you nothing about CPU, memory or hardware faults, and it carries no payload content.

**gNMI (gRPC Network Management Interface)**
- This is the modern **streaming telemetry** approach, built on gRPC, HTTP/2 and Protobuf, with TLS.
- The collector **subscribes** to YANG-modelled paths (OpenConfig or vendor models). The device then **pushes** updates, either periodically (for example every 1 to 10 seconds) or **on change**.
- It also supports Get and Set, so it can do configuration as well as monitoring.
- It's efficient, near real time, structured and secure. The catch is that you need a reasonably modern device and OS with gNMI support, and the collector side (Telegraf, gnmic, Prometheus exporters) takes more setup.

## Quick comparison

| | SNMP | NetFlow/IPFIX | gNMI |
|---|---|---|---|
| Data type | Device metrics, status, alerts | Traffic flows (who/what/how much) | Device metrics, state and config |
| Model | Pull (plus traps) | Push, from the device | Push (subscribe), plus Get/Set |
| Granularity | Minutes | Per flow, aggregated | Seconds or on change |
| Security | v3 is good, v1/v2c is weak | Mostly unauthenticated UDP | TLS and auth built in |
| Device support | Almost everything | Routers, switches, firewalls | Modern network OSes |
| Overhead at scale | High | Moderate | Low |

## When to choose which

- **Legacy or mixed gear, or PDUs, UPSs and storage arrays**: SNMP. It's often the only option. Use v3 and also enable traps for fault alerts.
- **Traffic visibility, capacity planning, security forensics, top talkers, billing**: NetFlow or IPFIX. Use sFlow if the hardware only supports that.
- **Modern data center or cloud-scale networks that need fast, granular, automatable telemetry**: gNMI. Typical sources are Arista EOS, Cisco NX-OS and IOS-XR, Juniper, and Nokia SR Linux.
- **Full observability**: combine them. Use gNMI or SNMP for device health, NetFlow for traffic, and SNMP traps or gNMI on-change events for alerting.

A common migration path is to keep SNMP for the long tail of older devices, add NetFlow for traffic analysis, and move high-value network devices to gNMI as they're refreshed.

On NetApp specifically, ONTAP supports SNMP (v1, v2c and v3, plus traps), and NetApp Harvest mostly uses the REST API and ZAPI rather than gNMI. I haven't checked the current ONTAP documentation for this, so verify it there if it matters for your design.

If you tell me the devices you need to monitor, I can suggest which protocol and collector tool fits.