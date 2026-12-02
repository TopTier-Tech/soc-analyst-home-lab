# Wireshark Network Statistics Analysis

## 1. Investigation Objective

The objective of this investigation was to examine network traffic statistics using Wireshark's built-in statistical features.

The investigation focused on identifying protocols present in the capture, examining communication between network devices, and identifying endpoints involved in the captured traffic.

## 2. Protocol Hierarchy Analysis

Wireshark provides a Protocol Hierarchy feature that displays the protocols identified within a packet capture.

The feature was accessed through:

Statistics → Protocol Hierarchy

The protocol hierarchy provides information about the protocols present in the capture and their relative contribution to the captured traffic.

Examples of protocols that may appear include:

- Ethernet.
- IPv4.
- IPv6.
- TCP.
- UDP.
- DNS.
- TLS.
- ICMP.

### Why Protocol Hierarchy Matters

Protocol hierarchy analysis helps security analysts understand the types of communication occurring within a network.

It can help identify dominant protocols, unexpected protocols, and traffic that may require further investigation.

### Findings

The following protocols were observed:

[Insert the actual protocols displayed in your Protocol Hierarchy window.]

The most prominent protocols were:

[Insert the protocols with the highest observed packet or byte counts.]

## 3. Conversations Analysis

The Conversations feature was accessed through:

Statistics → Conversations

This feature displays communication between pairs of endpoints.

The analysis focused on the IPv4 and TCP conversation tabs.

Important fields include:

- Address A.
- Address B.
- Number of packets.
- Number of bytes.
- Duration.
- Direction of communication.

### Why Conversations Matter

Conversation analysis helps SOC Analysts understand which systems are communicating and how much traffic is exchanged between them.

It can help identify unexpected communication, unusually large transfers, and connections requiring further investigation.

### Findings

| Field | Actual Observation |
|---|---|
| Main communicating endpoints | [Insert actual addresses] |
| Most active conversation | [Insert actual result] |
| Packets exchanged | [Insert actual count] |
| Bytes exchanged | [Insert actual count] |
| Communication duration | [Insert actual duration] |

## 4. Endpoint Analysis

The Endpoints feature was accessed through:

Statistics → Endpoints

The IPv4 tab was examined to identify network endpoints present in the capture.

An endpoint represents a device or network address observed communicating in the captured traffic.

### Why Endpoint Analysis Matters

Endpoint analysis helps security analysts identify which devices participated in network communication.

It provides visibility into the systems involved in the investigation.

It can also help identify unfamiliar endpoints that may require further investigation.

### Findings

The following endpoints were identified:

[Insert the actual IP addresses shown in your capture.]

| Endpoint IP | Packets | Bytes | Observation |
|---|---|---|---|
| [IP address] | [Count] | [Count] | [Your observation] |
| [IP address] | [Count] | [Count] | [Your observation] |

## 5. Security Relevance

Wireshark statistics help security analysts investigate network behavior at a broader level.

Protocol Hierarchy identifies the protocols present.

Conversations identifies communication between endpoint pairs.

Endpoints identifies the network addresses participating in the capture.

Together, these features provide useful context for identifying unusual communication patterns.

## 6. Evidence

- Screenshot 18: Protocol Hierarchy.
- Screenshot 19: Conversations.
- Screenshot 20: Endpoints.

## 7. Conclusion

The Wireshark statistics investigation demonstrated how built-in statistical features can be used to understand network communication patterns.

The Protocol Hierarchy, Conversations, and Endpoints features provided different perspectives on the captured network traffic and supported the overall threat investigation process.
