# Multi-Area OSPF Enterprise Hospital Network

**Release: v1.0.0**

## Overview

This project designs and simulates a scalable enterprise network architecture for a hospital headquarters and its branch facilities.

The network integrates Multi-Area Open Shortest Path First (OSPF), Virtual LANs (VLANs), Dynamic Host Configuration Protocol (DHCP), Access Control Lists (ACLs), and IPsec VPN tunnels.

The architecture uses OSPF Area 0 as the backbone, connecting multiple branch areas through Area Border Routers (ABRs).

Departmental network segmentation is implemented using IEEE 802.1Q VLANs, while IPsec VPN tunnels provide encrypted communication between different hospital sites.

The complete network topology is implemented and verified using Cisco Packet Tracer.

## Key Techniques

- **Multi-Area OSPF:** Hierarchical routing architecture using Area 0 as the backbone and separate areas for branch networks.
- **VLAN Segmentation:** Departmental separation using IEEE 802.1Q VLANs.
- **Inter-VLAN Routing:** Router subinterfaces and trunk links enable communication between VLANs.
- **DHCP Configuration:** Automatic IP address assignment for connected devices.
- **Access Control Lists:** Traffic filtering and access restrictions between network segments.
- **IPsec VPN:** Encrypted communication between headquarters and branch networks.
- **Three-Tier Network Architecture:** Core, distribution, and access layers organize the enterprise infrastructure.
- **Network Verification:** Connectivity, routing tables, OSPF neighbor states, DHCP assignments, and ICMP communication are tested.

## Technologies Used

| Technology | Purpose |
|---|---|
| Cisco Packet Tracer | Network simulation |
| OSPF | Dynamic routing |
| IEEE 802.1Q | VLAN tagging and trunking |
| DHCP | Automatic IP allocation |
| ACLs | Network traffic filtering |
| IPsec VPN | Secure inter-site communication |
| ICMP | Connectivity testing |

### References

- [Cisco Packet Tracer](https://www.netacad.com/cisco-packet-tracer)
- [OSPF RFC 2328](https://www.rfc-editor.org/rfc/rfc2328)
- [IEEE 802.1Q](https://standards.ieee.org/standard/802_1Q-2022.html)
- [DHCP RFC 2131](https://www.rfc-editor.org/rfc/rfc2131)
- [IPsec RFC 4301](https://www.rfc-editor.org/rfc/rfc4301)
- [ICMP RFC 792](https://www.rfc-editor.org/rfc/rfc792)
- [Cisco ACL Documentation](https://www.cisco.com/c/en/us/support/docs/security/ios-firewall/23602-confaccesslists.html)

## Network Architecture

The proposed network includes:

- Central hospital headquarters.
- Multiple branch hospital networks.
- OSPF Area 0 backbone.
- Separate OSPF areas for branch facilities.
- Area Border Routers connecting different areas.
- Department-specific VLANs.
- Layer-2 switches with trunk configurations.
- Router subinterfaces for inter-VLAN communication.
- DHCP pools for connected subnets.
- ACL policies for controlled network access.
- IPsec VPN tunnels for inter-site communication.
- Serial WAN connections between routers.

## Implementation Methodology

1. Design the hospital network topology.
2. Plan IP addressing, subnet masks, and default gateways.
3. Configure router interfaces.
4. Implement Multi-Area OSPF.
5. Create VLANs for different hospital departments.
6. Configure switch access ports and IEEE 802.1Q trunk links.
7. Implement inter-VLAN routing using router subinterfaces.
8. Configure DHCP pools for automatic IP assignment.
9. Implement ACLs to restrict unauthorized traffic.
10. Configure IPsec VPN tunnels between sites.
11. Verify routing, connectivity, and security configurations.

## Verification and Results

The network is tested using Cisco Packet Tracer.

The report documents the following successful communication scenarios:

- PC-to-PC communication.
- Laptop-to-printer communication.
- Smartphone-to-PC communication.
- Laptop-to-smartphone communication.
- Inter-VLAN communication.
- Inter-area OSPF routing.
- DHCP address allocation.
- ICMP-based end-to-end connectivity.
- IPsec-protected inter-site communication.

The simulation demonstrates successful subnet reachability and stable network operation under normal simulated conditions.
## Limitations and Future Scope

- The implementation is verified in Cisco Packet Tracer rather than a physical hospital network.
- Production-level security and performance testing have not been performed.
- Future improvements may include:
  - BGP integration.
  - Dynamic ACLs.
  - Intrusion detection systems.
  - Firewall integration.
  - Redundant network links.
  - Load balancing.
  - Automated network monitoring.
  - Cloud and IoT healthcare integrations.

## Fonts

No custom fonts or font dependencies are specified.

## Release Notes

### v1.0.0
- Initial documentation release.
- Documented network architecture, routing, VLANs, security mechanisms, and Packet Tracer verification.
