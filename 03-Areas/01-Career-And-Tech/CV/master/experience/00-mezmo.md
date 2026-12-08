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
  - **Track A Pitch (e.g., EM):** Coordination and leadership when no one else would step up to do so.
  - **Track B Pitch (e.g., Staff IC):** Understanding the github and openAPI setup.

#### Project: Data Profiler
- **Situation:** Set the scene and give the necessary details of your example. Describe the context, team, or baseline problem (e.g., _"Our legacy monolith was dropping 5% of events during peak traffic"_).
- **Task:** Explain what your specific responsibility or goal was in that situation (e.g., _"I was tasked with leading a 4-engineer team to migrate the pipeline without disrupting downstream reporting"_).
- **Action:** Describe the exact steps **you** took to address the problem. Focus on your individual contributions ("I" rather than "we"), key decisions, trade-offs, and tools used.
- **Result:** Share the quantifiable and qualitative outcomes of your actions. Highlight metrics, business impact, and what you learned (e.g., _"Cut p99 latency by 42% and saved $180k/year in compute costs"_).
#### Micro-Log:
- #product Taking the ADRs that have been generated for various projects and creating Gemini Notebooks to build a better understanding for myself and the field.
- #marketing Built three 31 days demo videos: [Lambda](https://lnkd.in/p/gKjSuQZh), [AWS Perms](https://www.linkedin.com/posts/mezmo_31daysofaura-opensourcesre-agenticsre-activity-7500337069034991616-ocmW?utm_source=share&utm_medium=member_desktop&rcm=ACoAAAAvrT4BLIlEyZaKSX2j46C23Qy59MkTu8s), [Windows](https://www.linkedin.com/posts/mezmo_31daysofaura-agenticsre-aurafarming-activity-7497422928368529408-xTzA?utm_source=share&utm_medium=member_desktop&rcm=ACoAAAAvrT4BLIlEyZaKSX2j46C23Qy59MkTu8s)
- #qa Continually testing Aura and finding bugs before users.
- #security Set up github topics so that our security scanning tool would have all the right repos.
- #marketing Helped with several conferences in 2025
- #product Conducted training sessions for product team to uplevel them on the product.
- #product I sought to understand product team's demo; I worked to get it into DEV to help support them better; I made positive changes to it.  I brought back cautions to engineering and use therein
- #engineering I updated https://github.com/logdna/logdna-s3 to be able to support our new ingestion method (pipeline)
- #engineering I added auto-resolve to alerts in our TF provider: https://github.com/logdna/terraform-provider-logdna/issues/67