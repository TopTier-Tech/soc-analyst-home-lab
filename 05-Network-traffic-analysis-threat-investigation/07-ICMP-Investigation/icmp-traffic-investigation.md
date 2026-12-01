# ICMP Network Traffic Investigation

## 1. Investigation Objective

The objective of this investigation was to capture and analyze Internet Control Message Protocol (ICMP) traffic and understand how ICMP supports network connectivity testing and error reporting.

The investigation focused on Echo Requests, Echo Replies, and the information visible within ICMP packets.

## 2. What Is ICMP?

Internet Control Message Protocol is a network-layer protocol used by devices to exchange diagnostic and error-related messages.

ICMP is commonly used to troubleshoot network connectivity.

One of its most familiar uses is the ping command.

## 3. Command Used

The following command was executed in Kali Linux:

```bash
ping -c 5 8.8.8.8
```

This command sends five ICMP Echo Requests to the specified destination.

If the destination responds and the network permits the traffic, ICMP Echo Replies are returned.

## 4. Wireshark Analysis

The following display filter was used:

```text
icmp
```

This filter displays ICMP packets captured by Wireshark.

Individual packets were selected to examine their ICMP protocol fields.

## 5. ICMP Echo Request

An ICMP Echo Request is a message sent by one device to another device to test whether it can be reached through the network.

The sending device requests a response from the destination.

The Echo Request normally has:

- ICMP Type 8 for IPv4.
- ICMP Code 0.

## 6. ICMP Echo Reply

An ICMP Echo Reply is the response returned by the destination device after receiving an Echo Request.

The reply indicates that the destination responded to the connectivity test.

The Echo Reply normally has:

- ICMP Type 0 for IPv4.
- ICMP Code 0.

## 7. Important ICMP Fields

| Field | Explanation |
|---|---|
| Type | Identifies the ICMP message category |
| Code | Provides additional information about the message |
| Identifier | Helps associate requests and replies |
| Sequence Number | Identifies the order of Echo messages |

## 8. Investigation Findings

The investigation examined ICMP packets generated during connectivity testing.

The following details were recorded:

| Field | Actual Observation |
|---|---|
| Source IP | [Insert actual source IP] |
| Destination IP | [Insert actual destination IP] |
| ICMP Request Type | [Insert observed type] |
| ICMP Reply Type | [Insert observed type, if present] |
| Number of Requests | [Insert actual number] |
| Number of Replies | [Insert actual number] |
| Packet Loss | [Insert actual result] |

### Analysis

The ICMP Echo Request is used to test connectivity between network devices.

When a destination responds, it normally sends an ICMP Echo Reply.

The request and reply can be examined in Wireshark to identify the source, destination, message type, code, identifier, and sequence number.

If an Echo Request does not receive a reply, this does not automatically mean the destination is offline.

The destination may block ICMP traffic, or a firewall or network device may prevent the request or response.

## 9. Cybersecurity Relevance

ICMP traffic is useful during network security investigations because it can provide information about host availability and network communication.

Security analysts may investigate:

- Excessive ICMP requests.
- Unexpected ICMP traffic.
- Unusual communication patterns.
- Host discovery activity.
- Potential ICMP tunneling.
- Unusual ICMP packet volumes.

Normal diagnostic traffic should not be confused with malicious activity without supporting evidence.

## 10. Evidence

- Screenshot 10: ICMP packet investigation.

## 11. Conclusion

The ICMP investigation demonstrated how network connectivity testing works and how Echo Requests and Echo Replies can be examined using Wireshark.

The activity provided practical experience identifying ICMP packet types and understanding their relevance to network troubleshooting and security monitoring.
