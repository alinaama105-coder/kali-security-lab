# Suricata to Splunk Integration

## Objective

Ingest Suricata security events into Splunk and use the SIEM to investigate IDS activity.

## Components

- Suricata IDS
- `eve.json`
- Splunk Universal Forwarder 9.4.4
- Splunk receiver on port `9997`
- Splunk web interface at `http://localhost:8000`

## Data Flow

```text
OWASP Juice Shop traffic
        |
        v
Suricata IDS
        |
        v
eve.json
        |
        v
Splunk Universal Forwarder
        |
        v
Splunk
        |
        v
Search / Investigation
```

## Result

Suricata `eve.json` events became visible in Splunk, allowing IDS-generated events to be searched and reviewed centrally.

## Skills Practised

- Security log ingestion
- IDS-to-SIEM integration
- Splunk forwarding
- Event searching
- Alert investigation
- Understanding an end-to-end SOC monitoring pipeline
