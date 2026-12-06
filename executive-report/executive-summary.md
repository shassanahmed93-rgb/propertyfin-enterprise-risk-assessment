# Executive Risk Assessment Summary

**Organization:** PropertyFin Technologies (fictional)  
**Assessment date:** 6 December 2026  
**Prepared by:** GRC Portfolio Assessment (simulated)  
**Scope:** Customer portal, lender API, valuation engine, data pipeline, cloud environment, workforce identity/endpoints, vendors, backups, and privacy operations.

## Executive view
This initial assessment identified ten material risk scenarios across customer data confidentiality, API tenant isolation, valuation integrity, cloud configuration, third-party dependencies, privacy request fulfillment, resilience, privileged access, and incident detection. The highest-priority exposures are compromised account access, broken object-level authorization, and cloud storage exposure. These risks could affect restricted customer/property data, lender confidence, valuation reliability, and service commitments.

The assessment uses a qualitative 5×5 likelihood and impact method. Inherent scores range from 12 to 20. After crediting only controls described as implemented and supported by the fictional evidence samples, residual scores range from 6 to 15. Three risks remain High and require management-visible treatment plans.

## Key observations
1. **Identity and tenant isolation need stronger assurance.** MFA coverage and access-review closure are not fully evidenced, while API tests do not yet demonstrate complete cross-tenant authorization coverage.
2. **Cloud and data governance need preventive validation.** Storage encryption and baseline configuration are present in the simulation, but public-access alert routing and privacy deletion propagation need stronger end-to-end evidence.
3. **Resilience and detection are improving but not complete.** Sample backup restoration and central logging exist; cross-region recovery and after-hours escalation require further validation.
4. **Control evidence matters.** A control's existence or design does not establish operating effectiveness. The control assessment records evidence limitations and does not treat planned work as a functioning control.

## Risk disposition
- **Critical inherent risks:** R-01 and R-03 (20 each).
- **High residual risks:** R-01, R-03, and R-05.
- **Time-bound accepted risk:** R-08, backup recovery automation. Residual rating is Moderate (8). The COO's fictional approval is conditional on daily backup monitoring, quarterly sample restore tests, and review by 31 March 2027.
- **Treatment priority:** Complete tenant-isolation testing, broaden phishing-resistant MFA, and implement preventive cloud storage guardrails.

## Decisions requested from leadership
1. Sponsor remediation of R-01, R-03, and R-05 with accountable owners and target dates.
2. Require monthly reporting on Critical/High risks until residual exposure is reduced.
3. Confirm that the R-08 acceptance remains within delegated risk appetite and revisit it by 31 March 2027.
4. Direct Legal/Privacy to validate GLBA service-provider obligations, CCPA/CPRA applicability, and GDPR territorial scope and role allocation before making compliance representations.

## Limitations
This is a fictional portfolio exercise using assumed assets, threats, controls, and evidence. It is not an audit, legal opinion, penetration test, privacy impact assessment, or certification. Actual conclusions require interviews, system evidence, validated populations and samples, business impact analysis, legal review, and management approval.
