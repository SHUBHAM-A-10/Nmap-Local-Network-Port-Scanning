# Nmap-Local-Network-Port-Scanning
# 🔐 Local Network Port Scanning Using Nmap

## 📌 Project Overview

This project focuses on local network discovery and TCP port scanning using **Nmap (Network Mapper)** on a Windows system. The objective is to identify reachable hosts, detect open ports, analyze network services, and understand potential security risks associated with exposed ports.

This project was performed as part of a **Cybersecurity Internship – Task 1** to gain practical experience in network reconnaissance and basic security assessment.

## 🎯 Objectives

- Identify active devices on a local network.
- Understand IP addressing and subnetting.
- Perform network discovery using Nmap.
- Conduct TCP SYN port scanning.
- Identify open TCP ports and associated services.
- Analyze potential security risks.
- Document scan results for security analysis.

## 🛠️ Tools & Technologies

| Tool | Description |
|---|---|
| Nmap | Network discovery and port scanning |
| Windows Command Prompt | Command-line interface |
| Windows 10/11 | Operating system |
| TCP/IP | Network communication protocol |

## 🌐 Network Configuration

Network configuration was obtained using the `ipconfig` command.

| Parameter | Value |
|---|---|
| Network Interface | Wi-Fi |
| IPv4 Address | 10.126.225.202 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 10.126.225.71 |
| Network Address | 10.126.225.0 |
| Broadcast Address | 10.126.225.255 |
| CIDR | /24 |
| Usable Host Range | 10.126.225.1 – 10.126.225.254 |

## ⚙️ Project Implementation

### 1. Network Configuration

```cmd
ipconfig
```

Used to identify the system's IPv4 address, subnet mask, and default gateway.

### 2. Network Discovery

```cmd
nmap -sn 10.126.225.0/24
```

Identifies reachable hosts within the local network without performing a port scan.

### 3. Save Network Discovery Results

```cmd
nmap -sn 10.126.225.0/24 -oN discovery.txt
```

Saves host discovery results to a text file.

### 4. TCP SYN Port Scanning

```cmd
nmap -sS 10.126.225.202
```

Performs a TCP SYN scan on the local Windows laptop to identify open, closed, or filtered TCP ports.

### 5. Save Port Scanning Results

```cmd
nmap -sS 10.126.225.202 -oN port-scan.txt
```

Saves the port scanning output to a text file for documentation and analysis.

## 📊 Port Scanning Results

The following ports were identified in the previously supplied scan output. These results are provisional and should be verified against the current IP address.

| Port | Service | Description |
|---|---|---|
| 135 | MSRPC | Windows Remote Procedure Call |
| 139 | NetBIOS-SSN | NetBIOS Session Service |
| 445 | Microsoft-DS / SMB | Windows File Sharing |
| 2869 | ICSLAP | Windows-related networking service |
| 3306 | MySQL | MySQL Database Service |
| 5432 | PostgreSQL | PostgreSQL Database Service |
| 8000 | HTTP-alt | Alternative HTTP Service |
| 8089 | Unknown | Unidentified Service |

**Note:** Nmap reported 992 closed TCP ports among the default 1,000 scanned ports in the earlier scan.

## 🔍 Security Analysis

### Potential Risks

- **Port 135:** Exposure of Windows RPC services.
- **Port 139:** Possible NetBIOS and legacy file-sharing exposure.
- **Port 445:** Potential SMB security risks.
- **Port 2869:** Unnecessary Windows networking service exposure.
- **Port 3306:** Unauthorized MySQL database access.
- **Port 5432:** Unauthorized PostgreSQL database access.
- **Port 8000:** Potentially insecure web application exposure.
- **Port 8089:** Unknown service requiring investigation.

### Security Recommendations

- Enable and configure Windows Defender Firewall.
- Disable unnecessary network services.
- Restrict database access to trusted systems.
- Investigate unknown listening ports.
- Use strong authentication mechanisms.
- Keep Windows and applications updated.
- Follow the principle of least privilege.
- Perform regular authorized security assessments.

## 📚 Learning Outcomes

- Practical understanding of network reconnaissance.
- Knowledge of IPv4 addressing and subnetting.
- Experience using Nmap for host discovery.
- Understanding of TCP SYN scanning.
- Identification of common network ports and services.
- Basic network security risk assessment.
- Hands-on experience with cybersecurity command-line tools.

## 📁 Project Structure

```text
Local-Network-Port-Scanning/
│
├── README.md
├── discovery.txt
├── port-scan.txt
└── screenshots/
    ├── ipconfig.png
    ├── network-discovery.png
    └── port-scan.png
```

## 🏁 Conclusion

This project provided hands-on experience in network discovery and TCP port scanning using Nmap. It helped develop a fundamental understanding of network services, open ports, and potential security risks.

The project strengthened my practical knowledge of network reconnaissance and basic cybersecurity assessment techniques.

## ⚠️ Disclaimer

This project was conducted for educational and cybersecurity training purposes. Network scanning should only be performed on systems and networks that you own or have explicit authorization to assess.

## 👨‍💻 Author

**Shubham Awati**

Cybersecurity Enthusiast | Aspiring SOC Analyst | Network Security Learner
