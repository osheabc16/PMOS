# Competitive Analysis: Supply Chain Planning Software

*Last Updated: April 2026*
*Previous version: March 2026*
*Updated by: Bailey (TransImpact Product), assisted by Claude*

**Source key used throughout this document:**
- `[CDB]` = competitors.md baseline, January 2026
- `[WEB]` = Vendor website content, captured March 2026
- `[WEB-APR]` = Vendor website content, verified April 2026
- `[CS]` = Customer case study (vendor-published)
- `[NR]` = Nucleus Research (independent verification)
- `[GA]` = Gartner analyst report or Peer Insights
- `[PDF]` = Uploaded product brief or data sheet
- `[SF]` = TransImpact December 2025 Sales Feedback document
- `[3P]` = Third-party estimate (unverified)

---

## Summary Table

| Company | Product | Target Market | Pricing | AI Tier | Key Differentiator |
|---------|---------|---------------|---------|---------|-------------------|
| GAINS | DEO Platform | Mid-market to enterprise | Not disclosed | Tier 1 | Composable architecture, independently verified ROI, network design + planning + execution unified |
| Kinaxis | Maestro | Large enterprise | ~$500-1,000/user/month | Tier 1 | 11x Gartner Leader, concurrent planning, AI agents |
| Netstock | Predictor IA/IBP | SMB to mid-market | ~$400/month | Tier 3 | Widest ERP integrations, 90-day implementation, AI Opportunity Engine, Pivot Forecasting |
| Slimstock | Slim4 | Mid-market | Custom pricing | Tier 3 | 30 years experience, 1,700+ customers, 4.7 Gartner rating |
| StockIQ | StockIQ Suite | SMB to mid-market | From $525-750/month | Tier 3 | Practitioner-designed, unlimited users |
| ketteQ | PolymatiQ / Oslo | Mid-market to enterprise | Not disclosed | Tier 1 | Salesforce-native, agentic AI solver (Dubai Spring 2025, governance added Oslo Fall 2025), agent layer on existing systems |
| Blue Yonder | Luminate | Mid-market to enterprise | From $100K/year | Tier 1 | Triple Gartner MQ Leader, 25B daily predictions, end-to-end platform |
| o9 Solutions | Digital Brain | Large enterprise | Enterprise quotes | Tier 1 | Gartner Customers' Choice 2025, Enterprise Knowledge Graph, $3.7B valuation |
| Flowlity | Flowlity | SMB to mid-market | Not disclosed | Tier 2 | Gartner Cool Vendor 2025, probabilistic forecasting, full SCP suite, AI Agents Suite (6 autonomous agents) |
| ToolsGroup | SO99+ / Decision Hub | Mid-market to enterprise | Not disclosed | Tier 2 | Probabilistic inventory optimization, independently named customer proof, Decision Hub scenario collaboration |
| FirstShift AI | Firstshift Platform | Mid-market | Not disclosed | Tier 2 | Full SCP platform + SCPaaS model, <6-week guaranteed implementation (Demandshift), GenAI copilot, Forecast Agent |

---

## AI Capability Tier Map

**Tier 1: Agentic AI** — Autonomous decision-making, not just recommendations. Named agentic products in market.
- Kinaxis (Maestro Agents)
- o9 Solutions (Agentic AI on Enterprise Knowledge Graph)
- Blue Yonder (Inventory Ops Agent with conversational AI)
- GAINS (DEO Agentic Agent, genetic algorithms, natural language bots)
- ketteQ (Dubai Spring 2025: PolymatiQ introduced as "world's first agentic AI solver engine;" Oslo Fall 2025: governance, orchestration, explainability added)

**Tier 2: AI-Native / Probabilistic** — AI baked into the data model; probabilistic or multi-scenario output is structural, not a feature add-on.
- Flowlity (probabilistic forecasting with confidence intervals for demand and lead times; AI Agents Suite with 6 autonomous agents exhibits Tier 1 characteristics in the execution layer as of 2025, but probabilistic forecasting remains the structural core)
- ToolsGroup (probabilistic demand and lead time modeling as core architecture; SO99+ service-level driven)
- FirstShift AI (ML/deep learning model library including LSTM, NBEATS, NeuralProphet; probabilistic forecasting pipeline confirmed in product brief)

**Tier 3: AI-Enhanced** — Statistical and ML recommendations layered on top of traditional planning logic.
- Netstock (AI Opportunity Engine; 1M+ recommendations delivered as of Aug 2025; Pivot Forecasting engine with ML-assisted best-fit model selection. Approaching Tier 2 capabilities with AI Pack launch but lacks probabilistic output or named ML techniques.)
- Slimstock (AI-powered automation; Agentic Data Management branding introduced but methodology still opaque)
- StockIQ (proprietary demand forecasting algorithm; limited model variety)

**TransImpact/Avercast today:** Tier 3 with strong statistical depth (340+ named models, auto-selection, full audit log, MAPE/bias reporting). No probabilistic output, no agentic layer, no external signal integration. Transparent methodology is a genuine differentiator vs. black-box Tier 2 competitors.

*Sources: [CDB]; ketteQ Oslo brief November 2025 [PDF]; ketteQ releases page [WEB-APR]; FirstShift AI demand forecasting brief February 2025 [PDF]; ToolsGroup website [WEB]; Flowlity website [WEB-APR]; Netstock website [WEB-APR]*

---

## Detailed Competitor Profiles

---

### 1. GAINS (GAINSystems)

**Product:** GAINS DEO (Decision Engineering & Orchestration) Platform
**Tagline:** "Move Forward Faster"

**Company Overview:**
- Founded: 1978 (Chicago, Illinois)
- Leadership: Dave Shrager (CEO), Bill Benton (Co-Founder)
- Employees: ~100-200
- Recognition: Gartner MQ Visionary (2024, upgraded from Niche Player in 2023), SPARK Matrix 2025 Supply Chain Network Design Leader, Frost & Sullivan 2025 AI/ML-powered Supply Chain Planning Technology Innovation Leadership Award, Nucleus Research Supply Chain Planning Accelerator (2024), IDC Worldwide Supply Chain Planning Major Player (2024)

**Positioning:** "Pragmatic AI. Real Results." Composable platform connecting corporate strategy, supply chain execution, and practical AI. Explicitly contrasts itself with competitors: "Others say AI; GAINS — it's in our name. While others talk a good game, GAINS delivers repeatable business results through true design intelligence, not smoke and mirrors." ML-aided model selection confirmed: "Apply sophisticated algorithms and machine learning to aid in selecting the most plausible model." Demand Forecast Factory: "ML-powered, builds period-specific AI models up to 60 months out, blends lateral and vertical learning, product lifecycle awareness, and real-time exogenous data."
*Source: [WEB]; [WEB-APR]*

**AI Tier: Tier 1**

**Full Product Architecture (confirmed):**

Five top-level domains: Design, Demand, Inventory, Supply, S&OP — plus Transportation Strategy as a named top-level module — with Supply Chain Simulation and Scenario Management running across all domains, and GAINS Connect as the integration layer.

