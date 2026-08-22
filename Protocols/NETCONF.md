# What Is NETCONF?

**NETCONF (Network Configuration Protocol)** is a network management protocol used to **install, modify, delete, and retrieve configuration** from network devices.

It is commonly used with **YANG models**, including OpenConfig models.

```text
Automation Tool
       ↓
     NETCONF
       ↓
Router / Switch / Firewall
```

## Key Interview Points

- **Full name:** Network Configuration Protocol
- **Transport:** Usually SSH
- **Port:** TCP **830**
- **Data format:** XML
- **Modeling language:** YANG
- **Purpose:** Configuration management and operational-state retrieval
- **Standard:** RFC 6241
- **Vendor-neutral:** Yes, when used with standard YANG models
- **Secure:** Normally protected by SSH

---

# How NETCONF Works

1. The client connects to the network device using SSH.
2. The client and server exchange capability information.
3. The client retrieves or modifies configuration using XML RPC messages.
4. The device validates the request.
5. The device applies or commits the configuration.
6. The server returns an XML response.

```text
NETCONF Client                         Network Device
      |                                      |
      |--- SSH connection, TCP 830 -------->|
      |<-- Hello capabilities --------------|
      |--- Hello capabilities -------------->|
      |--- XML RPC request ---------------->|
      |<-- XML RPC response ----------------|
```

---

# NETCONF Layers

| Layer | Function |
|---|---|
| Secure Transport | SSH, normally TCP port 830 |
| Messages | XML messages exchanged between client and server |
| Operations | `<get>`, `<get-config>`, `<edit-config>`, `<commit>`, `<lock>` |
| Content | Configuration and state defined by YANG models |

---

# Common NETCONF Operations

| Operation | Purpose |
|---|---|
| `<get>` | Retrieves configuration and operational state |
| `<get-config>` | Retrieves configuration from a datastore |
| `<edit-config>` | Creates, modifies, or deletes configuration |
| `<copy-config>` | Copies configuration between datastores |
| `<delete-config>` | Deletes a configuration datastore |
| `<lock>` | Locks a datastore |
| `<unlock>` | Unlocks a datastore |
| `<commit>` | Applies candidate configuration |
| `<discard-changes>` | Removes uncommitted changes |
| `<validate>` | Validates configuration |
| `<close-session>` | Gracefully closes a session |
| `<kill-session>` | Forcefully terminates a session |

---

# NETCONF Datastores

| Datastore | Description |
|---|---|
| **Running** | Currently active device configuration |
| **Candidate** | Temporary configuration that can be edited before committing |
| **Startup** | Configuration loaded when the device boots |

Typical workflow:

```text
Lock candidate
     ↓
Edit candidate configuration
     ↓
Validate
     ↓
Commit
     ↓
Unlock
```

---

# Example NETCONF XML Request

The following request retrieves the running configuration:

```xml
<rpc message-id="101"
     xmlns="urn:ietf:params:xml:ns:netconf:base:1.0">
  <get-config>
    <source>
      <running/>
    </source>
  </get-config>
</rpc>
```

Example response:

```xml
<rpc-reply message-id="101"
           xmlns="urn:ietf:params:xml:ns:netconf:base:1.0">
  <data>
    <!-- Device configuration is returned here -->
  </data>
</rpc-reply>
```

---

# Example Configuration Change

```xml
<rpc message-id="102"
     xmlns="urn:ietf:params:xml:ns:netconf:base:1.0">
  <edit-config>
    <target>
      <candidate/>
    </target>

    <config>
      <interfaces xmlns="http://openconfig.net/yang/interfaces">
        <interface>
          <name>Ethernet1</name>
          <config>
            <name>Ethernet1</name>
            <description>Uplink-to-Core</description>
            <enabled>true</enabled>
          </config>
        </interface>
      </interfaces>
    </config>
  </edit-config>
</rpc>
```

After editing the candidate datastore:

```xml
<rpc message-id="103"
     xmlns="urn:ietf:params:xml:ns:netconf:base:1.0">
  <commit/>
</rpc>
```

---

# NETCONF and YANG

NETCONF defines **how** configuration is exchanged.

YANG defines **what** the configuration looks like.

```text
YANG       = Data model
NETCONF    = Management protocol
SSH        = Secure transport
XML        = Message format
```

Example:

```text
OpenConfig YANG model
          ↓
NETCONF XML request
          ↓
Network device
```

---

# NETCONF vs CLI

| Feature | CLI | NETCONF |
|---|---|---|
| Interface | Text commands | Structured XML RPC |
| Automation | Requires command scripting | Designed for automation |
| Data format | Unstructured text | Structured XML |
| Validation | Vendor-dependent | Model-based validation |
| Transactions | Usually limited | Candidate, commit, rollback support |
| Configuration lock | Often manual | Built-in lock/unlock |
| Error handling | Text output | Structured XML errors |
| Multi-vendor support | Difficult | Better with standard YANG models |

---

# NETCONF vs RESTCONF vs gNMI

| Feature | NETCONF | RESTCONF | gNMI |
|---|---|---|---|
| Transport | SSH | HTTPS | HTTP/2 with TLS |
| Common port | TCP 830 | TCP 443 | Often TCP 57400 or vendor-specific |
| Format | XML | XML or JSON | Protobuf or JSON |
| Model | YANG | YANG | YANG/OpenConfig |
| Main use | Configuration transactions | REST-style management | Configuration and streaming telemetry |
| Streaming telemetry | Limited; notifications available | Event notifications possible | Strong support through subscriptions |
| Interface style | RPC operations | REST APIs | RPC and subscription APIs |

---

# NETCONF in Network Automation

Example workflow:

```text
1. Automation controller connects to device
2. Controller reads YANG capabilities
3. Controller obtains current configuration
4. Controller edits candidate configuration
5. Device validates the changes
6. Controller commits the configuration
7. Controller verifies operational state
```

Common automation tools that can use NETCONF include:

- Ansible
- Python ncclient
- OpenDaylight
- Cisco NSO
- Network automation controllers

---

# Advantages

- Structured and machine-readable
- Supports transactions
- Supports configuration locking
- Provides validation
- Supports candidate configuration
- Gives structured error messages
- Works well with YANG and OpenConfig
- More reliable than screen-scraping CLI output

# Limitations

- XML can be verbose
- Requires device and model support
- Vendor-specific YANG differences may remain
- NETCONF is mainly designed for configuration, while gNMI is often preferred for high-volume telemetry

## One-Line Interview Answer

> **NETCONF is an XML-based network management protocol that runs commonly over SSH on TCP port 830. It uses YANG models to retrieve and modify network-device configuration and supports capabilities, locking, validation, candidate configuration, commit, and rollback operations.**