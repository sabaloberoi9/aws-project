# Canvas LMS AI-Augmented Grading Pipeline (AWS Serverless)

**An event-driven, multimodal AI grading architecture designed to eliminate academic bottlenecks and reduce operational expenditures via human-in-the-loop automation.**

> **🚨 Proprietary & Confidential (Intellectual Property Notice)**  
> The architecture, design patterns, and codebase described in this repository are proprietary. This repository is made public strictly for portfolio demonstration and academic peer review. **No license is granted for commercial use, production deployment, or redistribution without explicit written consent from the repository owner.** 
> *For licensing inquiries or pilot testing, please contact the author.*

---

## 1. Executive Summary
University computer science and engineering departments face severe operational bottlenecks when grading assignments. The current reliance on rotating cohorts of Teaching Assistants (TAs) results in high operating expenditures (OpEx), inconsistent grading timelines, and massive administrative overhead due to perpetual onboarding.

This project introduces a scalable, cloud-native architecture that integrates directly with Canvas LMS via LTI 1.3. By leveraging Anthropic's Claude 3 via Amazon Bedrock and Amazon Textract for multimodal OCR, the system automates the "first-pass" evaluation of both code and handwritten submissions. TAs transition from manual graders to **auditors**, reviewing and approving AI-generated feedback. This enables a phased, multi-year reduction in TA dependency while preserving strict academic oversight.

## 2. Serverless Cloud Architecture
The system is built entirely on Amazon Web Services (AWS) using an event-driven model to ensure zero idle-compute costs. Resources scale instantly during submission spikes (e.g., Sunday midnights) and scale to zero when inactive.

### Workflow Ingestion
1. **Canvas Submission:** Student submits an assignment (Code, PDF, or Image).
2. **LTI 1.3 / API Gateway:** Canvas sends a secure webhook payload to AWS API Gateway.
3. **Data Lake (S3):** The raw file is deposited into an encrypted Amazon S3 ingestion bucket.

### Compute & ML Pipeline
4. **Event Trigger:** The S3 upload triggers an AWS Lambda function.
5. **Multimodal Routing:**
   - *Text/Code:* Lambda routes directly to **Amazon Bedrock (Claude 3)**.
   - *Handwritten Work:* Lambda routes to **Amazon Textract** for spatial text extraction, then passes the composite data to Bedrock.
6. **Evaluation:** The AI evaluates the submission against the localized course rubric stored in the database.

### Output & Human-in-the-Loop
7. **Metadata Storage:** The finalized grade, AI reasoning, and Canvas ID are logged in **Amazon RDS (PostgreSQL)**.
8. **LMS Sync:** A final Lambda function pushes a "Draft Grade" back to the Canvas Gradebook.
9. **TA Auditing:** The human TA reviews the draft, adjusts if necessary, and approves the final score.

## 3. Security & FERPA Compliance
Student privacy and data integrity are strictly enforced through native AWS security protocols:
* **Zero Model Training:** Amazon Bedrock guarantees that customer data is never used to train foundational AI models. Student intellectual property remains isolated.
* **Encryption:** All data is encrypted at rest (AES-256 in S3 and RDS) and in transit (TLS 1.2+).
* **Anonymization:** Student identifying information is decoupled from the payload prior to LLM evaluation to eliminate algorithmic bias.

## 4. Strategic Business Value (OpEx Reduction)
This architecture is designed not as an immediate replacement for human labor, but as a strategic asset for long-term resource reallocation. 
* **Phase 1 (Pilot):** Shadow-grading historical, anonymized data to establish baseline accuracy and latency.
* **Phase 2 (Augmentation):** TAs utilize the AI as a co-pilot, reducing per-assignment grading time by an estimated 80%.
* **Phase 3 (Optimization):** Natural TA attrition over a 5-to-8-year horizon allows the department to permanently shrink its grading budget, reallocating human capital to research and high-value 1-on-1 student tutoring.

---
**Copyright © 2026. All Rights Reserved.**