*Design layer:*
- Network Optimization (identify inefficiencies, model cost trade-offs, analyze shipment history for non-optimal flows)
- Cost-to-Serve (total landed cost by product/customer/facility, margin improvement analysis, per-unit cost and revenue insights)
- Long-Range Scenario Planning (multi-year investment strategies, stress-testing against extreme scenarios, alignment with M&A plans and sustainability targets)
- Tariff Impact Analyzer (simulate tariff scenarios, evaluate alternative sourcing/routing, visualize impacts across network)
- Vehicle Route Optimization

*Demand layer:*
- Event Forecasting, Aggregated Forecasting, Multi-Echelon Demand Aggregation, Demand Prediction, Anomaly Detection, New Item Introduction, Demand Forecasting, Demand Optimization

*Inventory and Supply layer:*
- Lead Time Prediction (AI-driven, ML-powered microservice, confirmed live in production at Border States)
- Multi-Echelon Service-Lead Optimization, Constrained Service Level Optimization, Supplier Variability modeling, Forward Buying, Supersessions, Stock Rebalancing, SKU/Location Order Generation, Order Projections, Automatic Order Approval, Pack Size Optimization, Multi-Echelon Constrained Supply Allocation, Order Optimization, ABC Analytics, Optimal Order Quantity/Service Stock, Order Cadence Optimization, Price Breaks

*S&OP:* Full S&OP module confirmed.

*DEO AI Agent:* Natural language support, scenario suggestion, model execution on behalf of user. Probabilistic modeling, genetic routing algorithms, discrete-event simulation. "Made for Humans, Not Just Modelers."

*GAINS + AI (updated April 2026):*
- Lead Time Prediction (ML-powered microservice; confirmed live at Border States)
- DEO Agentic Agent, with Agentic Orchestration sub-capability
- Supply Decision Automation (new, April 2026)
- Demand Prediction (new naming, April 2026)
*Source: [WEB-APR]*

GAINS has a dedicated editorial page under "Why GAINS" defining the agentic AI category, potentially in response to ketteQ's "world's first agentic AI solver" claim.

**Target Market:** Manufacturing, distribution, retail, service parts/MRO. Midsize to large businesses. Note: L'Oréal case (global enterprise, 36 brands, 150+ countries) signals upmarket movement.

**Notable Customers:** L'Oréal, Franklin Sports, Border States, Tropicana, Honda Motors, Keurig Dr Pepper, Bell Flight, Home Depot, Graybar, Rockwell Automation

**Named Customer Results (sourced):**

*Border States (Top 10 US electrical distributor, 750K SKUs, 130 warehouses, $600M inventory):*
- 976% ROI, payback in 1.3 months, $13.50 returned per $1 invested — **independently verified by Nucleus Research**
- $21M inventory reduction within 6-8 months; $4.8M in annual carrying cost savings; 30% decrease in expediting costs; 65% improvement in lead time accuracy; 31% reduction in lead time error; 90% purchase order automation within 3 months
- Chose GAINS over SAP and Blue Yonder; plug-in microservice integrated with SAP without heavy IT involvement, accelerating time-to-value by nearly a year
*Source: Border States case study [CS]; Nucleus Research [NR]*

*L'Oréal (world's largest beauty company, 36 brands, 150+ countries):*
- Project MEIO: AI-powered glass-box MEIO solution. Rolled out to 4 divisions; full implementation in under a year. Reduced expired, excess, and obsolete inventory. Expanding to raw materials, packaging components, and "Nearest Neighbor" AI for new product launches.
*Source: L'Oréal case study [CS]*

*Franklin Sports:*
- Order cuts reduced by 50%; sales increased 15%. S&OP process established from scratch.
*Source: Franklin Sports case study [CS]*

*Bell Flight:*
- "With GAINS, we are able to provide the best service in the industry with 19% less inventory and 30% lower handling costs."
*Source: [WEB-APR]*

**Key Differentiators:**
- 40+ years domain expertise combined with modern AI/ML
- 100% implementation success rate (self-reported); 98% customer retention rate (self-reported)
- Composable architecture preventing vendor lock-in
- Deployment in as fast as 8 weeks
- Only competitor in mid-market set with full network design layer (Cost-to-Serve, Tariff Impact Analyzer, Long-Range Scenario Planning)
- Border States ROI independently verified by Nucleus Research — strongest third-party validated proof in the full competitor set

**Gaps/Weaknesses:**
- System slowdowns with complex businesses; calculation errors reported
- Support staff turnover issues
- Data integrity concerns: "Unpredictable — one day it works and next it doesn't"
- L'Oréal case signals upmarket movement; mid-market attention may be decreasing

**Pricing:** Not publicly disclosed. Deployment in as fast as 8 weeks claimed.

**Competitive Relevance to TransImpact:** High. Most direct overlap on mid-market manufacturing and distribution. Composable plug-in architecture means they can enter accounts running SAP without rip-and-replace. Border States' independently verified ROI is a significant proof point. Upmarket movement may create an opening in smaller mid-market accounts.

---

### 2. Kinaxis

**Product:** Maestro (formerly RapidResponse)

**Company Overview:**
- Founded: 1984 (Ottawa, Canada); Public company: TSX: KXS; Employees: 1,500+

**Positioning:** "Master uncertainty. Tame complexity."

**AI Tier: Tier 1**

**Key Features:**
- AI agents (Maestro Agents) for autonomous decision-making
- Supply chain control tower with real-time visibility
- S&OP, demand planning, supply planning, inventory management
- Concurrent planning technology (proprietary, industry-unique)
- Single data model across all applications
- Predictive, generative, and agentic AI capabilities

**Target Market:** Global enterprises — aerospace & defense, automotive, chemical, consumer products, electronics, industrial manufacturing, life sciences, logistics.

**Notable Customers:** Lockheed Martin, Unilever, ExxonMobil, Siemens Healthineers, Lenovo, Bosch, Volvo Cars, Ford, Cisco, Qualcomm (60% of Gartner Supply Chain Top 25)

**Differentiators:**
- 11-time consecutive Gartner Magic Quadrant Leader (2015-2025)
- RapidStart program: value in as little as 12 weeks
- Quality of support: 9.4/10 on G2

**Gaps/Weaknesses:**
- AI/automation claims lack technical substantiation (user reviews)
- Steep learning curve; complex interface
- Not ideal for SMBs — complexity and pricing suited for large enterprises

**Pricing:** Subscription-based; estimated $500-$1,000/user/month; 2-5 year contracts typical.

**Competitive Relevance to TransImpact:** Low direct overlap. Enterprise-priced and enterprise-targeted.

---

### 3. Netstock

**Product:** Predictor IA (Inventory Advisor) and Predictor IBP (Integrated Business Planning)

**Company Overview:**
- Headquarters: Boston, MA; Global presence: 67 countries; Customers: 2,400+ managing $26B in inventory

**Positioning:** "The proven leader in supply chain planning." "Built by demand planners, for demand planners."

**AI Tier: Tier 3** *(Approaching Tier 2 with AI Pack launch Aug 2025 and Pivot Forecasting engine. Lacks probabilistic output or named ML techniques to qualify as Tier 2.)*

**Full Feature Set (updated April 2026):**

*Demand Planning (engine name: Pivot Forecasting):*
- Bottom-up, top-down, and middle-out forecasting
- Automatic best-fit model assignment per item, customer, region, unit, price, cost, or margin
- Smart analytics engines learn over time
- Lost sales, promotions, and non-recurring event factoring
- Financial forecast alignment

