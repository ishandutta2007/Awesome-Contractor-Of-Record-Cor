# Awesome-Contractor-Of-Record-Cor

# Awesome-Contractor-Of-Record-Cor

## Top Contractor of Record (COR) Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Misclassification Liability Transfer, Global Contractor Compliance & Self-Hosted Classification Analysis*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Contractor of Record (COR)** services. These offerings help organizations engage independent contractors without carrying the legal and financial burden of misclassification risk—covering everything from full-service COR providers that legally engage contractors and assume liability to open-source classification frameworks that document risk before engagement.

**Examples** include Deel Contractor of Record, Remote, Papaya Global, Multiplier, Rippling, and Oyster (the category leaders).

**Open-source emphasis**: This section highlights every major active project for self-hosted contractor classification, open-source compliance analysis, and community-driven risk documentation—ideal for organizations seeking to understand their exposure before engaging commercial COR platforms. The open-source landscape is genuinely thin: **Claude for Legal's Worker Classification skill** provides a structured, jurisdiction-aware classification framework , but **no open-source project can provide COR liability transfer** because it requires regulated legal entities and capital reserves.

Contributions welcome! Open an PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-products)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Deel Contractor of Record](https://www.deel.com/pricing/)**  
  **The most comprehensive COR service with AI-powered classification checks.** **Contractor of Record starting at $325 per contractor per month** . **Deel legally engages the contractor and assumes misclassification liability** . Includes **classification review, AI scope check, localized contracts signed by Deel, and compliance document collection** . **AI misclassification assessment claims >90% accuracy** . Best for organizations wanting complete risk transfer with a proven global platform.

- **[Remote Contractor of Record](https://remote.com/pricing)**  
  **COR with uncapped indemnity and transparent tiered pricing.** **Contractor of Record from $325 per contractor per month** with **uncapped indemnity** . **Remote directly engages the contractor** and takes on compliance responsibility . Includes **AI-powered tools to reduce misclassification risks** and **IP Guard for intellectual property transfer** . Best for organizations wanting explicit uncapped protection with a platform that also offers a lower-cost self-managed tier.

- **[Papaya Global Contractor of Record](https://www.papayaglobal.com/pricing/)**  
  **The lowest per-contractor COR entry point among major providers.** **COR starting from $199 per contractor per month** . Includes **liability coverage, compliant hiring in 160+ countries, auto-generated country-specific contracts, and in-country experts** . **No deposit required** . Best for organizations wanting liability transfer at a lower price point than Deel or Remote.

- **[Multiplier Contractor of Record](https://www.usemultiplier.com/pricing)**  
  **COR with transparent published pricing.** **$400 per contractor per month (billed annually)** plus compliance-mandated add-ons and implementation fees as applicable . Includes **worker classification, multi-currency and crypto payments, and 24/5 support from local HR and legal experts** . Best for organizations wanting a clear published rate without a sales call.

- **[Rippling Contractor of Record](https://www.rippling.com/en-AU/products/payroll/contractor-of-record)**  
  **COR integrated into a unified HR and IT platform.** **Rippling engages contractors on your behalf and takes on responsibility for compliance and liability** . Includes **proactive protection via eligibility criteria and annual classification screenings**, **tailored local agreements vetted by legal counsel**, and **contractor relationship audits** . **600+ integrations** with existing HR and IT systems . Best for organizations already using Rippling for employee management wanting contractors on the same platform.

- **[Oyster Contractor Management Plus](https://www.oysterhr.com/pricing)**  
  **Capped indemnity protection rather than full COR.** **$29 per contractor per month** for Global Contractors; **Contractor Management Plus provides indemnity coverage up to $100,000 per contractor and $1 million per client** . **30 days free** on contractor plan . **No uncapped COR tier**—Oyster does not offer a full Contractor of Record service like Deel, Remote, or Papaya . Best for organizations wanting protection with defined caps at a lower price point.

## Open-Source GitHub Projects

- **[Claude for Legal – Worker Classification Skill](https://github.com/anthropics/claude-for-legal/blob/9cecd91b/employment-legal/skills/worker-classification/SKILL.md)**  
  **The most structured open-source framework for pre-engagement classification analysis.** **Part of Anthropic's claude-for-legal repository** . **Prospective-only hard gate**: if the engagement already exists, the skill stops and directs to counsel—existing arrangements are privileged analysis, not a tool exercise . **Jurisdiction-aware tests**: walks the applicable classification tests (ABC test, economic-realities, common-law right-to-control, or purpose-specific statutory tests) and flags where different purposes (federal payroll tax, FLSA, state wage/hour, unemployment, workers' comp) yield different answers . **Classification output** states the most accurate classification (IC, Employee, Vendor/SOW, Staffing Agency) and flags gaps between intended structure and facts . **Best for legal teams and operations leaders** wanting a rigorous, documented classification analysis **before** engaging a contractor—not a substitute for counsel or COR liability transfer, but a structured way to surface risk early.

- **No open-source COR liability transfer exists** — **Contractor of Record is inherently a regulated financial and legal service** that requires a licensed entity in each jurisdiction to engage workers and absorb liability. No open-source project can provide this because liability assumption requires capital reserves, legal entities, and regulatory compliance that cannot be replicated by software alone.

### Additional Strong Open-Source Options

- **Sudohired** — **Self-hosted AI recruiting agent** converted to open-source/plug-and-play model in May 2026. Removed all monetization and admin gating to ship a free, self-hosted autonomous recruiting agent . **Not a COR tool**—it handles candidate sourcing and hiring, not contractor compliance or liability transfer. Best as a reference for open-source HR tooling patterns.

**Frameworks for building custom systems**: The open-source path to COR is **analysis before engagement, not liability transfer**. Use **Claude for Legal's Worker Classification skill** to run jurisdiction tests and document your classification rationale before signing a contractor agreement. If risk exposure remains unacceptable after analysis, commercial COR services (Deel, Remote, Papaya) are the only way to transfer liability—no open-source alternative exists because liability assumption requires regulated legal entities and capital reserves.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Contractor misclassification carries severe legal and financial penalties including back taxes, unpaid benefits, fines, and reputational damage. **Misclassification is determined by the reality of the working relationship, not the contract**—regulators examine control over schedule, equipment, exclusivity, and integration into the business . **No tool or contract template eliminates this risk**; only liability transfer through a regulated COR service does.
- **COR pricing varies significantly across providers.** **Deel and Remote both start at $325 per contractor per month** for COR with liability transfer . **Papaya starts at $199** . **Multiplier charges $400** billed annually plus implementation fees . **Oyster does not offer full COR**—its Plus tier caps indemnity at **$100K per contractor and $1M per client** . **Remote's lower tiers** ($29 Contractor Management, $99 Plus) provide self-managed compliance with limited or no liability transfer . **No open-source project can replace COR liability transfer**—Claude for Legal's skill provides analysis, not protection. **Validate whether you need analysis (open-source), capped indemnity (Oyster Plus, Remote Plus), or uncapped liability transfer (Deel, Remote, Papaya COR)** before committing.

---

**Made for operations leaders, legal teams, and organizations managing global contractor risk.**  
Let's make Contractor of Record services more transparent, documented, and risk-aware.
