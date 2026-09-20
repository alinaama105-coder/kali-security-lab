# Suricata IDS Setup

## Objective

Use Suricata as the network intrusion detection component of the lab.

## Configuration

Suricata was configured to monitor the host-only lab network used by Kali Linux and OWASP Juice Shop.

A local rule was created to identify repeated HTTP POST requests to:

`/rest/user/login`

The detection threshold was:

- 5 matching attempts
- within 30 seconds
- tracked by source

Rule SID:

`1000001`

## Configuration Validation

The Suricata configuration and rules were checked with:

```bash
suricata -T
```

The configuration test completed successfully during the lab.

## Event Output

Suricata generated JSON event data in:

`eve.json`

This file was then used as the security-data source for Splunk.

## Learning Outcome

This exercise demonstrated how network activity can be converted into a detection event using IDS signatures and then forwarded to a SIEM for investigation.
