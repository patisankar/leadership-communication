# Sankaraiah Pati — Master Resume

**Senior Software Engineer | Payments | Distributed Systems | Backend & Platform Engineering**  
Chicago, IL · 516-395-9019 · joinwithsankar123@gmail.com · [LinkedIn](https://linkedin.com/in/sankar-pati-33598724)

> **Working source of truth.** This master keeps a broad bank of experience for future tailored resumes. Items marked **[VERIFY]** need confirmation before external use. “In progress” and “review/investigation” items are not represented as shipped outcomes.

## Professional Summary

Senior Software Engineer with 15+ years of experience building backend services, payment platforms, and distributed systems. At PayPal/Braintree, works across a high-volume gateway and Java/Spring Boot services, including card authorization, subscription billing, payment retries, webhooks, and externally vaulted cards. Experience with Ruby/Rails and Java, event-driven systems, CI/CD, production investigations, and cross-team design reviews. Has led delivery and reliability work, translated payment behavior into engineering and product decisions, and supported team execution through reviews, documentation, and mentoring.

## Career Highlights

- Contributed to card authorization and payment-processing systems handling more than **1 billion transactions per day** across Visa, Mastercard, and Discover. **[VERIFY exact platform scope and wording before external use.]**
- Helped migrate CI/CD for approximately **11 applications**, reducing deployment turnaround from about **one day to five minutes** and contributing to **Level 3 SDLC maturity** through deployment automation, selective deployments, quality gates, and PR protections.
- Contributed to a p95 latency improvement of **more than 30%** through Kafka consumer-concurrency and partition tuning, query improvements, caching, and targeted architectural changes. **[VERIFY attribution, system, measurement window, and baseline.]**
- Modernized payment webhook processing toward a persistent Kafka-based platform, with work focused on reliability, ordering, idempotency, retries, failure isolation, and higher throughput. **10,000 events/second was a target, not a verified achieved rate.**
- Advanced payment retry support for externally vaulted cards, including retry-strategy controls, account-updater behavior, and edge-case coverage.
- Investigated duplicate subscription charges using transaction data, supported correction and refunds, and surfaced payment-flow risks for engineering and product decisions. **[Add validated incident counts and dollar impact if available.]**
- Earlier loan-platform work is described in a resume draft as reducing onboarding from approximately **24 hours to one minute** after reworking batch processing into real-time flows. **[VERIFY this result and personal ownership before external use.]**

## Core Skills

**Languages:** Java, Ruby, Python, TypeScript, JavaScript  
**Backend:** Spring Boot, Spring Cloud, Spring Batch, Ruby on Rails, Node.js, microservices, REST, GraphQL  
**Frontend:** React.js, Angular  
**Payments:** Card authorization, recurring billing, subscriptions, idempotency, payment retries, account updater flows, 3-D Secure, ECI, external vaulting, fraud/risk integrations  
**Distributed systems:** Kafka, AWS Kinesis, SQS, SNS, RabbitMQ, event-driven architecture, webhooks, ordering, deduplication, retries, dead-letter queues  
**Cloud/platform:** AWS, AWS Lambda, Docker, Kubernetes, ECS, EKS, Jenkins, Harness, CI/CD  
**Data:** PostgreSQL, MySQL, BigQuery, Redis, Oracle, MongoDB  
**Quality/operations:** JUnit, Mockito, WireMock, integration testing, observability, incident response, production troubleshooting, code/design reviews  
**Leadership:** Technical direction, mentoring, cross-functional alignment, technical documentation, risk identification, end-to-end ownership

## Professional Experience

### PayPal / Braintree — Senior Software Engineer
**December 2021–Present** *(dates from career history; confirm exact title and dates)*

Work across a Ruby payment gateway and Java/Spring Boot services supporting card authorization, subscriptions, payment retries, and event-driven workflows.

#### Selected accomplishments and project bank

**CI/CD and SDLC maturity**
- Helped migrate build and deployment workflows for approximately 11 applications from Jenkins to Harness, cutting deployment turnaround from roughly one day to five minutes.
- Contributed to Level 3 SDLC maturity through deployment automation, selective deployments, quality gates, and pull-request protections.
- Worked on the FPTIBridge/PWR pipeline and release templates, including build/test/Sonar workflows and container-scan integration work.
- Identified gaps in testing, code review, release processes, and monitoring; supported improvements in standards and release predictability.

**Payment retries and external vaulting**
- Worked on retry support for externally vaulted payment cards, including controls to enable or disable external-vault support by retry strategy.
- Supported account-updater flows (ABU/RTAU/GCS) for external-vault retries and investigated how updated card data, including card-brand changes, should propagate into later attempts.
- Clarified retry restrictions and invalid-card behavior, including stopping retries for invalid external-vault credentials and keeping network-token flows outside changes intended for PAN-based flows.
- Worked through PAN, PAN-to-network-token, and network-token scenarios, preserving the original transaction/snapshot lineage where required and avoiding unnecessary context changes.
- Strengthened edge-case coverage for predictable retry behavior. **[Confirm the exact shipped scenarios and final rollout.]**

**Webhook reliability**
- Contributed to modernization of a legacy webhook delivery path built around job processing and SQS, addressing recurring delivery failures and peak-load processing concerns.
- Worked toward a persistent Kafka-based design and migration, with attention to event ordering, idempotent processing, retry/backoff, dead-letter handling, and reliable downstream delivery.
- Participated in proof-of-concept and implementation work across TypeScript and Java/AWS Lambda before the longer-term platform direction was selected.
- Worked with Node.js and TypeScript components and AWS Lambda in event-driven payment and webhook workflows. **[Confirm which components you implemented and the production scope.]**
- The program was described as a two-quarter effort. A target of 10,000 events/second was discussed; do not state this as achieved throughput without measurement evidence.

**Subscription charging and Transaction Orchestration Service (TOS)**
- Reviewed and worked on moving eligible subscription sign-up first charges and plan-change proration toward Transaction Orchestration Service, with the goal of using a shared path for controller and recurring-job charging.
- Traced behavior changes involving duplicate-charge protection, 3-D Secure validation, ECI mapping, transaction-source metadata, fraud checks, analytics, and retry behavior.
- Identified a double-charge risk associated with skipping duplicate checks, potential new 3DS declines from an amount-tolerance change, and differences in first-recurring versus recurring ECI handling.
- Documented open product and engineering decisions and recommended that the change remain not ready until critical behavior and test gaps were resolved. **This work was review/investigation; confirm final implementation and rollout before claiming delivery.**

**Production duplicate-charge investigation**
- Analyzed subscription transaction data in BigQuery to investigate duplicate settled charges and identify candidate records for remediation.
- Shared findings with engineering and product, supported record corrections and refunds, and raised the underlying transaction-consistency and recovery concerns.
- Used the incident to identify risks around multiple commits, job retriggers, and non-atomic work across database and payment operations. **[Verify exact root cause, individual actions, affected count, refund amount, and recurrence-prevention outcome.]**

**Performance and platform engineering**
- Contributed to Java/Spring Boot services and event pipelines using Kafka, including work on consumer concurrency, partitioning, query performance, and caching. A separate resume draft attributes a >30% p95 reduction to these changes. **[Verify scope and evidence.]**
- Built and maintained REST/GraphQL APIs and payment service integrations, considering validation, backward compatibility, and downstream transaction behavior.
- Developed PayPal user-interface features with React.js and TypeScript, integrating frontend workflows with backend APIs. **[Add the product area and shipped features if available.]**
- Supported Ruby service optimization through memory profiling and object-allocation improvements. **[Verify service, measured resource change, and release evidence.]**
- Worked on subscription GraphQL enablement to expose subscription information through a consistent API. **[Confirm shipped scope and personal implementation ownership.]**

**Certificates, operations, and team contribution**
- Worked on PWR and processor certificate upgrades/renewals and related production-readiness tasks. **[Add certificate names, dates, and outcome if useful.]**
- Investigated production 5xx spikes, webhook-related subscription issues, cancellation-webhook forwarding behavior, GraphQL errors, and FPTIBridge build/release issues.
- Conducted code and design reviews focused on correctness, edge cases, validation, performance, and downstream impact.
- Produced technical documentation and stakeholder updates to validate assumptions, surface risks early, clarify design decisions, and reduce implementation rework.
- Supported teammates by unblocking work, aligning on intent, and driving follow-up across engineering, product, risk, and architecture.

#### Additional PayPal workstreams to preserve

- Smart dunning and retry-management data model: goal to establish a unified model for retry attempts, failure tracking, and automated dunning across recurring transactions. **[Goal/proposed scope; confirm implementation.]**
- Strategy support for NO_AVS, SKIP_CVV, and expiration-related behavior for virtual-vault transactions. **[Spike / exploration; confirm outcome.]**
- FPTIBridge build issue fixes, deployment/release templates, container scanning, and PWR pipeline work.
- PayPal certificate upgrades and partner-processor webhook certificate renewal planning.
- AI-assisted developer productivity: goal to apply AI to code investigation, test planning, and PR review, with validated productivity results. **[Goal; do not present as a completed achievement without a shipped result.]**

### Capgemini — Senior Software Engineer
**January 2018–December 2021** *(dates from career history; confirm)*

- Worked on modernization of a monolithic loan-onboarding platform using Java, Spring Boot, Spring Cloud, and microservices.
- Replaced legacy third-party API dependencies with internally developed services for loan workflows.
- Reworked Spring Batch daily processing into real-time flows. A resume draft reports onboarding time improving from approximately 24 hours to one minute. **[Verify metric, system scope, and personal contribution.]**
- Designed REST APIs and backend services for business-critical loan processes.
- Built integration tests using WireMock to simulate dependent services and validate data exchange and failure behavior.
- Implemented Harness CI/CD pipelines for build, test, and deployment.
- Worked on data-model/query optimization across PostgreSQL, MySQL, and NoSQL stores and supported production root-cause analysis.

### Earlier Experience

The detailed role/date history differs between stored career notes and a later resume draft. The entries below preserve known employers and work; reconcile dates and titles before publishing.

### SVAM International — Software Engineer / Senior Software Engineer
**April 2017–December 2017** *(dates from career history; title to confirm)*

- Developed and supported a BMW vehicle-emissions regulatory recall application using Java/J2EE technologies, JSF, EJB, and Oracle Database.
- Supported accurate and timely recall processing for regulatory compliance.
- Improved integration-test coverage for legacy mainframe interfaces and collaborated with QA/DevOps on build stability and release readiness.

### Marlabs — Technical Lead / Senior Software Engineer
**2016–2017** *(dates/title to confirm)*

- Led design and implementation of Java and Spring backend applications for enterprise modules.
- Guided developers on implementation and technical decisions as the team delivered backend features.
- Worked on performance improvements across enterprise application modules. **[Add the affected application, bottleneck, and measured result if available.]**
- **[Add project/client names, domain, and specific features; the saved career notes do not include these details.]**

### Société Générale — Software Engineer
**2015–2016** *(dates to confirm; one resume draft lists 2012–2013)*

- Developed backend components for OTC derivatives systems using Java, Spring Framework, and Spring Data.
- Introduced Spring AOP for cross-cutting behavior and structured logging, improving maintainability.

### Tavant Technologies — Senior Software Engineer
**2012–2015** *(dates to confirm; one resume draft lists 2015–2018)*

- Developed Java backend services with Spring, Spring Boot, and Hibernate for enterprise platforms.
- Developed Angular frontend features that worked with the platform's backend services. **[Add the application or user workflow if available.]**
- Built SOAP and XML-based web services for system integration. **[Add the consuming systems or business workflow if available.]**
- Improved scalability through threading, caching, and database-interaction optimization.
- Worked with cross-functional teams on automation and performance improvements. **[Add the project and a measurable result if available.]**

### Yash Technologies — Software Engineer
**2011–2012** *(dates to confirm)*

- Contributed to Java/J2EE backend and web application development.
- Worked on John Deere applications for extended warranty, employee improvement pay plans, and dealer financial reporting from standard trial-balance data.
- Used Java, Spring, Hibernate, Struts, JSP, JDBC/JPA, and related web technologies across application development and support.

## Education

- Master of Computer Applications (MCA) — **[Institution and graduation year to add]**
- Bachelor of Science in Computer Science — **[Institution and graduation year to add]**

## Certification

- AWS Certified Developer – Associate — **[Verify active status and year earned]**

## Evidence and Verification Queue

Resolve these before using this document as a public resume:

1. **Employment timeline:** Confirm exact months, titles, and locations for Capgemini, SVAM, Marlabs, Société Générale, Tavant, and Yash. Existing notes and the Caterpillar-targeted resume disagree on several dates and overlap.
2. **Metrics:** Validate the >30% p95 reduction, the 24-hour-to-one-minute loan onboarding change, and any resource-consumption improvement. Record system, baseline, measurement period, and your role.
3. **Payment scale:** Confirm that “1B+ transactions/day” describes the platform and that it is appropriate to associate with your work.
4. **Webhook project:** Confirm what shipped, your specific ownership, actual throughput and reliability outcomes, and whether the two-quarter duration applies to the delivered program.
5. **External-vault retries:** Confirm shipped scope, exact strategy behavior, release status, and measurable outcomes.
6. **TOS subscription work:** Record whether the refactor shipped, which changes you implemented versus reviewed, test evidence, rollout, and final product decisions.
7. **Duplicate-charge incident:** Add the verified incident date, duplicate definition, affected transaction count, refund total, root cause, and prevention work.
8. **GraphQL and other API/SDK work:** Confirm the shipped service/API, your implementation scope, consumers, and outcome.
9. **Older roles:** Confirm the BMW recall project dates, Société Générale/Tavant dates, role titles, John Deere project scope, and the specific Marlabs/Tavant applications, customers, and outcomes.
10. **Education and certification:** Add schools, dates, and certification year/status.

## Tailoring Notes

For each application, select the strongest 4–6 bullets per relevant role from this document. Keep the master broad; move only confirmed, role-relevant accomplishments into the tailored resume. Use exact metrics only when their source and scope are clear.
