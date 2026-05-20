# Network Forensics Analysis with Wireshark

## Overview
This project involved analyzing a packet capture (PCAP) file using Wireshark to investigate a simulated network reconnaissance attack against an internal server environment. The goal of the project was to identify suspicious traffic patterns, determine attacker behavior and intent, document technical findings, and provide security recommendations through a professional incident analysis report.

## Project Objectives
- Analyze network traffic using Wireshark
- Identify indicators of reconnaissance and scanning activity
- Investigate ICMP, TCP, HTTP, and DNS traffic patterns
- Detect evidence of crafted or automated packets
- Assess attack severity and possible attacker intent
- Develop a professional incident response report with mitigation recommendations

## Table of Contents
1. [PCAP File](OlivetIDS_Capture.pcap)
2. [Analysis Notes](Analysis-Notes.pdf)
3. [Preliminary Report](Preliminary-Report.pdf)
4. [Security Incident Report](Security-Incident-Report.pdf)

## Tools & Technologies
- Wireshark
- TCP/IP Networking
- Packet Analysis
- Network Forensics
- Scapy (referenced during analysis)
- HTTP/DNS Protocol Analysis

## Key Findings: [View Preliminary Report](Preliminary-Report.pdf)
- Identified reconnaissance activity targeting an internal server
- Detected ICMP probe packets containing suspicious payload strings such as `probe` and `recon-ping`
- Observed rapid TCP SYN scanning across multiple common ports
- Determined packets were likely hand-crafted due to:
  - Sequential and unrealistic packet identifiers
  - Non-standard timing intervals
  - Fixed TCP window sizes
  - Linear DNS transaction IDs
  - Inconsistent TTL values
- Confirmed HTTP service exposure on port 80
- Determined attacker behavior was likely automated or script-driven

## Security Recommendations: [View Security Incident Report](Security-Incident-Report.pdf)
- Migrate insecure HTTP services to HTTPS using SSL/TLS
- Configure firewalls to drop suspicious packets instead of rejecting them
- Implement rate limiting and intrusion detection signatures
- Audit web applications for vulnerabilities such as:
  - SQL Injection
  - Cross-Site Scripting (XSS)
  - Directory Traversal
- Investigate internal devices involved in the attack traffic

## Skills Demonstrated
- Network Traffic Analysis
- Cybersecurity Incident Investigation
- Packet Inspection & Protocol Analysis
- Threat Assessment
- Technical Documentation
- Security Reporting
- Analytical Problem Solving

## Learning Outcomes
Through this project, I gained hands-on experience with:
- Analyzing packet captures in Wireshark
- Identifying abnormal network behavior
- Detecting indicators of crafted packets
- Understanding reconnaissance methodologies
- Developing professional cybersecurity reports
- Applying networking and security concepts to real-world scenarios
