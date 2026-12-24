# Corporate Office Network Infrastructure Deployment

- **Client:** _Sterling Advisory Partners_
- **Project Type:** _Network Design and Implementation_
- **Simulation Platform:** _Cisco Packet Tracer_

## Project Overview

Sterling Advisory Partners is a growing financial consulting firm that needed a reliable local area network (LAN) to connect 12 employee workstations across four departments: Administration, Finance and Accounting, Human Resources, and Client Relations. 

To meet this need, I designed and built a single-subnet LAN (192.168.10.0/24) in Cisco Packet Tracer using four Cisco 2960-24TT switches one per department. Each workstation received a static IP address, and each switch was secured with basic Cisco IOS settings and a dedicated VLAN 1 management IP. The outcome is a fully functional, documented local network where all 12 computers can communicate reliably.

## Client Background

Sterling Advisory Partners is a growing financial consulting firm that provides financial advisory, business consulting, and accounting services to small and medium-sized businesses. After recently moving into a larger office, the company now operates with four departments: Administration, Finance and Accounting, Human Resources, and Client Relations. Currently, the office has no formal network or documentation connecting its employee computers. Management therefore needs a structured local network so employees across all departments can reliably connect and communicate.

## Problem Statement

Sterling Advisory Partners currently has no formal local network connecting the twelve employee workstations across its four departments. Without a structured network, documented topology, addressing plan, or configured switching infrastructure, employees cannot communicate reliably across the office, and management has no record of connected devices or verified connectivity. The organisation requires a properly designed, documented, and tested local area network to support daily operations.

## Project Objectives
- Design and build a single-subnet LAN (`192.168.10.0/24`) in Cisco Packet Tracer connecting all four departments.
- Represent all 12 employee workstations individually and assign each a unique static IP address.
- Configure all four Cisco 2960-24TT switches with hostnames, basic security settings (passwords, warning banner, and password encryption), and `VLAN 1` management IP addresses.
- Save all running switch configurations to NVRAM so settings persist after a reload.
- Verify and document end-to-end connectivity across all 12 workstations through testing.

## Client Requirements

| Department | Computers |
| --- | --- |
| Administration | 3 |
| Finance and Accounting | 4 |
| Human Resources | 2 |
| Client Relations | 3 |
| **Total** | **12** |

### Additional Requirements
- Inter-Departmental Communication: All 12 employee computers must sit on the same local area network (LAN) and be able to communicate with each other across all four departments.
- Device Representation & Connectivity: Each computer must be represented as an individual end device in Cisco Packet Tracer, connected through appropriate Cisco network switches and documented with a logical topology diagram.
- IP Addressing & Switch Management: All 12 workstations must have unique, properly configured IP addresses. Each switch must have a hostname, a dedicated management IP address, and basic security settings (passwords and encryption).
- Configuration Persistence: All switch configurations must be saved so settings are retained after a device restart.
- Operational Restrictions: The design must operate as a single flat LAN without routing, VLANs, DHCP, DNS, wireless networks, ACLs, WAN/Internet gateways, or network redundancy protocols.
- Documentation & Verification: The final delivery must include a device inventory, IP addressing table, configuration summary, saved configuration records, and documented test evidence proving all 12 computers can communicate.

## Scope of Work

### In Scope
- Design and build a single-subnet LAN (`192.168.10.0/24`) in Cisco Packet Tracer connecting all 12 workstations across the four departments.
- Configure four Cisco 2960-24TT switches with hostnames, basic security (passwords, warning banner, and password encryption), and `VLAN 1` management IP addresses.
- Assign unique static IP addresses and subnet masks to all 12 workstations.
- Save all running switch configurations to NVRAM so settings remain after a restart.
- Run connectivity tests across all workstations and document the results.
- Deliver a structured GitHub repository containing the topology diagram, Packet Tracer file, configuration records, and technical documentation.

### Out of Scope
- VLANs and inter-VLAN routing.
- Static routing, dynamic routing, WAN links, and Internet access.
- DHCP, DNS, and wireless networks.
- Advanced subnetting (VLSM) and Access Control Lists (ACLs).
- Network redundancy protocols.

## Network Design

### Design Approach

To give Sterling Advisory Partners a simple, reliable network that is easy to manage and document, I built a **flat, single-subnet LAN (`192.168.10.0/24`)**. Each of the four departments connects to its own dedicated **Cisco 2960-24TT switch**, which keeps cabling organized by department while leaving plenty of free ports for future staff. All four switches are linked together in one local network so every employee computer can communicate with any other department immediately without needing routing or VLANs.

