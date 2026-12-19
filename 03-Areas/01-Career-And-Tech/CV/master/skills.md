---
tracks:
  - engineering-manager
  - senior-staff-ic
last_updated: 2026-12-18
---

## Proficiency Tier Key (Do Not Export)
- **Hands-on Production (`H`):** Can write, debug, review, and ship production code/infra directly; interview-ready.
- **Architectural / Led Team (`A`):** Guided design, technical direction, or delivery through engineers; strong conceptual fluency, not daily coding.
- **Familiar / Prototype (`F`):** Used for PoCs, demos, scripts, or tooling.
- **Legacy (`L`):** Prior production experience; omit unless a JD asks for it.

---

## Engineering Management & Leadership
*(Primary export block for EM resumes; secondary for Staff IC)*

- **People & Org:** Team scaling (2→12), hiring & talent acquisition, coaching & mentoring, promotions & advocacy, performance management / PIPs, retention (>90%)
- **Delivery & Process:** Cross-functional execution (Product, Design, Finance, SRE, Marketing), Agile/Jira workflows, roadmap planning & projection, release readiness, vendor evaluation & tooling migration
- **Technical Leadership:** Engineering standards & change management (e.g., AI coding-agent adoption), OpenTelemetry/observability direction, incident de-escalation, enterprise readiness (SCIM, billing)

---

## Technical Skills

### Languages
| Skill             | Tier                 | Last Used | Evidence / Notes (Do Not Export)                                                                          |
| :---------------- | :------------------- | :-------- | :-------------------------------------------------------------------------------------------------------- |
| Node.js / JS / TS | Hands-on Production  | Current   | Mezmo Front Door Billing jobs, `logdna-s3` (`00-mezmo.md`)                                                |
| Go (Golang)       | Hands-on Production  | Current   | `terraform-provider-logdna` (verify language/scope), Nuix draft S3 uploader (`10-nuix.md`)                |
| Java              | Hands-on Production  | 2021      | Nuix Scalable Ingestion tooling (`10-nuix.md`); early applet (`50-big-pixel.md`)                          |
| C# / .NET         | Hands-on Production  | 2021      | Nuix Ringtail & custom solutions (`10-nuix.md`), Ciber (`20-ciber.md`), Intellimark (`40-intellimark.md`) |
| Rust              | Familiar / Prototype | Current   | Tagged in `00-mezmo.md`; no project story logged yet                                                      |
| Python            | Familiar / Prototype | Current   | Add project/context if referencing on IC resumes                                                          |

### Cloud, Infrastructure & Data
| Skill                  | Tier                     | Last Used | Evidence / Notes (Do Not Export)                                                                |
| :--------------------- | :----------------------- | :-------- | :---------------------------------------------------------------------------------------------- |
| Kubernetes             | Hands-on Production      | Current   | Mezmo Front Door Billing, telemetry & K8s log profiling (`00-mezmo.md`)                         |
| MS SQL Server / Oracle | Hands-on Production      | Current   | Nuix, Ciber, Intellimark, Ajilon — CMS, PL/SQL, stored procedures                               |
| AWS (EC2, Lambda, S3)  | Architectural / Led Team | Current   | Nuix Lambda + EC2 ingestion scaler (`10-nuix.md`); Mezmo `pipeline-restoration-s3`, `logdna-s3` |
| Terraform              | Architectural / Led Team | Current   | `terraform-provider-logdna` issue #67 & deploy automation (`00-mezmo.md`)                       |
| PostgreSQL             | Architectural / Led Team | Current   | Mezmo Front Door Billing jobs & migrations (`00-mezmo.md`)                                      |
| Azure                  | Familiar / Prototype     | Current   | Pipeline archiving to Azure, SCIM Azure provisioning test (`00-mezmo.md`)                       |
| MongoDB                | Familiar / Prototype     | Current   | Tagged in `00-mezmo.md`; no project story logged yet                                            |
| Kafka                  | Familiar / Prototype     | Current   | Tagged in `00-mezmo.md`; no project story logged yet                                            |

### Domain & Tooling
| Skill | Tier | Last Used | Evidence / Notes (Do Not Export) |
| :--- | :--- | :--- | :--- |
| Observability / OpenTelemetry | Hands-on Production | Current | Mezmo `otel-demo`, OTel collector migration & import/export direction (`00-mezmo.md`) |
| Billing Systems (Orb, Stripe) | Hands-on Production | Current | Mezmo Front Door Billing, Stripe-to-Orb migration, account-maintenance job (`00-mezmo.md`) |
| Git / GitHub / CI-CD | Hands-on Production | Current | Gitflow docs migration (Mintlify), GitHub topics for security scanning, Terraform provider deploy automation |
| Distributed Systems & Pipelines | Architectural / Led Team | Current | Mezmo Pipeline Restoration & Data Profiler; Nuix scalable ingestion |
| APIs & Identity (OpenAPI, SCIM 2.0, SAML) | Architectural / Led Team | Current | Mintlify OpenAPI consolidation, SCIM 2.0 enterprise epic, Azure SAML debugging (`00-mezmo.md`) |
| AI Coding Agents & Workflows | Architectural / Led Team | Current | Team AI adoption coaching (2–3x time to first PR, `Coaching-Introduction-of-AI.md`), Gemini Notebooks from ADRs |

---

## Export Presets (Do Not Export)
- **EM Resume:** Emphasize `Engineering Management & Leadership` + a concise technical line drawing from `Hands-on Production` and `Architectural / Led Team` skills (skip `Familiar / Prototype` unless relevant to the JD).
- **Senior / Staff IC Resume:** Include **only** `Hands-on Production` + verified `Architectural / Led Team` skills. Call out `Familiar / Prototype` items only as secondary/exposure skills, never as core expertise.
- **Keep `Last Used` honest:** Fill in `[verify]` years for `Go`, `Java`, `C# / .NET`, `MS SQL / Oracle`, `Rust`, `Python`, `MongoDB`, and `Kafka` before tailoring IC resumes so interview prep stays aligned with recency.
