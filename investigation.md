Network Intrusion Investigation Using Wireshark

## 1. Project Overview

This project demonstrates a basic SOC-style network investigation using Wireshark and a provided PCAP file.

The purpose of the investigation was to analyze captured network traffic, identify relevant hosts, investigate suspicious communication, collect indicators of interest, and document the findings.

The investigation focused primarily on the internal host `10.2.28.88` and its network communications.

---

## 2. Objective

The objectives of this investigation were:

- Analyze a PCAP file using Wireshark.
- Identify relevant network hosts.
- Understand normal and suspicious network traffic.
- Investigate HTTP communication.
- Identify potentially suspicious external communication.
- Examine suspicious HTTP POST requests.
- Inspect the HTTP stream to understand the communication.
- Record relevant indicators of interest (IOCs).
- Document findings using a SOC-style investigation approach.

---

## 3. Tools Used

- **Wireshark** – Network traffic and packet analysis
- **PCAP file** – Source of captured network evidence
- **Linux** – Investigation environment
- **Markdown/Text Editor** – Documentation

---

## 4. Investigation Methodology

The investigation followed a basic network-analysis workflow:

```text
PCAP
   ↓
Identify Network Endpoints
   ↓
Identify Relevant Internal Host
   ↓
Filter Network Traffic
   ↓
Analyze HTTP Communication
   ↓
Identify Suspicious External Communication
   ↓
Inspect HTTP POST Request
   ↓
Follow HTTP Stream
   ↓
Collect Evidence
   ↓
Document Findings

The investigation focused on relevant traffic instead of analyzing every packet individually.

5. Initial Network Analysis

The PCAP contained traffic from multiple protocols, including:

DNS
TCP
UDP
HTTP
ICMP
SMB/Windows-related traffic
Other supporting network protocols

The initial objective was to identify important hosts and communications that could be relevant to a security investigation.

6. Endpoint Identification

IPv4 endpoint information was reviewed in Wireshark.

Several broadcast and multicast addresses were observed, including:

255.255.255.255
224.0.0.251
224.0.0.252
10.2.28.255

These addresses were not treated as individual investigation targets.

The main internal hosts identified during the investigation included:

10.2.28.88
10.2.28.2

The primary host selected for further investigation was:

10.2.28.88
7. DNS Investigation

Traffic involving 10.2.28.88 was examined.

One observed DNS request was:

Source:      10.2.28.88
Destination: 10.2.28.2
Protocol:    DNS

Query:
_ldap._tcp.Default-First-Site-Name._sites.dc._msdcs.easyas123.tech

The DNS response identified:

easyas123-dc.easyas123.tech

with IP address:

10.2.28.2

The response also contained LDAP service information associated with port:

389
Assessment

This traffic appears consistent with Windows Active Directory/LDAP service discovery.

No malicious conclusion was made from this DNS activity alone.

This demonstrates an important SOC investigation principle:

Not every unusual-looking packet is malicious. Traffic must be evaluated in context.

8. HTTP Traffic Investigation

The investigation was then narrowed to HTTP traffic using a Wireshark HTTP display filter.

A connectivity request was observed:

Source:      10.2.28.88
Destination: 23.47.50.182
Protocol:    HTTP

Request:
GET /connecttest.txt HTTP/1.1

The server responded:

HTTP/1.1 200 OK
Content-Type: text/plain
Assessment

This communication appeared consistent with a connectivity check and was not treated as the primary suspicious activity.

9. Suspicious HTTP Communication

Further HTTP traffic revealed communication between:

Internal Host:
10.2.28.88

External Host:
45.131.214.85

An HTTP POST request was identified:

POST http://45.131.214.85/fakeurl.htm HTTP/1.1

The request used:

Content-Type: application/x-www-form-urlencoded

The observed User-Agent was:

NetSupport Manager/1.3

This communication was considered more relevant to the investigation because the internal host was actively sending application data to an external endpoint through HTTP POST requests.

10. HTTP POST Data Analysis

The POST request contained form data:

CMD=POLL
INFO=1
ACK=1

The observed form item was:

Key:   CMD

Value:
POLL
INFO=1
ACK=1

This demonstrated that the request contained structured application data rather than simply requesting a webpage.

The communication was therefore investigated further.

11. HTTP Stream Analysis

The HTTP stream was followed to examine the communication between the internal host and the external endpoint.

The stream showed repeated HTTP communication involving:

10.2.28.88

and:

45.131.214.85

The communication repeatedly referenced:

/fakeurl.htm

The User-Agent was:

NetSupport Manager/1.3

The HTTP stream also contained messages such as:

CMD=ENCD

and:

DATA=...

The DATA field appeared encoded or binary-like rather than normal readable web content.

The remote server identified itself as:

NetSupport Gateway/1.92 (Windows NT)

Repeated POST communication was observed in the HTTP stream.

12. Key Findings
Finding	Observation	Assessment
Internal host	10.2.28.88	Primary host investigated
Internal server	10.2.28.2	DNS/Active Directory-related communication
External endpoint	45.131.214.85	Potentially suspicious
Protocol	HTTP	Clear-text application communication
HTTP method	POST	Internal host sends application data
URI	/fakeurl.htm	Unusual endpoint requiring investigation
User-Agent	NetSupport Manager/1.3	Important investigation clue
Server	NetSupport Gateway/1.92 (Windows NT)	Remote endpoint identifies as NetSupport Gateway
Command	CMD=POLL	Observed in POST request
Command	CMD=ENCD	Observed repeatedly in HTTP stream
Data	DATA=...	Encoded/binary-like data observed
13. Indicators of Interest
Internal IP
10.2.28.88
External IP
45.131.214.85
HTTP URI
/fakeurl.htm
User-Agent
NetSupport Manager/1.3
Server Header
NetSupport Gateway/1.92 (Windows NT)
Observed Commands
CMD=POLL
CMD=ENCD
Observed Parameters
INFO=1
ACK=1
ES=1
DATA=...
14. Evidence Collected

The following screenshots were collected during the investigation.

Evidence 1 – IPv4 Endpoint Analysis

Shows relevant hosts identified during the initial endpoint analysis.

File:

Screenshots/01_ipv4_endpoints.png
Evidence 2 – Suspicious HTTP POST

Shows communication from:

10.2.28.88 → 45.131.214.85

with:

POST /fakeurl.htm

File:

Screenshots/02_suspicious_http_post.png
Evidence 3 – HTTP POST Data

Shows the observed form data:

CMD=POLL
INFO=1
ACK=1

File:

Screenshots/03_post_data.png
Evidence 4 – HTTP Stream

Shows the repeated communication, NetSupport User-Agent, commands, and encoded-looking data.

File:

Screenshots/04_http_stream.png
15. Analysis

The investigation identified repeated HTTP communication between the internal host:

10.2.28.88

and the external endpoint:

45.131.214.85

The communication was notable because it involved:

HTTP POST requests
Communication with an external IP address
/fakeurl.htm
NetSupport Manager/1.3
Repeated CMD=ENCD messages
Encoded-looking data
A remote server identifying itself as NetSupport Gateway/1.92 (Windows NT)

These characteristics make the communication worthy of further investigation.

However, the PCAP alone does not prove that 45.131.214.85 was an attacker or that 10.2.28.88 was definitely compromised.

Therefore, the appropriate SOC assessment is:

Potentially suspicious network communication requiring further investigation.

16. Investigation Limitations

This investigation was based on network traffic contained within the provided PCAP.

The following endpoint information was not available:

Windows Event Logs
Running processes
Installed software
Registry information
File system evidence
Antivirus/EDR alerts
Firewall logs
Authentication logs

Because of these limitations, the exact process responsible for generating the traffic could not be confirmed.

The investigation therefore focuses on network-level evidence.

17. Recommended Next Steps

If this were a real SOC investigation, the following actions would be recommended:

Identify the owner and purpose of 10.2.28.88.
Determine whether NetSupport software is legitimately installed.
Check running processes on the host.
Review Windows Event Logs.
Check firewall and proxy logs for communication with 45.131.214.85.
Search for other internal hosts communicating with the same external endpoint.
Determine when the communication first appeared.
Check whether the NetSupport software was authorized.
If unauthorized remote-access software is confirmed, isolate the host and perform further endpoint investigation.
18. Final Conclusion

The PCAP investigation successfully demonstrated the use of Wireshark to identify and investigate potentially suspicious network communication.

The primary internal host investigated was:

10.2.28.88

The most significant finding was repeated HTTP communication between this host and:

45.131.214.85

The communication involved HTTP POST requests to:

/fakeurl.htm

and used:

NetSupport Manager/1.3

The HTTP stream also contained:

CMD=ENCD

and encoded-looking data, while the remote server identified itself as:

NetSupport Gateway/1.92 (Windows NT)

The activity should be considered potentially suspicious and would require endpoint and log-based investigation to determine whether the communication was authorized or malicious.

19. Skills Demonstrated

This project demonstrates practical exposure to:

Wireshark
PCAP Analysis
Network Traffic Analysis
IPv4 Endpoint Identification
DNS Analysis
HTTP Analysis
HTTP POST Investigation
HTTP Stream Analysis
Identification of Suspicious Network Communication
IOC Identification
Evidence Collection
Security Investigation Methodology
SOC-style Incident Documentation
Basic Incident Assessment
20. Project Outcome

The project demonstrates the ability to take raw network traffic and turn it into a structured security investigation.

Rather than analyzing every packet individually, the investigation focused on identifying relevant communication, understanding its characteristics, collecting evidence, and documenting a defensible security assessment.

The investigation followed the basic SOC workflow:

Identify
   ↓
Filter
   ↓
Investigate
   ↓
Collect Evidence
   ↓
Assess
   ↓
Document
   ↓
Recommend Further Action
Final Assessment

10.2.28.88 generated potentially suspicious HTTP communication with 45.131.214.85.

Further endpoint investigation would be required to determine whether the communication was legitimate or malicious.
