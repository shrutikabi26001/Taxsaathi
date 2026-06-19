TaxSaathi — India Tax Platform

A full-stack web application that helps Indian taxpayers, SMEs, and CAs optimize taxes, reconcile GST ITC, track disputes, and plan investments — all in one dashboard.

Live demo → taxsaathi.github.io/taxsaathi


Features

ModuleWhat it doesTax Regime OptimizerCompares old vs new regime in real-time based on salary, HRA, 80C, 80D, home loanSalary Structure OptimizerRestructures CTC to maximize in-hand pay using NPS, meal vouchers, LTAGST & ITC ReconciliationGSTN-compatible data layer — flags vendor mismatches between purchase ledger and GSTR-2BTax Dispute TrackerTracks open disputes by stage (AO → CIT(A) → ITAT), hearing dates, and Vivad se Vishwas eligibilityInvestment & Tax AdvisoryPost-tax return ranker across ELSS, PPF, NPS, SGB, FD — adjusts to user's slabSME ComplianceCompliance checklists for freelancers, proprietors, LLPs, and kirana shops + presumptive tax calculator (44AD/44ADA/44AE)ITR PrefillAIS/26AS schema — income schedule, tax computation, refund or payable summary


Tech stack


Frontend — Vanilla HTML/CSS/JS, single-file architecture, no build step
Auth — Supabase Auth (email/password + Google OAuth)
Database — Supabase Postgres with Row Level Security
Icons — Tabler Icons
Hosting — GitHub Pages



Architecture

taxsaathi/
├── index.html          # Entire app — auth, UI, calculators, Supabase client
└── README.md

Single-file by design — easy to deploy, easy to audit, zero dependencies to install.


Database schema

sql-- User profiles
profiles (id, full_name, pan, gstin, business_type, fy)

-- GST reconciliation entries
gst_entries (id, user_id, vendor_name, gstin, ledger_amount, gstr2b_amount, status, period)

-- Tax disputes
disputes (id, user_id, assessment_year, section, amount, stage, next_date, strength)

All tables use Row Level Security — users can only read and write their own data.


Running locally

No build step needed. Just open index.html in a browser.

To connect your own Supabase project:


Create a project at supabase.com
Run the SQL schema from the setup guide
Replace SUPABASE_URL and SUPABASE_ANON_KEY in index.html



Regulatory context

FeatureCurrent statusPath to productionGST ITC reconciliationMock GSTN schema (real API format)Requires GSP licence from NICITR prefillManual AIS/26AS entryRequires ERI licence from CBDTAuth & dataFully live (Supabase)Production-readyAll calculatorsLive, client-sideProduction-ready


What this could become

This is the foundation for a full tax-tech SaaS. The white space in India is not more filing software — it's proactive, personalized tax planning. The next layers:


AI chat on top (ask "should I invest in NPS or ELSS this year?" and get a personalized answer)
CA marketplace (connect users with chartered accountants for disputes and filings)
GSP + ERI licensing (live GSTN and ITR data)
Mobile app (React Native)
