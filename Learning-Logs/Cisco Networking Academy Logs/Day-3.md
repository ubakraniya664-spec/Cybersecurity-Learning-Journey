# Day 03 - Protecting your Data and Privacy (Module 3)

**Date:** 20 December 2026  
**Platform:** Cisco Networking Academy  
**Course:** Introduction to Cybersecurity (v3.0)  
**Module:** Module 3 - Protecting your Data and Privacy  
**Assessment Result:** 92% (12 questions; Initial Knowledge Check Baseline: 71)

## Sections Completed
- [x] 3.1 Protecting Your Devices and Network (9/9)
- [x] 3.2 Data Maintenance (5/5)
- [x] 3.3 Who Owns Your Data? (7/7)
- [x] 3.4 Safeguarding Your Online Privacy (5/5)
- [x] 3.5 Discover Your Own Risky Online Behavior (6/6)
- [x] 3.6 Module 3 Quiz (Score: 92%)

---

## 1. Protecting Your Devices and Network (Section 3.1)

### Device Security Habits (3.1.1 and 3.1.2)
Securing endpoints relies on stacking basic controls rather than depending on a single tool:

| Control | How It Helps | Practical Action |
| :--- | :--- | :--- |
| **Firewall** | Filters incoming and outgoing network traffic to block unauthorized access | Keep a software firewall (host OS) or router hardware firewall turned on and updated |
| **Antivirus & Antispyware** | Scans files, downloads, and email attachments for viruses, spyware, and unwanted pop-ups | Install reputable protection software and download programs from trusted vendor sites |
| **OS & Browser Settings** | Reduces exposure to known operating system and browser flaws | Set security levels to medium or higher and apply vendor patches regularly |
| **Device Lock & Encryption** | Protects local files and synced cloud accounts if a laptop or phone is lost or stolen | Require a login password/PIN, encrypt sensitive stored data, and avoid keeping unnecessary sensitive files on mobile devices (since a compromised device can expose iCloud or Google Drive) |

### Home Wireless Security (3.1.3)
- **SSID Management:** Wireless devices connect via a Service Set Identifier (SSID). Hiding the SSID broadcast can reduce casual visibility, though it is not strong security on its own.
- **Change Defaults:** Attackers commonly know manufacturer-preset SSIDs and default router admin passwords, so both should be changed during initial setup.
- **Wireless Encryption:** Enable WPA2 (or WPA3 where devices support it) to encrypt Wi-Fi traffic, keeping in mind that even WPA2 can remain vulnerable if paired with weak passwords or outdated firmware.
- **Unused Radios:** Turn off wireless features such as Bluetooth when they are not actively needed.

### Public Wi-Fi Risks (3.1.4)
- Open hotspots lack traffic encryption between your device and the access point, exposing data to interception and on-path attacks.
- Avoid accessing sensitive accounts (banking, email admin, or personal documents) over public Wi-Fi unless protected by an encrypted connection such as a VPN and HTTPS.
- Confirm the exact network name with the venue before connecting to reduce the risk of joining a rogue hotspot, and keep file sharing and auto-connect disabled.

### Password Security, Passphrases, and Guidelines (3.1.5 to 3.1.9)
Reusing one password across services means a single breach can compromise several accounts. A **password manager** helps solve this by storing and encrypting unique credentials per site.

- **Strong Password Basics (3.1.6):** Avoid dictionary words (in any language), names, common misspellings, usernames, or computer/account names. Use longer strings (more than 10 characters) with mixed characters where appropriate.
- **Passphrases (3.1.7):** Instead of a short, hard-to-remember string, combine several words into a meaningful sentence or phrase (avoiding famous quotes, lyrics, or poems) and optionally add numbers or symbols. Length dramatically raises brute-force cracking time.
- **Modern NIST-Aligned Guidelines (3.1.8):**
  - Support a minimum length of at least 8 characters and allow long passphrases (64+ characters where feasible).
  - Block common, breached, or context-specific passwords (such as `password`, `abc123`, usernames, or service names) using deny lists.
  - Avoid forcing arbitrary composition rules (mandatory uppercase, symbols, or digits) unless a specific risk requires it.
  - Accept spaces and printable Unicode characters, and allow users to reveal their password while typing to reduce entry mistakes.
  - Avoid password hints, weak knowledge-based security questions, and routine forced expiration unless compromise is suspected.
  - Pair authentication with rate limiting, anomaly detection, and multi-factor authentication (MFA).

---

## 2. Data Maintenance (Section 3.2)

### Encryption (3.2.1 and 3.2.2)
- **What It Does:** Converts readable data (plaintext) into an unreadable form (ciphertext) so only an authorized person holding the decryption key or password can view it.
- **Key Limit:** Encryption does not stop someone from copying a file or intercepting packets in transit; it protects **confidentiality** by making captured data unusable without the key.
- **Windows File-Level Example (EFS):** Encrypting File System (EFS) allows encrypting individual files or folders under NTFS on Windows (`Right-click -> Properties -> Advanced -> Encrypt contents to secure data`). EFS-encrypted entries appear in green and can typically be opened only by the encrypting user account. *(For full-disk protection on lost laptops, tools such as BitLocker on Windows Pro encrypt the entire drive rather than single folders.)*

### Backups (3.2.3)
- Encryption protects confidentiality, while **backups** protect **availability** against hardware failure, theft, accidental deletion, or ransomware.
- Keeping separate copies outside the main device (for example, an external drive stored offline alongside encrypted cloud storage) ensures recovery remains possible if the primary machine fails.

### Permanent Data Deletion (3.2.4 and 3.2.5)
Normal deletion and emptying the Recycle Bin usually remove only the file system pointer, leaving raw data on the storage drive until new files overwrite those blocks.

