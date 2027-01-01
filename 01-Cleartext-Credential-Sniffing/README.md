# Cleartext Credential Sniffing (HTTP & FTP)

## 🎯 Objective

Demonstrate how credentials transmitted over unencrypted protocols (HTTP and FTP) can be captured and analyzed using Wireshark, and contrast this with encrypted HTTPS traffic.

## 🖥️ Lab Environment

<div align="center">

| Machine | Role | IP Address |
| :--- | :--- | :--- |
| Kali Linux | Attacker / Analyst | 192.168.140.129 |
| OWASP BWA | HTTP Target | 192.168.140.133 |
| Metasploitable 2 | FTP Target | 192.168.140.128 |

</div>

---

## Step 1: Capture HTTP Login Traffic

### 1.1 Start Wireshark
On Kali Linux, start Wireshark and select the **Host-only** interface (`eth1`).

### 1.2 Perform an HTTP Login
Open Firefox and navigate to the DVWA login page on OWASP BWA:

```text
http://192.168.140.133/dvwa/login.php
```

Log in with the default credentials (`admin`/`password`)

### 1.3 Filter the **HTTP POST** Request

In Wireshark, apply the display filter:

```text
http.request.method == "POST"
```

Right-click the request and select **Follow-->HTTP** Stream to view the plaintext username and password.

