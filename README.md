![Banner Network Traffic Analysis](assets/banner-network-traffic-analysis-lab.png)

<h1 align="center">Network Traffic Analysis & Attack Detection Lab</h1>

A practical cybersecurity project focused on capturing, analyzing, and detecting common network attacks using **Wireshark** in a controlled **VMware Workstation Pro** home lab.

## 🎯 Objective

This repository documents hands-on scenarios for identifying malicious or suspicious traffic from normal traffic. It is designed to demonstrate the skills required for a **SOC Analyst / Network Security** role.

## 🖥️ Lab Environment

<div align="center">
  
| Machine | Role | Network Mode | IP Address |
| :--- | :--- | :--- | :--- |
| Kali Linux | Attacker / Analyst | NAT + Host-only | 192.168.140.129 (Host-only) |
| Metasploitable 2 | Vulnerable Target (Linux) | Host-only | 192.168.140.128 |
| Metasploitable 3 | Vulnerable Target (Ubuntu) | Host-only | 192.168.140.130 |
| OWASP BWA | Vulnerable Web Target | Host-only | 192.168.140.133 |

</div>

<div align="center">
  
> All vulnerable machines are isolated in a **Host-only** network and are used strictly for educational purposes.

</div>

![Network Topology](00-Lab-Setup/Network-Topology-Diagram.png)

## 📚 Lab Scenarios

1. [Cleartext Credential Sniffing (HTTP & FTP)](./01-Cleartext-Credential-Sniffing/README.md)
2. [Nmap Port Scan Detection](./02-Nmap-Port-Scan-Detection/README.md)
3. [ARP Spoofing / MITM Attack Analysis](./03-ARP-Spoofing-MITM/README.md)
4. [HTTP Object Extraction](./04-HTTP-Object-Extraction/README.md)

## 🔍 Key Wireshark Display Filters

| Purpose | Filter |
| :--- | :--- |
| HTTP POST requests | `http.request.method == "POST"` |
| FTP traffic | `ftp` |
| SYN scan detection | `tcp.flags.syn == 1 and tcp.flags.ack == 0` |
| RST responses | `tcp.flags.reset == 1` |
| ARP traffic | `arp` |

## 🛡️ Detection & Mitigation Summary

- Use **HTTPS/TLS** and **FTPS/SFTP** instead of cleartext protocols.
- Monitor for rapid SYN packets and RST responses to detect port scanning.
- Enable **Dynamic ARP Inspection (DAI)** to prevent ARP spoofing.
- Use an **IDS/IPS** (e.g., Snort, Suricata) for signature-based detection.

---

> ⚠️ **Disclaimer:** All attacks and analyses in this repository were performed in an isolated virtual lab for educational purposes only.
