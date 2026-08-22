# What Is QUIC?

**QUIC** stands for **Quick UDP Internet Connections**. It is a modern transport protocol designed to provide the reliability and features of TCP while reducing connection setup time and improving performance.

QUIC is the main transport protocol used by **HTTP/3**.

Although QUIC uses **UDP**, it does not provide unreliable communication like a simple UDP application. QUIC implements reliability, ordering, congestion control, encryption, and connection management itself.

> QUIC is built on UDP, while TCP is a traditional transport-layer protocol in the TCP/IP networking suite.

---

# How QUIC Works

## 1. QUIC Uses UDP as Its Base

UDP provides only basic datagram delivery. It does not provide:

- Reliable delivery
- Packet ordering
- Retransmission
- Congestion control
- Encryption

QUIC adds these features above UDP.

```text
Application
    ↓
HTTP/3
    ↓
QUIC
    ↓
UDP
    ↓
IP
    ↓
Network
```

For comparison:

```text
Application
    ↓
HTTP/1.1 or HTTP/2
    ↓
TCP + TLS
    ↓
IP
    ↓
Network
```

---

## 2. QUIC Uses Built-In TLS 1.3 Encryption

QUIC includes **TLS 1.3** as an essential part of the protocol.

This means QUIC provides:

- Encryption
- Server authentication
- Data integrity
- Protection against tampering
- Faster secure connection establishment

In traditional HTTPS over TCP, the connection usually requires:

1. TCP handshake
2. TLS handshake
3. Application request

With QUIC, transport and TLS handshakes are combined, reducing connection setup time.

---

## 3. Connection Establishment

### TCP + TLS Connection

A traditional secure connection may involve:

```text
TCP handshake → TLS handshake → HTTP request
```

The TCP handshake uses:

```text
Client → Server: SYN
Client ← Server: SYN-ACK
Client → Server: ACK
```

Then the TLS handshake takes place.

### QUIC Connection

QUIC combines connection establishment and TLS negotiation:

```text
QUIC/TLS handshake → HTTP/3 request
```

For a new connection, QUIC can often send application data after approximately **one round trip**.

For a resumed connection, QUIC can support **0-RTT** data, allowing the client to send some data immediately.

> 0-RTT improves speed but requires care because early data can be replayed in some situations.

---

## 4. QUIC Uses Streams

A QUIC connection can contain multiple independent streams.

For example:

```text
One QUIC connection
 ├── Stream 1: HTML
 ├── Stream 2: CSS
 ├── Stream 3: JavaScript
 └── Stream 4: Image
```

Each stream can carry separate data.

If one stream loses a packet, the other streams can continue. This avoids the severe **head-of-line blocking** problem found in HTTP/2 over TCP.

---

## 5. QUIC Provides Reliable Delivery

QUIC reliably delivers data by using:

- Packet numbers
- Acknowledgements
- Retransmissions
- Loss detection
- Flow control
- Congestion control

However, QUIC does not retransmit the same lost packet exactly as TCP does. Instead, it retransmits the lost data in a new packet.

---

## 6. QUIC Supports Connection Migration

TCP connections are strongly associated with the client’s IP address and port.

If a mobile device changes from Wi-Fi to a cellular network, the IP address may change and the TCP connection may be lost.

QUIC uses a **Connection ID**, so a connection can continue even when the client’s network changes.

Example:

```text
Wi-Fi network → Mobile network
IP address changes
QUIC connection continues
```

This is useful for:

- Smartphones
- Laptops
- Roaming users
- Changing networks
- Unstable wireless connections

---

# What Is TCP/IP?

**TCP/IP** is a collection, or suite, of networking protocols used for communication across networks such as the Internet.

TCP/IP includes multiple protocols, including:

- IP — Internet Protocol
- TCP — Transmission Control Protocol
- UDP — User Datagram Protocol
- ICMP
- DNS
- HTTP
- TLS
- DHCP
- BGP
- OSPF

TCP is one protocol within the TCP/IP suite. Therefore, comparing **QUIC with TCP/IP** is not exactly a direct comparison.

A more accurate comparison is:

> **QUIC compared with TCP**, while both operate over IP.

---

# QUIC vs TCP Comparison

