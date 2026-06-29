# ElavatesLabs-Network-Reconnaissance
# 🛡️ Local Subnet Discovery & Network Exposure Analysis
> **Assignment:** Task 1 - Network Port Scanning | Elevate Labs Cybersecurity Internship

---

## 📊 Project Overview
This repository documents a local network reconnaissance exercise focused on mapping active nodes, identifying exposed transport-layer ports, and evaluating network services using Nmap.

### Target Environment Profile
| Parameter | Configuration Details |
| :--- | :--- |
| **Operating System** | Kali Linux (Virtual Development Lab) |
| **Testing Utility** | Network Mapper (Nmap Engine v7.99) |
| **Assigned Subnet Target** | 10.0.2.x/24 (Internal Subnet Layer) |

---

## 🏗️ Technical Workflow

### Phase 1: Subnet Identification
The active local network interface layout was evaluated using the system core utility:
```bash
ip a
