### Executive Summary

Senior software engineer with 15+ years of experience building and improving large-scale distributed systems, including payment platforms serving merchants at high volume. I stay hands-on and own work from requirements and design through implementation, launch, and production follow-up, making deliberate tradeoffs around reliability, performance, and safe iteration. At PayPal/Braintree, I’ve modernized payment and webhook workflows, built APIs and service integrations, and improved delivery across 11 applications, reducing deployment time from about a day to five minutes. I bring a clear engineering point of view, seek input across teams, and focus on shipping dependable capabilities that solve real merchant needs.

Ref - https://job-boards.greenhouse.io/adyen/jobs/7919162?gh_src=36f976a71

https://stripe.com/careers/listing/backend-engineer-core-technology/6042172?gh_src=73vnei

**Q) Tell me about a time you faced a major technical challenge on a business-critical system. 
How did you decide what approach to take, and what trade-offs did you consider?**

A major challenge I worked on was moving subscription sign-up charges and plan-change proration onto a shared transaction-processing path. 

The business goal was to support capabilities such as network tokens and smart retries, while preserving the existing payment behavior.

I traced the differences between the old and new paths, especially duplicate-charge protection, 3-D Secure amount validation, and recurring transaction indicators. The key trade-off was consistency and future capability versus introducing behavior changes into a payment flow where a mistake could mean a failed charge or a duplicate charge.

I recommended keeping the cutover narrow and resolving those behavior changes explicitly before release. For example, the new path would skip a duplicate check in some cases, so I called out the double-charge risk instead of treating that as a routine implementation detail. We also needed clear agreement on the 3-D Secure validation change and transaction indicators.

That review gave the team a concrete list of risks and decisions to close before proceeding. My takeaway was that in transaction processing, a cleaner shared path is valuable only when we preserve or deliberately change the payment guarantees around it.

### Subscription Duplication

**Situation:**
We had duplicate charges in a subscription renewal flow that spanned multiple database shards. Each shard committed independently, so if one step succeeded and another failed, the overall operation could be left in a partially completed state. When the job retried, it could charge the customer again.

**Task:**
I needed to help trace the failure, identify affected customers, and help the team address both the immediate impact and the underlying design gap.

**Action:**
I traced the renewal steps across the shards and examined how retries behaved after partial completion. We identified the affected records and initiated refunds. For the longer-term design, I recommended the Saga pattern because the workflow crossed shard boundaries and couldn’t rely on one atomic database transaction. Saga coordination would let each step commit locally while tracking overall progress and defining recovery when a later step failed. We also needed idempotent retries, since Saga coordination alone does not prevent duplicate payments.

**Result:**
“We identified the impacted records and initiated refunds. The investigation clarified why partial failure could lead to a duplicate charge and established the need for coordinated recovery and safe retries across the renewal workflow.”

### Webhooks Migration
**Situation:**
Our legacy webhook delivery system was built around job processing and SQS. It struggled to deliver reliably, and processing slowed during peak traffic. It also required significant manual effort to operate.

**Task:**
Our goal was to modernize the delivery path so it could handle higher throughput and peak loads, improve availability, and reduce operational overhead. Runtime efficiency mattered because it affected billing.

**Action:**
I helped drive the technical evaluation. We built proofs of concept using TypeScript and Java on AWS Lambda, comparing runtime performance, throughput, and cost. We also evaluated Kafka as a persistent event stream to decouple webhook generation from delivery and absorb traffic spikes. The trade-off was taking on the complexity and migration effort of a new distributed design to improve scalability and reduce manual intervention.

**Result:**
We completed the migration over two quarters and delivered a cloud-native, Kafka-based webhook path designed to meet those reliability and scaling needs.

### Shadow Vaulting
**Situation:**
“We’re adding support for transactions using cards that merchants store in their own external vaults. Our existing payment and retry flows were built mainly around internally vaulted cards, so we couldn’t assume the same card data, state, or retry behavior for external vault transactions.”

**Task:**
“My focus is to help extend the flow while preserving fraud checks and preventing retries from using stale or invalid card information.”

**Action:**
“I’m working through which retry strategies are valid for external vaulted cards instead of assuming every existing strategy applies. A key case is an account updater response: if it provides an updated card, that update needs to carry into the retry while keeping the original transaction context. If the external card is invalid, the retry should stop. We also need to keep this behavior scoped so it doesn’t accidentally change the network-token path.”

**Result:**
“The work is ongoing. We’re defining the eligibility and card-state rules needed to support external-vault retries safely. The main trade-off is expanding the transaction flow to support merchant-managed cards while keeping fraud decisions and retry behavior correct.”
