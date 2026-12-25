# Cisco Packet Tracer — Small-Business Networking Lab

## Project Overview

Designed, configured, and tested a simulated small-business network supporting four departments: IT, Human Resources, Marketing, and Finance. This hands-on lab demonstrates VLAN segmentation, IPv4 subnetting, inter-VLAN routing, DHCP, and systematic network troubleshooting.

## Technologies and Equipment

- Cisco Packet Tracer and Cisco IOS CLI
- Cisco 2911 router and Cisco 2960 switch
- Four departmental workstations
- Ethernet, IEEE 802.1Q, IPv4, DHCP, ARP, and ICMP
- Windows 11

## Network Topology

![Network topology](Screenshots/Network%20topology.png)

A single router connects to a Layer 2 switch through an 802.1Q trunk. Each workstation connects to a dedicated access port.

## VLAN and IP Addressing Plan

| Department | VLAN | Subnet | Default gateway | Switch port |
|---|---:|---|---|---|
| IT | 10 | 192.168.10.0/24 | 192.168.10.1 | Fa0/1 |
| HR | 20 | 192.168.20.0/24 | 192.168.20.1 | Fa0/2 |
| Marketing | 30 | 192.168.30.0/24 | 192.168.30.1 | Fa0/3 |
| Finance | 40 | 192.168.40.0/24 | 192.168.40.1 | Fa0/4 |

## Implementation

### 1. VLANs and Access Ports

Created four VLANs and assigned the workstation-facing switch ports to their respective departments. Verified using `show vlan brief`.

![VLAN configuration](Screenshots/VLAN%20configuration.png)

### 2. Trunk Configuration

Configured switch interface GigabitEthernet0/1 as an 802.1Q trunk allowing VLANs 10, 20, 30, and 40. Verified using `show interfaces trunk`.

![Trunk configuration](Screenshots/Trunk%20configuration.png)

### 3. Router-on-a-Stick

Configured four logical subinterfaces on router interface GigabitEthernet0/0 to provide default gateways and route traffic between departmental subnets. Verified using `show ip interface brief`.

![Router subinterfaces](Screenshots/Router%20Subinterfaces.png)

### 4. DHCP Configuration

Created four DHCP pools with a /24 subnet mask and the appropriate default gateway. Configured exclusions for the first ten usable addresses in each subnet. Configured 8.8.8.8 as an example DNS server; external DNS connectivity was not tested.

![DHCP pools](Screenshots/DHCP%20Pools.png)

Verified DHCP assignments using `show ip dhcp binding`.

![DHCP bindings](Screenshots/DHCP%20binding.png)

### 5. Workstation Configuration

Configured all four workstations to obtain IPv4 settings automatically. IT-PC successfully received 192.168.10.11 with gateway 192.168.10.1.

![PC IP configuration](Screenshots/PC%20IP%20configuration.png)

## Troubleshooting Experience

**Issue:** The router-to-switch connection was down after cabling.

**Diagnosis:** Used `show ip interface brief` to identify GigabitEthernet0/0 as administratively down.

**Resolution:** Entered interface configuration mode and issued `no shutdown`.

**Verification:** Confirmed that the interface status and line protocol changed to up/up.

Also resolved Cisco IOS command errors by checking command syntax and entering the correct CLI privilege mode.

## Connectivity Testing and Results

| Test | Result |
|---|---|
| Router-to-switch link | Passed |
| VLAN and trunk configuration | Passed |
| Router subinterface configuration | Passed |
| DHCP assignment to all four workstations | Passed |
| Default gateway connectivity from all four workstations | Passed |
| Inter-VLAN connectivity from IT to HR, Marketing, and Finance | Passed |
| Router and switch startup configurations | Saved |

![IT-PC ping test](Screenshots/IT-PC%20ping.png)

Additional evidence: [HR ping test](Screenshots/HR-PC%20ping.png), [Marketing ping test](Screenshots/Marketing-PC%20ping.png), and [Finance ping test](Screenshots/Finance-PC%20ping.png).

## Technical Skills Demonstrated

- Network design and implementation
- IPv4 addressing and subnetting
- VLAN segmentation and 802.1Q trunking
- Layer 2 switching and Layer 3 routing
- Cisco IOS administration and DHCP configuration
- Network troubleshooting and connectivity verification
- Configuration management and technical documentation

## Project Files

- [Small-Business-Network.pkt](Small-Business-Network.pkt) — Packet Tracer simulation
- [Screenshots](Screenshots/) — Configuration and testing evidence

## Future Enhancements

- Implement access control lists (ACLs) to restrict interdepartmental traffic.
- Configure switch port security and SSH management.
- Expand the network with additional switches and workstations.

## Conclusion

Successfully implemented and tested a functional simulated small-business network with departmental VLANs, centralized DHCP, and inter-VLAN routing. The lab demonstrates practical networking and troubleshooting skills. VLANs separate broadcast domains; access restrictions would require additional security configuration.

## Author

Geno Lee — IT Support and Networking Portfolio | Project 2
