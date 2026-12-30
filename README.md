# SOC lab: detecting simulated attacks

A small security operations centre (SOC) built with **Wazuh**, tested with attacks launched from **Kali Linux**.

**Team of 5, EPITA, 2025. My role: attack simulation from Kali.**

## Setup

```mermaid
flowchart LR
    K["Kali Linux<br/>attacker"] -->|attacks| T["Fedora Workstation<br/>target + Wazuh agent"]
    T -->|logs| W["Fedora Server<br/>Wazuh in Docker"]
    S["SOC team"] -->|web dashboard| W
```

- **Wazuh Manager, Indexer and Dashboard** ran as a single-node Docker deployment.
- **The Wazuh agent** on the target sent its system logs to the manager.
- **Monitors** in the dashboard watched for each use case and triggered an alert above a set number of events.

## Attacks

The lab covered brute-force login attempts, port scans and reverse shells, using tools such as Nmap and Hydra. I handled the attack simulation from the Kali machine.

## Detection rules

| Use case | How it is detected | Alert when |
|---|---|---|
| SSH logins to users that do not exist | Wazuh rule `5710` | more than 5 per hour |
| Failed `sudo` attempts | Wazuh rule `5404` | more than 3 per hour |
| SSH access from outside the network | `data.srcip` not in `192.168.1.0`, program is `sshd` | more than 2 per hour |
| Programs not on the allowed list | `data.command` compared with a list | 1 or more per hour |

## Why each one matters

| Use case | What it could mean | Related MITRE ATT&CK technique |
|---|---|---|
| Unknown SSH users | An attacker is guessing account names | T1110 Brute Force |
| Failed `sudo` | Someone is trying to gain administrator rights | T1548.003 Sudo and Sudo Caching |
| Outside SSH access | A remote service is exposed | T1133 External Remote Services |
| Unknown programs | Malware or an unapproved tool is running | T1204.002 Malicious File |

## Reducing false alarms

- **Thresholds:** one mistyped password should not wake anyone up, so most alerts need several events.
- **Filtering:** the outside-access rule only looks at `sshd`, which removes unrelated traffic.
- **Priorities:** unknown SSH users were treated as less critical, so that alert did not actively notify the SOC team.

## Limits

- A fifth rule, for unusual outgoing connections, returned no results in the time we had.
- The outside network was simulated, because the lab did not have separate networks.

## Possible improvements

- Collect network data with a tool such as Suricata, to support the outgoing connections rule.
- Alert when a login succeeds after many failures, which is more serious than failures alone.

## Tools

Wazuh, Docker, Kali Linux, Nmap, Hydra, OpenSSH, Fedora
