# TCP Connection Investigation

## 1. Investigation Objective

The objective of this investigation was to examine Transmission Control Protocol (TCP) communication and understand how reliable connections are established between network devices.

The investigation focused on the TCP three-way handshake, TCP flags, source and destination ports, and connection behavior.

## 2. What Is TCP?

Transmission Control Protocol is a transport-layer protocol used to provide reliable and ordered communication between devices.

TCP establishes a connection before application data is exchanged.

It uses sequence numbers, acknowledgment numbers, and control flags to manage communication.

TCP is commonly used by web applications, email services, file transfer applications, and many other network services.

## 3. TCP Three-Way Handshake

TCP normally establishes a connection using three main steps.

### Step 1: SYN

The client sends a SYN packet to request a connection with the server.

The SYN flag indicates that the client wants to establish a TCP connection.

### Step 2: SYN-ACK

The server responds with a SYN-ACK packet.

This acknowledges the client's request and indicates that the server is willing to establish the connection.

### Step 3: ACK

The client sends an ACK packet to acknowledge the server's response.

At this point, the three-way handshake is complete and the connection can proceed.

## 4. Wireshark Filters Used

To display TCP traffic:

```text
tcp
```

To identify initial SYN packets:

```text
tcp.flags.syn == 1 && tcp.flags.ack == 0
```

To identify SYN-ACK packets:

```text
tcp.flags.syn == 1 && tcp.flags.ack == 1
```

To display TCP packets with the reset flag:

```text
tcp.flags.reset == 1
```

## 5. TCP Packet Investigation

Selected TCP packets were examined using the Packet Details pane.

The following fields were investigated:

| TCP Field | Explanation |
|---|---|
| Source Port | Port used by the sending application |
| Destination Port | Port used by the receiving service |
| Sequence Number | Identifies the position of data in the TCP stream |
| Acknowledgment Number | Indicates the next expected sequence number |
| SYN Flag | Used during connection establishment |
| ACK Flag | Acknowledges received information |
| FIN Flag | Used to close a connection gracefully |
| RST Flag | Resets or aborts a connection |
| Window Size | Advertises the receiver's available TCP window |

## 6. Investigation Findings

The TCP investigation examined connection establishment and the flags used during communication.

The following information was recorded:

| Field | Actual Observation |
|---|---|
| Source IP | [Insert actual IP] |
| Destination IP | [Insert actual IP] |
| Source Port | [Insert actual port] |
| Destination Port | [Insert actual port] |
| SYN Packet | [Observed / Not observed] |
| SYN-ACK Packet | [Observed / Not observed] |
| ACK Packet | [Observed / Not observed] |
| RST Packets | [Observed / Not observed] |

### Analysis

The TCP handshake demonstrates how a client and server establish a connection before exchanging application data.

The SYN packet represents the initial connection request.

The SYN-ACK packet represents the server's acknowledgment and response.

The final ACK packet completes the normal three-way handshake.

This process allows TCP endpoints to synchronize connection state before transferring data.

If repeated connection attempts are observed without successful completion, further investigation may be necessary.

However, a single incomplete handshake does not automatically indicate an attack. Network interruptions, filtering, service availability, and other normal conditions can produce similar observations.

## 7. Cybersecurity Relevance

TCP analysis helps SOC Analysts investigate:

- Repeated connection attempts.
- Unexpected destination ports.
- Suspicious connection patterns.
- Failed connection attempts.
- Unusual TCP resets.
- Potential reconnaissance activity.

TCP flags provide useful information about how connections are initiated, maintained, and terminated.

## 8. Evidence

- Screenshot 08: TCP three-way handshake investigation.

## 9. Conclusion

The TCP investigation provided practical experience understanding how network connections are established using the three-way handshake.

Wireshark allowed individual TCP packets to be examined, including connection flags, ports, sequence numbers, and acknowledgment information.

Understanding TCP behavior is essential when investigating suspicious network connections and potential reconnaissance activity.
