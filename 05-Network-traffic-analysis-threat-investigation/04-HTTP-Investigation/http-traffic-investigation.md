# HTTP Traffic Investigation

## 1. Investigation Objective

The objective of this investigation was to analyze Hypertext Transfer Protocol (HTTP) communication between a client and a web server.

The investigation focused on identifying HTTP requests, examining request methods, inspecting host information, and understanding how web servers respond to client requests.

## 2. What Is HTTP?

HTTP stands for Hypertext Transfer Protocol.

It is an application-layer protocol used for communication between web clients and web servers.

When a user visits a website, the browser or application sends an HTTP request to the server.

The server processes the request and returns an HTTP response.

HTTP commonly uses TCP port 80, although other ports can be configured.

## 3. Tool Used

Wireshark was used to capture and inspect HTTP packets.

Kali Linux curl was used to generate HTTP requests.

## 4. Command Used

```bash
curl -I http://example.com
```

The command sends an HTTP HEAD request to the specified website.

The `-I` option requests response headers rather than downloading the full webpage content.

## 5. Wireshark Analysis

The following display filter was applied:

```text
http
```

The filter was used to identify HTTP packets in the capture.

Selected packets were examined to identify the request and response information.

## 6. HTTP Request Analysis

An HTTP request is a message sent by a client to a server asking for a resource or requesting that an action be performed.

The investigation examined the following fields:

| Field | Explanation |
|---|---|
| Request Method | Specifies the requested operation |
| Host | Identifies the requested server |
| URI | Identifies the requested resource |
| HTTP Version | Identifies the protocol version |
| User-Agent | Provides information about the requesting client |

### Common HTTP Methods

- GET: Requests a resource from a server.
- POST: Submits data to a server.
- HEAD: Requests response headers without the response body.
- PUT: Requests that a resource be created or replaced.
- DELETE: Requests deletion of a resource.

## 7. HTTP Response Analysis

An HTTP response is the message returned by a server after processing a client request.

It normally includes a status code, response headers, and sometimes a response body.

### Common HTTP Status Codes

| Code | Meaning |
|---|---|
| 200 | OK — request successfully processed |
| 301 | Moved Permanently |
| 302 | Found — temporary redirection |
| 400 | Bad Request |
| 403 | Forbidden |
| 404 | Not Found |
| 500 | Internal Server Error |
| 503 | Service Unavailable |

## 8. HTTP Stream Investigation

The Follow HTTP Stream feature was used to examine the communication between the client and server.

This feature helps reconstruct the HTTP request and response into a more readable conversation.

It provides visibility into information transmitted through the HTTP connection.

## 9. Investigation Findings

The investigation examined HTTP requests generated during the test.

The following details were recorded:

| Field | Actual Finding |
|---|---|
| Source IP | [Insert actual client IP] |
| Destination IP | [Insert actual server IP] |
| Destination Port | [Insert observed port] |
| Request Method | [Insert observed method] |
| Requested Host | [Insert actual host] |
| Requested URI | [Insert actual URI] |
| HTTP Response | [Insert actual status code] |

### Analysis

The HTTP traffic demonstrated how a client communicates with a web server using request and response messages.

The request method identifies the operation requested by the client, while the response status code provides information about the server's handling of that request.

Because standard HTTP does not encrypt the application data, information transmitted through the connection may be visible to someone who can capture the traffic.

This makes unencrypted HTTP less suitable for transmitting sensitive information.

## 10. Cybersecurity Relevance

HTTP analysis can help SOC Analysts investigate:

- Suspicious website requests.
- Unusual HTTP methods.
- Unexpected redirects.
- Requests to suspicious domains.
- Potential credential exposure.
- Suspicious downloads.
- Communication with malicious web infrastructure.

HTTP traffic must be assessed in context because legitimate websites also generate a wide range of requests and responses.

## 11. Evidence

- Screenshot 06: HTTP request analysis.
- Screenshot 07: HTTP stream investigation.

## 12. Conclusion

The HTTP investigation demonstrated how Wireshark can be used to inspect web communication between clients and servers.

The analysis provided practical experience identifying request methods, host information, requested resources, and server response codes.

It also demonstrated why encrypted HTTPS communication is preferable when transmitting sensitive information.
