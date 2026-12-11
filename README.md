# log-parser
Bash log parsers that turn Linux logs (syslog, auth, kernel, UFW, Nginx, dpkg) into SIEM-ready JSON with automatic risk flagging
# Linux Log Parsing & SIEM-Ready JSON Project

Six Bash parsers that convert raw Linux log files into structured JSON, one event per line, ready to ingest into a SIEM such as Splunk, Elastic Stack or Wazuh.

Each parser targets one log source, normalises the fields (timestamp, host, process, source IP, outcome) and flags high-risk events with a `risk_flag` field. A single script, `run_all.sh`, runs every parser and prints a summary of events per log.

## Log sources covered

| Script | Log source | What it extracts |
|---|---|---|
| 01 | /var/log/syslog | Timestamp, host, service, message |
| 02 | /var/log/auth.log | SSH logins, failed logins, sudo use, user creation, with risk flags |
| 03 | /var/log/kern.log | Kernel, filesystem and hardware events |
| 04 | UFW firewall log | Source and destination IPs, ports, protocol, action |
| 05 | Nginx access log | Client IP, request, status code |
| 06 | /var/log/dpkg.log | Package installs, upgrades and removals |

## Why it matters

Raw logs are hard to search and impossible to alert on. Structured JSON lets an analyst filter by `risk_flag`, count failed logins per IP to spot brute-force attacks, and track firewall blocks and package changes across a server.

Built and tested on an Ubuntu VM in VirtualBox using Bash, awk, grep and sed.
