# GreenThreads HR AI Portfolio — Denver Store #13 Launch

**Author:** Isabel Criswell | **Function:** Human Resources (Talent Acquisition & Store Staffing Operations)  
**Mandate:** Staff Denver Store #13 (14 headcount) within 90 days (July 14 – October 12, 2026) under a **$65,000 People budget** with **zero new corporate headcount**.

## Executive Summary & Portfolio Positioning

As an HR operations analyst supporting GreenThreads' Store #13 launch, my focus is **operationalizing AI responsibly**: pairing rapid data synthesis with strict data-integrity, privacy, and human-in-the-loop governance. Across a quarter-long engagement, I scoped an HR automation workflow, audited conflicting hiring policies, quantified an **18.2% Sales Associate offer-acceptance bottleneck**, reconciled HR's staffing plan against Finance's actual spend ledger, and built a reusable **ChatGPT Edu Project** any full-time HR generalist can run without technical training.

> **Core Takeaway:** GreenThreads does not have an applicant-volume problem (88 Sales Associate applicants); it has an offer-conversion problem driven by uncompetitive pay ($17.50/hr vs. unverified $19.75/hr benchmark) and a 98.7-day application-to-start gap. Resolving this requires staged human outreach and a Finance ledger audit—not unverified AI predictions or unapproved payroll commitments.

## Repository Structure (`HW1/` – `HW5/`)

| Folder | Deliverable | What It Demonstrates |
| :--- | :--- | :--- |
| [HW1/](https://www.google.com/search?q=.%2FHW1%2F) | **Functional AI Brief** | Scoped Opportunity #1 (*Candidate Drop-Off Risk & Wage Sentiment Analyzer*) to absorb HR workload without adding HQ headcount; established PII and human-in-the-loop guardrails. |
| [HW2/](https://www.google.com/search?q=.%2FHW2%2F) | **Document & Policy Audit** | Audited *Employee Handbook v2026.1 (§3.1–3.4)*, the May 16 job posting, and the June 28 offer letter; surfaced the August vs. September 28 start-date conflict and separated verified facts from assumptions. |
| [HW3/](https://www.google.com/search?q=.%2FHW3%2F) | **Data Analysis & Executive Recommendation** | Analyzed 148 de-identified records (`GT_HR_Denver_Applicants.csv`), isolated the 6-seat Sales Associate bottleneck (18.2% acceptance), corrected metric misinterpretations, and proposed a $65K-capped 30-day pilot. |
| [HW4/](https://www.google.com/search?q=.%2FHW4%2F) | **Custom AI Assistant Build & Testing** | Built `GreenThreads HR Recruiting & Drop-Off Analyst` in ChatGPT Edu with PTCF instructions, 5 consolidated knowledge files, 4 functional tests, 4 adversarial break-tests, and documented iteration notes. |
| [HW5/](https://www.google.com/search?q=.%2FHW5%2F) | **Executive Brief & Visuals** | Quarter-long synthesis for CEO Marcus and CFO Jennifer, including the **HR vs. Finance cross-function reconciliation** (`GT_Finance_Spend_Transactions.csv`), Storytelling-with-Data charts, and candid AI limits. |

## Key Analytical Findings & Cross-Function Reconciliation

* **The Bottleneck:** Management roles are filled (7/14 seats), but **6 of 8 Sales Associate seats remain open**. Of 11 Sales Associate offers extended, only 2 were accepted (**18.2%** vs. **>75%** Handbook target), with **88.9%** of declines citing pay below expectations (5/9) or start dates too far out (3/9).
* **HR vs. Finance Contradiction:** HR's data supports raising Sales Associate offers from $17.50/hr to $19.00/hr and funding two full weeks of paid pre-opening training (Sept 28–Oct 11). Finance's ledger (`GT_Finance_Spend_Transactions.csv`) shows **$17,558.56 (27.0%)** of the $65,000 People budget is already spent/pending—and **52.9% ($5,822.42 of $11,000) of Training is already depleted** before training begins, partly due to cross-coded vendor charges (e.g., LinkedIn Talent coded to Pre-opening Payroll and Uniforms).
* **Resolution:** Hold $17.50/hr during immediate outreach to 8 stalled Sales Associates (`Days_Since_Last_Contact` ≥ 32 days), standardize the September 28 paid-training timeline, and gate any $19.00/hr adjustment on a Finance ledger audit and external Denver wage validation.

## Responsible AI & Testing Highlights

* **Zero-PII & Human Accountability:** The assistant strictly rejects raw candidate PII (names, emails, SSNs), operates exclusively on anonymized IDs (`APP-3074`), and never automates candidate rejection.
* **Break-Testing & Iteration:** Adversarial testing verified that the assistant refuses to fabricate missing 90-day attrition or cost-per-hire baselines, routes Colorado employment-law questions to Legal, and blocks unapproved wage promises. Following HW#4 feedback, candidate-facing compensation communication rules were tightened so even neutral check-in drafts require explicit Finance/CFO sign-off before any pay review is implied.

## Verification Note

All folders (`HW1/`–`HW5/`), charts, and Markdown files are public and verified to load in a signed-out private browser window.
