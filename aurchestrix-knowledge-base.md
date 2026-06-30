# Aurchestrix — Knowledge Base

> Source-of-truth reference for building the Aurchestrix website. Pull copy, structure, and facts directly from here to keep messaging consistent across every page.

---

## 1. Company Overview

**Name:** Aurchestrix
**Type:** AI Automation Agency
**Location:** Visakhapatnam, Andhra Pradesh, India
**Email:** aurchestrix@gmail.com
**Markets served:** Local (Visakhapatnam / India) and international (US/EU)

**One-line description:**
Aurchestrix builds AI systems that capture and convert leads for coaching centers, clinics, real estate businesses, and other service businesses — 24/7, automatically.

**Longer description (About page):**
Aurchestrix is a team of builders based in Vizag, India, building AI automation systems for businesses locally and globally. We don't build generic chatbots — we build AI agents that reason, decide between actions, and complete multi-step tasks end to end: booking an appointment, qualifying a lead, matching a buyer to inventory, generating and sending personalized documents at scale. Every system we build runs on infrastructure the client owns, so the work never gets locked behind our platform.

---

## 2. Positioning & Differentiation

### Core distinction: agents vs. chatbots
A chatbot follows a fixed script and answers FAQs. An AI agent uses reasoning to decide between multiple actions — capture a lead, answer from a knowledge base, book a callback, escalate to a human — and executes multi-step tasks autonomously. This is the single most important thing to communicate: Aurchestrix builds agents, not chatbots.

### Three pillars (use as repeating motif across site)

1. **You own everything we build**
   Systems run on the client's own accounts and database (Supabase/Postgres, their own Drive, their own n8n instance where applicable). If the engagement ends, the automations keep working. No locked platforms, no hostage data.

2. **Built for real-world inputs**
   Messy phone photos, mixed Telugu-English calls, free-text enquiries — systems are built to handle the inputs other agencies' demos quietly avoid.

3. **Privacy by default**
   Personal identifiers are masked before any data is sent to an external AI model. This is what allows Aurchestrix to credibly pitch healthcare, finance, and other sensitive-data clients.

### Tagline candidates
- "AI systems that capture leads, answer customers, and remove manual work — built on tools you own."
- "Your business is leaking time and leads. We build the systems that stop it."
- "We build AI agents. Not chatbots."

---

## 3. Founding Team

| Name | Title | Function |
|---|---|---|
| Tadi Vishnu Sai Subhashish Reddy | Co-Founder & CEO | Strategy, client relationships, sales, team management |
| Sirlapu Tanish | Co-Founder & CEO | Marketing, brand, outreach, co-leads sales and pitching |
| Nalanagula Lohithaksh Akaash | Lead AI Architect | Technical/AI stack decisions, architecture review, co-builds |
| Rajarshi Ghosh | Lead Automation Engineer | Co-builds client workflows, maintains production systems, template library |

**Team description for About page:**
A founding team of four based in Visakhapatnam — two co-founders driving strategy and growth, and two technical leads driving the engineering. We build alongside our own systems, not just manage them.

---

## 4. Product Catalog

### Category 1 — Conversational AI Agents
*Always-on agents that talk to customers across web, WhatsApp, and Telegram — qualifying leads, answering questions, and escalating to a human when needed.*

#### 1.1 Website Chat Concierge
**Tagline:** An AI admissions/sales counselor embedded on your site
**Status:** Available now

What it does: A custom-styled chat widget that answers questions from the business's own knowledge base, profiles visitors by extracting their details through natural conversation, flags hot leads for immediate follow-up, and syncs every lead to a database in real time. Returning visitors are greeted by name.

What's included:
- Custom-branded chat widget embedded on the website
- Knowledge base trained on the business (programs, pricing, FAQs)
- Automatic lead capture and profiling from conversation
- Hot-lead escalation with instant team notification
- Real-time sync to database + Sheets view

Best for: Education/coaching institutes, clinics, service businesses with high enquiry volume

#### 1.2 WhatsApp / Telegram AI Agent
**Tagline:** Two-way conversations on the channel customers already use
**Status:** Available now

What it does: A messaging agent that holds genuine back-and-forth conversations — not broadcasts. Each customer gets their own conversation thread with memory, the agent decides whether to answer, capture a lead, book a callback, or escalate, and it respects platform rules so the number stays safe.

What's included:
- Two-way conversational AI on WhatsApp or Telegram
- Per-customer conversation memory and threading
- Lead capture, callback booking, and human handoff
- Knowledge-base answers specific to the business
- Safe message handling that protects the number

Best for: Any business whose customers prefer messaging over forms or calls

---

### Category 2 — Voice Agents
*AI that answers the phone, holds a natural spoken conversation, and completes the task — built to handle Telugu, English, and the natural mix of both.*

