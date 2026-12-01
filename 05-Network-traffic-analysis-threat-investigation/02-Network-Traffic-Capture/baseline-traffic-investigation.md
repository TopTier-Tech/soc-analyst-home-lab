# Baseline Network Traffic Capture and Analysis

## 1. Investigation Objective

The objective of this activity was to capture network traffic using Wireshark and establish a baseline understanding of the communication occurring within the laboratory environment.

A baseline capture provides an initial view of normal network activity. It can later be used as a reference when investigating unusual or potentially malicious network behavior.

## 2. Tool Used

Wireshark was used as the primary packet capture and network protocol analysis tool.

The capture was performed on the active Kali Linux network interface.

## 3. Capture Procedure

The following procedure was performed:

1. Opened Wireshark in Kali Linux.
2. Identified the active network interface.
3. Selected the interface connected to the network.
4. Started a live packet capture.
5. Generated network activity using ping, DNS queries, and HTTP requests.
6. Observed the packets appearing in the Wireshark packet list.
7. Stopped the capture after generating the required traffic.
8. Saved the capture in PCAPNG format.

## 4. Network Traffic Generated

The following commands were used to generate test traffic:

```bash
ping -c 5 8.8.8.8
```

```bash
nslookup google.com
```

```bash
curl -I http://example.com
```

These commands generated different types of network communication.

| Command | Expected Protocol/Activity |
|---|---|
| ping | ICMP |
| nslookup | DNS |
| curl HTTP | HTTP over TCP |
| curl HTTPS | TLS over TCP in the usual connection |

## 5. Understanding the Wireshark Interface

Wireshark provides three main areas for packet investigation.

### Packet List Pane

The Packet List pane displays captured packets in rows.

Important columns include:

- No.: Packet sequence number.
- Time: Packet capture timestamp.
- Source: Originating address.
- Destination: Receiving address.
- Protocol: Identified network protocol.
- Length: Packet size.
- Info: Brief packet description.

### Packet Details Pane

The Packet Details pane displays the protocol structure of the selected packet.

It can display Ethernet, IP, TCP, UDP, DNS, HTTP, TLS, and other protocol information.

### Packet Bytes Pane

The Packet Bytes pane displays the hexadecimal and ASCII representation of packet data.

This allows an analyst to examine the underlying bytes of a captured packet.

## 6. Baseline Capture Analysis

The capture provided an opportunity to observe different network communication types generated during the testing process.

The source and destination addresses were examined to understand where the packets originated and where they were directed.

The protocol column was used to distinguish between different types of network traffic.

The packet details pane was used to investigate the structure and information contained in selected packets.

## 7. Findings

The baseline capture was used to establish a reference for normal test activity.

The following information should be recorded from the actual capture:

| Field | Observed Result |
|---|---|
| Capture interface | [Insert interface] |
| Total packets | [Insert Wireshark packet count] |
| Main protocols | [Insert observed protocols] |
| Source IP addresses | [Insert observed addresses] |
| Destination IP addresses | [Insert observed addresses] |
| Capture duration | [Insert duration] |

The capture demonstrated that network communication can be examined at packet level using Wireshark.

## 8. Security Relevance

Baseline traffic analysis is important because it helps security analysts understand expected network behavior.

Without an understanding of normal network communication, it becomes more difficult to identify unusual traffic patterns.

A baseline can also support future investigations involving unexpected destinations, repeated connection attempts, unusual protocols, and suspicious communication patterns.

## 9. Evidence

- Screenshot 03: Live packet capture.
- Saved PCAPNG network capture.

## 10. Conclusion

The baseline packet capture established the foundation for the subsequent network investigations.

Wireshark provided visibility into packet-level communication and allowed network traffic to be examined using source addresses, destination addresses, protocols, packet lengths, and protocol details.
