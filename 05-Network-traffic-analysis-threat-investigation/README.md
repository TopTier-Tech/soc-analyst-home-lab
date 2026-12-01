
# Network Traffic Analysis and Threat Investigation

## 1. Project Overview

Network Traffic Analysis and Threat Investigation is a practical cybersecurity project designed to demonstrate how a Security Operations Center (SOC) Analyst captures, monitors, analyzes, and investigates network communications to identify potentially suspicious activities.

The project was conducted in a controlled virtual home lab environment using Kali Linux, Wireshark, Nmap, and Windows 11.

The investigation focused on understanding network protocols, examining packet-level communication, identifying network endpoints, investigating connection attempts, and analyzing potential indicators of compromise (IOCs).

The project simulates the responsibilities of a Junior SOC Analyst investigating network activities to determine whether observed communication represents normal behavior, suspicious activity, or a potential security concern.

## 2. Project Objectives

The primary objectives were to:

- Capture live network traffic using Wireshark.
- Identify source and destination IP addresses.
- Understand how devices communicate across networks.
- Investigate DNS queries and responses.
- Analyze HTTP requests and responses.
- Examine HTTPS and TLS encrypted communications.
- Understand TCP three-way handshakes.
- Investigate ICMP packets.
- Perform controlled network port scanning using Nmap.
- Identify potentially suspicious network connections.
- Investigate selected network indicators using threat intelligence.
- Analyze network protocols, conversations, and endpoints.
- Document investigation findings and recommend security improvements.

## 3. Lab Environment

The investigation was performed using the following environment:

| Component | Purpose |
|---|---|
| Kali Linux | Primary investigation workstation |
| Wireshark | Network packet capture and analysis |
| Nmap | Controlled port scanning |
| Windows 11 Virtual Machine | Test endpoint and network traffic generation |
| Windows Host | GitHub documentation and secondary analysis |
| Oracle VirtualBox | Virtual laboratory environment |

## 4. Tools and Technologies

- Kali Linux
- Wireshark
- Nmap
- TCPDump
- nslookup
- dig
- curl
- VirusTotal
- VirtualBox
- Windows 11

## 5. Investigation Scope

The investigation covered the following network activities:

### 5.1 Network Traffic Capture

Captured network packets and examined the communication between network devices, including source addresses, destination addresses, protocols, and packet information.

### 5.2 DNS Investigation

Examined DNS queries and responses to understand how domain names are resolved into IP addresses.

### 5.3 HTTP Investigation

Analyzed HTTP requests and responses, including request methods, host information, and server response details.

### 5.4 HTTPS/TLS Investigation

Examined encrypted network communication and investigated available TLS handshake metadata.

### 5.5 TCP Investigation

Analyzed TCP connections and examined the SYN, SYN-ACK, and ACK packets involved in establishing reliable network connections.

### 5.6 ICMP Investigation

Captured and analyzed ICMP Echo Requests and Echo Replies generated during connectivity testing.

### 5.7 Port Scan Investigation

Performed a controlled Nmap scan against an authorized lab system to identify open, closed, and filtered ports.

### 5.8 Network Threat Intelligence

Investigated selected network indicators to determine whether available threat-intelligence information suggested malicious or suspicious activity.

### 5.9 Wireshark Statistics

Examined protocol hierarchy, network conversations, and endpoints to understand communication patterns within the captured traffic.

## 6. Investigation Methodology

The investigation followed these stages:

1. Identified the Kali Linux network interface and IP configuration.
2. Verified network connectivity.
3. Captured baseline network traffic using Wireshark.
4. Saved packet captures for further analysis.
5. Filtered and investigated DNS traffic.
6. Examined HTTP and HTTPS communications.
7. Analyzed TCP and ICMP packets.
8. Conducted an authorized controlled port scan using Nmap.
9. Examined network indicators using threat intelligence.
10. Reviewed Wireshark traffic statistics.
11. Documented evidence, findings, and security recommendations.

## 7. Investigation Findings

The detailed technical findings are documented in the individual investigation folders.

The investigation examined:

- DNS query and response behavior.
- HTTP request and response communication.
- HTTPS/TLS encryption and handshake metadata.
- TCP connection establishment and packet flags.
- ICMP connectivity testing.
- Port scanning behavior.
- Network endpoint communication.
- Available threat-intelligence information.

All findings are based on the actual traffic captured and analyzed during the investigation.

## 8. Evidence and Screenshots

Screenshots documenting the investigation are available in the `12-Screenshots` directory.

The evidence includes:

- Kali Linux network configuration.
- Network connectivity testing.
- Live Wireshark packet capture.
- DNS investigation.
- DNS command-line analysis.
- HTTP request analysis.
- HTTP stream analysis.
- TCP three-way handshake.
- TLS/HTTPS investigation.
- ICMP packet investigation.
- Nmap port scan results.
- Wireshark port scan analysis.

## 9. Security Recommendations

Based on the investigation methodology and the network security concepts examined, the following recommendations are relevant:

1. Monitor unusual outbound network connections.
2. Investigate unexpected DNS requests and suspicious domains.
3. Monitor repeated connection attempts to multiple ports.
4. Maintain network visibility through packet capture and network monitoring tools.
5. Investigate suspicious IP addresses and domains using trusted threat-intelligence sources.
6. Maintain appropriate firewall rules.
7. Use network segmentation to reduce unnecessary communication between systems.
8. Correlate network evidence with endpoint and security logs.
9. Investigate unusual traffic patterns before determining whether an incident has occurred.
10. Maintain documented incident investigation procedures.

## 10. Skills Demonstrated

- Network traffic analysis.
- Packet capture and inspection.
- DNS investigation.
- HTTP and HTTPS analysis.
- TLS metadata investigation.
- TCP protocol analysis.
- ICMP investigation.
- Nmap port scanning.
- Network endpoint identification.
- Threat intelligence investigation.
- Indicator of Compromise analysis.
- Cybersecurity evidence documentation.
- Security investigation reporting.

## 11. Learning Outcomes

Through this project, I gained practical experience understanding how network devices communicate, how network protocols operate, and how packet-level evidence can be used to investigate suspicious activities.

I also developed practical skills using Wireshark to filter packets, examine protocol details, analyze communication patterns, and investigate network connections.

The project strengthened my understanding of the role network visibility and traffic analysis play in identifying potential cybersecurity threats.

## 12. Conclusion

This project provided hands-on experience performing network traffic analysis and threat investigation within an authorized virtual laboratory environment.

The investigation demonstrated how network packets can be captured and examined to understand communication between devices, investigate network protocols, identify unusual connections, and support cybersecurity incident investigations.

The knowledge and practical experience gained from this project contribute to my development toward a Junior SOC Analyst role.

All testing was conducted within an authorized home lab environment.
