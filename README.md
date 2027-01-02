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

```mermaid
flowchart LR
    subgraph Clients["1. Intake & Touchpoints"]
        P["Patient Portal / Mobile"]
        D["Doctor / Nurse Console"]
        W["Wearables / Vitals Sim"]
    end

    subgraph Edge["2. API & Auth Gate"]
        IAM["IBM Cloud IAM / App ID"]
        API["REST / Node.js Express API<br/>(Code Engine / IKS)"]
    end

    subgraph Orchestration["3. Workflow & AI Station"]
        WO["watsonx Orchestrate /<br/>Workflow Rules"]
        Triage["Risk & Triage Check<br/>(Threshold + ML)"]
        Notify["Alerts & Reminders<br/>(Voice / SMS / Webhook)"]
    end

    subgraph Storage["4. Data & Audit Layer"]
        Cloudant["IBM Cloudant<br/>(Patient Docs & Logs)"]
        COS["Cloud Object Storage<br/>(Reports / Audio)"]
        ATR["Activity Tracker Event Routing<br/>& Cloud Logs"]
    end

    P --> IAM --> API
    D --> IAM --> API
    W --> API
    API --> WO --> Triage
    Triage --> Cloudant
    Triage --> COS
    Triage --> Notify
    API --> ATR
    Cloudant --> D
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

```mermaid
flowchart LR
    subgraph Clients["1. Intake & Touchpoints"]
        P["Patient Portal / Mobile"]
        D["Doctor / Nurse Console"]
        W["Wearables / Vitals Sim"]
    end

    subgraph Edge["2. API & Auth Gate"]
        IAM["IBM Cloud IAM / App ID"]
        API["REST / Node.js Express API<br/>(Code Engine / IKS)"]
    end

    subgraph Orchestration["3. Workflow & AI Station"]
        WO["watsonx Orchestrate /<br/>Workflow Rules"]
        Triage["Risk & Triage Check<br/>(Threshold + ML)"]
        Notify["Alerts & Reminders<br/>(Voice / SMS / Webhook)"]
    end

    subgraph Storage["4. Data & Audit Layer"]
        Cloudant["IBM Cloudant<br/>(Patient Docs & Logs)"]
        COS["Cloud Object Storage<br/>(Reports / Audio)"]
        ATR["Activity Tracker Event Routing<br/>& Cloud Logs"]
    end

    P --> IAM --> API
    D --> IAM --> API
    W --> API
    API --> WO --> Triage
    Triage --> Cloudant
    Triage --> COS
    Triage --> Notify
    API --> ATR
    Cloudant --> D
