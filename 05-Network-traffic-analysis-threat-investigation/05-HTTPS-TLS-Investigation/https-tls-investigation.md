# HTTPS and TLS Traffic Investigation

## 1. Investigation Objective

The objective of this investigation was to examine HTTPS traffic and understand how Transport Layer Security (TLS) protects communication between clients and web servers.

The investigation focused on identifying encrypted traffic, examining TLS handshake information, and understanding what network metadata remains visible during encrypted communication.

## 2. What Is HTTPS?

HTTPS stands for Hypertext Transfer Protocol Secure.

It is the secure version of HTTP and uses TLS to protect communication between a client and a web server.

HTTPS helps provide:

- Confidentiality through encryption.
- Integrity through cryptographic protection.
- Authentication through digital certificates and related validation mechanisms.

HTTPS commonly uses TCP port 443, although other configurations exist.

## 3. What Is TLS?

Transport Layer Security is a cryptographic protocol designed to protect data transmitted over a network.

Before encrypted application data is exchanged, the client and server establish security parameters through a TLS handshake.

The handshake negotiates security settings and establishes the cryptographic material used to protect the connection.

## 4. Command Used

```bash
curl -I https://example.com
```

This command generated an HTTPS request to a test website.

## 5. Wireshark Analysis

The following display filter was used:

```text
tls
```

The filter was used to identify TLS packets within the captured network traffic.

Selected packets were examined to identify available handshake information.

## 6. TLS Handshake Investigation

The TLS handshake establishes the security parameters required for encrypted communication.

Important handshake messages may include:

- Client Hello.
- Server Hello.
- Certificate-related messages, depending on the TLS version.
- Finished messages.

The Client Hello contains information about the client's proposed TLS parameters.

The Server Hello contains the server's selection of negotiated parameters.

The exact handshake messages visible depend on the TLS version and the captured portion of the connection.

## 7. Encrypted Traffic Analysis

After the TLS connection is established, application data is protected through encryption.

A normal packet capture does not automatically reveal the readable contents of the encrypted webpage communication.

However, a SOC Analyst can still investigate available network metadata.

This may include:

- Source IP address.
- Destination IP address.
- Destination port.
- Packet sizes.
- Connection timing.
- TLS handshake information.
- Server Name Indication, when available.
- Certificate-related information, when available.

## 8. Investigation Findings

The HTTPS investigation examined TLS communication generated during the test.

The following information was recorded:

| Field | Actual Observation |
|---|---|
| Source IP | [Insert actual IP] |
| Destination IP | [Insert actual IP] |
| Destination Port | [Insert actual port] |
| TLS Version | [Insert observed version] |
| Client Hello | [Observed / Not observed] |
| Server Hello | [Observed / Not observed] |
| SNI | [Insert observed name or unavailable] |
| Certificate Information | [Insert actual observation] |

### Analysis

The captured TLS traffic demonstrated the use of encrypted communication between the client and the remote server.

Unlike unencrypted HTTP traffic, the application content transmitted through an established HTTPS connection cannot normally be read directly from the packet capture.

However, network metadata and available TLS handshake information can still support security investigations.

The visibility of individual handshake fields depends on the TLS version, session behavior, and whether the relevant packets were captured.

## 9. Cybersecurity Relevance

HTTPS analysis is important because modern applications rely heavily on encrypted communication.

SOC Analysts may investigate encrypted connections to identify:

- Connections to unexpected external destinations.
- Suspicious TLS communication patterns.
- Unusual connection frequency.
- Unexpected certificate information.
- Communication associated with known malicious infrastructure.

Encryption itself does not indicate malicious activity.

Legitimate websites and applications also use encrypted connections.

## 10. Evidence

- Screenshot 09: TLS/HTTPS investigation.

## 11. Conclusion

The HTTPS investigation demonstrated how TLS protects network communication and why encrypted traffic presents visibility challenges for security analysts.

The activity provided practical experience examining TLS packets, identifying available handshake information, and understanding how network metadata can support investigations even when application content is encrypted.
