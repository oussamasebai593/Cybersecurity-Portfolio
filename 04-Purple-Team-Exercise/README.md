# Purple Team Lab: MITRE Caldera & Wazuh SIEM

**Controlled Adversary Emulation and Security Detection Validation**

## Overview

This project implements a controlled Purple Team cybersecurity laboratory using **MITRE Caldera** and **Wazuh SIEM** to emulate selected adversary behaviors and evaluate endpoint security monitoring and detection capabilities.

The objective is to understand how simulated activities are represented in endpoint telemetry, analyzed by Wazuh, and surfaced through security alerts.

## Lab Architecture

The environment consists of two Ubuntu virtual machines deployed in separate network subnets.

- **Ubuntu VM 1:** MITRE Caldera server and Wazuh Manager.
- **Ubuntu VM 2:** Target endpoint running the Caldera Sandcat agent and Wazuh agent.

### Architecture Diagram

![Purple Team Architecture](architecture/purple-team-architecture.png)

## Technology Stack

| Technology | Role |
|---|---|
| MITRE Caldera | Adversary emulation |
| Sandcat Agent | Caldera endpoint agent |
| Wazuh | SIEM and endpoint monitoring |
| Wazuh Agent | Endpoint telemetry collection |
| Ubuntu | Lab operating system |
| MITRE ATT&CK | Behavior classification |

## MITRE ATT&CK Coverage

The laboratory focuses on selected techniques:

| Technique | Description |
|---|---|
| T1078 | Valid Accounts |
| T1548.003 | Sudo Caching |
| T1562.001 | Impair Defenses |

These techniques were studied through controlled laboratory emulation.

## Implementation Workflow

1. Prepare the Ubuntu virtual machines and network environment.
2. Deploy and configure MITRE Caldera.
3. Register the Sandcat agent on the target endpoint.
4. Configure Wazuh Manager and the Wazuh endpoint agent.
5. Execute controlled emulation scenarios.
6. Observe and analyze collected security events.
7. Review Wazuh alerts and notification behavior.
8. Document detection observations and improvement opportunities.

## Observed Results

The laboratory demonstrated communication between the Caldera server and its endpoint agent, as well as endpoint monitoring through Wazuh.

An email notification related to a PAM login session event was also observed and documented.

**Important:** The available evidence does not establish successful detection of every tested ATT&CK technique. Further validation using raw event records, rule IDs, and repeatable test cases is required.

## Evidence

- [Caldera Evidence](evidence/caldera/)
- [Wazuh Evidence](evidence/wazuh/)
- [Alert Evidence](evidence/alerts/)
- [Environment Evidence](evidence/environment/)

## Documentation

- [Full Technical Report](docs/Project-Report.pdf)
- [Lab Architecture](docs/Architecture.md)
- [Testing Methodology](docs/Methodology.md)
- [Findings and Recommendations](docs/Findings-and-Recommendations.md)

## Future Improvements

- Develop and validate custom Wazuh detection rules.
- Build a repeatable detection test matrix.
- Analyze raw endpoint events and rule-level evidence.
- Measure false positives and false negatives.
- Improve alert enrichment and SOC investigation workflows.

## Disclaimer

This project was conducted in an isolated and controlled educational cybersecurity laboratory. All activities were intended for defensive monitoring, detection validation, and security research.

It does not represent an assessment of any external or unauthorized system.
