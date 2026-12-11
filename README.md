# 🛡️ Operation DarkLeaf

### Digital Forensics & Incident Response (DFIR) Investigation

🌐 **Live Demo:** https://itspranayjain.github.io/Operation-DarkLeaf/  
💻 **GitHub:** https://github.com/itspranayjain/Operation-DarkLeaf

## 📌 About

Operation DarkLeaf is a practical cybersecurity investigation project focused on network forensics, authentication log analysis, disk forensics, and attack reconstruction.

## 🔍 Key Findings

- Identified exposed FTP, SSH, and SMB services.
- Discovered plaintext FTP credential exposure.
- Investigated suspicious authentication activity.
- Identified privilege escalation and cron-based persistence indicators.
- Analyzed periodic HTTP communication with suspected C2 infrastructure.
- Recovered a deleted staging artifact.

## 🧰 Tools & Technologies

- Wireshark & TShark
- Linux
- Network & Disk Forensics
- Authentication Log Analysis
- MITRE ATT&CK

## 🎯 MITRE ATT&CK Mapping

T1046 · T1110.001 · T1078 · T1548.003 · T1053.003 · T1071.001

## 📸 Investigation Screenshots

![Network Analysis](public/assets/screenshots/phase1-open-ports.png)

![C2 Analysis](public/assets/screenshots/phase1-c2-beaconing.png)

![Disk Forensics](public/assets/screenshots/phase3-disk-hash.png)

![Evidence Correlation](public/assets/screenshots/phase4-evidence-correlation.png)

## 🛡️ Recommendations

- Disable plaintext FTP and rotate exposed credentials.
- Enforce MFA and least-privilege access.
- Monitor authentication and privileged activity.
- Audit cron jobs and outbound network traffic.

## 🔒 Evidence & Privacy

Original forensic images, packet captures, authentication logs, and sensitive investigation materials are excluded from this public repository.

*File staging was identified; successful data exfiltration was not independently established.*

## 👨‍💻 Author

**Pranay Jain**  
Cybersecurity & Ethical Hacking Enthusiast

[GitHub Profile](https://github.com/itspranayjain)

---

<p align="center">🔍 Investigate. Analyze. Correlate. Secure.</p>
