# Experience

## Director of Technology | Duplex (a Redbrick subsidiary)
- Dates: 2024 - August 2026
- Location: Victoria, BC
- Context: Served as a hands-on technical lead across two product lines after Duplex spun out of Shift Browser. Wrote and reviewed code daily while leading engineering strategy and delivery, making product decisions with stakeholders, and owning implementation, service reliability, and operations for qz.com and OneNews. Led 10 direct reports.
- Scope:
  - Oversaw two technical teams and introduced Scrum to organize delivery work.
  - The teams supported two core products:
    - Quartz (qz.com), a publishing platform built with Next.js on Node.js, used by an editorial team and serving over 100,000 user sessions per day.
    - OneNews, an ad-supported content aggregation and recommendation platform built with Nuxt.js on Node.js for browser homepages and new-tab pages, providing news for 50+ regions and languages and supporting experiences serving 1-2 million monthly active users.
- Responsibilities:
  - Owned service reliability, uptime, and performance targets across qz.com and OneNews, aligning feature delivery with production service expectations.
  - Defined service-level objectives (SLOs) for 6 services, each with a 99.9% uptime target. Expanded monitoring and used missed targets to prioritize reliability and technical debt work, reducing OneNews rollbacks from roughly weekly to nearly zero.
  - Introduced a recurring cross-team architecture forum to guide platform decisions and technical strategy.
  - Founded an AI working group to identify and deliver practical integrations across the organization. The group introduced spec-driven development in engineering teams and created a forum for cross-team knowledge sharing.
  - Oversaw the technical integration during the Quartz acquisition, including migration planning and contractor coordination.
  - Improved Quartz PageSpeed Insights scores and front-end resilience through server-side rendering, smaller JavaScript payloads, and Varnish caching. Used OpenFeature feature flags for controlled testing and iteration.
  - Built and deployed WYSIWYG editing tools that gave the editorial team more control over article content.
  - After the Quartz migration, built the sign-on and payment flow for the newsletter program.
  - Led development of the Duplex API, a public partner platform with multi-region failover, first on AWS API Gateway and Lambda and later on AWS Fargate.
  - Built and operated a Python news-ingestion pipeline with AWS Step Functions and Lambda. It processed about 10,000 documents a day from roughly six vendors, ranking, filtering, and enriching content with OpenAI for 50+ regions and languages before writing it to PostgreSQL and OpenSearch. Tuned runtime, retries, and article selection to hold the 95th-percentile batch runtime to 15 minutes and reduce OpenAI costs by about 40%.
  - Used Terraform for infrastructure beyond AWS, including GCP and Cloudflare.

## Software Architect | Shift Browser (a Redbrick subsidiary)
- Dates: 2022 - 2024
- Location: Victoria, BC
- Context: Shift Browser is a Chromium-based browser and productivity tool for organizing online accounts, with an account synchronization service. The product served 1-2 million monthly active users.
- Scope: Provided software architecture and hands-on technical leadership across product upgrades, service migration, and browser-adjacent monetization systems.
- Responsibilities:
	- Provided design and architecture input to six technical teams on new projects and initiatives.
	- Led the design and first React implementation for an ambitious modular UI that let users drag components anywhere on screen. Decoupled the interface from Chromium APIs, developed behind feature flags, and used Storybook for rapid iteration and regression testing.
	- Led an AWS service migration moving key API services to their own AWS accounts. Used tools like CDK and code-pipeline which introduced IaC and deployments across the delivery teams.
	- Supported GDPR-related requests at Shift.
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