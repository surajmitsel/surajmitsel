## What is the difference between a DHCP server and a DHCP relay
- **DHCP server:** Assigns IP addresses and provides network settings such as subnet mask, gateway, and DNS.

- **DHCP relay:** Forwards DHCP requests between clients and a DHCP server located on a different subnet or VLAN.

```text
Client VLAN → DHCP Relay/Router → DHCP Server
```

A relay is required because DHCP client broadcasts normally do not cross routers.

## Which information does a DHCP relay add to a request
A DHCP relay typically adds:

- **GIADDR (Gateway IP Address):** Identifies the client’s subnet/VLAN so the DHCP server selects the correct address pool.
- **Option 82:** Provides additional information such as the switch or relay interface where the client is connected.

```text
DHCP request + GIADDR + Option 82 → DHCP server
```

## What is DHCP Option 82
**DHCP Option 82** is added by a DHCP relay or switch to identify where a DHCP request came from.

It can include:

- **Circuit ID:** Port, VLAN, or interface information
- **Remote ID:** Switch or relay device identity

### Purpose

- Assign IP addresses based on the client’s port or VLAN
- Improve DHCP security
- Trace the client’s network location
- Prevent unauthorized DHCP clients or relays

```text
Client → Switch/Relay adds Option 82 → DHCP Server
```

## How would you troubleshoot a client that is not receiving an IP address

1. **Check the client**
   - Verify the cable or Wi-Fi connection.
   - Confirm the network adapter is enabled.
   - Renew the address:

   ```text
   ipconfig /release
   ipconfig /renew
   ```

2. **Check the switch port**
   - Confirm the port is up.
   - Verify the correct VLAN assignment.
   - Check for port-security or authentication issues.

3. **Check DHCP relay**
   - Verify the relay is configured on the VLAN interface.
   - Confirm the relay can reach the DHCP server.
   - Check `GIADDR` and Option 82 if used.

4. **Check the DHCP server**
   - Confirm the DHCP scope exists and has free addresses.
   - Verify the scope matches the client subnet.
   - Check exclusions, reservations, and lease status.

5. **Check network connectivity**
   - Ping the default gateway and DHCP server from the relay.
   - Check routing and firewall rules.
   - Confirm UDP ports **67 and 68** are permitted.

6. **Capture traffic if needed**
   - Confirm the DHCP process:

   ```text
   Discover → Offer → Request → Acknowledge
   ```

   Identify where the exchange stops.

## What happens when a DHCP lease expires
When a DHCP lease expires:

1. The client tries to renew the lease with the DHCP server.
2. If renewal fails, the client may try other DHCP servers.
3. If no server responds, the client stops using the IP address.
4. The client starts the DHCP discovery process again.

As a result, network connectivity may be lost until the client receives a new lease.

## Explain DHCP snooping
**DHCP snooping** is a switch security feature that blocks unauthorized DHCP servers.

### How it works

- **Trusted ports:** Connected to the real DHCP server or relay.
- **Untrusted ports:** Connected to client devices.
- DHCP responses from untrusted ports are blocked.
- The switch builds a **DHCP binding table** containing IP address, MAC address, VLAN, and port.

```text
DHCP server/relay → Trusted port
Client devices    → Untrusted ports
```

It helps prevent rogue DHCP servers and supports features such as Dynamic ARP Inspection.

## How would you troubleshoot DHCP failures in a campus network
### DHCP troubleshooting steps

1. **Check the client**
   - Verify the link/Wi-Fi connection.
   - Confirm the adapter is set to obtain an IP automatically.
   - Try renewing the lease:

   ```text
   ipconfig /release
   ipconfig /renew
   ```

2. **Check the switch port**
   - Confirm the port is up.
   - Verify the correct access VLAN.
   - Check port security, 802.1X, and DHCP snooping violations.

3. **Check the VLAN and gateway**
   - Confirm the VLAN exists and is active.
   - Verify the SVI/default gateway is up.
   - Check whether the client is receiving DHCP broadcasts.

4. **Check the DHCP relay**

   ```text
   show running-config interface vlan <VLAN-ID>
   ```

   Verify the correct `ip helper-address` is configured.

5. **Check routing and firewall rules**
   - Confirm the relay can reach the DHCP server.
   - Ensure UDP ports **67 and 68** are allowed.
   - Check return routing from the DHCP server.

6. **Check the DHCP server**
   - Confirm the correct scope exists.
   - Check available addresses.
   - Verify subnet mask, gateway, exclusions, and reservations.

7. **Check DHCP snooping**
   - Ensure the uplink toward the DHCP server or relay is trusted.
   - Check the DHCP binding table and logs.

8. **Capture DHCP packets**

   Verify the sequence:

   ```text
   Discover → Offer → Request → Acknowledge
   ```

   The point where the sequence stops identifies the likely problem.