| Feature | TCP | QUIC |
|---|---|---|
| Protocol type | Transport-layer protocol | Modern transport protocol implemented over UDP |
| Uses | IP directly | UDP over IP |
| Reliability | Built in | Built in |
| Packet ordering | Ordered byte stream | Reliable streams with independent stream handling |
| Encryption | Not built into TCP; usually provided by TLS separately | TLS 1.3 is integrated into QUIC |
| Typical secure setup | TCP handshake followed by TLS handshake | QUIC and TLS handshake are combined |
| Connection setup | Usually requires multiple round trips for secure communication | Usually 1-RTT; supports 0-RTT for resumed connections |
| Multiplexing | TCP provides one ordered byte stream per connection | Multiple independent streams per connection |
| Head-of-line blocking | A lost packet can block the entire TCP stream | Packet loss on one stream does not necessarily block other streams |
| Connection identification | Based mainly on IP address and port | Uses Connection IDs |
| Network changes | IP or port changes can break the connection | Supports connection migration |
| Encryption availability | Optional at the TCP layer; HTTPS adds TLS | Encryption is mandatory as part of QUIC |
| Deployment | Widely supported by operating systems and network devices | Implemented mainly in applications or libraries |
| Firewall compatibility | Very widely accepted | UDP-based QUIC may be blocked or restricted by some networks |
| Main web protocol | HTTP/1.1 and HTTP/2 | HTTP/3 |
| Processing location | Often implemented in the operating system kernel | Commonly implemented in user space |
| Protocol updates | TCP changes can require OS/kernel updates | QUIC features can be updated through applications |
| Examples | HTTPS with HTTP/2, SSH, FTP, SMTP | HTTP/3, modern web browsing, some video and gaming services |

---

# TCP Head-of-Line Blocking

TCP provides one ordered byte stream.

Suppose TCP sends four segments:

```text
Segment 1   Segment 2   Segment 3   Segment 4
```

If Segment 2 is lost:

```text
Segment 1   Segment 2 lost   Segment 3   Segment 4
```

TCP may wait for Segment 2 before delivering Segments 3 and 4 to the application. As a result, all data behind the missing segment can be delayed.

With QUIC:

```text
Stream 1: packet lost
Stream 2: continues
Stream 3: continues
```

Only the affected stream generally waits for the missing data.

---

# TCP/IP Stack vs QUIC Stack

## Traditional HTTPS Using TCP

```text
HTTP/1.1 or HTTP/2
        ↓
       TLS
        ↓
       TCP
        ↓
        IP
```

## HTTP/3 Using QUIC

```text
       HTTP/3
        ↓
       QUIC
        ↓
       TLS 1.3
        ↓
       UDP
        ↓
        IP
```

TLS is shown inside QUIC because QUIC tightly integrates TLS 1.3 into its connection establishment and packet protection.

---

# QUIC vs TCP Handshake

| Stage | TCP + TLS | QUIC |
|---|---|---|
| Step 1 | TCP SYN | QUIC Initial packet |
| Step 2 | TCP SYN-ACK | Server response with QUIC and TLS information |
| Step 3 | TCP ACK | TLS and QUIC handshake continues |
| Step 4 | TLS negotiation | Application data can be sent after the handshake |
| Result | More setup overhead | Faster secure connection setup |

---

# Advantages of QUIC

- Faster connection establishment
- Built-in encryption
- Better performance on high-latency networks
- Reduced head-of-line blocking
- Supports multiple streams
- Supports connection migration
- Useful for mobile and wireless networks
- Can evolve without requiring operating-system TCP changes
- Forms the basis of HTTP/3

---

# Disadvantages of QUIC

- Uses UDP, which may be blocked by some firewalls
- Can require more CPU because encryption is always used
- Network monitoring tools may have more difficulty inspecting traffic
- Troubleshooting can be less familiar than TCP troubleshooting
- Some older network devices handle TCP better than UDP
- 0-RTT data may be vulnerable to replay if not used carefully

---

# QUIC and HTTP/3

QUIC and HTTP/3 are related but different:

| Technology | Role |
|---|---|
| HTTP/3 | Application-layer web protocol |
| QUIC | Transport protocol used by HTTP/3 |
| UDP | Datagram protocol used underneath QUIC |
| IP | Network-layer protocol used to deliver packets |

The relationship is:

```text
HTTP/3 → QUIC → UDP → IP
```

HTTP/3 uses QUIC streams to load web resources efficiently over one encrypted connection.

---

# Simple Example

When you visit a website using HTTP/3:

1. Your browser sends a QUIC connection request over UDP.
2. QUIC performs a TLS 1.3 handshake.
3. The secure connection is established quickly.
4. HTTP/3 sends web requests over multiple QUIC streams.
5. QUIC acknowledges received packets and retransmits lost data.
6. If your device switches from Wi-Fi to mobile data, the QUIC Connection ID can allow the session to continue.

---

# Summary

| Question | Answer |
|---|---|
| What is QUIC? | A modern, secure, reliable transport protocol built over UDP |
| Is QUIC reliable? | Yes; it provides acknowledgements, retransmissions, and congestion control |
| Is QUIC encrypted? | Yes; TLS 1.3 is built into QUIC |
| What does QUIC replace? | In many modern applications, QUIC replaces TCP as the transport protocol |
| What protocol uses QUIC? | HTTP/3 |
| Is QUIC the same as TCP/IP? | No. TCP is a transport protocol; TCP/IP is an entire networking protocol suite |
| Main advantage over TCP? | Faster setup, independent streams, built-in encryption, and connection migration |
| Main disadvantage? | UDP traffic may be blocked or treated differently by some networks |