# clearauth-prior-auth
Designed/prototyped PA web portal connecting providers/payers: submission, review, approval/denial, real-time status.
ClearAuth — Project Brief
FHIR-Based Prior Authorization Portal
Prepared by: Mohamed Jawad Chingi
Date: October 2026
Version: 1.0
Executive Summary
ClearAuth is a HIPAA-compliant, FHIR R4-based Prior Authorization (PA) workflow
platform that enables healthcare providers to submit, track, and manage prior
authorization requests digitally — eliminating fax-based, manual PA processes that cost
the US healthcare system over $13 billion annually.
ClearAuth does not store patient PHI. It uses a FHIR-passthrough architecture, pulling
data in real time from provider EHR systems (Epic, Cerner, Athena) and routing PA
requests to payers — fully compliant with CMS mandates requiring payers to support
electronic PA via FHIR APIs by 2026.
Problem Statement
90% of prior authorizations are still processed manually via phone or fax
Average PA takes 2–3 business days; urgent cases can take longer
94% of physicians report PA delays harm patient care (AMA, 2023)
Administrative staff spend 13+ hours per week per physician on PA tasks
CMS Prior Authorization Rule (CMS-0057-F) mandates FHIR-based PA APIs for payers
by January 2026
Solution
ClearAuth provides:
Provider Portal — Submit PA requests via FHIR R4 directly from EHR data
ClearAuth — Project Brief & Investor Guide
Page 1 of 7
Clinical Reviewer Dashboard — Review, approve, or deny requests with clinical
criteria
RCM Staff Workflow — Track PA status, manage denials, and appeal workflows
Payer Integration Layer — Connect to payer FHIR endpoints for real-time decisions
Audit Trail — Full HIPAA-compliant logging of all access and actions
Role-Based Access Control — Admin, Clinical Reviewer, RCM Staff roles
Market Opportunity
Technical Architecture
Frontend: HTML/CSS/JS (prototype built), migrating to Microsoft Power Apps
Auth: Azure Active Directory B2C (HIPAA-eligible, RBAC)
FHIR Layer: Azure Health Data Services (FHIR R4)
Database: Non-PHI only — PA status, workflow events, audit logs
Hosting: Microsoft Azure (BAA signed)
Compliance: HIPAA, PHI-passthrough only, Security Risk Assessment planned
Standards: HL7 FHIR R4, Da Vinci Prior Authorization Support (PAS) IG
Metric Value
US PA market size $13.2B annually
Physicians affected 950,000+ in the US
Average cost per manual PA $11–$14
CMS FHIR PA mandate January 2026
Target customers Hospitals, physician groups, RCM companies
ClearAuth — Project Brief & Investor Guide
Page 2 of 7
Business Model
Additional revenue: implementation fees, training, API access for payers.
Founder Profile
Mohamed Jawad Chingi
B.Sc. Computer Science
4 years Sales Support Management — HP & Healthcare IT
5+ years Senior AR Associate — US Medical Billing
Built first real FHIR-based Patient Management App
LSH Tech Certified
Deep expertise: Prior Authorization, RCM, FHIR, US healthcare workflows
Funding Ask
Competitive Advantage
Built by someone who has worked both sides: provider billing (AR) and healthcare IT
Tier Target Price
Free Small RCM staff, solo providers $0/month
Premium Mid-size physician groups $299/month
Enterprise Hospitals, health systems Custom pricing
Stage Amount Use of Funds
Pre-seed $250,000 MVP development, HIPAA compliance, BAAs, first
10 pilot customers
Seed $1.5M Engineering team, sales, payer integrations,
marketing
ClearAuth — Project Brief & Investor Guide
Page 3 of 7
No PHI storage = lower compliance risk and faster enterprise sales cycles
CMS mandate creates immediate market urgency
FHIR-native from day one (not a retrofit)
Founder has hands-on FHIR app development experience
Contact
Mohamed Jawad Chingi
Founder, ClearAuth
Email: admin@healthpath.com
Target Investors
1. Flare Capital Partners
Type: Healthcare-focused VC (Seed, Series A, Series B)
AUM: ~$1 billion
Why relevant: Invested in Cohere Health (PA platform) and 70+ healthcare tech
companies. Co-creation model with payer/provider LPs means early anchor customers
for ClearAuth.
Email: flare@flarecapital.com
Website: flarecapital.com
Location: Boston, MA
2. Define Ventures
Type: Early-stage digital health VC (Pre-seed to Series B)
AUM: $460M (Fund III + Opportunities Fund)
Why relevant: Exclusively focused on digital health. Invested in Cohere Health and 57+
companies. Actively deploying in 2025–2026.
Website: defineventures.com
Location: San Francisco, CA
3. Deerfield Management
Type: Healthcare investment firm (growth stage)
ClearAuth — Project Brief & Investor Guide
Page 4 of 7
Why relevant: Co-led Cohere Health's $90M Series C. Strong payer and provider
network. Ideal for Series A+ once pilots are live.
Website: deerfield.com
Location: New York, NY
4. General Catalyst — Health Assurance Fund
Type: Tier-1 VC with dedicated healthcare fund
Why relevant: Backed multiple RCM/PA automation companies. Very active in clinical
workflow AI in 2025–2026.
Email: hello@generalcatalyst.com
Website: generalcatalyst.com
Location: Cambridge, MA
5. Rock Health Seed Fund
Type: Digital health seed fund + accelerator
Why relevant: Exclusively focused on digital health seed rounds. Strong payer and
health system network. Best first stop before larger VCs.
Website: rockhealth.com
Location: San Francisco, CA
6. a16z Bio + Health
Type: Andreessen Horowitz healthcare fund
Why relevant: Active in prior auth and clinical workflow AI in 2026. Capable of leading
rounds at all stages.
Website: a16z.com/bio-health
Location: Menlo Park, CA
7. CVS Health Ventures
Type: Corporate/strategic VC (payer)
Why relevant: Led a $25M round in a prior auth startup in October 2025. As a payer,
CVS could be both investor AND first ClearAuth customer.
Website: cvshealth.com
Location: Woonsocket, RI
ClearAuth — Project Brief & Investor Guide
Page 5 of 7
FHIR & Prior Authorization Experts to Hire or Partner With
1. Jocelyn Reardon Keegan — Da Vinci Program Manager
Title: Senior Health IT Consultant, Point-of-Care Partners
Why: Program Manager for HL7 Da Vinci — the exact FHIR implementation guide (PAS
IG) ClearAuth must follow. 25 years of PA workflow and FHIR standards expertise.
Organization: Point-of-Care Partners — pocp.com
Profile: healthit.gov/member/jocelyn-keegan
Best approach: Connect via LinkedIn or HL7 Da Vinci Project at hl7.org/davinci. Engage
as an advisor.
2. Andrew Felix — FHIR Talent Connector
Title: Consultant Advisor, Oracle Health at Healthcare IT Leaders
Why: Actively recruits and places FHIR developers nationwide. Can connect you with
the right FHIR developer for ClearAuth.
Email: andrew.felix@healthcareitleaders.com
Company: healthcareitleaders.com
3. Where to Find FHIR Developers
Your developer must know: HL7 FHIR R4, Da Vinci PAS/CRD/DTR, SMART on FHIR, CDS
Hooks, Azure Health Data Services or AWS HealthLake, HIPAA compliance.
Platform What to search Budget
Upwork.com "FHIR R4 Da Vinci PAS developer" $50–120/hr
Toptal.com Senior health IT / FHIR $100–150/hr
LinkedIn Jobs "FHIR Prior Authorization Developer, Remote" Negotiate
chat.fhir.org Post in #implementers channel Community
hl7.org/davinci Da Vinci Project working group Community
ClearAuth — Project Brief & Investor Guide
Page 6 of 7
Key Events & Communities to Join Now
Community / Event Why Link
HL7 Da Vinci Project PA FHIR working group hl7.org/davinci
HIMSS Annual Conference Largest health IT; investor meetings himss.org
ViVE Conference Digital health startup pitching viveevent.com
HLTH Conference Top digital health investors attend hlth.com
Rock Health Summit Seed-stage pitching rockhealth.com
ONC Tech Forum Federal FHIR mandates & policy healthit.gov
ClearAuth — Project Brief & Investor Guide
Page 7 of 7
