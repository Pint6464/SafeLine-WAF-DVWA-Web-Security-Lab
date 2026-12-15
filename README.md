# 🛡️ SafeLine WAF + DVWA Web Application Security Lab

![WAF](https://img.shields.io/badge/WAF-SafeLine-blue)
![Application](https://img.shields.io/badge/Application-DVWA-orange)
![Firewall](https://img.shields.io/badge/Firewall-pfSense-red)
![OS](https://img.shields.io/badge/Server-Ubuntu-green)
![Status](https://img.shields.io/badge/Project-Completed-success)

---

## 📌 Overview

This project demonstrates the deployment of a Web Application Firewall (WAF) using **SafeLine** to protect a deliberately vulnerable web application (**DVWA**) from simulated web attacks launched from a **Kali Linux attacker machine**.

The lab was built in an isolated VirtualBox environment and segmented using pfSense to safely perform web application security testing. SafeLine was configured as a reverse proxy in front of DVWA to inspect, monitor, and analyze incoming requests before they reached the target application.

To validate the deployment, SQL Injection attacks and HTTP Flood scenarios were performed from Kali Linux against DVWA while SafeLine monitored and generated security events based on malicious activity.

Through this project, I gained hands-on experience with:

- Web Application Firewall (WAF) Deployment
- Reverse Proxy Configuration
- HTTPS Implementation
- SSL/TLS Certificate Management
- SQL Injection Detection & Analysis
- HTTP Flood Protection
- Attack Monitoring & Event Investigation
- Network Segmentation using pfSense
- Secure Lab Design using VirtualBox

---

## 🏗️ Lab Architecture

```text
                    Internet
                        |
                     pfSense
        WAN: 10.0.2.15    LAN: 192.168.1.1
                        |
                -----------------
                |   LAB-NET     |
                -----------------
                        |
       ------------------------------------
       |                                  |
       |                                  |
 Kali Linux                        Ubuntu Server
192.168.1.103                      192.168.1.104
 (Attacker)                             |
                                        |
                                 SafeLine WAF
                                        |
                              Apache + PHP + MySQL
                                        |
                                       DVWA
```

---

## 🔌 Network Configuration

| Component | IP Address | Purpose |
|------------|------------|----------|
| pfSense | 192.168.1.1 | Firewall & Network Segmentation |
| Kali Linux | 192.168.1.103 | Attacker Machine |
| Ubuntu Server | 192.168.1.104 | SafeLine & DVWA Hosting |

---

## 🚀 Features Implemented

- ✅ Built an isolated cybersecurity lab using VirtualBox
- ✅ Configured pfSense for network segmentation
- ✅ Installed Apache, PHP, and MySQL on Ubuntu Server
- ✅ Deployed DVWA as a vulnerable web application
- ✅ Configured SafeLine WAF as a Reverse Proxy
- ✅ Generated SSL/TLS certificates using OpenSSL
- ✅ Enabled HTTPS access through SafeLine
- ✅ Created a custom hostname for application access
- ✅ Mapped backend access to a user-friendly domain
- ✅ Simulated SQL Injection attacks from Kali Linux
- ✅ Detected malicious requests using SafeLine
- ✅ Configured HTTP Flood Protection
- ✅ Monitored attack events through the SafeLine Dashboard

---

## 🌐 Custom Domain Configuration

Initially, DVWA was accessible through the backend server IP address:

```text
http://192.168.1.104:8080/DVWA/
```

To simulate a production-style deployment, a custom hostname was configured:

```text
www.webserver.theweb
```

This allowed the application to be accessed through a domain name instead of a direct IP address.

---

## 🌐 Application Workflow

All traffic passes through SafeLine before reaching DVWA.

```text
Kali Linux
      |
      |
      v
www.webserver.theweb
      |
      |
      v
SafeLine WAF
      |
      |
      v
Apache Web Server
192.168.1.104:8080
      |
      |
      v
DVWA
```

---

## 🔐 HTTPS Implementation

To secure communication between clients and the web application, SSL/TLS certificates were generated using OpenSSL and configured within SafeLine WAF.

Implemented:

- Private Key Generation
- Certificate Signing Request (CSR) Creation
- Public Certificate Generation
- HTTPS Configuration in SafeLine
- TLS Termination Through SafeLine

Workflow:

```text
Generate Private Key
          |
          v
Generate CSR
          |
          v
Generate Certificate
          |
          v
Import Into SafeLine
          |
          v
Enable HTTPS Access
```

---

## 🧪 SQL Injection Detection

To validate SafeLine's detection capabilities, SQL Injection attacks were launched from Kali Linux against DVWA.

### Payload Used

```sql
' OR '1'='1
```

### Detection Workflow

```text
Kali Linux
(Attacker)
      |
      |
      v

SQL Injection Payload

      |
      |
      v

SafeLine WAF

      |
      |
      v

SQL Injection Detected

      |
      |
      v

Security Event Generated
```

### Result

- ✅ SQL Injection attack detected
- ✅ Source IP identified
- ✅ Attack event generated
- ✅ Request logged for analysis
- ✅ Traffic inspected before reaching DVWA

---

## ⚡ HTTP Flood Protection

HTTP Flood protection was configured to mitigate excessive requests from a single source.

### Configuration

```text
Requests Allowed : 3

Time Window      : 10 Seconds

Action           : Block

Block Duration   : 5 Minutes
```

### Workflow

```text
Client
   |
   | Request #1
   | Request #2
   | Request #3
   | Request #4
   |
   v

SafeLine WAF

      |
      |
      v

Rate Limit Triggered

      |
      |
      v

IP Blocked For 5 Minutes
```

---

## 📊 Monitoring & Analytics

SafeLine Dashboard was used to monitor:

- Attack Events
- Client Activity
- Web Traffic Statistics
- Request Analytics
- Application Activity
- Security Alerts

---

---

## 🎯 Skills Demonstrated

- Web Application Security
- Web Application Firewall (WAF) Administration
- Reverse Proxy Configuration
- HTTPS Deployment
- SSL/TLS Certificate Management
- OpenSSL Certificate Generation
- Custom Domain Configuration
- Network Segmentation using pfSense
- SQL Injection Detection & Analysis
- HTTP Flood Protection
- Security Monitoring
- Linux Administration
- Virtualization with VirtualBox
- Security Lab Design

---

## ✅ Conclusion

This project successfully demonstrates the deployment and validation of a Web Application Firewall using SafeLine WAF to protect a vulnerable web application from simulated attacks originating from a Kali Linux attacker machine.

By implementing reverse proxy functionality, HTTPS, SQL Injection detection, HTTP Flood protection, custom hostname configuration, and security monitoring, I gained practical experience in defensive web security within an isolated lab environment.

The project highlights hands-on skills in WAF administration, network segmentation, attack analysis, Linux administration, and web application security monitoring.
