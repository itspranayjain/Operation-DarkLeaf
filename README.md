# Operation DarkLeaf

## Digital Forensics & Incident Response Investigation

Operation DarkLeaf is a cybersecurity investigation project focused on analyzing network traffic, authentication logs, and disk artifacts to reconstruct a suspected security incident.

## Investigation Scope

- Network traffic analysis using Wireshark and TShark
- Authentication log analysis
- Disk forensic examination
- Deleted artifact recovery
- Attack timeline reconstruction
- MITRE ATT&CK mapping
- Risk assessment and remediation recommendations

## Key Findings

- Three exposed services identified: FTP, SSH, and SMB.
- Suspicious authentication activity involving multiple usernames.
- Unauthorized privilege escalation indicators.
- A suspicious cron-based persistence mechanism.
- Periodic HTTP communication with suspected command-and-control infrastructure.
- A deleted staging artifact referencing potentially sensitive files.

## Technologies Used

- Wireshark
- TShark
- Linux
- Digital Forensics
- Network Forensics
- MITRE ATT&CK

## Project Dashboard

The interactive investigation dashboard is available through the GitHub Pages deployment.

## Evidence and Privacy

This public repository contains selected, sanitized screenshots and a static dashboard. Original forensic images, packet captures, authentication logs, credentials, and the full investigation report are intentionally excluded.

All findings should be interpreted in the context of the available evidence. File staging does not independently establish successful data exfiltration.

## Author

Pranay Jain  
Cybersecurity & Ethical Hacking Enthusiast
