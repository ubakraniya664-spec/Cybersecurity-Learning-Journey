# Day 02 - Attacks, Concepts and Techniques (Module 2)

**Date:** 19 December 2026  
**Platform:** Cisco Networking Academy  
**Course:** Introduction to Cybersecurity (v3.0)  
**Module:** Module 2 - Attacks, Concepts and Techniques  
**Assessment Result:** 88% (Initial Knowledge Check Baseline: 79%)

## Sections Completed
- [x] 2.1 Analyzing a Cyber Attack (3/3)
- [x] 2.2 Methods of Infiltration (11/11)
- [x] 2.3 Security Vulnerability and Exploits (5/5)
- [x] 2.4 The Cybersecurity Landscape (2/2)
- [x] 2.5 Module 2 Quiz (Score: 88%)

---

## 1. Analyzing a Cyber Attack (Section 2.1)

### Common Types of Malware (2.1.1 and 2.1.3)
Cybercriminals use malicious software (malware) to steal data, bypass access controls, disrupt services, or take over systems.

| Malware Type | Primary Behaviour | How It Typically Spreads or Operates |
| :--- | :--- | :--- |
| **Spyware** | Tracks online activity, logs keystrokes, and captures sensitive data such as banking credentials | Modifies device security settings; often bundled with legitimate software or Trojans |
| **Adware** | Automatically delivers unwanted advertisements, usually inside a web browser | Often installed alongside free software and frequently paired with spyware |
| **Backdoor** | Allows unauthorized remote access by bypassing normal authentication steps | Installed after initial compromise or embedded by malicious code |
| **Ransomware** | Locks a computer or encrypts its files until a ransom payment is made | Often delivered via phishing attachments or exploited software vulnerabilities |
| **Scareware** | Uses fear-based OS-style warning pop-ups to trick users into running fake fixes | Pushes users to install malware or buy fraudulent security tools |
| **Rootkit** | Modifies the operating system to maintain hidden backdoor access | Can tamper with monitoring and forensics tools to stay undetected |
| **Trojan Horse** | Disguises malicious operations behind an apparently legitimate program | Tricks users into downloading and running it intentionally |
| **Virus** | Malicious code that attaches itself to legitimate executable files or programs | Commonly spreads through USB drives, optical media, network shares, or email |
| **Worm** | Self-replicating malware that spreads independently across networks | Requires no host program; exploits system vulnerabilities to propagate |

### Symptoms of Malware (2.1.2)
Common warning signs that a device may be infected:
- Sudden spikes in CPU usage that slow the device down
- Frequent freezing or system crashes
- Noticeably slower web browsing speeds
- Unexplained network connection problems
- Files being modified or deleted unexpectedly
- Unknown files, programs, or desktop icons appearing
- Unrecognized processes running in the background
- Programs turning off or reconfiguring themselves
- Emails being sent out without the user's knowledge or consent

---

## 2. Methods of Infiltration (Section 2.2)

### Social Engineering (2.2.1)
Manipulating people into giving up confidential information or granting access by preying on helpfulness, authority, vanity, greed, or urgency.
- **Pretexting:** Calling a target and inventing a believable lie (for example, pretending to need personal or financial data to verify identity).
- **Tailgating:** Quickly following an authorized person through a secured door into a restricted physical area.
- **Quid Pro Quo (Something for Something):** Offering a perk or free gift in exchange for personal information or access.

### Denial-of-Service (DoS), DDoS, and Botnets (2.2.2 to 2.2.4)
- **DoS (Denial-of-Service):** Interrupts availability for users, devices, or applications using two main methods:
  - *Overwhelming quantity of traffic:* Flooding a target with more data than it can handle, slowing or crashing the service.
  - *Maliciously formatted packets:* Sending malformed data packets containing errors that the receiver cannot process properly, causing slowdowns or crashes.
- **DDoS (Distributed DoS):** Same disruption goal as DoS, except launched simultaneously from many coordinated, infected hosts ("zombie" computers) controlled by handler systems.
- **Botnet:** A large network (tens or hundreds of thousands) of infected devices controlled through a command-and-control (C2) server. Botnets can send spam, spread malware, run brute-force attacks, or launch DDoS floods, and criminals often rent them out. Defenders such as Cisco route traffic through botnet traffic filters and push updated blocklists (for example, via Cisco Security Intelligence Operations) to alert internal teams.

### On-Path Attacks (2.2.5)
Attackers intercept or alter traffic between two devices (such as a browser and a web server) to steal information or impersonate a legitimate endpoint.
- **Man-in-the-Middle (MitM):** Compromising a device or network path to intercept and capture user data before it reaches its destination, frequently targeting financial information.
- **Man-in-the-Mobile (MitMo):** A mobile-focused variant that infects a phone to quietly exfiltrate sensitive data. For example, malware such as ZeuS can capture incoming two-step verification SMS messages without the user noticing.

### SEO Poisoning (2.2.6)
Attackers abuse Search Engine Optimization (SEO) techniques on popular search terms so malicious websites rank near the top of search results, drawing traffic to sites hosting malware or social engineering lures.

