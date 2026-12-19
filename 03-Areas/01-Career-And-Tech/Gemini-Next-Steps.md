# Master Resume Review & Next Steps

Review of the master resume in [CV/master](CV/master) against two target tracks: **Software Engineering Manager** and **Senior / Staff Software Engineer**.

---

## Readiness Snapshot

| Target Role | Readiness | Summary |
| :--- | :--- | :--- |
| **Software Engineering Manager** | **Strong (85–90%)** | Proven 12+ year EM track record across a 40-person startup and a 400-person company; strong Mezmo people/delivery stories. Main gap is missing story depth from your 7.5 years as EM at Nuix and org-level operational metrics. |
| **Senior Software Engineer** | **Moderate–Strong (70–75%)** | Broad modern stack (`Node.js`, `Kubernetes`, `Terraform`, `Postgres`, `AWS/Azure`, `OTel`) and recent hands-on work, but 12+ years without an IC title means you must prove day-to-day production coding depth, not just glue/prototype work. |
| **Staff Software Engineer** | **Developing (50–60%)** | Strong product intuition, cross-functional influence, and ambiguity-handling, but current stories lack deep **system architecture, scale metrics, technical trade-offs, and authored RFCs/ADRs** expected at Staff level. |

---

## 1. Software Engineering Manager

### Strengths
- **Sustained EM scope across company stages:** Scaled distributed services teams from **2 to 12 engineers** at Nuix (~400 employees) and led a team of **8 engineers with >90% retention** at Mezmo (~40 employees, Series D).
- **Full-lifecycle people management (STAR-ready):** Your `stories/` folder covers nearly every core EM behavioral competency:
  - *Advocacy & promotion:* Elevating an underutilized Senior Engineer via visible architecture/billing projects to promotion ([Coaching-SeniorIV-SeniorV.md](CV/master/stories/Coaching-SeniorIV-SeniorV.md)).
  - *Performance management & exits:* Structured coaching and check-ins leading toward a PIP ([Coaching-PIP.md](CV/master/stories/Coaching-PIP.md)) and re-aligning an engineer's problem type to match strengths ([Coaching-Senior-Never-Finish.md](CV/master/stories/Coaching-Senior-Never-Finish.md)).
  - *Change management:* Driving AI coding-agent adoption via 1:1 coaching with a **2–3x increase in time to first PR** ([Coaching-Introduction-of-AI.md](CV/master/stories/Coaching-Introduction-of-AI.md)).
  - *De-escalation:* Resolving SWE/SRE friction around Field Summaries with reversible options ([Lowering-Temperature.md](CV/master/stories/Lowering-Temperature.md)).
- **Cross-functional & business ownership:** Led Mintlify vendor evaluation/migration (2x engineer doc participation), Stripe-to-Orb billing coordination with Finance/Product, SCIM 2.0 enterprise readiness, and Design/Product Jira workflow improvements.

### Gaps to Fill
- [x] **Unpack your 7.5 years as EM II at Nuix (2014–2021):** Expanded [10-nuix.md](CV/master/experience/10-nuix.md) EM II bullets and project logs (`Scalable Ingestion` and `Golang S3 Uploader`), and added [Org-Scaling-Spinning-Out-Teams.md](CV/master/stories/Org-Scaling-Spinning-Out-Teams.md) to `stories/`. *(Optional later: add annual Aspera savings, spun-off team domains, and an accurate-projections delivery story.)*
- [ ] **Add operational, delivery, and business-impact metrics:** You have strong project metrics (78% log reduction, 40% restoration cost reduction, 7x ingestion throughput), but EM interviews also test:
  - *Delivery & reliability:* On-call health, incident/MTTR reduction, SLA improvements, or roadmap predictability metrics (back up *"consistently gave accurate projections"* at Nuix with a concrete example).
  - *Commercial impact:* For SCIM 2.0 and Front Door Billing, note what enterprise deals, ARR, or customer segments were unblocked.
- [ ] **Balance "wearing many hats" with delegation:** In Mezmo stories, you frequently wrote docs, built demo logs, ran tests, and coded fixes yourself. Great at a 40-person startup, but larger orgs look for **leverage through others**. Add explicit examples of how you *delegated* technical ownership, grew senior engineers to run epics end-to-end, and stepped back when appropriate.

---

## 2. Senior / Staff Software Engineer

