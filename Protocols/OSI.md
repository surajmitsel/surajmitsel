# OSI Model: Layers, Responsibilities, Devices, and Protocols

| Layer No. | Layer Name | Main Responsibility | Data Unit | Address Used | Common Devices | Common Protocols/Standards |
|---:|---|---|---|---|---|---|
| **7** | **Application** | Provides network services directly to applications such as web browsers, email clients, and file-transfer programs | Data | User/application identifiers | Proxy server, web server, mail server, DNS server, DHCP server, Layer 7 firewall | HTTP, HTTPS, FTP, SFTP, SMTP, POP3, IMAP, DNS, DHCP, SSH, SNMP, NTP, LDAP, SMB, MQTT |
| **6** | **Presentation** | Translates, encrypts, decrypts, compresses, and formats data | Data | Not normally applicable | SSL/TLS terminator, encryption gateway, compression gateway, application gateway | TLS/SSL, ASCII, Unicode, UTF-8, JSON, XML, JPEG, PNG, MPEG, gzip |
| **5** | **Session** | Establishes, manages, synchronizes, and terminates communication sessions | Data | Session identifier | Session gateway, application gateway, Session Border Controller | NetBIOS, RPC, SMB session services, SIP, PPTP |
| **4** | **Transport** | Provides end-to-end delivery, segmentation, reliability, flow control, and error recovery | Segment for TCP; Datagram for UDP | Port number | Stateful firewall, load balancer, NAT device, transport proxy | TCP, UDP, SCTP, QUIC |
| **3** | **Network** | Provides logical addressing, routing, packet forwarding, and path selection between networks | Packet | IP address | Router, Layer 3 switch, multilayer switch, Layer 3 firewall | IPv4, IPv6, ICMP, IPsec, OSPF, BGP, RIP, EIGRP, GRE |
| **2** | **Data Link** | Provides framing, MAC addressing, local network delivery, error detection, VLANs, and switching | Frame | MAC address | Switch, bridge, network interface card, wireless access point, Layer 2 firewall | Ethernet/IEEE 802.3, Wi-Fi/IEEE 802.11, PPP, HDLC, VLAN/802.1Q, STP, LACP |
| **1** | **Physical** | Transmits raw bits as electrical, optical, or radio signals over a physical medium | Bits | None | Hub, repeater, cables, antenna, connector, signal amplifier, media converter | Ethernet physical standards, fiber optics, DSL, Bluetooth radio, Wi-Fi radio, RS-232 |

---

# OSI Layers and Their Responsibilities

| Layer | Responsibility Details |
|---|---|
| **Application** | Provides services such as web browsing, email, file transfer, remote login, DNS, DHCP, and network management |
| **Presentation** | Converts data formats, encrypts/decrypts data, compresses/decompresses data, and handles character encoding |
| **Session** | Creates, manages, synchronizes, and terminates communication sessions between applications |
| **Transport** | Provides reliable or fast delivery using TCP or UDP, divides data into smaller pieces, uses port numbers, and controls data flow |
| **Network** | Uses IP addresses to identify devices and routers to deliver packets between different networks |
| **Data Link** | Uses MAC addresses to deliver frames within the same local network, detects errors, and manages switching and VLANs |
| **Physical** | Sends binary data through cables, fiber, radio waves, connectors, and other physical media |

---

# Device-to-OSI-Layer Table

