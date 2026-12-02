# Cisco Two-Site WAN Lab | BGP, OSPF, MPLS, VLANs and DHCP

A Cisco IOS lab connecting two customer networks through a three-router provider core. The lab combines eBGP at the customer edges, loopback-based iBGP between provider edges, OSPF in Area 0, and local DHCP on 802.1Q router subinterfaces. Windows test clients on both sites reached the internet from VLAN 10 with zero packet loss.

## Topology

```mermaid
flowchart TD
    B["Customer B · R4 / S6 · AS 100"] ---|"eBGP · 10.1.1.0/24"| R1["R1 · PE1 · 1.1.1.1"]
    R1 ---|"OSPF · 11.1.1.0/24"| R2["R2 · Provider core"]
    R2 ---|"OSPF · 12.1.1.0/24"| R3["R3 · PE2 · 3.3.3.3"]
    R1 -. "iBGP · AS 500" .- R3
    R3 ---|"eBGP · 13.1.1.0/24"| A["Customer A · R5 / S7 · AS 200"]
    R2 --- NET["Internet uplink"]
```

MPLS is enabled on the core-facing interfaces shown in the R1 and R3 configurations. The available evidence verifies IP connectivity. R2's configuration and MPLS label forwarding output were unavailable for verification.

## VLAN addressing

Each gateway uses a /24 mask. The customer routers reserve addresses .1 through .20 in each subnet and provide DNS servers 8.8.8.8 and 8.8.4.4 via DHCP.

| VLAN | Customer B gateway (R4) | Customer A gateway (R5) |
| --- | --- | --- |
| 10 | 192.168.101.1 | 192.168.2.1 |
| 20 | 192.168.10.1 | 192.168.20.1 |
| 30 | 192.168.30.1 | 192.168.40.1 |

## DHCP and forwarding

1. The Windows client broadcasts a DHCP Discover on its access VLAN. S6 or S7 forwards it over the 802.1Q trunk to the customer router.
2. R4 or R5 selects the pool for the receiving subinterface. The Discover, Offer, Request and ACK exchange supplies an IPv4 address, mask, default gateway and DNS settings.
3. Traffic to a remote subnet goes to the local VLAN gateway. R4 and R5 advertise their site prefixes over eBGP. R1 and R3 exchange the customer routes over iBGP, using OSPF for loopback reachability.
4. For internet traffic, R1's routing table showed an OSPF external default via R2 at 11.1.1.2. Both provider edges configure BGP default origination with `network 0.0.0.0`. The `INTERNET-RETURN` route map selects customer prefixes for redistribution from BGP into OSPF.

## Configuration excerpts

**R4 — VLAN 10 gateway and DHCP**

```text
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

```text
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

## Authentication and management

The supplied devices show `no aaa new-model`. The BGP neighbors and OSPF interfaces shown have no authentication keys configured. The routers disable inbound VTY transports and both HTTP management services. The switch snapshots enable HTTP and HTTPS and list SSH encryption algorithms. They do not show an explicit user database or AAA policy. The available configs contain no application login flow, issued tokens, or credential values.

## Verification

| Test | Source | Destination | Observed result |
| --- | --- | --- | --- |
| Customer B Windows client | Win8 · 192.168.101.21 | 8.8.8.8 | 4/4 replies, 25 ms average |
| Customer A Windows client | Win15 · 192.168.2.21 | 8.8.8.8 | 4/4 replies, 25 ms average |
| Router-to-router across sites | R4 · 192.168.101.1 | R5 · 192.168.2.1 | 5/5 replies, 10 ms average |
| Unsourced router ping | R4 and R5 | 8.8.8.8 | 0/5 replies on each router |

The Windows screenshots show VLAN 10 client addresses and gateways matching the DHCP configuration. Client DHCP lease records and VLAN 20 and 30 internet tests were unavailable. The router-to-router test preceded the router-on-a-stick change.

## Troubleshooting notes

- **Prefix-list replacement.** The IOS image rejected deletion using only the sequence number. Adding the corrected entry at sequence 15 and removing the complete original sequence 10 entry updated the policy.
- **Return-route policy.** R3's captured `INTERNET-RETURN` list still references the old 192.168.1.0/24 prefix. The captured return lists also omit the VLAN 20 and 30 prefixes. Verify the intended policy and routes on R2 before claiming internet reachability for those VLANs.
- **Ping source selection.** Source-specific pings from the customer LAN gateway IPs succeeded. Check the selected source, upstream return route, and NAT policy when an unsourced ping fails.
