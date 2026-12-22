# Experience

## Director of Technology | Duplex (a Redbrick subsidiary)
- Dates: 2024 - August 2026
- Location: Victoria, BC
- Context: Served in an engineering-manager role across two product lines after Duplex spun out of Shift Browser. Grew the team from 6 to 10, initially managing the team directly before putting a DevOps team lead in place who reported to me. Continued guiding engineering strategy, delivery, product decisions, service reliability, and operations for qz.com and OneNews.
- Scope:
  - Managed the engineering teams and owned the software development lifecycle, from planning and delivery through release and production operations.
  - Managed a DevOps team responsible for provisioning and updating infrastructure.
  - Conducted performance reviews and set goals; made hiring and promotion decisions and handled performance issues. Supported two promotions from junior to intermediate over two years.
  - Led co-op hiring and onboarding at Shift and Duplex, bringing on about one co-op every eight months across four years at Redbrick and helping new hires integrate with their teams.
  - Coached and mentored engineers through regular 1:1s, feedback, and career development.
  - Managed the budget, tracked spend, and adjusted infrastructure and scope to keep costs in check.
  - Introduced Scrum to organize delivery work.
  - The teams supported two core products:
    - Quartz (qz.com), a publishing platform built with Next.js on Node.js, used by an editorial team and serving over 100,000 user sessions per day.
    - OneNews, an ad-supported content aggregation and recommendation platform built with Nuxt.js on Node.js for browser homepages and new-tab pages, providing news for 50+ regions and languages and supporting experiences serving 1-2 million monthly active users.
- Responsibilities:
  - Owned service reliability, uptime, and performance targets across qz.com and OneNews, aligning feature delivery with production service expectations.
  - Defined service-level objectives (SLOs) for 6 services, each with a 99.9% uptime target. Expanded monitoring and used missed targets to prioritize reliability and technical debt work, reducing OneNews rollbacks from roughly weekly to nearly zero.
  - Introduced a recurring cross-team architecture forum to guide platform decisions and technical strategy.
  - Founded an AI working group to identify and deliver practical integrations across the organization. The group introduced spec-driven development in engineering teams and created a forum for cross-team knowledge sharing.
  - Oversaw the technical integration during the Quartz acquisition, including migration planning and contractor coordination.
  - Forecasted infrastructure costs for the Quartz migration, including paid third-party support from Payload CMS.
  - Kept dependencies patched on a daily and weekly cadence, mostly through GitHub Dependabot.
  - Maintained and tested database backups.
  - Managed virtual server and network infrastructure through changes to infrastructure-as-code repositories.
  - During and after the Quartz migration, reported risks and downtime to stakeholders. Post-migration uptime problems required additional developers and roadmap changes; used Datadog and observability tools to find the root cause, then correct and validate the fix.
  - Established engineering runbooks documenting how to respond to recurring operational and engineering challenges.
  - Applied defense-in-depth security practices by managing Cloudflare firewall settings, using least-privilege AWS IAM, and restricting access to critical systems to those with a business justification.
  - Improved Quartz PageSpeed Insights scores and front-end resilience through server-side rendering, smaller JavaScript payloads, and Varnish caching. Used OpenFeature feature flags for controlled testing and iteration.
  - Built and deployed WYSIWYG editing tools that gave the editorial team more control over article content.
  - After the Quartz migration, built the sign-on and payment flow for the newsletter program.
  - Led development of the Duplex API, a public partner platform with multi-region failover. Directed its migration from an initial serverless architecture using AWS API Gateway and Lambda to AWS Fargate as usage grew, making costs more manageable at scale.
  - Built and operated a Python news-ingestion pipeline with AWS Step Functions and Lambda. It processed about 10,000 documents a day from roughly six vendors, ranking, filtering, and enriching content with OpenAI for 50+ regions and languages before writing it to PostgreSQL and OpenSearch. Tuned runtime, retries, and article selection to hold the 95th-percentile batch runtime to 15 minutes and reduce OpenAI costs by 40%.
  - Used Terraform for infrastructure beyond AWS, including GCP and Cloudflare.

