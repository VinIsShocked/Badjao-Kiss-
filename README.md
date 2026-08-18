# BADJAO KISS GAME STUDIOS

## Enterprise Infrastructure Planning Project

**Course:** ITEP 414 – System Administration and Maintenance
**Project:** Week 2 Portfolio Project
**Company:** Badjao Kiss Game Studios
**Industry:** Video Game Development and Publishing
**Company Size:** 20 Employees
**Target Audience:** Players aged 13 and above
**Office:** Santa Rosa, Laguna, Philippines *(fictional)*

---

# PART 1 — COMPANY PROFILE

## 1.1 Company Name

**Badjao Kiss Game Studios**

Badjao Kiss Game Studios is a fictional independent video game development company established to design, develop, test, and publish original games for players aged 13 and above.

The company's primary goal is to create entertaining and technically polished games for different generations of gamers while maintaining age-appropriate content.

## 1.2 Nature of Business

Badjao Kiss Game Studios operates in the **video game development and publishing industry**.

The company develops original games for platforms such as:

* PC
* Console
* Web
* Potentially mobile platforms in future projects

The studio may develop different genres, including:

* 2D platformers
* Action games
* Adventure games
* RPGs
* Strategy games
* Puzzle games
* Story-driven games

The studio will initially focus on smaller projects that can realistically be completed by a 20-person startup team.

Game development requires cooperation between programming, art, design, testing, production, and business functions. In smaller studios, employees may perform multiple responsibilities instead of having a separate employee for every specialized role.

## 1.3 Company Vision

> **"To become a recognized Philippine game development studio known for creating innovative, enjoyable, and memorable games for players aged 13 and above."**

## 1.4 Company Mission

> **"Badjao Kiss Game Studios is committed to developing creative, entertaining, and technically reliable games by combining programming, art, design, storytelling, and technology while providing a safe and age-appropriate gaming experience for our intended audience."**

## 1.5 Company Motto

> **"Create. Play. Remember."**

## 1.6 Target Audience

Badjao Kiss primarily designs its games for **players aged 13 and above**.

The company does not claim that children below 13 are universally prohibited from playing games. Instead, **13+ is the company's intended target audience for its games**, while individual game releases should follow the applicable platform and content-rating requirements.

## 1.7 Fictional Office Location

**Badjao Kiss Game Studios**
Santa Rosa, Laguna, Philippines

The office is assumed to occupy one floor of a small commercial building.

The office contains:

* Game development area
* IT/server room
* HR office
* Finance office
* Sales/publishing area
* Meeting room
* Storage area

## 1.8 Organizational Structure

```text
                         BADJAO KISS
                         CEO / FOUNDER
                              │
          ┌───────────────────┼───────────────────┐
          │                   │                   │
          ▼                   ▼                   ▼
    GAME DEVELOPMENT       HUMAN RESOURCES     FINANCE
       / IT TEAM             4 EMPLOYEES       5 EMPLOYEES
       5 EMPLOYEES
          │
          │
          └──────────────────────┐
                                 │
                                 ▼
                         SALES / PUBLISHING
                            6 EMPLOYEES
```

## 1.9 Employee Distribution

The assignment scenario specifies 20 employees distributed among IT, HR, Finance, and Sales.

For Badjao Kiss, the required departments are adapted to the company's game-development business:

| Department            | Employees | Main Function                               |
| --------------------- | --------: | ------------------------------------------- |
| Game Development / IT |         5 | Game development and IT infrastructure      |
| Human Resources       |         4 | Recruitment, employee management            |
| Finance               |         5 | Budgeting, payroll and financial management |
| Sales / Publishing    |         6 | Marketing, sales and game publishing        |
| **TOTAL**             |    **20** |                                             |

### Game Development / IT Team

