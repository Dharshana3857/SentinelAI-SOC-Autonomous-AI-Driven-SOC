# Installation Guide — SentinelAI-SOC

This guide covers setting up SentinelAI-SOC on the **victim/monitoring
machine** (the system being protected) and optionally on a second
machine used only to launch test attacks.

## Requirements

- Ubuntu (or another Debian-based Linux distribution) — required for
  `iptables`, `/var/log/auth.log`, and raw packet sniffing
- Python 3.10+
- Root/sudo access (required for packet sniffing and reading protected
  log files)
- A Gmail account with an **App Password** generated (for email alerts)
  — regular Gmail passwords will not work; 2-Step Verification must be
  enabled on the account first, then generate an App Password under
  Google Account → Security → App Passwords

---

## 1. Clone the repository

```bash
git clone <your-repo-url>
cd SentinelAI-SOC
```

## 2. Create and activate a virtual environment

```bash
python3 -m venv venv
source venv/bin/activate
```

You should see `(venv)` at the start of your terminal prompt.

## 3. Install dependencies

```bash
pip install -r requirements.txt
```

If you hit issues installing Scapy or psutil, ensure build tools are
available:
```bash
sudo apt update
sudo apt install python3-dev build-essential -y
```

## 4. Configure environment variables

Copy the example file:
```bash
cp .env.example .env
```

Edit `.env` and fill in:

| Variable | Description |
|---|---|
| `NETWORK_INTERFACE` | Your network interface name — find it with `ip a`, look for the interface with an active IP |
| `SMTP_USER` | Your Gmail address |
| `SMTP_APP_PASSWORD` | Your Gmail App Password (16 characters, no spaces) |
| `ALERT_EMAIL_TO` | Where incident alerts should be sent (can be same as SMTP_USER) |
| `WHITELISTED_IPS` | Comma-separated IPs that should never be auto-blocked — always include `127.0.0.1,::1` plus this machine's own IP |
| `FIREWALL_DRY_RUN` | `True` = log what would be blocked without running real iptables commands (recommended for testing); `False` = real iptables blocking |

All other thresholds (attack sensitivity, monitoring intervals) have
working defaults in `.env.example` and can be left as-is initially.

Secure the file:
```bash
chmod 600 .env
```

## 5. Ensure SSH is running (needed for brute force / password spray testing)

```bash
sudo systemctl status ssh
```

If not installed:
```bash
sudo apt install openssh-server -y
sudo systemctl enable ssh --now
```

## 6. Add your user to the `adm` group (needed to read auth.log)

```bash
groups $USER
```

If `adm` is not listed:
```bash
sudo usermod -aG adm $USER
```
Log out and back in for this to take effect.

## 7. Initialize the database

```bash
python3 -m database.db
```

Expected output: `Database initialized at: <path>/database/soc.db`

## 8. Run the full system

```bash
sudo venv/bin/python3 app.py
```

You should see all monitor threads start, followed by:
```
[app] Dashboard starting at http://0.0.0.0:5000
```

**Note:** `sudo` is required because packet sniffing needs raw socket
access and file integrity monitoring reads protected files like
`/etc/shadow`.

## 9. Open the dashboard

Visit `http://localhost:5000` in a browser.

---

## Testing With Real Attacks (optional, second machine)

To generate real traffic for testing, use a second machine on the same
network with these tools installed:

```bash
sudo apt update
sudo apt install nmap hydra hping3 netcat-openbsd -y
```

Example test commands (replace `<VICTIM_IP>` with the monitored
machine's actual IP from `ip a`):

```bash
# Brute force
hydra -l root -P /path/to/wordlist.txt ssh://<VICTIM_IP> -t 4

# Port scan
nmap -p 1-200 <VICTIM_IP>

# SYN flood (stop after a few seconds — do not run unattended)
sudo timeout 8 hping3 -S --flood -p 80 <VICTIM_IP>
```

Ready-to-use versions of these scripts are provided in `attacks/`.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| `ModuleNotFoundError` | Virtual environment isn't activated — run `source venv/bin/activate` |
| `TemplateNotFound: dashboard.html` | Confirm you're running `app.py` from the project root, not a subfolder |
| Port 5000 already in use | `sudo lsof -i :5000` to find the PID, then `sudo kill <PID>` or `sudo fuser -k 5000/tcp` |
| Permission denied on packet sniffing | Run with `sudo`: `sudo venv/bin/python3 app.py` |
| No incidents detected during testing | Confirm `NETWORK_INTERFACE` in `.env` matches the output of `ip a`, and confirm the attacking machine's IP is reachable via `ping` |
| Email alerts not sending | Confirm `SMTP_APP_PASSWORD` is a Gmail **App Password**, not your regular account password, and that 2-Step Verification is enabled on the account |

---

## Uninstall / Reset

To wipe all stored incidents and start fresh:
```bash
rm database/soc.db
python3 -m database.db
```

To remove all active firewall blocks:
```bash
sudo iptables -F INPUT
```
