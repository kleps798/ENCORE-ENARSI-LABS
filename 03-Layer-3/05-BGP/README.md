# BGP Routing Lab – eBGP, iBGP and Next-Hop-Self

## 1. Lab Overview

This lab demonstrates the configuration, operation and troubleshooting of Border Gateway Protocol (BGP) using Cisco IOSv routers in PNETLab.

The lab covers eBGP peering, iBGP peering, BGP route advertisement, next-hop behaviour, BGP path selection and next-hop reachability troubleshooting.

**Platform:** PNETLab  
**Router Image:** Cisco IOSv  
**Routing Protocol:** BGP  
**AS 65001:** Internal Enterprise Network  
**AS 65003:** External Network

## 2. Lab Objectives

- Configure eBGP peering between different Autonomous Systems.
- Configure iBGP peering within the same Autonomous System.
- Advertise and receive BGP prefixes.
- Understand BGP NEXT_HOP attribute behaviour.
- Troubleshoot BGP routes missing from the IP routing table.
- Implement `next-hop-self`.
- Verify BGP route installation and forwarding.

## 3. Network Topology

The lab consists of three routers:

| Router | Role | AS Number |
|---|---|---|
| R1-Edge-1 | Internal BGP router | 65001 |
| R2-Edge-2 | Internal and external BGP router | 65001 |
| R5 | External BGP router | 65003 |

### IP Addressing

| Device | Interface / Identifier | IP Address |
|---|---|---|
| R1 | Loopback0 | 1.1.1.1 |
| R2 | Loopback0 | 2.2.2.2 |
| R2 | G0/0 | 203.0.113.2/30 |
| R5 | G0/0 | 203.0.113.1/30 |

**BGP Prefix Advertised:** 100.64.2.0/24

## 4. BGP Configuration

### R1 – Edge-1 (AS 65001)

```cisco
router bgp 65001
 neighbor 2.2.2.2 remote-as 65001
 neighbor 2.2.2.2 update-source loopback0
```

### R2 – Edge-2 (AS 65001)

R2 acts as the internal BGP router and the eBGP gateway.

```cisco
router bgp 65001
 neighbor 1.1.1.1 remote-as 65001
 neighbor 1.1.1.1 update-source loopback0

 neighbor 203.0.113.1 remote-as 65003

 neighbor 1.1.1.1 next-hop-self
```

### R5 – External Router (AS 65003)

```cisco
router bgp 65003
 neighbor 203.0.113.2 remote-as 65001

 network 100.64.2.0 mask 255.255.255.0
```

Note: The exact prefix must exist in R5's routing table before the BGP network command can originate it.

The underlying routing configuration must also provide IP reachability between the R1 and R2 loopbacks.

## 5. BGP Verification

The following commands were used to verify BGP operation.

```cisco
show ip bgp summary
show ip bgp
show ip bgp 100.64.2.0
show ip route bgp
show ip route 100.64.2.0
show ip bgp neighbors
```

## 6. Troubleshooting – BGP Next-Hop Reachability

### Problem Identified

R1 received the BGP prefix 100.64.2.0/24 but initially could not install it in its IP routing table.

The BGP next-hop address was 203.0.113.1 (R5).

R1 could not resolve this next-hop address.

### Initial BGP Route

```text
100.64.2.0/24
Next Hop: 203.0.113.1
```

### Root Cause

When R2 advertises an eBGP-learned route to an iBGP neighbor, the NEXT_HOP attribute is preserved by default.

Consequently, R1 needed a route to reach R5's address.

### Solution – Next-Hop-Self

The following command was configured on R2:

```cisco
router bgp 65001
 neighbor 1.1.1.1 next-hop-self
```

This instructs R2 to advertise itself as the next hop to R1.

### Verification on R1

```cisco
show ip bgp 100.64.2.0
```

Observed output:

```text
65003
  2.2.2.2 (metric 3) from 2.2.2.2
  Origin IGP, metric 0, localpref 100,
  valid, internal, best
```

The route was successfully installed in the routing table.

```text
Routing entry for 100.64.2.0/24

Known via "bgp 65001"
distance 200, metric 0

* 2.2.2.2
```

**Result:** BGP next-hop reachability was restored, and R1 successfully installed the external prefix.

## 7. Key Learning Points

1. eBGP operates between different Autonomous Systems.
2. iBGP operates within the same Autonomous System.
3. BGP uses TCP port 179.
4. iBGP preserves the next-hop attribute by default.
5. The next-hop address must be reachable for a BGP route to be installed in the routing table.
6. `next-hop-self` changes the next-hop attribute when advertising routes to an iBGP neighbor.
7. A route can exist in the BGP table without being installed in the IP routing table.

## 8. Conclusion

This practical exercise demonstrates eBGP and iBGP configuration, BGP route advertisement and next-hop troubleshooting.

The lab reinforces the importance of BGP path attributes, next-hop reachability and routing-table verification in enterprise and service-provider networks.

**Lab Status:** Configuration and next-hop troubleshooting completed.

**Platform:** PNETLab | Cisco IOSv