### Strengths
- **Current hands-on fluency:** Actively shipped and debugged code (`logdna-s3`, `terraform-provider-logdna`, `pipeline-restoration-s3`, Node/Postgres/k8s billing & account maintenance jobs, OTel demo setup, Azure SCIM payload debugging).
- **Staff-level "soft" traits:** Influence without authority, ambiguity reduction, and customer focus—demonstrated in the Data Profiler test harness, OpenTelemetry push, and SRE de-escalation story.
- **Cloud & migration experience:** Your AWS Lambda + EC2 Java ingestion scaler at Nuix (7x throughput, lower static Windows capacity) is a strong distributed-systems seed story.

### Gaps to Fill
- [ ] **Substantiate `rust`, `kafka`, and `distributed-systems`:** In [00-mezmo.md](CV/master/experience/00-mezmo.md), you tag `rust`, `kafka`, `distributed-systems`, and `mongodb`—yet **none of your Mezmo project stories mention Rust, Kafka, or MongoDB**. In Senior/Staff IC screens, every listed technology is fair game for deep questioning. Either document concrete projects where you designed, debugged, or reviewed production Rust/Kafka systems, or separate team-managed technologies from your personal hands-on stack in [skills.md](CV/master/skills.md).
- [ ] **Add architectural depth, scale numbers, and trade-offs:** Current "Engineering Takes" focus on *what* you built rather than *how it works under load*. Add:
  - *Scale & constraints:* Throughput (events/sec, TB/day), latency/SLAs, concurrency, or failure recovery.
  - *Design trade-offs:* Why Lambda + EC2 vs. ECS/SQS/Kubernetes at Nuix? How did Front Door Billing avoid double-counting shared ingress sources without hurting pipeline latency? How were idempotency, retries, and backpressure handled in Pipeline Restoration?
  - *Authored ADRs / RFCs:* Your Micro-Log mentions turning existing ADRs into Gemini Notebooks; if you *authored* major technical ADRs/RFCs, add 2–3 to your master log.
- [ ] **Promote the Nuix draft IC projects:** `Golang S3 uploader` (Aspera replacement) is now fleshed out in [10-nuix.md](CV/master/experience/10-nuix.md) under `Raw Stories & Project Log`; **removing MSMQ from RPF** from the draft notes still needs to be fleshed out into a full technical project entry.
- [ ] **Address the 12-year IC title gap explicitly:** Frame your Mezmo/Nuix technical work to distinguish **production-critical engineering** (billing jobs, S3/Terraform tooling, ingestion architecture) from **enablement/glue work** (demo data, docs, Jira setup), and prepare deliberately for live coding and distributed-systems design rounds.

---

## 3. Master Resume Cleanup & Hygiene Checklist

- [x] **Populate empty core files:** Fill in [skills.md](CV/master/skills.md) (with tiered proficiency: Hands-on Production vs. Managed/Architectural vs. Legacy, plus EM competencies) and [projects.md](CV/master/projects.md).
- [x] **Remove duplicate project in early roles:** `Contact Manager` (Exchange + VB.NET + .NET web service) appears almost identically in both [40-intellimark.md](CV/master/experience/40-intellimark.md) (2001–2002) and [50-big-pixel.md](CV/master/experience/50-big-pixel.md) (2000–2001, predating .NET 1.0's 2002 release). Remove it from Big Pixel.
- [x] **Disambiguate `Engineer C` in stories:** Both [Coaching-Introduction-of-AI.md](CV/master/stories/Coaching-Introduction-of-AI.md) and [Coaching-PIP.md](CV/master/stories/Coaching-PIP.md) use `Senior Backend Engineer (Engineer C)`. Rename one (e.g., `Engineer D`) if they are different people.
- [x] **Fix POV inconsistency:** [Lowering-Temperature.md](CV/master/stories/Lowering-Temperature.md) mixes second person (*"you acknowledged"*, *"you proposed"*) with first person (*"I didn't need"*). Standardize to first person.
- [x] **Fix typos & metadata:**
  - [education.md](CV/master/education.md): `Managment of Information Systems` → `Management of Information Systems` (consider adding degree level, e.g., B.S.).
  - [10-nuix.md](CV/master/experience/10-nuix.md): `$175 annual revenue` → `$175M` (verify exact figure); `Saas` → `SaaS`; `on-premesis` → `on-premises`.
  - [00-mezmo.md](CV/master/experience/00-mezmo.md): `wholistic` → `holistic`; `It's was` → `It was`.
- [x] **Export rule for pre-2006 roles:** Keep 1997–2006 files ([20-ciber.md](CV/master/experience/20-ciber.md) through [70-de-supernet.md](CV/master/experience/70-de-supernet.md)) in the master archive, but compress or omit pre-2006 roles on exported resumes to keep the narrative focused on modern leadership and systems work.
- [ ] Tighten up structure 
- [ ] try Gemini studio 