| Position                              |   Qty |
| ------------------------------------- | ----: |
| Game Designer / Producer              |     1 |
| Gameplay Programmer                   |     1 |
| 2D Artist / Animator                  |     1 |
| QA Tester / Technical Artist          |     1 |
| System Administrator / Build Engineer |     1 |
| **Total**                             | **5** |

Because this is a startup, some positions perform multiple functions. This is appropriate for a small game studio where employees may "wear multiple hats."

---

# PART 2 — ENTERPRISE HARDWARE INVENTORY

The infrastructure must support game development, office productivity, networking, file storage, backups, and security.

## 2.1 Hardware Inventory

| Asset ID       | Hardware                | Quantity | Department      | Purpose                                                 |
| -------------- | ----------------------- | -------: | --------------- | ------------------------------------------------------- |
| BK-PC-001–020  | Desktop Workstation     |       20 | All Departments | Employee workstations                                   |
| BK-LAP-001–003 | Business Laptop         |        3 | Management/IT   | Meetings, presentations and mobile work                 |
| BK-SRV-001     | Development/File Server |        1 | IT              | Central files, internal services and project management |
| BK-SW-001      | 24-Port Managed Switch  |        1 | IT              | Connect wired network devices                           |
| BK-RTR-001     | Business Router         |        1 | IT              | Routing and network connectivity                        |
| BK-FW-001      | Hardware Firewall       |        1 | IT              | Network security                                        |
| BK-PRN-001     | Network Printer         |        2 | HR/Finance      | Business documents                                      |
| BK-UPS-001–004 | UPS                     |        4 | IT/Departments  | Power protection                                        |
| BK-WAP-001–002 | Wireless Access Point   |        2 | Office          | Company Wi-Fi                                           |
| BK-NAS-001     | NAS Storage             |        1 | IT              | Central backup and file storage                         |
| BK-BKP-001–002 | External Backup Drive   |        2 | IT              | Offline backup                                          |
| BK-MON-001–020 | 24" Monitor             |       20 | All Departments | Employee displays                                       |
| BK-PP-001      | 24-Port Patch Panel     |        1 | IT              | Structured cabling                                      |
| BK-RK-001      | Network Rack            |        1 | IT              | Network equipment storage                               |

## 2.2 Recommended Development Workstation

A development workstation should be more capable than a normal office PC because game development involves game engines, code editors, art software, testing tools, and potentially resource-intensive assets.

### Proposed specification

* AMD Ryzen 5 / Intel Core i5 or better
* 16–32 GB RAM
* 1 TB NVMe SSD
* Dedicated GPU suitable for the studio's target games
* 24-inch or larger monitor
* Windows 11 Pro
* Gigabit Ethernet
* Wi-Fi capability

For the company's 2D game development projects, 16 GB RAM can serve as the starting point, while selected development/art machines can receive 32 GB RAM.

## 2.3 Server

### Proposed server specification

* 8-core or better server-class CPU
* 32–64 GB ECC RAM
* 2 TB or more SSD storage
* Additional HDD storage for file/archive needs
* RAID configuration where appropriate
* Gigabit or faster Ethernet
* Ubuntu Server LTS
* UPS protection

The server is intended for:

* Internal file storage
* Git repository services where appropriate
* Build management
* Development tools
* Internal documentation
* Authentication-related services
* Automated backups

## 2.4 NAS

The NAS will provide centralized backup and shared storage.

Example:

```text
Developer PCs
     │
     ▼
Development Server
     │
     ├──────────► NAS
     │             │
     │             └── Backup Storage
     │
     └──────────► External Backup
```

---

# PART 3 — ENTERPRISE SOFTWARE INVENTORY

The assignment requires a software inventory containing Windows 11 Pro, Ubuntu Server, Microsoft Office, VS Code, Git, GitHub Desktop, VirtualBox, Google Chrome, Microsoft Defender, AnyDesk, and 7-Zip.

