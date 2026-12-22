# Projects

## Duplex / Redbrick

### Quartz Acquisition and Migration (2025)
- **Situation:** Duplex acquired the qz.com publishing platform from G/O Media. The platform was powered by Payload CMS and MongoDB, served over 100,000 user sessions per day, and contained content dating back to the site's 2012 launch that had to be migrated.
- **Task:** Oversee the technical acquisition and migrate the platform while preserving editorial workflows and production service levels.
- **Action:** Directed a two-person contracting team on the platform migration. Coordinated the cutover with internal teams and contractors, and forecasted infrastructure costs, including paid third-party support from Payload CMS. Migrated newsletter delivery for 500,000 recipients per month to a new email service provider. After the migration, built the sign-on and payment flow for the newsletter program. Deployed WYSIWYG tools for editors and used OpenFeature feature flags for testing and iteration.
- **Result:** Preserved editorial workflows and production service-level agreements through the cutover. Newsletter deliverability remained stable. Editors gained tools to customize article content.

### Quartz Site Performance and Resilience
- **Situation:** Quartz served over 100,000 user sessions per day and had reliability issues related to inconsistent auto-scaling and poor caching strategies.
- **Task:** Improve PageSpeed Insights scores and keep pages responsive when backend services were slow or temporarily unavailable.
- **Action:** Implemented server-side rendering, reduced JavaScript bundle size, and configured Varnish to serve stale content during revalidation and backend errors. Reworked application caching and invalidation for more granular control, preventing cache expirations from sending a surge of requests to the database.
- **Result:** PageSpeed Insights scores improved by 20%, the frontend remained responsive during backend disruptions, and database cache-expiration stampedes were prevented.

### Observability and Site Reliability (2024-2025)
- **Situation:** OneNews deployments were shipping with both obvious and subtle bugs, and rollbacks had become a routine part of the development workflow.
- **Task:** Reduce the bug rate and improve observability and overall quality.
- **Action:** Created an incident response plan and introduced post-mortems to find the root cause of production issues. Added Datadog monitoring across services, including correlated logs, traces, and metrics. Worked with each technical team to define service-level objectives, then turned missed targets into reliability and performance work. SLO monitoring exposed high data-fetch latency on OneNews, prompting engineering work to rework the data schema.
- **Result:** On OneNews, post-mortems identified the existing feature-flagging system as a common source of rollbacks. Dedicated engineering work to replace it with more resilient feature flagging helped reduce rollbacks from roughly weekly to nearly zero. The data-schema work also improved data-fetch performance.

### Global News Data Ingestion Pipeline (2024-2025)
- **Situation:** Duplex, a spin-out from Shift Browser, needed to ingest and prepare vendor news content for OneNews across more than 50 regions and languages. OneNews monetized browser homepages/new-tab experiences and supported experiences serving 1-2 million monthly active users.
- **Task:** Build a batch pipeline that prepared ranked and enriched content within predictable cost and runtime limits.
- **Action:** Built a service to ingest content from multiple providers into internal data stores using Python, AWS Step Functions, and Lambda. Orchestrated ranking, content filtering, OpenAI-assisted summarization and enrichment, and writes to PostgreSQL and OpenSearch. Defined service metrics and service-level objectives, then tuned filtering and enrichment to control costs and runtime.
- **Result:** Processed over 10,000 documents a day from roughly six vendors for 50+ regions and languages. Diversified content sources, enabled custom ranking, and removed a third-party provider from the request hot path so its outages no longer directly interrupted news delivery. Reduced OpenAI costs by 40% and held the 95th-percentile batch runtime to 15 minutes.

### Duplex API - Partner Integration Platform (2024-2025)
- **Situation:** Duplex needed to provide homepage and news content to external partners after spinning out from Shift Browser.
- **Task:** Design and build a public API for partner integrations.
- **Action:** Led development of the Duplex API, initially using AWS API Gateway and Lambda. As usage grew, directed migration to AWS Fargate to make infrastructure costs more manageable. Implemented multi-region failover and designed API key management for partner access.
- **Result:** Delivered a public API for distributing content to external partners, with multi-region failover and more manageable infrastructure costs at scale.
### CI/CD with GitHub Actions and Shell Scripting (2022-2026, Shift and Duplex)
- **Situation:** Delivery teams at Shift and Duplex needed reliable, repeatable build and deployment pipelines.
- **Task:** Build and maintain CI/CD for the services and applications across both organizations.
- **Action:** Used GitHub Actions and Bash scripts to configure CI/CD across Shift and Duplex. Moved Chromium build tasks to dedicated runners with local build caches.
- **Result:** Standardized CI/CD across Shift and Duplex and improved Chromium build performance with dedicated runners and local caches.

## Shift Browser / Redbrick

### Browser Search and SaaS Product Architecture (2022-2024)
- **Situation:** Shift Browser operated in the browser/search space as a Chromium-based browser and productivity product. It monetized search-bar activity, included a SaaS synchronization offering, and served 1-2 million monthly active users.
- **Task:** Provide architectural guidance across browser, synchronization, service migration, and monetization work.
- **Action:** Advised six technical teams on new projects and initiatives, supported browser and synchronization architecture, led migration of key API services into dedicated AWS accounts with CDK and CodePipeline, contributed to browser sign-in integrations with Microsoft, Google, and Facebook, and contributed to the Stripe-backed SaaS payment flow for Shift's synchronization service.
- **Result:** Moved key API services into dedicated AWS accounts, supported account sign-in and subscription capabilities, and established shared deployment practices across six technical teams.

