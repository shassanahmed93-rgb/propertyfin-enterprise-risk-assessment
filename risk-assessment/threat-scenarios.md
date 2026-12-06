# Ten Threat Scenarios

The scenarios below are fictional and scoped to the PropertyFin assumptions. Ratings are recorded in `risk-register.csv`.

## R-01: Unauthorized access to customer/property records
- **Assets/data:** Customer portal and production database; restricted personal and property data.
- **Threat event:** An attacker uses a compromised employee account to query customer records.
- **Conditions:** Credential theft, insufficient phishing-resistant MFA coverage, excessive permissions.
- **Business consequence:** Confidentiality breach, customer harm, investigation and notification costs.
- **Existing controls:** SSO, MFA for privileged users, role-based access, quarterly access review.
- **Assessment note:** MFA and access review reduce exposure, but review evidence and non-privileged coverage need ongoing validation.

## R-02: Ransomware or destructive malware on workforce endpoints
- **Assets/data:** Employee endpoints, shared workspaces, valuation operations.
- **Threat event:** Malware encrypts files or disrupts staff access after endpoint compromise.
- **Conditions:** Phishing, delayed patching, insufficient endpoint isolation.
- **Business consequence:** Operational disruption, possible data exfiltration, recovery expense.
- **Existing controls:** Endpoint protection, managed device policy, backups, security awareness.

## R-03: API abuse or broken object-level authorization
- **Assets/data:** Lender API, customer/property records.
- **Threat event:** An authenticated API user accesses another tenant's valuation or property records.
- **Conditions:** Inadequate object-level authorization tests, weak rate limiting, inconsistent tenant isolation.
- **Business consequence:** Cross-customer disclosure, contractual breach, loss of trust.
- **Existing controls:** API gateway, authentication, code review, automated tests; tenant-authorization tests need stronger evidence.

## R-04: Valuation model or input data tampering
- **Assets/data:** Valuation engine, model artifacts, comparable-sales inputs.
- **Threat event:** An unauthorized or unreviewed change alters model parameters or source data.
- **Conditions:** Weak separation of duties, incomplete change approvals, limited model lineage.
- **Business consequence:** Inaccurate valuations, financial decisions based on unreliable outputs, disputes.
- **Existing controls:** Version control, peer review, release approvals, model monitoring.

## R-05: Cloud storage misconfiguration
- **Assets/data:** Object storage containing reports, exports, backups.
- **Threat event:** A storage bucket or object becomes publicly accessible or is shared too broadly.
- **Conditions:** Misconfiguration, drift, missing preventive policy, inadequate alerting.
- **Business consequence:** Exposure of customer or property records and generated reports.
- **Existing controls:** Private-by-default templates, encryption, configuration monitoring.

## R-06: Third-party property-data provider compromise
- **Assets/data:** Data ingestion pipeline, licensed property datasets, vendor credentials.
- **Threat event:** A data provider is compromised or supplies manipulated/inaccurate records.
- **Conditions:** Weak vendor due diligence, broad integration credentials, limited data validation.
- **Business consequence:** Incorrect valuations, data integrity issues, downstream customer impact.
- **Existing controls:** Vendor review, API credentials, schema validation, reconciliation checks.

## R-07: Privacy request or deletion failure
- **Assets/data:** Customer profile, support platform, analytics stores, backups.
- **Threat event:** A valid access/deletion request is missed, delayed, or incompletely fulfilled.
- **Conditions:** Data inventory gaps, unclear controller/processor roles, manual workflows, backup retention complexity.
- **Business consequence:** Privacy rights failure, regulatory/customer complaints, remediation costs.
- **Existing controls:** Privacy request workflow, data inventory, retention schedule; end-to-end deletion testing is incomplete.

## R-08: Inadequate backup restoration
- **Assets/data:** Production database, object storage, backup vault.
- **Threat event:** Backups are unavailable, corrupted, or cannot be restored within business requirements.
- **Conditions:** Restore tests are infrequent, recovery dependencies undocumented, backup credentials exposed.
- **Business consequence:** Extended outage, data loss, missed customer commitments.
- **Existing controls:** Encrypted backups, retention policy, periodic restore test.

## R-09: Privileged access misuse or orphaned accounts
- **Assets/data:** Cloud control plane, production systems, identity directory.
- **Threat event:** A former employee or contractor retains access, or an administrator misuses privileges.
- **Conditions:** Delayed offboarding, shared accounts, weak privileged-session monitoring.
- **Business consequence:** Unauthorized changes, data exposure, service disruption.
- **Existing controls:** HR-triggered offboarding, privileged roles, access reviews, audit logging.

## R-10: Security incident detection and response delay
- **Assets/data:** SIEM/logging pipeline, production services, incident response process.
- **Threat event:** Suspicious activity is not detected or escalated in time.
- **Conditions:** Incomplete log coverage, alert fatigue, unclear escalation ownership, untested playbooks.
- **Business consequence:** Increased dwell time, broader compromise, delayed customer/regulatory response.
- **Existing controls:** Central logging, alerting, incident response plan, tabletop exercise.