| Software               | Version                   | License               | Purpose                                   |
| ---------------------- | ------------------------- | --------------------- | ----------------------------------------- |
| Windows 11 Pro         | Current supported version | Commercial            | Employee workstation OS                   |
| Ubuntu Server          | LTS                       | Open Source           | Server operating system                   |
| Microsoft 365 / Office | Current                   | Subscription          | Documents, spreadsheets and presentations |
| Visual Studio Code     | Current                   | Free                  | Programming and scripting                 |
| Git                    | Current                   | Open Source           | Version control                           |
| GitHub Desktop         | Current                   | Free                  | Graphical Git management                  |
| VirtualBox             | Current                   | Free/Open Source      | Virtual machine testing                   |
| Google Chrome          | Current                   | Free                  | Web browser                               |
| Microsoft Defender     | Included/current          | Included with Windows | Malware and endpoint protection           |
| AnyDesk                | Current business edition  | Commercial            | Remote IT support                         |
| 7-Zip                  | Current                   | Open Source           | File compression                          |
| Godot Engine           | Current stable release    | MIT / Open Source     | Game development                          |
| Draw.io / diagrams.net | Current                   | Free                  | Network diagrams                          |
| Git LFS                | Current                   | Open Source           | Large game asset versioning               |

Godot is particularly appropriate for Badjao Kiss because it supports 2D and 3D game development and can export games to multiple platforms.

Godot also supports Git-based version control workflows, and Git LFS can be useful for large assets such as textures, audio, and 3D models.

## 3.1 Development Software Workflow

```text
              GAME DESIGN
                   │
                   ▼
             ┌───────────┐
             │   GODOT   │
             └─────┬─────┘
                   │
             ┌─────▼─────┐
             │    VS     │
             │   CODE    │
             └─────┬─────┘
                   │
             ┌─────▼─────┐
             │    GIT    │
             └─────┬─────┘
                   │
             ┌─────▼─────┐
             │  GITHUB   │
             │ / GIT LFS │
             └───────────┘
```

Godot's official documentation specifically supports Git workflows and recommends using version control to manage projects.

---

# PART 4 — ENTERPRISE NETWORK INVENTORY

## 4.1 Network Equipment

| Asset ID | Equipment              | Quantity | Purpose                         |
| -------- | ---------------------- | -------: | ------------------------------- |
| NET-001  | ISP Modem/ONT          |        1 | Internet connection             |
| NET-002  | Business Router        |        1 | Routing and DHCP                |
| NET-003  | Firewall               |        1 | Network security                |
| NET-004  | 24-Port Managed Switch |        1 | Wired network connectivity      |
| NET-005  | Wireless Access Point  |        2 | Office Wi-Fi                    |
| NET-006  | 24-Port Patch Panel    |        1 | Structured cabling              |
| NET-007  | CAT6 Cable             |    500 m | Wired network connections       |
| NET-008  | RJ45 Connectors        |      100 | Cable termination               |
| NET-009  | Network Rack           |        1 | Equipment organization          |
| NET-010  | UPS                    |        2 | Network/server power protection |
| NET-011  | Network Printer        |        2 | Printing                        |
| NET-012  | NAS                    |        1 | Backup/file storage             |

## 4.2 Proposed Network Addressing

A private IPv4 network can be used:

**Network:** `192.168.10.0/24`

| Device/Department | Suggested Address |
| ----------------- | ----------------- |
| Router            | 192.168.10.1      |
| Firewall          | 192.168.10.2      |
| Switch            | 192.168.10.3      |
| Server            | 192.168.10.10     |
| NAS               | 192.168.10.20     |
| Printer 1         | 192.168.10.30     |
| Printer 2         | 192.168.10.31     |
| Access Point 1    | 192.168.10.40     |
| Access Point 2    | 192.168.10.41     |
| Employee PCs      | DHCP              |
| Laptops           | DHCP              |

For future expansion, the company can introduce VLANs.

Example:

