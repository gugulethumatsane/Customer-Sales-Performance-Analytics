## Township Fibre Rollout & Post-Installation Retention Economics

## 1. Business Scenario

Acting as a Junior Data Analyst for a South African Fibre Network Operator (FNO) expanding into township markets (modeled on eMalahleni extensions including KwaGuqa, Vosman, Lynnville, Empumelelwano, and Klarinet), leadership has flagged a surge in post-installation customer complaints and rising field-support costs.
To improve customer service, protect unit economics, and engage productively with local authorities, complaints must be separated into two distinct operational buckets:
• Controllable Factors (Internal / Commercial): Prepaid voucher expiry rules, contract debit-order timing, grace-period policies, and provisioning delays.
• Uncontrollable Factors (External / Environmental): Municipal power outages, third-party civil works cutting cables, severe weather, and theft/vandalism—which require municipal coordination and hardware resilience rather than standard call-centre troubleshooting.

## 2. Main Business Question

Which township fibre complaints are driven by internal commercial/plan rules (controllable) versus external infrastructure and environment factors (uncontrollable)—and how much technician dispatch cost is wasted misclassifying the two?

## 3. Supporting Questions & Analytical Plan

1. Payday & Grant Cycle Dynamics:
How do payday cycles (25th/month-end vs. SASSA grant dates between the 3rd and 5th) impact voucher renewal gaps, and what grace-period window maximizes reactivation without inflating support tickets?

2. Infrastructure & External Fault Hotspots:
Where do trenching delays, aerial line faults, or load-shedding/router battery failures drive disproportionate technician truck rolls per active subscriber?

## Breakdown of Business Questions
Business Question	Key Metrics	Analytical Approach	Operational Outcome
Main Question
	Controllable vs. Uncontrollable Complaint Share (%); Avoidable Dispatch Cost (ZAR)	Cross-join ticket timestamps against billing expiry logs and external outage windows	Introduce automated pre-dispatch billing checks to eliminate false truck rolls
Supporting Q1
	Renewal Gap (Days); 7-Day Reactivation Rate (%); Post-Expiry Ticket Rate	Cohort & time-series analysis around the 3rd–5th (SASSA) and 25th–1st (Salary) cycles	Implement a 48-hour low-bandwidth grace buffer and automated WhatsApp alerts
Supporting Q2
	Truck Rolls per 100 Active Homes; Mean Time to Repair (MTTR); Faults by Build Type	Zone-level aggregation comparing Aerial vs. Trenched builds and UPS bundle adoption	Prioritize trenching upgrades in high-fault zones and bundle rent-to-own mini-UPS units

## 4. Dataset & Data Model
Because FNOs do not publicly release granular subscriber and dispatch logs, this project combines real local geospatial context (eMalahleni ward characteristics) with a reproducible, relational synthetic dataset generated in Python (12,000+ subscribers and 35,000+ ticket/billing events across 12 months).

1. zones.csv (Reference Table)
 - zone_id, area_name (KwaGuqa, Vosman, Lynnville, Empumelelwano, Klarinet), build_type (Aerial vs. Trenched), avg_dispatch_cost_zar, active_subscribers
2. subscribers.csv (Dimension Table)
	• subscriber_id, zone_id, plan_type (Prepaid Voucher vs. Month-to-Month Contract), income_cycle_segment (Month-End Salary vs. Grant-Cycle), has_ups_bundle (Yes/No), install_date
3. billing_events.csv (Fact Table)
	• event_id, subscriber_id, payment_date, expiry_date, days_since_last_expiry, grace_period_used
4. complaints_tickets.csv (Fact Table)
	• ticket_id, subscriber_id, zone_id, created_at, reported_symptom (No Signal / Red LOS, Slow Speed, Voucher/Billing Issue, Router Power), verified_root_cause, attribution_bucket (Controllable vs. Uncontrollable), tech_dispatched (Yes/No), dispatch_cost_zar
5. external_incidents.csv (Fact Table)
	• incident_id, zone_id, incident_type (Grid Outage, Cable Cut, Severe Weather, Vandalism), start_time, end_time

## 5. 📁 Project Structure
township-fibre-complaint-economics/
│
├── data/
│   ├── raw/                  # Generated synthetic CSVs & zone metadata
│   └── processed/            # Cleaned tables ready for SQL & BI ingestion
│
├── scripts/
│   ├── 01_generate_data.py   # Python script creating realistic local telecom patterns
│   └── 02_data_cleaning.py   # Validation, null handling, and timestamp alignment
│
├── sql/
│   ├── 01_schema_setup.sql   # Table DDL, primary/foreign keys, and indexes
│   ├── 02_kpi_views.sql      # Controllable vs. Uncontrollable attribution logic
│   └── 03_analysis.sql       # Payday gap cohorts & avoidable truck-roll cost queries
│
├── dashboard/
│   └── fibre_ops_audit.pbix  # Interactive Power BI / Tableau dashboard file
│
└── README.md                 # Executive summary, methodology, and recommendations


## 6. 🚀 Key Findings & Recommendations
...

Actionable Recommendations
1. Automate Pre-Dispatch Billing Verification (Internal Ops): Require automated API validation of active voucher/provisioning status before a field ticket can be queued—eliminating false truck rolls and saving an estimated R[X]/year.
2. Introduce a 48-Hour Grace Buffer & WhatsApp Reminders (Commercial): Trigger automated renewal prompts 24 hours before expiry and allow low-bandwidth grace access (sufficient for banking/WhatsApp top-ups) to reduce post-expiry support calls by [X]%.
3. Municipal & Infrastructure Coordination (External): Share zone-level outage and civil-damage heatmaps with eMalahleni ward committees to coordinate municipal roadworks, and bundle a rent-to-own mini-UPS in high-outage zones.


3. Run SQL models: Execute sql/01_schema_setup.sql, sql/02_kpi_views.sql, and sql/03_analysis.sql in PostgreSQL or MySQL.
4. Open the dashboard: Load dashboard/fibre_ops_audit.pbix in Power BI Desktop and refresh the data source.
