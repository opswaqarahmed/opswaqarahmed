<p align="center"><img src="https://raw.githubusercontent.com/opswaqarahmed/opswaqarahmed-website/main/brand/banners/github-readme-banner-1280x320.png" width="100%" alt="Waqar Ahmed | AI Automation &amp; Agentic AI. Make every lead move forward."></p>

# Waqar Ahmed | AI Automation & Agentic AI

**AI Automation & Agentic AI Specialist for US & UK remodeling contractors and GoHighLevel agencies**

*Make every lead move forward.*

I build AI agents, GoHighLevel pipelines and n8n workflows for US and UK remodeling and home-improvement contractors, and the n8n + Supabase RAG backend for GoHighLevel agencies that serve them. Every enquiry is answered, qualified, followed up and accounted for.

Before automation I spent about eight years in branch banking operations at MCB Bank. I build AI agents the way a branch runs its day: every action has an owner, a status and a record, and prices, promises and decisions stay with people.

## Flagship: 24/7 AI Website Receptionist

A RAG chat widget that answers after-hours website enquiries from verified company facts, qualifies the lead, and syncs the contact, tags and opportunity stage into GoHighLevel through n8n.

## Architecture

| Layer | Stack | What it does |
| --- | --- | --- |
| Knowledge base | n8n + Gemini Embeddings + Supabase (`pgvector`) | One n8n run clears and reloads eight structured policy sections, with no duplicates. Row Level Security is on. |
| AI agent | RAG chat widget + n8n | Answers from the knowledge base only. Hands over to a person for prices and anything outside the content. |
| CRM | GoHighLevel | Contacts, tags, opportunity stages, pipelines and follow-up workflows. |
| Lead operations | n8n + GoHighLevel | Lead scoring, routing, supplier quote requests, dated follow-up tasks and weekly reporting. |

One after-hours enquiry, end to end:

`Website chat` → `AI agent answers from Supabase pgvector` → `Enquiry details captured` → `n8n creates the contact and opportunity in GoHighLevel` → `n8n scores the lead` → `Call task for the team`

## Case studies (reference / sandbox builds)

These are reference / sandbox builds for Elite Home Renovations, a practice company, using test or demo data. They show how I build with AI agents, GoHighLevel and n8n. They are not paid client work.

| Build | Stack | What it does | Status |
| --- | --- | --- | --- |
| Website Estimate Assistant (offered as the 24/7 AI Website Receptionist) | RAG chat widget + n8n + GoHighLevel | Answers website visitor questions from the business's own verified facts, day or night. | Reference / sandbox build |
| AI Knowledge Base & RAG Loader | n8n + Supabase `pgvector` + Gemini Embeddings | One-click workflow that clears and reloads eight structured policy sections. | Reference / sandbox build |
| Site visit to supplier quote | GoHighLevel + n8n + Gmail | Matches suppliers by trade and city, sends each a quote request, logs a note and a dated follow-up task in GoHighLevel. | Tested in one sample run |
| Quote intake and lead scoring | n8n + GoHighLevel | An 8-node n8n workflow scores new GoHighLevel contacts every 10 minutes and routes hot, warm and nurture leads. | Reference / sandbox build |
| Lead-to-site-visit system | GoHighLevel | Free Estimate Request funnel, two pipelines, a 60-minute site-visit calendar and a four-email follow-up that stops when a visit is booked. | Reference / sandbox build |
| Reporting and lead-source attribution | GoHighLevel | Five UTM contact fields, source-based workflow branching and owner notifications. | Reference / sandbox build, demo data |
| AI customer experiences | GoHighLevel Conversation AI + Voice AI | A 24/7 chat and voice qualifier, plus a post-job review system. | Reference / sandbox build |

Evidence from the one supplier quote test run: 4 matching suppliers found, 4 emails accepted by Gmail, 0 send failures, CRM note and follow-up task recorded. Delivery to supplier inboxes was not confirmed.

## For GoHighLevel agencies

White-label n8n + Supabase RAG backend for US and UK GoHighLevel marketing agencies that serve home-service contractors. Your agency keeps the client relationship and the GoHighLevel account. I build the n8n workflows and Supabase (`pgvector`) knowledge bases behind your brand, to your naming, documentation and handover standards.

## How I work

- Scope, third-party costs and turnaround agreed in writing before any build
- Built inside accounts you own, through a role-based team invite, never a password
- Tested with test records first: duplicates, missing data, failed actions and questions the AI should not answer
- Every workflow has an error branch, so a person is told when a step fails
- Handed over with documentation and a Loom walkthrough

## Contact

- Website: https://opswaqarahmed.pages.dev/
- Email: meetwith.waqarahmed@gmail.com
- LinkedIn: https://www.linkedin.com/in/opswaqarahmed/
- YouTube: https://www.youtube.com/@opswaqarahmed
- X: https://x.com/opswaqarahmed
- Linktree: https://linktr.ee/opswaqarahmed

MBA and BBA (Honors). Working remotely from Khairpur District, Sindh, Pakistan, with clients worldwide.