| VLAN    | Department       | Network         |
| ------- | ---------------- | --------------- |
| VLAN 10 | IT / Development | 192.168.10.0/24 |
| VLAN 20 | HR               | 192.168.20.0/24 |
| VLAN 30 | Finance          | 192.168.30.0/24 |
| VLAN 40 | Sales            | 192.168.40.0/24 |
| VLAN 50 | Servers          | 192.168.50.0/24 |
| VLAN 60 | Guest Wi-Fi      | 192.168.60.0/24 |

Network segmentation can help limit unnecessary access between departments. Cisco describes network policy as a way of aligning network behavior with business requirements and using least-privilege access to protect resources.

---

# PART 5 — ENTERPRISE NETWORK DIAGRAM

## 5.1 Draw.io-Style Network Topology

The following is the proposed topology to recreate in Draw.io.

```text
                              ┌───────────────────┐
                              │      INTERNET     │
                              └─────────┬─────────┘
                                        │
                                        ▼
                              ┌───────────────────┐
                              │    ISP MODEM      │
                              │       / ONT       │
                              └─────────┬─────────┘
                                        │
                                        ▼
                              ┌───────────────────┐
                              │     FIREWALL      │
                              └─────────┬─────────┘
                                        │
                                        ▼
                              ┌───────────────────┐
                              │      ROUTER       │
                              └─────────┬─────────┘
                                        │
                                        ▼
                     ┌────────────────────────────────┐
                     │       24-PORT MANAGED SWITCH   │
                     └───────┬──────┬──────┬──────┬───┘
                             │      │      │      │
             ┌───────────────┘      │      │      └──────────────┐
             │                      │      │                     │
             ▼                      ▼      ▼                     ▼
      ┌──────────────┐       ┌────────┐ ┌────────┐       ┌──────────────┐
      │ GAME DEV /   │       │  HR    │ │FINANCE │       │ SALES /      │
      │ IT DEPARTMENT│       │        │ │        │       │ PUBLISHING   │
      │              │       │4 PCs   │ │5 PCs   │       │              │
      │ 5 PCs        │       └────────┘ └────────┘       │ 6 PCs        │
      └──────┬───────┘                                  └──────────────┘
             │
             │
       ┌─────┴───────────────┐
       │                     │
       ▼                     ▼
┌───────────────┐     ┌───────────────┐
│ DEVELOPMENT   │     │      NAS      │
│ / BUILD       │     │    BACKUP     │
│ SERVER        │     │    STORAGE    │
└───────────────┘     └───────────────┘

                     SWITCH
                       │
          ┌────────────┴────────────┐
          ▼                         ▼
 ┌─────────────────┐       ┌─────────────────┐
 │ NETWORK PRINTER │       │ WIRELESS ACCESS │
 │                 │       │ POINTS          │
 └─────────────────┘       └────────┬────────┘
                                    │
                          ┌─────────┴─────────┐
                          ▼                   ▼
                    COMPANY LAPTOPS     GUEST WI-FI
```

The assignment specifically requires the network diagram to include the Internet, ISP modem, router, firewall, switch, wireless access point, server, printer, and all four departments.

## 5.2 Recommended Draw.io Layout

When you recreate this in Draw.io:

**Top:**
Internet

**Second row:**
ISP Modem → Firewall → Router

**Middle:**
24-Port Managed Switch

**Bottom:**

* Game Development / IT
* HR
* Finance
* Sales
* Server
* NAS
* Printer
* Wireless Access Points

Use standard network icons and arrows/lines to clearly show connections.

Add:

**BADJAO KISS GAME STUDIOS — ENTERPRISE NETWORK TOPOLOGY**

and:

**Prepared by: [Your Name]**

The module requires proper networking symbols, logical connections, labels, a diagram title, and student name, with PNG and PDF exports.

---

# PART 6 — SYSTEM ADMINISTRATION ROLES

The assignment requires research into four positions: Helpdesk Technician, Network Administrator, Linux System Administrator, and Cloud Administrator.

