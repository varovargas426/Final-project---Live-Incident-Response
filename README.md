# Final Project – Live Incident Response

## Overview

This repository contains my final cybersecurity project for 4Geeks Academy.

The project is based on a **Live Incident Response** investigation of a compromised Ubuntu server. The goal was to analyze the active system, identify malicious activity, remove the attacker’s persistence, and restore the server to a safer state.

## Environment

| Item | Value |
|---|---|
| Hostname | `4geeks-server` |
| IP Address | `192.168.1.251` |
| OS | Ubuntu 20.04.6 LTS |
| Methodology | Live Incident Response |
| Analyst | Álvaro Vargas |

## Repository Files


.
├── README.md
├── Incident_Response_Report.pdf
└── Incident_Response_Presentation.pdf
Main Findings

During the investigation, the following indicators of compromise were found:

Unauthorized user account: hacker
Suspicious social engineering message in /home/reports/chat.txt
Malicious script: /home/reports/install.sh
Persistence cronjob: /etc/cron.d/sys-maintenance
Exfiltration script: /usr/local/bin/backup2.sh
Staged archive: /tmp/secrets.tgz
Attacker IP address: 192.168.1.100
Remediation Actions

The following actions were performed:

Blocked outbound traffic to 192.168.1.100
Removed the malicious cronjob
Removed the exfiltration script
Deleted malicious temporary files
Verified the suspicious user was no longer present
Reviewed firewall rules, open ports, and routing table
Recommended disabling FTP and improving server hardening
Skills Practiced
Live Incident Response
Linux server investigation
Cronjob analysis
Persistence detection
Firewall review
Data exfiltration analysis
System remediation
Technical reporting
Conclusion

The investigation confirmed that the server was compromised through a malicious script. The attacker used cron persistence to repeatedly compress and exfiltrate /etc/passwd to an external server.

The malicious artifacts were identified and removed, and the attacker IP was blocked.

Author

Álvaro Vargas
Cybersecurity Student – 4Geeks Academy
