# Network Indicator of Compromise (IOC) Investigation

## 1. Investigation Objective

The objective of this investigation was to understand how network indicators can be investigated using threat-intelligence resources.

The investigation focused on identifying potentially suspicious IP addresses and domain names and examining available threat-intelligence information.

## 2. What Is an Indicator of Compromise?

An Indicator of Compromise (IOC) is an observable piece of information that may indicate malicious activity or a potential security incident.

IOCs can be used by security analysts to identify, investigate, and correlate suspicious activities.

Common examples include:

- Malicious IP addresses.
- Suspicious domain names.
- Malicious URLs.
- File hashes.
- Unusual network destinations.
- Known command-and-control infrastructure.

An IOC does not always prove that an attack has occurred. It is an investigative lead that must be evaluated using additional evidence.

## 3. Threat Intelligence Tool

VirusTotal was used as a threat-intelligence resource for investigating selected indicators.

Website:

https://www.virustotal.com/

VirusTotal provides information about submitted files, URLs, domains, and IP addresses using multiple security engines and other intelligence sources.

## 4. Investigation Methodology

The investigation followed these steps:

1. Identified an IP address or domain from the investigation data.
2. Selected an indicator for further investigation.
3. Opened VirusTotal.
4. Entered the selected indicator into the search field.
5. Reviewed the available detection information.
6. Examined associated information where available.
7. Recorded the investigation results.
8. Evaluated whether the indicator required further investigation.

## 5. Indicator Investigation

| Field | Investigation Details |
|---|---|
| Indicator | [Insert actual IP or domain] |
| Indicator Type | [IP address / Domain] |
| Source | [Insert packet capture or test source] |
| Investigation Tool | VirusTotal |
| Investigation Date | [Insert date] |
| Detection Result | [Insert actual result] |
| Assessment | [Insert assessment] |

## 6. Understanding Threat Intelligence Results

Threat-intelligence results should be interpreted carefully.

A positive detection from a security engine may indicate that the indicator has been associated with suspicious or malicious activity.

However, a positive detection is not automatically proof that the system communicating with that indicator is compromised.

Similarly, a zero-detection result does not guarantee that an indicator is safe.

The analyst should consider:

- The number of detection engines reporting an issue.
- The reputation of the indicator.
- Related domains and infrastructure.
- The context in which the indicator appeared.
- The time and frequency of communication.
- Other available security evidence.

## 7. Investigation Findings

### Indicator Observed

[Insert the actual IP address or domain investigated.]

### Threat Intelligence Results

[Insert the actual VirusTotal results.]

### Analysis

The selected indicator was submitted to a threat-intelligence resource for further investigation.

The available results were examined to determine whether the indicator had previously been associated with suspicious or malicious activity.

The intelligence result was considered alongside the original network traffic observation.

### Assessment

[Choose and complete the appropriate assessment.]

- No malicious activity was identified by the available intelligence sources.
- The indicator produced suspicious results and requires further investigation.
- The indicator was associated with known malicious activity according to the available intelligence.
- The available information was insufficient to reach a reliable conclusion.

## 8. Security Relevance

Threat intelligence allows SOC Analysts to add context to network indicators identified during an investigation.

It can help determine whether a suspicious IP address or domain has previously been associated with malicious infrastructure.

Threat intelligence should be combined with packet analysis, endpoint logs, firewall records, and other supporting evidence.

## 9. Evidence

- Screenshot 16: Threat-intelligence investigation.

## 10. Conclusion

The IOC investigation demonstrated how threat-intelligence resources can be used to examine network indicators and support security investigations.

It also demonstrated the importance of interpreting intelligence results in context rather than treating a single detection result as conclusive proof of compromise.
