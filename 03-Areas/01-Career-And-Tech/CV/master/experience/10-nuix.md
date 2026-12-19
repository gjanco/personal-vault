---
company: Nuix
roles:
  - title: Engineering Manager II
    start_date: 2014-04
    end_date: 2021-10
  - title: Senior Software Engineer II
    start_date: 2011-04
    end_date: 2014-04
  - title: Senior Software Engineer
    start_date: 2007-04
    end_date: 2011-04
  - title: Software Engineer II
    start_date: 2006-04
    end_date: 2007-04
start_date: 2006-04
end_date: 2021-10
location: Pittsburgh, Pa
tags:
  - ASP-NET
  - HTML
company_context: An eDiscovery and legal review tool built to speed up document review with AI-assisted workflows and pre-built models.  $175M annual revenue. 400 employees
---

## Engineering Manager II (April 2014 - Oct 2021)
### Summary and Scope
- Recognized leader in the development organization. Managed my team and consistently gave accurate projections of work. Delivered on my commitments.
- Built and scaled distributed services teams from 2 to 12 engineers; served as primary hiring decision-maker, personally hiring and ramping ~12 engineers using self-authored onboarding guides while retaining high performers.
- Repeatedly operated as a team incubator, grooming senior engineers through delegated ownership and spinning off ~4 new teams over 7.5 years to expand parallel engineering capacity.
- Led elastic scaling of SaaS document ingestion (multi-TB jobs) from static Windows workers to on-demand AWS Lambda + EC2 orchestration compatible with the existing distributed processing system, increasing ingestion throughput 7x while reducing static infrastructure footprint.
- Architected and remained hands-on delivering a cross-platform, resumable Go (Golang) S3 uploader to replace Aspera—eliminating third-party licensing costs while enabling up to 500 GB uploads 5x faster than browser-based transfers.


## Senior Software Engineer II (April 2011 - April 2014)
### Summary and Scope
- Growing in breadth and experience establishing myself as a leader.  
- Worked with my team to redesign Ringtail to use a new front-end framework.

## Senior Software Engineer (April 2007 - April 2011)
### Summary and Scope
- As our team became the main office for building Ringtail, I learned built and maintained many aspects of the product.
- Worked with my team to rebuild the backend from Classic ASP to ASP.net

## Software Engineer II (April 2006 - April 2007)
### Summary and Scope
As a consultant for FTI, much of my work has been to create solutions for FTI’s main product, Ringtail – a litigation lifecycle solution. Most of these solutions are created in C# [ASP.NET](http://asp.net/). My job was creating custom solutions to dovetail the main application, and in some cases integrating these solutions with the main application.

### Raw Stories & Project Log (Do Not Export)
#### Project: Scalable Ingestion
- **Track Tags:** #Java, #AWS, #Linux, #scalable, #architecture-tradeoffs
- **1. Scope & Baseline:**
  - **Problem:** Long-running jobs ran on static Windows servers. The largest of these was ingesting documents into Ringtail, causing a capacity mismatch: either not enough capacity for large jobs or idle unused capacity.
  - **Trigger:** A large influx of customer data in our SaaS environment made the static worker model untenable.
  - **Business Stakes:** Loading documents into Ringtail was a critical part of the business workflow. Customers had to wait until ingestion completed before beginning legal review.
  - **Scale:** Some ingestion jobs could be several terabytes in size.
- **2. My Specific Ownership:**
  - **My Role:** Because our main ingestion tooling was built in Java and plugged into an existing home-built distributed processing system, I architected and stayed directly involved in building a mechanism that called out to an AWS Lambda function to launch on-demand EC2 instances running the waiting ingestion job.
  - **Trade-offs & Decisions:** Chose EC2 (launched via Lambda) over newer container/orchestration options because it offered the best compatibility with our existing home-built distributed processing system and avoided a costly rewrite.
  - **Team & Stakeholders:** My team and Systems Administrators as needed.
- **3. Friction & Execution:**
  - **Obstacles:** This orchestration could only run in our SaaS environment and not in on-premises customers' environments.
  - **Resolution:** Accepted that trade-off deliberately because the underlying Java ingestion container remained equivalent across both environments—giving SaaS elastic scale without fracturing core product logic.
