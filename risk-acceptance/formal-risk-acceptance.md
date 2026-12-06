# Formal Risk Acceptance Record

> **SIMULATED APPROVAL ONLY:** PropertyFin Technologies, the approver, the decision, and the evidence are fictional. This record is a portfolio demonstration and is not a real executive signature or authorization.

## Decision record

| Field | Value |
|---|---|
| Acceptance ID | RA-2026-008 |
| Risk ID | R-08 |
| Risk title | Backups cannot be restored within business recovery needs |
| Risk owner | Head of Engineering |
| Executive approver | Chief Operating Officer (COO) |
| Decision | Accept residual risk temporarily |
| Decision date | 6 December 2026 |
| Residual likelihood | 2 - Unlikely |
| Residual impact | 4 - Major |
| Residual score | 8 - Moderate |
| Review / expiry date | 31 March 2027 |
| Status | Accepted - time-bound |

## Risk statement
If PropertyFin's backup recovery process cannot restore production data within required business recovery objectives, a significant service disruption or data loss could affect customers, lender integrations, and valuation operations.

## Business rationale
The simulated quarterly sample restore completed successfully, and encrypted backups with defined retention are in place. Full automated cross-region recovery has not yet been funded or implemented. Management accepts the remaining Moderate exposure for a limited period while prioritizing tenant-isolation and cloud-storage remediation.

This acceptance does not waive customer commitments, legal obligations, or mandatory security requirements. If actual recovery capability is below contractual or legal requirements, the activity must be remediated rather than accepted.

## Compensating controls and conditions
1. Daily monitoring of backup job completion and failures.
2. Quarterly sample restore tests with documented results and accountable reviewer.
3. Restricted access to backup administration and separate backup credentials.
4. Escalation of any failed backup or restore test to the Head of Engineering and COO within one business day.
5. Maintain a documented manual recovery runbook until automated cross-region recovery is implemented.

## Approval statement
**Fictional approval:** “I acknowledge the described residual risk and accept it temporarily under the conditions and review date above. This approval expires on 31 March 2027 unless re-assessed and explicitly renewed.”

**Approver:** Jordan Lee, Chief Operating Officer (fictional)  
**Approval method:** Simulated written approval recorded in this portfolio artifact  
**Approval date:** 6 December 2026

## Mandatory review triggers
- Any failed backup or restore test.
- Material change to hosting architecture or recovery objectives.
- Significant outage, ransomware event, or data integrity incident.
- New customer contract with stricter recovery commitments.
- Change in applicable legal or regulatory requirements.

## Review outcome
At the review date, the risk owner must provide backup success metrics, restore-test evidence, recovery-time results, open exceptions, and implementation status for automated cross-region recovery. The COO must then close, extend, or reject the acceptance. No silent renewal is permitted.
