# SOC Investigation Report: Network Traffic Analysis and Threat Investigation

## 1. Executive Summary

This report documents a network traffic analysis and threat investigation conducted within a controlled virtual cybersecurity home lab.

The investigation was performed to examine network communications, understand common network protocols, identify potentially suspicious connection patterns, and demonstrate practical network investigation techniques used by Security Operations Center (SOC) Analysts.

Wireshark was used to capture and inspect network packets, while Nmap was used to perform a controlled port scan against an authorized laboratory system.

The investigation covered DNS, HTTP, HTTPS/TLS, TCP, and ICMP traffic. It also included network endpoint analysis, protocol statistics, and threat-intelligence investigation.

The results and conclusions documented in this report are based on the actual packet captures and observations recorded during the investigation.

## 2. Investigation Details

| Field | Description |
|---|---|
| Investigation Title | Network Traffic Analysis and Threat Investigation |
| Investigation Type | Network Security Investigation |
| Analyst Role | Junior SOC Analyst |
| Environment | Virtual Cybersecurity Home Lab |
| Primary Operating System | Kali Linux |
| Packet Analysis Tool | Wireshark |
| Scanning Tool | Nmap |
| Target Environment | Authorized Lab Systems |
| Investigation Status | Completed / In Progress [Select actual status] |

## 3. Investigation Objectives

The investigation aimed to:

- Capture and examine network traffic.
- Identify network protocols and communication patterns.
- Investigate DNS queries and responses.
- Examine HTTP requests and server responses.
- Investigate HTTPS/TLS encrypted communication.
- Analyze TCP connection establishment.
- Examine ICMP diagnostic traffic.
- Investigate controlled port scanning activity.
- Identify network endpoints and conversations.
- Examine selected network indicators using threat intelligence.
- Document findings and recommend appropriate security measures.

## 4. Investigation Environment

The investigation was performed using a virtual laboratory environment consisting of Kali Linux, Windows 11, Windows Server, Ubuntu, and a Windows host computer.

Kali Linux served as the primary investigation workstation.

Wireshark was used for packet capture and analysis.

Nmap was used to perform controlled port scanning.

The virtual environment provided a controlled setting for generating and examining network traffic.

## 5. Investigation Methodology

The investigation followed a structured process.

### 5.1 Network Configuration

The Kali Linux network interface, assigned IP address, and default gateway were identified.

Connectivity was verified using ICMP ping tests and DNS resolution tests.

### 5.2 Baseline Network Capture

Wireshark was used to capture network traffic generated during the investigation.

The packets were examined to identify source addresses, destination addresses, protocols, and packet information.

### 5.3 DNS Investigation

DNS traffic was filtered and examined to identify domain queries, record types, DNS servers, and returned responses.

### 5.4 HTTP Investigation

HTTP requests and responses were examined to identify host information, request methods, requested resources, and response codes.

### 5.5 HTTPS/TLS Investigation

Encrypted communication was examined to identify available TLS handshake information and understand the limitations of inspecting encrypted application data.

### 5.6 TCP Investigation

TCP packets were examined to understand connection establishment through SYN, SYN-ACK, and ACK messages.

TCP flags and connection information were also investigated.

### 5.7 ICMP Investigation

ICMP packets generated through connectivity testing were captured and analyzed.

Echo Requests and Echo Replies were examined.

### 5.8 Port Scan Investigation

A controlled TCP connect scan was performed using Nmap against an authorized lab system.

Wireshark was used to investigate the resulting network activity.

### 5.9 Threat Intelligence Investigation

Selected network indicators were examined using threat-intelligence resources to identify available reputation and detection information.

### 5.10 Network Statistics

Wireshark's Protocol Hierarchy, Conversations, and Endpoints features were used to analyze the captured traffic.

## 6. Detailed Investigation Findings

### 6.1 Network Traffic Capture

The baseline capture provided visibility into network communication generated during the investigation.

Source and destination addresses, protocol information, packet lengths, and packet details were examined.

**Finding:** [Insert the number of captured packets, protocols, and relevant observations.]

### 6.2 DNS Investigation

DNS queries and responses were examined to understand domain name resolution.

**Finding:** [Insert the actual queried domains, DNS server, query types, and response information.]

**Security Assessment:** [Explain whether the observed DNS activity appeared consistent with the expected test activity or required additional investigation.]

### 6.3 HTTP Investigation

HTTP requests and responses were examined to identify the requested host, HTTP method, URI, and server response.

**Finding:** [Insert the actual request method, host, URI, and response code.]

**Security Assessment:** The investigation demonstrated the visibility of application-layer information in unencrypted HTTP traffic.

### 6.4 HTTPS/TLS Investigation