## 6.1 Helpdesk Technician

### Responsibilities

* Troubleshoot employee computer problems
* Install and configure software
* Assist users with account problems
* Resolve basic network issues
* Document technical problems
* Escalate complex problems to administrators

### Skills

* Windows troubleshooting
* Hardware troubleshooting
* Basic networking
* Communication
* Customer service
* Problem solving

### Common Tools

* AnyDesk
* Windows administrative tools
* Remote support software
* Ticketing systems
* Antivirus tools

### Certifications

Possible certifications include:

* CompTIA A+
* CompTIA Network+
* Other vendor-specific support certifications

---

## 6.2 Network Administrator

A Network Administrator maintains the company's network infrastructure.

Cisco describes network administrators as professionals who install, maintain, monitor, troubleshoot, and secure networks.

### Responsibilities

* Configure routers
* Configure switches
* Manage wireless networks
* Monitor network performance
* Troubleshoot connectivity
* Maintain firewall rules
* Manage network security
* Maintain network documentation

### Skills

* TCP/IP
* Ethernet
* Routing
* Switching
* VLANs
* Network security
* Troubleshooting

### Common Tools

* Cisco IOS or equivalent network OS
* Network monitoring tools
* Ping
* Traceroute
* Wireshark
* Firewall management interfaces

### Certifications

* Cisco CCNA
* Cisco CCNP
* CompTIA Network+

Cisco's CCNA covers networking fundamentals and is applicable to entry-level network administrators and support technicians.

---

## 6.3 Linux System Administrator

The Linux System Administrator manages Linux-based servers and services.

### Responsibilities

* Install Linux servers
* Configure server services
* Manage users and permissions
* Maintain storage
* Apply security updates
* Monitor server performance
* Troubleshoot server problems
* Manage backups

### Skills

* Linux command line
* Bash
* File permissions
* Networking
* System security
* Storage management
* Server administration

### Common Tools

* SSH
* Bash
* systemd
* journalctl
* cron
* rsync
* package managers

### Certifications

Possible certifications:

* Linux+
* LPIC-1
* Red Hat certifications

At Badjao Kiss, the Linux administrator can manage the Ubuntu Server used for development infrastructure.

---

## 6.4 Cloud Administrator

The Cloud Administrator manages cloud-based infrastructure and services.

### Responsibilities

* Manage cloud resources
* Configure cloud networking
* Manage user access
* Monitor cloud resources
* Manage backups
* Control cloud costs
* Apply security policies
* Assist with cloud deployment

AWS recommends separating administrative responsibilities such as environment administration, networking, security, billing, support, and shared services, while allowing multiple functions to be performed by the same person or team when appropriate.

### Skills

* Cloud computing
* Virtual machines
* Networking
* Identity and access management
* Cloud security
* Backup
* Monitoring
* Cost management

### Common Tools

* AWS Management Console
* Azure Portal
* Cloud CLI tools
* IAM
* Monitoring services

### Certifications

Examples:

* AWS Certified Cloud Practitioner
* AWS Certified Solutions Architect
* Microsoft Azure certifications

---

## 6.5 How the Four Professionals Work Together

At Badjao Kiss Game Studios, the four IT professionals work together to keep the company's development environment reliable and secure. The Helpdesk Technician handles everyday employee technical problems and escalates complex issues when necessary. The Network Administrator maintains connectivity between workstations, servers, printers, and wireless devices. The Linux System Administrator manages the company's Linux-based server infrastructure and development services. The Cloud Administrator manages cloud resources, access, security, and cloud-based services used by the company. Together, they ensure that programmers, artists, designers, HR employees, finance personnel, and sales employees can access the technology they need to perform their work efficiently.

---

# PART 7 — INFRASTRUCTURE RECOMMENDATIONS

## 7.1 Internet Provider