| Network Device | OSI Layer | Function |
|---|---:|---|
| Cable | Layer 1 — Physical | Carries signals between devices |
| Connector | Layer 1 — Physical | Connects physical network media |
| Antenna | Layer 1 — Physical | Sends and receives radio signals |
| Repeater | Layer 1 — Physical | Regenerates and retransmits signals |
| Hub | Layer 1 — Physical | Sends incoming signals to all ports |
| Network Interface Card, or NIC | Layers 1–2 | Sends physical signals and handles MAC addresses and frames |
| Bridge | Layer 2 — Data Link | Connects network segments using MAC addresses |
| Ethernet Switch | Layer 2 — Data Link | Forwards frames based on MAC addresses |
| Wireless Access Point | Layers 1–2 | Connects wireless devices to a wired or wireless LAN |
| VLAN Switch | Layer 2 — Data Link | Separates a network into logical VLANs |
| Router | Layer 3 — Network | Routes packets between different networks using IP addresses |
| Layer 3 Switch | Layers 2–3 | Performs switching and routing |
| Layer 3 Firewall | Layers 3–4 | Filters traffic using IP addresses, protocols, and ports |
| NAT Router | Layers 3–4 | Translates private IP addresses to public IP addresses |
| Stateful Firewall | Layers 3–4 | Filters traffic and tracks active connections |
| Load Balancer | Layers 4–7 | Distributes client traffic among multiple servers |
| Proxy Server | Layer 7 — Application | Acts as an intermediary between clients and servers |
| Web Application Firewall, or WAF | Layer 7 — Application | Protects web applications from attacks |
| DNS Server | Layer 7 — Application | Converts domain names into IP addresses |
| DHCP Server | Layer 7 — Application | Automatically assigns IP addresses and network settings |
| Mail Server | Layer 7 — Application | Sends, receives, and stores email |
| Application Gateway | Layers 5–7 | Controls and manages application-level communication |

> **Note:** Modern devices often work at more than one layer. For example, a router may also perform switching, firewall filtering, NAT, and application services.

---

# Protocols by OSI Layer

| OSI Layer | Layer Name | Protocols and Standards |
|---:|---|---|
| **7** | Application | HTTP, HTTPS, FTP, SFTP, SMTP, POP3, IMAP, DNS, DHCP, SSH, Telnet, SNMP, NTP, LDAP, SMB, MQTT, SIP |
| **6** | Presentation | TLS/SSL, ASCII, Unicode, UTF-8, JSON, XML, JPEG, PNG, MPEG, gzip |
| **5** | Session | NetBIOS, RPC, SMB sessions, SIP session management, PPTP |
| **4** | Transport | TCP, UDP, SCTP, QUIC |
| **3** | Network | IPv4, IPv6, ICMP, IPsec, OSPF, BGP, RIP, EIGRP, IS-IS, GRE |
| **2** | Data Link | Ethernet, Wi-Fi MAC, PPP, HDLC, Frame Relay, VLAN, STP, LACP |
| **1** | Physical | Ethernet physical standards, fiber optics, DSL, Bluetooth radio, Wi-Fi radio, RS-232 |

---

# PDU and Addressing Table

| OSI Layer | PDU/Data Unit | Example Address or Identifier |
|---:|---|---|
| Layer 7 — Application | Data | URL, email address, domain name |
| Layer 6 — Presentation | Data | Encryption or data-format information |
| Layer 5 — Session | Data | Session ID |
| Layer 4 — Transport | Segment or Datagram | Port number, such as TCP 443 |
| Layer 3 — Network | Packet | IP address, such as `192.168.1.10` |
| Layer 2 — Data Link | Frame | MAC address, such as `00:1A:2B:3C:4D:5E` |
| Layer 1 — Physical | Bits | Electrical, optical, or radio signals |

---

# Example: Opening a Website

| OSI Layer | What Happens When Opening `https://example.com` |
|---:|---|
| **7 — Application** | The browser creates an HTTPS request |
| **6 — Presentation** | TLS encrypts the request |
| **5 — Session** | The communication session is established and maintained |
| **4 — Transport** | TCP or QUIC uses port `443` and manages delivery |
| **3 — Network** | IP adds source and destination IP addresses |
| **2 — Data Link** | Ethernet or Wi-Fi adds source and destination MAC addresses |
| **1 — Physical** | The frame is converted into electrical, optical, or radio signals |

## Memory Tip

From Layer 7 to Layer 1:

> **A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing

| Letter | Layer |
|---|---|
| A | Application |
| P | Presentation |
| S | Session |
| T | Transport |
| N | Network |
| D | Data Link |
| P | Physical |