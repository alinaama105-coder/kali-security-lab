# Lab Architecture

```text
                    Internet
                       |
                 VirtualBox NAT
                       |
                 +------------+
                 | Kali Linux |
                 +------------+
                       |
                Host-only Network
                 192.168.56.0/24
                  /           \
                 /             \
        Suricata IDS       OWASP Juice Shop
          monitoring       192.168.56.102:3000
              |
              v
           eve.json
              |
              v
     Splunk Universal Forwarder
              |
           TCP 9997
              |
              v
            Splunk
              |
              v
       Event Investigation
```

## Defensive Workflow

The project demonstrates a simplified security-monitoring pipeline:

**Generate activity -> Monitor traffic -> Detect behaviour -> Collect logs -> Investigate events**

This mirrors the basic flow used in security operations environments while remaining completely contained within a training lab.
