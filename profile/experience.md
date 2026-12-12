# Experience

## Director of Technology | Duplex (a Redbrick subsidiary)
- Dates: 2024 - 2026
- Location: Victoria, BC
- Context: Served in a hands-on player-coach technical leadership role across two product lines after Duplex spun out of Shift Browser. Led engineering strategy and delivery while retaining direct responsibility for implementation and operational work on SLOs, observability, and site reliability for qz.com and OneNews. Also led 10 direct reports.
- Scope:
  - Oversaw two technical teams and introduced Scrum to organize delivery work.
  - The teams supported two core products:
    - Quartz (qz.com), a publishing platform used by an editorial team and serving over 100,000 user sessions per day.
    - OneNews, an ad-supported content aggregation and recommendation platform that monetized browser homepages/new-tab experiences, provided news content for 50+ regions and languages, and supported experiences serving 1-2 million monthly active users.
- Responsibilities:
  - Owned service reliability, uptime, and performance targets across qz.com and OneNews, aligning feature delivery with operational expectations for production systems.
  - Defined and operationalized SLOs for 6 services with a 99.9% uptime target, improved monitoring and observability coverage, and used SLO misses to prioritize reliability and technical debt work. Any availability dips were investigated and remediated, and OneNews rollbacks dropped from a weekly occurrence to nearly zero.
  - Introduced a recurring cross-team architecture forum to guide platform decisions and technical strategy.
  - Founded an AI working group to identify and deliver practical AI integrations across the organization. The led to introducing spec-driven development in the engineering teams, and cross-team knowledge sharing.
  - Oversaw the technical integration during the Quartz acquisition, including migration planning and contractor coordination.
  - Improved Quartz PageSpeed Insights scores and front-end resiliency through server-side rendering, smaller JavaScript payloads, and Varnish caching with stale-while-revalidate and stale-while-error behavior. Used OpenFeature for controlled feature testing and iteration.
  - Built and deployed WYSIWYG editing tools that gave the editorial team more control over article content.
  - Led development of the Duplex API, a public partner platform with multi-region active-active failover, first on AWS API Gateway and Lambda and later on AWS Fargate.
  - Built and operated a Python batch news ingestion pipeline with AWS Step Functions and Lambda. The service processed about 10,000 documents per day from roughly six vendors, ranked, filtered, and augmented content for 50+ regions and languages with OpenAI, then wrote processed data to PostgreSQL and OpenSearch for experiences serving 1-2 million monthly active users. Tuned runtime, retry behavior, and article selection to hold p95 batch runtime to 15 minutes while reducing OpenAI costs by about 40%, backed by service metrics and SLOs.
  - Used Terraform for infrastructure beyond AWS, including GCP and Cloudflare.

## Software Architect | Shift Browser (a Redbrick subsidiary)
- Dates: 2022 - 2024
- Location: Victoria, BC
- Context: Shift Browser is a Chromium-based browser and productivity tool for organizing multiple online accounts, with a SaaS synchronization offering and desktop application. The product operated in the browser/search space, monetized search-bar activity, and served 1-2 million monthly active users.
- Scope: Provided software architecture and hands-on technical leadership across product upgrades, service migration, and browser-adjacent monetization systems.
- Responsibilities:
	- Provided design and architecture input to six technical teams on new projects and initiatives.
	- Led the design and first React implementation for an ambitious modular UI that let users drag components anywhere on screen. Decoupled the interface from Chromium APIs, developed behind feature flags, and used Storybook for rapid iteration and regression testing.
	- Led an AWS service migration moving key API services to their own AWS accounts. Used tools like CDK and code-pipeline which introduced IaC and deployments across the delivery teams.
	- Supported GDPR-related requests at Shift.
	- Supported architecture for browser, synchronization, and monetization systems in a product space overlapping search, browser UX, and SaaS account management.

## Software Development Engineer II | AbeBooks (an Amazon subsidiary)
- Dates: 2019 - 2021
- Location: Victoria, BC
- Context: AbeBooks is an online marketplace specializing in books, fine arts and collectibles. Worked on the Seller Tools team which was responsible for seller inventory intake and ingestion.
- Scope: Contributed to service and storage migrations while coordinating requirements across engineering, security, and customer-facing teams.
- Responsibilities:
  - Oversaw a project migrating an 'ingestion pipeline' from on-premise servers to AWS. 
  - Mentored colleagues and shared migration patterns with other engineers.
	- Worked with the Amazon security team to approve an custom FTP Authorization service responsible for controlling access to a sellers account.
	- Partnered with Customer Service on workflow improvements and seller outreach.

## Senior Developer | Dyspatch (formerly Sendwithus)
- Dates: 2017 - 2019
- Location: Victoria, BC
- Context: Dyspatch is an online, SASS 'email builder' tool. Worked on the web team responsible for user facing interactions.
- Scope: Contributed to application development and improvement of team practices and delivery.
- Responsibilities:
  - Responsible for building an maintaining a GraphQl service which brokered requests to the backend microservices. This provided a single 'touch-point' for the web team to build the user interface.
	- Advocated for Agile/Scrum practices and helped the team adopt GraphQL standards and transition from JavaScript to TypeScript.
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