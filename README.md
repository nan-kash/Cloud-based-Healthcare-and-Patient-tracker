# Cloud-Based Healthcare and Patient Tracker System

A cloud-native healthcare and patient tracking architecture designed on **IBM Cloud** to support patient intake, role-gated API access, triage/workflow orchestration, document and object storage, and auditability.

## Project Report

- [Cloud-Based Healthcare and Patient Tracker System (IBM Cloud).pdf](Cloud-Based%20Healthcare%20and%20Patient%20Tracker%20System%20(IBM%20Cloud).pdf)

## Key Objectives

- Centralize patient registration, check-ins, and vitals updates in a single cloud-backed workflow.
- Enforce role-based access control and clear separation between patient records, triage events, and audit logs.
- Automate care routing, escalation checks, and reminders while keeping a human-in-the-loop for clinical decisions.
- Provide a repeatable, documented blueprint that can be tested with synthetic patient payloads and APIs.

## Proposed Solution

The system separates client touchpoints from backend processing and persistence across five logical stations:

1. **Intake & Touchpoints** — Patient portal/mobile forms, clinician consoles, and synthetic/wearable vitals payloads.
2. **API & Auth Gate** — IAM/App ID authentication and containerized REST API routing.
3. **Workflow & AI Station** — Orchestration rules, risk/triage checks, and notification dispatch.
4. **Data & Audit Layer** — Document storage for records, object storage for reports/audio, and activity/log tracking.
5. **Ops & Review Console** — Ward/queue views, read-only history, and API smoke-test workflows.

## Workflow Station

<img width="1600" height="452" alt="image" src="https://github.com/user-attachments/assets/928da1be-493e-43a8-9be5-68690cc45a43" />

