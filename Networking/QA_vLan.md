## Access ports and trunk ports

Both **access ports** and **trunk ports** are switch interfaces used to carry VLAN traffic, but they serve different purposes.

---

## Access port

An **access port** carries traffic for **one VLAN only**. It is typically connected to an end device such as:

- PC or laptop
- Printer
- Server
- IP phone
- Wireless access point in a simple configuration

```text
PC ───── Access Port ───── Switch
          VLAN 10
```

### How it works

- The connected device usually sends and receives **untagged Ethernet frames**.
- The switch assigns the port to a specific VLAN.
- When traffic enters the port, the switch internally associates it with that VLAN.
- Frames sent out to the end device are normally untagged.

Example:

```text
interface GigabitEthernet1/0/1
   switchport mode access
   switchport access vlan 10
```

This means the port belongs to VLAN 10.

---

## Trunk port

A **trunk port** carries traffic for **multiple VLANs**. It is typically used between:

- Switches
- A switch and router
- A switch and firewall
- A switch and wireless access point
- A switch and virtualization host

```text
Switch A ═════ Trunk Port ═════ Switch B
          VLAN 10, VLAN 20, VLAN 30
```

### How it works

- Frames are usually tagged using the **IEEE 802.1Q VLAN tag**.
- The tag identifies the VLAN to which each frame belongs.
- The receiving device uses the tag to keep traffic separated.

Example:

```text
VLAN 10 traffic → VLAN tag 10
VLAN 20 traffic → VLAN tag 20
VLAN 30 traffic → VLAN tag 30
```

Example configuration:

```text
interface GigabitEthernet1/0/24
   switchport mode trunk
   switchport trunk allowed vlan 10,20,30
```

This trunk allows VLANs 10, 20, and 30.

---

## Comparison

| Feature | Access port | Trunk port |
|---|---|---|
| VLANs carried | Usually one | Multiple |
| Typical connection | End device | Network devices |
| Frame tagging | Usually untagged | Usually tagged |
| Common use | PC, printer, server | Switch-to-switch connection |
| VLAN configuration | Access VLAN | Allowed VLAN list |
| Broadcast domain | One VLAN | Multiple VLANs |

---

## Native VLAN

On a trunk, the **native VLAN** is the VLAN whose traffic is sent **untagged**.

For example:

```text
Trunk:
- VLAN 10: tagged
- VLAN 20: tagged
- VLAN 99: untagged/native VLAN
```

The native VLAN must normally match on both ends of the trunk. A mismatch can cause connectivity problems and security risks.

---

## Example

Suppose two switches have the following VLANs:

```text
VLAN 10 – Engineering
VLAN 20 – Finance
```

A PC connected to an access port on VLAN 10 sends untagged traffic:

```text
PC ── untagged traffic ── Access Port VLAN 10
```

When the traffic travels between switches, the switch adds a VLAN tag:

```text
Switch A ══ tagged VLAN 10 traffic ══ Switch B
```

At the destination switch, the VLAN tag is removed before the frame is sent to the destination PC through its access port.

## Simple definition

> An **access port** connects an end device to one VLAN, while a **trunk port** connects network devices and carries traffic for multiple VLANs using VLAN tags.

### What is the difference between tagged and untagged traffic?


- **Tagged traffic:** Contains a VLAN ID in the Ethernet frame. It is mainly used on **trunk ports** to carry multiple VLANs.
- **Untagged traffic:** Does not contain a VLAN ID. It is mainly used on **access ports** for end devices assigned to one VLAN.

**Example:**

```text
PC → Access port: Untagged traffic
Switch → Switch trunk: Tagged traffic
```

## What is the purpose of the native VLAN?

The **native VLAN** is the VLAN whose traffic is sent **untagged over a trunk port**.

### Purpose

- Allows trunk links to carry untagged traffic.
- Supports devices or protocols that do not understand VLAN tags.
- Must be configured consistently on both ends of the trunk.

**Example:**

```text
Trunk:
VLAN 10, 20 → Tagged
Native VLAN 99 → Untagged
```

For security, a dedicated unused VLAN is often assigned as the native VLAN.

## What happens when a frame travels between two different VLANs?
A frame **cannot travel directly between different VLANs** because each VLAN is a separate Layer 2 network.

It requires **inter-VLAN routing** through a router or Layer 3 switch:

```text
VLAN 10 → Layer 3 switch/router → VLAN 20
```

The router or Layer 3 switch:

1. Receives the frame from VLAN 10.
2. Removes the Layer 2 header.
3. Routes the packet to VLAN 20.
4. Adds a new Layer 2 header.
5. Sends it to the destination device.

Access-control rules can allow or block communication between the VLANs.

## Explain broadcast, collision, and failure domains.
- **Broadcast domain:** A group of devices that receive the same broadcast traffic. Each VLAN is typically a separate broadcast domain.

- **Collision domain:** A network segment where devices could experience packet collisions. In modern switched networks, each switch port is usually a separate collision domain.

- **Failure domain:** The group of devices affected when a network component fails. For example, if one switch fails, all devices connected to that switch may be affected.

**Example:**

```text
VLAN 10 → One broadcast domain
Each switch port → Separate collision domain
One failed switch → Its connected devices form the failure domain
```