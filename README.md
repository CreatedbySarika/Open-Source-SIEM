# Open-Source-SIEM

This project implements an open-source SIEM solution for centralized security monitoring, network intrusion detection, malware identification, and security event analysis.

## Technologies
| Technologies      |Purpose
| :---        |    :----  
| Wazuh      | SIEM, log collection, security monitoring, and alert correlation      
| Suricata   | Network intrusion detection (IDS)
| YARA   |Malware detection using pattern-matching rules
| OpenSearch   | Security event indexing, storage, and searching
| Linux  | Hosting and endpoint monitoring

## System Architecture
This Project is setup on Virtalbox using three machines
| Machine | OS |Purpose
|---------|----|-------
| SIEM | Ubuntu - 26.01.1 | Wazuh Server
| SIEM-agent | Ubuntu - 26.01.1| Wazuh agent , Suricata and Yara
| Attacker | Kali | Attack box to attack Attack SIEM-agent
## Key Features
Centralized security log management
Real-time network intrusion detection
Malware detection using YARA rules
File integrity monitoring
Security event correlation
Threat hunting
Security dashboards
Incident investigation
MITRE ATT&CK mapping
Automated security alerting

## Setup

### Wazuh

### Suricata

### Yara

### OpenSearch

## Testing and validation
## References
