# Secure Campus Network Design & Implementation

A secure and structured campus network designed and implemented using **Cisco Packet Tracer**. This project focuses on network segmentation, VLAN configuration, inter-VLAN routing, and access control to provide secure communication between different departments of an educational institution.

## 📌 Project Overview

The project demonstrates the design and implementation of a secure campus network infrastructure for an educational institution. The network is divided into multiple departments using VLANs to improve network organization, security, and management.

Access Control Lists (ACLs) are implemented to enforce communication restrictions between departments and protect sensitive administrative and HOD networks.

## 🎯 Project Objectives

- Design a structured campus network infrastructure.
- Implement VLAN-based network segmentation.
- Configure inter-VLAN routing for authorized communication.
- Apply ACLs to restrict unauthorized network access.
- Provide dedicated network segments for administrative and departmental users.
- Improve network security and management.

## 🛠️ Technologies & Tools Used

- Cisco Packet Tracer
- VLAN Configuration
- Inter-VLAN Routing
- Access Control Lists (ACL)
- IP Addressing and Subnetting
- Cisco Router and Switch Configuration

## 🌐 Network Architecture

The network is divided into multiple VLANs to separate administrative, departmental, and HOD networks.

| Department | VLAN ID | Network Address |
|---|---:|---|
| ADMIN | 10 | 192.168.10.0/24 |
| CSE | 20 | 192.168.20.0/24 |
| CSE HOD | 21 | 192.168.21.0/24 |
| EEE | 30 | 192.168.30.0/24 |
| EEE HOD | 31 | 192.168.31.0/24 |
| BBA | 40 | 192.168.40.0/24 |
| BBA HOD | 41 | 192.168.41.0/24 |

## 🔐 Network Security Features

- ADMIN network has full access privileges.
- Each HOD network is restricted to its respective departmental access requirements.
- General users are restricted from accessing ADMIN and HOD networks.
- ACL rules are used to control network traffic.
- VLAN segmentation helps isolate departmental traffic.

## ⚙️ Key Configurations

- VLAN creation and assignment.
- Switch port configuration.
- Trunk port configuration.
- Inter-VLAN routing.
- IP address assignment.
- Access Control List implementation.
- Network connectivity testing.

## 🧪 Testing & Verification

The network configuration is verified through:

- Ping connectivity tests.
- VLAN assignment verification.
- Inter-VLAN communication testing.
- ACL access restriction testing.
- Unauthorized access prevention testing.

## 🚀 How to Run the Project

1. Install Cisco Packet Tracer.
2. Clone or download this repository.
3. Open the `.pkt` project file using Cisco Packet Tracer.
4. Inspect the network topology and device configurations.
5. Test network connectivity using the Command Prompt.
6. Verify VLAN segmentation and ACL security policies.

## 📂 Project Files

- Cisco Packet Tracer simulation file (`.pkt`)
- Network topology and configuration
- Project documentation and screenshots (if included)

## 👨‍💻 Author

**Md. Aminul Haque Khan**

Computer Science & Engineering Student

GitHub: [@mdaminulhaquekhan](https://github.com/mdaminulhaquekhan)

---

⭐ If you find this project useful, feel free to explore the repository.