Badjao Kiss should use a **business-grade fiber internet connection** with a starting target of approximately **300–500 Mbps**, subject to actual local availability and pricing.

The connection should provide:

* Stable upload/download speeds
* Business support
* Static IP option if needed
* Reliable service-level commitments where available
* Suitable bandwidth for cloud development and collaboration

The exact ISP should be selected after comparing current business plans available at the company's actual office location.

## 7.2 Server Recommendation

The company should deploy a dedicated server with:

* 8-core or better processor
* 32–64 GB ECC RAM
* SSD storage
* RAID where appropriate
* Gigabit Ethernet
* UPS protection
* Ubuntu Server LTS

The server should provide:

* Shared development files
* Internal services
* Build services
* Backup coordination
* Documentation storage

## 7.3 Version Control Recommendation

Every game project should use Git-based version control.

Example:

```text
BADJAO-KISS-GAME
│
├── main
│
├── development
│
├── feature/player-combat
├── feature/enemy-ai
├── feature/character-select
└── bugfix/animation
```

Large binary game assets should be evaluated for Git LFS because Git LFS is specifically designed to handle large files without bloating the normal Git repository.

## 7.4 Backup Strategy

Badjao Kiss should use a **3-2-1 backup strategy** as an internal policy:

* At least 3 copies of important data
* At least 2 different storage media
* At least 1 copy stored separately/off-site

Example:

```text
              GAME PROJECT
                   │
                   ▼
              DEVELOPMENT
                 SERVER
                   │
       ┌───────────┼───────────┐
       ▼           ▼           ▼
     NAS       External      Cloud/
    Backup       Drive       Off-site
```

Important data includes:

* Source code
* Game assets
* Art files
* Audio
* Game design documents
* Financial documents
* HR records
* Project documentation

Backups should be tested periodically rather than assuming that a successful backup automatically guarantees successful restoration.

## 7.5 Security Recommendations

The company should implement:

* Firewall
* Antivirus/endpoint protection
* Regular security updates
* Strong passwords
* Multi-factor authentication
* Role-based access
* Network segmentation
* Regular backups
* Restricted server access
* Employee security awareness
* Physical security for the server room

AWS recommends MFA for administrative roles and emphasizes defining responsibilities and access boundaries in cloud environments.

## 7.6 Antivirus

Windows 11 Pro workstations should use Microsoft Defender or another centrally managed endpoint protection solution.

Security software should be:

* Updated automatically
* Centrally monitored where possible
* Configured to scan files
* Configured to detect malicious applications
* Included in the company's incident response procedures

## 7.7 Password Policy

Badjao Kiss should implement the following policy:

* Use unique passwords for company accounts
* Do not share passwords
* Use a password manager where appropriate
* Enable MFA for important accounts
* Require stronger protection for administrators
* Immediately disable accounts when employees leave
* Review privileged accounts regularly

## 7.8 Network Security

The company should separate sensitive systems using VLANs.

For example:

```text
VLAN 10 → Game Development / IT
VLAN 20 → HR
VLAN 30 → Finance
VLAN 40 → Sales
VLAN 50 → Servers
VLAN 60 → Guest Wi-Fi
```

Finance and HR should not have unrestricted access to development infrastructure, while guest Wi-Fi should have no direct access to internal servers.

Network monitoring should also be implemented because network management involves configuring, monitoring, and troubleshooting network devices and performance.

## 7.9 Expansion Plan

The initial network should not be designed only for today's 20 employees.

The company should plan for approximately **30–40 employees** in the future.

Expansion could include:

* Additional managed switches
* Additional access points
* Larger server storage
* Additional development workstations
* Cloud infrastructure
* Dedicated QA/test machines
* Additional backup capacity
* Separate development and production environments

The 24-port switch can initially support the 20 employees plus infrastructure devices, while additional switches can be added as the company grows.

---

# PART 8 — PERSONAL REFLECTION

## Personal Reflection

