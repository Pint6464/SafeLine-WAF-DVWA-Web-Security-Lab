# 🛡️ SafeLine WAF + DVWA Web Application Security Lab

![WAF](https://img.shields.io/badge/WAF-SafeLine-blue)
![DVWA](https://img.shields.io/badge/Application-DVWA-orange)
![Ubuntu](https://img.shields.io/badge/Server-Ubuntu-green)
![pfSense](https://img.shields.io/badge/Firewall-pfSense-red)
![Status](https://img.shields.io/badge/Project-Completed-success)

---

## 📌 Overview

This project demonstrates the deployment of a **Web Application Firewall (WAF)** using **SafeLine** to protect a deliberately vulnerable web application (**DVWA**) within an isolated cybersecurity lab environment.

The objective was to gain hands-on experience with:

- Reverse Proxy Deployment
- HTTPS Configuration
- SSL/TLS Certificate Management
- SQL Injection Detection
- HTTP Flood Protection
- Attack Monitoring & Analysis
- Network Segmentation using pfSense

By building this lab, I demonstrated my ability to configure, secure, monitor, and test web applications using real-world defensive security technologies.

---

## 🏗️ Lab Architecture

The lab was built using VirtualBox and segmented through pfSense to safely perform security testing.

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
        --------------------------------
        |                              |
        |                              |
 Kali Linux                    Ubuntu Server
192.168.1.103                  192.168.1.104
 (Attacker)                         |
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
| Kali Linux | 192.168.1.103 | Security Testing Machine |
| Ubuntu Server | 192.168.1.104 | SafeLine WAF & DVWA Hosting |

---

## 🚀 Features Implemented

- ✅ Configured pfSense for network segmentation
- ✅ Deployed SafeLine WAF as a Reverse Proxy
- ✅ Installed Apache, PHP, and MySQL
- ✅ Deployed DVWA on Ubuntu Server
- ✅ Generated SSL/TLS certificates using OpenSSL
- ✅ Configured HTTPS access through SafeLine
- ✅ Configured custom application domain
- ✅ Detected SQL Injection attacks
- ✅ Configured HTTP Flood rate limiting
- ✅ Monitored attack events using the SafeLine Dashboard

---

## 🌐 Reverse Proxy Workflow

All traffic is routed through SafeLine before reaching DVWA.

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
Apache Server
192.168.1.104:8080
      |
      |
      v
     DVWA
```

---

## 🔐 HTTPS Configuration

To secure communication between clients and the web application, SSL/TLS certificates were generated using OpenSSL and configured within SafeLine.

Implemented:

- Private Key Generation
- Certificate Signing Request (CSR) Creation
- Public Certificate Generation
- HTTPS Configuration
- TLS Termination Through SafeLine

```text
Generate Private Key
          |
          v
Generate CSR
          |
          v
Generate Public Certificate
          |
          v
Import Certificate Into SafeLine
          |
          v
Enable HTTPS Access
```

---

## 🧪 SQL Injection Detection

To validate SafeLine's detection capabilities, SQL Injection attacks were performed against DVWA.

### Payload Used

```sql
' OR '1'='1
```

### Detection Workflow

```text
Kali Linux
192.168.1.103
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

Attack Event Generated
```

### Result

- ✅ SQL Injection successfully detected
- ✅ Source IP identified
- ✅ Attack event generated
- ✅ Request logged for analysis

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

- Web Traffic Statistics
- Request Analytics
- Attack Events
- Client Activity
- Security Alerts
- Application Usage

## 🎯 Skills Demonstrated

- Web Application Security
- Web Application Firewall (WAF) Administration
- Reverse Proxyent
- OpenSSL Certificate Management
- Network Segmentation
- SQL Injection Detection & Analysis
- Traffic Monitoring
- Security Event Investigation
- HTTP Flood Protection
- Linux Administration
- Virtualization & Lab Development

---

## ✅ Conclusion

This project successfully demonstrates the deployment and validation of a Web Application Firewall using SafeLine WAF to protect a vulnerable web application.

Through the implementation of HTTPS, reverse proxy architecture, SQL Injection detection, HTTP Flood protection, and attack monitoring, I gained practical experience in web application security while building an isolated and secure testing environment.

The project highlights hands-on skills in WAF administration, security monitoring, Linux system administration, and defensive security operations.
