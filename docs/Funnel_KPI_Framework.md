# Business Requirements & Conversion Funnel KPI Framework
**Client Portals:** Maharshi Finserv (`maharshifinserv.com`) & Shreemaa Investment (`shreemaainvestment.com`)  
**Role:** Freelance Web & Business Analyst  

---

## 1. Executive Summary & Business Objectives
Prior to digital transformation, both financial advisory practices relied on offline word-of-mouth referrals and unstructured phone/WhatsApp inquiries. The business objectives for both engagements were:
1. **Digitize Client Acquisition:** Capture high-intent retail investors and insurance policyholders through structured, self-service web journeys.
2. **Eliminate Inquiry Friction:** Provide interactive pre-consultation tools (SIP/Lumpsum calculators and dedicated claim-resolution pathways) so visitors self-qualify before contacting an advisor.
3. **Establish Funnel Visibility:** Instrument **Google Analytics** across both portals to track acquisition sources, user engagement depth, and lead-form conversion rates.

---

## 2. Stakeholder Requirements Summary (BRD)

| Requirement ID | Portal | Business Requirement | Functional Implementation |
| :--- | :--- | :--- | :--- |
| **BR-01** | Maharshi Finserv | Capture multi-product advisory leads (Life/Health/Motor Insurance, Mutual Funds, Loans) | Categorized service architecture with direct *"Get Free Consultation"* and *"Speak to an Expert"* CTAs |
| **BR-02** | Maharshi Finserv | Support partner onboarding and local discovery | Dedicated *"Become a Partner"* workflow, Partner Login gateway, and Google Business Profile verification |
| **BR-03** | Shreemaa Investment | Increase visitor engagement prior to consultation booking | Interactive **Lumpsum & SIP Return Calculators** embedded directly on the landing journey |
| **BR-04** | Shreemaa Investment | Streamline specialized insurance claim-resolution referrals | Standalone *"Add New Lead"* pathway connecting policyholders to claim-support workflows |
| **BR-05** | Both Portals | Measure visitor drop-off and inquiry conversion performance | Google Analytics pageview, engagement, and outbound/form-submit event instrumentation |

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
   Financial Calculators (Lumpsum / SIP) OR Claim-Resolution / Partner Pathways
                              │
                              ▼
[Stage 4: Conversion Action (Lead Capture)]
   Consultation Form Submission / WhatsApp Direct Initiation / Partner Lead Submission
