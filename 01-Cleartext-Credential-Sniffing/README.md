![Banner Cleartext Credential](screenshots/banner-cleartext-credentials.png)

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

![Wireshark from Kali](screenshots/step1-1-wireshark-kali.png)

![Wireshark Main Page](screenshots/step1-2-wireshark-main-page.png)

### 1.2 Perform an HTTP Login
> ⚠️ **Note:** Make sure both the **Kali Linux** VM and the **OWASP BWA** VM are running and connected to the same Host-only network before performing this step.

Open Firefox and navigate to the DVWA login page on OWASP BWA:

```text
http://192.168.140.133/dvwa/login.php
```

Log in with the default credentials (`admin`/`password`)

![DVWA Login Page](screenshots/step1-3-dvwa-login-page.png)

### 1.3 Filter the **HTTP POST** Request

In Wireshark, apply the display filter:

```text
http.request.method == "POST"
```

![HTTP POST Request](screenshots/step1-4-http-post-request.png)

Right-click the request and select **Follow-->HTTP** Stream to view the plaintext username and password.

![Follow HTTP Stream](screenshots/step1-5-follow-http-stream.png)

![Username & Password](screenshots/step1-6-username-password.png)

> **Observation:** The HTTP stream reveals the full request body in cleartext, including the `username`, `password`, and session cookie values. This demonstrates why sensitive login forms must always use HTTPS.

---

## Step 2: Capture **FTP** Login Traffic

> ⚠️ **Note:** Make sure both the **Kali Linux** VM and the **Metasploitable 2** VM are running and connected to the same Host-only network before performing this step.

> ⚠️ **Note:** Make sure Wireshark is already running and capturing on the Host-only interface (`eth1`) **before** you connect to the FTP server.

### 2.1 Connect to the FTP Server

From the Kali terminal:

```bash
ftp 192.168.140.128
```

![FTP Server Command](screenshots/step2-1-ftp-server-command.png)

Log in with `msfadmin`/`msfadmin`.

![FTP Server Login](screenshots/step2-2-ftp-server.png)

### 2.2 Filter **FTP** Traffic

In Wireshark, apply the filter:

```text
ftp
```

![FTP Filter](screenshots/step2-3-ftp-filter.png)

Right-click the request and select **Follow-->TCP Stream** to view the plaintext username and password.

![Follow TCP Stream](screenshots/step2-4-follow-ftp-stream.png)

The username and password will appear in plaintext in the **FTP** `USER` and `PASS` commands.

![User & Password](screenshots/step2-5-user-password.png)

> **Observation:** Both the FTP `USER` and `PASS` commands are visible in cleartext, demonstrating that FTP transmits credentials without encryption.

---

## Step 3: Compare with **HTTPS** Traffic

### 3.1 Perform an **HTTPS** Login

Log in to any **HTTPS** website or an **HTTPS**-enabled application in the lab.

### 3.2 Observe Encrypted Traffic

Apply the filter `tls` in Wireshark. The credentials are encrypted and cannot be read in plaintext.

![HTTPS-TRAFFIC](screenshots/https-traffic.png)

---

## 🔍 Key Findings

<div align="center">

| Protocol | Credentials | Reason |
| :--- | :--- | :--- |
| HTTP | Yes | Transmitted in plaintext |
| FTP | Yes | Transmitted in plaintext |
| HTTPS | No | Encrypted with TLS |

</div>

---

## 🛡️ Detection & Mitigation

- Detection: Monitor for `USER`/`PASS` in **FTP** and `POST` requests containing credentials over **HTTP**.
- Mitigation:
  - Use **HTTPS (TLS)** instead of **HTTP**.
  - Use **SFTP/FTPS** instead of **FTP**.
  - Enforce **HTTPS** with **HSTS**.
  - Use and **IDS/IPS** to alert on cleartext credential transmission.

 
> ⚠️ All tests were performed in an isolated Host-only virtual lab for educational purposes only.
