# Cloud-Based Healthcare and Patient Tracker System

## Project Report

- [Cloud-Based Healthcare and Patient Tracker System (IBM Cloud).pdf](Cloud-Based%20Healthcare%20and%20Patient%20Tracker%20System%20(IBM%20Cloud).pdf)

---

## 1. Project Overview

The **Cloud-Based Healthcare and Patient Tracker System** is a cloud-native platform designed to streamline patient intake, real-time vitals tracking, triage prioritization, and care coordination using **IBM Cloud** services.

The platform enables patients, clinicians, and administrators to interact through structured digital workflows—capturing check-ins, monitoring vital signs, evaluating risk levels transparently, and maintaining an auditable care history from registration to discharge.

By combining containerized REST APIs, workflow orchestration, and cloud-hosted document/object storage, the system aims to reduce manual tracking overhead, improve visibility into patient status, and keep a human-in-the-loop for all clinical escalation decisions.

The application is designed using a scalable architecture and leverages **IBM Cloud** services for application hosting, database management, document storage, authentication, and audit logging.

---

## 2. Problem Statement

Healthcare teams and patients often encounter three major challenges when managing ongoing care and triage:

* **Fragmented Patient Records:** Patient profiles, check-ins, vitals updates, and lab/audio attachments are frequently scattered across disconnected tools, making shift handoffs slow and error-prone.
* **Manual Triage Prioritization:** Identifying which patients require immediate attention relies heavily on manual review of vitals and missed check-ins, increasing the risk of delayed escalation.
* **Limited Auditability & Access Control:** Without strict role-based access and immutable event trails, it is difficult to verify who viewed, updated, or exported sensitive patient records.

This system addresses these challenges through an integrated, cloud-backed workflow that combines structured patient intake, transparent rule-based triage scoring, and centralized audit tracking.

---

## 3. Key Objectives

* Centralize patient registration, check-ins, and vitals updates in a single cloud-backed workflow.
* Enforce role-based access control (Patient, Doctor/Nurse, Admin) with clear separation between profile data, vitals events, and audit logs.
* Calculate transparent risk and triage levels based on recorded vitals and check-in adherence.
* Automate care routing, escalation alerts, and follow-up reminders while keeping a human-in-the-loop for clinical decisions.
* Leverage **IBM Cloud** infrastructure for hosting, database management, object storage, and observability.

---

## 4. Key Features and Functional Modules

| Module | Description |
| :--- | :--- |
| **Patient Intake & Profile Management** | Maintain patient demographics, baseline vitals, visit history, and check-in records. |
| **API & Auth Gate** | Authenticate users via IAM/App ID, enforce role-based access, and validate incoming REST payloads. |
| **Workflow & Triage Engine** | Evaluate patient vitals and check-ins against deterministic threshold rules to assign risk levels. |
| **Alerts & Escalation Notifications** | Trigger reminders and clinician escalation alerts (voice, SMS, or webhook) for abnormal or missed check-ins. |
| **Data & Audit Layer** | Persist patient documents in Cloudant, store reports/audio in Object Storage, and log access/change events. |
| **Ops & Review Console** | Provide ward/queue dashboards, read-only history views, and shift handoff summaries. |

---

## 5. Multi-Role Support

The platform is designed to accommodate distinct workflows across three primary user roles:

* **Patient:** Submits registration details, routine check-ins, and self-reported updates while receiving follow-up reminders.
* **Doctor / Nurse:** Reviews triaged queues, monitors patient vitals trends, handles escalated alerts, and records discharge/follow-up notes.
* **Administrator:** Manages user roles, oversees system observability/audit logs, and verifies workflow configurations and API health.

---

## 6. Triage & Risk Scoring Methodology

The initial version of the system implements a **rule-based triage scoring model** to classify patient urgency transparently before routing alerts to clinicians (automation never auto-prescribes).

### Risk Score Formula

```text
Risk Score = (Vitals Deviation Score × 70) + (Missed Check-in Factor × 30)
Risk Score = (0.75 × 70) + (0.50 × 30)
Risk Score = 52.5 + 15.0
Final Risk Score = 67.5 / 100
```

# Workflow Station

<img width="1600" height="452" alt="image" src="https://github.com/user-attachments/assets/177a7a29-6440-42d3-8866-598e52086741" />

# Patient Lifecycle States
Registered / Checked-In — Identity verified and baseline vitals captured.
Triaged — Risk level (Low, Moderate, Critical) assigned and clinician queued.
Active Care / Monitoring — Follow-ups, lab orders, or check-in cadence tracked.
Escalated (Human-in-the-Loop) — Abnormal vitals or missed check-ins routed for clinician review.
Discharged / Follow-Up — Care summary stored and next check-in scheduled.

# 8. Technology Stack
Cloud & Runtime: IBM Cloud, Docker, Container Registry, Code Engine / Kubernetes (Minikube/IKS).
Backend & Tooling: Node.js / Express, REST APIs, Postman, Git/GitHub.
Orchestration & AI: watsonx Orchestrate / workflow rules, threshold-based triage scoring.
Data, Auth & Monitoring: IBM Cloudant, Cloud Object Storage, IBM Cloud IAM / App ID, Activity Tracker Event Routing & Cloud Logs.

# 9. Applications
Outpatient follow-up and remote check-in tracking.
Clinic and ward triage queues with shift handoff summaries.
Care-coordination alerts and appointment/medication reminders.
Academic/capstone demonstrations of cloud security, auditing, and API testing.

# 10. Repository Contents
README.md — Project overview, problem statement, methodology, and workflow documentation.
Cloud-Based Healthcare and Patient Tracker System (IBM Cloud).pdf — Full project report.

