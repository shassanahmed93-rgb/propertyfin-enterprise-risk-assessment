# GLBA: Initial Applicability and Risk Mapping

## Why it may matter
The Gramm-Leach-Bliley Act (GLBA) includes privacy and safeguards requirements for covered financial institutions. Whether PropertyFin itself is a covered financial institution, and which obligations apply to it as a service provider to lender customers, depends on its actual activities, legal status, contracts, and applicable rules. Do not assume every fintech or vendor is automatically directly subject to every GLBA requirement.

## Relevant themes
- Safeguards for customer information held by covered financial institutions.
- Risk assessment and a security program proportionate to identified risks.
- Access controls, encryption, monitoring, service-provider oversight, incident response, and disposal.
- Contractual and operational responsibilities between lender customers and service providers.

## Project mapping

| Project risk | Relevant theme | Real evidence to examine |
|---|---|---|
| R-01 / R-09 | Access control and protection of customer information | IAM policies, MFA coverage, access reviews, joiner/mover/leaver records |
| R-05 | Safeguards for stored customer information | Cloud configuration, encryption settings, public-access controls |
| R-06 | Service-provider oversight | Vendor inventory, due diligence, contract clauses, assurance reports |
| R-10 | Monitoring and incident response | Log coverage, alert tests, incident plan, exercise records |
| R-08 | Availability and recovery safeguards | Backup policy, restore tests, recovery objectives |

## Applicability questions for counsel/compliance
1. Does PropertyFin's activity meet the applicable definition of a financial institution under GLBA and implementing regulations?
2. Is PropertyFin handling customer information on behalf of a covered financial institution, and what contractual safeguards are required?
3. Which regulator, rule, and customer-specific contractual requirements apply?
4. Are there applicable exemptions or state-law overlays?

**Caution:** Educational mapping only, not a legal conclusion or GLBA compliance assessment.
