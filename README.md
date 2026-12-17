# AIM-enterprise-infrastructure-lab
A collaborative AIM club mentorship project simulating enterprise IT infrastructure using Proxmox, Windows Server, Active Directory, SMB, NFS, and network access management 

# AIM Mentorship Project | Virtualized Enterprise Infrastructure

**Organization:** CSUSB AIM & CISO Club  
**Project:** Mock Infastructure Lab  
**Environment:** Proxmox Virtual Environment  
**Project Type:** Collaborative IT Infrastructure and Cybersecurity Lab

## Project Overview

As part of our CISO Club mentorship program at California State University, San Bernardino, our team was challenged by our lovely mentor to design and develop a virtualized enterprise network using Proxmox for a fictional paper distribution business, gloriously named the **Paper Poop Company**.

The objective of this project was to gain hands-on experience with the technologies, infrastructure, and administrative processes that support an organization's day-to-day business operations.

Rather than exclusively studying cybersecurity from a theoretical perspective, this project allowed us to explore how enterprise systems are deployed, configured, interconnected, and administered.

## Project Scope

Our team was tasked with developing an environment that simulated the foundational IT infrastructure of a small business.

The broader project scope included:

- Virtual machine deployment and administration
- Internal network configuration
- Windows Server administration
- Centralized identity and access management
- Network file-sharing services
- User account creation and permission management
- Organizational website infrastructure
- Database and mail server infrastructure
- Technical documentation and employee onboarding
- Security considerations surrounding enterprise infrastructure

The implementations documented below represent the portions of the environment covered by our available technical documentation.

## Technologies and Tools

| Technology | Purpose |
|---|---|
| Proxmox VE | Virtualization and virtual machine management |
| Windows Server | Enterprise server administration |
| Active Directory Domain Services (AD DS) | Centralized identity and access management |
| SMB | Network file sharing |
| NFS | Network file sharing across compatible systems |
| PowerShell | Windows Server configuration and deployment |
| DNS | Domain name resolution |
| IPv4 | Internal network addressing |
| noVNC | Remote virtual machine console access |
| Windows Server Manager | Installation and administration of server roles |

## Infrastructure Overview

The project utilized a virtualized environment hosted through Proxmox, allowing our team to work with multiple server instances without requiring dedicated physical hardware for each system.

The following represents a simplified conceptual overview of the documented infrastructure.

```text
             Proxmox Virtual Environment
                         |
                 Internal Network
                 192.168.1.0/24
                         |
          +--------------+--------------+
          |                             |
    Server 1                       Server 2
    Windows Server                 Windows Server
          |                             |
    Active Directory               NFS File Sharing
    Domain Configuration           SMB File Sharing
    User Management
    Network File Sharing
          |
    Authorized Network Users
```

This diagram represents the documented services rather than a complete physical or logical network topology.

## Implementation

### 1. Virtualization and Server Administration

Proxmox served as the virtualization platform for our simulated enterprise environment.

Our team utilized its web-based management interface and virtual machine consoles to access and configure Windows Server instances.

Through this process, we gained experience with:

- Navigating a virtualization management platform
- Accessing virtual machines remotely
- Managing multiple server instances
- Installing Windows Server roles and features

### 2. Internal Network Configuration

Static IPv4 addressing was configured as part of the server setup.

| Configuration | Value |
|---|---|
| Network | 192.168.1.0/24 |
| Documented server IP | 192.168.1.23 |
| Subnet mask | 255.255.255.0 |
| Default gateway | 192.168.1.1 |
| Active Directory domain | poop.papercompany |
| NetBIOS domain name | POOP |

This portion of the project reinforced the importance of consistent network addressing, gateway configuration, DNS resolution, and connectivity between enterprise systems.

### 3. Network File Sharing

A major component of the project involved establishing centralized file-sharing services that could be accessed by authorized users and systems within the organization.

#### Network File System (NFS)

Our team installed the Server for NFS role through Windows Server Manager and configured an NFS network share.

The implementation included:

- Installing the required NFS server role
- Creating a centralized folder named `CompanySharing`
- Configuring an NFS share using the quick configuration profile
- Defining access permissions based on IP addresses
- Assigning read and write permissions to an approved network address

This introduced us to host-based access restrictions and the importance of controlling which systems can interact with shared organizational resources.

#### Server Message Block (SMB)

An SMB network share was also configured through Windows Server Manager.

The implementation included:

- Navigating File and Storage Services
- Creating an SMB share using the quick configuration profile
- Selecting the appropriate server
- Creating a share named `SMBShareTest`
- Establishing the share using default permissions for initial testing

Working with both SMB and NFS allowed us to explore different approaches to network file sharing and understand how centralized storage supports business operations.

### 4. Active Directory Domain Services

Active Directory Domain Services was installed as part of establishing centralized identity management within the fictional organization.

The domain configuration utilized the following identifiers:

```text
Domain: poop.papercompany
NetBIOS: POOP
```

Very consistent I might add!

A PowerShell deployment script was documented for configuring the Active Directory forest, including:

- Active Directory database configuration
- Domain and forest functional levels
- DNS installation
- SYSVOL configuration
- Domain controller deployment settings

This portion of the project introduced us to the role Active Directory plays in enterprise environments, particularly in managing identities, authentication, organizational resources, and access permissions.

### 5. User Account and Access Management

A test user account was created and granted access to a network-shared folder.

This provided practical exposure to the relationship between user identities and organizational resources.

Key concepts explored included:

- User account provisioning
- Authentication and authorization
- File-sharing permissions
- Access control
- Centralized identity management
- The principle of least privilege

Although the environment was relatively small, the same foundational concepts are applicable and consistent across larger scales.

### 6. Technical Documentation and Employee Onboarding

Our team also developed internal documentation for the fictional company.

The onboarding documentation was designed to introduce future team members to the environment and provide instructions for accessing and configuring organizational systems.

The documentation included:

- Company information and mission
- Virtual environment access procedures
- Remote server console instructions
- Server role installation procedures
- NFS configuration
- SMB configuration
- Onboarding tasks

This reinforced the importance of maintaining technical documentation that allows other administrators and team members to understand, reproduce, and maintain infrastructure configurations. 
The documentation helped with dividing labor amongst us, on whom wanted to focus on what aspect of the infastructure.

## My Contributions

My primary contributions centered around Windows Server administration, network file sharing, and identity and access management.

My work with my team member Luis included:

- Configuring a Windows Server virtual machine within Proxmox
- Installing server roles and administrative features
- Establishing a network-accessible shared folder
- Configuring static IPv4 network settings
- Creating a test user account
- Assigning access to shared network resources
- Installing Active Directory Domain Services
- Documenting domain deployment configurations
- Maintaining technical notes to support future administration

This experience allowed me to apply concepts previously encountered through my cybersecurity coursework to a more practical enterprise environment.

## Cybersecurity Considerations

Although this project primarily focused on developing foundational IT infrastructure, it also highlighted several important cybersecurity considerations.

| Security Concept | Project Relevance |
|---|---|
| Authentication | Verifying the identity of users accessing organizational systems |
| Authorization | Determining which resources users are permitted to access |
| Least Privilege | Restricting access to necessary organizational resources |
| Attack Surface | Understanding how additional server roles and services introduce potential exposure |
| Access Control | Managing user and host permissions for network shares |
| Configuration Management | Maintaining consistent and documented infrastructure settings |
| Defense in Depth | Understanding how multiple security controls can protect enterprise resources |
| Credential Management | Protecting administrative and user account credentials |

The project demonstrated that effective cybersecurity requires an understanding of the infrastructure being protected.

Before an organization can effectively monitor, secure, or respond to threats within its environment, its security professionals must understand how its systems communicate, how identities are managed, and how resources are accessed.

## Lessons Learned

### Understanding Enterprise Infrastructure

This project helped bridge the gap between theoretical cybersecurity knowledge and practical IT administration.

Configuring services firsthand provided a better understanding of how organizational infrastructure operates and how different technologies depend on one another.

### Identity and Access Management

Working with Active Directory and network file-sharing permissions reinforced the distinction between authentication and authorization.

A user being able to authenticate to a system does not necessarily mean they should have unrestricted access to organizational resources.

### Networking Fundamentals

Configuring static IP addresses and working with network-accessible services demonstrated the importance of network connectivity, addressing, gateways, and DNS.

Incorrect network configurations can prevent otherwise functional services from communicating.

### Infrastructure Security

Installing and configuring server roles highlighted the importance of understanding which services are necessary within an environment.

Every additional service can introduce new administrative responsibilities and potentially expand an organization's attack surface.

### Collaboration and Documentation

Working alongside other mentees reinforced the importance of communication, documenting configurations, and maintaining consistency across a shared technical environment.

In an enterprise setting, infrastructure is rarely managed by a single individual. Clear documentation helps reduce confusion, improve troubleshooting, and maintain operational continuity.

## Future Improvements

Potential improvements to the environment include:

- Disabling unnecessary services and legacy protocols, including SMBv1 if enabled
- Implementing network segmentation using VLANs
- Configuring firewall rules between organizational systems
- Establishing centralized logging and security monitoring
- Integrating a Security Information and Event Management (SIEM) platform
- Monitoring failed authentication attempts and suspicious file access

These improvements would help transition the environment from a functional enterprise infrastructure lab toward a more security-focused enterprise simulation.

## Project Takeaway

One of the most valuable aspects of this mentorship project was gaining exposure to the administrative side of cybersecurity.

Understanding how infrastructure is built, how users interact with organizational resources, and how services are configured provides a stronger foundation for understanding how those systems can be secured.

While the Paper Poop Company may be fictional, the technologies, administrative processes, and security considerations explored throughout this project are directly relevant to real-world enterprise environments.

## Acknowledgments

Special thanks to my AIM mentor, Evan and fellow mentees for their guidance, collaboration, and contributions throughout this project.

## Disclaimer

This project was developed exclusively for educational purposes within a controlled virtualized lab environment. No production systems or real organizational data were involved.
