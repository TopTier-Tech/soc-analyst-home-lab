# Wireshark Display Filters and Network Investigation Commands

## 1. Introduction

Wireshark display filters allow analysts to narrow down captured packets and focus on specific protocols, addresses, ports, and network activities.

This document contains the filters and commands used during the Network Traffic Analysis and Threat Investigation project.

## 2. DNS Filters

### Display DNS Traffic

```text
dns
```

Displays DNS packets.

### Filter a Specific Domain

```text
dns.qry.name == "example.com"
```

Displays DNS queries for the specified domain.

### Filter DNS over UDP

```text
udp.port == 53
```

Displays UDP traffic using port 53.

## 3. HTTP Filters

### Display HTTP Traffic

```text
http
```

Displays HTTP packets.

## 4. HTTPS and TLS Filters

### Display TLS Traffic

```text
tls
```

Displays packets identified as TLS.

## 5. TCP Filters

### Display TCP Traffic

```text
tcp
```

Displays TCP packets.

### Initial TCP SYN Packets

```text
tcp.flags.syn == 1 && tcp.flags.ack == 0
```

Identifies TCP SYN packets where ACK is not set.

### SYN-ACK Packets

```text
tcp.flags.syn == 1 && tcp.flags.ack == 1
```

Identifies TCP SYN-ACK packets.

### TCP Reset Packets

```text
tcp.flags.reset == 1
```

Identifies TCP packets with the reset flag.

### TCP Retransmissions

```text
tcp.analysis.retransmission
```

Identifies packets Wireshark classifies as TCP retransmissions.

### TCP Port 80

```text
tcp.port == 80
```

Displays TCP traffic using port 80.

### TCP Port 443

```text
tcp.port == 443
```

Displays TCP traffic using port 443.

## 6. ICMP Filters

### Display ICMP Traffic

```text
icmp
```

Displays ICMP packets.

## 7. IP Address Filters

### Traffic Involving a Specific IP

```text
ip.addr == 192.168.1.10
```

Displays packets where the specified address is either the source or destination.

### Source IP

```text
ip.src == 192.168.1.10
```

Displays packets originating from the specified address.

### Destination IP

```text
ip.dst == 192.168.1.10
```

Displays packets directed to the specified address.

## 8. Network Investigation Commands

### Display IP Configuration

```bash
ip -br addr
```

Displays network interfaces and assigned addresses.

### Display Routing Information

```bash
ip route
```

Displays routing information.

### Test Network Connectivity

```bash
ping -c 4 8.8.8.8
```

Sends four ICMP Echo Requests.

### DNS Investigation

```bash
nslookup example.com
```

Queries DNS information.

```bash
dig example.com
```

Performs a DNS lookup with detailed output.

### Generate HTTP Traffic

```bash
curl -I http://example.com
```

Requests HTTP response headers.

### Generate HTTPS Traffic

```bash
curl -I https://example.com
```

Requests HTTPS response headers.

### Controlled Port Scan

```bash
nmap -sT -p 22,80,443,445,3389 127.0.0.1
```

Performs a TCP connect scan against five selected ports on the local machine.

## 9. Conclusion

The filters and commands documented here were used to support packet capture, network connectivity testing, protocol analysis, DNS investigation, and controlled port scanning.

Understanding these filters and commands is useful for performing practical network investigations in a SOC environment.
