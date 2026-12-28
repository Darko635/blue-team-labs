
# Lab 01: SSH Brute-Force Detection & Automated Mitigation


## 1. Executive Summary

This lab simulates an SSH credential brute-force attack from a Kali Linux attacker virtual machine; against a Debian target virtual machine inside an isolated personal virtual network. The objective was to detect the intrusion across both host-level logs (*systemd-journald*) and network packet captures (*tcpdump*), and then implement automated containment using Fail2Ban.

**MITRE ATT&CK Mapping:** *T1110 – Brute Force*

**Tools Used:** *Kali Linux, Hydra, Debian 12, OpenSSH, tcpdump, journalctl, Fail2Ban*

## 2. Lab Topology

All testing was conducted on an isolated personal VMware NAT/Host-Only subnet *(192.168.241.0/24)*:

*Role	Operating System	IP Address	Interface / Services*

**Target (Blue Team)**

*Debian 12	192.168.241.128	ens32 / OpenSSH Server (TCP/22), Fail2Ban*

**Attacker (Red Team)**

*Kali Linux	192.168.241.129	hydra*


## 3. Attack Simulation & Detection


### Network & Log Monitoring Setup

Before launching the attack, packet capture and real-time service log monitoring were initiated on the Debian target:


### Capture all SSH traffic on interface ens32
```
sudo tcpdump -i ens32 port 22 -w ssh_bruteforce.pcap
```
### Monitor live OpenSSH authentication logs via systemd-journald
```
sudo journalctl -u ssh -f
```
### Simulating the Attack (Kali)

Using a wordlist of common credentials (*passwords.txt*), Hydra executed parallel login attempts against user darko:
```
hydra -l darko -P passwords.txt ssh://192.168.241.128 -t 4
```
![Hydra Attack Simulation](images/01-hydra-attack.png.png)

### Host-Based Detection Findings

![Journalctl SSH Log Spike](images/02-journalctl-logs.png.png)

Reviewing journalctl -u ssh revealed a rapid burst of authentication failures originating from *192.168.241.129* within seconds.

Repeated Failed password for darko from *192.168.241.129* entries.

Corresponding PAM 1 more authentication failure events confirming automated credential guessing rather than normal user mistyping.

## 4. Containment & Mitigation (Fail2Ban)

At this point it was easier to ssh into my debian machine from wsl on my Windows host;

To automatically block brute-force attempts at the firewall level, Fail2Ban was installed and configured in */etc/fail2ban/jail.local* using the systemd journal backend:
```
[DEFAULT]
ignoreip = 127.0.0.1/8 ::1 192.168.241.1

[sshd]
enabled = true
backend = systemd
maxretry = 3
bantime = 600
```

### Verification

After restarting fail2ban and re-running the Hydra attack from Kali, Fail2Ban detected the threshold breach after 3 failed attempts and dynamically jailed the attacker's IP address:
```
sudo fail2ban-client status sshd
```
![Fail2Ban Active Ban](images/03-fail2ban-ban.png.png)

## 5. Key Takeaways & Remediation Hardening

Log + Packet Correlation: Combining journalctl authentication events with tcpdump captures provides complete visibility, confirming both the source IP and the volume of connection attempts.
Production Hardening: Beyond Fail2Ban, production SSH servers should disable password authentication (*PasswordAuthentication no*), enforce SSH key pairs, and restrict administrative access via firewall rules.