This project helped me understand that system administration is not only about fixing computers and configuring networks. I learned that proper planning must happen before an organization purchases equipment or deploys an IT infrastructure. In the case of Badjao Kiss Game Studios, I had to think about the company's actual business requirements and determine what hardware, software, networking equipment, security controls, and backup systems would be necessary to support game development.

One of the most challenging parts of the project was designing the network infrastructure. I needed to consider how the different departments would connect to the network while also protecting important company resources such as the development server, financial information, and backup storage. Creating the network topology also helped me understand how routers, firewalls, switches, wireless access points, servers, and client computers work together.

I also learned that hardware and software decisions should be based on the organization's purpose. Since Badjao Kiss is a game development company, the computers must be capable of running development tools, game engines, graphics applications, and testing environments. Version control and backup systems are also important because the company's source code, artwork, audio, and game projects are valuable digital assets.

Planning is important before deployment because poor planning can result in unnecessary expenses, security weaknesses, network problems, and equipment that cannot support future growth. A well-designed infrastructure allows a company to operate efficiently and provides a foundation for expansion.

This project will help me become a better System Administrator because it gave me experience thinking about an entire organization instead of focusing on only one computer or network device. I learned how business requirements affect technical decisions and how documentation can help administrators maintain and troubleshoot an infrastructure. I also gained a better understanding of the cooperation between helpdesk technicians, network administrators, Linux administrators, and cloud administrators.

Overall, the project showed me that a successful IT infrastructure should be **planned, documented, secured, monitored, backed up, and designed for future growth**.

---

# GITHUB REPOSITORY STRUCTURE

The assignment specifies the following Week 02 structure.

```text
BSIT-SystemAdministration-Portfolio/
│
└── Week02/
    │
    ├── EnterpriseInfrastructurePlan.pdf
    │
    ├── README.md
    │
    ├── diagrams/
    │   ├── BadjaoKiss-NetworkTopology.png
    │   └── BadjaoKiss-NetworkTopology.pdf
    │
    ├── images/
    │   ├── company-logo.png
    │   ├── network-diagram-preview.png
    │   └── hardware-inventory.png
    │
    └── references/
        ├── references.md
        └── sources.txt
```

---

# README.md CONTENT STRUCTURE

```text
# Badjao Kiss Game Studios
## Enterprise Infrastructure Planning

### Project Overview

Badjao Kiss Game Studios is a fictional 20-employee
video game development company serving players aged
13 and above.

### Learning Objectives

- IT infrastructure planning
- Hardware inventory
- Software inventory
- Network design
- System administration
- Technical documentation
- Infrastructure security

### Company Scenario

Badjao Kiss Game Studios develops original video games
for PC, console, and other platforms.

### Hardware Inventory Summary

20 desktop workstations, development server,
network equipment, NAS, UPS systems, printers,
monitors, and backup devices.

### Software Inventory Summary

Windows 11 Pro, Ubuntu Server, Microsoft Office,
VS Code, Git, GitHub Desktop, Godot, VirtualBox,
Chrome, Defender, AnyDesk, and 7-Zip.

### Network Diagram

![Badjao Kiss Network](diagrams/BadjaoKiss-NetworkTopology.png)

### Technologies Used

- Godot
- Git
- GitHub
- Windows 11 Pro
- Ubuntu Server
- CAT6 Ethernet
- TCP/IP
- VLAN
- NAS

### Challenges Encountered

Describe the challenges encountered while designing
the infrastructure and network.

### Reflection

Summarize the lessons learned from the project.

### References

List the sources used for the project.
```

The assignment specifically asks the README to contain the project overview, learning objectives, scenario, inventory summaries, network diagram, technologies, challenges, reflection, and references.

---

# LINKEDIN PORTFOLIO POST — FOUNDATION

## Badjao Kiss Game Studios — Enterprise Infrastructure Planning

