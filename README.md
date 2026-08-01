# SentinelAI-SOC-Autonomous-AI-Driven-SOC
AI-powered autonomous SOC for real-time threat detection, threat correlation, risk scoring, port security, and intelligent response.
# SentinelAI-SOC

An AI-powered Security Operations Center (SOC) that detects real-world
cyber attacks in real time, calculates a threat score, maps every
incident to the MITRE ATT&CK framework and Cyber Kill Chain, and
automatically responds — blocking malicious IPs or terminating malicious
processes — with zero manual intervention.

Built as a final-year cybersecurity project / hackathon submission.

---

## Features

- **10 attack detectors** across three monitoring surfaces:
  - **Network traffic** (via Scapy packet sniffing): port scan, SYN
    flood, DoS
  - **System logs** (`/var/log/auth.log`): brute force, password spray,
    privilege escalation
  - **Running processes**: reverse shell, suspicious process (netcat,
    socat, Metasploit tooling)
  - **File system**: file integrity monitoring (SHA-256 hashing)
  - **Listening ports**: unknown/unexpected service detection
- **Confidence-weighted AI threat scoring** (0-100) per incident
- **Automatic MITRE ATT&CK technique + Cyber Kill Chain stage mapping**
  on every incident, no manual tagging
- **Unified automated response pipeline** — every detector funnels
  through a single incident handler that decides: block the source IP
  (iptables), kill the malicious process, or flag for human review,
  based on the computed threat score and attack type
- **Adaptive / self-learning scoring layer** — tracks each attacker IP's
  own behavioral baseline over time using an online statistical model
  (Welford's algorithm), flagging deviation from that IP's normal
  activity rather than relying on fixed thresholds alone
- **Live web dashboard** (Flask) — real-time incident table, attack
  statistics, severity breakdown, threat score timeline, top attacker
  IPs, blocked IP list, MITRE/kill chain mapping panel, live system
  health (CPU/RAM/disk), and real-time alert popups
- **Email alerting** via Gmail SMTP for high-severity incidents
- **SQLite persistence** for all incidents and blocked IPs

---

## Architecture

```
Network Traffic / Logs / Processes / Files
                |
         [ Monitors ]  (continuous background threads)
                |
         [ Detectors ]  (attack-specific pattern matching)
                |
    [ AI Threat Engine ]  (scoring + MITRE/kill chain mapping)
                |
    [ Incident Handler ]  (single funnel — the only entry point)
                |
       +--------+--------+--------+--------+
       |        |        |        |        |
    SQLite   Email    Firewall  Process   Logger
                       (block)   Killer
                                            |
                                      [ Dashboard ]
```

Every detector returns a standardized `DetectionEvent` object
(`detectors/base.py`). No detector ever touches the database, sends
email, or executes a firewall/process command directly — everything
flows through `response/incident_handler.py::handle_incident()`.

---

## Detected Attack Types

| Attack | Detection Source | MITRE Technique | Kill Chain Stage | Response |
|---|---|---|---|---|
| Brute Force | auth.log | T1110.001 | Delivery | Block IP |
| Password Spray | auth.log | T1110.003 | Delivery | Block IP |
| Port Scan | Network (Scapy) | T1046 | Reconnaissance | Block IP |
| SYN Flood | Network (Scapy) | T1499.001 | Impact | Block IP |
| DoS | Network (Scapy) | T1499 | Impact | Block IP |
| Reverse Shell | Process list | T1059 | Installation | Kill Process |
| Suspicious Process | Process list | T1219 | Installation | Kill Process |
| Privilege Escalation | auth.log | T1548 | Actions on Objectives | Alert Only |
| File Integrity Violation | File hash | T1565 | Actions on Objectives | Alert Only |
| Unknown Port | Listening ports | T1571 | Command & Control | Alert Only |

---

## Tech Stack

- **Backend:** Python 3.10+, Flask
- **Detection:** Scapy (packet sniffing), psutil (process/system
  inspection), regex-based log parsing
- **Database:** SQLite
- **Frontend:** HTML/CSS/JS, Chart.js
- **Alerting:** SMTP (Gmail App Password)
- **Firewall integration:** iptables

---

## Project Structure

```
SentinelAI-SOC/
├── app.py                    # Main entry point — Flask app + all monitor threads
├── config.py                 # Central configuration (loads from .env)
├── .env.example               # Template for required environment variables
├── requirements.txt
├── ai/
│   ├── threat_engine.py      # Scoring + MITRE/kill chain enrichment
│   ├── mitre_mapping.py      # Attack -> MITRE technique lookup table
│   └── adaptive_scoring.py   # Self-learning per-IP behavioral baseline
├── database/
│   └── db.py                 # SQLite schema + all data access functions
├── detectors/
│   ├── base.py                # DetectionEvent shared contract
│   ├── brute_force.py
│   ├── password_spray.py
│   ├── port_scan.py
│   ├── syn_flood.py
│   ├── dos.py
│   ├── reverse_shell.py
│   ├── suspicious_process.py
│   ├── privilege.py
│   ├── file_integrity.py
│   └── unknown_port.py
├── monitors/                  # Background threads driving the detectors
│   ├── log_monitor.py
│   ├── network_sensor.py
│   ├── process_monitor.py
│   ├── port_monitor.py
│   └── file_monitor.py
├── response/
│   ├── incident_handler.py    # THE single funnel every detector uses
│   ├── firewall.py            # iptables block/unblock
│   ├── email_alert.py
│   ├── process_killer.py
│   └── logger.py
├── dashboard/
│   ├── dashboard_data.py      # Data layer between SQLite and the UI
│   ├── templates/dashboard.html
│   └── static/js/alerts.js
└── attacks/                    # Attack simulation scripts (run from attacker machine)
```

---

## Installation

See [INSTALLATION.md](INSTALLATION.md) for full setup instructions.

---

## Novelty / What Makes This Different

The individual detection techniques (SYN counting, port counting, log
regex, file hashing) are well-established approaches. What's novel here
is the complete, safety-engineered, end-to-end **autonomous system**:

1. **A single unified response pipeline** — every detector, regardless
   of source (packet, log, process, file), funnels through one
   `handle_incident()` function that makes the block/kill/alert decision
   based on a computed threat score, not per-detector hardcoded logic.
2. **Confidence-weighted AI scoring**, not a static severity table — the
   same attack type can score differently based on observed behavior
   intensity.
3. **Automatic MITRE ATT&CK + Cyber Kill Chain mapping** on every
   incident with zero manual tagging.
4. **A genuine adaptive/self-learning layer** on top of the rule-based
   detectors, using an online statistical model to learn each attacker
   IP's individual behavioral baseline over time.

Every detector in this repository was tested against real attack tools
(hydra, nmap, hping3) launched from a separate physical machine — not
simulated data.

---

## Disclaimer

This project is built for educational and defensive security purposes
only (a personal/academic SOC lab). Attack simulation scripts in
`attacks/` are intended to be run only against systems you own or have
explicit permission to test.