*Inventory Planning:*
- Complete inventory visibility aggregated from ERP
- Automatic inventory classification (sales value and sales velocity matrix)
- Dynamic safety stock adjusting to forecast risk and supplier reliability per product per warehouse
- Excess Redistribution feature (inter-location stock rebalancing)
- MRP compliance with ordering constraints

*Supplier Performance:*
- Monitor planned vs. measured lead times per item, supplier, location
- Automatic safety stock adjustment based on real-time supplier lead time performance

*S&OP:* Collaborative demand planning, consensus plan output, scenario analysis, custom dashboards

*AI Opportunity Engine:*
- 1M+ recommendations delivered as of August 2025; one new recommendation every 90 seconds across 2,400+ customers
- User voting on suggestions creates personalized learning loop
- Early reviews (pre-2025) cited ~50% actionability rate; post-AI Pack (Aug 2025) evidence on Capterra (Dec 2025) is more favorable. Verify source recency before using in competitive conversations.

*AI-drafted supplier emails (new, April 2026):*
- Built-in AI drafts emails for late or at-risk orders and automatically notifies customers
*Source: [WEB-APR]*

*Source: [WEB]; Netstock website content March 2026*

**ERP Integrations:** NetSuite, SAP, Dynamics, Sage (100, X3), Acumatica, SYSPRO, QAD, Fishbowl, 25+ others. Widest ERP integration breadth in the mid-market segment.

**Target Market:** SMB to mid-market across manufacturing, retail, wholesale distribution, automotive, food & beverage, healthcare.

**Named Customer Results (sourced):**

*Trim-Tex:* Live within days of ERP transition. Inter-location shipping costs reduced.

*Oberto Snacks:* 10% forecast accuracy improvement 2023-2024. "Netstock offers the most bang for your buck, an affordable, customizable solution that's not overly complicated. For a meat manufacturer of our size, it's exactly what we need."

*GRPI:* Discovered $1.5M in excess inventory previously invisible via spreadsheets.

*Aggregated results (self-reported):* 25% inventory reduction; 15% fill rate improvement; 70% time savings on ordering/forecasting.

**Key Differentiators:**
- Widest ERP integration breadth in mid-market (25+ ERPs including Fishbowl, QAD, SYSPRO)
- 90-day or faster implementation; live within days of ERP transitions
- Report Builder (.xlsx output) — high practical value for buyers who live in Excel
- ISO/IEC 27001:2022 certified
- AI-drafted supplier emails for late or at-risk orders (differentiated from competitors)
- 2025 Benchmark Report (primary research): AI adoption among SMBs doubled from 23% (2024) to 48% (2025); 63% of SMBs experienced direct tariff operational impacts; 68% cite lead time variability as top supplier challenge. No mid-market competitor has produced a comparable primary research asset.
- Tariff GTM motion: dedicated Tariff Spotlight, landing page, and blog content positioning AI scenario modeling and safety stock adjustment as the tactical response to tariff uncertainty
*Source: [WEB]; [WEB-APR]; globenewswire.com Aug 2025*

**Gaps/Weaknesses:**
- No probabilistic output (point forecasts only)
- No external signal integration
- Forecasting struggles with volatile/seasonal demand
- Not ideal for enterprise scale

**Pricing:** Quote-based; approximately $400/month starting.

**Competitive Relevance to TransImpact:** High. Most accessible full-platform competitor for the $50M-$200M buyer. Netstock is a feeder competitor: companies that outgrow Netstock are natural Avercast prospects; companies that find Avercast complex may consider Netstock.

---

### 4. Slimstock

**Product:** Slim4

**Company Overview:**
- Founded: 1993 (Deventer, Netherlands); Employees: ~586 [3P]; Operations: 27 countries; Customers: 1,700+; Revenue: ~$57M [3P]

**Positioning:** "The most trusted platform in supply chain planning."

**AI Tier: Tier 3**

**Key Features:**
- AI-driven precision forecasting with pattern detection
- Automated replenishment; multi-echelon environment support
- S&OP with scenario modeling and S&OE (Sales & Operations Execution) as a separate named product
- AI-powered price optimization; Control Tower with 360-degree visibility
- Production Planning & Scheduling (named product)
- Agentic Data Management (new fifth solution domain, April 2026): Master Data Optimisation, AI-Powered Product & Supplier Orchestration, Agentic Process Automation, Supplier Data Collaboration. Note: data management automation, not agentic supply planning AI in the ketteQ sense.

**ERP Integrations:** SAP, Oracle, Microsoft Dynamics 365 F&O, Oracle NetSuite, Salesforce [WEB-APR]

**Target Market:** Retailers, wholesalers, manufacturers across 15+ industry verticals.

**Notable Customers:** Sephora, Pet Lovers Centre, Toolstation, Bidfood, Vivera, Hardware Resources

**Differentiators:**
- 30 years of experience; 1,700+ global customers
- 4.7/5 stars on Gartner Peer Insights (56 reviews)
- Implementation: 2-4 months, results in 6 weeks post-launch

**Customer Results:** Average: 5% sales increase, 30% inventory reduction, 50% fewer stockouts

**Gaps/Weaknesses:**
- Probabilistic output not independently confirmed. Independent review (Lokad, Nov 2025) recommends pressing Slimstock for method details before crediting advanced AI claims.
- Flowlity explicitly targets Slimstock customers with a published comparison table

**Pricing:** Custom pricing.

**Competitive Relevance to TransImpact:** Moderate. European-heavy customer base limits direct US overlap.

---

### 5. StockIQ

**Product:** StockIQ Intelligent Supply Chain Planning Suite

**Company Overview:**
- Founded: 2015 (Broomfield, Colorado); Employees: 23-25; Revenue: $1-5M; Funding: Serent Capital partnership (2025)

**Positioning:** "Smarter supply chain planning. AI-powered. Expert-backed. Rapid ROI." Designed by practitioners for the underserved mid-market.

**AI Tier: Tier 3**

**Key Features:**
- Demand management and AI-powered forecasting
- Replenishment planning; supplier planning with lead time from actual receipt history
- Promotion planning; inventory and capacity planning; dynamic safety stock
- SIOP (Sales, Inventory & Operations Planning)
- Zero demand prediction; unusual sales detection

**Target Market:** Mid-market distributors and manufacturers.

**Notable Customers:** Nissan, Mitsubishi, Dollar Shave Club, Sierra Nevada, Newman's Own, Hunt Brothers Pizza, Ergodyne, OrthoPediatrics, Bellroy

**Differentiators:**
- 80% of team are former demand planners
- All-inclusive pricing: one license, unlimited users
- 10-14 week implementation; 99.7% CSAT score, 95% customer retention

**Customer Results:** 10-30% inventory reduction; 50-70% planning cycle improvement; 50% reduction in stockouts; $5B+ inventory managed

**Gaps/Weaknesses:**
- Windows-only platform; one-hour data refresh (not real-time)
- Limited forecasting model variety; no mobile app

**Pricing:** Starting at $525-750/month; all-inclusive with unlimited users.

**Competitive Relevance to TransImpact:** Moderate. Windows-only is a meaningful limitation. Less relevant than Netstock or GAINS for direct competitive deals.

---

