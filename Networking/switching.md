## switching: 
A network switch processes an incoming Ethernet frame by moving it through distinct ingress (incoming) and egress (outgoing) pipeline stages. The switch inspects layer-2 addresses, consults the MAC address table, buffers or validates the data, and queues it across the internal switching fabric for final delivery.  
Ingress Processing (Frame Arrival) 

- `Reception`: The physical interface receives the raw electrical or optical bits and reconstructs the complete Ethernet frame. 
- `Buffering & Error Checking`: The frame enters the ingress buffer. Using the store-and-forward method, the switch calculates the Cyclic Redundancy Check (CRC) against the Frame Check Sequence (FCS) to drop corrupted data. 
- `Source MAC Learning`: The switch reads the source MAC address and binds it to the receiving port inside its dynamic MAC/CAM table. 
- `Classification & Lookup`: The switch reads the destination MAC address and queries the MAC table to identify the correct outgoing port. It also checks VLAN configurations and Quality of Service (QoS) priorities. 

## Switching Fabric Transfer 

- `Internal Routing`: The internal data path/fabric moves the frame from the ingress interface module to the correct egress interface module. 
- `Forwarding Decision`: If the destination is known, it routes to a single port (unicast); if unknown, broadcast, or multicast, it copies the frame to all other active ports (flooding).

## Egress Processing (Frame Departure) 

- `Queuing & Scheduling`: The frame enters the egress port's output queue, where it undergoes scheduling and traffic shaping based on priority levels. 
- `VLAN Modificatio`n: The switch strips or modifies 802.1Q VLAN tags depending on whether the egress interface is an access or trunk port. 
- `Transmission`: The physical layer transmitter converts the frame back into signals and sends it out onto the connected network cable.