For my ITEP 414 System Administration and Maintenance Week 2 Portfolio Project, I designed an enterprise IT infrastructure for a fictional 20-employee game development company called Badjao Kiss Game Studios.

The project involved planning the company's hardware, software, network infrastructure, server environment, backups, security policies, and future expansion.

I also designed a network topology connecting the Game Development/IT, HR, Finance, and Sales/Publishing departments.

This project allowed me to practice:

* System administration planning
* Hardware and software inventory
* Network topology design
* IT infrastructure documentation
* Backup and security planning
* Git and game development infrastructure
* Technical communication

The project demonstrates how IT infrastructure can be designed around the specific requirements of a game development business.

#SystemAdministration #InfrastructurePlanning #Networking #GitHub #BSIT #GameDevelopment #LearningInPublic

---

# FINAL PROJECT OUTCOME

The planned Badjao Kiss infrastructure supports the complete game-development lifecycle:

```text
                         BADJAO KISS
                         GAME STUDIOS
                              │
                              ▼
                       GAME CONCEPT
                              │
                              ▼
                       PRE-PRODUCTION
                              │
                 ┌────────────┼────────────┐
                 ▼            ▼            ▼
              DESIGN     PROGRAMMING      ART
                 │            │            │
                 └────────────┼────────────┘
                              ▼
                         DEVELOPMENT
                              │
                              ▼
                         QA / TESTING
                              │
                              ▼
                            BETA
                              │
                              ▼
                           RELEASE
                              │
                ┌─────────────┼─────────────┐
                ▼             ▼             ▼
               PC          CONSOLE         WEB
                              │
                              ▼
                       PLAYERS 13+
                              │
                              ▼
                     FEEDBACK / UPDATES
                              │
                              └──────────────►
                                NEXT PROJECT
```

The IT infrastructure supports this entire process through:

**Development PCs → Network → Server → Version Control → Backup → Testing → Publishing → Players**

This makes the infrastructure directly connected to the company's business purpose rather than being a collection of unrelated IT equipment.

---

# PROJECT SUBMISSION CHECKLIST

The original module's checklist includes the following required deliverables.

* [ ] Company Profile
* [ ] Hardware Inventory
* [ ] Software Inventory
* [ ] Network Inventory
* [ ] Network Diagram
* [ ] Network Diagram PNG
* [ ] Network Diagram PDF
* [ ] IT Roles Research
* [ ] Infrastructure Recommendations
* [ ] 300–500 Word Reflection
* [ ] README.md
* [ ] GitHub Repository Updated
* [ ] LinkedIn Post Published

# REFERENCES

1. Laguna State Polytechnic University. *ITEP 414 – System Administration and Maintenance: Week 2 Portfolio Project.* Course module provided for the project.

2. Godot Engine Documentation. *Version Control Systems.* Godot supports Git-based version control workflows and Git LFS for large assets.

3. Godot Engine Documentation. *Introduction.* Godot is a cross-platform open-source game engine supporting 2D and 3D game development.

4. Unity Learn. *The Games Production Cycle.* Smaller studios commonly require team members to perform multiple roles, while larger studios may have specialized roles.

5. Cisco. *Network Administrator.* Network administrators install, maintain, monitor, troubleshoot, and secure organizational networks.

6. AWS. *Establishing Your Cloud Foundation — Define Functions and Responsibilities.* Cloud environments benefit from defined administrative, networking, security, support, and billing responsibilities and strong access controls.

---

# CONCLUSION

Badjao Kiss Game Studios is designed as a fictional 20-person game development startup whose IT infrastructure directly supports its business objectives. The company requires capable development workstations, centralized servers, reliable networking, secure access, version control, backups, and room for expansion.

The proposed infrastructure allows the five-person Game Development/IT team to create games while HR, Finance, and Sales/Publishing operate securely on the same enterprise network.

The final objective is to establish a professional foundation from which Badjao Kiss can develop, test, publish, and maintain original games for its intended 13+ audience.
