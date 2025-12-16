# Cloud Identity Abuse Detection & Response Framework

## 📋 Project Overview
This project focuses on identifying and mitigating high-risk identity threats—such as privilege escalation, MFA disablement, and anomalous login behavior—across **AWS** and **Azure** cloud environments.

The primary objective was to reduce alert fatigue caused by noisy SIEM data while improving the Mean Time to Respond (MTTR) for genuine threats. By implementing custom correlation rules and SOAR automation, this framework achieved a **60% reduction in false positives** and a **35% faster response time**.

## 🛠 Tech Stack
* **Cloud Platforms:** AWS (CloudTrail, GuardDuty), Azure AD.
* **SIEM:** Splunk, Microsoft Sentinel.
* **Orchestration (SOAR):** Sentinel Playbooks.
* **Communication:** Slack API (for analyst alerts).
* **Compliance:** Mapped to ISO 27001 & SOC 2 controls.

## ⚠️ The Problem
Prior to implementation, the security operations team faced significant challenges:
* **High Noise:** Existing tools generated excessive alerts, making it difficult to distinguish real threats from background noise.
* **Data Gaps:** Log sources often had missing fields or inconsistent timestamps, leading to inaccurate detections.
* **Manual Response:** Remediation relied heavily on manual intervention.

## 💡 Solution Architecture

### 1. Data Engineering & Normalization
* Audited and mapped log coverage across **CloudTrail**, **GuardDuty**, and **Azure AD**.
* Fixed critical data quality issues, including missing fields and timestamp synchronizations.
* Created a "clean data source matrix" to ensure accurate detections.

### 2. Detection Logic (Behavioral & Contextual)
Moved beyond simple signature matching to behavioral logic:
* **Impossible Travel:** Comparing geo-locations of logins within short timeframes.
* **Privilege Escalation:** Detecting non-admin users suddenly gaining admin rights.
* **Change Window Compliance:** Flagging IAM key creations occurring outside of approved change windows.

### 3. SOAR Automation
* Developed **Sentinel Playbooks** to automate the initial response.
* **Workflow:**
    1.  Risk detected (e.g., suspicious key creation).
    2.  Playbook enriches alert with user role and asset data.
    3.  Analyst receives a prompt in **Slack** to confirm suspicion.
    4.  Analyst can execute a "Disable Key" command directly from Slack.

## 📊 Key Results & Impact
* **False Positives:** Reduced by **60%** via threshold tuning and logic refinement.
* **Response Efficiency:** Reduced detection-to-response time by **35%**.
* **Compliance:** Achieved full audit readiness for **ISO 27001** and **SOC 2**.

## 🛡️ Case Study: The "Singapore" Incident
> *Real-world application of this framework.*

During the pilot phase, the system triggered an alert for an **IAM key creation** originating from **Singapore** for a **U.S.-based finance account**.
* **Action:** The automated playbook immediately notified the analyst with context.
* **Response:** The analyst confirmed the activity was suspicious and utilized the Slack integration to disable the key.
* **Outcome:** The key was disabled within **5 minutes**, effectively preventing a potential data breach.
