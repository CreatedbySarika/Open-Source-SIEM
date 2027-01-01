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
1. Centralized security log management
2. Real-time network intrusion detection
3. Malware detection using YARA rules
4. File integrity monitoring
5. Threat hunting
6. MITRE ATT&CK mapping
7. Automated security alerting

## Setup


### Wazuh
VM1: Wazuh Manager (Server)

* Hosts the Wazuh server, which is responsible for collecting and analyzing security events.
* Hosts the Wazuh Dashboard, providing a web-based interface for monitoring security alerts and managing the environment.

VM2: Wazuh Agent (Endpoint)

* Runs the Wazuh agent to monitor system activities and collect security-related data.
* The agent is configured with the IP address of VM1 (Wazuh Manager) to establish communication and forward security events for analysis.

### Suricata


### Yara

### OpenSearch
* Wazuh comes with an OpenSearch-based indexing component, so we can easily search, filter, and analyze security logs through the Wazuh Dashboard without installing OpenSearch separately.
* Wazuh Indexer is build on OpenSearch


## Testing and validation
## References
* [wazuh server setup](https://documentation.wazuh.com/current/installation-guide/wazuh-manager/index.html)  
* [wazuh-agent-setup](https://documentation.wazuh.com/current/installation-guide/wazuh-agent/wazuh-agent-package-linux.html)
