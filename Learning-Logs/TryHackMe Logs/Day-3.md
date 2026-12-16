# Day 03 - Intro to Logs

**Date:** 16 December 2026  
**Platform:** TryHackMe  
**Room:** [Intro to Logs](https://tryhackme.com/room/introtologs)

## Topics Studied
- Purpose of logs in security monitoring, incident response, troubleshooting, and compliance
- Common log categories and sources across Linux, Windows, web servers, and networks
- Log formats (structured vs. unstructured) and web server log anatomy (Common vs. Combined Log Format)
- Centralised log collection, forwarding (`syslog` / `rsyslog`), and SIEM basics
- Time synchronisation across systems using Network Time Protocol (NTP)
- Log storage tiers (Hot, Warm, and Cold) and automated retention using `logrotate`
- Log parsing, normalisation, correlation, and baselining for analysis

---

## 1. Categories and Sources of Logs
Every operating system, server, and network device records events as logs. Knowing which log source to inspect depends on what happened:

- **Security and Authentication Logs:** Record login attempts (successful and failed), privilege escalation (`sudo`), and account changes (for example, `/var/log/auth.log` or `sshd` logs on Linux, and Windows Security Event Logs).
- **Web and Server Logs:** Track incoming HTTP/HTTPS requests, client IPs, requested URLs, and server errors (such as NGINX or Apache `access.log` and `error.log`).
- **System and Kernel Logs:** Capture operating system events, hardware status, service startups, and crashes (such as `/var/log/syslog` or `/var/log/messages`).
- **Application and Scheduled Task Logs:** Record software-specific activity, database queries, and automated background jobs (such as `cron` logs on Linux).
- **Network and Firewall Logs:** Track allowed and blocked connections, source/destination ports, and DNS queries across network boundaries.

---

## 2. Log Formats and Web Access Log Anatomy
Logs are generated in different structures depending on the tool:
- **Unstructured / Semi-Structured Plain Text:** Human-readable lines separated by spaces or delimiters (common in traditional Linux logs and web server logs).
- **Structured Formats (JSON, XML, CSV):** Organised into clear key-value pairs or tags, making them much easier for automated tools to parse.

### Common Log Format (CLF) vs. Combined Log Format
Web servers typically record traffic using two standard formats:
- **Common Log Format (CLF):** Captures the core request details (client IP, identity, user ID, timestamp, request line, HTTP status code, and response size).
- **Combined Log Format:** Includes every field from CLF plus two additional fields at the end: **Referer** and **User-Agent**. These two fields are especially useful in security investigations to spot automated scanners, suspicious scripts, or malicious links that redirected a user.

### Breakdown of a Combined Log Format Entry
| Field | Example Value | What It Tells an Analyst |
| :--- | :--- | :--- |
| **Client IP Address** | `192.168.1.50` | Which host or network address sent the request |
| **Remote Logname (ident)** | `-` | Legacy client identity field (usually `-` when unused) |
| **User ID** | `frank` | Authenticated username if HTTP authentication was used (otherwise `-`) |
| **Timestamp & Timezone** | `[16/Dec/2026:10:15:32 +0000]` | Exact date, time, and UTC offset when the request arrived |
| **HTTP Request Line** | `"GET /login.php HTTP/1.1"` | HTTP method (`GET`, `POST`), requested resource path, and protocol version |
| **HTTP Status Code** | `200` (or `401`, `403`, `404`, `500`) | Whether the server succeeded, denied access, missed the file, or errored |
| **Response Size (Bytes)** | `4520` | Size of the data returned to the client (unusually large sizes can signal data exfiltration) |
| **Referer** | `"https://example.com/home"` | The page or URL that referred the client to this request |
| **User-Agent** | `"Mozilla/5.0 ..."` | Identifies the client's browser, OS, or automated tool (such as `curl` or `sqlmap`) |

---

## 3. Log Collection, Centralisation, and Time Synchronisation
- **Why Centralisation Matters:** In real environments with dozens or hundreds of machines, logging into each server manually is too slow and risks attackers tampering with local log files. Forwarders and protocols like **`syslog`** and **`rsyslog`** automatically ship copies of logs from endpoints and servers to a central log server or SIEM.
- **Time Synchronisation (NTP):** Servers across different locations can have slightly drifted internal clocks. Using **Network Time Protocol (NTP)** keeps every device synchronised to an accurate time source (usually recorded in UTC). Without NTP, reconstructing the exact order of events during an attack becomes unreliable.

---

## 4. Log Storage Tiers and Rotation
Because logs accumulate rapidly and fast storage is expensive, organisations generally divide log retention into three tiers:

| Storage Tier | Typical Retention Window | Characteristics | Primary Use Case |
| :--- | :--- | :--- | :--- |
| **Hot Storage** | Recent logs (roughly 3 to 6 months) | Fastest search speed, highest storage cost, immediately queryable | Active threat detection, live alerts, and ongoing SOC investigations |
| **Warm Storage** | Mid-term logs (roughly 6 months to 2 years) | Slower query speed, lower cost, still indexed or accessible on demand | Investigating older incidents and spotting long-term patterns |
| **Cold Storage** | Long-term archives (roughly 2 to 5 years) | Compressed, offline or archival storage, lowest cost | Legal compliance, audits, and historical forensics |

### Automated Log Rotation (`logrotate`)
If active log files grow unchecked, they can fill up a server's disk and crash critical services. On Linux systems, **`logrotate`** automates log lifecycle management on a schedule (daily, weekly, or by file size):
1. Renames the current active log file (for example, `access.log` becomes `access.log.1`) and creates a fresh empty log file.
2. Compresses older rotated logs (such as `access.log.2.gz`) to save disk space.
3. Deletes the oldest archives once they pass the configured retention count.

---

## 5. Log Parsing, Normalisation, and Analysis
Raw logs from a firewall, a Linux SSH service, and a web application all format fields differently. Before an analyst or SIEM can investigate efficiently, logs go through structured processing:
- **Parsing:** Splitting a raw text log line into individual, searchable fields (such as extracting `source_ip`, `timestamp`, `username`, and `status_code`).
- **Normalisation:** Mapping parsed fields from different vendors and operating systems into one uniform schema (for example, ensuring both Windows and Linux logs use the exact same field name for `source_ip` and `user`).
- **Correlation:** Connecting related events across multiple log sources to see the full attack chain (such as repeated failed logins in `auth.log` followed by a successful login and an unexpected `cron` job creation).
- **Baselining and Anomaly Detection:** Understanding what normal traffic and login patterns look like so unusual spikes, off-hour logins, or unfamiliar User-Agents stand out quickly.

---

## 6. Hands-On Lab Tasks Practised
| Task / Tool | Purpose | How I Used It |
| :--- | :--- | :--- |
| `tail` & log inspection | View recent and full entries in a log file | Located the `sshd` log in the `websrv-02` directory, inspected recent entries with `tail`, and reviewed full contents to find authentication evidence |
| `logrotate` | Rotate and archive log files based on policy | Forced log rotation on the `sshd` policy, verified the rotated log outputs, and reviewed the recorded hash files used to preserve evidence integrity |

---

## Practical Evidence
### SSH Authentication Log Inspection (`tail`)
![SSH log analysis using tail](../../Screenshots/3.2.PNG)

### Log Rotation & Integrity Verification (`logrotate`)
![Forcing logrotate and verifying rotated hash files](../../Screenshots/3.3.PNG)

### Action Points from Mission Debrief
![Action point on verifying log file paths with ls](../../Screenshots/3.4.PNG)

---

## Key Takeaways
- Inspecting SSH authentication logs with `tail` and full file views is a core step in spotting suspicious logins and brute-force activity.
- Hashing rotated log files during `logrotate` helps verify evidence integrity so investigators know archived logs have not been altered.
- Centralised log forwarding (`rsyslog`) paired with NTP time synchronisation is essential for building accurate cross-system timelines.
- Combined Log Format adds `Referer` and `User-Agent` details that help distinguish normal browser traffic from automated tools or suspicious redirects.

## Challenges / Areas to Improve
- Run `ls` on the target directory to verify log file paths before opening configuration files in an editor, avoiding repeated failed path attempts.
- Keep reinforcing the field differences between Common Log Format and Combined Log Format.

## Next Step
- Briefly revise these logging concepts when fresh, then continue with **Principles of Security** on TryHackMe or **Module 2: Attacks, Concepts and Techniques** in Cisco Networking Academy.
