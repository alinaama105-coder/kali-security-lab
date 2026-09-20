# Kali Linux Security Monitoring Lab

A hands-on cybersecurity lab built to practise network security monitoring, intrusion detection, SIEM integration, log analysis and SOC-style investigation.

**Learning / lab period:** December 2025 – June 2026 (approximately 6 months of progressive cybersecurity study and hands-on practice). The repository was created later to document the work as a portfolio project.

## Project Overview

This lab combines Kali Linux, Oracle VirtualBox, OWASP Juice Shop, Suricata IDS and Splunk. The goal was to build an isolated environment where web authentication activity could be generated, detected by an IDS and investigated in a SIEM.

## Lab Environment

- Kali Linux x86_64 virtual machine
- Oracle VirtualBox
- NAT networking for internet connectivity
- Host-only networking for isolated lab traffic
- OWASP Juice Shop vulnerable web application
- Suricata IDS
- Splunk
- Splunk Universal Forwarder

## Network Configuration

Kali Linux was configured with two VirtualBox adapters:

- Adapter 1: NAT
- Adapter 2: Host-only network
- Kali NAT IP used during the lab: `10.0.2.15`
- Host-only network: `192.168.56.0/24`
- OWASP Juice Shop used at `192.168.56.102:3000`

This separated lab traffic from the normal network while retaining internet access where required.

## Suricata IDS

Suricata was configured to monitor the host-only lab interface. I created a custom detection rule for repeated login requests to the Juice Shop authentication endpoint:

`POST /rest/user/login`

The rule used a threshold of 5 attempts within 30 seconds to identify repeated authentication activity.

The Suricata configuration was validated with:

```bash
suricata -T
```

## Splunk Integration

Splunk and Splunk Universal Forwarder were configured so Suricata `eve.json` events could be ingested and searched in Splunk.

This created an end-to-end monitoring workflow:

**Web activity -> Suricata detection -> eve.json -> Splunk -> investigation**

## Skills Demonstrated

- Kali Linux administration
- VirtualBox networking
- Network security monitoring
- IDS configuration
- Suricata rule creation and validation
- Security log analysis
- Splunk / SIEM fundamentals
- Alert investigation
- Understanding authentication-related security events

## Repository Structure

- `network-setup/` - VirtualBox and lab networking documentation
- `suricata/` - Suricata configuration and custom detection rule
- `splunk/` - Splunk integration and investigation workflow
- `juice-shop/` - OWASP Juice Shop testing notes
- `docs/` - Architecture and project notes

## Ethics

This project was completed in an isolated lab environment for cybersecurity education and defensive security practice. No testing was performed against systems without authorisation.

## Related Learning

This practical work supported my development in networking, security monitoring and SOC fundamentals alongside Cisco CCST Cybersecurity study.