### Modular UI (2024)
- **Situation:** The Product team planned an ambitious feature that let users drag and drop UI components anywhere on the screen, inspired in part by browser drag-and-drop experiences such as Safari's but with more flexible placement.
- **Task:** Lead the design and first React implementation while decoupling the interface from the underlying Chromium APIs.
- **Action:** Built a component registry and layout engine that saved user layouts to the server. Developed the implementation behind feature flags and used Storybook for iteration and regression testing.
- **Result:** The first iteration proved the approach was sound and surfaced design constraints for the Product team. The design carried largely unchanged into the public launch, and the delivery team went on to add components and manage constraints.

### Shift X Upgrade / Chromium Remote Builds (2023)
- **Situation:** Shift merged with another RedBrick team to consolidate Chromium-based projects. Rebasing Chromium was expensive, and a fresh build took 4+ hours on a developer machine.
- **Task:** Re-platform Shift from its Vivaldi Chromium base to the variant the Rebase team used, and cut the cost of rebasing and building.
- **Action:** Evaluated remote build options and selected EngFlow. Provisioned a new AWS account, worked with EngFlow's integration team on infrastructure, and updated developer tooling and CI/CD pipelines.
- **Result:** Reduced fresh Chromium builds from more than 4 hours to 30 minutes or less, and incremental builds from about 15 minutes to about 2 minutes.

### AWS Infrastructure as Code and CodePipeline (2022)
- **Situation:** Shift's API services shared an AWS account with another RedBrick team.
- **Task:** Move to dedicated accounts to improve security and cost control, and adopt infrastructure-as-code best practices.
- **Action:** Created a new AWS organization with staging and production sub-accounts. Used AWS CDK and CodePipeline to build everything from VPCs and security groups to Fargate services and load balancers. Then migrated the services, including the Postgres database (using AWS Database Migration Service), coordinated the traffic cutover, and monitored it.
- **Result:** Completed the migration without unscheduled maintenance. Infrastructure changes went through code review, and application versions were tracked in Git.

## AbeBooks

### Seller Management Migration to AWS (2020)
- **Situation:** Seller Management clients and service had to move from on-premises infrastructure to AWS as part of the Verne migration.
- **Task:** Migrate client workflows and make sure the service was ready for the scheduled cutover.
- **Action:** Updated IAM permissions for about a dozen roles, tuned alerts and alarms, and coordinated cutover planning with other AbeBooks teams.
- **Result:** Seller Management raised no blockers for the scheduled migration.

### File-Services Migration from On-Premises to AWS (2021)
- **Situation:** This was the highest-risk workstream in AbeBooks' company-wide move to AWS, which aimed to improve security and reduce costs. Merge Listings and Mapping Tools depended on NAS storage and disk-based locking, and FTP depended on ProFTPD and the existing authentication database. The established AWS migration pattern covered web services, not file-system and FTP architectures.
- **Task:** Migrate Merge Listings first, Mapping Tools second, and ProFTPD/Inventory FTP last, on time, while preserving file processing, locking, and seller authentication.
- **Action:**
  - **Merge Listings:** Reworked NAS file handling for S3, replaced disk-based locking with a globally distributed DynamoDB lock, and deployed to AWS Fargate. Contributed to the shared `listingtools-common` library, documented the new pattern, and supported other engineers. Later used CodeGuru to find and fix a memory leak.
  - **Mapping Tools:** Reworked NAS file handling for S3 and moved the service to Fargate. Added feature flags so deployment and ramp-up could proceed independently of Image Assembler while the upstream FTP migration was underway.
  - **FTP:** Migrated ProFTPD to AWS Transfer and built a Lambda authorizer on top of the existing authentication database. Wrote a threat model for the public login system and passed review by Amazon Security.
- **Result:** Finished on time, seemlessly moving 6,000+ seller accounts (about 60% of active sellers). Updated two batch applications, one application, and three services, removing a storage blocker for the broader AWS migration.


## Dyspatch

### Email platform application and GraphQL API
- Dates: 2017 - 2019
- Situation: The application team was building a web interface for an enterprise SaaS email content platform.
- Task: Provide front-end functionality and API access for the application.
- Action: Developed a GraphQL microservice and a React/Redux single-page application using Apollo GraphQL.
- Result: Delivered a responsive single-page application. Tools included GraphQL, React, Redux, and Apollo GraphQL.

## Redbrick

### Deskmetrics analytics platform
- Dates: 2015 - 2017
- Situation: Deskmetrics provided software analytics and needed to present and filter time-series data for users.
- Task: Build dashboard and service capabilities for analytics, ingestion, and client integrations.
- Action: Built a Django and Angular dashboard, a time-series extraction and filtering layer, Redis caching, and REST APIs backed by PostgreSQL; contributed to Python and RabbitMQ event ingestion and Android and JavaScript SDKs.
- Result: Added Redis caching to reduce database calls. Tools included Django, Angular, Python, RabbitMQ, Redis, PostgreSQL, Android, and JavaScript.

### Search application
- Dates: 2015 - 2017
- Situation: Landing pages needed an integrated search application.
- Task: Develop the application and improve its runtime and deployment practices.
- Action: Built the application in Flask and TypeScript, initiated its Python 2-to-3 upgrade, and introduced Elastic Beanstalk and CloudFormation templates.
- Result: Established Elastic Beanstalk deployments and CloudFormation templates for the application. Tools included Flask, TypeScript, Elastic Beanstalk, and CloudFormation.

### Shift email platform
- Dates: 2015 - 2017
- Situation: The email platform needed user authentication and subscription handling.
- Task: Implement authentication and subscription capabilities.
- Action: Designed authentication using Django and PostgreSQL, built a custom OAuth credential-validation backend, and integrated Stripe subscriptions.

## Revivae

### Customer-information collection application
- Dates: 2012 - 2016
- Situation: Worked on a customer-information collection application.
- Task: Design and develop the application.
- Action: Built an application served by Django and written in Backbone.js.