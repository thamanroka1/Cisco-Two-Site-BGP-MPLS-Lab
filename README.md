# Cisco Two-Site BGP and OSPF WAN Lab

**BGP routing · OSPF Area 0 · MPLS-enabled core links · 802.1Q VLANs · DHCP**

I built a Cisco IOS lab that connects two customer autonomous systems through a simulated service-provider network. I configured six VLAN gateways, advertised customer LAN prefixes with BGP, and used source-specific tests to troubleshoot internet reachability.

**Verified outcome:** Windows clients on VLAN 10 at both sites reached `8.8.8.8` with **0% packet loss**. A separate router-to-router test verified IP reachability between the customer LAN gateways before the VLAN subinterfaces were deployed.

[Topology](#topology) · [Device inventory](#device-and-software-inventory) · [Routing and packet flow](#routing-and-packet-flow) · [Configurations](#device-configurations) · [Test results](#test-results) · [Troubleshooting](#troubleshooting)

The provider core has MPLS enabled on its transit links. Both customers share the IPv4 routing table. This build has no customer VRFs or VPNv4 MP-BGP. End-to-end label forwarding is pending verification.

## Skills demonstrated

- Designed a two-site IPv4 WAN using eBGP at the customer edges, loopback-based iBGP, and OSPF Area 0.
- Configured 802.1Q trunks, six router-on-a-stick gateways, DHCP pools, and NAT overload at the internet edge.
- Troubleshot return routing with source-specific pings, prefix lists, and IOS route-table output.

## Topology

![Lab topology showing the provider core, both customer sites, and all VLAN endpoints](docs/images/lab-topology.png)

<details>
<summary>View logical routing diagram</summary>

```mermaid
flowchart TD
    CE1["Customer B · R4 + S6 · AS 100"] ---|"eBGP · 10.1.1.0/24"| PE1["R1 · PE1 · Loopback 1.1.1.1"]
    PE1 ---|"11.1.1.0/24"| P["R2 · Provider core"]
    P ---|"12.1.1.0/24"| PE2["R3 · PE2 · Loopback 3.3.3.3"]
    PE1 -. "Loopback iBGP · AS 500" .- PE2
    PE2 ---|"eBGP · 13.1.1.0/24"| CE2["Customer A · R5 + S7 · AS 200"]
    P --- NET["Internet uplink"]
```

| Layer | Devices | Role |
| --- | --- | --- |
| Access | S6 and S7 | Assign Windows clients to VLANs 10, 20, or 30 and carry those VLANs over 802.1Q trunks |
| Customer edge | R4 and R5 | Route between local VLANs, serve DHCP, and originate the site prefixes into eBGP |
| Provider edge | R1 and R3 | Learn customer routes over eBGP and exchange them through loopback-based iBGP in AS 500 |
| Provider core | R2 | Transit router with the internet uplink shown in the topology. R1 observed an OSPF external default via R2 |

</details>

## Device and software inventory

**Lab footprint:** 5 virtual routers, 2 Layer 2 switches, 8 Windows VMs, and 1 internet uplink.

| Device | Platform | Role and connections |
| --- | --- | --- |
| R1 (PE1) | Cisco IOSv 15.9 | AS 500 provider edge. Gi0/0 to R2, Gi0/1 to R4, Loopback1 `1.1.1.1` for iBGP |
| R2 (P) | Virtual router, Cisco IOSv 15.9 | Provider transit and internet edge. Gi0/0 to R1, Gi0/1 to R3, Gi0/2 to the Net cloud |
| R3 (PE2) | Cisco IOSv 15.9 | AS 500 provider edge. Gi0/0 to R2, Gi0/1 to R5, Loopback1 `3.3.3.3` for iBGP |
| R4 (CE1) | Cisco IOSv 15.9 | Customer B, AS 100. Gi0/0 to R1, Gi0/1 trunk to S6. Gateway and DHCP for VLANs 10, 20, and 30 |
| R5 (CE2) | Cisco IOSv 15.9 | Customer A, AS 200. Gi0/0 to R3, Gi0/1 trunk to S7. Gateway and DHCP for VLANs 10, 20, and 30 |
| S6 (Switch6) | Cisco IOSv Layer 2, IOS 15.2 | Customer B access switch. Gi0/0 trunk to R4 |
| S7 (Switch7) | Cisco IOSv Layer 2, IOS 15.2 | Customer A access switch. Gi0/0 trunk to R5 |
| Net cloud | Virtual network uplink | Internet-facing connection from R2 Gi0/2 |

### Windows endpoints

| Site | VM label | VLAN | Switch port |
| --- | --- | --- | --- |
| Customer B | Win8 | 10 | S6 Gi0/1 |
| Customer B | Win9 | 20 | S6 Gi0/2 |
| Customer B | Win10 | 20 | S6 Gi0/3 |
| Customer B | Win14 | 30 | S6 Gi1/0 |
| Customer A | Win15 | 10 | S7 Gi1/0 |
| Customer A | Win12 | 20 | S7 Gi0/2 |
| Customer A | Win13 | 20 | S7 Gi0/3 |
| Customer A | Win11 | 30 | S7 Gi0/1 |

The client names are topology labels. The evidence shows QEMU consoles and MobaXterm terminals running Windows `ping` and `ipconfig` for Win8 and Win15.

## VLAN addressing

| VLAN | Customer B subnet | R4 gateway | Customer A subnet | R5 gateway |
| --- | --- | --- | --- | --- |
| 10 | `192.168.101.0/24` | `192.168.101.1` | `192.168.2.0/24` | `192.168.2.1` |
| 20 | `192.168.10.0/24` | `192.168.10.1` | `192.168.20.0/24` | `192.168.20.1` |
| 30 | `192.168.30.0/24` | `192.168.30.1` | `192.168.40.0/24` | `192.168.40.1` |

R4 and R5 reserve `.1` through `.20` in each pool and distribute `8.8.8.8` and `8.8.4.4` as DNS resolvers.

## Routing and packet flow

1. **Address assignment.** A Windows client sends a DHCP Discover on its access port. The switch carries it over the VLAN trunk. The local router selects the pool using the receiving subinterface and completes the Discover, Offer, Request, and ACK exchange.
2. **Site-to-site forwarding.** A client sends traffic for a remote site to its local gateway. The customer edge learns remote prefixes from its provider edge. R1 and R3 use OSPF Area 0 for loopback reachability and `next-hop-self` on their iBGP sessions so the receiving provider edge can resolve the BGP next hop through the core.
3. **Internet egress and return.** R1 learned `0.0.0.0/0` via OSPF as an external type 2 route with next hop `11.1.1.2`. The provider edges configure `network 0.0.0.0` under BGP to originate a default when a matching route is present. The `INTERNET-RETURN` route map selects which customer prefixes are redistributed from BGP into OSPF for the return direction. R2 uses NAT overload on its DHCP-addressed Gi0/2 uplink. The NAT ACL includes all six customer VLAN subnets.

## Device configurations

| Device | Role | Cisco IOS configuration |
| --- | --- | --- |
| R1 | Provider edge, AS 500 | [R1.cfg](configs/R1.cfg) |
| R2 | Provider transit, internet uplink, and NAT overload | [R2.cfg](configs/R2.cfg) |
| R3 | Provider edge, AS 500 | [R3.cfg](configs/R3.cfg) |
| R4 | Customer B edge, AS 100 | [R4.cfg](configs/R4.cfg) |
| R5 | Customer A edge, AS 200 | [R5.cfg](configs/R5.cfg) |
| S6 | Customer B access switch | [S6.cfg](configs/S6.cfg) |
| S7 | Customer A access switch | [S7.cfg](configs/S7.cfg) |

These files capture the lab's interface, routing, switching, DHCP, NAT, and management settings. Console noise, vendor banners, and unrelated default lines were omitted where applicable. The snapshots preserve the R3 prefix-list mismatch and R2's LDP router ID reference to the unaddressed Loopback0. VLAN database output was unavailable for S6 and S7, so the switch files document the captured port assignments. Verify VLANs 10, 20, and 30 are present with `show vlan brief` when rebuilding the lab.

### Configuration excerpts

**R4 — VLAN 10 gateway and DHCP**

```cisco
interface GigabitEthernet0/1.10
 encapsulation dot1Q 10
 ip address 192.168.101.1 255.255.255.0
!
ip dhcp excluded-address 192.168.101.1 192.168.101.20
ip dhcp pool VLAN10
 network 192.168.101.0 255.255.255.0
 default-router 192.168.101.1
 dns-server 8.8.8.8 8.8.4.4
!
router bgp 100
 network 192.168.101.0 mask 255.255.255.0
 neighbor 10.1.1.1 remote-as 500
```

**R1 — iBGP and selective redistribution**

```cisco
router bgp 500
 neighbor 3.3.3.3 remote-as 500
 neighbor 3.3.3.3 update-source Loopback1
 neighbor 3.3.3.3 next-hop-self
!
ip prefix-list INTERNET-RETURN seq 15 permit 192.168.101.0/24
ip prefix-list INTERNET-RETURN seq 20 permit 192.168.2.0/24
!
route-map INTERNET-RETURN permit 10
 match ip address prefix-list INTERNET-RETURN
!
router ospf 1
 redistribute bgp 500 subnets route-map INTERNET-RETURN
 distribute-list prefix OSPF-IN in
```

## Test results

[Captured IOS route output](verification/ios-route-output.txt) includes the R1 default and R2’s return route for Customer B. [Proposed fixes and validation](docs/lab-validation.md) covers return routing, the LDP router ID, routing and management hardening, and the remaining tests.

![Win15 and Win8 VLAN 10 connectivity tests showing four ping replies each and matching IPv4 gateways](docs/images/vlan10-connectivity.png)

*Win15 (left) and Win8 (right) each received four replies from 8.8.8.8 with zero packet loss. The terminal output also shows each client's IPv4 address and default gateway.*

| Test | Source | Destination | Result |
| --- | --- | --- | --- |
| Customer B VLAN 10 client | Win8 · `192.168.101.21` | `8.8.8.8` | **4/4 replies**, 25 ms average |
| Customer A VLAN 10 client | Win15 · `192.168.2.21` | `8.8.8.8` | **4/4 replies**, 25 ms average |
| Inter-site gateway ping before VLAN migration | R4 · `192.168.101.1` | R5 · `192.168.2.1` | **5/5 replies**, 10 ms average |
| Unsourced router pings | R4 and R5 | `8.8.8.8` | **0/5 replies** on each router |

The Windows `ipconfig` output shows the expected VLAN 10 addresses and gateways. DHCP lease records, post-migration inter-site client tests, and internet tests from VLANs 20 and 30 remain unverified. The captured R1, R2, and R3 configs show `mpls ip` on the provider core links. End-to-end LDP adjacency and label forwarding remain unverified.

## Troubleshooting

- **LAN-sourced pings succeeded while unsourced pings failed.** The tests used different source selection. Troubleshoot by comparing the selected source address against upstream return routes and NAT coverage. R2's NAT ACL permits the six customer VLAN subnets. The router transit subnets are outside that ACL, which is consistent with the failed unsourced pings.
- **The original prefix-list sequence was occupied.** IOS rejected removal by sequence number alone. I added the corrected entry at sequence 15, then removed sequence 10 by specifying the full original entry.
- **The provider edge snapshots show a prefix mismatch.** R1's `INTERNET-RETURN` list includes `192.168.101.0/24`. R3's captured list still contains `192.168.1.0/24`. The captured lists also omit both sites' VLAN 20 and 30 prefixes. Check the effective return routes on R2 when validating those VLANs.

| What to inspect | Verification commands |
| --- | --- |
| VLAN access and trunks | `show vlan brief`, `show interfaces trunk` |
| DHCP leases | `show ip dhcp binding`, `ipconfig /all` on Windows |
| BGP neighbors and routes | `show ip bgp summary`, `show ip bgp 192.168.101.0` |
| Default route and return policy | `show ip route 0.0.0.0`, `show ip prefix-list INTERNET-RETURN`, `show route-map INTERNET-RETURN` |
| MPLS control and forwarding planes | `show mpls ldp neighbor`, `show mpls forwarding-table` |

## Authentication and management

The captured configurations show `no aaa new-model` and no BGP or OSPF authentication configured. The routers disable inbound VTY transport and HTTP(S) management. The switches enable HTTP and HTTPS and list SSH encryption algorithms. The switch snapshots show no explicit user database or AAA policy. There is no application credential or token exchange shown in this lab.