## Software Architect | Shift Browser (a Redbrick subsidiary)
- Dates: 2022 - 2024
- Location: Victoria, BC
- Context: Shift Browser is a Chromium-based browser and productivity tool for organizing online accounts, with an account synchronization service. The product served 1-2 million monthly active users. In addition to broader technical leadership across six teams, directly managed one engineer for a year, providing coaching and mentoring.
- Scope: Provided software architecture and hands-on technical leadership across product upgrades, service migration, and browser-adjacent monetization systems.
- Responsibilities:
	- Provided design and architecture input to six technical teams on new projects and initiatives.
	- Led co-op hiring and onboarding and helped new co-op students integrate with the team.
	- Led the design and first React implementation for an ambitious modular UI that let users drag components anywhere on screen. Decoupled the interface from Chromium APIs, developed behind feature flags, and used Storybook for rapid iteration and regression testing.
	- Led an AWS service migration moving key API services to their own AWS accounts. Used tools like CDK and code-pipeline which introduced IaC and deployments across the delivery teams.
	- Maintained and tested database backups.
	- Contributed to building workflows that supported GDPR and CCPA compliance activities.
	- Participated in a CyberSecure Canada security assessment to identify gaps and guide improvements needed to support handling more sensitive product data.
	- Contributed to browser sign-in integrations with Microsoft, Google, and Facebook, and to the Stripe-backed SaaS payment flow for Shift's synchronization service.
	- Supported architecture for browser, synchronization, and monetization systems in a product space overlapping search, browser UX, and SaaS account management.

## Software Development Engineer II | AbeBooks (an Amazon subsidiary)
- Dates: 2019 - 2021
- Location: Victoria, BC
- Context: AbeBooks is an online marketplace specializing in books, fine art, and collectibles. Worked on the Seller Tools team, responsible for seller inventory intake and ingestion.
- Scope: Contributed to service and storage migrations while coordinating requirements across engineering, security, and customer-facing teams.
- Responsibilities:
  - Oversaw a project migrating an 'ingestion pipeline' from on-premise servers to AWS. 
  - Mentored colleagues and shared migration patterns with other engineers.
  - Used Jenkins.
	- Worked with the Amazon security team to approve a custom FTP authorization service that controlled access to seller accounts.
	- Partnered with Customer Service on workflow improvements and seller outreach.

## Senior Developer | Dyspatch (formerly Sendwithus)
- Dates: 2017 - 2019
- Location: Victoria, BC
- Context: Dyspatch is an online SaaS email-building platform. Worked on the web team responsible for customer-facing features.
- Scope: Contributed to application development and improvement of team practices and delivery.
- Responsibilities:
  - Built and maintained a GraphQL service that routed requests to backend services, giving the web team a consistent API for the user interface.
	- Advocated for Agile/Scrum practices and helped the team adopt GraphQL standards and move from JavaScript to TypeScript.
	- Improved test documentation and coverage reporting and introduced continuous integration.

## Senior Developer | Redbrick
- Dates: 2015 - 2017
- Location: Victoria, BC
- Context: Contributed to product teams at a software analytics and distribution company.
- Scope: Worked across analytics, search, and email workflow software.
- Responsibilities:
	- Contributed to product development across several teams.
	- Trained and coached interns and participated in intern recruitment.

## Developer | Revivae
- Dates: 2012 - 2016
- Location: Victoria, BC
- Context: Customer-information collection application.
- Responsibilities:
	- Designed and developed the application using Django and Backbone.js.

## Developer | Purdys Chocolatier
- Dates: 2014 - 2015
- Location: Victoria, BC
- Context: The company's established e-commerce site.
- Responsibilities:
	- Implemented feature improvements and provided general site support.