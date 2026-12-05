 <div align="center">

<img src="Assets/banner.png" alt="NetworkWalks — Week 4 Mediroza Security Assessment" width="100%"/>

**📅 Week 4** • **🛡️ Web Application Security Assessment** • **📁 Milestones 1–4** • **🏷️ Batch B084** • **🎓 NetworkWalks**

![Kali Linux](https://img.shields.io/badge/KALI%20LINUX-Security%20Lab-557c94?style=for-the-badge&logo=kalilinux&logoColor=white)
![Web Security](https://img.shields.io/badge/WEB%20APPLICATION-Penetration%20Testing-173b63?style=for-the-badge)
![Database](https://img.shields.io/badge/M3-DATABASE%20ANALYSIS-167d8d?style=for-the-badge)
![Scope](https://img.shields.io/badge/SCOPE-Authorised%20Training%20Lab-22c55e?style=for-the-badge)
![Report](https://img.shields.io/badge/M4-TECHNICAL%20REPORT-6d5bd0?style=for-the-badge)

</div>

---

> **Author:** Molamo Ntsoane  
> **Programme:** Cybersecurity & Ethical Hacking — NetworkWalks  
> **Batch:** B084  
> **Week:** 04  
> **Project:** Mediroza General Hospital — Web Application Security Assessment Full Box Penetration Testing
## 📌 Project Overview

This repository documents a Week 4 cybersecurity training assessment of the Mediroza General Hospital web application. The work is organised around four milestones, moving from initial discovery and access testing to document review, database exposure analysis and final reporting.

The project demonstrates a structured approach to identifying and explaining security weaknesses, assessing their potential impact, and recommending practical remediation.

> **Authorisation and safety:** This is a controlled educational exercise based on the supplied training brief and evidence. Testing must only be performed against systems for which explicit permission has been granted. Sensitive source records, credentials and patient information are not published in this repository.

## 🎯 Assessment Milestones

| Milestone | Assessment area | Summary |
|---|---|---|
| **M1** | Reconnaissance and web application security | Technology fingerprinting, authentication behaviour, input handling and access-control weaknesses were assessed using the authorised lab evidence. |
| **M2** | PDF document security | Protected PDF handling and password strength were assessed, including offline password-recovery testing against the supplied training files. |
| **M3** | Deep reconnaissance and database review | PDF metadata and an exposed legacy SQL backup were examined. The database contained staff and shareholder information. |
| **M4** | Penetration testing report | Findings were consolidated into a structured report with risk ratings, impact and remediation recommendations. |

## 🧰 Lab Tools and Techniques

- Kali Linux
- `curl` for HTTP response review
- WhatWeb for web technology fingerprinting
- Directory and path discovery
- Browser and Burp Suite for request/response analysis
- PDF metadata inspection with ExifTool
- PDF hash and password-strength assessment utilities
- SQL backup review and data analysis

Tool references describe the supplied lab evidence. Use security tools only within an explicitly authorised scope.

## 🔎 Key Findings

| Severity | Finding |
|---|---|
| Critical | SQL injection in the login workflow enabled authentication bypass in the training scenario. |
| Critical | A legacy backup directory was exposed and allowed directory contents to be viewed. |
| Critical | An accessible SQL backup contained confidential staff and shareholder information. |
| High | Patient report PDFs could be retrieved after the authentication weakness was exploited in the lab. |
| High | PDF passwords were susceptible to offline wordlist recovery. |
| Medium | Different login responses enabled username enumeration. |
| Medium | PDF metadata exposed internal operational information. |

Severity ratings reflect the impact demonstrated in the supplied training evidence and should be validated before being applied to a production environment.

## 🔍 M1 — Reconnaissance and Web Application Assessment

Milestone 1 focused on understanding the target's exposed web technologies and evaluating the security of its authentication workflow in the authorised training environment.

**Activities and observations**

- **Technology fingerprinting:** WhatWeb and HTTP response review were used to identify the web server stack and exposed response-header information.
- **Authentication analysis:** Login responses were compared. Different responses indicated that account-existence information could be disclosed through username enumeration.
- **Input-handling assessment:** The supplied test evidence showed that crafted input triggered a database syntax error, indicating an SQL injection weakness in the login workflow.
- **Access-control impact:**  I successfully bypassed the application's login authentication during the authorised training exercise and gained access to the patient portal without completing the normal login process. This demonstrated an authentication-bypass vulnerability and a failure in access-control enforcement, exposing the potential risk of unauthorised access to restricted portal functionality and sensitive patient information.
- **Risk:** Authentication weaknesses can expose protected portal functions and confidential information. Any production impact must be confirmed by the system owner in a controlled retest.

**M1 evidence**

| Evidence | Description |
|---|---|
| `01-recon-fingerprinting.png` | Web technology fingerprinting and HTTP response review |
| `02-username-enumeration.png` | Different login responses; sensitive request details redacted |
| `03-sql-injection.png` | Database error behaviour observed during input validation testing |
| `04-auth-bypass.png` | Authentication-bypass evidence; session and portal details redacted |
| `05-patient-portal-access.png` | Portal-access impact evidence; application contents redacted |

## 🔐 M2 — PDF Document Security

Milestone 2, Following the successful authentication bypass during M1, I identified and retrieved three password-protected patient-report PDF documents from the authorized training portal.

**Testing process**

1. Used `pdf2john` to extract a password-verification hash from each supplied PDF into a separate hash file.
2. Used John the Ripper with the supplied `rockyou.txt` wordlist to perform an offline password-strength assessment.
3. Checked each result with John the Ripper's `--show` option.
4. Confirmed that each of the three tested hashes was recovered by the wordlist-based test.

**Result**

| Training document | Hash assessment | Outcome |
|---|---|---|
| Patient report 1 | 1 hash loaded | **Cracked — 1 hash recovered, 0 remaining** |
| Patient report 2 | 1 hash loaded | **Cracked — 1 hash recovered, 0 remaining** |
| Patient report 3 | 1 hash loaded | **Cracked — 1 hash recovered, 0 remaining** |

**Overall result: 3 out of 3 PDF password hashes were recovered** using the supplied wordlist. This demonstrates that the tested PDF passwords were weak enough to be guessed offline. It does not mean every PDF password can be cracked, or that the same result would apply to other documents.

**Security impact**

If an attacker obtains an encrypted PDF and its password is weak or reused, an offline wordlist attack may recover the password and expose the document contents. Use strong, unique passwords and protect sensitive files through properly enforced access controls. Do not rely on PDF encryption as the only security boundary.

**M2 evidence**

| Evidence file | What it demonstrates |
|---|---|
| `09-m2-pdf-1-password-audit.png` | John the Ripper assessment of the first PDF hash; patient document and password/hash values redacted |
| `10-m2-pdf-2-password-audit.png` | John the Ripper assessment of the second PDF hash; patient document and password/hash values redacted |
| `11-m2-pdf-3-password-audit.png` | John the Ripper assessment of the third PDF hash; patient document and password/hash values redacted |

The evidence images intentionally conceal extracted hashes, recovered password values, patient names, identifiers and clinical report contents.

## 🗄️ M3 — Database Review

During the security assessment, I successfully retrieved a database backup named mediroza_db_backup_2019.sql. Reviewing the SQL backup exposed the database structure and sensitive organizational information

- **30 staff records**, including role, department, contact fields, national identifier, date joined and monthly salary.
- **10 shareholder records**, including share percentage, shares held and share class.

The database review identified the following de-identified examples from the staff table:

| Data reviewed | Public summary |
|---|---|
| Staff | 30 records; role, department and compensation fields identified |
| Shareholders | 10 records; ownership and share-class fields identified |

The source database contains confidential personal and business information. The original SQL backup, individual salary values, contact details, national identifiers, shareholder identities and ownership percentages are deliberately excluded from this public repository. The screenshot in `evidence/08-m3-database-review-redacted.png` provides sanitised evidence of the database review.

## 📂 Repository Structure

```text
Mediroza_GitHub_Project/
│
├── README.md
├── assets/
│   └── banner.png
├── evidence/
│   ├── 01-recon-fingerprinting.png
│   ├── 02-username-enumeration.png
│   ├── 03-sql-injection.png
│   ├── 04-auth-bypass.png
│   ├── 05-patient-portal-access.png
│   ├── 06-pdf-password-cracking-redacted.png
│   ├── 07-findings-summary.png
│   └── 08-m3-database-review-redacted.png
└── Mediroza_M4_Penetration_Test_Report.PDF
```

## 🖼️ Evidence Gallery

The screenshots below are sanitised portfolio evidence. Sensitive screen contents, account identifiers, patient file names, credential values and record-level database data have been obscured or omitted.

| Evidence file | What it demonstrates |
|---|---|
| `01-recon-fingerprinting.png` | Reconnaissance and technology fingerprinting |
| `02-username-enumeration.png` | Login response differences |
| `03-sql-injection.png` | SQL injection indicator |
| `04-auth-bypass.png` | Authentication bypass in the training lab |
| `05-patient-portal-access.png` | Portal access and report retrieval |
| `06-pdf-password-cracking-redacted.png` | PDF password-recovery evidence with sensitive values redacted |
| `07-findings-summary.png` | Consolidated findings |
| `08-m3-database-review-redacted.png` | SQL backup review and de-identified staff salary evidence |

## 📄 M4 — Final Report

The detailed Word report is available here:

**[Mediroza M4 Penetration Testing Report](Mediroza_M4_Penetration_Test_Report.pdf)**

It includes the executive summary, scope and methodology, findings and impact, risk ratings, M3 database analysis, evidence register, and recommendations.

## 🛠️ Recommended Remediation

1. **SQL Injection:** Implement parameterised queries and prepared statements to prevent malicious input from manipulating database queries.
2. **Authentication Bypass:** Strengthen server-side login validation and ensure authentication cannot be circumvented through manipulated requests.
3. **Access Control:** Enforce role-based access control (RBAC) and verify user permissions on every request to protect patient records.
4. **Session Security:** Implement secure session handling, token regeneration, session expiration and logout invalidation.
5. **Information Disclosure:** Use consistent login error messages and rate limiting to prevent username enumeration and reduce automated attacks.
6. **Exposed Backups:** Remove database backups from public directories, disable directory listing and restrict access to sensitive files.
7. **PDF Document Security:** Enforce strong, unique passwords and encryption for sensitive documents, with access controls applied at application level.
8. **Database Security:** Apply least-privilege permissions and restrict access to confidential database tables and records.
9. **Security Monitoring:** Maintain audit logs, monitor suspicious activity and conduct a security retest to verify that all identified vulnerabilities have been resolved.

## Reference 

- [ ] Sponsored by: NetworkWalks Academy
- [ ] Mentor and Instructor: Waqas Karim (CCIE)
- [ ] Email: waqasulkarim@gmail.com


## 📚 Learning Outcomes

This assessment provided practical exposure to web reconnaissance, authentication testing, SQL injection impact, document security, metadata inspection, database exposure analysis, risk classification and technical report writing.

---

<div align="center">

**NetworkWalks • Week 4 • Batch B084**

*Learn ethically. Test with permission. Document responsibly.*

</div>
