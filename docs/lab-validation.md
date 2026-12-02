# Routing fixes and validation

These changes are proposed for the virtual lab. Apply them from the device consoles and capture fresh output before promoting the changes into the recorded configs.

## Return routing

On **R1**, replace the match under `route-map INTERNET-RETURN permit 10` with `match ip address prefix-list CUSTOMER-B-RETURN`. On **R3**, use `CUSTOMER-A-RETURN`. Define the new lists before changing the route maps.

| Provider edge | New prefix list | Exact prefixes to permit |
| --- | --- | --- |
| R1 | CUSTOMER-B-RETURN | 192.168.101.0/24, 192.168.10.0/24, 192.168.30.0/24 |
| R3 | CUSTOMER-A-RETURN | 192.168.2.0/24, 192.168.20.0/24, 192.168.40.0/24 |

On both PEs, extend the OSPF inbound RIB filter to deny all six customer /24s before its final permit. This preserves BGP as the PE route source for those prefixes while allowing R2 to learn the OSPF external return routes. The OSPF distribute list controls local route installation. The LSAs can still be flooded.

On R2, verify that each Customer B prefix resolves through R1 at 11.1.1.1 and each Customer A prefix resolves through R3 at 12.1.1.3. Check NAT translations while traffic is active.

## MPLS

On **R2**, use `mpls ldp router-id Loopback1 force` to select the addressed loopback at 2.2.2.2. The forced change can reset LDP sessions. Verify transport labels on the provider links before reporting MPLS forwarding. This lab uses shared IPv4 routing. A separate L3VPN build would require per-customer VRFs, route distinguishers, route targets, and VPNv4 MP-BGP.

## Management and routing security

- On S6 and S7, disable the HTTP and HTTPS management services with `no ip http server` and `no ip http secure-server`. Confirm console access before applying the change.
- Apply exact-prefix inbound policies on R1's R4 eBGP neighbor and R3's R5 eBGP neighbor using the site prefix lists above. Check accepted routes and both sites' reachability after refreshing the sessions.
- Coordinate routing authentication on both ends of each adjacency. Check IOSv feature support, prefer keychain-based authentication where supported, and keep lab keys out of Git and command captures. Stage authentication separately from routing fixes so a session reset has a clear cause.

## Evidence to capture

| Device or client | Command or test | Expected result |
| --- | --- | --- |
| R1 and R3 | `show ip bgp summary` and `show ip bgp` | Intended peers established and customer prefixes present |
| R1, R2, and R3 | `show ip ospf neighbor` | Core adjacencies reach FULL |
| R2 | `show ip route <customer-prefix>` for all six networks | Customer routes use the appropriate provider edge |
| R1, R2, and R3 | `show mpls ldp neighbor` and `show mpls forwarding-table` | Expected adjacencies and label entries |
| R4 and R5 | `show ip dhcp binding` | Leases agree with client addresses and VLANs |
| Windows VMs | `ipconfig /all`, gateway ping, remote site ping, and `ping 8.8.8.8` | Correct addressing and measured results for every VLAN at each site |
| R2 during client tests | `show ip nat translations` and `show ip nat statistics` | Active translations for client traffic and expected counters |

Save fresh outputs in `verification/` with the device, command, and test phase identified. The existing captures establish IPv4 behavior before the proposed changes.
