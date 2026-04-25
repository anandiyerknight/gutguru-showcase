# GutGuru — India's first clinical AI-native CRM for nutrition practice

> Production SaaS. Built solo. Live on Railway with real nutritionists and real patients.
> This repo is a **portfolio writeup** — the source is private.

**Live:** [gutguru.in](https://gutguru.in) *(update with your actual URL)*
**Stack:** React · TypeScript · Node.js · Express · PostgreSQL · Claude API · Railway

---

## The problem

Indian nutritionists managing 30–80 active clients were spending **3–5 hours per diet plan** in Excel, copy-pasting from PDFs of lab reports, cross-referencing ICMR guidelines, and manually tracking 40+ health variables per patient.

Existing global tools (MyFitnessPal, Cronometer) don't handle:
- India-specific foods, lab markers, and clinical protocols
- Multi-nutritionist practices with credit-based billing
- AI-generated diet plans grounded in patient lab data

## The build

End-to-end SaaS platform, built and shipped solo:

- **Frontend** — React + TypeScript, admin portal, nutritionist workspace, patient intake flow
- **Backend** — Node.js + Express, PostgreSQL with 14 tables (patients, labs, plans, credits, audits)
- **AI engine** — Claude Sonnet 4.6 for diet plan generation, with prompt caching to keep cost <₹1 per plan
- **RAG** — patient-similarity embeddings for "plans that worked for similar patients"
- **Billing** — credit-based model (₹500 min top-up = 20 credits, 1 credit per plan)
- **Auth** — multi-tenant: admin → nutritionist → patient

## Architecture

```
   Nutritionist UI (React/TS)
            │
            ▼
   Express API (Node.js)  ──►  PostgreSQL
            │                   (14 tables)
            ▼
   AI Pipeline ──►  Claude API (Sonnet 4.6)
            │        + prompt cache
            ▼
   RAG: patient embeddings for similarity
```

## Key technical decisions

- **Claude over GPT-4** — better instruction-following for clinical constraints; prompt caching cuts cost 80% on repeated patient templates
- **PostgreSQL, not MongoDB** — clinical data is relational; audit requirements demand ACID
- **Railway, not AWS** — solo-operator ergonomics; sub-minute deploys; zero-infra toil
- **Credit billing, not subscription** — matches Indian nutritionist cash-flow pattern; lowers acquisition friction

## Outcomes

- **Time-to-plan: 3–5 hrs → 15–30 min** (10–20× faster)
- Live in production with multiple active nutritionists
- 60+ India-specific lab markers modeled
- 15 clinical condition protocols (PCOS, Type 2 diabetes, hypothyroidism, etc.)

## Screenshots

### Nutritionist dashboard
![Dashboard](screenshots/01-dashboard.png)

### Lead management
![Leads](screenshots/02-leads.png)

### Patient reports
![Reports](screenshots/03-all-reports.png)

### India-specific food library
![Food Library](screenshots/04-food-library.png)

### Blood report parsing (Gemini OCR → structured lab markers)
![Blood Reports](screenshots/05-blood-reports.png)

### Admin food editor
![Admin Food Editor](screenshots/16-admin-food-editor.png)

## Why this was hard

- Clinical data modeling for India had no prior art — had to work with a practicing nutritionist partner to encode ICMR guidelines into structured constraints
- AI diet-plan generation must never hallucinate — used structured output + validation layer against the lab-marker protocols
- Solo dev = discipline on scope; chose RAG over fine-tuning, prompt caching over custom models

## Contact

If you want to see the actual code or a live walkthrough, reach out: iyeranand91@gmail.com · [LinkedIn](https://linkedin.com/in/anand-iyer-3322a3206)
