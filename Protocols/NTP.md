# NTP Communication — Interview Notes

## 1. NTP Client–Server Exchange

NTP uses **UDP port 123**.

```text
NTP Client                                      NTP Server
    |                                                |
    |------ NTP Request: T1 ------------------------>|
    |                                                | Records T2
    |                                                | Records T3
    |<----- NTP Response: T1, T2, T3 ---------------|
    | Records T4                                    |
    |                                                |
    | Calculates delay and clock offset              |
```

### Timestamp Meaning

| Timestamp | Description |
|---|---|
| **T1** | Client sends the request |
| **T2** | Server receives the request |
| **T3** | Server sends the response |
| **T4** | Client receives the response |

### Calculations

**Round-trip delay:**

```text
Delay = (T4 - T1) - (T3 - T2)
```

**Estimated clock offset:**

```text
Offset = [(T2 - T1) + (T3 - T4)] / 2
```

The client uses the offset to adjust its local clock.

---

# 2. NTP Message Format

The basic NTP message is normally **48 bytes**.

| Field | Size | Description |
|---|---:|---|
| **LI — Leap Indicator** | 2 bits | Indicates an upcoming leap second |
| **VN — Version Number** | 3 bits | NTP version, commonly version 4 |
| **Mode** | 3 bits | Defines client, server, broadcast, etc. |
| **Stratum** | 8 bits | Clock hierarchy level |
| **Poll** | 8 bits | Maximum polling interval |
| **Precision** | 8 bits | Clock precision |
| **Root Delay** | 32 bits | Total delay to the reference clock |
| **Root Dispersion** | 32 bits | Estimated maximum error |
| **Reference Identifier** | 32 bits | Identifies the reference clock or server |
| **Reference Timestamp** | 64 bits | Last time the server clock was updated |
| **Origin Timestamp** | 64 bits | Client request send time, T1 |
| **Receive Timestamp** | 64 bits | Server request receive time, T2 |
| **Transmit Timestamp** | 64 bits | Server response send time, T3 |

## Basic Packet Layout

```text
0                   1                   2                   3
0 1 2 3 4 5 6 7 8 9 ...
+-----+-----+-------+-------------------+
| LI  | VN  | Mode  | Stratum          |
+-----+-----+-------+-------------------+
| Poll                 | Precision       |
+----------------------+----------------+
| Root Delay                            |
+---------------------------------------+
| Root Dispersion                       |
+---------------------------------------+
| Reference Identifier                  |
+---------------------------------------+
| Reference Timestamp                   |
+---------------------------------------+
| Origin Timestamp                     |  ← T1
+---------------------------------------+
| Receive Timestamp                    |  ← T2
+---------------------------------------+
| Transmit Timestamp                   |  ← T3
+---------------------------------------+
```

> NTP extensions and authentication fields may be added, so the actual packet can be larger than 48 bytes.

---

# 3. Request and Response Fields

## Client Request

| Field | Client Behavior |
|---|---|
| Mode | Set to client mode |
| Transmit Timestamp | Set to T1 |
| Origin Timestamp | Usually zero in the initial request |
| Receive Timestamp | Usually zero |
| Server address | Configured NTP server address |

## Server Response

| Field | Server Value |
|---|---|
| Mode | Set to server mode |
| Origin Timestamp | Copies the client’s T1 |
| Receive Timestamp | Sets T2 |
| Transmit Timestamp | Sets T3 |
| Stratum | Reports the server’s stratum |
| Reference Timestamp | Time the server last synchronized |

The client receives the response at T4.

---

# 4. Example Exchange

Assume the client sends a request:

```text
Client sends request at: 10:00:00.000  → T1
```

The server receives it:

```text
Server receives request at: 10:00:00.020 → T2
```

The server sends the response:

```text
Server sends response at: 10:00:00.021 → T3
```

The client receives it:

```text
Client receives response at: 10:00:00.041 → T4
```

### Delay

```text
Delay = (T4 - T1) - (T3 - T2)
      = 41 ms - 1 ms
      = 40 ms
```

### Clock Offset

```text
Offset = [(T2 - T1) + (T3 - T4)] / 2
       = [20 ms + (-20 ms)] / 2
       = 0 ms
```

In this simplified example, the clocks are already synchronized.

---

# 5. NTP Modes

| Mode | Meaning |
|---:|---|
| 1 | Symmetric active |
| 2 | Symmetric passive |
| 3 | Client |
| 4 | Server |
| 5 | Broadcast |
| 6 | NTP control message |
| 7 | Private/ reserved |

The most common exchange is:

```text
Client mode 3 → Server mode 4
```

---

# 6. NTP in Microservices

Microservices generally do not exchange NTP packets directly.

```text
Internal NTP Server
        ↓ UDP 123
Host/Kubernetes Node
        ↓ system clock
Microservice Container
```

Example:

```text
Order Service      → 10:00:00.100Z
Payment Service    → 10:00:00.130Z
Inventory Service  → 10:00:00.160Z
```

The services use the synchronized host clock to generate timestamps.

For exact event ordering, use:

- Kafka partition offsets
- Database sequence numbers
- Event version numbers
- Trace IDs
- Logical clocks

## One-Line Interview Answer

> NTP uses UDP port 123 and exchanges timestamped messages between a client and server. The client records T1 and T4, while the server records T2 and T3. Using these four timestamps, the client calculates network delay and clock offset, then adjusts its clock.