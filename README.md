\# BranchLink Technologies – Enterprise Multi-Branch Network



!\[BranchLink Network Topology](Screenshots/01-Topology/14-BranchLink-Final-Topology.png)



\*\*A simulated enterprise network connecting three office locations using Cisco Packet Tracer.\*\*



!\[Cisco Packet Tracer](https://img.shields.io/badge/Tool-Cisco%20Packet%20Tracer-blue)

!\[Networking](https://img.shields.io/badge/Category-Enterprise%20Networking-green)

!\[Routing](https://img.shields.io/badge/Routing-OSPF-orange)

!\[Security](https://img.shields.io/badge/Security-Extended%20ACL-red)



\---



\## 1. Project Overview



BranchLink Technologies is a simulated enterprise network project developed using Cisco Packet Tracer.



The project demonstrates how a company can connect its Headquarters (HQ) and two branch offices using routers, switches, VLANs and dynamic routing.



The network is designed to provide communication between different departments while applying basic network security policies.



This project is intended for beginners who want practical experience with enterprise networking concepts.



\## 2. Project Objectives



The main objectives are:



\- Design a network connecting three office locations.

\- Separate departments using VLANs.

\- Configure IP addressing for different networks.

\- Implement inter-VLAN routing.

\- Configure DHCP for automatic IP allocation.

\- Configure DNS for internal name resolution.

\- Establish communication between branch offices.

\- Implement OSPF dynamic routing.

\- Apply Access Control Lists (ACLs).

\- Host an internal company website.

\- Perform connectivity and security testing.



\## 3. Network Locations



The simulated company operates from three locations.



| Location | Role | Router |

|---|---|---|

| Bengaluru | Headquarters | R1-HQ |

| Hyderabad | Branch Office 1 | R2-HYD |

| Chennai | Branch Office 2 | R3-CHE |



Bengaluru Headquarters acts as the central office.



\## 4. Network Devices



| Device | Quantity | Purpose |

|---|---:|---|

| Cisco 2911 Routers | 3 | Connect office networks |

| Cisco 2960 Switches | 3 | Connect departmental devices |

| PCs | 20 | Represent department users |

| Servers | 2 | Provide DHCP, DNS and intranet services |



\*\*Simulation software:\*\* Cisco Packet Tracer



\## 5. Network Architecture



The network follows a hub-and-spoke topology.



\- Bengaluru HQ connects to Hyderabad.

\- Bengaluru HQ connects to Chennai.

\- Both branch offices communicate through the headquarters router.



The network uses Ethernet WAN links in the Packet Tracer simulation.



\### Network topology



!\[Final BranchLink topology](Screenshots/01-Topology/14-BranchLink-Final-Topology.png)



\## 6. Department and VLAN Configuration



Each department has a separate VLAN.



\### Bengaluru Headquarters



| VLAN ID | Department | Network |

|---:|---|---|

| 10 | HR | 192.168.10.0/24 |

| 20 | Finance | 192.168.20.0/24 |

| 30 | IT | 192.168.30.0/24 |

| 40 | Management | 192.168.40.0/24 |

| 50 | Servers | 192.168.50.0/24 |



\### Hyderabad Branch



| VLAN ID | Department | Network |

|---:|---|---|

| 110 | Sales | 192.168.110.0/24 |

| 120 | Customer Support | 192.168.120.0/24 |

| 130 | Branch IT | 192.168.130.0/24 |



\### Chennai Branch



| VLAN ID | Department | Network |

|---:|---|---|

| 210 | Operations | 192.168.210.0/24 |

| 220 | Administration | 192.168.220.0/24 |

| 230 | Branch IT | 192.168.230.0/24 |



Each departmental network uses a /24 subnet mask (255.255.255.0).



\### VLAN configuration evidence



!\[HQ VLAN configuration](Screenshots/02-VLAN-Configuration/01-SW1-HQ-VLAN-Configuration.png)



\## 7. IP Addressing and WAN Configuration



The following WAN networks connect the three routers.



| Connection | Network | Router IP Addresses |

|---|---|---|

| HQ – Hyderabad | 10.0.0.0/30 | 10.0.0.1 and 10.0.0.2 |

| HQ – Chennai | 10.0.0.4/30 | 10.0.0.5 and 10.0.0.6 |



Default gateways for departmental VLANs use the .1 address of their respective subnets.



Examples:



\- HR Gateway: 192.168.10.1

\- Finance Gateway: 192.168.20.1

\- Sales Gateway: 192.168.110.1

\- Operations Gateway: 192.168.210.1



\## 8. Technologies Implemented



\### 8.1 VLAN Configuration



VLANs are used to logically separate departments within each office.



This helps organise the network and manage departmental traffic.



\### 8.2 Inter-VLAN Routing



Router-on-a-stick configuration allows communication between different VLANs through router subinterfaces.



\### 8.3 DHCP



The central DHCP server automatically assigns IP addresses to departmental computers.



The `ip helper-address` command is configured on the HQ router's departmental subinterfaces to forward DHCP requests to the central server.



\### 8.4 DNS



DNS provides internal name resolution.



The internal company website uses:



`intranet.branchlink.local`



The domain resolves to:



`192.168.50.20`



\### 8.5 OSPF Routing



Open Shortest Path First (OSPF) is configured to exchange routing information between the three routers.



All routers participate in Area 0.



\### OSPF routing evidence



!\[OSPF routing evidence](Screenshots/04-OSPF-Routing/06-R1-HQ-Complete-Routing-Table.png)



\### 8.6 Access Control Lists



An Extended ACL named `BLOCK-HR-TO-FINANCE` is configured to restrict IP traffic from the HR network to the Finance network.



The ACL includes:



\- A deny rule for HR-to-Finance traffic.

\- A permit rule for other IP traffic.



The ACL is applied outbound on the HQ router's Finance subinterface.



\### 8.7 Internal Intranet Website



An internal company website is hosted on the intranet server.



Server IP address:



`192.168.50.20`



Website address:



`http://intranet.branchlink.local`



The website was accessed from representative PCs in the HQ and branch offices.



\### Internal website evidence



!\[BranchLink internal intranet](Screenshots/07-Intranet/13-BranchLink-Intranet-Webpage.png)



\## 9. DHCP and DNS Services



The central DHCP/DNS server uses:



`192.168.50.10`



The intranet server uses:



`192.168.50.20`



DHCP provides automatic IP allocation to the departmental PCs.



DNS resolves the internal company domain to the intranet server address.



\### DHCP and DNS evidence



!\[DHCP pools](Screenshots/05-DHCP-DNS/20-DHCP-Pools.png)



!\[DNS records](Screenshots/05-DHCP-DNS/21-DNS-Records.png)



\## 10. Connectivity Testing



The following tests were performed during implementation.



| Test | Result |

|---|---|

| HR-PC1 to HQ gateway | Successful |

| SALES-PC1 to Hyderabad gateway | Successful |

| OPS-PC1 to Chennai gateway | Successful |

| HR-PC1 to SALES-PC1 | Successful |

| HR-PC1 to OPS-PC1 | Successful |

| SALES-PC1 to intranet server | Successful |

| OPS-PC1 to intranet server | Successful |

| Internal DNS resolution | Successful |

| Internal website access | Successful |

| OSPF neighbour formation | Successful |

| Remote network route learning | Successful |



These results are based on the connectivity tests performed during the project.



\## 11. Security Validation



The project demonstrates basic departmental network access control.



\*\*ACL Name:\*\* `BLOCK-HR-TO-FINANCE`



\*\*Source Network:\*\* `192.168.10.0/24`



\*\*Destination Network:\*\* `192.168.20.0/24`



The ACL was verified using:



```cisco

show access-lists

```



The displayed ACL counters confirmed matches against the configured deny and permit rules.



\*\*Note:\*\* ACL configuration and counters were verified. The counters alone do not establish the success of a separate end-to-end blocked-connectivity test.



\### ACL evidence



!\[ACL configuration and security evidence](Screenshots/08-ACL-Security/24-R1-HQ-ACL-Binding-and-Match-Counters.png)



\## 12. Project Folder Structure



```text

BranchLink/

│

├── Configuration/

│   ├── DHCP-DNS/

│   ├── Routers/

│   └── Switches/

│

├── Documentation/

│   ├── IP-Addressing/

│   ├── Network-Overview/

│   └── Testing/

│

├── Packet Tracer/

│   └── Project-Files/

│       └── BranchLink-Enterprise-Network.pkt

│

├── Reports/

│   ├── Connectivity-Tests/

│   └── Security-Validation/

│

├── Screenshots/

│   ├── 01-Topology/

│   ├── 02-VLAN-Configuration/

│   ├── 03-Router-Interfaces/

│   ├── 04-OSPF-Routing/

│   ├── 05-DHCP-DNS/

│   ├── 06-Connectivity-Tests/

│   ├── 07-Intranet/

│   └── 08-ACL-Security/

│

└── README.md

```



\## 13. Learning Outcomes



Through this project, I gained practical experience with:



\- Cisco Packet Tracer network design.

\- Router and switch configuration.

\- VLAN creation and port assignment.

\- IPv4 addressing and subnetting.

\- Inter-VLAN routing.

\- DHCP and DNS configuration.

\- OSPF dynamic routing.

\- Extended ACL configuration.

\- Network connectivity testing.

\- Basic network troubleshooting.

\- Technical documentation.



\## 14. Project Limitations



This is an educational network simulation.



It does not represent a complete production enterprise deployment.



The project focuses on fundamental networking concepts and their practical implementation in Cisco Packet Tracer.



\## 15. How to Use This Project



1\. Download or clone this repository.

2\. Open the `Packet Tracer/Project-Files` folder.

3\. Open `BranchLink-Enterprise-Network.pkt` using Cisco Packet Tracer.

4\. Explore the routers, switches, PCs and servers.

5\. Refer to the `Configuration` folder for device configurations.

6\. Refer to the `Documentation` and `Reports` folders to understand the network design and test results.

7\. Refer to the `Screenshots` folder for implementation evidence.



\## 16. Project Information



| Detail | Information |

|---|---|

| Project Name | BranchLink Technologies |

| Category | Enterprise Networking |

| Tool | Cisco Packet Tracer |

| Topology | Hub-and-Spoke |

| Routing Protocol | OSPF |

| Security | Extended ACL |

| Project Type | Educational Network Simulation |

| Status | Implementation and documentation completed; portfolio publication pending |



\---



\*\*Thank you for exploring BranchLink Technologies!\*\*



This project represents my practical learning journey in enterprise networking and network administration.

