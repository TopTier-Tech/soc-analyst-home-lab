# DNS Traffic Investigation

## 1. Investigation Objective

The objective of this investigation was to examine Domain Name System (DNS) traffic and understand how devices resolve domain names into IP addresses.

DNS analysis is an important SOC investigation activity because malicious domains may be used for phishing, malware distribution, command-and-control communication, and other cyber threats.

## 2. What Is DNS?

Domain Name System (DNS) is a naming system that translates human-readable domain names into IP addresses that computers use to communicate across networks.

For example, when a user requests a website using its domain name, the computer may send a DNS query to a DNS resolver.

The resolver searches for the corresponding DNS record and returns an IP address when a suitable record is available.

This process allows users to access websites without manually entering their IP addresses.

## 3. Tools Used

- Wireshark
- Kali Linux
- nslookup
- dig

## 4. Commands Used

The following commands were used to generate and investigate DNS requests:

```bash
nslookup example.com
```

```bash
dig example.com
```

```bash
dig example.com A
```

```bash
dig example.com AAAA
```

The commands were used to examine DNS resolution and different DNS record types.

## 5. Wireshark DNS Analysis

The following display filter was used:

```text
dns
```

This filter displays DNS packets captured by Wireshark.

Individual DNS packets were selected to examine the Domain Name System protocol details.

The Queries section was expanded to identify the requested domain name and query type.

The Answers section was examined to identify returned DNS records when a response was present.

## 6. Important DNS Record Types

| Record | Explanation |
|---|---|
| A | Maps a domain to an IPv4 address |
| AAAA | Maps a domain to an IPv6 address |
| MX | Identifies mail exchange servers |
| CNAME | Creates an alias for another domain |
| NS | Identifies authoritative name servers |
| TXT | Stores text information, often used for verification and email security policies |

## 7. DNS Query and Response Process

A DNS query is a request made by a client to resolve a domain name or retrieve DNS information.

A DNS response is the reply returned by the DNS server or resolver.

For example:

1. A client requests the IP address associated with a domain.
2. The client sends a DNS query.
3. The DNS resolver processes the request.
4. The resolver returns an answer if one is available.
5. The client uses the returned address to communicate with the destination.

Not every DNS query necessarily receives a successful response. A response may contain an error or no answer records.

## 8. Investigation Findings

The DNS investigation examined the domain names requested during the packet capture.

The following information was recorded:

| Investigation Field | Actual Observation |
|---|---|
| Queried domain | [Insert observed domain] |
| Source IP | [Insert actual source IP] |
| Destination DNS server | [Insert actual DNS server IP] |
| Query type | [Insert A/AAAA or other type] |
| Response | [Insert actual response] |
| Resolved IP | [Insert returned IP, if present] |

### Analysis

The DNS packets demonstrated the process through which a client requests domain information from a DNS resolver.

The query name identifies the domain being requested, while the query type identifies the type of DNS record being requested.

The response provides information about the requested record when a successful answer is returned.

DNS traffic is particularly useful during threat investigations because unexpected domain requests can provide leads for identifying suspicious communication.

## 9. Cybersecurity Relevance

SOC Analysts investigate DNS traffic to identify potentially suspicious activities, including:

- Requests to known malicious domains.
- Unexpected external DNS servers.
- Unusual volumes of DNS requests.
- Suspicious domain patterns.
- Potential DNS tunneling.
- Domains associated with malware infrastructure.

However, a DNS query alone does not prove malicious activity. Additional evidence and investigation are required.

## 10. Evidence

- Screenshot 04: DNS query investigation in Wireshark.
- Screenshot 05: DNS investigation using dig.

## 11. Conclusion

The DNS investigation demonstrated how domain name resolution occurs and how DNS requests and responses can be examined using Wireshark.

The activity provided practical experience identifying queried domains, examining DNS record types, identifying DNS servers, and understanding the security importance of DNS monitoring.
