# Business Requirements & Conversion Funnel KPI Framework
**Client Portals:** Maharshi Finserv (`maharshifinserv.com`) & Shreemaa Investment (`shreemaainvestment.com`)  
**Role:** Freelance Web & Business Analyst  

---

## 1. Executive Summary & Business Objectives
Prior to digital transformation, both financial advisory practices relied on offline word-of-mouth referrals and unstructured phone/WhatsApp inquiries. The business objectives for both engagements were:
1. **Digitize Client Acquisition:** Capture high-intent retail investors and insurance policyholders through structured, self-service web journeys.
2. **Eliminate Inquiry Friction:** Provide interactive pre-consultation tools (Lumpsum/SIP calculators and categorized product menus) so visitors self-qualify before contacting an advisor.
3. **Establish Funnel Visibility:** Instrument **Google Analytics** across both portals to track acquisition sources, user engagement depth, and inquiry conversion actions.

---

## 2. Stakeholder Requirements Summary (BRD)

| Requirement ID | Portal | Business Requirement | Functional Implementation |
| :--- | :--- | :--- | :--- |
| **BR-01** | Maharshi Finserv | Capture multi-product advisory leads (Life/Health/Car Insurance, Mutual Funds, Loans, Fixed Deposits) | Categorized service architecture with direct *Get Free Consultation* and *Speak to an Expert* CTAs |
| **BR-02** | Maharshi Finserv | Support partner onboarding and local discovery | Dedicated *Become a Partner* workflow, *Login* gateway, and Google Business Profile verification |
| **BR-03** | Shreemaa Investment | Increase visitor engagement prior to consultation booking | Interactive **Lumpsum & Financial Return Calculators** (*Try Free Calculators*) embedded directly on the landing journey |
| **BR-04** | Shreemaa Investment | Streamline specialized insurance claim-resolution inquiries | Dedicated insurance claim-resolution inquiry pathway connecting policyholders to advisor follow-up |
| **BR-05** | Both Portals | Measure visitor drop-off and inquiry conversion performance | Google Analytics pageview, session engagement, scroll depth, and outbound/form interaction tracking |

---

## 3. End-to-End Conversion Funnel Architecture

```text
[Stage 1: Acquisition]
   Organic Search / Google Business Profile / Direct Referral
                              │
                              ▼
[Stage 2: Landing & Service Discovery]
   Hero Value Proposition ──► Service Category Selection (Insurance / Mutual Funds / Loans)
                              │
                              ▼
[Stage 3: Interactive Evaluation (Intent Signal)]
   Financial Calculators (Lumpsum / SIP) OR Partner / Claim-Resolution Pathways
                              │
                              ▼
[Stage 4: Conversion Action (Lead Capture)]
   Consultation Form Submission / WhatsApp Direct Initiation / Appointment Booking
