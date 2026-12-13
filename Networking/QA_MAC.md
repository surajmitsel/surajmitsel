## What happens when a switch receives a frame with an unknown destination MAC address?
When a switch receives a frame with an **unknown destination MAC address**, it **floods the frame** out of all ports in the same VLAN, except the port where it was received.

This is called **unknown unicast flooding**.

The switch also learns the **source MAC address** and records it in its MAC address table.

```text
Unknown destination MAC → Flood within the VLAN
Known source MAC → Add to MAC address table
```

## What is MAC flooding?
**MAC flooding** is an attack where an attacker sends many frames with fake source MAC addresses to fill a switch’s MAC address table.

When the table is full, the switch may flood traffic like a hub, allowing the attacker to capture traffic.

### Prevention

- Port security
- MAC address limits
- 802.1X authentication
- Monitoring unusual MAC addresses or traffic patterns

## How do you prevent Layer 2 loops?

Layer 2 loops are mainly prevented using **Spanning Tree Protocol (STP)**.

### Common methods

- Enable **STP/RSTP/MSTP** on switches.
- Configure the correct **root bridge**.
- Use **BPDU Guard** on edge/access ports.
- Enable **Loop Guard** and **Root Guard** where appropriate.
- Configure **PortFast** only on ports connected to end devices.
- Use **LACP** for redundant links instead of connecting unmanaged parallel links.
- Avoid incorrect or unauthorized switch connections.

## Explain STP, RSTP, and MSTP.
- **STP (Spanning Tree Protocol):** Prevents Layer 2 loops by blocking redundant links. It is reliable but slow to recover, typically taking around 30–50 seconds.

- **RSTP (Rapid STP):** An improved version of STP. It provides much faster convergence, usually within a few seconds.

- **MSTP (Multiple Spanning Tree Protocol):** Groups multiple VLANs into a smaller number of spanning-tree instances. This reduces switch processing and allows load sharing across different paths.

```text
STP  → Slow, basic loop prevention
RSTP → Faster convergence
MSTP → Multiple VLANs mapped to spanning-tree instances
```

## What is a root bridge
A **root bridge** is the main reference switch in an STP network.

### Key points

- STP selects one root bridge for each spanning-tree instance.
- The switch with the **lowest Bridge ID** becomes the root.
- Bridge ID is based on:
  - Bridge priority
  - MAC address (used as a tie-breaker)
- All other switches calculate their best path toward the root.
- Redundant paths may be placed into a blocking state to prevent loops.

You can manually select the root by configuring a lower STP priority on the desired switch.

## How is the STP root bridge selected
The STP root bridge is selected using the **lowest Bridge ID**.

The Bridge ID consists of:

1. **Bridge priority** — checked first  
2. **MAC address** — used as a tie-breaker

### Selection order

```text
Lowest bridge priority → Root bridge
If priorities match → Lowest MAC address wins
```

Example:

```text
Switch A: Priority 32768, MAC 00:11:22...
Switch B: Priority 24576, MAC 00:AA:BB...
```

**Switch B becomes the root** because it has the lower priority.

Administrators normally configure the desired root switch with a lower priority rather than relying on MAC addresses.

## What is a broadcast storm
A **broadcast storm** occurs when excessive broadcast traffic continuously circulates through a network, usually because of a **Layer 2 loop**.

### Effects

- High bandwidth usage
- Switch CPU overload
- Slow or failed network communication
- Possible complete network outage

### Prevention

- Enable STP/RSTP
- Use broadcast storm control
- Avoid incorrect switch connections
- Monitor unusual broadcast traffic
- Use BPDU Guard on end-device ports