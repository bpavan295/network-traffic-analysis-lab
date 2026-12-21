
# Network Traffic Analysis Using Wireshark and Nmap

## About This Project

I worked on this project to get more comfortable analyzing network traffic and understanding how different types of activity appear in packet captures.

I used Wireshark to examine normal network communication and Nmap to generate controlled scanning activity in a Docker-based lab.

My main focus was understanding TCP connections, analyzing packet details, and identifying the traffic patterns created during a port scan.

## Tools and Environment

- Wireshark
- Nmap
- Docker
- Nginx
- macOS
- TCP/IP, DNS, and TLS

## Part 1 - Network Traffic Analysis

I started by analyzing a packet capture containing 1,837 packets.

I used Wireshark to examine different types of traffic, including:

- TCP connections
- DNS queries and responses
- TLS traffic
- TCP flags and connection behavior

I used display filters to isolate specific protocols and understand what was happening at the packet level.

This helped me become more comfortable reading packet details instead of relying only on high-level network information.

## Part 2 - Setting Up a Test Environment

For the second part of the project, I used Docker to create a controlled environment with an Nginx web service.

I used this environment to generate traffic that I could capture and investigate without scanning external systems.

## Part 3 - Controlled TCP Port Scan

I performed a controlled TCP SYN scan using Nmap across 100 ports.

I captured the resulting traffic in Wireshark and analyzed the TCP responses.

### Scan Results

| Observation | Count |
|-------------|-------|
| TCP SYN probes | 100 |
| RST-ACK responses | 99 |
| SYN-ACK responses | 1 |
| Open port identified | TCP/80 |

The SYN-ACK response on TCP port 80 indicated that a service was accepting connections.

The RST-ACK responses indicated that the other scanned ports were closed or actively rejected.

I also examined TCP flags to understand how SYN scanning differs from normal TCP connection establishment.

## Identifying Scanning Activity

One of the main things I learned was how a port scan can be identified by looking at traffic patterns.

In my capture, I observed multiple SYN packets targeting different destination ports within a short period.

By comparing the destination ports and TCP responses, I could identify the scanning behavior and determine which port was open.

This was controlled activity that I generated myself, not an actual attack.

## Packet Capture Analysis

I saved the original controlled scan capture as:

`E2-05-controlled-port-scan.pcap`

The capture contains 211 packets.

### Protocol Breakdown

| Protocol | Packets | Percentage |
|----------|---------|------------|
| TCP | 201 | 95.3% |
| ARP | 10 | 4.7% |
| Total | 211 | 100% |

The 201 TCP packets are consistent with the 100 SYN probes, 100 corresponding responses, and one additional TCP packet.

### Network Endpoints

The capture contained two IPv4 endpoints:

- `172.18.0.2`
- `172.18.0.4`

Both are private addresses used within the Docker network.

### Packet Content Review

Before uploading the capture to GitHub, I checked the traffic using Wireshark.

I reviewed:

- IPv4 endpoints
- Ethernet endpoints
- Protocol hierarchy
- TCP payload data

I used the display filter:

```text id="mwpudv"
tcp.len > 0
```

The filter returned zero packets, indicating that no TCP payload data was present in the capture.

## MITRE ATT&CK Mapping

The observed scan is consistent with the network service discovery behavior described in MITRE ATT&CK technique T1046.

- Technique: T1046
- Name: Network Service Discovery
- Activity: TCP port scanning

This mapping describes the scanning behavior observed in the lab. It does not indicate that the environment was compromised.

## What I Learned

This project helped me practice:

- Capturing and analyzing network packets.
- Using Wireshark display filters.
- Understanding TCP SYN, SYN-ACK, and RST-ACK flags.
- Identifying open and closed ports.
- Recognizing network scanning patterns.
- Understanding how Nmap activity appears in packet captures.
- Relating observed network behavior to MITRE ATT&CK.

One important thing I learned is that packet captures can provide useful evidence about network activity, but the traffic needs to be interpreted in context.

## Challenges and Limitations

- All scanning was performed in a controlled lab.
- The 99 closed-port responses and one open-port response describe this specific scan, not every SYN scan.
- The 1,837-packet baseline capture and the 211-packet scan capture are separate files.
- The scan results alone do not indicate malicious intent.
- I have not yet implemented a network detection rule using Zeek or Suricata.
- The baseline capture is not included in this repository because it may contain unrelated network activity.

## Future Improvements

I plan to expand this project by:

- Using Zeek or Suricata to analyze scanning activity.
- Creating a detection based on repeated connection attempts to multiple ports.
- Comparing normal network activity with scanning traffic.
- Testing additional network services and firewall responses.

## Project Evidence

### Screenshots

I included screenshots from my Wireshark analysis and controlled scanning activity.

[View Project Screenshots](screenshots/)

### Original Packet Capture

I also included the original packet capture from the controlled Nmap scan.

[View Controlled Port Scan PCAP](pcaps/E2-05-controlled-port-scan.pcap)

The capture can be downloaded and opened in Wireshark to review the packets and reproduce the analysis.

## Skills Practiced

Wireshark, Nmap, Docker, Network Traffic Analysis, TCP/IP, DNS, TLS, Packet Inspection, Network Scanning, MITRE ATT&CK, and Security Investigation.
