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
<ol>
  <li>Centralized security log management</li>
  <li>Real-time network intrusion detection</li>
  <li>Malware detection using YARA rules</li>
  <li>File integrity monitoring</li>
  <li>Threat hunting</li>
  <li>MITRE ATT&CK mapping</li>
  <li>Automated security alerting</li>
</ol>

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

## Testing and validation
## References
* [wazuh server setup](https://documentation.wazuh.com/current/installation-guide/wazuh-manager/index.html)  
* [wazuh-agent-setup](https://documentation.wazuh.com/current/installation-guide/wazuh-agent/wazuh-agent-package-linux.html)
