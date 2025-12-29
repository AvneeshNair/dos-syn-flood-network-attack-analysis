# DoS SYN Flood Network Attack Analysis

## Overview
This project documents the analysis of a network intrusion incident involving a Denial of Service (DoS) SYN flood attack against a company web server. The investigation was performed using Wireshark to analyze TCP traffic patterns and identify abnormal behavior impacting website availability.

## Incident Description
Employees reported that the company website was slow to load and eventually returned connection timeout errors. Network monitoring revealed a large number of TCP SYN requests originating from a single unfamiliar IP address and targeting the web server on port 443. The volume of SYN packets overwhelmed the server and prevented it from responding to legitimate traffic.

## Attack Type Identified
- **Denial of Service (DoS) – SYN Flood Attack**
- Traffic originated from a single source, distinguishing it from a distributed denial of service (DDoS) attack.

## Technical Analysis
Under normal conditions, TCP connections are established using a three-way handshake (SYN, SYN-ACK, ACK). In this incident, the attacker sent repeated SYN packets without completing the handshake. The server attempted to respond to each request, consuming available resources and creating a large number of half-open connections.

As the attack continued, the server began sending RST, ACK packets and legitimate users experienced HTTP 504 Gateway Timeout errors. Eventually, the web server stopped responding to valid connection requests, resulting in service unavailability.

## Impact on the Organization
- Website downtime and degraded performance
- Employees unable to access sales and promotional webpages
- Potential loss of revenue and customer trust
- Increased operational burden on IT and security teams

## Mitigation and Prevention (High-Level)
- Temporary IP blocking at the firewall
- Rate limiting and SYN flood protection
- Stateful firewalls and intrusion prevention systems (IPS)
- Traffic monitoring and alerting for abnormal TCP patterns

## Skills Demonstrated
- Network traffic analysis (Wireshark)
- TCP/IP protocol analysis
- Identification of DoS vs DDoS attacks
- Incident documentation and reporting
- Network security fundamentals
