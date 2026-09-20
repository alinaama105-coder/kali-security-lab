# OWASP Juice Shop Detection Testing

## Purpose

OWASP Juice Shop was used as the intentionally vulnerable target application inside the isolated lab.

Lab URL used:

`http://192.168.56.102:3000`

## Detection Exercise

Authentication traffic to the Juice Shop login endpoint was used to test the custom Suricata rule.

Monitored endpoint:

`POST /rest/user/login`

The rule was designed to generate an alert after repeated matching requests reached the configured threshold.

## Monitoring Workflow

1. Generate controlled activity against the lab application.
2. Suricata monitors the lab network.
3. Matching traffic triggers the custom IDS rule.
4. Suricata records the event in `eve.json`.
5. Splunk ingests the event.
6. Review the event in Splunk as part of a SOC-style investigation.

## Scope

All testing documented here was performed against an intentionally vulnerable application in a controlled lab environment.
