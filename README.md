# PropertyFin Enterprise Risk Assessment

A fictional, evidence-led enterprise risk assessment for a property valuation fintech. This entry-level GRC portfolio project demonstrates risk methodology, asset and data inventory, threat scenario analysis, inherent/residual scoring, control design and operating-effectiveness review, regulatory awareness, executive reporting, and formal risk acceptance.

> **Portfolio simulation only.** PropertyFin Technologies, its people, systems, data, assessment results, approvals, and dates are fictional. This is not a real audit, legal opinion, certification, or compliance determination.

## Target role and requirement demonstrated

**Target roles:** Junior GRC Analyst, IT Risk Analyst, Risk & Compliance Analyst.

**Requirement:** Run risk assessments, evaluate whether controls work, and apply regulatory requirements such as GLBA, CCPA/CPRA, and GDPR.

## What is included

- A defined 5×5 likelihood/impact methodology and risk acceptance thresholds.
- Fictional company profile, operating context, and assessment scope.
- Asset inventory and data classification.
- Ten threat scenarios with inherent and residual ratings.
- Risk register with owners, treatment decisions, due dates, and review dates.
- Control assessment separating design adequacy from operating effectiveness.
- High-level GLBA, CCPA/CPRA, and GDPR applicability mapping.
- Executive summary and formal risk acceptance record with fictional approval and review date.

## How to run / review

No software installation, credentials, live systems, or network scanning are required.

1. Read `methodology/risk-scoring-methodology.md`.
2. Review `company-profile/fictional-company-profile.md`.
3. Open CSV files in `assets/` and `risk-assessment/` using Excel or Google Sheets.
4. Read the ten scenarios in `risk-assessment/threat-scenarios.md`.
5. Compare the risk register with `risk-assessment/control-effectiveness.csv`.
6. Review `executive-report/executive-summary.md` and `risk-acceptance/formal-risk-acceptance.md`.

Import CSV files into Google Sheets or Excel. Filters can sort by residual score, owner, treatment, or status.

## Assessment snapshot

- **Business:** Fictional property valuation fintech serving lenders, investors, and property customers.
- **Scope:** Customer and property data, valuation models, APIs, cloud infrastructure, identity, endpoints, vendors, backups, and privacy operations.
- **Scoring:** Likelihood 1–5 × impact 1–5.
- **Scenarios:** 10.
- **Assets:** 18.
- **Risk acceptance:** One time-bound Moderate residual risk with fictional executive approval and review date of 31 March 2027.

## What I would do differently in production

1. Confirm legal entity, services, jurisdictions, data flows, contractual roles, and regulatory applicability with Legal and Compliance.
2. Obtain leadership approval for risk appetite and scoring thresholds.
3. Use interviews, architecture diagrams, cloud configurations, contracts, tickets, logs, and independently sampled evidence rather than simulated evidence notes.
4. Validate control populations and samples over an agreed period; test design and operating effectiveness separately.
5. Link risks to control IDs, assets, business services, regulatory obligations, incidents, and remediation tickets in a governed GRC system.
6. Calibrate likelihood using incident history, threat intelligence, exposure, and control performance; validate impact with business owners.
7. Require independent approval for risk acceptance, enforce expiry dates, and escalate overdue reviews.
8. Have counsel validate GLBA, CCPA/CPRA, and GDPR obligations before making compliance representations.

## What I learned

Risk scoring is a prioritization tool, not a measurement of certainty. The same score can hide very different situations, so narrative, assumptions, control evidence, and business context matter. I learned to distinguish inherent risk from residual risk and to avoid treating a documented control as proof that it works. Risk acceptance is a governance decision, not a way to make a risk disappear: it needs an accountable owner, rationale, compensating measures, an authorized approver, an expiry/review date, and triggers for reconsideration.

## Limitations

- Fictional organization and evidence; no real customer data, credentials, infrastructure, or vendor systems were accessed.
- No vulnerability scanning or penetration testing was performed.
- Regulatory mapping is high-level and non-exhaustive.
- Ratings are illustrative judgments based on stated assumptions.
- Control effectiveness results are simulated and must not be represented as independently audited findings.

## Repository structure

```text
.
├── README.md
├── company-profile/
│   └── fictional-company-profile.md
├── methodology/
│   ├── risk-scoring-methodology.md
│   └── risk-treatment-criteria.md
├── assets/
│   ├── asset-inventory.csv
│   └── data-classification.csv
├── risk-assessment/
│   ├── threat-scenarios.md
│   ├── risk-register.csv
│   └── control-effectiveness.csv
├── regulatory-mapping/
│   ├── GLBA.md
│   ├── CCPA-CPRA.md
│   └── GDPR.md
├── executive-report/
│   └── executive-summary.md
└── risk-acceptance/
    └── formal-risk-acceptance.md
```