- **4. Quantifiable Outcomes & Proof:**
  - **Hard Metrics:** Ingested **7x** more data than with the static Windows worker method.
  - **Qualitative Wins:** Met the surge in SaaS customer demand and delivered measurable infrastructure savings by reducing the number of static Windows instances kept online.
- **5. Role-Track Framing (Notes for AI):**
  - **Track A Pitch (e.g., EM):** Taking the initiative to modernize static Windows ingestion pragmatically—aligning team and SysAdmins around a low-risk path that met customer demand.
  - **Track B Pitch (e.g., Staff IC):** Pairing serverless triggers (Lambda) with EC2 to preserve compatibility with an existing distributed processing system and maintain SaaS/on-prem container parity.
- **Optional Details to Add Later:**
  - Approximate year and peak queue/growth numbers (TB/day or customer count).
  - Exact split between what you personally built/prototyped vs. what your team and SysAdmins implemented and operated.
  - Any friction navigated (SysAdmins, IAM/security, cost guardrails, instance cleanup/retry handling) and approximate AWS cost savings % or wait-time reduction.

#### Project: Golang S3 Uploader
- **Track Tags:** #Golang, #AWS, #S3, #build-vs-buy, #cost-reduction
- **1. Scope & Baseline:**
  - **Problem:** Ringtail used S3 as a staging area for large files it intended to ingest. We relied on Aspera (incurring ongoing licensing costs), while browser-based uploads were too slow and unreliable for multi-hundred-gigabyte files.
  - **Business Stakes:** Eliminating Aspera licensing costs while getting documents uploaded faster so customers could begin reviewing sooner.
  - **Scale:** Up to 500 GB files.
- **2. My Specific Ownership:**
  - **My Role:** Architected and remained directly involved alongside my team in building an in-house replacement in Go (Golang), chosen specifically for its ability to cross-compile native binaries for any OS without heavy runtime dependencies.
- **3. Friction & Execution:**
  - **Obstacles:** Uploading large files in a repeatable manner, with the capability to restart reliably after an interruption.
  - **Resolution:** Tracked file position and already-uploaded chunks so transfers could resume from where they left off instead of restarting from zero.
- **4. Quantifiable Outcomes & Proof:**
  - **Hard Metrics:** Customers could upload **5x faster** than with a normal browser (up to 500 GB files).
  - **Qualitative Wins:** Gave customers a substantially more reliable upload experience and eliminated Aspera licensing costs.
- **5. Role-Track Framing (Notes for AI):**
  - **Track A Pitch (e.g., EM):** Build-vs-buy leadership and selecting the right technology for the job to reduce third-party licensing spend and improve customer experience.
  - **Track B Pitch (e.g., Staff IC):** Designing a cross-platform, resumable large-file uploader optimized for reliability at 500 GB scale.
- **Optional Details to Add Later:**
  - Annual Aspera licensing cost saved (if remembered) and rough adoption/support-ticket drop.
  - Technical details for Staff IC interviews (S3 multipart chunk sizing, concurrency, retry/backoff, checksum verification, auth/presigned URLs).
  - Split between your hands-on Go code vs. what the team implemented and maintained.
#### Project: Web Based Content Management System
- Issue: Client needed a solution for managing website content.
- Solution: Using a third party java based HTML editor, I built a three-tiered content management system for organizing, editing and archiving content. This system was created using C#.NET and MS-SQL and was later ported to an Oracle version.



---
DRAFT: PLEASE DO NOT USE IN AI EVALUATION BELOW HERE
- Explain the ingestion aws work
- Talk about removing msmq from rpf
- I built something in golang that had to do with uploading files to S3
    - Might have been an aspera replacement
- Lots of work on Import: [https://ringtail.ca.nuix.com/RingtailHelp/en/RMC/Project_Source_Files/Case_Admin/Manage_Documents/Imports/IMPEX_Import_flat_files.htm](https://ringtail.ca.nuix.com/RingtailHelp/en/RMC/Project_Source_Files/Case_Admin/Manage_Documents/Imports/IMPEX_Import_flat_files.htm)
- Productions
- Variable builder
- **people**: talk about how I grew other teams out of my own team several times.