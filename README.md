# Cloud Identity Abuse Detection & Response Framework

## 📋 Project Overview
[cite_start]This project focuses on identifying and mitigating high-risk identity threats—such as privilege escalation, MFA disablement, and anomalous login behavior—across **AWS** and **Azure** cloud environments[cite: 1, 14].

[cite_start]The primary objective was to reduce alert fatigue caused by noisy SIEM data while improving the Mean Time to Respond (MTTR) for genuine threats[cite: 3]. [cite_start]By implementing custom correlation rules and SOAR automation, this framework achieved a **60% reduction in false positives** and a **35% faster response time**[cite: 10, 15].

## 🛠 Tech Stack
* [cite_start]**Cloud Platforms:** AWS (CloudTrail, GuardDuty), Azure AD[cite: 5].
* [cite_start]**SIEM:** Splunk, Microsoft Sentinel[cite: 3].
* [cite_start]**Orchestration (SOAR):** Sentinel Playbooks[cite: 8].
* [cite_start]**Communication:** Slack API (for analyst alerts)[cite: 8].
* [cite_start]**Compliance:** Mapped to ISO 27001 & SOC 2 controls[cite: 10].

## ⚠️ The Problem
Prior to implementation, the security operations team faced significant challenges:
* [cite_start]**High Noise:** Existing tools generated excessive alerts, making it difficult to distinguish real threats from background noise[cite: 3].
* [cite_start]**Data Gaps:** Log sources often had missing fields or inconsistent timestamps, leading to inaccurate detections[cite: 5].
* [cite_start]**Manual Response:** Remediation relied heavily on manual intervention[cite: 8].

## 💡 Solution Architecture

### 1. Data Engineering & Normalization
* [cite_start]Audited and mapped log coverage across **CloudTrail**, **GuardDuty**, and **Azure AD**[cite: 5].
* [cite_start]Fixed critical data quality issues, including missing fields and timestamp synchronizations[cite: 5].
* [cite_start]Created a "clean data source matrix" to ensure accurate detections[cite: 5].

### 2. Detection Logic (Behavioral & Contextual)
Moved beyond simple signature matching to behavioral logic:
* [cite_start]**Impossible Travel:** Comparing geo-locations of logins within short timeframes[cite: 7, 14].
* [cite_start]**Privilege Escalation:** Detecting non-admin users suddenly gaining admin rights[cite: 4, 14].
* [cite_start]**Change Window Compliance:** Flagging IAM key creations occurring outside of approved change windows[cite: 7].

### 3. SOAR Automation
* [cite_start]Developed **Sentinel Playbooks** to automate the initial response[cite: 8].
* **Workflow:**
    1.  Risk detected (e.g., suspicious key creation).
    2.  [cite_start]Playbook enriches alert with user role and asset data[cite: 8].
    3.  Analyst receives a prompt in **Slack** to confirm suspicion.
    4.  [cite_start]Analyst can execute a "Disable Key" command directly from Slack[cite: 8, 15].

## 📊 Key Results & Impact
* [cite_start]**False Positives:** Reduced by **60%** via threshold tuning and logic refinement[cite: 10].
* [cite_start]**Response Efficiency:** Reduced detection-to-response time by **35%**[cite: 10].
* [cite_start]**Compliance:** Achieved full audit readiness for **ISO 27001** and **SOC 2**[cite: 10].

## 🛡️ Case Study: The "Singapore" Incident
> *Real-world application of this framework.*

[cite_start]During the pilot phase, the system triggered an alert for an **IAM key creation** originating from **Singapore** for a **U.S.-based finance account**[cite: 11].
* **Action:** The automated playbook immediately notified the analyst with context.
* [cite_start]**Response:** The analyst confirmed the activity was suspicious and utilized the Slack integration to disable the key[cite: 12].
* [cite_start]**Outcome:** The key was disabled within **5 minutes**, effectively preventing a potential data breach[cite: 12].
