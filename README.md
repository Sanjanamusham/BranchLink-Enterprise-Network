\# BranchLink Technologies – Enterprise Multi-Branch Network



\*\*A beginner-friendly enterprise networking simulation connecting three office locations using Cisco Packet Tracer.\*\*



!\[Cisco Packet Tracer](https://img.shields.io/badge/Tool-Cisco%20Packet%20Tracer-blue) !\[Enterprise Networking](https://img.shields.io/badge/Category-Enterprise%20Networking-green) !\[OSPF](https://img.shields.io/badge/Routing-OSPF-orange) !\[Extended ACL](https://img.shields.io/badge/Security-Extended%20ACL-red)



\---



\## 📌 Project at a Glance



| Project Detail | Description |

|---|---|

| Project Name | BranchLink Technologies |

| Project Type | Enterprise Network Simulation |

| Software | Cisco Packet Tracer |

| Network Locations | Bengaluru, Hyderabad, Chennai |

| Network Topology | Hub-and-Spoke |

| Routing Protocol | OSPF (Area 0) |

| Network Segmentation | VLANs |

| Security | Extended Access Control Lists |

| Services | DHCP, DNS, Internal Web Server |

| Devices | 3 Routers, 3 Switches, 20 PCs, 2 Servers |

| Status | Implemented, tested and documented |



\## 📸 1. Complete Network Topology



The following screenshot shows the complete simulated enterprise network, including the three office locations, routers, switches, departmental PCs and servers.



!\[Complete BranchLink Enterprise Network Topology](Screenshots/01-Topology/14-BranchLink-Final-Topology.png)



\*\*What you can see:\*\*

\- Bengaluru Headquarters (HQ).

\- Hyderabad Branch Office.

\- Chennai Branch Office.

\- Router-to-router WAN connections.

\- Departmental VLAN networks.

\- Central DHCP/DNS and intranet servers.



\## 📑 2. Quick Navigation



Use these links to explore the project without searching through every folder.



\### Project files and configurations



\- \[Open Packet Tracer Project](Packet%20Tracer/Project-Files/BranchLink-Enterprise-Network.pkt)

\- \[Router Configurations](Configuration/Routers/)

\- \[Switch Configurations](Configuration/Switches/)

\- \[DHCP and DNS Configurations](Configuration/DHCP-DNS/)



\### Documentation and reports



\- \[Network Overview](Documentation/Network-Overview/BranchLink-Network-Overview.txt)

\- \[IP Addressing and VLAN Plan](Documentation/IP-Addressing/IP-Addressing-and-VLAN-Plan.txt)

\- \[Network Testing Guide](Documentation/Testing/Network-Testing-Guide.txt)

\- \[Connectivity Test Report](Reports/Connectivity-Tests/BranchLink-Connectivity-Test-Report.txt)

\- \[Security Validation Report](Reports/Security-Validation/BranchLink-Security-Validation-Report.txt)



\### Screenshot gallery



\- \[01 – Network Topology](Screenshots/01-Topology/)

\- \[02 – VLAN Configuration](Screenshots/02-VLAN-Configuration/)

\- \[03 – Router Interfaces](Screenshots/03-Router-Interfaces/)

\- \[04 – OSPF Routing](Screenshots/04-OSPF-Routing/)

\- \[05 – DHCP and DNS](Screenshots/05-DHCP-DNS/)

\- \[06 – Connectivity Tests](Screenshots/06-Connectivity-Tests/)

\- \[07 – Internal Intranet](Screenshots/07-Intranet/)

\- \[08 – ACL Security](Screenshots/08-ACL-Security/)



\---



\## 🌐 3. Project Overview



BranchLink Technologies is a simulated company with one headquarters and two branch offices.



The objective of this project is to design and configure a network that allows employees in different departments and office locations to communicate with each other.



The network uses Cisco routers and switches to connect different locations, VLANs to separate departments, and OSPF to exchange routing information between routers.



It also provides centralised DHCP, DNS and internal website services.



\### Business locations



| Location | Office Role | Router |

|---|---|---|

| Bengaluru | Headquarters | R1-HQ |

| Hyderabad | Branch Office 1 | R2-HYD |

| Chennai | Branch Office 2 | R3-CHE |



Bengaluru acts as the central office. Both branches connect to the headquarters through separate WAN links.



\## 🏢 4. Network Devices



| Device | Quantity | Purpose |

|---|---:|---|

| Cisco 2911 Router | 3 | Connect different office networks |

| Cisco 2960 Switch | 3 | Connect departmental devices |

| PC-PT | 20 | Represent employee computers |

| Server-PT | 2 | Provide network services |



\## 🧩 5. Department and VLAN Design



Each department has a separate VLAN. This logically separates departmental traffic.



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



All departmental networks use a /24 subnet mask (255.255.255.0).



\### VLAN configuration evidence



The following screenshot shows the VLAN configuration on the headquarters switch.



!\[HQ Switch VLAN Configuration](Screenshots/02-VLAN-Configuration/01b-SW1-HQ-VLAN-Brief-Clean.png)



\## 🔌 6. IP Addressing and WAN Connectivity



The network uses private IPv4 addressing.



\### WAN connections



| Connection | Network | Router Addresses |

|---|---|---|

| HQ – Hyderabad | 10.0.0.0/30 | 10.0.0.1 – 10.0.0.2 |

| HQ – Chennai | 10.0.0.4/30 | 10.0.0.5 – 10.0.0.6 |



\### Default gateway examples



| Department | Default Gateway |

|---|---|

| HR | 192.168.10.1 |

| Finance | 192.168.20.1 |

| Sales | 192.168.110.1 |

| Operations | 192.168.210.1 |



The router interfaces provide the default gateways for the departmental VLANs.



\## ⚙️ 7. Technologies and How They Work



This section explains the networking concepts implemented in the project.



\### 7.1 VLAN – Virtual Local Area Network



\*\*What it does:\*\* VLANs divide one physical switch network into multiple logical networks.



\*\*How it works in BranchLink:\*\* HR, Finance, IT and Management are placed in separate VLANs. This helps isolate departmental traffic.



\### 7.2 Inter-VLAN Routing



\*\*What it does:\*\* Allows devices in different VLANs to communicate through a router.



\*\*How it works in BranchLink:\*\* Router-on-a-stick uses router subinterfaces and 802.1Q VLAN tagging to route traffic between departmental networks.



\### 7.3 OSPF – Open Shortest Path First



\*\*What it does:\*\* OSPF is a dynamic routing protocol that allows routers to exchange network routes.



\*\*How it works in BranchLink:\*\* All three routers participate in OSPF Area 0. The routers learn remote departmental networks through OSPF.



\*\*Routing evidence:\*\*



!\[HQ OSPF Routing Table](Screenshots/04-OSPF-Routing/06-R1-HQ-Complete-Routing-Table.png)



\### 7.4 DHCP – Dynamic Host Configuration Protocol



\*\*What it does:\*\* Automatically assigns IP addresses and other network settings to computers.



\*\*How it works in BranchLink:\*\* The central DHCP server provides IP addressing to departmental computers. DHCP relay forwards requests from remote VLANs to the central server.



\*\*DHCP evidence:\*\*



!\[Central DHCP Pools](Screenshots/05-DHCP-DNS/20-DHCP-Pools.png)



\### 7.5 DNS – Domain Name System



\*\*What it does:\*\* Converts domain names into IP addresses.



\*\*How it works in BranchLink:\*\* The internal DNS record resolves:



`intranet.branchlink.local`



To:



`192.168.50.20`



\*\*DNS evidence:\*\*



!\[Internal DNS Records](Screenshots/05-DHCP-DNS/21-DNS-Records.png)



\### 7.6 Extended Access Control List (ACL)



\*\*What it does:\*\* Controls network traffic based on rules such as source and destination IP addresses.



\*\*How it works in BranchLink:\*\* An Extended ACL named `BLOCK-HR-TO-FINANCE` restricts traffic from the HR network to the Finance network.



\- Source: `192.168.10.0/24`

\- Destination: `192.168.20.0/24`

\- Deny rule: HR-to-Finance traffic.

\- Permit rule: Other IP traffic.



The ACL is applied outbound on the HQ router's Finance subinterface.



\*\*ACL configuration and match-counter evidence:\*\*



!\[HQ ACL Configuration and Match Counters](Screenshots/08-ACL-Security/24-R1-HQ-ACL-Binding-and-Match-Counters.png)



\*\*Security validation note:\*\* ACL configuration and match counters were verified. The counters alone do not prove a separate end-to-end blocked-connectivity test.



\### 7.7 Internal Intranet Website



\*\*What it does:\*\* Provides an internal website accessible through the simulated company network.



\*\*How it works in BranchLink:\*\* The intranet server hosts a company webpage.



| Setting | Value |

|---|---|

| Server IP | 192.168.50.20 |

| Website | http://intranet.branchlink.local |

| DNS Server | 192.168.50.10 |



The website was accessed from representative PCs in the headquarters and branch offices.



\*\*Intranet evidence:\*\*



!\[BranchLink Internal Intranet Website](Screenshots/07-Intranet/13-BranchLink-Intranet-Webpage.png)



\## 🧪 8. Connectivity Testing



Connectivity tests were performed to verify communication between departmental networks, branch offices and central services.



| Test | Observed Result |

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

| Remote route learning | Successful |



\### Connectivity test evidence



!\[Sales PC Connectivity Tests](Screenshots/06-Connectivity-Tests/11-SALES-PC1-Ping-Tests-to-HQ.png)



The screenshots and connectivity report provide evidence of the tests performed during the simulation.



\[View the Complete Connectivity Test Report](Reports/Connectivity-Tests/BranchLink-Connectivity-Test-Report.txt)



\## 🔐 9. Security Validation



The project demonstrates basic departmental traffic control using an Extended ACL.



\*\*ACL name:\*\* `BLOCK-HR-TO-FINANCE`



\*\*Source network:\*\* `192.168.10.0/24`



\*\*Destination network:\*\* `192.168.20.0/24`



The ACL configuration and match counters were checked using:



```cisco

show access-lists

```



The security validation report contains the recorded configuration and test details.



\[View Security Validation Report](Reports/Security-Validation/BranchLink-Security-Validation-Report.txt)



\## 📂 10. Project Folder Structure



The repository is organised into separate folders to make it easier for beginners to explore.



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



\## 🚀 11. How to Download and Run the Project



Follow these steps if you are new to GitHub and Cisco Packet Tracer.



\### Step 1 – Download the project



Click the green \*\*Code\*\* button on this GitHub repository and select \*\*Download ZIP\*\*.



Alternatively, use Git:



```bash

git clone https://github.com/Sanjanamusham/BranchLink-Enterprise-Network.git

```



\### Step 2 – Extract the ZIP file



If you downloaded the ZIP file, extract it to your computer.



\### Step 3 – Open the Packet Tracer project



Navigate to:



`Packet Tracer/Project-Files/`



Open:



`BranchLink-Enterprise-Network.pkt`



\### Step 4 – Explore the network



Open the routers, switches, PCs and servers to inspect their configurations.



\### Step 5 – Review the documentation



Refer to the Configuration, Documentation, Reports and Screenshots folders to understand how the network was designed, configured and tested.



\*\*Required software:\*\* Cisco Packet Tracer.



\## 🎯 12. Learning Outcomes



Through this project, I gained practical experience with:



\- Cisco Packet Tracer network design.

\- Router and switch configuration.

\- VLAN creation and port assignment.

\- IPv4 addressing and subnetting.

\- Inter-VLAN routing.

\- DHCP and DNS configuration.

\- OSPF dynamic routing.

\- Extended ACL configuration.

\- Internal web server setup.

\- Network connectivity testing.

\- Basic network troubleshooting.

\- Technical documentation and GitHub project management.



\## ⚠️ 13. Project Limitations



This project is an educational network simulation created using Cisco Packet Tracer.



It demonstrates fundamental enterprise networking concepts but does not represent a complete production enterprise deployment.



The network uses simulated devices and Ethernet WAN connections. It does not include physical infrastructure, real ISP connectivity, enterprise firewalls or high-availability configurations.



\## 👩‍💻 14. Project Information



This project was developed as part of my practical learning journey in networking and IT infrastructure.



The objective was to understand how multiple office networks can communicate, how departments can be separated using VLANs, and how routing, network services and access control work together.



\*\*Thank you for exploring BranchLink Technologies!\*\*