### 6. ketteQ

**Product:** PolymatiQ platform; Oslo release (Fall 2025)
**Tagline:** "Plan Every Possibility."

**Company Overview:**
- Founded: 2018 (Atlanta, GA); Employees: 51-200; Total Funding: $30.9M (Series B: $20M in July 2025)

**Positioning:** ketteQ now leads its primary website navigation with "Agents" rather than "Supply Chain Planning," repositioning as an agent company first, a planning platform second. Oslo (Fall 2025): "Built on Salesforce and powered by PolymatiQ, the world's first agentic AI solver engine, Oslo transforms adaptive planning into explainable, governed, and orchestrated decision-making."

**Release history (verified April 2026):**
- Barcelona (Spring 2024): Original release
- Tokyo (Fall 2024): Adaptive planning advances
- Dubai (Spring 2025): Introduced the industry's first agentic AI solver through the patent-pending PolymatiQ Engine
- Oslo (Fall 2025): Governance, explainability, multi-stage synchronized solves added on top of Dubai's agentic foundation

**AI Tier: Tier 1**

**Full Product Scope:**

*Demand Planning:* Statistical best-fit forecasting; ML forecasting via PolymatiQ best-fit analysis; open architecture with pluggable Python/Meta/AWS models; causal forecasting; demand sensing; NPI and end-of-life planning; forecast error tracking and bias monitoring.

*Inventory Planning:* Safety stock optimization; order policy optimization; MEIO; hierarchical scenario modeling; real-time monitoring.

*Supply Planning:* Multi-level BOM; constraint-based replenishment; Capacity planning; ATP/CTP; Clear-to-Build; shelf-life management; substitution and multi-sourcing; stochastic planning.

*Control Tower:* 360-degree view; exception management; what-if simulation; configurable alerts; workflow orchestration.

*Oslo (Fall 2025):* Multi-stage synchronized solving; planning latency reduced "from weeks to days"; decisions are explainable, auditable, and governed; Salesforce-native scenario enablement; pluggable containerized Python engine; compatible with Salesforce, SAP, Oracle, and hybrid systems.

*Agent products (live nav, April 2026):* Demand Planning Agents, Inventory Planning Agents, Supply Planning Agents, CRM Agents (new): embeds real-time supply, demand, and inventory data into Salesforce CRM.

*Platforms ketteQ deploys on top of (confirmed from Oslo page):*
SAP, Oracle, Blue Yonder, Logility, and Kinaxis. Publicly advertised — the installed-base threat is explicit and named.

*Agent deployment model:*
- Intelligent planning and CRM agents that run on top of existing planning systems
- Measurable results in 4-8 weeks (corrected from 4-6 weeks)
- No rip-and-replace required
- PPF (named customer, Oslo press release): deployed in 6 weeks, improved capacity utilization by 13%, $8M lower annual waste and cost

**Target Market:** Mid-market to enterprise across manufacturing, distribution, aftermarket services, consumer products, life sciences, HVAC. Salesforce-native = strong entry into any company running Salesforce CRM.

**Named Customer Results (sourced):**

*Parts Town ($2.3B revenue, restaurant parts distributor):* 15% inventory reduction while maintaining high service levels. "It was important to me when searching for a partner to have a team with seasoned inventory practitioner experience, and we found that in spades with the ketteQ team."

*MobilityWorks (largest adaptive vehicle provider in US, 95 locations):* $4.7M inventory cost reduction in first 6 months; 5% inventory reduction, 4% fill rate improvement; 46% reduction in daily stockout alerts in first year.

*Coca-Cola Bottlers Japan (698K vending machines, 1,200 field technicians):* 15% inventory reduction; 6% increase in first-time fix rates.

*Trimble Transportation (150+ countries, 200 Salesforce users):* 5-10% productivity boost; found ketteQ via Salesforce AppExchange.

**Key Differentiators:**
- Only SCP solution built natively on Salesforce (vetted by both Salesforce and AWS)
- Oslo: agentic AI with explainability and auditability
- Agent model: deploys on top of existing planning systems in 4-8 weeks. PPF confirmed 6-week deployment with quantified results.
- Publicly names SAP, Oracle, Blue Yonder, Logility, and Kinaxis as compatible systems
- Gartner Cool Vendor 2023; 4.9-5.0 stars on Gartner Peer Insights

**Gaps/Weaknesses:**
- Requires Salesforce ecosystem for optimal experience
- Oslo explainability claims are new (November 2025) and unproven in practice at scale
- $30.9M total funding is modest relative to o9 ($533M) or Blue Yonder (Panasonic subsidiary)
- Implementation 3-6 months per Oslo brief (longer than FirstShift or Netstock claims)

**Pricing:** Not publicly disclosed.

**Competitive Relevance to TransImpact:** Very high. The agent model is the single most important watch item for TransImpact's installed base. ketteQ publicly names SAP, Oracle, Blue Yonder, Logility, and Kinaxis as compatible systems — an Avercast customer could add a ketteQ agent layer in 4-8 weeks without leaving Avercast. Any prospect running Salesforce CRM is a potential ketteQ entry point.

---

### 7. Blue Yonder

**Product:** Luminate Platform

**Company Overview:**
- Founded: 1985 (Scottsdale, Arizona); Ownership: Panasonic Corporation subsidiary; Employees: 6,000+; Customers: 3,000+ globally

**Positioning:** "World leader in digital supply chain and omni-channel commerce fulfillment."

**AI Tier: Tier 1**

**Key Features:**
- Digital twin foundation; ML-based recommendations
- Inventory Ops Agent with conversational AI
- Demand planning, supply planning, production scheduling
- WMS, TMS, Order Services (40+ microservices), Returns Management
- Over 25 billion AI/ML predictions delivered daily

**Target Market:** Mid-sized to large firms in retail, manufacturing, and logistics (78% have 10,000+ employees).

**Notable Customers:** Walmart, Target, CVS, The Home Depot, Apple, McKesson Corporation

**Differentiators:**
- Triple Gartner Magic Quadrant Leader (WMS 14 years, TMS 14 years, SCP 12 years)
- 2025 Microsoft Partner of the Year (Global ISV)

**Gaps/Weaknesses:**
- Complex implementation; extensive configuration required
- Quality of Support: 7.8/10 (vs. Kinaxis 9.4)
- High cost barrier ($100K+/year)
- Border States chose GAINS over Blue Yonder

**Pricing:** Starting at $100,000 annually.

**Competitive Relevance to TransImpact:** Low direct overlap. Enterprise-priced.

---

### 8. o9 Solutions

**Product:** o9 Digital Brain Platform

**Company Overview:**
- Founded: 2009 (Dallas, Texas); CEO: Chakri Gottemukkala; Employees: ~2,000-3,300; Revenue: $157.5M (2024), up to $420M (2025); Valuation: $3.7B; Total Funding: $533-536M

**Positioning:** "A Platform for Agile, Adaptive, Autonomous Planning & Execution."

**AI Tier: Tier 1**

**Key Features:**
- Enterprise Knowledge Graph (proprietary data model)
- Integrated Business Planning across finance, marketing, sales, supply chain
- AI-powered demand forecasting with GenAI and Agentic AI
- ESG & sustainability planning; Excel-based UI for demand planning

**Target Market:** Large enterprises across 30+ industries.

