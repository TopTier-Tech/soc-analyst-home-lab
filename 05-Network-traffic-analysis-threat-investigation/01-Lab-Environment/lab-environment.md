# Lab Environment and Network Configuration

## 1. Overview

This document describes the virtual laboratory environment used for the Network Traffic Analysis and Threat Investigation project.

The laboratory was designed to provide a controlled environment for generating, capturing, and investigating network traffic using different operating systems.

## 2. Virtual Lab Components

The following systems were available during the investigation:

| System | Operating Environment | Role |
|---|---|---|
| Kali Linux | Linux VM | Primary investigation workstation |
| Windows 11 | Windows VM | Test endpoint |
| Windows Host | Physical computer | Documentation and secondary analysis |
| VirtualBox | Virtualization platform | Lab infrastructure |

## 3. Primary Investigation Workstation

Kali Linux was selected as the primary investigation workstation because it provides access to cybersecurity tools used for network analysis and security investigations.

The following tools were used:

- Wireshark for packet capture and analysis.
- Nmap for controlled network scanning.
- dig and nslookup for DNS investigation.
- curl for generating HTTP and HTTPS traffic.
- ping for network connectivity testing.

## 4. Network Interface Identification

The Kali Linux network interface was identified using:

```bash
ip -br addr
```

The routing configuration was examined using:

```bash
ip route
```

### Recorded Network Information

| Configuration | Actual Value |
|---|---|
| Kali Interface | [Insert interface name] |
| Kali IPv4 Address | [Insert actual IP] |
| Network Subnet | [Insert subnet] |
| Default Gateway | [Insert gateway] |

## 5. Connectivity Verification

Network connectivity was tested using:

```bash
ping -c 4 8.8.8.8
```

DNS resolution was tested using:

```bash
ping -c 4 google.com
```

The tests were performed to establish whether the Kali workstation could communicate with an external IP address and resolve domain names.

### Results

[Insert your actual ping results.]

## 6. Network Configuration Analysis

The network configuration was examined to identify the active network interface, assigned IP address, and default gateway.

The default gateway provides a route for traffic destined for networks outside the local subnet.

Understanding these settings was necessary before beginning packet capture and network investigation.

## 7. Evidence

- Screenshot 01: Kali Linux network configuration.
- Screenshot 02: Network connectivity test.

## 8. Conclusion

The laboratory environment provided a controlled platform for performing network traffic analysis.

Kali Linux served as the primary investigation workstation, while the other virtual machines provided additional endpoints for network testing and traffic generation.

The network configuration and connectivity checks established the initial conditions for the investigation.
