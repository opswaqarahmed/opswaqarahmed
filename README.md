# Waqar Ahmed

**GoHighLevel & n8n Automation Specialist for home-service businesses**

[![Waqar Ahmed, GoHighLevel & n8n Automation Specialist. Make every lead move forward.](https://raw.githubusercontent.com/opswaqarahmed/home-service-automation-demos/main/images/profile-banner.png)](https://opswaqarahmed.pages.dev/)

I help home remodelers follow up on every enquiry and estimate until the customer replies. I build lead-to-job systems and test how they fail, with the discipline of nearly 8 years in bank operations.

[Portfolio](https://opswaqarahmed.pages.dev/) · [LinkedIn](https://www.linkedin.com/in/opswaqarahmed) · [Project status](https://github.com/opswaqarahmed/home-service-automation-demos/blob/main/STATUS.md) · [ops.waqarahmed@gmail.com](mailto:ops.waqarahmed@gmail.com)

| If you are | What I offer | Next step |
| --- | --- | --- |
| An employer | Full-time work, remote in US hours or on-site with visa sponsorship. Available now | [Career page](https://opswaqarahmed.pages.dev/career/) |
| A GoHighLevel agency | White-label GoHighLevel and n8n builds, under your brand | [Email me one workflow](mailto:ops.waqarahmed@gmail.com) |
| A remodeler or home-service business | Enquiry and estimate follow-up, built in your own account | [Book a 15-minute call](https://opswaqarahmed.pages.dev/contact/#audit-form) |

## Featured projects

> **Demonstrations with test data.** These projects are built for a fictional remodeling company, Apex Remodeling & Design. The numbers are test results, not client results.

### 1. [Quote Intake and 48-Hour Follow-up](https://github.com/opswaqarahmed/home-service-automation-demos/tree/main/p03-quote-intake-follow-up)

Sends each quote request to the right team, recognises repeat enquiries and follows up on leads still waiting after 48 hours.

- **Built with:** n8n, Google Sheets, Gmail, JavaScript
- **Tested:** 23 passed, 0 failed, 12 not run. A second follow-up run emailed nobody twice.
- **Still open:** The 12 tests not run cover error paths, simultaneous submissions and optional checks. The daily schedule has not fired on its own.

### 2. [Estimate to Completed Job](https://github.com/opswaqarahmed/home-service-automation-demos/tree/main/p09-estimate-to-job)

Follows up on unanswered estimates, then runs onboarding, job updates and change-order approval.

- **Built with:** GoHighLevel estimates, pipelines, forms and workflows
- **Tested:** All 5 workflows passed. A change order was blocked until the approval box was ticked.
- **Still open:** The 5-day wait was tested at 5 minutes. Two workflows had wording changes after their test and were not run again. Payments are out of scope.

### 3. [Supplier Bid Management](https://github.com/opswaqarahmed/home-service-automation-demos/tree/main/p08-supplier-bid-automation)

Asks matching suppliers for prices, accepts one bid per private link and ranks the bids in the CRM.

- **Built with:** n8n, PostgreSQL, GoHighLevel API, Google Sheets, Gmail
- **Tested:** 12 of 12 database tests, in three runs. A simulated CRM failure lost no bids.
- **Still open:** The bid form runs on a local machine, so outside suppliers cannot open it yet. It has no rate limiting or database backup.

### 4. [AI Website Receptionist](https://github.com/opswaqarahmed/home-service-automation-demos/tree/main/p12-rag-receptionist)

Answers homeowners only from a company knowledge base, in English, Urdu and Roman Urdu, and refuses to invent prices.

- **Built with:** n8n, Supabase (pgvector), Google Gemini
- **Tested:** 12 of 12 search tests and 19 of 19 chat checks, after failures in four earlier rounds were fixed.
- **Still open:** It runs on a local machine and is not publicly hosted. It does not email the team yet.

## The full system

**[LeadFlow Home](https://github.com/opswaqarahmed/home-service-automation-demos)** covers the journey of a home-service customer, from first enquiry to referral. Each part was tested separately. The full chain has not yet been run in one go.

[![Map of the LeadFlow Home system](https://raw.githubusercontent.com/opswaqarahmed/home-service-automation-demos/main/images/system-map.png)](https://github.com/opswaqarahmed/home-service-automation-demos)

| Stage | Other projects | Where it stands |
| --- | --- | --- |
| Capture | [Lead intake and CRM](https://github.com/opswaqarahmed/home-service-automation-demos/tree/main/p01-lead-intake-crm) | Kitchen path passed end to end; other routes not tested |
| Capture | [Service landing pages](https://github.com/opswaqarahmed/home-service-automation-demos/tree/main/p02-service-landing-pages) | Built, never run |
| Capture | [AI chat and voice front desk](https://github.com/opswaqarahmed/home-service-automation-demos/tree/main/p05-ai-front-desk) | Chat passed 4 of 4 private tests; voice and bookings not tested |
| Qualify | [Lead scoring](https://github.com/opswaqarahmed/home-service-automation-demos/tree/main/p04-lead-scoring-api) | 19 of 19 offline tests; no live run |
| Follow up | [Follow-up that stops on reply](https://github.com/opswaqarahmed/home-service-automation-demos/tree/main/p06-nurture-reply-loop) | Reply and booking exits passed, after one failure was fixed; real multi-day waits not run |
| Visit | [Visit reminders and no-shows](https://github.com/opswaqarahmed/home-service-automation-demos/tree/main/p07-visit-reminders-no-show) | Main paths passed; 2-hour reminder tested with a 5-second wait |
| Grow | [Reviews and referrals](https://github.com/opswaqarahmed/home-service-automation-demos/tree/main/p10-reviews-referrals) | 8 of 14 checks passed, 5 partly tested, 1 blocked |
| Measure | [Daily sales report](https://github.com/opswaqarahmed/home-service-automation-demos/tree/main/p11-sales-reporting) | 13 of 23 checks passed, 2 failed; error alert and margin still open |

The **[project status page](https://github.com/opswaqarahmed/home-service-automation-demos/blob/main/STATUS.md)** lists what is proven and what is open in every project.

## Technical skills

| Area | Skills |
| --- | --- |
| CRM | GoHighLevel pipelines, workflows, calendars, forms, estimates and API |
| Automation | n8n workflows, API integrations, webhooks, lead routing and follow-up |
| AI | Chatbots, knowledge-base (RAG) assistants, prompt engineering, Claude, Google Gemini |
| Data | Supabase, PostgreSQL, Google Sheets |
| Code | JavaScript and SQL, written with AI help and checked by testing |
| Testing | Duplicate requests, simulated failures, and a written record of what is still open |

## Experience

| When | What |
| --- | --- |
| June 2024 to now | Paid automation projects for multiple clients, independently and through BIZKO. Client work is private, so it is not on GitHub. |
| July 2014 to May 2022 | MCB Bank, last role Branch Service Manager, supervising 9–11 staff. |
| November 2026 | The AI Automation Engine – Professional GoHighLevel Certification, LOOP Institute of Applied AI. See my [published project](https://loop.org.pk/student-projects/supplier-quote-request-automation-ghl-n8n/). |