**Notable Customers:** Walmart, Nike, Estee Lauder, Starbucks, Nestle, Google, Sony, Samsung, PepsiCo, Amazon, Caterpillar, Bridgestone, Prada, T-Mobile, Levi Strauss

**Differentiators:**
- Only vendor recognized as "Customers' Choice" in 2025 Gartner Peer Insights for Supply Chain Planning
- Gartner Magic Quadrant Leader (3 consecutive years); 4.7/5 rating (highest among major players)
- Agentic AI grounded in enterprise context

**Customer Results:** EchoStar: 70% inventory reduction ($500M to $200M)

**Gaps/Weaknesses:**
- Limited algorithmic transparency ("black-box" optimization)
- Complex navigation; high customization risk
- Pricing not suited for small businesses

**Pricing:** Not publicly disclosed; estimated $500K-millions annually.

**Competitive Relevance to TransImpact:** Low direct overlap. Enterprise-priced.

---

### 9. Flowlity

**Product:** Flowlity AI-Powered Supply Chain Management

**Company Overview:**
- Founded: October 2018 (Paris, France); Employees: 20-50; Funding: ~€6-7M; Offices: 5 in Europe

**Positioning:** "Your supply chain on autopilot."

**AI Tier: Tier 2** *(AI Agents Suite with 6 autonomous agents exhibits Tier 1 characteristics in the execution layer as of 2025. Probabilistic forecasting remains the structural core. Tier 2 with Tier 1 characteristics.)*

**Full Product Scope (updated April 2026):**

*AI Agents Suite (new, verified April 2026):*
Six named autonomous agents:
- Anomalies Agent: Flags and replaces stock-outs, promotional spikes, one-off outliers, launch and end-of-life noise.
- Forecast Agent: Ensemble of statistical and ML models tuned per SKU. Continuous back-testing with MAE and RMSSE dashboards. Claims forecast accuracy gains of up to +25 pp vs. baseline.
- Similarity Agent: Embeddings on product names and descriptions, numerical and categorical distance scoring. Top-5 similar SKUs with confidence %. Enables reliable demand curves on day one of NPI launch.
- Planning Agent: Nightly optimization respecting lead times, order frequencies, MOQs, lot sizes, full-truck loads, multi-echelon safety stocks, service-level and cost targets.
- Simulation Agent: Automated inventory strategy simulations.
- Pricing/Promotions agents: Simulate pricing and promotional scenarios with supply chain impact.
Customer quote: "With Flowlity's agents we slashed wastes by 18% and cut planning time by 5." (Supply Chain Director, Global Cosmetics Brand)
*Source: [WEB-APR]*

*Flowlity Lite (new, April 2026):* SMB tier for sub-50 employee businesses. Connects to ERP in days. Direct competitive motion into Netstock and StockIQ territory.

*Demand Management:* AI-native probabilistic forecasting with confidence intervals; Demand Sensing; external data integration (weather, macroeconomic indicators, POS data)

*Revenue Optimization:* Pricing Optimization, Promotion Management, Assortment Planning (SOON)

*Inventory Management:* Supply Planning, Supply Order Management, MEIO, DRP, Store Replenishment

*Production Planning:* Production Planning & Capacity, MRP with constrained BOM, Production Scheduling (SOON)

*Supply Chain Strategy:* S&OP / IBP, Strategic Simulation, Dashboards & Analytics, Supplier Collaboration

**ERP Integrations:** SAP, Microsoft Dynamics, Odoo, Cegid, Sage

**Target Market:** SMB to Enterprise across retail & e-commerce, manufacturing, wholesale distributors, spare parts management. Primarily European customer base.

**Notable Customers:** Danone, La Redoute, Saint-Gobain, Camif, Hutchinson, Thales, BorgWarner, EDF

**Differentiators:**
- Gartner Cool Vendor 2025 in Supply Chain Management
- 4.9/5 rating on G2
- AI-native probabilistic forecasting
- Free trial available
- Explicitly positions against Slimstock with published comparison table

