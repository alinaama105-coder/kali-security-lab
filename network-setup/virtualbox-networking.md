# VirtualBox Network Setup

## Objective

Create a Kali Linux lab with internet access and a separate host-only network for security testing.

## Configuration

### Adapter 1 - NAT
Used for normal internet connectivity.

Kali NAT IP observed during the lab:

`10.0.2.15`

### Adapter 2 - Host-only
Used for isolated communication between lab systems.

Host-only network:

`192.168.56.0/24`

OWASP Juice Shop was reachable during the lab at:

`http://192.168.56.102:3000`

## Why Two Adapters?

The NAT adapter allowed Kali to reach external resources when required, while the host-only adapter provided a controlled network for lab traffic and IDS monitoring.

## Skills Practised

- VirtualBox virtual networking
- NAT vs host-only networking
- IP addressing
- Interface identification
- Isolating security-lab traffic
