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
- Recognized leader in the development organization.  Managed my team and consistently gave accurate projections of work.  Delivered on my commitments.
- Built and scaled distributed services teams from 2 to 12  engineers, hired technical contributors and retained high performers.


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
- **Track Tags:** #Java, #AWS, #Linux, #scalable
- **1. Scope & Baseline:**
  - **Problem:** Long running jobs ran on windows servers.  The largest of these jobs was that of ingesting documents into Ringtail.  The problem was that of capacity.  We would either not have enough for a large ingestion job, or unused capacity.
  - **Business Stakes:** Loading documents into Ringtail was a very critical part of the business workflow.  Customers would need to wait until this process completed to begin reviewing documents. 
  - **Scale:** Some ingestion jobs could be several terabytes in size. 
- **2. My Specific Ownership:**
  - **My Role:** As our main ingestion tooling was built in Java, I architected a mechanism that called out to a lambda function.  This function would create an EC2 instance that would load in the ingestion job waiting.  This allowed us to scale up and down as the needs demanded.
  - **Team & Stakeholders:** My team and Systems Administrators as needed.
- **3. Friction & Execution:**
  - **Obstacles:** This solution could only run in our SaaS environment and not in our on-premises customers environments.
  - **Resolution:** This was acceptable as the ingestion java container would be equivalent in both environments.
- **4. Quantifiable Outcomes & Proof:**
  - **Hard Metrics:** We were able to ingest seven times as much data than with the static windows worker method.
  - **Qualitative Wins:** This also introduced a measurable savings as we no longer had to stand up as many static windows instances.
- **5. Role-Track Framing (Notes for AI):**
  - **Track A Pitch (e.g., EM):** Taking the initiative to explore alternatives to our windows ingestion systems.
  - **Track B Pitch (e.g., Staff IC):** Exploring newer and non-familiar technology and using it in innovative ways.

#### Project: Golang S3 Uploader
- **Track Tags:** #Golang, #AWS, #S3
- **1. Scope & Baseline:**
  - **Problem:** Ringtail used S3 as a staging area for large files it intended to ingest.  We needed a tool that would maximize the upload to S3.  It needed to be faster and more reliable than the browser for upload.
  - **Business Stakes:** The faster we could get documents uploaded the sooner customers could review those documents.
  - **Scale:**  Up to 500Gb files
- **2. My Specific Ownership:**
  - **My Role:** I architected a solution that would be built in golang so that it could be compiled for any os.
- **3. Friction & Execution:**
  - **Obstacles:** Uploading in a repeatable manner, with the capability to restart if there was an interruption.
  - **Resolution:** This was done by keeping track of where we were in the file and what was already uploaded.
- **4. Quantifiable Outcomes & Proof:**
  - **Hard Metrics:** Customers could upload 5x faster than with a normal browser.
  - **Qualitative Wins:** This client gave the customer a much more reliable way to upload.
- **5. Role-Track Framing (Notes for AI):**
  - **Track A Pitch (e.g., EM):** Seeking out the best technology for the job.
  - **Track B Pitch (e.g., Staff IC):** Building out a solution that works for the customer.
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