**Customer Results:**
- Saint-Gobain Sekurit: +15% forecast accuracy, 9.25% inventory reduction, service level up to 97.2% *(current headline case)*
- Magotteaux: 13% lower inventory value, 22% lower stock coverage, 8% reduction in stockouts *(confirmed real customer)*
- La Redoute: 50% reduction in packaging stock, €78,000 annual savings
- Danone: 28-40% inventory reduction **(simulation-based, not independently audited; no longer Flowlity's lead case)**

**Gaps/Weaknesses:**
- Algorithm transparency improving but still not at Avercast's named-model audit trail depth. Upgraded from ✗ to ~ on explainability.
- ERP integration list narrower than Netstock (5 ERPs vs. 25+)
- Primarily European customer base and operations
- Production scheduling still marked as "SOON"

**Pricing:** Not explicitly stated; free trial available; custom quotes.

**Competitive Relevance to TransImpact:** Moderate and increasing. Full SCP suite scope makes them more of a direct platform competitor. Probabilistic forecasting is live where Avercast has it at 2027+ on the roadmap. European-heavy base still limits immediate US deal overlap, but Gartner Cool Vendor 2025 recognition increases US visibility.

---

### 10. ToolsGroup

**Product:** SO99+ (Service Optimizer 99+) and Decision Hub

**Company Overview:**
- Founded: 1993 (Boston, MA; origins in Milan, Italy)
- CEO: Sean Elliott (became CEO February 2025, replacing Inna Kuznetsova)
- Customers: 400+ companies across 45 countries

**Positioning:** "Embrace unpredictable demand with advanced planning." Moving toward "decision-centric planning" framing aligned with Gartner.

**AI Tier: Tier 2 (bordering Tier 1 with Decision Hub)**

**Key Capabilities:**

*Probabilistic demand planning (core architecture):* SO99+ offers "multiple potential outcomes along with their probability of occurrence." Service levels are optimized against stochastic demand and lead time variability per SKU. Named ML technique: LightGBM (light gradient-boosting machine) confirmed in SO99+ v8.60 (Feb 2023) — most technically credible ML claim among mid-market competitors because the method is named and independently known.

*Service-level-driven inventory optimization:* Rather than flat safety stock rules, SO99+ assigns target service levels per SKU family, then optimizes allocation to hit those targets across the portfolio.

*Decision Hub (April 2024):* Virtual situation room for asynchronous stakeholder collaboration. Scenario Analyzer comparing baseline vs. multiple scenarios. GenAI chatbot integrated via Microsoft Azure OpenAI (beta at launch).

*PriceAI Integration (December 2025):* SO99+ integrated with PriceAI for inventory-aware demand shaping. Creates a closed-loop system where pricing decisions inform demand forecasts, which inform inventory positions. "Industry's first end-to-end solution that unifies demand shaping, probabilistic planning, and supply optimization."

*Agentic AI claims (December 2025):* "Pioneering agentic user experiences and AI co-pilots that enable planners to express business intent while the agents run the scenarios, explain the drivers, and recommend the optimal actions." Claims are positioning-stage; no named customer evidence of agentic deployment yet.

*S&OE (new, December 2025):* "Identify unexpected events as they emerge, instantly quantify their financial impact, and rebalance plans within minutes."

**Target Market:** Mid-market to enterprise across distribution, retail, manufacturing, and life sciences.

**Named Customer Results (sourced):**

*Thule (consumer goods, 75,000 SKU/locations, 140 countries):* Service level improved from below 80% to 92% in 2 years. Multi-year global rollout (2010-2015).

*Lubinski (Israel auto spare parts distributor, 20K+ SKUs):* Inventory levels 20-30% lower without compromising 96-97% service level. €1.5M first-year savings. Planning reduced from 2 full-time to 1 part-time planner. SO99+ described as "fully automated and self-driving."

*Amplifon (retail medical devices, 2,100+ stores, 22 countries):* Inventory cut by 18%; obsolescence cut by 40%.

*American Tire Distributors (Sarah Voorhees, VP Demand and Inventory Planning):* "ToolsGroup SO99+ improved the accuracy of our forecasts for slower moving items by 5-10%."

**New Customers (April 2026):** Essilor Luxottica, Harley Davidson (confirmed running SO99+), Levapan (Latin America food manufacturer, partnership February 2026).

**Key Differentiators:**
- Probabilistic inventory optimization is live and proven, not on a roadmap
- Named, auditable customer results across manufacturing, distribution, retail
- Decision Hub: async scenario collaboration
- Demand sensing at POS/channel level
- LightGBM named ML technique (most technically credible ML claim in mid-market set)
- Gartner MQ inclusion (March 2026) for Discrete Industries

**Gaps/Weaknesses:**
- Implementation complexity; Thule case references multi-year global rollout
- GenAI chatbot still beta; agentic AI claims are positioning-stage with no named customer evidence
- Less name recognition in US mid-market than GAINS or Netstock

**Pricing:** Not publicly disclosed.

**Competitive Relevance to TransImpact:** High. Most likely competitor winning deals where buyer cares about probabilistic inventory optimization with real proof. PriceAI integration gives ToolsGroup a demand shaping story no other mid-market competitor has. However, inventory-aware pricing requires deep pricing data integration that most mid-market buyers ($50M-$500M) don't have instrumented yet.

---

### 11. FirstShift AI

**Product:** Firstshift Platform (including Firstshift AI Copilot)

**Company Overview:**
- Website: firstshift.ai; Company size, founding date, and funding: not publicly disclosed as of March 2026
- Named customer: Blue Diamond Growers (demand sensing)

**Positioning:** "An intelligent forecasting copilot that delivers real-time, AI-powered demand predictions without complex implementation or heavy resources." Also offers Supply Chain Planning as a Service (SCPaaS).

**AI Tier: Tier 2**

**Critical note:** Original assessment based solely on demand forecasting product brief significantly underestimated FirstShift. They are a full SCP platform, not a point solution.

**Full Product Scope (confirmed):**

*Demand Management:* AI-powered forecasting; hierarchical and attribute-based planning; scenario planning with financial impact; NPI and end-of-life lifecycle planning; external signal integration (POS data, syndicated data, market trends, economic indicators, weather); demand sensing.

*Forecasting model library:*
- Statistical: ARIMA, SARIMA, ETS, STLF, AutoRegressive, Holt Winters, Theta
- Intermittent: Croston's Method, SBA, TSB
- ML/Deep Learning: Linear Regression, XGBoost, LightGBM, KNearestNeighbors, LSTM, NBEATS, Prophet, NeuralProphet
- Automated model selection via Deep Neural Network (Augmented KATS)
- Multiple outlier detection methods: IQR, Isolation Forest, DBSCAN, Z-Score
- Probabilistic forecasting pipeline confirmed

*Supply Planning, S&OP/IBP, Network Visualization/Digital Twin, Supplier Performance and Collaboration:* Full suite confirmed from UI screenshots and product pages.

*Firstshift AI Copilot (GenAI):* Natural language query; autonomous anomaly detection, bias correction, and model recalibration.

*Forecast Agent (new, April 2026):* Autonomous model recalibration — closer to agentic forecasting than the Copilot.

*AI-Powered Diagnostics (new, April 2026):* Natural language interface for supply chain performance analysis. Executive audience. Separate product from the GenAI Copilot.

*Updated full product nav (live, April 2026):* Demandshift, Forecast Agent, Gen AI-powered Copilot, Demand Sensing, Demand Planning, Inventory and Replenishment Planning, Supply Planning, S&OP, IBP, SCPaaS, AI-Powered Diagnostics.

*Alloy.ai Partnership (November 2025):* Access to POS, inventory, and pricing data across 400+ retailers and external data providers at SKU and store-level granularity. Significantly strengthens external signal integration and demand sensing.

**Target Market:** Enterprise supply chain professionals across CPG, Food & Beverage, Agriculture, Industrial, Apparel, Consumer Electronics, Life Sciences (added 2026).

**Implementation Claim:** <6 weeks to go-live, guaranteed, fixed fee (Demandshift). Previously documented as "4 weeks" — live site states "<6 weeks." Results in 60 days.

**SCPaaS:** Managed service model where FirstShift augments or runs planning on behalf of the customer. No direct equivalent in the full competitor set.

**Named Customer Results:**
- Blue Diamond Growers: 30% forecast accuracy improvement claimed (not independently verified). Three additional unnamed customer quotes on live site, including: "We sought an innovative partner to complement SAP IBP" (Leading Food Company CEO) — suggests agent-on-existing-systems motion similar to ketteQ.

**Key Differentiators:**
- Full SCP platform in a single product
- ML/deep learning model library includes LSTM, NBEATS, NeuralProphet
- Probabilistic forecasting pipeline confirmed
- External signal integration strengthened by Alloy.ai (400+ retailers)
- SCPaaS model: only competitor offering fully managed planning as a service
- <6-week guaranteed implementation (Demandshift, fixed fee)
- Forecast Agent: autonomous model recalibration

**Gaps/Weaknesses:**
- Company size, founding, and funding undisclosed — longevity risk for mid-market buyers
- Blue Diamond Growers remains the only named customer; three unnamed quotes suggest broader base but no quantified proof beyond Blue Diamond
- Black-box tension: markets accessibility to non-experts while deploying LSTM, NBEATS, NeuralProphet
- Strongest ML selection claim is in datasheet, not on live product pages

**Pricing:** Not publicly disclosed.

**Competitive Relevance to TransImpact:** Very high and increasing. Most direct AI-native platform competitor in the mid-market sweet spot. SCPaaS model specifically competes with the ProS implementation model by selling outcomes instead of software. Forecast Agent and AI Diagnostics expand their platform scope significantly. The Alloy.ai partnership strengthens demand sensing claims. The SAP IBP customer reference suggests an alongside-existing-systems motion similar to ketteQ.

---

## Competitive Positioning Map

### AI Capability Tiers by Market Target

```
                    SMB          Mid-Market         Enterprise
                 ─────────────────────────────────────────────
Tier 1
(Agentic AI)                    GAINS               Kinaxis
                                ketteQ              o9 Solutions
                                                    Blue Yonder

Tier 2
(AI-Native /     Flowlity       ToolsGroup
Probabilistic)   (Lite)         FirstShift AI
                                Flowlity (Tier 1 characteristics in execution layer)

Tier 3           
(AI-Enhanced)    StockIQ        Netstock (approaching Tier 2)
                 Netstock       Slimstock

TransImpact                     Avercast
Target Position                 (Tier 3 today,
                                moving toward Tier 2)
```

### By Industry Strength

| Competitor | Manufacturing | Distribution | Retail | CPG/F&B | Service Parts | Pharma/Healthcare |
|---|---|---|---|---|---|---|
| GAINS | ✓✓ | ✓✓ | ✓ | ✓ | ✓✓ | |
| Netstock | ✓✓ | ✓✓ | ✓✓ | ✓✓ | | |
| ketteQ | ✓✓ | ✓✓ | | | ✓✓ | ✓ |
| ToolsGroup | ✓✓ | ✓✓ | ✓✓ | ✓ | | ✓✓ |
| FirstShift AI | ✓✓ | ✓ | ✓ | ✓✓ | | ✓ |
| Flowlity | ✓ | ✓✓ | ✓✓ | ✓✓ | ✓ | |
| Slimstock | ✓✓ | ✓✓ | ✓✓ | ✓✓ | | |
| Kinaxis | ✓✓ | ✓ | | | | ✓✓ |
| Blue Yonder | ✓ | ✓ | ✓✓ | ✓ | | |
| o9 | ✓✓ | ✓ | ✓✓ | ✓✓ | | ✓ |
| TransImpact | ✓✓ | ✓✓ | ✓ | ✓✓ | | ✓ |

### Implementation Speed Comparison

| Competitor | Claimed Implementation | Notes |
|---|---|---|
| FirstShift AI (Demandshift) | <6 weeks, guaranteed, fixed fee | Corrected from "4 weeks;" live site verified April 2026 |
| Flowlity | "A few weeks" | Flowlity Lite: "connects to ERP in days" |
| Netstock | 90 days or faster | Live within days of ERP transition (Trim-Tex case) |
| GAINS | As fast as 8 weeks | Franklin Sports took 9 months |
| StockIQ | 10-14 weeks | White-glove implementation |
| ketteQ (agent-only) | 4-8 weeks | PPF confirmed 6 weeks; corrected from 4-6 weeks |
| ketteQ (full platform) | 3-6 months | Per Oslo brief November 2025 |
| Slimstock | 2-4 months | Results in 6 weeks post-launch |
| ToolsGroup | Multi-year for global deployments | Thule: 2010-2015 global rollout |
| Kinaxis (RapidStart) | As little as 12 weeks | Enterprise only |

---

## Key AI Discrepancies (Marketing vs. Evidence)

| Competitor | Claim | Discrepancy | Source |
|---|---|---|---|
| Netstock | AI Opportunity Engine | Early reviews (pre-2025) cited ~50% actionability rate; post-AI Pack (Aug 2025) evidence is more favorable. Verify source recency before using. | User reviews [CDB]; [WEB-APR] |
| Flowlity | 28-40% inventory reduction (Danone) | Simulation-based, not independently audited. No longer Flowlity's lead case; Saint-Gobain Sekurit and Magotteaux are current headline proof. | [CDB]; [WEB-APR] |
| ketteQ | Explainable, auditable AI (Oslo) | Oslo is November 2025 — claims are brand new and unproven in practice at scale. PPF is the first named customer proof for the agent model. | Oslo brief [PDF]; [WEB-APR] |
| FirstShift AI | 30% forecast accuracy improvement | Blue Diamond Growers case not independently verified; three additional unnamed customer quotes suggest broader base but no quantified results beyond Blue Diamond | [WEB]; [WEB-APR] |
| Kinaxis | AI/automation capabilities | "Data is not real time, or consistent" per user reviews; AI claims lack technical substantiation | User reviews [CDB] |
| GAINS | "Unpredictable" reliability | User reviews cite data integrity concerns and no alerts when batch jobs fail | User reviews [CDB] |
| Slimstock | Advanced AI claims | Probabilistic output not independently confirmed. Independent review (Lokad, Nov 2025) recommends pressing for method details and reproducible evidence. | [WEB-APR]; Lokad review Nov 2025 |

---

## Capability Gap Matrix vs. TransImpact/Avercast

| Capability | Avercast Today | Gap Competitors | Roadmap Status |
|---|---|---|---|
| Probabilistic forecasting | Not available | Flowlity, ToolsGroup, ketteQ, FirstShift AI; Slimstock claims unconfirmed | 2027+ (Beyond) |
| Middle-out forecasting | V7.5 only; V8 in-flight | Netstock (live), Flowlity (live) | V8 in-flight |
| External signal integration | Not available | Flowlity, GAINS, FirstShift AI (+ Alloy.ai, 400+ retailers), ketteQ | Not on roadmap |
| Agentic AI / autonomous decisions | Not available | GAINS, ketteQ, Kinaxis, o9, Blue Yonder, Flowlity (AI Agents Suite); Slimstock (data management branding only) | Not on roadmap |
| GenAI copilot / natural language query | Not available | FirstShift AI, ketteQ (Oslo), ToolsGroup (Decision Hub), GAINS (DEO Agent) | Not on roadmap |
| Weekly forecasting | Not available | Netstock (live) | NEXT |
| Scenario planning beyond S&OP | S&OP module only | GAINS, ketteQ, ToolsGroup (+ PriceAI), FirstShift AI, Flowlity (Simulation Agent) | Beyond |
| Forecast Orchestration (chain-based) | In-flight (PRD v5) | No direct mid-market equivalent | In-flight |
| Explainable AI (named models, audit log) | Live | No equivalent depth. Flowlity improving (~). ketteQ Oslo claims explainability but unproven at scale. | Live — **competitive advantage** |
| 340+ statistical model library | Live | Most competitors have fewer named models | Live — **competitive advantage** |
| Demand sensing | Not available | FirstShift AI (+ Alloy.ai), Flowlity, ToolsGroup, ketteQ | Not on roadmap |
| Network design / Cost-to-Serve | Not available | GAINS, ketteQ (Digital Twin), FirstShift AI (Digital Twin) | Not on roadmap |

---

## Competitor-Specific TransImpact Opportunity Notes

**Against Netstock:** Close the middle-out parity gap when V8 ships. Lead with Avercast's named, auditable model transparency vs. Netstock's opaque Pivot Forecasting engine. Counter "not overly complicated" positioning with "expert-level forecasting your whole team can own." Watch Netstock's tariff GTM motion and benchmark report as thought leadership plays. Netstock is a feeder competitor — outgrown customers are natural Avercast prospects.

**Against GAINS:** GAINS is moving upmarket (L'Oréal). Lead with TransImpact's implementation expertise and ProS team as the practical, accessible alternative.

**Against FirstShift AI:** Most direct positioning threat. Their SCPaaS model requires a specific counter-narrative: "Software your team can own and operate, with practitioners behind you." Company longevity is an unresolved risk for a mid-market buyer. Verify their implementation claims in deals — live site says <6 weeks guaranteed (fixed fee), not 4 weeks.

**Against ketteQ:** Monitor agent model as an installed-base threat. ketteQ now positions as an agent company first (agents lead the website nav). They publicly name SAP, Oracle, Blue Yonder, Logility, and Kinaxis as compatible systems. PPF is the first named customer proof for agent-on-existing-systems (6 weeks, 13% capacity utilization improvement, $8M cost reduction). Confirm CRM environment early in deals.

**Against Flowlity:** Probabilistic forecasting gap is real and growing. Bridge with scenario planning expansion in S&OP. Flowlity's explainability improving but does not match Avercast's named-model audit trail depth. Attack that gap directly. European-heavy base still limits immediate US deal overlap.

**Against ToolsGroup:** Acknowledge the probabilistic gap honestly; position roadmap. Lead with ProS practitioner model vs. ToolsGroup's longer, more complex implementations.

---

## Key Themes Across Competitors (Updated April 2026)

1. **AI/ML is table stakes, but proof is not.** GAINS (Nucleus Research/Border States) and ToolsGroup (named, auditable multi-year customers) are the exceptions. Explainability is the new differentiator.

2. **Implementation speed is accelerating.** FirstShift (<6 weeks guaranteed), Flowlity ("few weeks," Lite in "days"), GAINS (8 weeks), Netstock (90 days), ketteQ agent-only at 4-8 weeks (PPF confirmed 6 weeks).

3. **Probabilistic forecasting is moving from differentiator to expectation.** Flowlity, ToolsGroup, ketteQ, and FirstShift all have it. Avercast does not until 2027+. Bridge messaging is needed now.

4. **Agentic AI is the emerging battleground.** GAINS, ketteQ, Kinaxis, o9, Blue Yonder, and Flowlity all have named agentic products. Whether mid-market buyers will demand it in the next 12-24 months is the key question.

5. **The agent-on-top-of-existing-systems model is the new installed base threat.** ketteQ publicly names SAP, Oracle, Blue Yonder, Logility, and Kinaxis as compatible systems (PPF as named proof). FirstShift's SAP IBP customer reference suggests a similar alongside-existing-systems motion.

6. **SCPaaS (FirstShift) introduces a new competitive motion.** Selling planning outcomes rather than planning software targets buyers who can't or won't hire dedicated planning staff.

7. **Mid-market buyers are squeezed between accessible-but-shallow (Netstock) and sophisticated-but-complex (GAINS, ToolsGroup).** The white space is expert-level forecasting accessible to non-experts — transparent, practitioner-supported, and proven.

8. **ERP transition moments are high-value competitive entry points.** Netstock's Trim-Tex case (live within days of ERP switch) illustrates the pattern. TransImpact should have a specific ERP transition motion.

9. **Thought leadership is becoming a competitive weapon.** Netstock's 2025 Benchmark Report, GAINS' agentic AI category-definition page, and Flowlity's Gartner Cool Vendor positioning are all active GTM motions that shape buyer expectations before a deal starts.

---

## Gartner Recognition Summary (2024-2026)

| Vendor | Recognition |
|---|---|
| Kinaxis | Magic Quadrant Leader (11 consecutive years) |
| Blue Yonder | Triple MQ Leader (WMS, TMS, SCP) |
| o9 Solutions | MQ Leader + Customers' Choice 2025 |
| GAINS | MQ Visionary (2024); SPARK Matrix 2025 SCND Leader; Frost & Sullivan 2025 AI/ML Innovation Award |
| ToolsGroup | Included in 2026 Gartner MQ for SCP: Discrete Industries (confirmed March 18, 2026) |
| Slimstock | MQ Inclusion |
| ketteQ | Cool Vendor 2023 |
| Flowlity | Cool Vendor 2025 |
| Netstock | G2 Leader in eight categories (Winter 2023) |
| FirstShift AI | No Gartner recognition documented |

---

## User Ratings Comparison

| Vendor | Gartner Peer Insights | G2 Rating | Notes |
|---|---|---|---|
| o9 Solutions | 4.7/5 | 4.2/5 | |
| Flowlity | N/A | 4.9/5 | Limited reviews |
| ketteQ | 4.9-5.0/5 | N/A | Small sample size (21+) |
| Slimstock | 4.7/5 | N/A | 56+ reviews |
| Blue Yonder | 4.5/5 | N/A | 249+ reviews |
| Kinaxis | 4.3/5 | 4.3/5 | 181+ reviews |
| Netstock | N/A | 4.5/5 | 100+ reviews |
| GAINS | 5.0/5 (limited) | 4.5/5 | Small sample; Border States ROI independently verified by Nucleus Research |

---

## Avercast Competitive Moats (April 2026 Analysis)

Six identified moat areas, ranked by strength and near-term feasibility:

### 1. Explainability as a Trust Layer (strongest, highest priority)
Avercast has named models, a full audit log, forecast waterfall, and MAPE/bias per SKU — all live today. Every major AI-native competitor is a black box to planners. Flowlity, FirstShift AI (LSTM/NBEATS/NeuralProphet), and ketteQ (pre-Oslo) all deploy sophisticated models without exposing logic at the planner level. Oslo (Nov 2025) adds explainability claims but they are brand new and unproven at scale. Counter-positioning: "Our algorithm selection is auditable; theirs is a black box that happens to call itself AI." This moat compounds with time-in-platform — every month a planner explains a forecast to their VP using Avercast's audit trail, switching cost grows. **Time to compound: 12-18 months. Feasibility: High — it exists today.**

### 2. Forecast Orchestration Switching Costs
Forecast Orchestration (PRD v5, in-flight) — chain-based assignment of forecasting methods to SKU groups — has no direct mid-market equivalent confirmed across all 11 competitors assessed. Over time customers build dozens of named chains reflecting their specific business logic, seasonal patterns, and supplier dynamics. That configuration cannot be exported and re-imported into a competitor's system. Same mechanism that makes Salesforce workflows sticky. **Time to compound: 18-36 months. Feasibility: Medium — requires shipping and adoption.**

### 3. ProS Expertise Encoded as Product Defaults
ProS team has seen hundreds of mid-market manufacturing and distribution planning scenarios. If encoded into the product rather than delivered through implementation, it becomes proprietary — no competitor can replicate it without the same depth of mid-market practitioner experience. **Time to compound: 24-36 months. Feasibility: Medium — requires process investment.**

### 4. Accuracy Benchmarks by Vertical (data moat)
Avercast has real production data from mid-market manufacturing and distribution at scale. No competitor can publish "average MAPE improvement for mid-market F&B distributors with 5,000-15,000 SKUs after 12 months on platform" because they don't have that data. **Time to compound: 24-36 months. Feasibility: Medium — requires data governance and publishing commitment.**

### 5. Right-Sized Positioning for Non-Experts
Structural positioning moat. Enterprise AI is getting more sophisticated and harder to operate without dedicated planning talent. The $50M-$500M buyer with two planners is underserved and growing. Netstock is too shallow for complex environments. GAINS is moving upmarket. This moat requires resisting the temptation to chase enterprise features that erode mid-market accessibility. **Time to compound: Ongoing. Feasibility: High — it is a product philosophy decision.**

### 6. ImpactExchange as Ecosystem Infrastructure (long-horizon)
If ImpactExchange ships and expands beyond inbound connectors, it has potential to become the canonical integration standard for mid-market SCP data. **Time to compound: 36-60 months. Feasibility: Low currently — requires BD investment.**

---

*Document compiled by Bailey (TransImpact Product) with Claude, March 2026. Updated April 2026 with live website verification.*
*Next recommended refresh: June 2026 or when a competitor makes a major announcement.*
*Not for external distribution — internal competitive intelligence only.*