TLS communication was examined to identify available handshake metadata and understand encrypted network communication.

**Finding:** [Insert the observed TLS version, handshake messages, and available metadata.]

**Security Assessment:** Encrypted application data was not directly readable from the normal packet capture. Available connection metadata remained useful for investigation.

### 6.5 TCP Investigation

TCP packets were examined to understand connection establishment and the use of TCP control flags.

**Finding:** [Insert whether SYN, SYN-ACK, and ACK packets were observed, together with the relevant addresses and ports.]

**Security Assessment:** TCP connection behavior provides useful evidence for investigating connection attempts and unusual network communication.

### 6.6 ICMP Investigation

ICMP Echo Requests and Echo Replies were examined during connectivity testing.

**Finding:** [Insert the actual request and reply counts, source, destination, and packet loss.]

**Security Assessment:** The observed ICMP communication provided information about network reachability during the test.

### 6.7 Port Scan Investigation

A controlled Nmap scan was performed against an authorized laboratory system.

**Finding:** [Insert the actual Nmap scan results and Wireshark packet observations.]

**Security Assessment:** Port scanning can be associated with reconnaissance activity. The scan results must be evaluated in context, and scanning alone does not establish system compromise.

### 6.8 Threat Intelligence Investigation

Selected network indicators were examined using threat-intelligence resources.

**Finding:** [Insert the actual IP address or domain and the intelligence result.]

**Security Assessment:** [Insert whether the indicator was identified as suspicious, known malicious, or inconclusive based on the actual evidence.]

### 6.9 Network Statistics

Wireshark statistical features were used to examine protocols, conversations, and endpoints.

**Finding:** [Insert the most prominent protocols, communicating endpoints, and relevant traffic statistics.]

**Security Assessment:** The statistical analysis provided additional context about the communication patterns observed during the investigation.

## 7. Indicators of Interest

The following table summarizes indicators identified during the investigation.

| Indicator | Type | Observation | Assessment |
|---|---|---|---|
| [Actual IP] | IP Address | [Observation] | [Assessment] |
| [Actual domain] | Domain | [Observation] | [Assessment] |
| [Actual port] | TCP Port | [Observation] | [Assessment] |

Only include indicators that were actually observed and investigated.

## 8. Overall Security Assessment

The investigation examined multiple network protocols and communication patterns within a controlled laboratory environment.

The analysis demonstrated how packet capture and protocol inspection can support the investigation of network activity.

Any suspicious activity identified during the investigation should be evaluated using supporting evidence, including packet details, endpoint information, network logs, and threat-intelligence results.

A normal network observation should not be classified as malicious without supporting evidence.

## 9. Recommendations

Based on the investigation, the following security recommendations are appropriate:

1. Maintain continuous visibility into network communication.
2. Monitor DNS requests for suspicious or unexpected domains.
3. Investigate unusual outbound connections.
4. Monitor repeated connection attempts across multiple ports.
5. Restrict unnecessary services and exposed network ports.
6. Maintain appropriate firewall policies.
7. Use trusted threat-intelligence resources to investigate suspicious indicators.
8. Correlate network activity with endpoint and security event logs.
9. Investigate unusual traffic patterns using packet-level evidence.
10. Maintain an accurate record of network investigation findings.

## 10. Limitations

This investigation was conducted within a controlled virtual home lab.

The results represent the traffic generated and captured during the exercises.

The investigation did not represent a full enterprise network monitoring deployment.

Encrypted HTTPS application content was not decrypted, and threat-intelligence results were limited to the information available during the investigation.

These limitations should be considered when interpreting the results.

## 11. Evidence and Supporting Documentation

Supporting evidence is available in the project repository.

The evidence includes:

- Kali Linux network configuration.
- Baseline packet capture.
- DNS query analysis.
- HTTP request and response analysis.
- HTTPS/TLS investigation.
- TCP handshake analysis.
- ICMP packet analysis.
- Nmap scan results.
- Wireshark port scan analysis.
- Threat-intelligence investigation.
- Wireshark statistical analysis.

## 12. Lessons Learned

The investigation provided practical experience in network packet capture, protocol analysis, network reconnaissance investigation, and threat-intelligence research.

It strengthened my understanding of how SOC Analysts use network evidence to identify suspicious activity and support incident investigations.

## 13. Final Conclusion

The Network Traffic Analysis and Threat Investigation project provided practical experience investigating network communications using Wireshark and Nmap.

The project demonstrated the importance of understanding network protocols, examining packet-level evidence, identifying communication patterns, and evaluating potential security indicators.

The knowledge and skills developed through this exercise contribute to my preparation for an entry-level Security Operations Center Analyst position.

All testing was performed within an authorized virtual home lab environment.
