# What Is LAG in Networking?

**LAG** stands for **Link Aggregation Group**. It combines multiple physical network links into one logical connection.

For example, four 1-Gbps links can be combined into a single logical LAG:

```text
1 Gbps + 1 Gbps + 1 Gbps + 1 Gbps = 4 Gbps aggregate capacity
```

LAG is also commonly called:

- **Link aggregation**
- **Port channel**
- **EtherChannel** — Cisco terminology
- **Bonding**
- **NIC teaming**
- **Trunking** — in some vendor contexts

---

## Basic LAG Example

Without LAG:

```text
Switch A ───────── Switch B
          1 Gbps
```

With LAG:

```text
Switch A ═════════ Switch B
         │ │ │ │
       4 × 1-Gbps links
```

The four physical links operate as one logical interface.

---

# Why Is LAG Used?

| Benefit | Explanation |
|---|---|
| **Higher aggregate bandwidth** | Multiple links provide greater total capacity |
| **Redundancy** | If one link fails, the remaining links can continue carrying traffic |
| **Load balancing** | Traffic is distributed across the member links |
| **Simplified management** | The group is managed as one logical interface |
| **Improved availability** | A single cable or port failure does not necessarily disconnect the connection |

---

# How LAG Works

1. Multiple physical interfaces are selected.
2. They are configured as members of the same logical group.
3. The device creates one logical interface.
4. A hashing algorithm selects a physical link for each traffic flow.
5. If one link fails, traffic is redistributed across the remaining links.

Example:

```text
Logical interface: Port-Channel 1

Physical members:
- Port 1
- Port 2
- Port 3
- Port 4
```

The connected devices must generally agree on:

- Number of links
- Speed
- Duplex
- VLAN configuration
- LAG mode
- LACP settings, if used

---

# LAG and Load Balancing

LAG usually does **not** divide a single connection equally across every link.

Instead, traffic is assigned using a hash based on values such as:

- Source MAC address
- Destination MAC address
- Source and destination IP addresses
- Source and destination TCP/UDP ports

For example:

```text
Flow A → Link 1
Flow B → Link 2
Flow C → Link 3
Flow D → Link 4
```

A single TCP connection may use only one physical link, depending on the hashing method.

Therefore:

> A four-link LAG increases total capacity across multiple flows, but one individual flow may still be limited to the speed of one member link.

---

# LAG Protocols and Modes

## Static LAG

A static LAG is manually configured without a negotiation protocol.

| Characteristic | Description |
|---|---|
| Configuration | Manually configured on both devices |
| Protocol | No negotiation protocol |
| Advantage | Simple |
| Disadvantage | Misconfiguration may cause loops or traffic problems |

Both sides must be configured consistently.

---

## LACP

**LACP** stands for **Link Aggregation Control Protocol**. It is standardized as **IEEE 802.1AX**.

LACP automatically negotiates and monitors the links in an aggregation group.

| LACP Mode | Behavior |
|---|---|
| **Active** | Actively sends LACP packets and attempts to form a bundle |
| **Passive** | Waits for LACP packets; does not initiate negotiation |
| **On** | Static aggregation; LACP is not used |

Common combinations:

| Side A | Side B | Result |
|---|---|---|
| Active | Active | LAG forms |
| Active | Passive | LAG forms |
| Passive | Passive | LAG usually does not form |
| On | On | Static LAG may form, but no LACP negotiation occurs |
| On | Active/Passive | Usually an incompatible configuration |

Best practice is generally:

```text
Active + Active
```

or:

```text
Active + Passive
```

---

# LAG Device Examples

LAG can be configured between:

- Switch and switch
- Switch and server
- Switch and router
- Switch and firewall
- Switch and storage device
- Switch and wireless controller
- Server and server, depending on the operating system and hardware

Example:

```text
Server NIC 1 ─────┐
Server NIC 2 ─────┼── Switch
Server NIC 3 ─────┤
Server NIC 4 ─────┘
```

The server uses NIC teaming or bonding, while the switch uses LAG or a port channel.

---

# LAG at the OSI Layer

LAG operates primarily at:

> **Layer 2 — Data Link layer**

It works with Ethernet interfaces and frames.

However, Layer 3 configuration can be placed on top of the logical aggregated interface.

Example:

```text
Physical ports → LAG/Port Channel → IP address
```

---

# LAG vs VLAN Trunk

These terms are different:

| Feature | LAG | VLAN Trunk |
|---|---|---|
| Purpose | Combines multiple physical links | Carries multiple VLANs over a link |
| Main function | Bandwidth aggregation and redundancy | VLAN transport |
| Protocol | LACP or static configuration | IEEE 802.1Q |
| Example | Four links combined as one logical link | VLANs 10, 20, and 30 carried over one link |

They can also be used together:

```text
Multiple physical links
        ↓
      LAG
        ↓
  802.1Q VLAN trunk
```

---

# LAG vs STP

| Feature | LAG | STP |
|---|---|---|
| Purpose | Uses multiple links together | Prevents Layer 2 loops |
| Link usage | All member links can forward traffic | Redundant links may be blocked |
| Failure handling | Removes the failed member link | May recalculate the spanning-tree path |
| Protocol | LACP or static aggregation | STP, RSTP, or MSTP |

A LAG is usually treated as one logical link by Spanning Tree Protocol. This allows the physical member links to be used without creating a separate Layer 2 loop.

---

# LAG Example With Bandwidth

Suppose two switches are connected using four 10-Gbps links.

| Item | Value |
|---|---:|
| Number of physical links | 4 |
| Speed of each link | 10 Gbps |
| Aggregate capacity | 40 Gbps |
| Capacity of one individual flow | Usually up to 10 Gbps |
| Link failure effect | Remaining three links continue operating |

If one link fails:

```text
Original capacity: 40 Gbps
Remaining capacity: 30 Gbps
```

---

# Important LAG Requirements

For a LAG to work correctly, member links usually need compatible:

- Speed
- Duplex settings
- VLAN mode
- Native VLAN
- Allowed VLAN list
- MTU
- LACP or static mode
- Interface type
- STP settings

On a switch-to-switch LAG, both ends must normally configure the same logical aggregation group.

---

# Common LAG Problems

| Problem | Possible Cause |
|---|---|
| LAG does not form | Mismatched LACP modes or configuration |
| Only one link is used | Limited traffic flows or hash algorithm |
| Intermittent connectivity | Inconsistent VLAN or trunk configuration |
| Packet loss | Cable, transceiver, or interface errors |
| Broadcast storm | Incorrect static LAG or loop configuration |
| Some VLANs do not work | Allowed VLAN lists do not match |
| Member link is suspended | Speed, duplex, MTU, or LACP mismatch |
| Uneven traffic distribution | Hash algorithm or traffic pattern |

---

# Simple Definition

> **LAG combines two or more physical Ethernet links into one logical link to provide greater total bandwidth, load balancing, and redundancy.**

The preferred dynamic method is usually **LACP**, defined by **IEEE 802.1AX**.