### Design Decisions

| Decision | Justification |
| :--- | :--- |
| **Flat single-subnet LAN (`192.168.10.0/24`)** | Meets the requirement for all 12 computers to share one local network, keeps setup simple, and stays strictly within scope (no VLANs or routing). |
| **One switch per department (4 switches total)** | Keeps Administration, Finance, HR, and Client Relations neatly separated physically, making troubleshooting and future expansion much easier. |
| **Cisco 2960-24TT switches** | A reliable Layer 2 switch with 24 FastEthernet ports per unit—more than enough for the 2 to 4 computers in each department, while leaving room to add more devices later. |
| **Static IP addressing** | With only 12 workstations and 4 switch management IPs, static assignment gives predictable, permanent addresses that are easy to document and verify without needing a DHCP server. |
| **Dedicated `VLAN 1` management IPs** | Gives each switch a unique IP (`192.168.10.1`, `.5`, `.10`, `.13`) strictly for remote management and testing but separate from user traffic. |
| **4-switch ring topology (with default STP)** | Connects all switches into one continuous path. Default Spanning Tree Protocol (STP) automatically blocks one extra link (`SW-ADMIN` to `Switch1`) to stop switching loops while keeping all 12 computers reachable. |

## Network Topology

![Network Topology](https://github.com/Fabelt14/Network-Engineering-Portfolio/blob/main/01%20-%20Introduction%20to%20Networks/Corporate%20Office%20Network%20Infrastructure%20Deployment/Images/17%20-%20Sterling%20Advisory%20Network%20Design.jpg)

The diagram above illustrates the physical and logical layout of the Sterling Advisory Partners LAN built in Cisco Packet Tracer:

- **Departments:** Administration, Finance and Accounting, Human Resources, and Client Relations are each grouped with their dedicated Cisco 2960-24TT switch.
- **Device Naming:** All four switches (`SW-ADMIN`, `SW-FIN`, `SW-HR`, `SW-CR`) and all twelve employee workstations (`ADMIN-01` to `03`, `FIN-01` to `04`, `HR-01` to `02`, `CR-01` to `03`) are clearly labeled.
- **Inter-Switch Connections:** The four switches are linked in a continuous ring topology. Default Spanning Tree Protocol (STP) keeps one link (`SW-ADMIN` to `Switch1`) in a blocking state (orange) to prevent switching loops while keeping all departments connected.
- **Addressing:** Every device displays its assigned IPv4 address within the `192.168.10.0/24` subnet (`255.255.255.0`), along with the `VLAN 1` management IP for each switch.

## IP Addressing Scheme

This network uses a single flat subnet (`192.168.10.0/24`) with static IP addressing. Addresses are grouped sequentially by department so every device is easy to identify and troubleshoot. Each switch is assigned the first address in its department's block for `VLAN 1` management, followed immediately by its workstations. Because this is a local Layer 2 network with no router or Internet gateway, no default gateway is configured.

| Device | Department | IP Address | Subnet Mask |
| :--- | :--- | :--- | :--- |
| `SW-ADMIN` | Administration | `192.168.10.1` | `255.255.255.0` |
| `ADMIN-01` | Administration | `192.168.10.2` | `255.255.255.0` |
| `ADMIN-02` | Administration | `192.168.10.3` | `255.255.255.0` |
| `ADMIN-03` | Administration | `192.168.10.4` | `255.255.255.0` |
| `SW-FIN` | Finance and Accounting | `192.168.10.5` | `255.255.255.0` |
| `FIN-01` | Finance and Accounting | `192.168.10.6` | `255.255.255.0` |
| `FIN-02` | Finance and Accounting | `192.168.10.7` | `255.255.255.0` |
| `FIN-03` | Finance and Accounting | `192.168.10.8` | `255.255.255.0` |
| `FIN-04` | Finance and Accounting | `192.168.10.9` | `255.255.255.0` |
| `SW-HR` | Human Resources | `192.168.10.10` | `255.255.255.0` |
| `HR-01` | Human Resources | `192.168.10.11` | `255.255.255.0` |
| `HR-02` | Human Resources | `192.168.10.12` | `255.255.255.0` |
| `SW-CR` | Client Relations | `192.168.10.13` | `255.255.255.0` |
| `CR-01` | Client Relations | `192.168.10.14` | `255.255.255.0` |
| `CR-02` | Client Relations | `192.168.10.15` | `255.255.255.0` |
| `CR-03` | Client Relations | `192.168.10.16` | `255.255.255.0` |

## Devices and Technologies

| Component | Model / Version | Quantity | Purpose |
| :--- | :--- | :---: | :--- |
| **Switch** | Cisco Catalyst 2960-24TT | 4 | Provides Layer 2 connectivity for each department (`SW-ADMIN`, `SW-FIN`, `SW-HR`, `SW-CR`). |
| **Desktop PC** | PC-PT | 8 | Employee workstations (`ADMIN-01`, `ADMIN-03`, `FIN-01`, `FIN-03`, `FIN-04`, `HR-01`, `CR-01`, `CR-03`). |
| **Laptop** | Laptop-PT | 4 | Employee workstations used for daily work and initial console access (`ADMIN-02`, `FIN-02`, `HR-02`, `CR-02`). |
| **Ethernet Cables** | Copper Straight-Through / Crossover | 16 | Connects workstations to switches (12) and links the four switches together (4). |
| **Console Cable** | RS-232 to Console (Rollover) | 4 | Used to access each switch's CLI for initial configuration. |
| **Simulation Software** | Cisco Packet Tracer | 1 | Platform used to design, configure, and test the entire LAN. |

## Implementation Methodology

### Phase 1: Network Design
I reviewed the requirements for Sterling Advisory Partners and mapped out a flat, single-subnet LAN (`192.168.10.0/24`) to connect all four departments. Each department was assigned its own switch and a sequential block of static IP addresses.

### Phase 2: Device Deployment
I placed four Cisco 2960-24TT switches and 12 employee workstations (8 PCs and 4 laptops) inside Cisco Packet Tracer. I connected each workstation to its departmental switch, linked the four switches together in a ring, and attached console cables for initial switch setup.

### Phase 3: Device Configuration
I configured each switch via the CLI with a unique hostname, `VLAN 1` management IP, console and VTY passwords, an `enable secret` password, a warning banner, and `service password-encryption`. All configurations were saved to NVRAM, and each workstation was assigned its static IPv4 address and subnet mask.

### Phase 4: Network Validation
I ran ICMP `ping` tests between workstations across different departments and to switch management IPs to confirm full connectivity. I also verified link status lights and saved configuration evidence from the CLI.

## Configuration Summary

| Component | Configuration | Purpose | Evidence |
| :--- | :--- | :--- | :--- |
| **`SW-ADMIN`** | Hostname, passwords, encryption, banner, `VLAN 1` (`192.168.10.1`), `copy run start` | Secures access, sets management IP, saves to NVRAM | [Screenshot](https://github.com/Fabelt14/Network-Engineering-Portfolio/blob/main/01%20-%20Introduction%20to%20Networks/Corporate%20Office%20Network%20Infrastructure%20Deployment/Images/01%20-%20Configured%20SW-ADMIN.jpg) |
| **Admin Devices (`ADMIN-01`-`03`)** | Static IPv4 (`192.168.10.2`-`.4`) & `255.255.255.0` mask | Permanent addresses in `192.168.10.0/24` | [Screenshot](https://github.com/Fabelt14/Network-Engineering-Portfolio/blob/main/01%20-%20Introduction%20to%20Networks/Corporate%20Office%20Network%20Infrastructure%20Deployment/Images/02%20-%20Configured%20Admin%20Dept%20devices%20with%20IP%20addresses.jpg) |
| **`SW-FIN`** | Hostname, passwords, encryption, banner, `VLAN 1` (`192.168.10.5`), `copy run start` | Secures access, sets management IP, saves to NVRAM | [Screenshot](https://github.com/Fabelt14/Network-Engineering-Portfolio/blob/main/01%20-%20Introduction%20to%20Networks/Corporate%20Office%20Network%20Infrastructure%20Deployment/Images/03%20-%20Configured%20SW-FIN.jpg) |
| **Finance Devices (`FIN-01`-`04`)** | Static IPv4 (`192.168.10.6`-`.9`) & `255.255.255.0` mask | Permanent addresses in `192.168.10.0/24` | [Screenshot](https://github.com/Fabelt14/Network-Engineering-Portfolio/blob/main/01%20-%20Introduction%20to%20Networks/Corporate%20Office%20Network%20Infrastructure%20Deployment/Images/04%20-%20Configured%20Finance%20Dept%20with%20IP%20addresses.jpg) |
| **`SW-HR`** | Hostname, passwords, encryption, banner, `VLAN 1` (`192.168.10.10`), `copy run start` | Secures access, sets management IP, saves to NVRAM | [Screenshot](https://github.com/Fabelt14/Network-Engineering-Portfolio/blob/main/01%20-%20Introduction%20to%20Networks/Corporate%20Office%20Network%20Infrastructure%20Deployment/Images/05%20-%20Configured%20SW-HR.jpg) |
| **HR Devices (`HR-01`-`02`)** | Static IPv4 (`192.168.10.11`-`.12`) & `255.255.255.0` mask | Permanent addresses in `192.168.10.0/24` | [Screenshot](https://github.com/Fabelt14/Network-Engineering-Portfolio/blob/main/01%20-%20Introduction%20to%20Networks/Corporate%20Office%20Network%20Infrastructure%20Deployment/Images/06%20-%20Configured%20HR%20Dept%20with%20IP%20addresses.jpg) |
| **`SW-CR`** | Hostname, passwords, encryption, banner, `VLAN 1` (`192.168.10.13`), `copy run start` | Secures access, sets management IP, saves to NVRAM | [Screenshot](https://github.com/Fabelt14/Network-Engineering-Portfolio/blob/main/01%20-%20Introduction%20to%20Networks/Corporate%20Office%20Network%20Infrastructure%20Deployment/Images/07%20-%20Configured%20SW-CR.jpg) |
| **CR Devices (`CR-01`-`03`)** | Static IPv4 (`192.168.10.14`-`.16`) & `255.255.255.0` mask | Permanent addresses in `192.168.10.0/24` | [Screenshot](https://github.com/Fabelt14/Network-Engineering-Portfolio/blob/main/01%20-%20Introduction%20to%20Networks/Corporate%20Office%20Network%20Infrastructure%20Deployment/Images/08%20-%20Configured%20CR%20Dept%20with%20IP%20addresses.jpg) |

### Configuration Files

* [Administration Switch Configuration](Configurations/SW-ADMIN_running-config.txt)
* [Finance Switch Configuration](configurations/SW-FIN_running-config.txt)
* [Human Resources Switch Configuration](configurations/SW-HR_running-config.txt)
* [Client Relations Switch Configuration](configurations/SW-CR_running-config.txt)

## Testing and Validation

To prove all 12 workstations can communicate across the network and that switch management interfaces are reachable, I ran eight ICMP `ping` tests covering intra-department, cross-department, and management connectivity.

| Test ID | Category | Source | Destination | Purpose | Result | Evidence |
| :--- | :--- | :--- | :--- | :--- | :---: | :--- |
| **TEST-01** | Intra-Department | `ADMIN-01` (`192.168.10.2`) | `ADMIN-03` (`192.168.10.4`) | Confirm devices inside Administration communicate through `SW-ADMIN` | ✅ Pass | [View Screenshot](https://github.com/Fabelt14/Network-Engineering-Portfolio/blob/main/01%20-%20Introduction%20to%20Networks/Corporate%20Office%20Network%20Infrastructure%20Deployment/Images/09%20-%20Ping%20Test%20ADMIN-01%20to%20ADMIN-03%20(Intra-Dept).jpg) |
| **TEST-02** | Intra-Department | `FIN-02` (`192.168.10.7`) | `FIN-04` (`192.168.10.9`) | Confirm devices inside Finance communicate through `SW-FIN` | ✅ Pass | [View Screenshot](https://github.com/Fabelt14/Network-Engineering-Portfolio/blob/main/01%20-%20Introduction%20to%20Networks/Corporate%20Office%20Network%20Infrastructure%20Deployment/Images/10%20-%20Ping%20Test%20FIN-02%20to%20FIN-04%20(Intra-Dept).jpg) |
| **TEST-03** | Intra-Department | `HR-02` (`192.168.10.12`) | `HR-01` (`192.168.10.11`) | Confirm devices inside HR communicate through `SW-HR` | ✅ Pass | [View Screenshot](https://github.com/Fabelt14/Network-Engineering-Portfolio/blob/main/01%20-%20Introduction%20to%20Networks/Corporate%20Office%20Network%20Infrastructure%20Deployment/Images/11%20-%20Ping%20Test%20HR-02%20to%20HR-01%20(Intra-Dept).jpg) |
| **TEST-04** | Intra-Department | `CR-03` (`192.168.10.16`) | `CR-01` (`192.168.10.14`) | Confirm devices inside Client Relations communicate through `SW-CR` | ✅ Pass | [View Screenshot](https://github.com/Fabelt14/Network-Engineering-Portfolio/blob/main/01%20-%20Introduction%20to%20Networks/Corporate%20Office%20Network%20Infrastructure%20Deployment/Images/12%20-%20Ping%20Test%20CR-03%20to%20CR-01%20(Intra-Dept).jpg) |
| **TEST-05** | Cross-Department | `ADMIN-01` (`192.168.10.2`) | `FIN-04` (`192.168.10.9`) | Verify cross-department traffic (Admin → Finance) | ✅ Pass | [View Screenshot](https://github.com/Fabelt14/Network-Engineering-Portfolio/blob/main/01%20-%20Introduction%20to%20Networks/Corporate%20Office%20Network%20Infrastructure%20Deployment/Images/13%20-%20Ping%20Test%20ADMIN-01%20to%20FIN-04%20(Cross-Dept).jpg) |
| **TEST-06** | Cross-Department | `ADMIN-03` (`192.168.10.4`) | `HR-02` (`192.168.10.12`) | Verify cross-department traffic (Admin → HR) | ✅ Pass | [View Screenshot](https://github.com/Fabelt14/Network-Engineering-Portfolio/blob/main/01%20-%20Introduction%20to%20Networks/Corporate%20Office%20Network%20Infrastructure%20Deployment/Images/14%20-%20Ping%20Test%20ADMIN-03%20to%20HR-02%20(Cross-Dept).jpg) |
| **TEST-07** | Cross-Department | `FIN-01` (`192.168.10.6`) | `CR-03` (`192.168.10.16`) | Verify cross-department traffic (Finance → Client Relations) | ✅ Pass | [View Screenshot](https://github.com/Fabelt14/Network-Engineering-Portfolio/blob/main/01%20-%20Introduction%20to%20Networks/Corporate%20Office%20Network%20Infrastructure%20Deployment/Images/15%20-%20Ping%20Test%20FIN-01%20to%20CR-03%20(Cross-Dept).jpg) |
| **TEST-08** | Switch Management | `HR-01` (`192.168.10.11`) | `SW-HR` (`192.168.10.10`) & `SW-ADMIN` (`192.168.10.1`) | Verify remote reachability to switch `VLAN 1` management IPs | ✅ Pass | [View Screenshot](https://github.com/Fabelt14/Network-Engineering-Portfolio/blob/main/01%20-%20Introduction%20to%20Networks/Corporate%20Office%20Network%20Infrastructure%20Deployment/Images/16%20-%20Ping%20Test%20HR-01%20to%20SW-HR%20and%20SW-ADMIN%20(Mgmt).jpg) |

## Challenges and Troubleshooting

### Orange (Blocked) Link Indicator Between `SW-ADMIN` and `SW-FIN`

- **Issue:** After connecting all four Cisco 2960-24TT switches in a ring topology, one inter-switch link (`SW-ADMIN` to `SW-FIN`) showed an orange indicator instead of green.

- **Diagnosis:** Because the four switches formed a closed loop, Spanning Tree Protocol (STP) which is enabled by default on Cisco 2960 switches automatically placed one redundant port into a blocking state to prevent broadcast storms and Layer 2 switching loops.

- **Resolution:** No configuration changes were required. The link was left as-is under default STP operation, and the topology diagram was kept clean so the orange indicator clearly documents the active STP blocking port.

- **Outcome:** All eight ICMP `ping` tests (intra-department, cross-department, and switch management) passed with `0% packet loss`, confirming full reachability across all 12 workstations and four switches despite the blocked redundant link.

## Lessons Learned

- **Default Spanning Tree Protocol (STP) protects ring topologies automatically:** Seeing an orange link indicator between `SW-ADMIN` and `SW-FIN` initially looked like a cabling fault, but it demonstrated how STP proactively blocks a redundant port to prevent Layer 2 switching loops while keeping all departments reachable.
- **Sequential IP addressing simplifies both configuration and validation:** Grouping static IPs sequentially by department, starting with each switch's `VLAN 1` management IP followed by its workstations made it easy to spot typos, build the documentation table, and execute targeted ping tests without constant cross-referencing.
- **Management reachability should be tested separately from user connectivity:** Validating that `HR-01` could ping both its local switch (`SW-HR`) and a remote switch (`SW-ADMIN`) proved that remote administration works over `VLAN 1` without needing physical console cables.
