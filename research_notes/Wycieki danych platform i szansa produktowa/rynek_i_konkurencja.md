# Market and competition: security products consumer platforms (streaming, e-commerce, SaaS) buy to prevent data breaches and account takeover (as of Dec 2026)

Method note: about 18 tool calls, mostly web searches plus two vendor-page fetches. Gartner and Infosecurity Magazine pages returned HTTP 403, so some Gartner figures below come from secondary blogs citing Gartner and are marked as such. Several prices come from third-party comparison sites, not vendor pages, and are flagged. Syndicated market-size reports disagree with each other by up to about 5x.

## 1. Categories and leading vendors

### Takeaway
The market splits into about eight categories. Two sit at the consumer-facing login and customer layer: (a) bot, credential-stuffing and account-takeover (ATO) protection, and (b) customer identity (CIAM) and fraud. The rest protect the company's own estate: SaaS posture and OAuth integration risk, identity threat detection and response (ITDR), data security posture management (DSPM), secrets, leaked-credential and dark-web monitoring, and help-desk identity verification. Big platforms (Cloudflare, CrowdStrike, Palo Alto, Okta, Google) are absorbing the enterprise end of nearly every category through acquisitions.

### Cited Findings
**Bot, credential-stuffing and ATO protection**
- Vendors that appear in 2026 ATO and bot comparisons include DataDome, Arkose Labs, Castle, Fingerprint, HUMAN, Akamai, Cloudflare and Imperva — [Fingerprint: 13 best ATO detection tools 2026](https://fingerprint.com/blog/best-account-takeover-detection-tools/); [Guideflow bot management 2026](https://www.guideflow.com/blog/bot-management-software)
- Cloudflare gave leaked-credentials detection to all customers, including the Free plan, during its 2024 Birthday Week. It is on by default for Free plans. Free users mitigate manually with a suggested rate-limiting rule template. Some leaked-credential fields need the Enterprise plan — [Cloudflare docs: leaked credentials](https://developers.cloudflare.com/waf/detections/leaked-credentials); [Cloudflare: Stop ATO attacks (Free, Pro, Business)](https://developers.cloudflare.com/use-cases/solutions/stop-account-takeover-attacks/); [Cloudflare blog: ATO protection](https://blog.cloudflare.com/account-takeover-protection/)
- Cloudflare's leaked-credentials database draws on HIBP, the RockYou 2024 dataset and another third-party database — [Cloudflare changelog 2025-03-07](https://developers.cloudflare.com/changelog/2025-03-07-updated-leaked-credentials-database/)
- Bot Fight Mode is free but cannot be customised with exceptions. Super Bot Fight Mode needs the Pro plan or higher — [Cloudflare: Stop ATO attacks](https://developers.cloudflare.com/use-cases/solutions/stop-account-takeover-attacks/)
- Cloudflare has also announced "Account Abuse Protection" against fraudulent attacks from bots and humans. I saw the title only and did not fetch the details — [Cloudflare blog](https://blog.cloudflare.com/account-abuse-protection)
- DataDome's Account Protect is separate from Bot Protect and needs its own integration — reported by [Fingerprint 2026 comparison](https://fingerprint.com/blog/best-account-takeover-detection-tools/) (third-party)

**Customer identity (CIAM) and fraud**
- Twilio announced its acquisition of Stytch, a developer CIAM and "identity for AI agents" platform, on 30 Oct 2025 and completed it on 14 Nov 2025 — [Twilio](https://www.twilio.com/en-us/blog/company/news/twilio-to-acquire-stytch); [Stytch blog](https://stytch.com/blog/stytch-joins-twilio/)
- Sift, Okta/Auth0, Arkose and others: no pricing or recent news was retrieved in this pass (see Gaps).

**SaaS security posture management (SSPM) and SaaS-to-SaaS/OAuth risk**
- Main named players: AppOmni, Obsidian, Valence, Wing, DoControl and CrowdStrike Falcon Shield (formerly Adaptive Shield, which CrowdStrike acquired in 2023) — [guptadeepak.com Top 10 SSPM 2026](https://guptadeepak.com/tools/top-10-sspm-tools-2026/); [DoControl: AppOmni alternatives](https://www.docontrol.io/blog/top-10-appomni-competitors-and-alternatives)
- AppOmni is reported as private, with no acquisition found as of 2026-06-28 — [druce.ai vendor wiki](https://druce.ai/governance/wiki/vendors/appomni) (low-authority source)
- Obsidian announced "end-to-end SaaS supply chain security" on 22 Jan 2026 — [guptadeepak.com](https://guptadeepak.com/tools/top-10-sspm-tools-2026/) (secondary)
- The Salesloft Drift incident (UNC6395, 8–18 Aug 2025) shows the main risk this category addresses. Attackers used stolen OAuth and refresh tokens for the Drift–Salesforce integration to pull data. The API calls looked like normal integration traffic. Over 700 organisations were reportedly affected. Stale tokens from apps no longer in use left the door open. Salesforce and Salesloft revoked the tokens on 20 Aug — [Google Threat Intelligence](https://cloud.google.com/blog/topics/threat-intelligence/data-theft-salesforce-instances-via-salesloft-drift?e=48754805); [Unit42](https://unit42.paloaltonetworks.com/threat-brief-compromised-salesforce-instances/); [TechCrunch 2025-09-08](https://techcrunch.com/2025/09/08/salesloft-says-drift-customer-data-thefts-linked-to-march-github-account-hack/); [CSA](https://cloudsecurityalliance.org/articles/when-oauth-tokens-go-rogue-lessons-from-the-salesloft-drift-breach); [Varonis](https://www.varonis.com/blog/salesloft-drift-breach-and-saas-risk?hsLang=en)
- Root cause: the attackers first broke into Salesloft's GitHub account (from March 2025) and then reached Drift's AWS environment — [TechCrunch](https://techcrunch.com/2025/09/08/salesloft-says-drift-customer-data-thefts-linked-to-march-github-account-hack/)

**ITDR and identity security**
- Okta closed its acquisition of Axiom Security on 4 Sep 2025 (about $100M reported). Okta also agreed to buy Permiso Security in July 2026 (price undisclosed) — [greenabstracts substack](https://greenabstracts.substack.com/p/the-inconsistency-in-identity-acquisitions); [Security Boulevard 2026-12](https://securityboulevard.com/2026/12/ai-agents-in-2026-15-deals-a-new-mcp-and-what-broke/) (secondary)
- CrowdStrike signed to acquire SGNL on 8 Jan 2026 and closed on 20 Feb 2026. Its 10-Q shows $637.1M, against about $740M reported in the press — [CrowdStrike PR](https://www.crowdstrike.com/en-us/press-releases/crowdstrike-to-acquire-sgnl-to-transform-identity-security-for-ai-era/); [CrowdStrike 10-Q](https://www.sec.gov/Archives/edgar/data/0001535527/000153552726000025/crwd-20260430.htm)
- ServiceNow acquired Veza (identity access governance), reported at about $1–1.2B and closed March 2026 — [Security Boulevard](https://securityboulevard.com/2026/12/ai-agents-in-2026-15-deals-a-new-mcp-and-what-broke/) (secondary; values conflict)

**DSPM**
- Cyera raised a $540M Series E at a $6B valuation (June 2025) and a $400M Series F led by Blackstone at $9B (Jan 2026). A reported 2026 round was $600M at $12B, which is unconfirmed: one source says it closed, another says it was only in talks. A $1B Series H at a $20B valuation brought Cyera's 2026 funding to about $2.4B. Cyera also bought Oasis Security (non-human identity) for about $1B — [Cyera PR Series E](https://www.cyera.com/press-releases/ai-native-security-leader-cyera-doubles-customer-base-in-six-months-reaching-6-billion-valuation); [SecurityWeek $400M/$9B](https://www.securityweek.com/cyera-raises-400-million-at-9-billion-valuation/); [Calcalist $1B/$20B](https://www.calcalistech.com/ctechnews/article/r1uhtklzme); [Cyera Series H blog](https://www.cyera.com/blog/building-agentic-enterprise-security-brain)

**Leaked-credential and dark-web monitoring**
- SpyCloud does not publish prices. They are quoted per solution, and API pricing is tiered by query count — [SpyCloud pricing](https://spycloud.com/pricing/); [SpyCloud FAQ](https://spycloud.com/faqs/)
- Have I Been Pwned (HIBP) publishes full prices (see section 2). Its Pro tiers include stealer-log data and Pwned Passwords — [HIBP subscription](https://haveibeenpwned.com/subscription)
- Flare reportedly starts at about $417/month billed annually for SMB plans. This comes from a third-party guide and is unverified on Flare's site — [decryptiondigest pricing guide](https://www.decryptiondigest.com/blog/dark-web-monitoring-service-cost-pricing-guide)

**Help-desk social engineering and identity verification**
- Scattered Spider's core method is calling IT help desks while posing as staff to get password and MFA resets (CISA/FBI advisory, as summarised). Example: a US financial institution in September 2025 via help-desk social engineering and Entra ID resets — [startwithidentity.com](https://startwithidentity.com/breaches/scattered-spider-helpdesk-social-engineering/); [nhimg.org profile](https://nhimg.org/scattered-spider-threat-actor-profile); [decryptiondigest](https://www.decryptiondigest.com/blog/helpdesk-social-engineering-identity-verification-scattered-spider)
- Claim that Scattered Spider paid $1,000 bounties per successful help-desk vishing call, and that a "HelpDeskPhi" crew followed. This comes from a verification vendor and is unconfirmed — [fastpasscorp](https://www.fastpasscorp.com/blog/scattered-spider-help-desk-vishing-attacks-women/); [credentialflow](https://www.credentialflow.com/blog/helpdeskphi-help-desk-social-engineering)
- Named vendors in this niche include Nametag (vendor content) — [getnametag.com](https://getnametag.com/newsroom/helpdesk-social-engineering-how-to-prevent-it)

### Inferences
- The ATO category has a free floor: Cloudflare Free already gives leaked-credential detection and basic bot blocking. A new product cannot sell "basic credential-stuffing blocking" alone. It must sit above Cloudflare's free and Pro tiers (logic-aware ATO, post-login session anomalies, account sharing and resale, refund and promo abuse), or serve sites not behind Cloudflare.
- Every enterprise category is consolidating into platforms (CrowdStrike, Palo Alto, Okta, ServiceNow, Google). Standalone enterprise sales are getting harder, but the acquisitions show a real exit path for focused identity and SaaS-security startups (Axiom about $100M, SGNL about $640–740M, Stytch about $104M — see section 3).

### Gaps
- No pricing or recent news retrieved for Sift, Okta/Auth0 CIAM tiers, HUMAN, Akamai, Arkose (beyond a third-party estimate), GitGuardian, Varonis or third-party-risk tools (SecurityScorecard, UpGuard, BitSight). The search budget ran out.
- No status confirmed for Valence or Wing Security. Searches found no acquisition, but this is not proof that none happened.
- No funding data found for help-desk verification startups (Nametag, etc.) or for Castle and Obsidian.

## 2. Pricing levels, minimum contracts and SMB fit

### Takeaway
Pricing is two-tier. Self-serve, published-price tools sit at $0–$400/month: Cloudflare Free/Pro, Castle, Fingerprint, HIBP Core, and Flare per a third-party source. Enterprise tools are quote-only and, by third-party estimates, run from roughly $46k/year (DataDome entry) to about $250k/year (an Arkose benchmark). There is little in the $5k–$30k/year "mid-market with real ATO and fraud intelligence" band beyond HIBP Pro and DataDome's low end.

### Cited Findings
- **Castle**: a free tier and a $200/month Pro plan are reported. Another source mentions a shared $5/month API budget, roughly 1,000 risk checks — [Fingerprint comparison](https://fingerprint.com/blog/best-account-takeover-detection-tools/); [pickmysoft](https://pickmysoft.com/blog/best-account-takeover-prevention-software) (third-party; verify on castle.io)
- **Fingerprint**: Pro Plus at $99/month for 20,000 API requests — [Fingerprint blog](https://fingerprint.com/blog/best-account-takeover-detection-tools/) (vendor's own blog)
- **DataDome**: entry about $3,830/month. Advanced about $8,670, Premium about $10,160, Enterprise from about $13,270/month. No free plan. Account Protect is a custom quote. All figures are third-party, not from DataDome's site — [prosopo enterprise pricing compare](https://prosopo.io/compare/enterprise-bot-protection-pricing/); [comparebotprotection.com](https://comparebotprotection.com/) (Prosopo is a competitor, so there is possible bias)
- **Arkose Labs**: quote-based (site reputation, attack volume, scope). One comparison lists about $250,000/year as a benchmark, not a quote — [taskreports](https://taskreports.com/guides/best-ato-prevention-platforms/); [bestaccounttakeoverprevention.com](https://bestaccounttakeoverprevention.com/)
- **HIBP** (verified on vendor page, Dec 2026). Free tier for basic search, notifications, Pwned Passwords and monitoring of domains with up to 10 breached addresses. Core 1–5 cost $4.39–$319/month (10–1,000 RPM, own domains only). Pro 1–5 cost $379–$4,599/month (1,000–16,000 RPM, customer-domain monitoring, k-anonymity, stealer logs). High RPM costs $1,150–$5,833/month. Enterprise (white-label, real-time callbacks) is custom — [HIBP subscription](https://haveibeenpwned.com/subscription)
- **SpyCloud**: quote only, per solution. Workforce pricing is reportedly per employee per year (third-party) — [SpyCloud pricing](https://spycloud.com/pricing/); [decryptiondigest](https://www.decryptiondigest.com/blog/dark-web-monitoring-service-cost-pricing-guide)
- **Cloudflare**: leaked-credential detection is free. Super Bot Fight Mode needs Pro or higher. Enterprise Bot Management is separate (no price retrieved) — [Cloudflare docs](https://developers.cloudflare.com/use-cases/solutions/stop-account-takeover-attacks/)
- SSPM lists split tools "by business size", which shows vendors see SMB as a separate segment — [cyberpress SSPM by business size](https://cyberpress.org/sspm-tools-by-business-size-2/)

### Inferences
- SMB and mid-size platforms are well served for **raw signals** (Fingerprint, Castle, HIBP, Cloudflare) but poorly served for **turnkey outcomes**. That means someone who wires those signals into login, reset, session and support flows and runs the response. DataDome's roughly $46k/year entry and Arkose's six-figure deals price out a small streaming or e-commerce service. This is an inference from the price points above, not a documented survey.
- A plausible startup price band is about €200–€2,000/month, sitting between Castle/HIBP and DataDome. This is an estimate.

### Gaps
- No vendor-confirmed minimum annual contract values for DataDome, HUMAN, Akamai, AppOmni, Obsidian, Cyera or Varonis. Enterprise SSPM, DSPM and ITDR are generally sold by quote, and I found no reliable published floor.
- No G2 review analysis on SMB satisfaction was performed.

## 3. Market size, growth, funding and M&A

### Takeaway
Overall security spend is about $244–248B in 2026, growing about 11–12% (Gartner, partly via secondary sources). IAM is about $23B. Niche ATO and bot-management market estimates are small ($1–2B, with one outlier at $6B) but grow about 14–20% a year, and the reports disagree. 2025–26 was a record M&A period: Google–Wiz $32B, Palo Alto–CyberArk about $25B, ServiceNow–Armis $7.75B, plus many identity tuck-ins.

### Cited Findings
**Market size**
- Gartner: worldwide end-user information security spending of $213B in 2025 (press release title) — [Gartner PR 2025-07-29](https://www.gartner.com/en/newsroom/press-releases/2025-07-29-gartner-forecasts-worldwide-end-user-spending-on-information-security-to-total-213-billion-us-dollars-in-2025) (page returned 403; figure from title only)
- 2026 forecast: $244B with 11.6% constant-currency growth. A later 3Q26 update gives $247.5B for 2026 and $276.1B for 2027. IAM is $20.7B (2025) → $23.4B (2026) → $30.9B (2030), about 11.8% growth; another post says $23.1B and 11.4%. CSPM is growing about 33.4%. IAM for AI agents and workloads is excluded from the forecast — [softwarestrategiesblog 2026-04-01](https://softwarestrategiesblog.com/2026/04/01/top-10-fastest-growing-security-categories-gartner-2026-forecast/) (secondary, citing Gartner)
- ATO protection market estimates conflict: $1.38B (2025) → $4.32B (2033) at 15.3% CAGR; $1.85B → $8.54B (2034) at 18.5%; $1.63B → $5.35B (2034) at 14.2%; an outlier at $6.28B (2025) → $35.42B (2035) at 18.9% — [congruence](https://www.congruencemarketinsights.com/report/account-takeover-protection-market); [trendxinsights ATO](https://trendxinsights.com/syndicated-market-research-reports/account-takeover-protection-market/); [verifiedmarketreports](https://www.verifiedmarketreports.com/product/account-takeover-protection-market/); [globalgrowthinsights](https://www.globalgrowthinsights.com/market-reports/account-takeover-protection-market-118972). These are low-quality syndicated reports, so treat them as orders of magnitude only.
- Bot management: $1.20B (2025) → $2.70B (2030) → $4.73B (2034) — [trendxinsights](https://trendxinsights.com/syndicated-market-research-reports/bot-management-market/). Grand View, cited secondhand: about 20.2% CAGR to about $4.87B by 2030 — [cyberstrategylabs substack](https://cyberstrategylabs.substack.com/p/the-invisible-war-how-ai-is-reshaping)
- ATO prevention in banking: $1.60B by 2030 at 9.01% CAGR — [Arizton](https://www.arizton.com/market-reports/account-takeover-prevention-in-banking-market)

**M&A (2025–2026)**
- Google–Wiz, $32B all-cash, closed 11 Mar 2026: the largest completed cybersecurity acquisition — [Wikipedia: Wiz](https://en.wikipedia.org/wiki/Wiz,_Inc.); [olam.business](https://olam.business/israeli-cybersecurity-companies-and-exits/57-billion-year)
- Palo Alto–CyberArk, about $25B cash and stock, announced 30 Jul 2025 and closed 11 Feb 2026 — [Wikipedia: CyberArk](https://en.wikipedia.org/wiki/CyberArk)
- ServiceNow–Armis $7.75B (closed Apr 2026). Palo Alto–Chronosphere $3.3B. Accenture–Dragos/runZero/NetRise $4.175B (announced Jun 2026) — [analyticsindiamag](https://analyticsindiamag.com/global-tech/the-top-10-biggest-tech-acquisitions-of-2026-explained); [tech-insider](https://tech-insider.org/cybersecurity-ma-consolidation-2026/) (secondary)
- 2025 totals: $92.5B across 426 deals, versus "$84B+ across 420+" in another source. 38 cybersecurity deals took place in March 2026 alone — [Windsor Drake report](https://windsordrake.com/cybersecurity-ma-report/); [FE International](https://www.feinternational.com/blog/cybersecurity-ma); [tech-insider](https://tech-insider.org/cybersecurity-ma-consolidation-2026/)
- Identity tuck-ins: Okta–Axiom (Sep 2025, about $100M), Okta–Permiso (Jul 2026), CrowdStrike–SGNL ($637M per the 10-Q), ServiceNow–Veza (about $1–1.2B), Twilio–Stytch (Nov 2025; $104.1M per a source citing Twilio's annual report, unverified), Cyera–Oasis (about $1B) — sources in section 1; [guptadeepak Twilio-Stytch](https://guptadeepak.com/ciam-compass/changelog/twilio-acquires-stytch-2025/)
- One tracker claims CrowdStrike–Zscaler at about $43.9B in stock, announced but not closed. This is a **single unverified source**; treat it as doubtful until confirmed — [Security Boulevard roundup](https://securityboulevard.com/2026/12/ai-agents-in-2026-15-deals-a-new-mcp-and-what-broke/)

**Funding**
- Cyera's trajectory: $6B → $9B → (reported $12B) → $20B valuation within about 18 months — sources in section 1
- Stytch had raised about $126M before the acquisition — [multiples.vc](https://multiples.vc/private-comps/stytch) (aggregator)

### Inferences
- Investor money concentrates in enterprise data-, AI- and agent-identity platforms (Cyera, SGNL, Veza, Axiom). Consumer-facing ATO for small platforms is not a hot VC theme. That means less funded competition, but also a harder fundraise. Stytch's sale at about the capital it had raised (if the $104M figure holds) suggests developer CIAM struggled as a standalone business.
- "AI agent identity" is the 2026 buzz category (Twilio–Stytch framing, SGNL, Okta–Axiom). A product for small platforms could position around "abuse by AI agents and bots" for marketing value.

### Gaps
- No Gartner primary figures for bot management, ITDR or DSPM market sizes. No MarketsandMarkets figures retrieved.
- 2026 funding for Castle, DataDome, HUMAN, Obsidian, AppOmni and SpyCloud was not retrieved.

## 4. Documented gaps and unmet needs; crowded vs. open niches

### Takeaway
Crowded: enterprise bot management, enterprise SSPM, DSPM, enterprise ITDR, and basic captcha and bot blocking (Cloudflare free). Relatively open, by inference from pricing and incident evidence rather than formal surveys: (1) affordable, turnkey ATO and account-abuse protection for small and mid consumer platforms, covering login, reset, session hijack, account sharing and resale; (2) lightweight SaaS-integration and OAuth-token hygiene for SMBs; (3) help-desk and support-channel identity verification for consumer support teams; (4) EU-hosted alternatives.

### Cited Findings
- Valid stolen OAuth tokens produced traffic "indistinguishable from regular integration traffic". Victims could not detect the activity because it flowed through a pre-approved app. Many organisations had stale tokens from apps they no longer used — [CSA](https://cloudsecurityalliance.org/articles/when-oauth-tokens-go-rogue-lessons-from-the-salesloft-drift-breach); [CSA cross-industry lessons](https://cloudsecurityalliance.org/articles/the-salesloft-drift-oauth-supply-chain-attack-cross-industry-lessons-in-third-party-access-visibility); [Proton](https://proton.me/business/blog/salesloft-drift-attack)
- Recommended remediation is token rotation, permission reviews and audits of connected apps. These are manual processes in organisations without SSPM — [Arctic Wolf](https://arcticwolf.com/resources/blog/widespread-salesforce-data-theft-via-compromised-salesloft-drift-oauth-tokens/); [SOCRadar](https://socradar.io/blog/salesloft-drift-breach-everything-you-need-to-know/)
- SSPM commentary notes that acquisitions create uncertainty about long-term standalone product investment, while the standalone SSPM market persists — [guptadeepak.com](https://guptadeepak.com/tools/top-10-sspm-tools-2026/)
- Help-desk defences are mostly procedural (out-of-band verification, stricter checks for privileged accounts, no resets based on publicly findable data) rather than productised — [decryptiondigest](https://www.decryptiondigest.com/blog/helpdesk-social-engineering-identity-verification-scattered-spider); [zerohunt](https://zerohunt.ai/learn/scattered-spider-help-desk-social-engineering-defense/)
- Cloudflare's free leaked-credential detection only auto-recognises credential fields for well-known applications (WordPress, Drupal, Joomla, etc.). Custom login flows need configuration, and some fields need Enterprise — [Cloudflare leaked credentials](https://developers.cloudflare.com/waf/detections/leaked-credentials)
- Gartner's IAM forecast excludes IAM for workloads and AI agents, which the analysts treat as an incremental emerging spend area — [softwarestrategiesblog](https://softwarestrategiesblog.com/2026/04/01/top-10-fastest-growing-security-categories-gartner-2026-forecast/)

### Inferences
- **Open niche A (strongest fit for the "sell to Netflix-like but smaller platforms" idea):** an "ATO-in-a-box" for small and mid streaming, e-commerce and SaaS platforms. It would combine existing cheap signals (HIBP Pwned Passwords/k-anonymity at about $379+/month, device fingerprinting, Cloudflare signals) with ready-made flows: forced reset on breached password, step-up on risky login or reset, session anomaly detection, account-sharing and resale detection, and support-desk verification. It would also include a dashboard and NIS2-style reporting. Competitors at this price: Castle, Fingerprint (signals) and Cloudflare (edge). Competition is thin above them and below DataDome. This is an inference.
- **Open niche B:** an "SSPM-lite" or OAuth-token inventory for SMBs (Google Workspace, M365, Salesforce, HubSpot, Slack), with stale-token cleanup and alerts. Enterprise SSPM vendors target large accounts, and the Drift incident created awareness. Risk: Google and Microsoft may add native features. This is an inference.
- **Crowded and avoid:** generic bot and captcha (Cloudflare free, Friendly Captcha, Prosopo, CaptchaFox), enterprise DSPM (Cyera at $20B), and enterprise ITDR and identity governance (CrowdStrike, Palo Alto, Okta, ServiceNow).
- A realistic go-to-market for a small team: start as a service plus product (managed ATO monitoring) for regional platforms rather than selling to Netflix-scale companies, which build in-house or buy Akamai/Arkose-class tools. This is an inference.

### Gaps
- No systematic practitioner-forum (Reddit, HN) or G2 review analysis was done, so "unmet need" claims rest on pricing structure and incident analyses, not on demand surveys.
- No data on how many small and mid platforms have suffered credential stuffing, which would size niche A.

## 5. EU and Polish angle

### Takeaway
Poland's NIS2 implementation, the amended KSC Act, has been in force since 3 April 2026. Registration ran until about 3 October 2026, measures are due by about April 2027, and fines can generally apply only from April 2028. That creates a compliance-driven buying window in 2027–28. EU vendors already use "EU-hosted / GDPR-native" as a selling point in bot protection (DataDome in France, Friendly Captcha in Germany, Link11, Myra), but no Polish ATO or bot vendor was found.

### Cited Findings
- The amendment to the KSC Act (Act of 23 Jan 2026, Dz.U. 2026 item 252) implements NIS2 and entered into force on 3 Apr 2026 — [gov.pl Ministry of Digital Affairs](https://www.gov.pl/web/cyfryzacja/nowelizacja-ustawy-o-krajowym-systemie-cyberbezpieczenstwa-zaczyna-obowiazywac); [ITwiz](https://itwiz.pl/nowelizacja-ustawy-o-ksc-zaczyna-obowiazywac-rusza-harmonogram-wdrozenia-nis2-w-polsce/); [iso.org.pl](https://www.iso.org.pl/aktualnosci-2026/nowelizacja-ustawy-o-ksc/)
- Registration deadline about 3 Oct 2026. Implementation of obligations by about 3 Apr 2027 (12 months). Most administrative fines can only be imposed after 2 years from entry into force, so after about 3 Apr 2028 — [legalgeek.pl](https://new.legalgeek.pl/en/blog/nis2-ksc-2026-wprowadzenie/); [kluczesoft](https://kluczesoft.pl/wiedza/poradniki/nis2-polska-2026-kogo-dotyczy-obowiazki-terminy); [ksc.expert](https://ksc.expert/artykul/nowelizacja-ksc-2026) (law-firm and consultancy sources; statute text not verified)
- Friendly Captcha is headquartered in Germany with EU-hosted servers and presents itself as GDPR-aligned. Other European bot vendors are Link11, Myra Security (Germany), Netacea and Prosopo (UK) — [Friendly Captcha](https://friendlycaptcha.com/insights/eu-captcha/); [europeanpurpose.com](https://europeanpurpose.com/category/bot-protection-software); [CaptchaFox](https://captchafox.com/platform)
- GDPR Recital 47: processing strictly necessary for fraud prevention may be a legitimate interest. The fraud-prevention vendor acts as a processor — [cookieyes](https://www.cookieyes.com/blog/gdpr-obligations-bot-traffic/)
- European sellers argue that reCAPTCHA transfers data to the US. This is a vendor claim, not a ruling — [europeanpurpose](https://europeanpurpose.com/alternative-to/human-security)
- F-Secure markets an "EU data sovereignty" security platform, which shows sovereignty is an active selling theme — [F-Secure](https://www.f-secure.com/en/partners/insights/eu-data-sovereignty-cyber-security-platform-f-secure-horizon)

### Inferences
- A Polish or EU startup could combine three things: an EU-hosted service (no US transfer), Polish-language support, and NIS2/KSC-ready incident reporting and evidence (logs and reports mapping ATO events to incident-notification duties). That is a differentiator against US vendors, especially for mid-size Polish e-commerce, VOD and SaaS firms. Whether a given platform falls under KSC depends on sector and size. Many consumer platforms (e-commerce shops, small VOD services) may not be "key/important entities"; digital providers such as online marketplaces and search engines are in NIS2's scope. **Verify per target segment.**
- The 2027 implementation deadline and 2028 fine start suggest the sales window peaks in 2027.

### Gaps
- No Polish ATO, bot or fraud vendor identified (search found none, which does not mean none exists).
- No data on Polish market spending on cybersecurity, or on the number of KSC-registered entities in the e-commerce and digital-services sectors.
- Not verified whether streaming and VOD or general e-commerce fall under the Polish KSC lists of key and important entities.
