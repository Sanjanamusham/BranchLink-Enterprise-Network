<div align="center">

# BranchLink Technologies

### Enterprise Multi-Branch Network built in Cisco Packet Tracer

A simulated company network that connects **three offices** (Bengaluru HQ, Hyderabad and Chennai) using VLANs, routers, OSPF, DHCP, DNS, an access control list and an internal website.

[![Cisco Packet Tracer](https://img.shields.io/badge/Tool-Cisco%20Packet%20Tracer-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)](#3-network-topology)
[![VLANs](https://img.shields.io/badge/VLANs-11%20across%203%20sites-6f42c1?style=for-the-badge)](#vlans-and-trunks)
[![OSPF](https://img.shields.io/badge/Routing-OSPF-F58220?style=for-the-badge)](#ospf-dynamic-routing)
[![DHCP and DNS](https://img.shields.io/badge/Services-DHCP%20%2B%20DNS%20%2B%20HTTP-2ea44f?style=for-the-badge)](#dhcp-address-assignment)
[![Security](https://img.shields.io/badge/Security-Extended%20ACL-d73a49?style=for-the-badge)](#access-control-list-acl)
[![Level](https://img.shields.io/badge/Level-Beginner%20Friendly-0969da?style=for-the-badge)](#5-how-it-works-for-beginners)
[![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)](#13-project-information)

<br>

<img src="Screenshots/01-Topology/14-BranchLink-Final-Topology.png" alt="BranchLink final network topology in Cisco Packet Tracer" width="100%">

<em>The finished BranchLink network in Cisco Packet Tracer: all links are up and every device is connected.</em>

</div>

---

## Quick Navigation

| I want to... | Go to |
|---|---|
| Understand what this project is | [1. Project Overview](#1-project-overview) |
| See what was built | [2. Project Objectives](#2-project-objectives) |
| See the network diagram | [3. Network Topology](#3-network-topology) |
| Look up IP addresses and VLANs | [4. IP Addressing and VLAN Plan](#4-ip-addressing-and-vlan-plan) |
| Learn how it works (no experience needed) | [5. How It Works for Beginners](#5-how-it-works-for-beginners) |
| See each technology with screenshots | [6. Technologies and Evidence](#6-technologies-and-evidence) |
| See what was tested | [7. Testing and Results](#7-testing-and-results) |
| Check the network yourself | [8. Verify It Yourself](#8-verify-it-yourself) |
| Browse the repository folders | [9. Project Folder Structure](#9-project-folder-structure) |
| Open the project in Packet Tracer | [10. How to Open This Project](#10-how-to-open-this-project) |

---

## 1. Project Overview

**BranchLink Technologies** is a fictional company with a headquarters in **Bengaluru** and two branch offices in **Hyderabad** and **Chennai**. This project builds the company's network from scratch in **Cisco Packet Tracer**, a free network simulator.

The goal is to show how a real business connects its offices so that employees can:

- get an IP address automatically,
- reach internal websites by name,
- talk to other departments and other offices,
- and still be kept away from data they should not see.

> **New to networking?** Section [5](#5-how-it-works-for-beginners) explains every idea in plain English, and Section [8](#8-verify-it-yourself) shows the commands you can run to check each part.

### At a glance

| Item | Details |
|---|---|
| Offices | 3 (Bengaluru HQ, Hyderabad branch, Chennai branch) |
| Devices | 3 routers (Cisco 2911), 3 switches (Cisco 2960), 20 PCs, 2 servers |
| VLANs | 11 (5 at HQ, 3 at Hyderabad, 3 at Chennai) |
| Topology | Hub-and-spoke: HQ is the hub, branches are the spokes |
| Routing | OSPF between the three routers |
| Services | DHCP, DNS and an internal website, all hosted at HQ |
| Security | Extended ACL that blocks HR from reaching Finance |
| Tool | Cisco Packet Tracer (created with version 9.0.1) |

[↑ Back to top](#branchlink-technologies)

---

## 2. Project Objectives

- [x] Design a network that connects three office locations
- [x] Separate departments with VLANs ([see VLANs](#vlans-and-trunks))
- [x] Plan IP addressing for every department ([see addressing](#4-ip-addressing-and-vlan-plan))
- [x] Let VLANs talk to each other with inter-VLAN routing ([see routing](#inter-vlan-routing))
- [x] Assign IP addresses automatically with DHCP ([see DHCP](#dhcp-address-assignment))
- [x] Resolve internal names with DNS ([see DNS](#dns-name-resolution))
- [x] Connect the branches through HQ with OSPF ([see OSPF](#ospf-dynamic-routing))
- [x] Restrict traffic with an Access Control List ([see ACL](#access-control-list-acl))
- [x] Host an internal company website ([see intranet](#intranet-website))
- [x] Test connectivity and security ([see results](#7-testing-and-results))

[↑ Back to top](#branchlink-technologies)

---

## 3. Network Topology

The three routers form a **hub-and-spoke** design. R1-HQ sits in the middle. The Hyderabad and Chennai routers each connect only to HQ, so all traffic between the branches passes through R1-HQ.

```mermaid
flowchart TB
    subgraph HQ["Bengaluru HQ"]
        R1["R1-HQ<br/>Router"] --- SW1["SW1-HQ<br/>Switch"]
        SW1 --- HQPC["HR, Finance, IT and<br/>Management PCs"]
        SW1 --- SRV["SRV-DHCP-DNS 192.168.50.10<br/>SRV-INTRANET 192.168.50.20"]
    end
    subgraph HYD["Hyderabad Branch"]
        R2["R2-HYD<br/>Router"] --- SW2["SW2-HYD<br/>Switch"]
        SW2 --- HYDPC["Sales, Support and<br/>Branch IT PCs"]
    end
    subgraph CHE["Chennai Branch"]
        R3["R3-CHE<br/>Router"] --- SW3["SW3-CHE<br/>Switch"]
        SW3 --- CHEPC["Operations, Administration<br/>and Branch IT PCs"]
    end
    R1 ---|"WAN 10.0.0.0/30"| R2
    R1 ---|"WAN 10.0.0.4/30"| R3
```

### Locations and devices

| Location | Role | Router | Switch | PCs |
|---|---|---|---|---|
| Bengaluru | Headquarters | R1-HQ | SW1-HQ | 8 PCs and 2 servers |
| Hyderabad | Branch office 1 | R2-HYD | SW2-HYD | 6 PCs |
| Chennai | Branch office 2 | R3-CHE | SW3-CHE | 6 PCs |

[↑ Back to top](#branchlink-technologies)

---

## 4. IP Addressing and VLAN Plan

Every department has its own **VLAN** and its own **/24 network** (subnet mask `255.255.255.0`). The gateway of every network is its `.1` address, which lives on the office router.

### Bengaluru Headquarters (R1-HQ and SW1-HQ)

| VLAN | Name | Network | Gateway | Switch ports | Router subinterface |
|---:|---|---|---|---|---|
| 10 | HR | 192.168.10.0/24 | 192.168.10.1 | Fa0/1 - Fa0/2 | Gi0/0.10 |
| 20 | FINANCE | 192.168.20.0/24 | 192.168.20.1 | Fa0/3 - Fa0/4 | Gi0/0.20 |
| 30 | IT | 192.168.30.0/24 | 192.168.30.1 | Fa0/5 - Fa0/6 | Gi0/0.30 |
| 40 | MANAGEMENT | 192.168.40.0/24 | 192.168.40.1 | Fa0/7 - Fa0/8 | Gi0/0.40 |
| 50 | SERVERS | 192.168.50.0/24 | 192.168.50.1 | Fa0/9 - Fa0/10 | Gi0/0.50 |

### Hyderabad Branch (R2-HYD and SW2-HYD)

| VLAN | Name | Network | Gateway | Switch ports | Router subinterface |
|---:|---|---|---|---|---|
| 110 | SALES | 192.168.110.0/24 | 192.168.110.1 | Fa0/1 - Fa0/2 | Gi0/0.110 |
| 120 | SUPPORT | 192.168.120.0/24 | 192.168.120.1 | Fa0/3 - Fa0/4 | Gi0/0.120 |
| 130 | BRANCH_IT | 192.168.130.0/24 | 192.168.130.1 | Fa0/5 - Fa0/6 | Gi0/0.130 |

### Chennai Branch (R3-CHE and SW3-CHE)

| VLAN | Name | Network | Gateway | Switch ports | Router subinterface |
|---:|---|---|---|---|---|
| 210 | OPERATIONS | 192.168.210.0/24 | 192.168.210.1 | Fa0/1 - Fa0/2 | Gi0/0.210 |
| 220 | ADMINISTRATION | 192.168.220.0/24 | 192.168.220.1 | Fa0/3 - Fa0/4 | Gi0/0.220 |
| 230 | BRANCH_IT | 192.168.230.0/24 | 192.168.230.1 | Fa0/5 - Fa0/6 | Gi0/0.230 |

### WAN links between routers

| Link | Network | Addresses |
|---|---|---|
| R1-HQ (Gi0/1) to R2-HYD (Gi0/1) | 10.0.0.0/30 | 10.0.0.1 and 10.0.0.2 |
| R1-HQ (Gi0/2) to R3-CHE (Gi0/1) | 10.0.0.4/30 | 10.0.0.5 and 10.0.0.6 |

### Servers (in the HQ SERVERS VLAN)

| Server | IP address | Role |
|---|---|---|
| SRV-DHCP-DNS | 192.168.50.10 | DHCP server and DNS server for all three offices |
| SRV-INTRANET | 192.168.50.20 | Internal website (`intranet.branchlink.local`) |

[↑ Back to top](#branchlink-technologies)

---

## 5. How It Works for Beginners

### Follow one request from start to finish

Here is what happens when **SALES-PC1** in Hyderabad opens `http://intranet.branchlink.local`:

1. **The PC gets an address (DHCP).** When it starts, the PC shouts "I need an IP address!" The Hyderabad router passes that request to the central server at HQ. The server answers with an IP address (`192.168.110.101`), a gateway (`192.168.110.1`) and a DNS server (`192.168.50.10`).
2. **The PC looks up the name (DNS).** The PC asks the DNS server, "Where is `intranet.branchlink.local`?" The answer is `192.168.50.20`.
3. **The PC leaves its own network.** `192.168.50.20` is not in the Sales network, so the PC sends the traffic to its gateway, the Hyderabad router R2-HYD.
4. **The branch router forwards it (OSPF).** R2-HYD already knows from OSPF that the server network is reachable through R1-HQ, so it sends the traffic over the WAN link.
5. **HQ delivers it.** R1-HQ forwards the traffic to the SERVERS network, and the intranet server replies along the same path.
6. **The page appears.** The BranchLink intranet page loads in the PC's browser.

### Key ideas in plain English

| Concept | What it means here |
|---|---|
| **VLAN** | A way to split one physical switch into separate virtual networks, so HR, Finance and IT do not share one big network. |
| **Trunk** | A single cable between a switch and a router that carries traffic for several VLANs at once. |
| **Router-on-a-stick** | One router port is split into subinterfaces (one per VLAN) so the router can move traffic between VLANs. |
| **Default gateway** | The router address a PC uses to reach anything outside its own network. |
| **DHCP** | A service that hands out IP addresses automatically, so nobody has to type them in. |
| **DHCP relay (`ip helper-address`)** | Lets a router forward DHCP requests to a server in another network. |
| **DNS** | The network's phone book. It turns a name like `intranet.branchlink.local` into an IP address. |
| **OSPF** | A routing protocol that lets routers automatically share which networks they can reach. |
| **ACL** | A list of permit and deny rules that a router uses to filter traffic. |

[↑ Back to top](#branchlink-technologies)

---

## 6. Technologies and Evidence

Each part below explains what was configured and shows a screenshot from the project. Extra screenshots are inside the collapsible sections.

### VLANs and Trunks

VLANs separate the departments inside each office. Each switch has access ports for its department PCs and one **trunk** port (`Gig0/1`) that carries every VLAN to the router.

<p align="center">
  <img src="Screenshots/02-VLAN-Configuration/01-SW1-HQ-VLAN-Configuration.png" alt="SW1-HQ VLAN configuration and show vlan brief output" width="720">
  <br><em>SW1-HQ: VLAN configuration commands and the resulting VLAN table.</em>
</p>

<details>
<summary><b>More VLAN and trunk screenshots</b></summary>

<p align="center">
  <img src="Screenshots/02-VLAN-Configuration/02-SW2-HYD-VLAN-Configuration.png" alt="SW2-HYD VLANs" width="640">
  <br><em>SW2-HYD VLANs: Sales (110), Support (120) and Branch IT (130).</em>
</p>

<p align="center">
  <img src="Screenshots/02-VLAN-Configuration/03-SW3-CHE-VLAN-Configuration.png" alt="SW3-CHE VLANs" width="640">
  <br><em>SW3-CHE VLANs: Operations (210), Administration (220) and Branch IT (230).</em>
</p>

<p align="center">
  <img src="Screenshots/02-VLAN-Configuration/26-SW1-HQ-Trunk-Status.png" alt="SW1-HQ trunk status" width="640">
  <br><em>SW1-HQ trunk: Gig0/1 is trunking (802.1q) and carries VLANs 10, 20, 30, 40 and 50.</em>
</p>

<p align="center">
  <img src="Screenshots/02-VLAN-Configuration/27-SW2-HYD-Trunk-Status.png" alt="SW2-HYD trunk status" width="640">
  <br><em>SW2-HYD trunk: Gig0/1 carries VLANs 110, 120 and 130.</em>
</p>

<p align="center">
  <img src="Screenshots/02-VLAN-Configuration/28-SW3-CHE-Trunk-Status.png" alt="SW3-CHE trunk status" width="640">
  <br><em>SW3-CHE trunk: Gig0/1 carries VLANs 210, 220 and 230.</em>
</p>

</details>

### Inter-VLAN Routing

Computers in different VLANs cannot talk to each other without a router. Each office router uses **router-on-a-stick**: one physical port with one subinterface per VLAN, each holding that VLAN's gateway address.

<p align="center">
  <img src="Screenshots/03-Router-Interfaces/04-R1-HQ-Interface-Status-and-IP-Addresses.png" alt="R1-HQ interface status and IP addresses" width="720">
  <br><em>R1-HQ: five VLAN subinterfaces (Gi0/0.10 to Gi0/0.50) and the two WAN links, all up.</em>
</p>

<details>
<summary><b>Branch router interfaces</b></summary>

<p align="center">
  <img src="Screenshots/03-Router-Interfaces/15-R2-HYD-Interface-Status.png" alt="R2-HYD interface status" width="640">
  <br><em>R2-HYD: subinterfaces Gi0/0.110, Gi0/0.120 and Gi0/0.130, plus the WAN link 10.0.0.2.</em>
</p>

<p align="center">
  <img src="Screenshots/03-Router-Interfaces/16-R3-CHE-Interface-Status-and-OSPF-Neighbor.png" alt="R3-CHE interface status and OSPF neighbor" width="720">
  <br><em>R3-CHE: subinterfaces Gi0/0.210, Gi0/0.220 and Gi0/0.230, plus the WAN link 10.0.0.6.</em>
</p>

</details>

### OSPF Dynamic Routing

**OSPF** lets the three routers learn each other's networks automatically, so nobody has to type routes by hand. R1-HQ has two OSPF neighbors (Hyderabad and Chennai), both in the **FULL** state, and its routing table shows every branch network.

<p align="center">
  <img src="Screenshots/04-OSPF-Routing/06-R1-HQ-Complete-Routing-Table.png" alt="R1-HQ OSPF neighbors and complete routing table" width="720">
  <br><em>R1-HQ: two FULL OSPF neighbors and routes (marked O) to all branch networks.</em>
</p>

<details>
<summary><b>OSPF evidence from the branch routers</b></summary>

<p align="center">
  <img src="Screenshots/04-OSPF-Routing/05-R1-HQ-OSPF-Neighbors-and-Partial-Routing-Table.png" alt="R1-HQ OSPF neighbors and partial routing table" width="640">
  <br><em>R1-HQ: OSPF neighbors and the first part of the routing table.</em>
</p>

<p align="center">
  <img src="Screenshots/04-OSPF-Routing/17-R2-HYD-Interface-and-OSPF-Neighbor.png" alt="R2-HYD OSPF neighbor" width="640">
  <br><em>R2-HYD: FULL OSPF neighbor relationship with R1-HQ.</em>
</p>

<p align="center">
  <img src="Screenshots/04-OSPF-Routing/18-R2-HYD-Routing-Table.png" alt="R2-HYD routing table" width="720">
  <br><em>R2-HYD: learns the HQ networks and the Chennai networks through OSPF.</em>
</p>

<p align="center">
  <img src="Screenshots/04-OSPF-Routing/19-R3-CHE-Routing-Table.png" alt="R3-CHE routing table" width="720">
  <br><em>R3-CHE: learns the HQ networks and the Hyderabad networks through OSPF.</em>
</p>

</details>

### DHCP (Address Assignment)

One central server (`192.168.50.10`) hands out addresses for **all three offices**. It has one DHCP pool per department VLAN, and each pool starts at `.100` of its network. Because the server sits at HQ, the routers use `ip helper-address 192.168.50.10` on their department subinterfaces to relay DHCP requests to it.

<p align="center">
  <img src="Screenshots/05-DHCP-DNS/20-DHCP-Pools.png" alt="DHCP pools on SRV-DHCP-DNS" width="720">
  <br><em>SRV-DHCP-DNS: one pool for each department in Bengaluru, Hyderabad and Chennai.</em>
</p>

<details>
<summary><b>PC address screenshots</b></summary>

<p align="center">
  <img src="Screenshots/05-DHCP-DNS/08-HR-PC1-IP-Configuration.png" alt="HR-PC1 IP configuration" width="560">
  <br><em>HR-PC1 (HQ): 192.168.10.101, gateway 192.168.10.1.</em>
</p>

<p align="center">
  <img src="Screenshots/05-DHCP-DNS/09-SALES-PC1-IP-Configuration.png" alt="SALES-PC1 IP configuration" width="560">
  <br><em>SALES-PC1 (Hyderabad): 192.168.110.101, gateway 192.168.110.1.</em>
</p>

<p align="center">
  <img src="Screenshots/05-DHCP-DNS/10-OPS-PC1-IP-Configuration.png" alt="OPS-PC1 IP configuration" width="560">
  <br><em>OPS-PC1 (Chennai): 192.168.210.100, gateway 192.168.210.1.</em>
</p>

</details>

### DNS (Name Resolution)

The same server also runs DNS. It has records for the DNS server itself and for the intranet website:

| Name | Type | Address |
|---|---|---|
| `dns.branchlink.local` | A record | 192.168.50.10 |
| `intranet.branchlink.local` | A record | 192.168.50.20 |

<p align="center">
  <img src="Screenshots/05-DHCP-DNS/21-DNS-Records.png" alt="DNS records on SRV-DHCP-DNS" width="720">
  <br><em>DNS records configured on SRV-DHCP-DNS.</em>
</p>

<p align="center">
  <img src="Screenshots/05-DHCP-DNS/22-SALES-PC1-DHCP-and-DNS-Lookup.png" alt="SALES-PC1 DHCP lease and nslookup result" width="720">
  <br><em>SALES-PC1 received its address from 192.168.50.10, and <code>nslookup</code> resolves the intranet name to 192.168.50.20.</em>
</p>

### Access Control List (ACL)

An **extended ACL** named `BLOCK-HR-TO-FINANCE` stops the HR network from reaching the Finance network while everything else keeps working.

| Rule | Action | Traffic |
|---:|---|---|
| 10 | deny | IP from `192.168.10.0/24` (HR) to `192.168.20.0/24` (Finance) |
| 20 | permit | all other IP traffic |

The ACL is applied **outbound** on R1-HQ's Finance subinterface (`GigabitEthernet0/0.20`), so traffic is checked just before it enters the Finance network.

<p align="center">
  <img src="Screenshots/08-ACL-Security/25-R1-HQ-ACL-Applied-Outbound-on-Gi0-0-20.png" alt="R1-HQ show ip interface for Gi0/0.20 showing the ACL applied outbound" width="720">
  <br><em>Gi0/0.20 shows "Outgoing access list is BLOCK-HR-TO-FINANCE".</em>
</p>

<details>
<summary><b>ACL rules and blocked-traffic test</b></summary>

<p align="center">
  <img src="Screenshots/08-ACL-Security/24-R1-HQ-ACL-Binding-and-Match-Counters.png" alt="R1-HQ ACL rules and match counters" width="720">
  <br><em>R1-HQ: the two ACL rules and their match counters.</em>
</p>

<p align="center">
  <img src="Screenshots/08-ACL-Security/23-HR-PC1-ACL-Ping-Tests.png" alt="HR-PC1 ping tests showing Finance blocked" width="720">
  <br><em>HR-PC1 reaches the server but gets "Destination host unreachable" when pinging Finance.</em>
</p>

</details>

The test results for this ACL are in [Section 7](#7-testing-and-results).

### Intranet Website

An internal company website runs on **SRV-INTRANET** (`192.168.50.20`) and is reached by name at `http://intranet.branchlink.local`. It was opened from a branch PC in Hyderabad, which shows that DNS, routing across the WAN and the web server all work together.

<p align="center">
  <img src="Screenshots/07-Intranet/13-BranchLink-Intranet-Webpage.png" alt="BranchLink intranet website opened from SALES-PC1 in Hyderabad" width="720">
  <br><em>The BranchLink intranet opened from SALES-PC1 in Hyderabad.</em>
</p>

<details>
<summary><b>Intranet page on the server itself</b></summary>

<p align="center">
  <img src="Screenshots/07-Intranet/13b-BranchLink-Intranet-Webpage-Server-View.png" alt="BranchLink intranet website opened on SRV-INTRANET" width="640">
  <br><em>The same page opened on the intranet server.</em>
</p>

</details>

[↑ Back to top](#branchlink-technologies)

---

## 7. Testing and Results

These tests were run in Packet Tracer. Each row links to its screenshot.

| # | Test | Result | Evidence |
|---:|---|---|---|
| 1 | SALES-PC1 (Hyderabad) pings the HQ gateway `192.168.10.1` | Passed, 4 of 4 replies | [Screenshot](Screenshots/06-Connectivity-Tests/11-SALES-PC1-Ping-Tests-to-HQ.png) |
| 2 | SALES-PC1 (Hyderabad) pings the intranet server `192.168.50.20` | Passed, 3 of 4 replies (first request timed out) | [Screenshot](Screenshots/06-Connectivity-Tests/11-SALES-PC1-Ping-Tests-to-HQ.png) |
| 3 | OPS-PC1 (Chennai) pings the Hyderabad gateway `192.168.110.1` | Passed, 4 of 4 replies | [Screenshot](Screenshots/06-Connectivity-Tests/12-OPS-PC1-Ping-Tests-to-Hyderabad-Gateway-and-Server.png) |
| 4 | OPS-PC1 (Chennai) pings the intranet server `192.168.50.20` | Passed, 4 of 4 replies | [Screenshot](Screenshots/06-Connectivity-Tests/12-OPS-PC1-Ping-Tests-to-Hyderabad-Gateway-and-Server.png) |
| 5 | HR-PC1 pings the intranet server `192.168.50.20` | Passed, 4 of 4 replies | [Screenshot](Screenshots/08-ACL-Security/23-HR-PC1-ACL-Ping-Tests.png) |
| 6 | HR-PC1 pings a Finance host `192.168.20.101` | **Blocked as intended**, "Destination host unreachable" | [Screenshot](Screenshots/08-ACL-Security/23-HR-PC1-ACL-Ping-Tests.png) |
| 7 | `nslookup intranet.branchlink.local` from SALES-PC1 | Passed, resolves to `192.168.50.20` | [Screenshot](Screenshots/05-DHCP-DNS/22-SALES-PC1-DHCP-and-DNS-Lookup.png) |
| 8 | Open the intranet website from SALES-PC1 | Passed, page and images load | [Screenshot](Screenshots/07-Intranet/13-BranchLink-Intranet-Webpage.png) |
| 9 | OSPF neighbors on R1-HQ, R2-HYD and R3-CHE | Passed, all neighbors FULL | [R1-HQ](Screenshots/04-OSPF-Routing/06-R1-HQ-Complete-Routing-Table.png), [R2-HYD](Screenshots/04-OSPF-Routing/17-R2-HYD-Interface-and-OSPF-Neighbor.png), [R3-CHE](Screenshots/03-Router-Interfaces/16-R3-CHE-Interface-Status-and-OSPF-Neighbor.png) |
| 10 | Branch routers learn the other offices' networks | Passed | [R2-HYD](Screenshots/04-OSPF-Routing/18-R2-HYD-Routing-Table.png), [R3-CHE](Screenshots/04-OSPF-Routing/19-R3-CHE-Routing-Table.png) |

> **About test 2:** the first ping on a new path often times out while the network learns the hardware address of the next device (ARP). The other three replies show the path works.

### Connectivity test screenshots

<p align="center">
  <img src="Screenshots/06-Connectivity-Tests/11-SALES-PC1-Ping-Tests-to-HQ.png" alt="SALES-PC1 ping tests" width="48%">
  <img src="Screenshots/06-Connectivity-Tests/12-OPS-PC1-Ping-Tests-to-Hyderabad-Gateway-and-Server.png" alt="OPS-PC1 ping tests" width="48%">
  <br><em>Left: SALES-PC1 (Hyderabad). Right: OPS-PC1 (Chennai).</em>
</p>

[↑ Back to top](#branchlink-technologies)

---

## 8. Verify It Yourself

Open any device in Packet Tracer, go to the **CLI** tab (routers and switches) or **Desktop > Command Prompt** (PCs) and try these commands. On routers and switches, type `enable` first.

| Device | Command | What it shows |
|---|---|---|
| Switch | `show vlan brief` | Which ports belong to which VLAN |
| Switch | `show interfaces trunk` | The trunk port and the VLANs it carries |
| Router | `show ip interface brief` | Every interface, its IP address and whether it is up |
| Router | `show ip ospf neighbor` | The routers it has formed OSPF neighbors with |
| Router | `show ip route` | The routing table (routes marked `O` came from OSPF) |
| R1-HQ | `show access-lists` | The ACL rules and how many packets matched each one |
| R1-HQ | `show ip interface GigabitEthernet0/0.20` | Where the ACL is applied and in which direction |
| PC | `ipconfig /all` | IP address, gateway, DHCP server and DNS server |
| PC | `ping 192.168.50.20` | Whether the intranet server is reachable |
| HR PC | `ping 192.168.20.101` | Should fail because of the ACL |
| PC | `nslookup intranet.branchlink.local` | Whether DNS resolves the intranet name |

You can also open **Desktop > Web Browser** on any PC and visit `http://intranet.branchlink.local`.

[↑ Back to top](#branchlink-technologies)

---

## 9. Project Folder Structure

```text
BranchLink/
├── Configuration/
│   ├── DHCP-DNS/
│   ├── Routers/
│   └── Switches/
├── Documentation/
│   ├── IP-Addressing/
│   ├── Network-Overview/
│   └── Testing/
├── Packet Tracer/
│   └── Project-Files/
│       └── BranchLink-Enterprise-Network.pkt
├── Reports/
│   ├── Connectivity-Tests/
│   └── Security-Validation/
├── Screenshots/
│   ├── 01-Topology/
│   ├── 02-VLAN-Configuration/
│   ├── 03-Router-Interfaces/
│   ├── 04-OSPF-Routing/
│   ├── 05-DHCP-DNS/
│   ├── 06-Connectivity-Tests/
│   ├── 07-Intranet/
│   └── 08-ACL-Security/
└── README.md
```

### Jump to a folder

| Folder | What is inside |
|---|---|
| [Packet Tracer/Project-Files](Packet%20Tracer/Project-Files) | The Packet Tracer project file you can open and explore |
| [Configuration](Configuration) | Saved router and switch configurations |
| [Documentation](Documentation) | Network overview, IP addressing and testing notes |
| [Reports](Reports) | Connectivity and security test reports |
| [Screenshots/01-Topology](Screenshots/01-Topology) | Full network diagram |
| [Screenshots/02-VLAN-Configuration](Screenshots/02-VLAN-Configuration) | VLAN tables and trunk status for all three switches |
| [Screenshots/03-Router-Interfaces](Screenshots/03-Router-Interfaces) | Interface status for all three routers |
| [Screenshots/04-OSPF-Routing](Screenshots/04-OSPF-Routing) | OSPF neighbors and routing tables |
| [Screenshots/05-DHCP-DNS](Screenshots/05-DHCP-DNS) | DHCP pools, DNS records and PC addresses |
| [Screenshots/06-Connectivity-Tests](Screenshots/06-Connectivity-Tests) | Ping tests between offices |
| [Screenshots/07-Intranet](Screenshots/07-Intranet) | The intranet website |
| [Screenshots/08-ACL-Security](Screenshots/08-ACL-Security) | ACL rules, binding and blocked-traffic tests |

[↑ Back to top](#branchlink-technologies)

---

## 10. How to Open This Project

1. **Install Cisco Packet Tracer.** It is free from the Cisco Networking Academy. This project was created with version 9.0.1, so use version 9.0 or newer.
2. **Download the repository.** On this page click **Code**, then **Download ZIP**, and extract it.
3. **Open the project file.** Go to `Packet Tracer/Project-Files` and double-click the `.pkt` file.
4. **Wait about a minute.** OSPF needs a short time to start, and the PCs need a moment to receive their addresses.
5. **Explore.** Click any device to inspect it, and use the commands in [Section 8](#8-verify-it-yourself) to check the network.

[↑ Back to top](#branchlink-technologies)

---

## 11. Learning Outcomes

- Designing a multi-site network in Cisco Packet Tracer
- Creating VLANs and assigning switch ports
- Configuring trunks and router-on-a-stick inter-VLAN routing
- Planning IPv4 addressing and subnets
- Configuring DHCP with a relay across routers
- Configuring DNS and hosting an internal web server
- Configuring OSPF dynamic routing
- Writing and applying an extended ACL
- Testing connectivity and troubleshooting
- Collecting evidence and writing technical documentation

[↑ Back to top](#branchlink-technologies)

---

## 12. Limitations and Future Improvements

This is an educational simulation, not a production deployment.

**Current limitations**

- HQ is a single point of failure: if R1-HQ goes down, the branches lose contact with each other and with the servers.
- Only one security policy (HR to Finance) is implemented.
- There is no internet connection or NAT in the design.

**Ideas for the future**

- Add a second WAN link or router for redundancy.
- Add switch security such as port security and DHCP snooping.
- Add secure remote management with SSH instead of console-only access.
- Add more ACL rules, for example limiting access to the management network.
- Add an internet edge router with NAT.

[↑ Back to top](#branchlink-technologies)

---

## 13. Project Information

| Detail | Information |
|---|---|
| Project name | BranchLink Technologies |
| Category | Enterprise networking |
| Tool | Cisco Packet Tracer (version 9.0.1) |
| Topology | Hub-and-spoke |
| Routing protocol | OSPF |
| Security | Extended ACL |
| Services | DHCP, DNS, HTTP intranet |
| Project type | Educational network simulation |
| Status | Completed |

---

<div align="center">

**Thank you for exploring BranchLink Technologies!**

This project documents my hands-on learning in enterprise networking.

[↑ Back to top](#branchlink-technologies)

</div>