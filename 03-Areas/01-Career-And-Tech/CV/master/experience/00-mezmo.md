---
company: Mezmo
company_context: A Series D observability, telemetry pipeline, and production AI operations platform; $20M annual revenue; 40 employees
role: Engineering Manager III
start_date: 2021-10
end_date:
location: Remote
tags:
  - k8s
  - node
  - rust
  - kafka
  - distributed-systems
---
### Summary & Scope
- Led a team of 8 diverse engineers, with 90%+ retention, through multiple high-impact projects.  Regularly coached and mentored to support career growth and engagement.
- Responsible for talent acquisition, with a retention rate of over 90%.
- Collaborated with product, design, solutions engineering, and others to deliver highly scalable  observability pipeline, log analysis, and AI solutions for our customers.

### Raw Stories & Project Log (Do Not Export)

#### Project: Migration to Mintlify
- **Track Tags:** `budget, documentation, IT`
- **1. Scope & Baseline:**
  - **Problem:** We had an antiquated documentation system (developerhub) that was hard to coordinate on. It used to tell system to coordinate rather than using GitHub.  Our main driver was what it rendered us with a bad AIO score. 
  - **Business Stakes:** It was critical of business because we needed to be found by AI engines and other AI agents.
  - **Scale:** It was used by the entirety of the company. But especially by engineering and product.
- **2. My Specific Ownership:**
  - **My Role:** I led the effort to explore validate and price solutions to replace developerhub.  Doing research on it and other solutions.
  - **Team & Stakeholders:** Marketing and Product
  - **Trade-offs & Decisions:** While I took input from others, I was the final decision maker in this update.
- **3. Friction & Execution:**
  - **Obstacles:** There was pushback because of the lack of a particular feature that would combine API definitions into one wholistic definition. 
  - **Resolution:** I worked with my engineering team to combine the definitions before upload.
  - **Tech & Methods:** `OpenAPI, Git`
- **4. Quantifiable Outcomes & Proof:**
  - **Hard Metrics:** Thanks to the change in workflow we had a 2x increase in engineer participation in documentation updates.
  - **Qualitative Wins:** We now have a "gitflow" based documentation system that is also easily used by non-engineers.
  - **Proof / Source:** Github activity tracking
- **5. Role-Track Framing (Notes for AI):**
  - **Management Take:** Coordination and leadership when no one else would step up to do so.
  - **Engineering Take:** Understanding the github and openAPI setup.

#### Project: Data Profiler
- **Situation:** I was handed the data profiler project just before our conference season and found that while it worked correctly, it did not respond to realistic customer data in an understandable way.  It was meant to give users a tool to evaluate their logs and give them patterns in which they could then reduce that volume by introducing processors that would reduce this volume.  In a test of 5 different types of customer data, it only showed 2 of them well.
- **Task:** My responsibility was to ensure the team built a solution that would profile a customer's data properly.
- **Action:** I built one set of logs that mimicked infrastructure data: nginx, syslog, hdfs and another set that mimicked k8s logs. It's was small snapshot of Mezmo's own logs, with proprietary content stripped.  This gave the engineers the data they needed to make necessary changes.
- **Result:** This resulted in an onboarding trial used these demo logs with Profiler citing a demo that took Kubernetes logs from 1.16 MB to 253.77 KB, a 78% reduction.  This repeatable display of log volume reduction made for a successful conference season.
- **Management Take:** Capitalized on my customer-first perspective to ensure we had a demonstrable data profiler feature.
- **Engineering Take**:  Used my knowledge of telemetry data to build out demo data; wire up a test scenario and prove the usefulness from a technical perspective.

#### Project: Front Door Billing
- **Situation:** Mezmo was introducing self-service Pipeline billing and front-door pricing while migrating billing from Stripe to Orb. Existing ingress metrics could double-count shared sources and include data added during processing, while pricing and rollout priorities were changing.
- **Task:** I helped coordinate engineering delivery across these connected efforts, align technical work with product and finance decisions, and contribute directly to metering and account-management changes.
- **Action:** 
	- Prioritized self-service billing work and coordinated engineers as the pricing strategy evolved.
	- Identified limitations in existing ingress metrics and contributed to source-ingress work to measure usage closer to its point of entry.
	- Coordinated Orb migration questions across engineering, product, and finance, including customer migration responsibilities, invoice history, minimum charges, and cutover timing.
	- Worked on the account-maintenance job and clarified safeguards around delinquent accounts, including avoiding automatic downgrades for enterprise customers.
- **Result:** I helped keep the work moving through shifting priorities while building a foundation for more accurate usage-based billing and Orb-based account management. When the self-service pricing approach was reconsidered, I kept front-door work focused on capabilities that could also support contract customers.
- **Management Take:** Ensuring all stakeholders are properly involved; deadlines were met and goals were accomplished.  I was willing to wear many hats to get this done.
- **Engineering Take**:  With my knowledge of Node.js, Postgres and kubernetes, built critical migration and jobs to manage these accounts and changes.

#### Process Improvement Examples
- Situation: Our design team’s updates made it difficult to distinguish what was settled from what was still changing. Task: I needed to make design handoffs clearer and reduce friction with my team. Action: I worked with the design team to establish a Jira process for sharing static, incremental updates. Result: This significantly reduced friction between my team and design.
- Situation: Some completed work was not making it all the way to customers. Task: I wanted to ensure features were fully delivered, not left waiting on final steps. Action: I reintroduced a process with Product to drive completion of items such as documentation and feature-flag removal. Result: This helped prevent features from being left unreleased.

#### Micro-Log:
- #product Taking the ADRs that have been generated for various projects and creating Gemini Notebooks to build a better understanding for myself and the field.
- #marketing Built three 31 days demo videos: [Lambda](https://lnkd.in/p/gKjSuQZh), [AWS Perms](https://www.linkedin.com/posts/mezmo_31daysofaura-opensourcesre-agenticsre-activity-7500337069034991616-ocmW?utm_source=share&utm_medium=member_desktop&rcm=ACoAAAAvrT4BLIlEyZaKSX2j46C23Qy59MkTu8s), [Windows](https://www.linkedin.com/posts/mezmo_31daysofaura-agenticsre-aurafarming-activity-7497422928368529408-xTzA?utm_source=share&utm_medium=member_desktop&rcm=ACoAAAAvrT4BLIlEyZaKSX2j46C23Qy59MkTu8s)
- #qa Continually testing Aura and finding bugs before users.
- #security Set up github topics so that our security scanning tool would have all the right repos.
- #marketing Helped with several conferences in 2025
- #product Conducted training sessions for product team to uplevel them on the product.
- #product I sought to understand product team's demo; I worked to get it into DEV to help support them better; I made positive changes to it.  I brought back cautions to engineering and use therein
- #engineering I updated https://github.com/logdna/logdna-s3 to be able to support our new ingestion method (pipeline)
- #engineering I added auto-resolve to alerts in our Terraform provider: https://github.com/logdna/terraform-provider-logdna/issues/67
- #engineering I automated deployment of our Terraform Provider