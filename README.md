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
| **M1** | Initial access and web assessment | Reconnaissance, login behaviour, input handling and portal access were examined using the supplied lab evidence. |
| **M2** | PDF document security | Three protected PDF reports were reviewed for password strength and document handling weaknesses. |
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

## 🗄️ M3 — Database Review

The supplied `the supplied SQL backup` backup contains:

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

1. Use parameterised queries or prepared statements for all database operations.
2. Return consistent authentication error messages and implement rate limiting.
3. Enforce server-side authorisation for every patient-document request.
4. Remove backup files from public web directories and disable directory listing.
5. Protect backups with encryption, strict access controls and retention policies.
6. Use strong, unique document passwords where PDF encryption is required; do not treat PDF passwords as the only access control.
7. Remove unnecessary metadata from documents before distribution.
8. Review logs and conduct a retest after remediation.

9. ## Reference 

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
