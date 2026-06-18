# ATLAS — Executive Product Specification
### AI-Powered Event Planning Agent

> *"The best-planned event is not the one where nothing went wrong — it's the one where nothing could."*

**Version:** 1.0 — Internal Strategy Document
**Status:** Pre-Seed / Founding Team Alignment
**Audience:** Business, Design, Engineering, Investors, PM Leadership

---

# TABLE OF CONTENTS

1. [Executive Summary](#1-executive-summary)
2. [The Core Problem](#2-the-core-problem)
3. [Product Vision](#3-product-vision)
4. [User Personas](#4-user-personas)
5. [Product Experience & UX Flows](#5-product-experience--ux-flows)
6. [System Architecture](#6-system-architecture)
7. [The Planning Engine](#7-the-planning-engine)
8. [Design System Philosophy](#8-design-system-philosophy)
9. [Feature Breakdown](#9-feature-breakdown)
10. [Monetization Strategy](#10-monetization-strategy)
11. [Go-To-Market Strategy](#11-go-to-market-strategy)
12. [Competitive Analysis](#12-competitive-analysis)
13. [Risk Analysis](#13-risk-analysis)
14. [Success Metrics](#14-success-metrics)
15. [Implementation Roadmap](#15-implementation-roadmap)
16. [Final Product Thesis](#16-final-product-thesis)

---

# 1. EXECUTIVE SUMMARY

## What Is Atlas?

Atlas is an AI-powered event planning agent — a structured coordination engine that understands your event from a single sentence, builds a complete plan with vendor recommendations, tracks your budget in real time, manages every dependency, and adapts the moment anything changes.

It is not a listing site. Not a spreadsheet template. Not a vendor marketplace. It is the first product built specifically around the act of **planning and executing an event end-to-end** — an experience most people navigate with anxiety, fragmented tools, and a 20–40% budget overrun, every single time.

## The Market Gap

The current landscape forces event planners into two painful extremes:

- **Discovery tools** (Instagram, JustDial, Google Maps) — surface vendors without helping you coordinate, budget, or track them
- **Human event planners** — expensive (10–15% of total budget), inaccessible for everyday events, and unavailable at 11 PM when you're comparing quotes

No product sits in the middle: a system that **knows your event**, **understands your constraints**, and **plans, decides, and executes with you** — from first idea to day-of run sheet.

## Why Now

Three forces converge to make this the right moment:

1. **LLM reasoning quality** has crossed the threshold where multi-vendor coordination, dependency tracking, and impact analysis are reliable enough to trust
2. **Vendor data infrastructure** in India (GST records, review aggregators, digital portfolios) has matured enough to build a verifiable trust layer
3. **Consumer behavior shift** post-pandemic has normalized planning significant life events digitally — the willingness to transact and coordinate online is at an all-time high

## Core Innovation

Atlas's core innovation is not AI. It is **a live Event State** — a single source of truth that all agents read and write against, making every change, every vendor decision, and every budget shift instantly visible across the entire plan. When your guest count changes by 20, Atlas doesn't just update a number — it recomputes catering, flags venue capacity, adjusts seating, and resurfaces every impacted vendor automatically.

## Vision Statement

> **To become the trusted planning partner that turns any event — from a 10-person birthday to a 500-guest wedding — from an overwhelming coordination problem into a confident, joyful execution.**

## Strategic Moat

| Moat Layer | Description |
|---|---|
| **Event State Architecture** | A live, versioned event model that cascades every change across all vendors, tasks, and budgets — impossible to replicate with a chatbot |
| **Vendor Trust Layer** | A composite reliability score built from verified bookings, response time, contract honor rate, and KYC — compounds with every transaction on platform |
| **Change Management** | Automated impact diffing when any spec changes — every re-plan is instant, not a 3-hour re-research session |
| **Explainability** | Every recommendation shows its reasoning — not a black box, not a sponsored result |
| **Outcome Feedback Loop** | Post-event data creates a closed training loop that improves vendor scoring and budget estimates over time |

## Long-Term Platform Potential

Atlas begins as a consumer event planning tool and evolves into:
- A **vendor operating system** — CRM, booking calendar, quote management, and payment tracking for event vendors
- A **corporate events layer** — embedded in enterprise travel and expense, HR platforms, and offsites
- A **marketplace network** — where reliability scores and transaction history create a defensible, two-sided platform
- An **API-first planning infrastructure** — powering event coordination in third-party hospitality, travel, and venue platforms

---

# 2. THE CORE PROBLEM

## Why Event Planning Is Broken

Planning an event today is not a single problem — it is ten problems happening simultaneously, each one capable of unraveling the others. A couple planning a wedding in Goa manages vendor discovery, quote comparison, deposit tracking, timeline coordination, dietary logistics, and weather contingencies — all on WhatsApp, sticky notes, and hope.

This is not a character flaw. It is a **system design failure**. The tools that exist were built for individual tasks, not for the coordination layer that ties them together.

## The Seven Failure Modes

```
┌─────────────────────────────────────────────────────────────────┐
│               WHY EVENT PLANNING FAILS                          │
├──────────────────────────┬──────────────────────────────────────┤
│ FAILURE MODE             │ WHAT ACTUALLY HAPPENS                │
├──────────────────────────┼──────────────────────────────────────┤
│ Fragmented Discovery     │ 6–10 tabs, Instagram DMs, WhatsApp   │
│                          │ groups — no single source of truth   │
├──────────────────────────┼──────────────────────────────────────┤
│ Opaque Vendor Trust      │ No way to verify reliability until   │
│                          │ it's too late to change              │
├──────────────────────────┼──────────────────────────────────────┤
│ Budget Blindness         │ 20–40% overruns are industry-normal  │
│                          │ because costs cascade silently       │
├──────────────────────────┼──────────────────────────────────────┤
│ Dependency Gaps          │ Cake delayed → photographer misses   │
│                          │ cake-cutting. No one connects these. │
├──────────────────────────┼──────────────────────────────────────┤
│ Change Paralysis         │ Guest count +20 → 8 vendors to       │
│                          │ re-contact, 3 deposits to renegotiate│
├──────────────────────────┼──────────────────────────────────────┤
│ Decision Fatigue         │ Too many options, no framework for   │
│                          │ comparing them against your values   │
├──────────────────────────┼──────────────────────────────────────┤
│ Day-Of Chaos             │ No run sheet, no vendor check-ins,   │
│                          │ no escalation path when things slip  │
└──────────────────────────┴──────────────────────────────────────┘
```

## Why Existing Tools Fail

**Listing sites** (WeddingWire, JustDial, Sulekha) surface vendor options but provide no coordination layer. You still manage every conversation, every quote comparison, every dependency — which is exactly where planning collapses.

**Spreadsheets** are DIY coordination systems that require expertise to build, have no intelligence, and break silently when anything changes. The guest count update that cascades across 8 rows never happens automatically.

**WhatsApp and phone calls** are the dominant coordination medium — real-time but ephemeral, impossible to track, and invisible to anyone who joins the planning process after day one.

**Human event planners** — the gold standard — are expensive (10–15% of total budget, often ₹50k–₹2L+), opaque in their vendor selection, and unavailable for the hundreds of micro-events that don't justify the fee.

**Generic AI assistants** (ChatGPT, Gemini) can suggest vendor categories or draft an outreach message, but have no model of your event, no vendor database, no dependency tracking, and no memory across sessions.

## Why AI Changes This Category Now

The missing ingredient was always **a live coordination layer that knows the entire event**. You need a system that:

1. Holds the complete event model in memory across every session
2. Understands vendor dependencies and cascades changes automatically
3. Applies budget intelligence — not just tracking, but scenario modeling
4. Surfaces trust signals on vendors before you commit, not after
5. Generates a day-of execution plan from the same data that drove planning

All five are now achievable. The category has been waiting for the infrastructure to catch up to the need.

---

# 3. PRODUCT VISION

## What Atlas Becomes in 10 Years

**Year 1–2:** Consumer planning agent for life events. People bring weddings, birthdays, and corporate offsites — and leave with booked vendors, tracked budgets, and a day-of run sheet.

**Year 3–4:** Platform with memory and marketplace. Atlas knows your event history, your preferred vendors, your typical budget patterns. The vendor side gets a portal — quote management, booking calendar, payment tracking, and a reliability score they can build over time.

**Year 5–6:** The coordination OS for India's event economy. Embedded across hospitality platforms, corporate travel tools, and venue booking systems. Every consequential event-planning moment has an Atlas layer.

**Year 7–10:** Global vertical AI platform. Multi-language, multi-currency, with an API layer that powers event intelligence in third-party applications — from hotel concierge systems to enterprise HR platforms.

## Why This Is Bigger Than a Chatbot

A chatbot answers questions. Atlas solves a different problem entirely: it **models an event**, **tracks every dependency**, **scores every vendor**, **simulates budget scenarios**, **manages change impact**, and **generates a live execution plan** — with a feedback loop that improves over time.

The difference is the difference between a map and a navigator. One shows you the terrain. The other routes you through it, recalculates when you miss a turn, and tells you where traffic is building before you hit it.

## The "Operating System for Events" Concept

```
┌─────────────────────────────────────────────────────────────┐
│                     ATLAS PLATFORM STACK                    │
├─────────────────────────────────────────────────────────────┤
│  APPLICATIONS  │ Consumer App │ Vendor Portal │ Corp. Tools │
├─────────────────────────────────────────────────────────────┤
│  INTELLIGENCE  │ Planning Engine │ Budget Models │ Risk Radar│
├─────────────────────────────────────────────────────────────┤
│  DATA LAYER    │ Event State │ Vendor DB │ Outcome History   │
├─────────────────────────────────────────────────────────────┤
│  FOUNDATION    │ LLM Orchestration │ Vendor APIs │ RAG       │
└─────────────────────────────────────────────────────────────┘
```

The operating system metaphor is deliberate. Just as iOS is a platform on which applications run, Atlas is the coordination infrastructure on which event execution is delivered — across event types, budget ranges, cities, and life stages.

---

# 4. USER PERSONAS

## Persona 1 — The First-Time Life Event Planner
**"Riya, 29, Software Engineer, Getting Married in 5 Months"**

| Attribute | Detail |
|---|---|
| **Situation** | Planning a Goa beach wedding for 80 guests, ₹10L budget, full-time job |
| **Planning Style** | Zero experience, overwhelmed by options, relies on Instagram DMs and parents' opinions |
| **Core Fear** | Being overcharged, vendor no-shows, forgetting something critical |
| **Trigger** | Venue shortlist has 4 options and she doesn't know how to compare them |
| **Emotional Pattern** | Decision fatigue setting in at week 2; guilt about not enjoying the process |
| **What She Needs** | Someone to tell her what she's missing, make the comparisons for her, and confirm she's on track |
| **Monetization Potential** | Very high — high emotional and financial stakes; will pay for confidence and peace of mind |

---

## Persona 2 — The Corporate EA / Ops Manager
**"Karan, 34, Executive Assistant, Bangalore Tech Firm"**

| Attribute | Detail |
|---|---|
| **Situation** | Planning a 120-person company offsite in Coorg, ₹18L budget, 6-week timeline |
| **Planning Style** | Spreadsheet-native, budget-accountable, has done this before but manually |
| **Core Fear** | Going over budget in a way that's visible to leadership; vendor flaking at the last minute |
| **Trigger** | Last offsite had a catering no-show; needs a more reliable coordination system |
| **Emotional Pattern** | Low emotional attachment — this is professional execution. Wants efficiency, not hand-holding |
| **What He Needs** | Vendor reliability scores, audit trail of decisions, auto-generated run sheet |
| **Monetization Potential** | High — company pays; repeatable use case; natural upgrade to team plan |

---

## Persona 3 — The Milestone Birthday Host
**"Ananya, 42, Entrepreneur, Planning Her Husband's 50th"**

| Attribute | Detail |
|---|---|
| **Situation** | Surprise party for 40 friends, rooftop venue in Mumbai, ₹1.5L budget |
| **Planning Style** | Has opinions, moves fast, hates being overwhelmed with options |
| **Core Fear** | The surprise being ruined; the evening feeling generic; overspending |
| **Trigger** | Has 3 weeks and no time to research — needs someone to shortlist fast |
| **Emotional Pattern** | High emotional investment; wants the outcome to feel personal, not templated |
| **What She Needs** | Fast shortlisting with reasoning, trade-off cards she can decide on in 5 minutes |
| **Monetization Potential** | Medium per event; high frequency (birthdays, anniversaries, festivals) |

---

## Persona 4 — The Micro-Event Host
**"Vikram, 26, Marketing Executive, Planning a Housewarming"**

| Attribute | Detail |
|---|---|
| **Situation** | Housewarming for 25 people, home catering + décor, ₹30k budget |
| **Planning Style** | First time organizing anything, unsure what he even needs to book |
| **Core Fear** | Forgetting something obvious; embarrassing himself in front of family |
| **Trigger** | Googled "housewarming planning checklist" and got overwhelmed |
| **Emotional Pattern** | Low confidence in the domain; needs structure more than options |
| **What He Needs** | A complete checklist generated for him, with vendors for each item |
| **Monetization Potential** | Lower per event — high-volume top-of-funnel; converts to power user over time |

---

## Persona 5 — The Serial Organizer
**"Deepa, 38, Head of Culture, 200-Person Startup"**

| Attribute | Detail |
|---|---|
| **Situation** | Plans 8–10 internal events per year — town halls, festivals, team days |
| **Planning Style** | Expert planner who knows the domain but drowns in manual coordination |
| **Core Fear** | Vendor relationship management at scale; budget drift across multiple events |
| **Trigger** | Managing 6 active events simultaneously with no single system of record |
| **Emotional Pattern** | Competent but exhausted. Wants the coordination automated, not taught |
| **What She Needs** | Multi-event dashboard, vendor address book with reliability history, recurring templates |
| **Monetization Potential** | Very high — power user; natural team plan; possible enterprise lead |

---

# 5. PRODUCT EXPERIENCE & UX FLOWS

## Onboarding Philosophy

Atlas asks for **nothing upfront**. No forms. No city selection. No event type dropdown. The system learns through the first conversation.

```
USER OPENS ATLAS
      │
      ▼
"Tell me about your event."
      │
      ▼
User types freely — one sentence or a paragraph
      │
      ▼
System parses: event type, guest count, budget, city, date, vibe
      │
      ▼
Atlas produces: "Here's how I understand your event..."
+ Draft plan with assumptions labeled
      │
      ▼
3–6 clarifying chips (not a form — tappable quick answers)
      │
      ▼
Full plan generated: timeline, budget tree, vendor categories
      │
      ▼
Event Workspace populated — user never aware of being onboarded
```

The user is never aware of being onboarded. Onboarding **is** the first plan.

---

## Decision Intake Modes

### Mode 1 — Freeform Brief
User writes naturally. System structures it.

```
INPUT:  "Beach wedding in Goa, around 80 people, sometime in
         December, budget is around 8–10 lakhs. Want it to feel
         intimate, not over-the-top."

ATLAS PARSES:
  ├── Event Type: Wedding
  ├── Location: Goa (beach venue)
  ├── Guest Count: ~80
  ├── Date Window: December (flexible)
  ├── Budget Range: ₹8L–₹10L
  ├── Vibe Signal: Intimate, understated
  └── Missing: Veg/non-veg, date flexibility, must-haves
```

### Mode 2 — Structured Template
Category-specific fast-lane for users who want precision. Surfaces the right questions for that event type.

### Mode 3 — Document Upload
Upload vendor quotes, venue brochures, or existing spreadsheets. Atlas extracts structured data and integrates it into the Event State.

### Mode 4 — Change Trigger
User describes what changed: *"Guest count is now 100."* Atlas diffs the Event State, generates an Impact Report, and proposes a Mitigation Plan.

### Mode 5 — WhatsApp Channel *(v1.5)*
Natural language planning through WhatsApp. Same engine, same Event State, zero new app to learn.

---

## Core Planning Flow

```
EVENT BRIEF RECEIVED
        │
        ▼
┌─────────────────────────────────────┐
│  INTENT AGENT                       │
│  NL → Event Spec (JSON)             │
│  Clarifying questions (max 3)       │
│  Smart defaults labeled as such     │
└─────────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────┐
│  PLAN GENERATOR                     │
│  Timeline with milestones           │
│  Vendor categories + priority order │
│  Budget allocation tree             │
└─────────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────┐
│  VENDOR MATCHER                     │
│  Ranked shortlist per category      │
│  Reliability score breakdown        │
│  Trade-off archetypes surfaced      │
└─────────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────┐
│  TRADE-OFF ENGINE                   │
│  Saver / Balanced / Premium cards   │
│  Budget ↔ quality ↔ convenience     │
│  Downstream budget impact shown     │
└─────────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────┐
│  COORDINATION HUB                   │
│  RFQ outreach → quote collection    │
│  Tasks, dependencies, reminders     │
│  Payment schedule tracking          │
└─────────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────┐
│  EXECUTION MODE (T-7 → Day-of)      │
│  Time-boxed run sheet               │
│  Live vendor check-in status        │
│  Escalation path for issues         │
└─────────────────────────────────────┘
```

---

## Explainability Layer

Every recommendation surfaces a **"Why Atlas suggests this"** panel. It is not a secondary toggle — it is the primary content.

| Element | What It Shows |
|---|---|
| **Reasoning trace** | How the budget, vibe, and date constraints led to this specific shortlist |
| **Assumption disclosure** | "Pricing estimated from Bangalore weekday averages — I'll re-cost when date is confirmed." |
| **Confidence signal** | LOW / MODERATE / HIGH — with the specific source of uncertainty named |
| **What would change this** | "If you move to a weekend, expect venue cost to increase 25–35%." |
| **Reliability score breakdown** | Top 3 factors contributing to a vendor's score, not just the number |

---

# 6. SYSTEM ARCHITECTURE

## High-Level Architecture

```
┌──────────────────────────────────────────────────────────────────────┐
│                         CLIENT LAYER                                 │
│     Web App │ Mobile App │ WhatsApp Channel │ Vendor Portal          │
└──────────────────────────┬───────────────────────────────────────────┘
                           │
┌──────────────────────────▼───────────────────────────────────────────┐
│                      ORCHESTRATION LAYER                             │
│   Session Manager │ Intent Router │ Event State Manager │ Output Form │
└──────────────────────────┬───────────────────────────────────────────┘
                           │
          ┌────────────────┼────────────────────┐
          │                │                    │
┌─────────▼──────┐  ┌──────▼─────────┐  ┌──────▼────────────┐
│  AGENT CLUSTER │  │  EVENT STATE   │  │  KNOWLEDGE LAYER  │
│                │  │  (Shared Core) │  │                   │
│ Intent Agent   │  │                │  │ Vendor DB         │
│ Vendor Agent   │  │ Event Spec     │  │ Pricing Models    │
│ Budget Agent   │  │ Task Graph     │  │ Reviews Aggregator│
│ Timeline Agent │  │ Vendor Map     │  │ Weather API       │
│ Risk Agent     │  │ Budget Tree    │  │ Calendar APIs     │
│ Comms Agent    │  │ Change Log     │  │ Web Fetcher       │
└────────────────┘  └────────────────┘  └───────────────────┘
          │                │                    │
┌─────────▼────────────────▼────────────────────▼──────────────────────┐
│                         FOUNDATION LAYER                             │
│         LLM (Primary Reasoning) │ Embeddings │ Fine-tuned Classifiers│
└──────────────────────────────────────────────────────────────────────┘
```

---

## Agent Cluster — Sub-Agent Specs

| Agent | Tools | Output |
|---|---|---|
| **Intent** | Schema validator, clarifying-Q generator, assumption engine | Event Spec JSON |
| **Vendor** | Vendor DB search, review aggregator, reliability scorer, web search | Ranked shortlist + reasoning narrative |
| **Budget** | Allocation model, scenario simulator, burn tracker | Budget tree + what-if alerts |
| **Timeline** | DAG builder, critical-path solver, calendar integration | Task list + milestone reminders |
| **Risk** | Confirmation tracker, weather API, deadline watcher, failure mode library | Risk feed + mitigation plans |
| **Comms** | Outreach templates, quote parser, contract summarizer | Vendor threads + extracted terms |

**Loop control:** Orchestrator uses a step limit with human-approval gates on all irreversible actions — payments, bookings, and mass vendor outreach require explicit user confirmation before execution.

---

## Event State — The Core Data Asset

```
EVENT STATE (Versioned, Durable, Single Source of Truth)
│
├── Event Spec
│   ├── Type, city, date window, guest count
│   ├── Budget ceiling + category allocation
│   ├── Vibe signals + must-haves + constraints
│   └── Assumptions log (labeled, user-reviewable)
│
├── Vendor Map
│   ├── Shortlisted vendors per category
│   ├── Outreach status + quote received
│   ├── Contract status + payment milestones
│   └── Reliability scores at time of booking
│
├── Task Graph (DAG)
│   ├── Milestones with deadlines
│   ├── Dependencies (A must complete before B)
│   ├── Critical path highlighted
│   └── Completion status per task
│
├── Budget Tree
│   ├── Total → Category → Vendor → Line item
│   ├── Allocated vs. committed vs. paid
│   └── Variance flags + what-if scenarios
│
└── Change Log
    ├── Every spec change timestamped
    ├── Impact diff per change
    └── Mitigation actions taken
```

**> Engineering Note:** Every write to Event State creates a delta, not a replacement. This means full rollback is possible to any prior state, and the Change Manager can diff any two versions to generate an Impact Report automatically.

---

## AI Stack

| Component | Technology Options | Notes |
|---|---|---|
| **Primary Reasoning** | Claude 3.5 / GPT-4o / Gemini 1.5 Pro | Multi-provider for redundancy |
| **Event Classification** | Fine-tuned small model (Mistral 7B) | Speed + cost for high-volume intake |
| **Embeddings** | text-embedding-3-large / Cohere | Vendor similarity + past event retrieval |
| **Vector Store** | Pinecone / pgvector | Semantic search across vendor DB |
| **Document Parsing** | LlamaParse / Unstructured.io | Quote PDFs, venue brochures |
| **Orchestration** | LangGraph / custom agent framework | Multi-agent coordination with state |
| **Vendor Data** | Crawled + KYC-verified + review-scraped | Proprietary moat — built over time |

---

## Privacy & Trust Architecture

```
DATA PRINCIPLES
├── Budget data: stored at category level, not linked to personal finance
├── Vendor communications: encrypted in transit and at rest
├── Event data: user-owned, exportable, fully deletable
├── Vendor reliability data: aggregate signals only — no individual user data
│   exposed to vendors
└── Review data: verified booking required to post — no unverified reviews
```

**> Business Note:** Vendor trust is a two-sided problem. Users need to trust the vendors Atlas recommends. Vendors need to trust that their score is fair and improvable. Both sides of this trust equation are engineered deliberately — the score methodology is public, the contributing factors are transparent, and vendors can dispute incorrect signals through a formal process.

---

# 7. THE PLANNING ENGINE

## How Atlas Thinks — Step by Step

### Step 1 — Event Classification

Every incoming brief is classified across five dimensions before any planning begins:

```
CLASSIFICATION DIMENSIONS

1. EVENT TYPE
   Wedding │ Birthday │ Corporate Offsite │ Baby Shower
   Anniversary │ Housewarming │ Festival Celebration │ Other

2. COMPLEXITY TIER
   ◆ Micro  (< 25 guests, < ₹50k)   → Streamlined flow
   ◆ Mid    (25–100 guests, ₹50k–₹5L) → Standard flow
   ◆ Large  (100–300 guests, ₹5L–₹25L) → Full agent suite
   ◆ Scale  (300+ guests, ₹25L+)    → Human handoff flagged

3. TIME HORIZON
   Urgent (< 2 weeks)  → Compressed planning mode
   Standard (2–8 weeks) → Normal flow
   Extended (> 8 weeks) → Full depth + proactive alerts

4. INFORMATION COMPLETENESS
   What % of decision-relevant data does Atlas have?
   Surfaced explicitly: "I can build a strong plan, but I'm
   missing your date and dietary preferences — here's how
   that affects confidence right now."

5. CHANGE SENSITIVITY
   First plan → baseline establishment
   Re-plan → diff against prior Event State
   Day-of → execution mode, no new planning
```

---

### Step 2 — Budget Architecture

Before matching vendors, the engine establishes a budget allocation model:

```
BUDGET TREE STRUCTURE

Total Budget (₹10L)
│
├── Venue + F&B           → 45–55%  (₹4.5L–₹5.5L)
├── Photography + Video   → 10–15%  (₹1L–₹1.5L)
├── Décor + Flowers       → 10–15%  (₹1L–₹1.5L)
├── Entertainment + Music →  5–8%   (₹50k–₹80k)
├── Invitations + Favors  →  3–5%   (₹30k–₹50k)
├── Logistics + Transport →  3–5%   (₹30k–₹50k)
└── Buffer                → 10–15%  (₹1L–₹1.5L)

ALLOCATION RULES:
  ◆ Buffer is locked — not available for reallocation until
    all vendors are confirmed
  ◆ Overruns in one category surface a rebalancing prompt,
    never a silent violation
  ◆ Category estimates labeled: Verified / Estimated / Assumed
```

---

### Step 3 — Vendor Scoring

Every vendor in the database is scored on a Reliability Index (0–100):

```
RELIABILITY INDEX — COMPOSITE SCORE

┌────────────────────────────────────┬────────┬──────────────────────┐
│ Signal                             │ Weight │ Source               │
├────────────────────────────────────┼────────┼──────────────────────┤
│ Verified past bookings (platform)  │  25%   │ Platform history      │
│ Contract honor rate (no no-shows)  │  20%   │ Platform history      │
│ Review sentiment + recency         │  20%   │ Aggregated reviews    │
│ Quote response time                │  15%   │ Platform telemetry    │
│ Document verification (GST, KYC)   │  10%   │ Onboarding KYC       │
│ Price consistency vs. quoted       │  10%   │ Past invoices         │
└────────────────────────────────────┴────────┴──────────────────────┘

COLD-START HANDLING:
  New vendors receive a "Provisional" badge, lower default rank,
  and Atlas surfaces this explicitly to users.
  Score improves with each verified transaction.
```

---

### Step 4 — Trade-Off Engine

For every vendor category, Atlas presents three archetypes — not a ranked list:

```
TRADE-OFF ARCHETYPES (Example: Photography for ₹25k allocation)

┌────────────┬──────────┬──────────┬─────────────┬──────────────┐
│ Archetype  │ Budget   │ Quality  │ Convenience │ Atlas Pick   │
├────────────┼──────────┼──────────┼─────────────┼──────────────┤
│ Saver      │ ₹18k     │ 7/10     │ 6/10        │ Budget < 80% │
│ Balanced ⭐│ ₹26k     │ 8.5/10   │ 8/10        │ Default      │
│ Premium    │ ₹42k     │ 9.5/10   │ 9/10        │ Tight sched. │
└────────────┴──────────┴──────────┴─────────────┴──────────────┘

Each card shows:
  → What you gain
  → What you give up
  → Downstream budget impact if selected
  → Why Atlas is recommending the default
```

**> Product Note:** The Trade-Off Engine is the primary engagement hook. Users who see this format report that it removes decision fatigue by collapsing an unlimited option space into three meaningful choices with visible reasoning.

---

### Step 5 — Change Management

```
CHANGE MANAGER FLOW

User: "Move the date to December 15"
           │
           ▼
Atlas diffs Event State v_current vs. v_proposed
           │
           ▼
IMPACT REPORT generated:
  ├── 6 vendors to re-confirm availability
  ├── 2 likely conflicts (photographer, tent vendor)
  ├── ₹40k deposit at risk if venue doesn't flex
  └── Critical path recalculated — 3 tasks now overdue
           │
           ▼
MITIGATION PLAN proposed:
  ├── Parallel outreach to all 6 vendors (auto-drafted)
  ├── Fallback vendors pre-loaded for 2 conflicts
  └── Payment at-risk flagged for user decision
           │
           ▼
User approves → Comms Agent executes
```

---

### Step 6 — Risk Radar

Proactive risk monitoring — Atlas surfaces risks before they become problems:

| Risk | Detection Method | Mitigation |
|---|---|---|
| Vendor unconfirmed 14 days out | Confirmation tracker | Auto-nudge → escalate → fallback shortlist |
| Weather risk for outdoor event | Weather API (10-day) | Tent vendor pre-quote prepared |
| Payment milestone missed | Schedule monitor | Reminder + 1-tap pay |
| Critical-path task slipping | DAG recompute | Re-sequence + user alert |
| Budget burn exceeding allocation | Real-time tracking | Category rebalancing prompt |
| Guest count change | Change Manager trigger | Full impact diff surfaced immediately |

---

# 8. DESIGN SYSTEM PHILOSOPHY

## Core Interface Philosophy: Confident Calm

Atlas's visual and interaction design is built around a single concept: **structured confidence**. The interface should feel like a well-organized command center, not an exciting consumer app.

> Design goal: When the user closes Atlas, they feel **in control** — not more anxious than when they opened it.

## Design Principles

| Principle | Implementation |
|---|---|
| **Always answer "what next?"** | Every screen surfaces the most important action — never leaves user in an open state |
| **Reasoning is primary content** | The "why" behind every recommendation is visible by default, not hidden behind a toggle |
| **Progressive complexity** | Show the summary first. Depth is one tap away, never forced |
| **Never fabricate** | Missing data is labeled as an estimate/assumption, always. No silent gaps |
| **Emotional safety** | Copy is direct and warm — no alarm, no judgment, no pressure |

---

## Layout Concepts

### Desktop — Two-Panel Layout

```
┌───────────────────────┬──────────────────────────────────────────┐
│   CHAT COMPOSER       │         LIVE EVENT WORKSPACE             │
│                       │                                          │
│  Persistent           │  ┌─── TABS ─────────────────────────┐   │
│  conversation         │  │ Plan │ Vendors │ Budget │ Timeline│   │
│  with Atlas           │  └─────────────────────────────────┘    │
│                       │                                          │
│  "Guest count is      │  BUDGET OVERVIEW                         │
│  now 60, not 40."     │  ──────────────────────────────────      │
│                       │  Total: ₹10L  Committed: ₹6.2L          │
│  ──────────────       │  Remaining: ₹3.8L  Buffer: ₹1L          │
│                       │                                          │
│  [Impact Report]      │  VENDOR STATUS (per category)            │
│  • Venue: ✅ fits     │  ──────────────────────────────────      │
│  • Catering: +₹16k   │  Venue       ████████░░  Confirmed       │
│  • New total: ₹1.68L │  Catering    █████░░░░░  Quote received  │
│                       │  Photography ██░░░░░░░░  Shortlisted     │
│  Two options to       │  Décor       ░░░░░░░░░░  Not started     │
│  absorb...            │                                          │
│                       │  NEXT ACTION                             │
│  [Reply]              │  → Confirm catering quote by Friday      │
└───────────────────────┴──────────────────────────────────────────┘
```

### Mobile — Conversation-First, Workspace on Swipe

```
┌────────────────────────────┐
│  ATLAS                     │
│  ──────────────────────    │
│                            │
│  "Here's your impact       │
│  report for +20 guests:"   │
│                            │
│  ┌────────────────────┐    │
│  │ VENUE: ✅ FITS     │    │
│  │ Cap: 75 → OK       │    │
│  └────────────────────┘    │
│                            │
│  ┌────────────────────┐    │
│  │ ⚠️ CATERING: +₹16k │    │
│  │ ₹800/head × 20     │    │
│  └────────────────────┘    │
│                            │
│  New total: ₹1.68L         │
│  ₹18k over budget          │
│                            │
│  HOW TO ABSORB ▼           │
│  ──────────────────────    │
│  A) Downgrade photographer │
│  B) Raise budget by ₹18k   │
│                            │
│  [ Which do you prefer? ]  │
└────────────────────────────┘
```

---

## Vendor Card Design

```
┌──────────────────────────────────────────────────────┐
│  STUDIO B — Wedding Photography                      │
│  ────────────────────────────────────────────────    │
│  Reliability  ████████████░░  91/100                 │
│                                                      │
│  Top factors:                                        │
│  ✓ 12 verified bookings in category                  │
│  ✓ 0 no-shows in platform history                    │
│  ✓ Avg response time: 3 hours                        │
│                                                      │
│  Quote: ₹26,000  │  Delivery: 7 days                 │
│                                                      │
│  Last 3 reviews:                                     │
│  ★★★★★ "Arrived 30 min early, handled rain flawlessly"│
│  ★★★★☆ "Great candid shots, slight delay in delivery" │
│  ★★★★★ "Second time booking — won't use anyone else"  │
│                                                      │
│  ⭐ ATLAS RECOMMENDATION — Balanced pick for your     │
│  ₹25k allocation with highest reliability score      │
│                                                      │
│  [Shortlist]  [Request Quote]  [See Full Profile]    │
└──────────────────────────────────────────────────────┘
```

---

# 9. FEATURE BREAKDOWN

## MVP — What You Ship to Validate the Core

| Feature | User Value | Business Value | Complexity |
|---|---|---|---|
| Freeform event intake + Intent Agent | Zero-friction brief capture | Broad top-of-funnel | Low |
| Plan Generator (1 city, 1 event type) | Instant structured plan | Core value delivery | Medium |
| Vendor Matcher (seeded DB, ~50 vendors) | Shortlist with reasoning | Trust and engagement hook | Medium |
| Reliability Score v1 (reviews + KYC) | Vendor trust signal | Proprietary moat seed | High |
| Budget Engine + Trade-off cards | Budget clarity + decision framework | Primary retention driver | High |
| Coordination Hub (tasks, reminders) | Never forget anything | Habit formation | Medium |
| Change Manager (impact diff + approval) | Re-planning made instant | Unique differentiator | High |
| Explainability panel on all recommendations | Trust through transparency | Reduces churn from bad outcomes | Medium |
| Conversational UI + Event Workspace | Unified planning experience | Platform foundation | High |

**MVP Success Criterion:** A real user plans and executes a real birthday end-to-end with Atlas, with NPS ≥ 50 and zero vendor coordination handled outside the platform.

---

## V1 — Building the Moat

| Feature | User Value | Business Value | Complexity |
|---|---|---|---|
| Weddings + 3 cities | Largest TAM event type | Revenue step-change | High |
| 500+ vendor DB | Meaningful shortlisting depth | Marketplace foundation | Very High |
| In-app payments + contract e-sign | End-to-end in one place | Take-rate on GMV | High |
| Vendor-side portal (quotes, calendar) | Vendor efficiency | Two-sided platform begins | Very High |
| Auto-quote requests (RFQ) | Saves hours of outreach | Increases platform GMV | High |
| Risk Radar v2 (weather, confirmation tracker) | Proactive risk surfacing | Reduces no-show rate | Medium |
| 30-day post-event follow-up | Feedback + future event seeding | Data flywheel | Low |

---

## V2 — Platform Expansion

| Feature | User Value | Complexity |
|---|---|---|
| Corporate events module | Repeatable, budget-accountable planning | High |
| WhatsApp channel integration | Zero new app for users | High |
| Multi-event dashboard | Power user and EA use case | Medium |
| Recurring event templates | Skip briefing for repeat events | Medium |
| Voice intake | In-store, in-call, in-moment | High |
| Regional language support | India Tier 2/3 expansion | Very High |
| Day-of vendor app | Vendor check-ins + issue escalation | Very High |

---

## Future Moonshots

| Feature | Vision |
|---|---|
| **Marketplace economics** | Vendors bid for priority placement; Atlas guarantees no commercial bias in ranking — placement is separate from recommendation |
| **Outcome prediction calibration** | Track actual vs. predicted budget and vendor performance to publicly report Atlas accuracy by event type |
| **Family / group planning mode** | Shared event workspace for couples or families with individual preference layers surfaced and reconciled |
| **API layer** | Atlas's planning engine embedded in hospitality platforms, hotel concierge systems, and corporate travel tools |
| **Community benchmarks** | Opt-in: "Here's how events like yours were budgeted by people in your city" |
| **Pre-mortem generator** | "Imagine the event went badly — what happened? Here are the three most likely failure modes for your specific plan." |

---

# 10. MONETIZATION STRATEGY

## Pricing Architecture

```
FREE TIER
├── Up to 2 events/year
├── Plan Generator + basic vendor shortlist
├── Budget overview (no burn tracking)
└── Purpose: acquisition, product-led growth

STARTER — ₹999/event or ₹4,999/year
├── Unlimited events
├── Full vendor shortlisting + reliability scores
├── Budget Engine + Trade-off cards
├── Coordination Hub (tasks, reminders)
├── Change Manager (impact diff)
└── Purpose: primary consumer revenue driver

PRO — ₹9,999/year
├── Everything in Starter
├── Vendor outreach + RFQ automation
├── Contract storage + payment tracking
├── Risk Radar + day-of run sheet
├── Priority vendor database access (500+)
└── Purpose: high-frequency planners, milestone events

TEAM — ₹24,999/year (up to 5 users)
├── Shared event workspace
├── Multi-event dashboard
├── Vendor address book with reliability history
├── Recurring templates
└── Purpose: EAs, ops managers, culture teams

ENTERPRISE — Custom
├── API access to planning engine
├── White-label options for hospitality platforms
├── Custom vendor network integration
├── SSO, audit logs, compliance
└── Purpose: corporate events, hotel concierge, HR platforms
```

**Take-rate on vendor bookings:** 8–12% on GMV transacted through the platform (separate from subscription revenue).

---

## Monetization Risks and Mitigations

| Risk | Mitigation |
|---|---|
| Users use Atlas to plan, then book vendors directly | Gate RFQ automation, contract storage, and payment tracking behind paid tiers |
| Vendor reliability score feels unfair to new vendors | Public score methodology; formal dispute process; "Provisional" badge with clear upgrade path |
| Take-rate reduces vendor participation | Frame as customer acquisition cost — vendors only pay when they win a booking |
| Enterprise clients want to own the AI layer | Partner model; provide planning API they embed — don't compete with platforms who can distribute at scale |

**> Business Note:** Atlas's ethical constraint is its business constraint. The moment a user suspects a vendor recommendation is commercially influenced, trust collapses. Reliability score ranking is never for sale. Promoted vendor slots (if introduced) are visually distinct and clearly labeled — they appear after the scored shortlist, never within it.

---

# 11. GO-TO-MARKET STRATEGY

## Positioning

> **Atlas is not an event marketplace. It is your event planning partner.**

The positioning deliberately avoids "AI" as the lead message — because the differentiator is not the technology, it is the **live event model**, the **vendor trust layer**, and the **instant re-planning** when things change.

**Messaging hierarchy:**
1. **For overwhelmed planners:** "Go from 'I have no idea where to start' to a full plan in one conversation."
2. **For skeptical researchers:** "Every recommendation, explained. No black boxes, no sponsored results."
3. **For experienced planners:** "What used to take a spreadsheet and 50 phone calls, now takes a message."

---

## Launch Strategy

**Phase 1 — Waitlist + Content**
- Publish the planning framework publicly: "The 7 reasons events go over budget — and how to prevent each one"
- Behind-the-scenes content on how vendor reliability scoring works — intellectual authority before product authority
- Target 5,000 waitlist signups before closed beta

**Phase 2 — Closed Beta**
- 200 users across 3 personas: First-time wedding planners, Corporate EAs, Milestone birthday hosts
- 1 city (Bangalore), 1 event type (birthdays), ~50 seeded vendors
- NPS target: ≥ 50 before expanding to weddings and additional cities

**Phase 3 — Public Launch**
- Anchor around a real, publicly-documented event planned entirely through Atlas
- Partnership with wedding planning communities (Facebook groups, Reddit communities, YouTube channels)
- Referral mechanic: "Share your Atlas event plan" — generates branded content that converts

---

## Growth Loops

```
CORE VIRAL LOOP

User gets a plan they're proud of
        │
        ▼
User shares the vendor shortlist or budget breakdown
with family member or co-planner
        │
        ▼
That person sees the reasoning quality and asks "what tool is this?"
        │
        ▼
New user signs up to plan their own event
        │
        ▼
Loop repeats — and Atlas now has two related event records
that share vendor overlap
```

```
VENDOR REFERRAL LOOP

Vendor gets a booking through Atlas
        │
        ▼
Vendor completes the job, builds reliability score
        │
        ▼
Vendor refers other vendors in their network to join the platform
        │
        ▼
Vendor DB grows; shortlist quality improves; user conversion increases
        │
        ▼
Loop repeats
```

---

## Retention Loops

| Loop | Mechanism |
|---|---|
| **Event State as memory** | Your entire event history, vendor relationships, and budget patterns are in Atlas — leaving means starting from zero next time |
| **Life stage sequencing** | Birthday → Engagement → Wedding → Baby Shower → Child's Birthday — Atlas knows your history for every next event |
| **Vendor relationship continuity** | Vendors you've worked with are saved, scored, and pre-loaded for your next event |
| **Post-event follow-up** | 30-day check-in closes the feedback loop and plants the seed for the next event |

---

# 12. COMPETITIVE ANALYSIS

## The Landscape

| Competitor | What They Do | Why Atlas Is Different |
|---|---|---|
| **WeddingWire / WedMeGood** | Vendor discovery + reviews | No plan generation, no budget engine, no coordination, no change management |
| **JustDial / Sulekha** | Local vendor listings | No event context, no reliability scoring, no planning layer |
| **ChatGPT / Claude** | General-purpose conversation | No vendor database, no Event State, no live coordination, no memory |
| **Zola** | US wedding planning + registry | No AI planning, no India market, no dependency tracking |
| **Spreadsheets** | DIY coordination | No intelligence, no live updates, breaks on every change |
| **Human event planners** | Full-service coordination | 10–15% of budget fee, unavailable for small events, opaque vendor selection |
| **Canva / Notion templates** | Static checklists and trackers | No intelligence, no vendor data, no change management |

## Atlas's Defensible Differences

```
WHAT NO ONE ELSE HAS — ALL AT ONCE

1. A live Event State that cascades every change automatically
2. A vendor reliability score built from verified transaction data
3. A trade-off engine that collapses option overload into 3 cards
4. A change manager that re-plans instantly with full impact analysis
5. An explainability layer — every recommendation shows its reasoning
6. A closed feedback loop from post-event outcomes to future recommendations
```

The critical insight: **Atlas's competitors are tools that can be used for event planning. Atlas is a tool built for event planning.** That specificity is the moat — and it compounds with every event planned on the platform.

---

# 13. RISK ANALYSIS

## Risk Register

### Vendor Data Quality

| Risk | Severity | Likelihood |
|---|---|---|
| Vendor database is too sparse in MVP to generate meaningful shortlists | High | High |

**Mitigation:**
- Seed MVP with 50 manually onboarded, KYC-verified vendors in one city, one event type
- Supplement sparse categories with clearly labeled estimates from category averages
- "Atlas is still learning this category — here are 2 verified vendors and 1 estimated option" is an acceptable MVP output
- Never fabricate vendor availability, pricing, or reliability signals

---

### Hallucination and Factual Errors

| Risk | Severity | Likelihood |
|---|---|---|
| System states incorrect vendor pricing, availability, or capabilities | High | Medium |

**Mitigation:**
- Source quality labels on all factual claims: Verified / Estimated / Assumed
- RAG for all vendor facts — never rely on model memory alone
- Explicit "I don't have verified pricing for this vendor — this is a category estimate" when data is missing
- User correction mechanism for stated facts; corrections update the vendor record

---

### Vendor No-Shows Post-Booking

| Risk | Severity | Likelihood |
|---|---|---|
| A vendor Atlas recommended and user booked through the platform fails to show up | Critical | Low-Medium |

**Mitigation:**
- Reliability score weighted heavily on contract honor rate (20% of score)
- Confirmation tracker triggers escalation 14 days, 7 days, and 48 hours before event
- Fallback vendor shortlist pre-loaded for every booked category
- Platform policy: vendors with no-show history receive score penalty + mandatory review

---

### Budget Overrun Despite Atlas

| Risk | Severity | Likelihood |
|---|---|---|
| User follows Atlas recommendations and still exceeds budget significantly | High | Medium |

**Mitigation:**
- Buffer is locked and labeled throughout — users cannot allocate it without a confirmation prompt
- Every quote received updates the burn tracker in real time
- When total committed spend crosses 90% of budget, Atlas surfaces an alert unprompted
- All pricing estimates are labeled with their confidence level — never presented as exact

---

### Liability for Planning Advice

| Risk | Severity | Likelihood |
|---|---|---|
| User claims Atlas caused a financial loss through a bad recommendation | High | Low |

**Mitigation:**
- Recommendations framed as structured suggestions, not guarantees — language engineered carefully
- Confidence levels explicit on every recommendation
- Platform T&Cs clearly scoped — Atlas is a planning assistant, not a booking guarantee service
- Post-event dispute resolution process for bookings transacted through the platform

---

### Vendor Gaming the Reliability Score

| Risk | Severity | Likelihood |
|---|---|---|
| Vendors attempt to inflate their reliability score through fake bookings or reviews | High | Medium |

**Mitigation:**
- Reviews require a verified booking on the platform before they can be posted
- Booking data cross-referenced with payment records — no payment, no booking credit
- Anomaly detection on score signals (sudden spike in reviews, unusual response time patterns)
- Human review queue for vendors whose score changes more than 15 points in 30 days

---

### Over-Reliance Creating Fragility

| Risk | Severity | Likelihood |
|---|---|---|
| Users offload so much planning to Atlas that they cannot advocate for themselves when dealing with vendors directly | Medium | Low |

**Mitigation:**
- Every recommendation includes the reasoning — user learns the framework, not just the answer
- Contract summaries highlight the key terms the user should verify and confirm personally
- Day-of run sheet designed so user can execute it without Atlas if needed — not a dependency

---

# 14. SUCCESS METRICS

## North Star Metric

> **Events Successfully Executed via Atlas / Month**

This captures both engagement (active use) and product success (events completed, not just plans started).

---

## Metric Framework

### Activation
| Metric | Target (Month 6) |
|---|---|
| Waitlist signups | 5,000 |
| Beta users | 200 |
| % users reaching first complete plan | > 70% |
| % plans with at least 1 vendor shortlisted | > 60% |

### Engagement
| Metric | Target |
|---|---|
| Avg decisions made in-app per event | ≥ 8 |
| % events with Change Manager triggered | > 40% (indicates real use, not toy use) |
| Coordination Hub task completion rate | > 65% |

### Trust
| Metric | Target |
|---|---|
| Recommendation acceptance rate | > 55% |
| "Atlas reasoning was clear" rating | ≥ 4.3/5 |
| NPS (post-event) | ≥ 50 |
| Vendor reliability score — "felt accurate" rating | ≥ 4.0/5 |

### Outcome Quality
| Metric | Target |
|---|---|
| % events completed under budget | ≥ 70% |
| Vendor no-show rate (platform bookings) | < 2% |
| % users who return for a second event | > 35% within 12 months |

### Business
| Metric | Target (Month 12) |
|---|---|
| Free to Starter conversion | > 10% within 60 days |
| Monthly churn (Starter) | < 5% |
| GMV transacted through platform | ₹1Cr+ |
| Take-rate blended revenue | 8–12% of GMV |

### AI Quality (Internal Evaluation)
| Metric | Target |
|---|---|
| Plan completeness vs. expert rubric | > 90% |
| Reasoning faithfulness (why matches ranking) | > 85% |
| Change-impact accuracy (golden test set, 50 scenarios) | > 90% |
| Hallucination rate on vendor facts | < 0.5% |

---

# 15. IMPLEMENTATION ROADMAP

## Phase 0 — Foundation (Months 1–2)

**Goal:** Core planning engine works reliably for 1 event type, 1 city.

| Workstream | Milestones |
|---|---|
| **Engineering** | LLM orchestration layer; Intent Agent + Plan Generator; Event State schema; Budget Engine v1 |
| **Data** | 50 vendors manually onboarded (Bangalore, birthdays); KYC verification; reliability score v1 |
| **Design** | Event Workspace layout; Trade-off card component; Explainability panel; mobile + desktop |
| **Product** | Decision framework documented; quality rubric defined; test suite of 50 annotated event briefs |
| **Hiring** | ML Engineer, Full-Stack Engineer, Product Designer, Vendor Partnerships Lead |

---

## Phase 1 — Alpha (Months 3–4)

**Goal:** 100 internal users; real events planned and executed; recommendation quality validated.

| Workstream | Milestones |
|---|---|
| **Engineering** | Change Manager (diff + impact report); Coordination Hub (tasks, reminders); Vendor reliability scoring pipeline |
| **Data** | 100+ vendors; review aggregation pipeline; quote parsing from PDF uploads |
| **Design** | Vendor card design system; Budget burn visualization; Change impact UI |
| **Product** | NPS baseline established; qualitative interviews (10 users/week); plan quality scoring |
| **Hiring** | Data Engineer, UX Researcher |

---

## Phase 2 — Beta (Months 5–7)

**Goal:** 500 external beta users; Starter tier validated; at least 10 events fully executed through the platform.

| Workstream | Milestones |
|---|---|
| **Engineering** | Weddings event type; 3 cities (Bangalore, Mumbai, Delhi); Risk Radar v1; RFQ outreach automation |
| **Data** | 300+ vendors across 3 cities; response time tracking; price consistency monitoring |
| **Design** | Day-of run sheet; mobile app v1; WhatsApp integration scoped |
| **Product** | Day-30 retention > 25%; recommendation acceptance > 55%; NPS > 50 |
| **Business** | Pricing model validated; first take-rate transactions recorded |

---

## Phase 3 — Public Launch (Months 8–10)

**Goal:** Public launch; 1,000 paid users; ₹25L GMV transacted.

| Workstream | Milestones |
|---|---|
| **Engineering** | In-app payments + contract e-sign; vendor portal v1; performance hardening; security audit |
| **Marketing** | Content program live; wedding community partnerships; anchor event case study published |
| **Product** | Full wedding flow live; corporate offsite module scoped; Risk Radar v2 (weather integration) |
| **Business** | Team plan launched; first enterprise conversation initiated; vendor referral program live |

---

## Phase 4 — Scale (Months 11–18)

**Goal:** 10,000 paid users; ₹5Cr GMV; 1,000+ vendor network; Series A preparation.

| Workstream | Milestones |
|---|---|
| **Engineering** | WhatsApp channel live; multi-event dashboard; vendor reputation API; regional language support (Hindi, Tamil, Telugu) |
| **Product** | Corporate events module live; day-of vendor app v1; community benchmarking (opt-in) |
| **Business** | First enterprise contract signed; marketplace take-rate optimized; vendor NPS program established |
| **Hiring** | Head of Growth, Enterprise Sales Lead, Vendor Partnerships Manager, 3× Engineering |

---

# 16. FINAL PRODUCT THESIS

## Why This Matters

Every meaningful event in a person's life — the wedding, the retirement party, the birthday that marks a decade, the farewell that closes a chapter — is an act of love expressed through logistics. The flowers have to arrive before the guests. The caterer has to know about the nut allergy. The photographer has to be at the venue before the couple walks in.

These are not small things. They are the difference between a memory and a mistake.

And yet — despite the fact that events are how we mark the moments that define our lives — we have built almost no infrastructure to help people plan them well. We have listing sites without coordination. We have spreadsheets without intelligence. We have WhatsApp threads without structure. We have human planners without accessibility.

The person planning their child's first birthday, their parents' 40th anniversary, or their best friend's bachelorette is mostly alone — Googling at midnight, texting vendors who take three days to respond, hoping they haven't forgotten something important.

## Why Now

This has always been true. What has changed is that the tools to fix it now exist.

A system that genuinely understands your event — your budget, your vendors, your dependencies, your timeline, your tolerance for risk — and can recompute the entire plan the moment anything changes is no longer science fiction. It is an engineering and product challenge. A hard one. But a solvable one.

## Why Atlas

The difference between Atlas and everything that has come before is not the AI. It is the **specificity of purpose** and the **live event model** that makes it real.

Every design decision in this document exists in service of one thing: turning the most overwhelming planning problem most people ever face into a confident, joyful experience.

Not a better listing site. Not a smarter spreadsheet. Not a chatbot that forgets the conversation the moment you close the tab.

A planning partner. One that holds your entire event in its memory. That cascades every change across every vendor, every budget line, every task. That tells you what you've missed before it becomes a problem. That shows you exactly why it's recommending what it's recommending — and what it would take to change its mind.

## The Long Bet

In ten years, no one will plan a significant event the way they plan it today — with browser tabs, spreadsheet rows, and 50 unanswered WhatsApp messages.

They will open Atlas, describe what they want, and watch a plan take shape. They will track vendors, budgets, and dependencies in one place. They will re-plan in minutes when something changes. And on the day of the event, they will walk in knowing that everything is in place — because Atlas has been watching every piece of it for months.

That is the world Atlas is built for.

And the decision to build it — we believe — is one of the clearest we could make.

---

*Built for everyone who has ever tried to make a moment perfect — and ran out of time before they ran out of love.*
*Atlas — From Chaotic Planning to Confident Execution.*

---
> **Document Status:** Living specification. Updated as product evolves.
> **Owner:** Het Doshi

