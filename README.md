
# Network Traffic Analysis Using Wireshark and Nmap

## About This Project

I worked on this project to understand how different types of network activity appear in packet captures and how a SOC analyst can investigate suspicious traffic.

I used Wireshark to analyze network packets and Nmap to generate controlled scanning activity in a Docker-based lab environment.

My main focus was understanding normal network communication, examining TCP connections, and identifying the traffic patterns created during a port scan.

## Tools and Environment

- Wireshark
- Nmap
- Docker
- Nginx
- macOS
- TCP/IP, DNS, and TLS

## Part 1 - Network Traffic Analysis

I started by analyzing a packet capture containing 1,837 packets.

I used Wireshark to examine different types of network traffic, including:

- TCP connections
- DNS queries and responses
- TLS traffic
- TCP flags and connection behavior

I used Wireshark display filters to isolate specific protocols and understand how network communication works at the packet level.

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

The SYN-ACK response on TCP port 80 indicated that the service was accepting connections.

The RST-ACK responses indicated that the other scanned ports were closed or actively rejected.

I also examined the TCP flags to understand how SYN scanning differs from normal TCP connection establishment.

## Identifying Scanning Activity

One of the main things I learned was how a port scan can be identified by looking at traffic patterns.

In my capture, I observed multiple SYN packets targeting different destination ports within a short period.

By comparing the destination ports and TCP responses, I could identify the scanning behavior and determine which port was open.

This was controlled activity that I generated myself, not an actual attack.

## MITRE ATT&CK Mapping

The scan is consistent with the network service discovery behavior described in MITRE ATT&CK technique T1046.

- Technique: T1046
- Name: Network Service Discovery
- Activity: TCP port scanning

The mapping describes the observed scanning behavior. It does not mean that an attacker compromised the environment.

## What I Learned

This project helped me practice:

- Capturing and analyzing network packets.
- Using Wireshark display filters.
- Understanding TCP SYN, SYN-ACK, and RST-ACK flags.
- Identifying open and closed ports.
- Recognizing network scanning patterns.
- Understanding how Nmap activity appears in packet captures.
- Relating observed network behavior to MITRE ATT&CK.

## Limitations

- All scanning was performed in a controlled lab.
- The 99 closed-port responses and one open-port response describe this specific scan, not every SYN scan.
- The baseline capture and controlled scan capture are separate files.
- The scan results alone do not indicate malicious intent.
- I have not yet implemented a network detection rule using Zeek or Suricata.

## Future Improvements

I plan to expand this project by:

- Using Zeek or Suricata to analyze scanning activity.
- Creating a detection based on repeated connection attempts to multiple ports.
- Comparing normal network activity with scanning traffic.
- Testing additional network services and firewall responses.

## Project Evidence

I will add screenshots of my Wireshark analysis, Docker test environment, and Nmap scan results.

The controlled scan capture will also be included after reviewing it for sensitive information.
