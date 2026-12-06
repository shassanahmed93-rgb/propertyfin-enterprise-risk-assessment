# Risk Scoring Methodology

## 1. Purpose and sequence
This method provides a consistent, explainable way to identify, prioritize, assign, treat, and review information-security and privacy risks at fictional PropertyFin Technologies.

1. Identify business services, assets, data, dependencies, and threat sources.
2. Describe a plausible threat event, vulnerability/condition, and business consequence.
3. Score inherent likelihood and impact before considering controls.
4. Record existing controls and assess design adequacy and operating effectiveness separately.
5. Score residual likelihood and impact after considering controls that are relevant, suitably designed, implemented, and supported by operating evidence.
6. Assign an accountable risk owner and select a treatment decision.
7. Track action owners, due dates, target residual ratings, and review dates.
8. Escalate risks outside appetite and document any authorized acceptance.

## 2. Likelihood scale

| Score | Label | Definition |
|---:|---|---|
| 1 | Rare | Exceptional; requires multiple unusual conditions; no known relevant occurrence in the assumed environment |
| 2 | Unlikely | Could occur, but not expected in normal operations; limited exposure or strong preventive barriers |
| 3 | Possible | Credible event with a plausible path; may occur at some point |
| 4 | Likely | Elevated exposure, recurring attempts, known weaknesses, or relevant incidents make occurrence probable |
| 5 | Almost certain | Active exploitation, repeated occurrence, or exposed conditions make occurrence expected without intervention |

Likelihood is an informed qualitative judgment, not a statistical probability. In production, calibrate it with incident history, threat intelligence, attack surface, exposure, and control performance.

## 3. Impact scale
Assess the highest credible impact across confidentiality, integrity, availability, financial, legal/regulatory, customer, and reputational dimensions.

| Score | Label | Definition |
|---:|---|---|
| 1 | Insignificant | Local inconvenience; negligible data or service impact; quickly reversible |
| 2 | Minor | Limited internal/customer impact; short disruption; low recovery effort |
| 3 | Moderate | Material service degradation or limited sensitive-data exposure; manageable remediation and notification analysis |
| 4 | Major | Significant customer/business disruption, substantial sensitive-data exposure, material financial/legal exposure, or unreliable valuation outputs |
| 5 | Severe | Broad or prolonged outage, large-scale restricted-data compromise, material financial harm, systemic integrity failure, or serious regulatory/customer consequences |

## 4. Calculation and rating bands
**Risk score = Likelihood × Impact.** Scores range from 1 to 25.

| Score | Rating | Required response |
|---:|---|---|
| 1–4 | Low | Routine management; review at least annually |
| 5–9 | Moderate | Owner-managed treatment or documented rationale; review at least semi-annually |
| 10–16 | High | Documented treatment plan, management visibility, quarterly review |
| 17–25 | Critical | Prompt escalation; immediate containment or executive-approved plan; monthly review |

A score is a prioritization aid. A low numerical score does not override legal obligations, customer commitments, or risk appetite.

## 5. Inherent and residual risk
- **Inherent risk:** Exposure before considering controls.
- **Residual risk:** Exposure remaining after considering controls that are relevant, suitably designed, implemented, and supported by operating evidence.
- A control that is only planned, documented, or not tested should not be credited as fully effective.
- Where operating evidence is insufficient, use a conservative residual rating and record the evidence gap.

## 6. Control assessment dimensions

| Dimension | Question | Example result |
|---|---|---|
| Design adequacy | If performed as described, would the control address the risk? | Adequate / Needs improvement / Inadequate |
| Implementation | Is the control deployed and assigned? | Implemented / Partial / Not implemented |
| Operating effectiveness | Did it operate consistently during the period, based on sufficient evidence? | Effective / Partially effective / Ineffective / Not tested |
| Evidence quality | Is evidence relevant, complete, attributable, and time-bounded? | Strong / Limited / Insufficient |

## 7. Risk acceptance guardrails
Acceptance is not a treatment for a legal requirement that cannot lawfully be waived. It is only considered where:
- Residual risk is within delegated acceptance authority and appetite.
- The risk owner documents business rationale and alternatives.
- Compensating controls and monitoring are defined.
- An authorized executive approves the specific residual exposure.
- The record has an expiry/review date and trigger events.
- The risk is re-evaluated after material changes or incidents.

The simulation accepts one Moderate residual risk temporarily, subject to compensating controls and review. This is fictional approval, not a real signature.

## 8. Governance and limitations
The method is illustrative. A real organization should approve its risk appetite, calibrate thresholds with business leadership, define escalation SLAs, and periodically validate scoring consistency. Privacy, safety, legal, and contractual requirements may require action regardless of calculated score.