| Method | How It Works | Typical Use Case |
| :--- | :--- | :--- |
| **Overwriting / Secure Wiping** | Writes random or zeroed data patterns over existing disk sectors | Reusing traditional magnetic hard drives (HDDs) safely |
| **Degaussing** | Exposes magnetic media to a strong magnetic field to erase stored data | Retiring magnetic HDDs or backup tapes |
| **Physical Destruction** | Shredding, crushing, or drilling storage media | Permanently retiring sensitive or damaged drives |
| **Cryptographic / Secure Erase** | Erases encryption keys or triggers controller-level reset | Preferred approach for modern SSDs where wear leveling limits standard multi-pass overwriting |

---

## 3. Who Owns Your Data? (Section 3.3)

### Agreements and Data Governance (3.3.1 to 3.3.4)
- **Terms of Service (ToS):** The legal agreement between you and an online platform covering acceptable use, account rules, liability limits, and rights over content you upload or post.
- **Data Use / Privacy Policy:** Outlines exactly what information a service collects (profile details, usage activity, device metadata, location), how it is stored or analyzed, and whether it is shared with third parties or advertisers.

### Managing Privacy Before and After Signup (3.3.5 to 3.3.7)
- Read key sections of a platform's ToS and data policy before creating an account, especially for free apps where user data often funds the service.
- Review default **privacy settings** immediately after signup: tighten post visibility, disable unnecessary location tracking, and opt out of data-sharing toggles where possible.
- Share only the minimum personal information a service genuinely requires.

---

## 4. Safeguarding Your Online Privacy (Section 3.4)

### Two-Factor Authentication (3.4.1)
Requires two separate verification categories before granting access, meaning a stolen password alone is not enough:
- **Something you know:** Password, passphrase, or PIN.
- **Something you have:** Authenticator app code, hardware security key, smart card, or mobile device.
- **Something you are:** Biometric factor such as a fingerprint or facial scan.

*(Connecting back to Module 2's Man-in-the-Mobile risk, authenticator apps or hardware security keys are generally safer than SMS one-time codes.)*

### Open Authorization / OAuth (3.4.2)
- An open standard protocol that lets you grant a third-party app or website limited access to resources (or sign in using an existing account such as Google or GitHub) **without sharing your primary password**.
- Best practice: inspect the exact permission scopes requested on the consent screen and periodically revoke access for apps you no longer use.

### Social Sharing, Spoofing, and Browser/Email Privacy (3.4.3 to 3.4.5)
- **Social Sharing (3.4.3):** Avoid publicly posting personal details (birthdates, home address, real-time travel plans, school or pet names) that help attackers guess passwords, bypass security questions, or craft convincing spear-phishing messages. Choose neutral usernames that do not reveal your full name, address, email prefix, or workplace role.
- **Don't Get Spoofed (3.4.4):** Forged email sender addresses, lookalike domains, and spoofed caller IDs imitate trusted people or organizations. Inspect full addresses and actual destination URLs before clicking or replying, and verify urgent requests over a separate trusted channel.
- **Email and Web Browser Privacy (3.4.5):** Regularly review browser extensions, limit third-party cookies/trackers, check for HTTPS on login or form pages, and recognize that **incognito/private mode** mostly stops local history, cookies, and form data from staying on the device; it does not hide traffic from your ISP, Wi-Fi administrator, or destination websites.

---

## 5. Risky Online Behavior Scenarios Reviewed (Section 3.5)

| Scenario | Prompt Covered | Core Risk & Module Tie-In |
| :--- | :--- | :--- |
| **3.5.1** | What information should you share on social media sites? | Oversharing personal data fuels identity theft, password guessing, and targeted phishing |
| **3.5.2** | Creating a new online account: what password do you use? | Reused or weak passwords expose accounts to credential stuffing and brute-force attacks |
| **3.5.3** | Connecting to an open Wi-Fi hotspot | Unencrypted traffic can be intercepted or manipulated (On-Path / MitM attacks from Module 2) |
| **3.5.4** | Downloading a trial version of a program | Untrusted or unofficial download sites often bundle spyware, adware, or Trojan installers |
| **3.5.5** | Pop-up telling you to download a diagnostics program | Classic **scareware** tactic using fear-based warnings to trick users into installing malware |
| **3.5.6** | Clicking on links in an email | **Phishing** and URL **spoofing** leading to fake login pages or malware downloads |

---

## Key Takeaways
- Layered protection works best: patching, firewalls, antivirus, unique passphrases, encryption, backups, and MFA all limit the blast radius if one control fails.
- Standard file deletion leaves recoverable data behind; sensitive drives require overwriting, degaussing, secure erase (for SSDs), or physical destruction before disposal.
- Encryption protects **confidentiality** (even if data is intercepted or stolen), whereas backups protect **availability** (if a device dies or gets hit by ransomware).
- Everyday habits from Section 3.5 map directly back to Module 2 threats: open Wi-Fi links to MitM, fake diagnostics pop-ups link to scareware, and unexpected email links link to phishing/spoofing.
- OAuth cuts down password reuse across third-party apps, provided permission scopes are checked and unused tokens are revoked.

## Areas to Revise
- Keep **encryption** (confidentiality) clearly separated from **backups** (availability) and **hashing** (integrity from Module 1).
- Review how **NIST-aligned password rules** favor length, deny lists, and MFA over forced complexity and arbitrary periodic resets.
- Remember the practical limits of **private/incognito browsing** and **SMS-based 2FA** compared to VPNs and authenticator apps.

## Evidence
![Module 3 Completion and Quiz Result - 92%](../../Screenshots/C3.6.PNG)

## Next Step
- Begin **Module 4: Protecting the Organization** in Cisco Networking Academy (aiming to wrap up Modules 4, 5, and the Final Exam by Saturday, 26 Dec).
