## 🖥️ Lab Setup

<div align="center">
  
| Machine | Role | Network Mode | IP Address |
| :--- | :--- | :--- | :--- |
| Kali Linux | Attacker / Analyst | NAT + Host-only | 192.168.140.129 (Host-only) |
| Metasploitable 2 | Vulnerable Target (Linux) | Host-only | 192.168.140.128 |
| Metasploitable 3 | Vulnerable Target (Ubuntu) | Host-only | 192.168.140.130 |
| OWASP BWA | Vulnerable Web Target | Host-only | 192.168.140.133 |

</div>

## Network Topology Diagram

![Network Topology Diagram](Network-Topology-Diagram.png)

> All vulnerable machines are isolated in a **Host-only** network and are used strictly for educational purposes.
