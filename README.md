 🛡️ Security Operations Center (SOC) Internship Report - Task 2

This repository contains the report and artifacts for the Security Alert Monitoring & Incident Response task completed during the SOC Internship. 
---

🚀 Project Overview

This simulation provided **hands-on experience** in the core activities of a SOC analyst: **monitoring, analysis, and incident response**.The primary objective was to monitor security alerts from simulated logs, identify suspicious activities, and document the complete incident response process.

### Intern Details

**Intern:** R Shravan Kumar 
**Date:** 28-11-2025

---

## 🛠️ Tools Used

The following tools were utilized to execute the task

**Splunk Free Trial:** Used as the **SIEM tool** for monitoring alerts, ingesting logs, and creating dashboards
**Sample SOC Logs:** Simulated logs, including **Authentication logs, network logs, and malware alerts**, were analyzed
**Google Docs / Word:** Used for preparing and documenting the final incident response report

---

## 📝 Procedure and Analysis

The project was executed in three main steps:

1.  **SIEM Tool Setup:** Splunk Free Trial was installed, configured, and the sample logs were ingested for monitoring
2.  **Log Analysis:** Logs were reviewed for suspicious activity, including failed login attempts (authentication logs), unusual IP addresses (network logs), and infected files (malware alerts).
3.  **Alert Identification:** Several potential threats were identified and prioritized:
   **Alert 101:** Failed Login - Multiple failed login attempts (High priority).
    * [cite_start]**Alert 102:** Malware Detection - Trojan detected in a downloads folder (High priority)[cite: 10].
    * [cite_start]**Alert 103:** Unusual IP Access - Login from an unusual geolocation (Medium priority)[cite: 10, 11].
    * [cite_start]**Alert 104:** Port Scanning - Multiple connection attempts to unusual ports (Medium priority)[cite: 11].
    * [cite_start]**Alert 105:** Privilege Escalation - User attempted admin access without permission (Low priority)[cite: 11].

---

## 🚨 Incident Response Summary

[cite_start]Three key incidents were documented and addressed in the final report[cite: 12]:

| Incident | Detection Date & Time | Source/Type | Impact | Action Taken | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1. Brute-force Login Attempt** | 25-11-2025 09:45 AM | IP: 192.168.1.45 | Potential unauthorized access | Account locked, IP blocked, user notified | [cite_start]**Resolved** [cite: 13] |
| **2. Malware Detection** | 25-11-2025 11:12 AM | Trojan | Compromised files, data theft risk | File quarantined, antivirus updated, full system scan scheduled | [cite_start]**Resolved** [cite: 13] |
| **3. Unusual IP Access** | 25-11-2025 02:05 PM | IP: 203.0.113.12 (Russia) | Potential unauthorized access | Verified user activity, enabled MFA, monitored account | [cite_start]**Monitored** [cite: 13] |

---

## ✅ Skills Gained

This task was crucial for developing foundational skills in security operations:

* Using **SIEM tools** (Splunk) to monitor security alerts.
* **Identifying and prioritizing** threats based on severity.
* Simulating real-world **incident response actions**.
* **Communicating incidents** professionally in a structured report format.

