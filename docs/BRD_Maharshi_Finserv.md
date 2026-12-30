# Business Requirements Document (BRD)
**Project:** Maharshi Finserv Digital Advisory & Partner Lead Portal (`maharshifinserv.com`)  
**Role:** Freelance Business & Web Analyst  
**Location:** Vadodara, Gujarat, India  

---

## 1. Business Overview & Problem Statement
**Maharshi Finserv** is a financial advisory practice offering Life Insurance, Health Insurance, Car Insurance, Mutual Funds, Home Loans, and Fixed Deposits. Prior to this engagement, client acquisition relied primarily on offline referrals and phone inquiries, resulting in:
* No structured digital intake for multi-product advisory inquiries.
* Manual follow-up delays without categorized lead routing.
* Absence of a digital partner onboarding workflow or local search discovery presence.

## 2. Project Objectives & Success KPIs
* **Objective 1:** Launch a commercial advisory portal categorizing core insurance, investment, and loan offerings.
* **Objective 2:** Capture qualified client consultations via structured lead forms and direct WhatsApp triggers with automated webhook and email notification routing.
* **Objective 3:** Enable partner acquisition (*Become a Partner*) and authenticated partner/admin portal access (*Login*).
* **Success KPIs:** Visitor-to-Consultation Conversion Rate (%), Partner Onboarding Inquiries, and Google Analytics Session Engagement.

## 3. Stakeholder & User Personas
1. **Retail Advisory Client (Primary User):** Seeks trusted guidance in Vadodara on insurance coverage, mutual fund investments, or loan options; requires clear service breakdowns and low-friction contact options (*Get Free Consultation*, *Speak to an Expert*, *WhatsApp Now*).
2. **Channel Partner / Referral Agent:** Submits partner registration details via *Become a Partner* and accesses the partner portal via *Login* to collaborate on client referrals.
3. **Firm Founder / Admin:** Receives structured lead notifications via automated webhooks and email, and monitors portal traffic and inquiry performance.

## 4. Functional Requirements

| Req ID | Module | Requirement Description | Priority |
| :--- | :--- | :--- | :--- |
| **FR-01** | Product Architecture | Structured navigation across **Insurance** (Life, Health, Car), **Investments** (Mutual Funds, Fixed Deposits), and **Loans** (Home Loan). | High |
| **FR-02** | Lead Capture Funnel | Multi-touch conversion triggers (*Get Free Consultation*, *Speak to an Expert*, *WhatsApp Now*) capturing client name, contact details, and product interest. | High |
| **FR-03** | Automated Lead Routing | Automated webhook and email notification routing delivering instant structured lead details to the advisory team upon form submission. | High |
| **FR-04** | Partner Portal Workflow | Dedicated *Become a Partner* onboarding workflow and *Login* entry point separated from retail customer CTAs. | Medium |
| **FR-05** | Local Discovery & Analytics | Google Business Profile integration and Google Analytics tracking for visitor acquisition, page engagement, and CTA interactions. | High |

## 5. Non-Functional Requirements
* **Responsive Performance:** Mobile-first rendering for local mobile search traffic.
* **Trust & Clarity:** Clear display of Vadodara regional presence, product categories, and direct consultation pathways.
