# Lab Architecture

## Ubuntu Server 1 – Control & Monitoring

Components:
- MITRE Caldera
- Wazuh Manager
- Wazuh Dashboard

Responsibilities:
- Adversary emulation orchestration
- Endpoint monitoring
- Security event collection
- Detection analysis

## Ubuntu Server 2 – Linux Endpoint

Components:
- Caldera Sandcat Agent
- Wazuh Agent

Responsibilities:
- Execution of emulated activities
- Endpoint telemetry collection
- Security event forwarding
