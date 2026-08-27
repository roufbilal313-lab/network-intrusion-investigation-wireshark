# Network Intrusion Investigation Using Wireshark

## Overview

A beginner SOC-style network security investigation performed using Wireshark and a PCAP file.

The project demonstrates how raw network traffic can be analyzed to identify relevant hosts, investigate network communication, identify potentially suspicious activity, collect evidence, and document findings.

---

## Objectives

- Analyze a PCAP file using Wireshark
- Identify important network hosts
- Analyze DNS and HTTP traffic
- Investigate suspicious HTTP communication
- Analyze HTTP POST requests
- Follow an HTTP stream
- Identify indicators of interest
- Document findings using a SOC investigation workflow

---

## Tools Used

- Wireshark
- Linux
- PCAP
- Markdown

---

## Investigation Workflow

```text
PCAP
  ↓
Endpoint Identification
  ↓
Protocol Analysis
  ↓
HTTP Filtering
  ↓
Suspicious Traffic Identification
  ↓
HTTP POST Analysis
  ↓
HTTP Stream Analysis
  ↓
Evidence Collection
  ↓
Findings & Recommendations
Key Finding

The investigation identified the internal host:

10.2.28.88

communicating with the external endpoint:

45.131.214.85

An HTTP POST request was observed:

POST http://45.131.214.85/fakeurl.htm HTTP/1.1

The request contained:

CMD=POLL
INFO=1
ACK=1

The HTTP stream also showed:

User-Agent: NetSupport Manager/1.3
CMD=ENCD
DATA=...

The remote server identified itself as:

NetSupport Gateway/1.92 (Windows NT)

The communication was assessed as potentially suspicious and worthy of further investigation.

Indicators of Interest
Type	Value
Internal IP	10.2.28.88
External IP	45.131.214.85
HTTP URI	/fakeurl.htm
User-Agent	NetSupport Manager/1.3
Server	NetSupport Gateway/1.92 (Windows NT)
Command	CMD=POLL
Command	CMD=ENCD
Evidence

Screenshots collected during the investigation are available in the Screenshots/ directory.

Endpoint Analysis

Screenshots/01_ipv4_endpoints.png

Shows the relevant hosts identified during the initial network analysis.

Suspicious HTTP POST

Screenshots/02_suspicious_http_post.png

Shows HTTP communication from the internal host to the external endpoint.

POST Data

Screenshots/03_post_data.png

Shows:

CMD=POLL
INFO=1
ACK=1
HTTP Stream

Screenshots/04_http_stream.png

Shows the repeated HTTP communication, NetSupport User-Agent, commands, and encoded-looking data.

Analysis

The captured traffic showed repeated HTTP communication between 10.2.28.88 and 45.131.214.85.

The communication was notable because of the external endpoint, repeated HTTP POST requests, the /fakeurl.htm URI, the NetSupport User-Agent, CMD=ENCD messages, and encoded-looking data.

The PCAP alone does not prove that the external IP was an attacker or that the internal host was compromised.

The appropriate assessment is:

Potentially suspicious network communication requiring further investigation.

Recommended Next Steps

In a real SOC environment, further investigation would include:

Checking whether NetSupport is authorized on the host
Examining running processes
Reviewing Windows Event Logs
Checking firewall and proxy logs
Searching for other hosts communicating with the external IP
Determining when the communication began
Isolating the host if unauthorized remote-access software is confirmed
Limitations

This investigation was based on network traffic contained in the PCAP.

Endpoint logs, running processes, installed software, EDR data, firewall logs, and filesystem evidence were not available.

Therefore, the investigation cannot independently confirm the exact process responsible for the communication or establish the complete scope of a potential compromise.

Skills Demonstrated
Wireshark
PCAP Analysis
Network Traffic Analysis
DNS Analysis
HTTP Analysis
HTTP POST Investigation
HTTP Stream Analysis
IOC Identification
Evidence Collection
SOC Investigation
Incident Documentation
Project Outcome

This project demonstrates the ability to analyze raw network traffic and convert it into a structured security investigation.

The investigation identified potentially suspicious communication from an internal host to an external endpoint and documented the relevant evidence, indicators, analysis, limitations, and recommended next steps.

Final Assessment

10.2.28.88 generated potentially suspicious HTTP communication with 45.131.214.85.

Further endpoint investigation would be required to determine whether the communication was legitimate or malicious.

Detailed Investigation

For the complete investigation methodology, evidence, analysis, and findings, see:

Investigation Report


**That's your README.** Save it as exactly:

```text
README.md

Your two main documents are now clear:

README.md
        ↓
Short, recruiter-friendly project overview

Investigation-Report.md
        ↓
Full detailed investigation
