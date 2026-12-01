# SOC Analyst Portfolio — Wazuh & Splunk Lab

## About Me
SOC Analyst with hands-on experience in SIEM deployment, custom detection engineering, log parsing, and incident response. I have built a comprehensive home lab to simulate real-world attacks, build detection rules mapped to MITRE ATT&CK, and automate responses.

## Lab Environment
- **SIEMs:** Wazuh 4.14.7 (Primary), Splunk Enterprise (Secondary)
- **Attacker:** Kali Linux
- **Target:** Kali (localhost)
- **Web Server:** Apache2
- **Honeypot:** Cowrie (Docker, Port 2222)
- **Alerting:** Discord Webhook Integration
- **Log Ingestion:** `auth.log`, `cowrie.json`

---

## 🎯 Core Detections (Project Highlights)

| # | Detection | Rule ID | MITRE | Screenshot |
|---|-----------|---------|-------|------------|
| 1 | SSH Brute Force | 100001, 100002 | T1110 | [View](screenshots/01/alert.png) |
| 2 | Nmap Port Scan | 100003 | T1046 | [View](screenshots/02/alert.png) |
| 3 | Cowrie Honeypot Login | 100500, 100501, 100502 | T1078, T1110 | [View](screenshots/03/alert.png) |
| 4 | Active Response (Auto-Block) | firewall-drop | T1110 | [View](screenshots/04/alert.png) |
| 5 | Discord Alerting | Webhook Integration | — | [View](screenshots/05/alert.png) |

*(Note: Total 37+ detections were built and tested during this lab, including advanced web attacks, file integrity monitoring, and correlation rules. Full list available in `/rules/local_rules.xml`)*

---

## 🏗️ Honeypot Architecture (Cowrie + Wazuh)

Deployed a Dockerized Cowrie SSH Honeypot integrated with Wazuh to capture and analyze attacker behavior in real-time.

**Architecture Flow:**
1. **Attacker** → SSH attempts to Cowrie (Port 2222).
2. **Cowrie** → Generates JSON logs (`cowrie.json`) for every action.
3. **Wazuh** → Ingests via `localfile` (log format: JSON).
4. **Custom Decoder** → `0001-cowrie_decoders.xml` parses the JSON.
5. **Custom Rules** → 100500-100502 trigger alerts (Level 8).

**Key Technical Challenges Solved:**
- **Decoder Priority:** Fixed default JSON decoder overriding custom decoder by renaming to `0001-cowrie_decoders.xml`.
- **Parent Decoder Failure:** Solved JSON logs lacking `program_name` by creating a standalone decoder.
- **Permissions:** Fixed `wazuh` user permissions on `cowrie.json` (`chown wazuh:wazuh`).

---

## ⚙️ Detection Engineering & Tuning

One of the most critical aspects of SOC operations is noise reduction. I tuned the Wazuh rules to eliminate false positives:

| Metric | Before Tuning | After Tuning | Improvement |
|--------|---------------|--------------|-------------|
| alerts.log size | 131 MB | ~50 KB | **99.96%** |
| Alerts per day | 59,476 | ~120 | **99.8%** |
| Rule 100005 fires | 41,121 | 0 | **100%** |

---

## 🚨 Active Response (Defense-in-Depth)

Implemented a multi-layer defense mechanism using Wazuh Active Response.

**Complete Attack Chain:**
Failed Login (100001) → Brute Force Detected (100002) → **IP Blocked** (firewall-drop, 600s) → Successful Login (5715) → **Brute Force SUCCESS** (100100) → **IP Blocked** (180s) + **Account Disabled** (disable-account).

---

## 📊 Splunk — Secondary SIEM (In Progress)

Started exploring Splunk Enterprise to build multi-SIEM familiarity.
- **Status:** Splunk installed, basic alerts created, and dashboard built.
- **Next Steps:** Ingesting Cowrie Honeypot logs into Splunk for cross-SIEM detection comparison.

---

## 📁 Incident Reports

| # | Report | Attack Type | Alerts | Link |
|---|--------|-------------|--------|------|
| 1 | SSH Brute Force | Brute Force | 19 | [Markdown](reports/01-ssh-brute-force.md) / [PDF](reports/01-ssh-brute-force.pdf) |
| 2 | Nmap Port Scan | Recon | 7 | [Markdown](reports/02-nmap-port-scan.md) / [PDF](reports/02-nmap-port-scan.pdf) |
| 3 | Cowrie Honeypot | Honeypot | 2 | [Markdown](reports/03-cowrie-honeypot.md) / [PDF](reports/03-cowrie-honeypot.pdf) |
| 4 | Active Response | Auto-Block | 100+ | [Markdown](reports/04-active-response.md) / [PDF](reports/04-active-response.pdf) |
| 5 | Discord Alerting | Real-Time Alert | 50+ | [Markdown](reports/05-discord-alerting.md) / [PDF](reports/05-discord-alerting.pdf) |

---

## 🛠️ Skills Demonstrated
- **SIEM:** Wazuh, Splunk (Basic)
- **Detection:** Custom XML Rules, JSON Decoders, MITRE ATT&CK Mapping
- **Automation:** Active Response, Python Scripting, Webhooks (Discord)
- **Analysis:** Incident Response, Rule Tuning (99.8% noise reduction), Root Cause Analysis

## Contact
- **GitHub:** Lekhraj Dheerani
- **LinkedIn:** [Lekhraj Dheerani](https://www.linkedin.com/in/lekhraj-dheerani-910a91285/)