#### 2.1 Voice Booking Agent
**Tagline:** An AI receptionist that books, looks up, and cancels by phone
**Status:** Available now

What it does: A voice agent that answers a real phone number and manages bookings entirely by conversation. Callers can make a reservation, look one up, or cancel — all by voice. It prevents double-booking, keeps an audit trail of every change, and can send a confirmation message after the call.

What's included:
- Real phone number that answers automatically, 24/7
- Books, looks up, and cancels appointments by voice
- Double-booking prevention and full audit trail
- Bilingual handling — Telugu, English, and Teluglish
- Post-call confirmation via WhatsApp or SMS

Best for: Restaurants, salons, clinics, gyms — any appointment-driven business

**Technical stack:** Vapi (voice platform) + n8n (logic) + database (storage). Front end is a browser-based mic widget; voice + LLM brain runs in Vapi's cloud; n8n receives tool calls and reads/writes the booking database; a tunnel bridges local n8n to the cloud voice platform when self-hosted.

**How it works (3 branches, same 4-step pattern: webhook → read database → decide → respond):**
- **Book** — checks for a same date+time clash; blocks if taken, otherwise saves the booking and generates a confirmation code
- **Cancel** — finds the caller's booking by phone number, soft-cancels (flips status, keeps the row for audit — never hard-deletes)
- **Look up** — finds and reads back the caller's booking by phone number

Design choices worth highlighting on the site: phone number is the lookup key, no double-booking is possible, cancellations are soft (auditable) not destructive, and every step degrades gracefully so a hiccup never leaves the caller with dead air.

---

### Category 3 — Lead & Inventory Intelligence
*A multi-agent system that turns an incoming enquiry into a curated, ready-to-send set of recommendations — automatically.*

#### 3.1 Lead-to-Inventory Matcher (Flagship product)
**Tagline:** Three coordinated AI agents that qualify and match every lead
**Status:** Available now — flagship system

What it does: When a lead messages in, one agent qualifies them and extracts their requirements, a filtering layer narrows the full inventory to relevant candidates, a second agent selects the best three to five matches, and a third writes a natural reply with those options and sends it back — all in one automated pipeline.

What's included:
- Three specialised agents: qualify, select, reply
- Works against the client's live inventory database
- Hot-swappable matching — exact-filter (SQL) or AI semantic search (Agentic RAG)
- Dynamic shortlist sizing based on lead specificity
- Replies with images and links on the lead's own channel
- Adapts to real estate, auto, rentals, or retail stock

Best for: Real estate, auto dealers, equipment rental, high-volume retail

**Technical detail (for a "how it works" or platform page):**

Architecture: Lead message → Agent 1 (Lead) → Inventory Filter (SQL or RAG) → Agent 2 (Inventory Selector) → Agent 3 (Reply) → sent back to lead. The entire pipeline runs inside a single n8n workflow file — no external orchestration layer required.

