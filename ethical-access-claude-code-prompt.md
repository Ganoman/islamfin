# CLAUDE CODE PROMPT — SME & RETAIL ETHICAL FINANCING MOBILIZATION PLATFORM

## SUGGESTED NAMES

Working name: **Ethical Access for Sustainable Development Programme (EASD)**

Alternatives to consider:

- **HalalCapital** / **HalalAccess** — direct, instantly signals non-interest/Shariah-compliant financing
- **BarakaConnect** — "Baraka" (blessing) resonates culturally across Northern Nigeria's Hausa-speaking market
- **TijarahLink** — "Tijarah" (trade/commerce in Arabic/Hausa) + "Link" for the connector positioning
- **Amana Access** — "Amana" (trust) is widely understood across Nigerian Muslim communities and signals integrity
- **SME Bridge (Ethical Finance)** — plain-English, neutral, easy to explain to any business owner regardless of faith background

Recommendation: keep **Ethical Access** as the public-facing brand (broad, non-exclusionary — non-interest finance also appeals to non-Muslim SMEs who want lower-risk financing), with **EASD** as the formal programme name for partner/institutional contexts.

---

## 1. WHAT THIS PLATFORM IS

Build a professional, mobile-first web platform that:

1. **Mobilizes** Nigerian SME and retail business owners to register their businesses
2. **Collects structured data** on business type, sector, size, and financing needs
3. **Segments and scores** that data into a clean, query-able SME database
4. **Refers** qualifying businesses to participating non-interest / ethical banking partners for their own assessment

This is a **mobilization and data-collection platform**, not a loan origination or lending platform. Ethical Access never approves, disburses, or guarantees financing. All lending decisions belong to the partner financial institutions.

**Core principle: SIMPLE REGISTRATION. QUALITY DATA. EASY ACCESS.**

---

## 2. PRIMARY USERS

- **Business Owner** — registers, tracks status, updates profile
- **Mobilization Agent** — field agents who register businesses on behalf of owners (rural/low-digital-literacy reach)
- **Partner Bank / Financial Institution** — reviews referred businesses assigned to them
- **Programme Administrator** — manages the database, partners, agents, rules, and reporting

---

## 3. REGISTRATION FLOW (4-STEP WIZARD, 2–4 MINUTES)

**No document uploads at registration.** No CAC, NIN, BVN, bank statement, or passport upload during initial sign-up — this kills conversion. State clearly: *"No documents are required to register."*

**Step 1 — About You**
Full name, phone number, email (optional), state, LGA.

**Step 2 — About Your Business**
Business name, business type (Retail / Wholesale / Micro / Small / Medium / Manufacturer / Service / Agriculture / Other), sector, years in business, number of employees.

**Step 3 — Financing Interest**
- Purpose (stock, expansion, equipment, working capital, agriculture, vehicle/transport, premises, raw materials, other)
- Amount needed, in ranges (Below ₦100k up to Above ₦50m)
- Timeline (immediately / 1 month / 3 months / 6 months / just exploring)

**Step 4 — Confirmation & Consent**
Summary screen + explicit consent statement covering use of data for profiling, programme communication, and — with appropriate consent — sharing with participating financing partners. CTA: **"Register My Business."**

Registration success screen issues a unique **Business Registration ID** (e.g. `EA-2026-000001`) and explains next steps and that **registration does not guarantee financing.**

---

## 4. FEATURES TO COMBINE (drawn from comparable SME-mobilization / fintech-lite platforms)

**Business-owner side**
- OTP-based login (phone number, no password)
- Dashboard: registration status, profile completeness %, financing interest summary, programme updates
- Optional progressive profiling (address, CAC status, turnover range, branches, banking relationship, record-keeping, suppliers, customer type) — never forced
- Multi-language toggle (English / Hausa at minimum)
- Basic financial literacy / "why non-interest financing" educational content
- Referral tracking ("invite another business owner")
- WhatsApp/SMS notifications for status changes (architecture only — real integration later)

**Agent side**
- Agent portal with unique Agent ID and trackable registration links (`?agent=EA-AGT-000125`)
- Agent performance dashboard (today/week/month/total registrations, completed vs incomplete profiles, financing-interest stats)
- Optional leaderboard (admin can disable)