### Wi-Fi Policy and Password Attacks (2.2.7 to 2.2.9)
- **Credential Hygiene (2.2.7):** Internal or private Wi-Fi credentials should not be shared informally just to help someone out; access needs to follow company policy and manager approval.
- **Password Attack Techniques (2.2.8):**
  - *Password spraying:* Trying a few very common passwords across many different accounts to avoid triggering account lockouts.
  - *Dictionary attacks:* Systematically testing words from a dictionary or common wordlists against an account.
  - *Brute-force attacks:* Trying all possible combinations of letters, numbers, and symbols until the right password matches.
  - *Rainbow attacks:* Comparing a stolen password hash against a rainbow table (a large precomputed list of password hashes) to recover the original password.
  - *Traffic interception:* Reading unencrypted or plain-text passwords directly off captured network packets.
- **Cracking Time Exercise (2.2.9):** Ranked passwords from shortest to longest estimated brute-force cracking time based on length, character variety, and predictability: `Password`, `3trawberry`, `K4km9n2R`, `H$1gh#7iD@3`.

### Advanced Persistent Threats (2.2.10)
An APT is a multi-phase, long-term, stealthy campaign aimed at a specific organization or nation for business or political goals. Because APTs require significant skill, customization, and funding, they usually deploy tailored malware designed to remain undetected inside target systems.

### Scenario Check Practice (2.2.11 - @Apollo)
- Stranger asking to hold the secured office door open after forgetting their badge: **Social engineering (tailgating)**
- Repeated "Your connection was interrupted. A network change was detected." error disrupting access: **DoS**
- Clicking the top search result for `@Apollo` and getting redirected to a fake antivirus site: **SEO poisoning**

---

## 3. Security Vulnerabilities and Exploits (Section 2.3)

### Hardware Vulnerabilities (2.3.1)
Flaws rooted in physical chip or memory design:
- **Rowhammer:** Repeatedly accessing ("hammering") a row of RAM capacitors causes electrical interference that can affect neighboring capacitors and corrupt stored data.
- **Meltdown and Spectre:** Side-channel CPU vulnerabilities discovered by Google researchers affecting most CPUs released since 1995. Meltdown allows reading system memory, while Spectre exposes data handled by other applications; both can run repeatedly with little chance of crashing the system.

### Software Vulnerabilities (2.3.2)
Introduced through bugs or tampering in OS or application code.
- **SYNful Knock (Cisco IOS, 2015):** Altered Cisco IOS router images installed on legacy enterprise routers (such as Cisco ISR models) gave attackers covert control to monitor network traffic and infect other devices. Mitigating this requires verifying downloaded IOS image integrity and limiting physical access to authorized personnel.

### Categories of Software Vulnerabilities (2.3.3)
| Category | Description |
| :--- | :--- |
| **Buffer overflow** | Writing more data than a memory buffer can hold, spilling into adjacent memory and potentially causing crashes, data exposure, or privilege escalation |
| **Non-validated input** | Failing to check incoming user data before processing it, allowing crafted or malicious input to break expected application behaviour |
| **Race conditions** | Security flaws occurring when dependent, timed operations happen out of order or at an unintended moment |
| **Weaknesses in security practices** | Poor handling of authentication, authorization, or encryption (for example, emailing plain-text credentials) |
| **Access control problems** | Failing to properly restrict or revoke who can view or modify protected systems and data |

### Software Updates and Security Research (2.3.4)
Regular OS and application patches close known flaws before attackers can exploit them. Because new bugs continue to surface, organizations also rely on third-party researchers and dedicated teams like **Google's Project Zero** to find and report vulnerabilities before widespread exploitation.

### Scenario Check Practice (2.3.5 - @Apollo)
- Network password emailed in plain text with no prompt to change it: **Weakness in security practice**
- Former employees retaining access to the customer database: **Access control problem**
- New users able to log in with an improperly formatted email address: **Non-validated input**

---

## 4. The Cybersecurity Landscape (Section 2.4)

### Cryptocurrency (2.4.1)
Digital currency secured with encryption and managed without central banks or government intermediaries.
1. Owners hold funds in encrypted virtual wallets; transactions between wallets are recorded on a decentralized ledger called a **blockchain**.
2. Roughly every ten minutes (in networks such as Bitcoin), miners use high-end computers to solve mathematical puzzles that verify and secure recent transactions.
3. Once verified, the updated ledger is electronically copied across participants in the blockchain network, completing the transaction.

### Cryptojacking (2.4.2)
Maliciously hiding mining code on a victim's PC, phone, tablet, laptop, or server to use its computing power to mine cryptocurrency without consent. Victims often fail to notice until device performance degrades or hardware strain shows up (high CPU usage, slowness, overheating).

---

## Key Takeaways
- Attackers rarely rely on a single method; social engineering, malware, password attacks, and unpatched flaws often work together to infiltrate systems.
- High CPU usage and sudden slowdowns are useful early clues for both traditional malware and hidden cryptojacking.
- Defending against hardware and software flaws requires two habits at once: keeping patches current and verifying file/image integrity (linking back to the hash checks seen during my TryHackMe log rotation lab).
- Password spraying specifically stays under account lockout thresholds by testing a few common passwords across many accounts, unlike brute-force guessing against one account.

## Areas to Revise
- Keep distinguishing **MitM** (general network/device interception) from **MitMo** (mobile compromise targeting 2FA SMS).
- Keep revising the difference between **buffer overflows**, **race conditions**, and **non-validated input** when reviewing real code or web labs.
- Review **Rainbow attacks** and how hashing/salting defends against precomputed lookup tables.

## Evidence
![Module 2 Completion and Quiz Result - 88%](../../Screenshots/C2.5.PNG)
