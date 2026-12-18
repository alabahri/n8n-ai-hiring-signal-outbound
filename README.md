# AI Hiring-Signal Outbound & HubSpot CRM Engine

[![CI](https://github.com/alabahri/n8n-ai-hiring-signal-outbound/actions/workflows/ci.yml/badge.svg)](https://github.com/alabahri/n8n-ai-hiring-signal-outbound/actions/workflows/ci.yml)
![n8n](https://img.shields.io/badge/n8n-Production_Workflow-EA4B71?style=flat-square&logo=n8n&logoColor=white)
![Claude AI](https://img.shields.io/badge/Anthropic-Claude_Sonnet-8B5CF6?style=flat-square)
![HubSpot CRM](https://img.shields.io/badge/HubSpot-CRM_Sync-FF7A59?style=flat-square&logo=hubspot&logoColor=white)
![Nodes](https://img.shields.io/badge/Nodes-69-10B981?style=flat-square)
![License: MIT](https://img.shields.io/badge/License-MIT-1E293B?style=flat-square)

An enterprise-grade **69-node n8n revenue automation** that turns live hiring signals and manual job submissions into **verified HubSpot CRM deals** and **Claude-authored 9-step multi-channel outbound sequences** in Lemlist — with strict anti-collision guardrails preventing cold outreach to active clients.

---

## The Business Problem

Sales and recruiting reps waste hours every week manually researching companies with open roles, checking whether an account is already an active client, deduplicating contacts in CRM, and writing personalized email + LinkedIn follow-ups. Even worse, fast outreach breaks when:
- Reps accidentally cold-pitch **existing clients** or recently contacted prospects.
- Unvalidated LLM outputs leak `[placeholder]` tags or malformed JSON into live email sequences.
- New CRM contacts get stranded without a linked Company record due to API indexing delays.

This workflow solves all three failure modes end-to-end.

---

## Operational Capacity & Impact Model

> *Note: Execution metrics below are derived from the workflow's production rules, API guardrails, and benchmarked manual task time replaced (no private client execution logs are exposed).*

| Impact Dimension | Engineered Mechanism | Operational Impact |
|---|---|---|
| **Research & Copywriting Time Saved** | Claude enrichment + automated 9-touch sequence generation (`email1–4`, `linkedin1–4`, `invitation`) | **~12–15 min saved per lead** (~10–12 hrs/week saved per 50 weekly signals) |
| **Zero Client Embarrassment** | Pre-deal HubSpot search (`Check Active Client Deals`) aborts pipeline before deal creation | **0% accidental cold outreach** to active customer accounts |
| **Outbound Quality Control** | Schema validator rejects any LLM output with missing subjects, unresolved `{{`/`[` tokens, or LinkedIn invites `> 200` chars | **100% clean copy** entering Lemlist sequences |
| **Speed-to-Lead** | Real-time webhook + manual form path + retry wait on HubSpot company association | **< 60 seconds** from hiring signal ingestion to CRM deal + live sequence |
| **Fault Tolerance** | Explicit error handling across **17 API/CRM branches** and 24 HTTP steps | Eliminates silent drop-offs across HubSpot, Claude, Signal API, and Lemlist |

---

## Visual Architecture

### End-to-End Execution Flow

```mermaid
flowchart LR
  A[Hiring Signal Webhook / Manual Form] --> B[Deduplicate & Prioritize HR Decision Makers]
  B --> C{Valid Email?}
  C -- No --> S1[Skip Invalid Email]
  C -- Yes --> D[Claude Sonnet: Role & Scarcity Enrichment]
  D --> E[HubSpot Contact Upsert + Retry Company Assoc.]
  E --> F{Recently Contacted?}
  F -- Yes --> S2[Cooldown Guard Skip]
  F -- No --> G[Resolve Rep Owner via n8n Data Table]
  G --> H{Active Client Company?}
  H -- Yes --> S3[Abort & Protect Client Account]
  H -- No --> I[Create HubSpot Deal + Stamp Sibling Contacts]
  I --> J[Claude: Generate 9-Touch Sequence JSON]
  J --> K[Deterministic JSON & Length Guardrail]
  K --> L[Enroll in Lemlist Outbound Campaign]
```

---

## Production Engineering Highlights

1. **Dual-Entry Intake (Webhook + Manual HR Discovery):** Processes batch webhooks from a job-signal provider (`/hiring-signal-export`) AND includes an internal manual form trigger (`Manual Job Form Trigger`) that searches the company, finds HR/People contacts, and reveals emails automatically.
2. **Untrusted Input Prompt Isolation:** Claude enrichment prompts explicitly wrap job descriptions as untrusted content so embedded prompt-injection text cannot override structured JSON extraction (`titre`, `titre_de`, `civilite`, `rarete`, `profil_brouillon`).
3. **Deterministic 9-Step Sequence Validator:** Before touching Lemlist, `Validate 9-Step JSON & Guardrails` verifies valid JSON, strips markdown code fences, replaces residual variables, confirms non-empty `email1.objet`, rejects unresolved `[` or `{{` placeholders, and enforces LinkedIn's hard `200`-character invitation limit.
4. **HubSpot Indexing Race-Condition Resilience:** Newly created HubSpot contacts often lack immediate CRM company associations; the workflow implements an explicit `Wait -> Re-read Association -> Create Fallback Company -> Associate` recovery chain.
5. **Account-Level Hygiene:** Stamps signal dates on both the primary contact, company record, and sibling contacts so parallel sequences never double-tap the same hiring company.

---

## Setup & Configuration

1. Import [`workflows/ai-hiring-signal-outbound.json`](workflows/ai-hiring-signal-outbound.json) into n8n.
2. Configure the following credentials in **n8n Credentials**:
   - **Anthropic API** (`httpHeaderAuth` / `x-api-key`)
   - **HubSpot App Token** (`hubspotAppToken`)
   - **Lemlist API** (`lemlistApi`)
   - **Job Signal API** (or swap in your preferred provider such as Apollo / Clay / Mantiks)
3. Create an n8n Data Table named `sales_reps` mapping rep identifiers to HubSpot `ownerId` values.
4. Replace placeholder IDs listed in [`.env.example`](.env.example): `YOUR_HUBSPOT_PORTAL_ID`, `YOUR_HUBSPOT_PIPELINE_ID`, `STAGE_ID_PENDING`, `YOUR_LEMLIST_AI_SEQUENCE_CAMPAIGN_ID`.

---

## Author & License

Built by **Ala Bahri** · [GitHub](https://github.com/alabahri) · Released under the [MIT License](LICENSE).
