# PropertyFin Technologies: Fictional Company Profile

## Business overview
PropertyFin Technologies is a fictional US-headquartered property valuation fintech. It provides automated residential and commercial property valuation estimates to mortgage lenders, real-estate investors, and individual customers using customer-submitted property details, licensed property attributes, comparable-sales data, and statistical valuation models.

## Operating assumptions

| Area | Fictional assumption |
|---|---|
| Employees | 85 across engineering, valuation operations, sales, support, and corporate functions |
| Customers | 18 lender/investor business customers and a consumer-facing web channel |
| Delivery model | Multi-tenant SaaS with browser application and REST API |
| Hosting | Public cloud, managed database, object storage, containerized services |
| Workforce | Hybrid, with remote access for approved employees and contractors |
| Key vendors | Cloud provider, identity provider, payment processor, property-data providers, customer support SaaS |
| Data locations | US primary region; some customers/users may be in California and the EEA |
| Security team | Small security/GRC function supported by IT and engineering owners |

## In-scope services and systems
- Customer portal and lender API.
- Property valuation engine and model artifacts.
- Customer and property data ingestion pipeline.
- Cloud production environment, databases, object storage, backups, and logging.
- Workforce identity, privileged access, endpoint devices, and remote access.
- Vendor integrations and data-processing relationships.
- Incident response, change management, access reviews, backup and recovery.

## Business objectives
1. Provide timely, explainable valuation estimates.
2. Protect customer, property, financial, and account information.
3. Maintain availability of the API and customer portal.
4. Preserve integrity and traceability of valuation inputs, outputs, and model changes.
5. Meet applicable contractual, privacy, and financial-services obligations.

## Assessment scope and boundaries
This assessment considers confidentiality, integrity, and availability risks to the services and data listed above. It is an initial enterprise-level assessment, not a technical penetration test, privacy impact assessment, business impact analysis, SOC 2 examination, or legal determination.

Excluded: physical security of cloud provider data centers, detailed model validation, source-code review, and a complete assessment of every vendor. These exclusions should be addressed in a production risk program.

## Stakeholders and risk roles

| Role | Responsibility |
|---|---|
| Chief Operating Officer (COO) | Executive risk sponsor and acceptance authority within delegated appetite |
| Head of Engineering | Cloud, application, API, SDLC, and resilience risk owner |
| Security Lead | Security program, incident response, monitoring, and assessment coordinator |
| Privacy Officer | Privacy governance, data subject rights, and privacy obligations |
| Head of Valuation Operations | Valuation process, model output integrity, and operational review |
| Vendor Manager | Third-party due diligence and ongoing monitoring |
| IT Manager | Workforce identity, endpoints, and access lifecycle |

## Assessment assumptions
- The company may be subject to applicable US state privacy laws where statutory thresholds and other applicability tests are met.
- Some lender customers may be financial institutions subject to GLBA; PropertyFin's own GLBA status and service-provider obligations require legal analysis of its actual role and contracts.
- EEA residents may use the service; GDPR applicability and controller/processor roles depend on actual establishment, targeting, and processing facts.
- No real customer data, credentials, infrastructure, or vendor systems were used in this portfolio exercise.
