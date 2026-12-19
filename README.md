# Suricata NIDS — Network Intrusion Detection System

A Network-Based Intrusion Detection System (NIDS) built with **Suricata**, an open-source threat detection engine. It watches network traffic, detects suspicious or malicious activity, and creates alerts so the activity can be checked and analysed.

This project was built during my Cyber Security internship at CodeAlpha.

> Full setup notes, commands and test results are in [README_SURICATA.md](README_SURICATA.md).

## What it does

- Monitors network traffic in real time
- Detects attacks and suspicious activity using rules
- Generates alerts in `fast.log` and structured logs in `eve.json`
- Can send alerts to a SIEM such as Wazuh or Splunk for central monitoring

## Tools used

- Suricata (IDS engine)
- Kali Linux / Ubuntu
- Wireshark and tcpdump (traffic analysis)
- Nmap and hping3 (testing attacks)
- Wazuh / Splunk (optional SIEM integration)
- Python (optional log parsing)

## How it works

1. Suricata listens on a network interface and inspects packets.
2. Custom rules in `/etc/suricata/rules/local.rules` match attack patterns, for example ICMP floods, port scans and brute-force attempts.
3. When a rule matches, Suricata writes an alert to `fast.log` and `eve.json`.
4. The alerts can be forwarded to Wazuh or Splunk, where they are shown on a dashboard for monitoring.

## Example custom rules

```text
alert icmp any any -> $HOME_NET any (msg:"ICMP Flood Detected"; sid:1000001; rev:1;)
alert tcp any any -> $HOME_NET 22 (msg:"SSH Brute Force Attempt"; sid:1000002; rev:1;)
alert tcp any any -> $HOME_NET any (msg:"Port Scan Detected"; flags:S; sid:1000003; rev:1;)
```

## Testing

- ICMP flood test with `ping -f`
- Port scan test with `nmap -sS <target-ip>`
- SSH brute-force test with Hydra
- Check alerts with `tail -f /var/log/suricata/fast.log`

## Author

Zahra Bibi — Cyber Security & Digital Forensics student at The Islamia University of Bahawalpur.

Portfolio: https://zahra-bibi.netlify.app