- **Agent 1 — Lead Agent:** reads the incoming message, extracts structured requirements (budget, location, type, timeline, etc.), qualifies whether the lead is sales-ready
- **Inventory Filter:** hot-swappable filtering layer — defaults to structured SQL query filters against a PostgreSQL database, can be upgraded to Agentic RAG (semantic/vector retrieval) for inventories with rich free-text descriptions. Database schema is client-configurable (can include direct links to listings on the client's own website, internal notes, media)
- **Agent 2 — Inventory Selector Agent:** receives filtered candidates, picks the top 3–5 best matches; shortlist size flexes with how specific the lead's requirements are
- **Agent 3 — Reply Agent:** writes a natural conversational reply (not a raw data dump), includes images/links per recommendation, sends back on the original channel. Optional upgrade path: session-based memory so it remembers what's already been shown and can refine based on feedback like "show me something cheaper," plus additional tools like booking a viewing or live availability checks

Key strengths to highlight: single-file deployment, hot-swappable filtering layer, client-configurable database schema, channel-flexible intake (any webhook source), LLM-agnostic (not locked to one AI provider), dynamic shortlist sizing, clean separation of concerns across agents, industry-portable pattern.

Scope honesty (don't oversell): ships stateless by default (no persistent conversation memory unless the optional upgrade is added); default filtering relies on structured fields, so match quality depends on how well the inventory database is populated.

---

### Category 4 — Document & Communication Automation
*Systems that remove repetitive document and outreach work a team currently does by hand.*

#### 4.1 Personalized Brochure Automation
**Tagline:** Generate and send personalized brochures to your whole network at once
**Status:** Available now

What it does: Fill one form with a new launch or offer, and the system generates an individually personalized brochure for every contact in the network — each with their own details embedded — then sends each one out automatically. What takes a full day by hand happens in minutes.

What's included:
- One form generates dozens of personalized brochures
- Each brochure carries the recipient's own details (name, unique code, etc.)
- Automatic distribution to the full contact list
- Delivery tracking and status logging
- Reusable for every new launch or campaign

Best for: Real estate developers, agencies, any business with a promoter/referral network

**Technical detail:** Form trigger captures the new offer details → pulls the full contact list from a database → loops through each contact → copies a branded template document per contact → replaces placeholders with both the offer details and that specific contact's details (name, unique code) → sends the personalized result out (email/WhatsApp) → logs delivery status back to the database.

#### 4.2 Document Intelligence Pipeline
**Tagline:** Extract clean data from messy invoices, receipts, and forms
**Status:** On request (not yet a packaged offering — build to order)

What it does: A pipeline that reads PDFs, phone photos of receipts, and scanned forms, extracts the data into a clean structured format, and writes it to a sheet — with a one-line summary emailed to the owner. Personal identifiers are masked before any data reaches an external AI model.

What's included:
- Handles PDFs, phone photos, and scanned forms
- Structured data extraction into a spreadsheet
- PII masking before any external AI processing
- Owner summary email for every document processed
- Anomaly flagging for unusual entries

Best for: CA firms, retailers, clinics — any business drowning in paperwork

**PII masking detail (genuine differentiator, worth its own callout on a trust/security page):** Before extracted document data is sent to an external LLM for summarizing or analysis, it passes through a masking step that replaces sensitive fields with tokens (Aadhaar numbers, phone numbers, emails, account numbers, names where flagged). The LLM only ever sees the masked version. After the LLM responds, the tokens are un-masked back to real values for the final, internally-stored output. This is the sentence that closes deals with compliance-sensitive clients: "personal identifiers are masked before anything leaves your system, and only you ever see the real values."

---

## 5. How We Engage / Pricing Structure

**Philosophy:** One-time build fee plus an optional monthly retainer for monitoring, updates, and improvements. Never quoted by the hour — clients pay for the outcome and the asset they keep.

| Tier | What it covers | Typical engagement |
|---|---|---|
| **Starter** | A single agent or automation — website chat, one messaging bot, or brochure automation | Setup + light monthly retainer |
| **Growth** | A connected system — conversational AI across channels, document intelligence, lead scoring, monitoring | Setup + standard monthly retainer |
| **Scale** | Full multi-agent systems — voice agent, lead-to-inventory orchestration, custom CRM, compliance pack | Setup + dedicated support retainer |

**India / Local pricing (INR, value + time-saved framing):**
- Aurchestrix Starter — ₹15,000 setup + ₹3,500/month
- Aurchestrix Growth — ₹45,000 setup + ₹9,000/month
- Aurchestrix Scale — ₹1,20,000 setup + ₹25,000/month

**International / US-EU pricing (USD, ROI + outcome framing):**
- Starter / Foundation — $2,500 setup + $500/month (website chatbot + lead capture + dashboard)
- Growth / Operations — $7,500 setup + $1,500/month (two-way conversational AI + document intelligence + lead scoring + monitoring + reporting)
- Scale / Autonomous — $18,000 setup + $4,000/month (voice agent + multi-agent orchestration + CRM integration + compliance pack + dedicated support)

**Pricing copy rules:**
- Never quote in hours — always outcome + payback framing
- Never apologize for price or offer a "student discount"
- Quote in USD even to EU clients initially; localize only when asked
- Exact pricing shared after a short discovery conversation, scoped to the specific workflow — don't promise an instant number on the site itself, drive to a demo/audit call instead

---

## 6. How It Works / Process (for a process section, modeled on proven competitor structure)

1. **We understand your business** — A short call. We learn your business, find where time or leads are being lost, and decide what to build.
2. **We scope and price it** — Exact deliverables, timeline, and cost in writing. No surprises before or after.
3. **We build it** — We handle the entire build and setup. You stay focused on your business.
4. **It goes live** — System goes live, typically within two weeks. You see hours saved and leads captured immediately.

---

## 7. Industries Served

Use as a cross-cut filter (industries page) against the product catalog above:

- Education (coaching / tuition centers)
- Healthcare (clinics / diagnostic labs)
- Real estate (builders / agents / developers)
- Professional services (CA / lawyer / consultant)
- Retail / D2C (boutiques, stores, e-commerce)
- Hospitality / services (restaurants, salons, gyms, travel)

---

## 8. Trust & Compliance Messaging

Use sparingly but prominently — these are the lines that convert a skeptical or compliance-sensitive buyer:

- "All systems built with PII masking and data-minimization by default."
- "You own everything we build — if we ever part ways, your automations keep working."
- "Built for real-world inputs other agencies' demos avoid: messy photos, mixed-language calls, free-text enquiries."
- "Personal identifiers are masked before anything leaves your system. Only you ever see the real values."

Frameworks aligned with (mention only if asked directly, not a primary marketing claim yet — team isn't a compliance authority): India's DPDP Act, GDPR data-minimization principles, HIPAA-conscious handling for health data.