**Partner bank side**
- Secure portal scoped to only businesses referred to that partner
- Pipeline stages: Referred → Pending Review → Additional Info Required → Under Assessment → Approved / Declined / Financed
- Partner updates status; Ethical Access never makes the credit decision

**Admin side**
- KPI dashboard: total businesses, new registrations, financing-interest count, estimated aggregate financing demand (clearly labeled as an *estimate*, never "approved financing")
- CRM-style business database with full-text search and advanced filters (state, LGA, sector, business type, age, employee count, financing purpose/range, date, status, agent, partner)
- Geographic intelligence: interactive Nigeria map, businesses/financing-demand by state and LGA, sector concentration
- Sector taxonomy (Agriculture, Retail & Trading, Manufacturing, Services, Digital Business — each with sub-categories), admin-extensible
- Financing-demand analytics and charts (by sector, state, purpose, urgency)
- Configurable **referral rules engine** (e.g. sector + purpose + amount range → specific partner)
- Partner management (add/remove partners, logo, description, financing focus, target sectors, coverage, status)
- Reporting/export (CSV, Excel, PDF), permission-controlled
- Role-based access control + audit log of all admin actions

---

## 5. POSITIONING & LANGUAGE RULES

**Never use:** "Guaranteed Loan," "100% Approval," "Get ₦10m Instantly," "Your loan has been approved."

**Always use:** "Explore ethical financing opportunities," "Register your business," "Express your financing interest," "Suitable businesses may be referred to participating financing partners," "Financing is subject to partner eligibility criteria and assessment."

Brand feel: institutional SME development programme — not a quick-loan app, payday lender, or informal agent site.

**Visual identity:** deep navy, white, emerald/green accent, light neutral backgrounds. Typography: Inter or similar. Design language: clean, premium, institutional, trustworthy, African, modern. Hero imagery should show real Nigerian SME contexts (retail shop owner, female entrepreneur, small manufacturer, trader, agricultural entrepreneur) — avoid generic Western startup stock imagery.

---

## 6. DATA & PRIVACY

- Treat all business and personal data as sensitive
- Explicit Privacy Policy, Terms of Use, Data Collection Notice, and Consent Management, aligned with the Nigeria Data Protection Act (NDPA)
- Users must be able to see what's collected, why, how it's used, when it's shared with partners, and their rights over it
- Duplicate detection (phone, business), standardized dropdowns instead of free text wherever possible for state/LGA/sector/financing-range consistency

---

## 7. TECHNOLOGY (default if none is already chosen)

- **Frontend:** Next.js, React, TypeScript, Tailwind CSS
- **Backend:** Node.js, TypeScript, clean API-service architecture
- **Database:** PostgreSQL, normalized relational schema — Users, BusinessOwners, Businesses, BusinessSectors, Locations, FinancingInterests, Agents, Partners, Referrals, Applications, Notifications, AuditLogs, Consents
- Design for scale from ~1,000 to 1,000,000+ registered businesses
- Clean service interfaces for future integrations: identity verification, CAC verification, open banking, SMS/WhatsApp/email, payment providers — no fake integrations, just extensible interfaces

---

## 8. BUILD ORDER

1. Brand and design system
2. Landing page
3. Simple registration flow + OTP auth
4. Business database (schema + CRUD)
5. Business-owner dashboard
6. Admin dashboard
7. Agent portal
8. Partner portal
9. Financing-interest & geographic analytics
10. Referral rules engine
11. Notifications architecture
12. Audit logs
13. Privacy/consent management
14. Reporting/export
15. Security hardening (RBAC, rate limiting, input validation, HTTPS, env-based secrets)
16. Seed/demo data
17. Deployment configuration

Do not build later-stage features before registration and the core database work correctly end-to-end.

---

## 9. SUCCESS METRICS

**Primary:** Quality SME registrations.

**Secondary:** registration completion rate, cost per registered business, % complete profiles, financing-interest rate, partner referrals, financing conversion, agent productivity, geographic and sector coverage.

The end goal: a trusted, structured, actionable database of Nigerian SMEs that credibly supports ethical financing access and broader SME development — built as a serious institutional platform, not a landing page.
