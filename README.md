# Campus-Scale AI Grading Pipeline — v1.0 Architecture Proposal (RFC)

> **Status:** `v1.0 — Proposed Architecture / Design Review` (not deployed). Authored as a university-scale cloud architecture proposal to gather faculty and cloud-engineering feedback before committing budget to a `v1.1` isolated proof of concept.

---

## 1. Problem & Scope

University CS and engineering departments face multi-week TA grading backlogs caused by manual evaluation bottlenecks, inconsistent turnaround times, and frequent cohort turnover.

This proposal outlines an event-driven AWS architecture connecting to **Canvas LMS via LTI 1.3** to run batch, **rubric-grounded first-pass evaluations** across code, text, and handwritten submissions. Professors upload a single course rubric; the pipeline generates structured draft feedback for the entire section; human TAs audit, adjust, and approve final grades.

### Explicit Non-Goals
* **No plagiarism or AI-authorship detection:** Out of scope to avoid false-positive academic-integrity risk. The system optimizes strictly for TA turnaround speed and rubric consistency.
* **No autonomous final grading:** Every score remains a *draft* until approved by a human TA or instructor.

---

## 2. Proposed Serverless Architecture (`v1.0`)

```text
[ Canvas LMS (LTI 1.3 Webhook) ]
               │
               ▼
   [ API Gateway (JWT + AWS WAF) ]
               │
               ▼
 [ Amazon S3 — Encrypted Ingestion ]
               │
               ▼
   [ AWS Step Functions + Lambda ]
       ├── Code / Text ──────────────────┐
       └── Handwritten PDF / Image       │
                 │                       │
                 ▼                       │
        [ Amazon Textract OCR ]          │
                 │                       │
                 └───────────────────────┘
                         │
                         ▼  (Pre-LLM PII Redaction + Cached Rubric Prefix)
             [ Amazon Bedrock ]
             - Objective/structured: Claude Haiku 5.5 (or Gemma 4)
             - Nuanced essays/code:  Claude Sonnet 5.5
                         │
                         ▼
   [ Aurora serverless (PostgreSQL) ]  ──►  [ Draft Grade Sync -> Canvas ]
                                                      │
                                                      ▼
                                            [ Human TA Review ]
```

### Workflow Breakdown
1. **Ingestion:** Canvas triggers an LTI 1.3 webhook through API Gateway (JWT + WAF). Raw submissions land in an encrypted S3 bucket.
2. **Multimodal Orchestration:** S3 uploads trigger Step Functions + Lambda. Code/text submissions route directly to Bedrock; handwritten PDFs/images run through **Amazon Textract** first so spatial text feeds into the same evaluation payload.
3. **Rubric-Grounded Evaluation:** Student PII is stripped before inference. The professor's rubric sits in trusted system context (leveraging **prompt caching** across batch evaluations to cut repeat input tokens), while student work is wrapped as untrusted input behind **Bedrock Guardrails** prompt-attack filtering.
4. **Persistence & Human Audit:** Draft scores, rubric rationales, and anonymized references log to **Amazon Aurora serverless (PostgreSQL)** and sync back to Canvas as draft grades for TA approval.

---

## 3. Key Architecture Decisions & Trade-Offs

| Decision | `v1.0` Choice | Alternative Rejected | Why & When to Revisit |
| :--- | :--- | :--- | :--- |
| **Orchestration** | Step Functions + Lambda | Custom SQS worker polling | Deterministic state handling, retries, and visibility for multimodal branching; revisit if raw transition volume favors SQS cost. |
| **LLM Hosting** | **Amazon Bedrock** (`Claude Haiku 5.5` / `Sonnet 5.5`; `Gemma 4` alternative) | Direct external Gemini API | Keeps student payloads inside AWS IAM/VPC boundaries under one compliance perimeter. External Gemini remains viable only if institutional DPA/FERPA terms approve cross-cloud egress. |
| **Database** | **Aurora serverless (PostgreSQL)** (`MinCapacity=0` in pilot/dev) | Always-on RDS or default RDS Proxy | Scale-to-zero avoids idle compute charges between semesters; **RDS Proxy** is deferred for `v1.0` because its 8-ACU minimum baseline (~$87.60/mo) and persistent connections prevent auto-pause. |
| **Model Routing** | Two-tier (Haiku 5.5 default → Sonnet 5.5 escalation) | Single frontier model for all work | Keeps per-section inference spend proportional to assignment complexity. |

### Cost Reality (Foundations vs. Workloads)
Unlike a solo side project, campus-wide rollout carries real spend driven by both consumption and optional baseline services:
* **Cloud Foundations (fixed baselines if enabled):** RDS Proxy (~$87.60/mo minimum), AWS WAF (~$5/mo Web ACL + $1/mo per rule), and KMS customer-managed keys ($1/mo per key). Dev/demo variants can cut baseline costs dramatically by dropping RDS Proxy, using AWS-managed keys, and enabling `MinCapacity=0` on Aurora serverless.
* **Cloud Workloads (usage-driven):** Textract OCR ($0.0015/page basic text up to $0.05–$0.07/page for Forms/Tables/Queries on first 1M pages/mo) plus Bedrock tokens (substantially reduced on batch runs via rubric prompt caching).

*(Note: Canvas launched its built-in IgniteAI Grading Assistance in April 2026 as a disabled-by-default, single-submission add-on limited to text/PDF/DOCX; this proposal specifically targets the remaining gap around batch department workflows, multimodal code/handwriting pipelines, and sub-account visibility.)*

---

## 4. Security & FERPA Alignment

* **Data Residency & Training Policy:** Amazon Bedrock does not use customer prompts or completions to train underlying foundation models, keeping student work isolated within AWS account boundaries.
* **Access & Perimeter:** Least-privilege IAM roles, API Gateway JWT validation, AWS WAF, and institution-approved Canvas LTI 1.3 Developer Keys (`client_id`, `deployment_id`, JWK).
* **Encryption & Bias Controls:** AES-256 encryption at rest (S3, Aurora, KMS), TLS 1.2+ in transit, and pre-LLM PII anonymization so identifying student data never reaches the evaluator model.
* **Prompt-Injection Defense:** Strict system/user delimiter isolation plus Bedrock Guardrails filtering so hidden text in student files cannot manipulate rubric scores.

---

## 5. Phased Roadmap

* **`v1.0` (Current):** Architecture RFC, Project Charter, SRS, threat/cost model, and department design review.
* **`v1.1` (Isolated PoC):** Postman-tested ingress perimeter (`API Gateway → S3 → KMS → Lambda`) prior to requesting Canvas admin LTI credentials.
* **Phase 1 — Shadow Pilot:** Run against historical, anonymized assignments to benchmark grading agreement, latency, and cost per 100 submissions.
* **Phase 2 — TA Co-Pilot:** Deploy draft-only feedback loops with TAs approving every grade *(targeting substantial turnaround reductions — to be measured empirically during Phase 1, not pre-claimed).*

---

## 6. Open Questions for Reviewers

1. What batch-completion SLA is acceptable during peak finals-week submission spikes?
2. Should the FERPA boundary mandate AWS-only Bedrock models, or is cross-cloud evaluation with Gemini acceptable under a university DPA?
3. What dead-letter/retry policy and alerting owner should handle failed Canvas LTI 1.3 grade-sync webhooks?
4. Should handwritten math/diagram evaluations run through Textract first, or native multimodal vision directly?

---

## License & Notice

**Copyright © 2026 Sabal Oberoi. All Rights Reserved.** Published publicly strictly for portfolio demonstration and academic/peer design review. No license is granted for commercial deployment or redistribution without written permission.
