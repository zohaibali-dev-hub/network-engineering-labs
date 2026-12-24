# Enterprise Multi-Area Routing Infrastructure

An EVE-NG networking lab exploring multi-area OSPF, RIPv2 and controlled route redistribution using Cisco IOS routers and Layer 2 switches.

![Network topology](topology.png)

## Topology

Six OSPF routers, one RIP router, six switches and twelve Windows endpoints. The diagram shows backbone area 0, area 1, NSSA area 2 and area 3. The design includes redundant routed paths.

## Technical work

- IPv4 subnetting and /32 loopback addressing.
- OSPF multi-area routing, NSSA and virtual-link study.
- RIPv2 and selective bidirectional redistribution on R1 using ACLs and route maps.
- OSPF external type 1 metrics, passive interfaces, IP SLA and tracked static routing.
- Layer 2 access ports, 802.1Q trunks and Rapid PVST.

## Repository contents and evidence

- `configs/routers/`: original exported snapshots; R1–R6 are older interface-only configurations, not the final running state. RIP includes its routing configuration.
- `configs/switches/`: S2/S3 exported snapshots; S1/S4/S5/S6 manually captured running configurations.
- `reconstruction/`: selected observed R1 commands and proposed R2–R6 additions based on the diagram, addressing pattern and earlier lab work. Proposed router IDs, LAN area assignments and virtual-link endpoints are assumptions, not verified settings. These snippets are not tested or complete deployment configurations.
- [Endpoint addressing](addressing.md): observed and inferred addresses, including the observed duplicate on Win31/Win32.

## Verification and limitations

The supplied switch outputs show VLAN 1 access ports and active trunks on S1/S4/S5/S6. R1's supplied running configuration shows redistribution and tracking configuration, but not proof of current end-to-end connectivity. VLANs 10 and 20 were present without assigned access ports on those switches. No changes were made to the live lab. No claim of full connectivity or successful failover is made.

For future verification use `show ip ospf neighbor`, `show ip route`, `show ip ospf virtual-links`, `show ip sla statistics`, `show track`, and endpoint pings. The R1 MD5 key is redacted. Device images are not included.
