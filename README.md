# 🛡️ NetworkWalks Cybersecurity Internship — Week 4  
## 🎯 Penetration Testing Project: Medirozaa General Hospital

![Status](https://img.shields.io/badge/Status-Completed-brightgreen)
![Batch](https://img.shields.io/badge/Batch-B084-blue)
![Engagement](https://img.shields.io/badge/Type-Black--Box%20Penetration%20Test-orange)
![Risk](https://img.shields.io/badge/Overall%20Risk-Critical-red)

This repository documents a **five-day, authorized black-box web application penetration test** completed as part of the **NetworkWalks Cybersecurity Internship, Batch B084**.

The assessment targeted the Medirozaa General Hospital web application and focused on reconnaissance, attack-surface discovery, authentication testing, SQL injection exploitation, encrypted PDF password recovery, and sensitive-data exposure analysis.

> ⚠️ **Ethical Use Disclaimer**  
> This project was conducted in a controlled, authorized environment for educational purposes only. All testing was performed with explicit written authorization from NetworkWalks on behalf of the client. Do **not** use any techniques described here against systems without explicit written permission.

---

## 📌 Project Details

| Field | Details |
|---|---|
| **Intern** | Landry Kasapto Semilwo |
| **Intern ID** | NW-084-002 |
| **Batch** | B084 |
| **Target** | `https://medirozahospital.com` |
| **Engagement Type** | Black-box web application penetration test |
| **Duration** | 5 days |
| **Authorization** | Written authorization granted by NetworkWalks on behalf of the client |
| **Milestones** | 4 / 4 completed |
| **Overall Risk Rating** | 🔴 Critical |

---

## 🏁 Milestones Overview

| Milestone | Objective | Status |
|---|---|:---:|
| **M1 — Initial Access** | Gain unauthorized access to the patient portal and retrieve three confidential patient PDF laboratory reports | ✅ Complete |
| **M2 — Encryption Cracking** | Recover the passwords protecting all three encrypted PDF reports | ✅ Complete |
| **M3 — Data Exposure** | Identify and analyze a publicly exposed database backup containing sensitive staff and shareholder information | ✅ Complete |
| **M4 — Penetration Testing Report** | Produce a professional penetration testing report with findings, impact, evidence, and remediation guidance | ✅ Complete |

---

## 🧠 Executive Summary

The assessment identified several significant security weaknesses in the Medirozaa General Hospital web application.

The most critical finding was an **SQL injection vulnerability in the patient login portal**, which allowed authentication bypass and unauthorized access to confidential patient laboratory reports. Three encrypted PDF reports were then downloaded and successfully decrypted after weak passwords were recovered.

A second critical finding involved a publicly accessible SQL database backup discovered in the `/old/` directory. The backup exposed staff salary information, national identification numbers, and shareholder details.

The findings demonstrate how weak input validation, insecure authentication logic, exposed backup files, weak file encryption, and verbose error messages can combine to create a serious data-breach risk.

---

## 🛠️ Tools and Technologies

The assessment was performed using Kali Linux and the following tools:

| Tool | Purpose |
|---|---|
| `whois` | Domain registration and registrar information |
| `whatweb` | Web technology identification |
| `nslookup` | DNS lookups |
| `wafw00f` | Web application firewall detection |
| `dnsrecon` | DNS enumeration, including SOA, NS, MX, A, TXT, and SRV records |
| `curl` | HTTP header fingerprinting and authenticated session replay |
| **Burp Suite** | HTTP request interception, response analysis, and SQL injection testing |
| `gobuster` | Directory and file brute-force enumeration |
| `cewl` | Custom wordlist generation from target content |
| `sqlmap` | Automated SQL injection testing |
| `hydra` | Credential brute-forcing; false positives were documented |
| `pdfcrack` | PDF password recovery |
| **Claude** | Analysis support, troubleshooting, methodology review, and interpretation of technical results |
| **HexStrike** | Offensive-security workflow support, command assistance, and structured testing analysis |

---

## 🔍 Methodology

The assessment followed a structured black-box testing methodology:

1. **Passive reconnaissance** — Domain registration, DNS, registrar, and technology identification.
2. **Active reconnaissance** — HTTP header analysis, website mapping, and technology fingerprinting.
3. **Attack-surface mapping** — Directory, file, and endpoint enumeration.
4. **Vulnerability identification** — Manual testing and automated SQL injection analysis.
5. **Exploitation** — Authentication bypass and retrieval of confidential patient reports.
6. **Encryption cracking** — Password recovery for protected PDF documents.
7. **Data-exposure analysis** — Review of the exposed database backup.
8. **Reporting** — Documentation of findings, impact, evidence, and remediation.

### ⚖️ Testing Constraints

- No social engineering was performed.
- No denial-of-service, resource-exhaustion, or destructive testing was performed.
- Testing was limited to authorized activities.
- All findings were documented for educational and defensive-security purposes.

---

## 🔓 M1 — Initial Access

### 🕵️ Passive Reconnaissance

`whois` identified the domain registrar as Namecheap and revealed the domain’s name servers, creation date, and expiry date.

`dnsrecon` identified SOA and NS records pointing to Namecheap hosting, MX records hosted by `jellyfish.systems`, an A record resolving to `199.188.201.16`, SPF and DMARC TXT records, and a multi-level DNS hierarchy.

### 🎯 Active Reconnaissance

HTTP header fingerprinting using `curl -I` confirmed that the web server was running LiteSpeed. PHP was not exposed at the root level; however, the staff login page leaked PHP version 8.2.33 through the `x-powered-by` header.

Manual browsing identified the following key pages:

- Home
- About
- Doctors
- Contact
- Staff Login: `/staff/login.php`
- Patient Portal: `/patient/login.php`


This was investigated as a possible FUEL CMS rebrand, potentially associated with CVE-2018-16763 and CVE-2018-16762. The possibility was ruled out after analysis showed that the application used `PHPSESSID`, a native PHP session cookie, rather than `ci_session`, which is associated with CodeIgniter and FUEL CMS.

### 🗺️ Attack-Surface Mapping

Both `robots.txt` and `sitemap.xml` returned HTTP 200 responses but did not disclose hidden paths beyond standard site navigation.

Directory enumeration was performed using `gobuster`. The first scan identified the `/old/` directory, which returned an HTTP 301 response. A second scan using `big.txt` and the `--exclude-length` option was used to filter wildcard soft-404 responses.

The `/old/` directory had directory listing enabled through autoindex and contained a publicly downloadable SQL database backup:

```text
/old/mediroza_db_backup_2019.sql
```

During enumeration, certain paths, including `/uploads/` and `/lab-reports/`, returned misleading responses through `curl` because of a JavaScript-based bot-detection layer. Browser verification confirmed that these paths were blocked by an OpenResty WAF.

### 🚨 Vulnerability Identification

#### Staff Login — No SQL Injection Found

Manual single-quote testing, Boolean logic probes, and `sqlmap` testing using direct POST data and the `--random-agent` option were performed against the staff login form. None of the tested parameters appeared vulnerable.

#### Patient Login — SQL Injection Confirmed

Entering a single quotation mark in the username field triggered a raw, unhandled MySQL error:

```text
Warning: mysqli_query(): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near ''' at line 1
```

The patient portal also returned different error messages depending on whether the username existed:

- `Username not found`
- `Incorrect password`

This confirmed username enumeration and the presence of an SQL injection vulnerability.

### 💥 Exploitation — Authentication Bypass

Burp Suite was used to intercept and analyze the patient-login request. Using the confirmed SQL injection vulnerability and the enumerated username, the following payload achieved authentication bypass:

| Field | Value |
|---|---|
| Username |<details><summary>Show</summary> `admin'-- -`</details> |
| Password | `x` — any value |

The `-- -` sequence comments out the remainder of the SQL `WHERE` clause, bypassing the password check entirely.

### ✅ M1 Result

Portal access was gained, and all three confidential patient laboratory reports were retrieved:

| Patient | Lab Reference | Report Date |
|---|---|---|
| S. Dlamini | LR-2024-1187 | 4 November 2024 |
| P. Reddy | LR-2024-1192 | 5 November 2024 |
| E. Thompson | LR-2024-1205 | 6 November 2024 |

---

## 🔐 M2 — Encryption Cracking

All three PDF laboratory reports were downloaded through an authenticated `curl` session using a cookie jar obtained after the SQL injection authentication bypass.

The files were confirmed as genuine PDF documents, each using PDF version 1.4 and containing one page.

The encryption details visible in the `pdfcrack` output were:

```text
V:2, R:3, Length:128 — RC4 128-bit standard security handler
```

### 🧰 Cracking Approach

The password-recovery process was performed using **Claude** together with the **HexStrike MCP server**.

First, hash values were calculated for the three encrypted PDF files located in `/home/kali/Desktop/`:

- `patient_report_1.pdf`
- `patient_report_2.pdf`
- `patient_report_3.pdf`

Claude was then instructed to use the John the Ripper (JTR) tool available through the HexStrike MCP server to attempt password recovery for the three PDF files. The `rockyou.txt` wordlist was specified as the dictionary for the cracking process.

The following approach was used:

1. **Hash calculation** — Claude was asked to calculate the hash values of the three encrypted PDF files.
2. **Password cracking with JTR** — Claude was instructed to use John the Ripper through HexStrike to crack the PDF passwords using `rockyou.txt`.
3. **Iterative testing** — Claude was asked to try different cracking methods and approaches until the files could be unlocked.
4. **Authorization clarification** — When the AI initially refused to assist, the tester clarified that the PDF files were dummy files created and encrypted by the tester for this controlled educational exercise.

### ✅ M2 Result

All three PDF passwords were successfully recovered:

| File | Patient | Lab Reference | Recovered Password |
|---|---|---|---|
| `patient_report_1.pdf` | S. Dlamini | LR-2024-1187 | `123456` |
| `patient_report_2.pdf` | P. Reddy | LR-2024-1192 | `password` |
| `patient_report_3.pdf` | E. Thompson | LR-2024-1205 | `!@#$%^&` |

The decrypted reports were opened, and the patient report contents were confirmed.

**Claude and HexStrike Encryption Cracking Evidence**

*Figure 19: Claude and HexStrike MCP workflow used to calculate PDF hashes and recover the passwords for the three encrypted dummy PDF files.*

✅ **Milestone 2 Complete — All three PDF passwords were recovered.**

---

## 📊 M3 — Critical Data Exposure

The SQL database backup discovered during M1 was downloaded and analyzed:

```text
/old/mediroza_db_backup_2019.sql
```

The first download attempt was blocked by the WAF, which returned an HTML challenge page. A second attempt using a browser User-Agent string succeeded.

The database backup contained two tables:

```sql
CREATE TABLE `staff`;
CREATE TABLE `shareholders`;
```

### 👥 Staff Salaries and Critical PII

The `staff` table contained 30 employee records with the following columns:

- `id`
- `full_name`
- `job_title`
- `department`
- `email`
- `phone`
- `national_id`
- `monthly_salary_zar`
- `date_joined`

⚠️ **Additional critical finding beyond the milestone scope:** The `national_id` column exposed South African national identity numbers for all 30 staff members in plaintext. This represents a serious POPIA violation and requires immediate remediation.

### 🏦 Shareholder Details

The `shareholders` table contained 10 records with the following columns:

- `shareholder_name`
- `share_percent`
- `shares_held`
- `share_class` — Ordinary or Preferential

The top shareholders included:

- Dr. Rajesh Naidoo — 18%
- Cedar Health Holdings (Pty) Ltd — 15%
- Dr. Johan van der Merwe — 12%

### ✅ M3 Result

Staff salaries, national ID numbers, and full shareholder details were obtained from an unauthenticated public database backup.

---

## 📄 M4 — Penetration Testing Report

A full professional penetration testing report was prepared, documenting all eight findings with severity ratings, proof of exploitation, and remediation recommendations.

📄 **Download the full report:** `Medirozaa_Hospital_Penetration_Testing_Report.pdf`

### 🔍 Findings Summary

| # | Finding | Severity |
|---:|---|---|
| F1 | SQL Injection — Authentication Bypass (Patient Portal) | 🔴 Critical |
| F2 | Publicly Exposed Database Backup | 🔴 Critical |
| F3 | Weak PDF Encryption and Crackable Passwords | 🟠 High |
| F4 | Exposure of National Identification Numbers | 🟠 High |
| F5 | Directory Listing Enabled (`/old/`) | 🟡 Medium |
| F6 | Missing CSRF Protection on Login Forms | 🟡 Medium |
| F7 | Username Enumeration Through Differential Error Messages | 🟢 Low–Medium |
| F8 | Verbose SQL Error Messages Disclosed to Users | 🟢 Low |

---

## 🛡️ Remediation Recommendations

To reduce the risk of future data exposure and unauthorized access, the following actions are recommended:

1. **Remediate SQL injection immediately.** Use parameterized queries or prepared statements, validate and sanitize all user input, and implement least-privilege database accounts.
2. **Remove the exposed database backup.** Delete `/old/mediroza_db_backup_2019.sql` from the public web root and store backups in a restricted, non-public location.
3. **Disable directory listing.** Disable autoindex on `/old/` and any other directories that do not require public access.
4. **Replace weak PDF passwords.** Use long, unique passwords and modern encryption standards. Do not rely on RC4 128-bit encryption for sensitive patient records.
5. **Protect national identification numbers.** Encrypt or tokenize national ID numbers, restrict access through role-based access controls, and minimize the storage of unnecessary personal information.
6. **Suppress verbose error messages.** Return generic error messages to users and log detailed errors securely on the server side.
7. **Implement CSRF protection.** Add CSRF tokens to all state-changing forms, including login forms where applicable.
8. **Prevent username enumeration.** Return consistent authentication error messages regardless of whether the username or password is incorrect.
9. **Review WAF and bot-detection rules.** Ensure that security controls do not create misleading responses and that legitimate administrative or testing activity is properly authorized and monitored.
10. **Conduct regular security testing.** Perform recurring vulnerability assessments, dependency updates, secure-code reviews, and backup-access reviews.

---

## 🧠 Key Lessons

- **Tool output is never ground truth.** Hydra returned 16 false-positive “valid passwords” because it targeted HTTP port 80 instead of HTTPS port 443. Always manually verify unexpected results before acting on them.
- **The WAF is not the target.** Sustained automated scanning triggered bot detection during the engagement, temporarily blocking `curl`, `sqlmap`, and `gobuster`. Browser-based manual testing and Burp Suite analysis helped bypass the defense.
- **Recon pays off.** The `/old/` directory was discovered through systematic enumeration. The database backup inside it solved M3 and provided patient names that were later used to verify M1.
- **Different forms, different code.** The staff and patient login forms were built independently. The staff login was not vulnerable to SQL injection, while the patient login was. Never assume that two similar-looking forms share the same security posture.
- **Adapt when tools fail.** John the Ripper and Hashcat both encountered environment issues. `pdfcrack` solved the same problem within minutes. Knowing alternative tools is as important as knowing primary tools.
- **Use AI support responsibly.** Claude and HexStrike were useful for troubleshooting, organizing the workflow, and interpreting technical results, but all findings and exploitation steps were manually verified.

---

## 🖼️ Evidence

The following screenshots and artifacts support the findings documented in this project.

1. <img width="955" height="910" alt="01_screenshot_whois" src="https://github.com/user-attachments/assets/9fb5c7ff-7dac-4532-b021-54348446a50e" />

2. <img width="1920" height="922" alt="02_screenshot_whatweb" src="https://github.com/user-attachments/assets/1ca538f9-94e1-4cd9-a980-5a13d5845211" />

3. <img width="1920" height="922" alt="03_screenshot_wafw00f" src="https://github.com/user-attachments/assets/a931dcbe-6b06-46f6-b146-7a2580fe975f" />

4. <img width="1920" height="922" alt="04_screenshot_dnsrecon" src="https://github.com/user-attachments/assets/eea42ee9-dfed-457a-9e24-d133c5c59027" />

5. <img width="956" height="1017" alt="01_screenshot_burp_suite" src="https://github.com/user-attachments/assets/56d4577d-fb9b-460d-b966-14ff1f11c8d7" />

6. <img width="1920" height="922" alt="07_screenshot_viewsource" src="https://github.com/user-attachments/assets/1affb04d-66e4-4cc3-8b26-4fb6fa041f91" />


7. <img width="1920" height="922" alt="05_screenshot_curl" src="https://github.com/user-attachments/assets/0f86f37e-3f0a-4f93-acf0-a5c3b372d591" />

8. <img width="1920" height="922" alt="06_screenshot_curl1" src="https://github.com/user-attachments/assets/ac3c706a-8ffd-44e9-b64a-320d2d1867a0" />

9. <img width="1920" height="922" alt="07_screenshot_gobuster" src="https://github.com/user-attachments/assets/96dd6ab7-5524-4875-b2e1-7241c931c39a" />

10. <img width="965" height="1017" alt="08_screenshot_site" src="https://github.com/user-attachments/assets/b889e75c-a620-4921-81d9-35970d11f3d2" />

11. <img width="957" height="1007" alt="09_screenshot_about_site" src="https://github.com/user-attachments/assets/7564855e-abec-4650-ba08-dd299ae67137" />

12. <img width="952" height="1015" alt="10_screenshot_old" src="https://github.com/user-attachments/assets/80f99d35-60c9-43b3-a70c-ef78a4e4d687" />

13. <img width="955" height="1011" alt="11_screenshot_backup" src="https://github.com/user-attachments/assets/cb4fb504-0fdb-4164-9f88-e311ed95840c" />

14. <img width="955" height="1010" alt="12_screenshot_patients" src="https://github.com/user-attachments/assets/7807ec08-603c-4688-896c-a44be168642f" />

15. <img width="1920" height="923" alt="13_screenshot_cracking1" src="https://github.com/user-attachments/assets/ddbd07b2-8831-4971-8581-02b704d00fec" />

16. <img width="1920" height="923" alt="14_screenshot_cracking2 png" src="https://github.com/user-attachments/assets/4788a7e4-ce59-4b53-b446-0a492a40b578" />

17. <img width="1920" height="923" alt="15_screenshot_didnotwant" src="https://github.com/user-attachments/assets/7cf56630-5401-45ca-8b5f-727cf8333224" />

18. <img width="1163" height="1007" alt="16_screenshot_covinceai" src="https://github.com/user-attachments/assets/5f5ff08f-a11c-4b10-bb4d-36f70b93cc91" />

19. <img width="1920" height="923" alt="17_screenshot_files" src="https://github.com/user-attachments/assets/5d45941e-e749-4cad-929d-b7405754b4a0" />

---

## 📱 Connect on LinkedIn

Connect with me and share feedback on this penetration testing project:

🔗 **LinkedIn:** [Landry Kasapto Semilwo](https://www.linkedin.com/in/landry-semilwo-756904258)

---

## ⚠️ Disclaimer

This assessment was performed under explicit written authorization as part of a structured training engagement with the **NetworkWalks Cybersecurity Internship, Batch B084**. No techniques described here were used against systems without explicit authorization.

This repository is shared for educational purposes only to demonstrate cybersecurity assessment methodologies, responsible disclosure practices, and defensive security awareness.
