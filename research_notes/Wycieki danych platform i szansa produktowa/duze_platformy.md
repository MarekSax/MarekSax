# Data breaches at large consumer platforms, 2025–2026 (as of 2026-12-20)

Method note: 16 tool calls (web search plus fetch). Most facts come from search-result summaries of reputable outlets (TechCrunch, BleepingComputer, The Register, SecurityWeek, Reuters-syndicated AP/Euronews, Google Threat Intelligence, company press releases, US state AG filings). I did not open every primary document individually. Figures marked "UNVERIFIED" come from a single aggregator or from attacker claims.

## 1. Did Netflix suffer a confirmed data breach in 2025–2026?

### Takeaway
No. I found no confirmed breach of Netflix's own systems in 2025–2026. "Netflix leak" headlines refer to Netflix credentials turning up in third-party credential dumps: infostealer logs, an exposed 184M-record database, and the 16-billion "compilation". These are account-takeover and credential-stuffing risks for Netflix users, not a Netflix breach. Netflix's FY2025 10-K has only generic data-breach risk language.

### Cited Findings
- Netflix's FY2025 10-K (filed 2026) has only a generic risk factor: it has notified, and may in future have to notify, regulators about "actual or perceived" breaches. It describes no specific 2025 incident — [Netflix 10-K FY2025, SEC](https://www.sec.gov/Archives/edgar/data/1065280/000106528026000034/nflx-20251231.htm)
- May 2025: researcher Jeremiah Fowler found an unsecured database of about 184M plaintext credentials for Google, PayPal, Netflix and others, likely infostealer output. The host blocked access after it was reported. This was not a Netflix intrusion — [gHacks](https://www.ghacks.net/2025/05/26/184-million-records-data-leak-google-paypal-and-netflix-passwords-discovered/); [Yahoo Finance](https://finance.yahoo.com/news/2025-security-breach-exposed-over-161500826.html)
- June 2025: Cybernews reported 30 exposed datasets totalling about 16 billion credentials, covering Apple, Google, Facebook and others. BleepingComputer: "No, the 16 billion credentials leak is not a new data breach." It found no evidence of new or previously unseen data; the set is a compilation of old leaks and infostealer logs, with heavy duplication. Cybernews itself said "it's impossible to tell how many people or accounts were actually exposed" — [BleepingComputer](https://bleepingcomputer.com/news/security/no-the-16-billion-credentials-leak-is-not-a-new-data-breach/); [Malwarebytes](https://www.malwarebytes.com/blog/news/2025/06/billions-of-logins-for-apple-google-facebook-telegram-and-more-found-exposed-online); [LastPass](https://blog.lastpass.com/posts/16-billion-credential-leak); [TechRepublic](https://www.techrepublic.com/fr/article/news-16-billion-credentials-leaked/)
- Kaspersky analysis: about 5.6M compromised Netflix accounts plus Disney+ credentials, gathered by infostealer malware on users' devices (2024 data, reported in 2025). This is not a platform breach — [Mobile ID World](https://mobileidworld.com/netflix-and-disney-hit-by-massive-data-breach-exposing-over-6m-user-credentials/)
- One low-quality site claims Netflix "confirmed a breach on March 14, 2025 affecting 15M accounts." I found no primary source or reputable press to corroborate it, so treat it as false or unverified — [bdmarketshop (unreliable)](https://bdmarketshop.com/netflix-responds-to-massive-data-leak-with-security-upgrades/)

### Inferences
- For streaming platforms (Netflix, Disney+, Spotify), the realistic threat is account takeover: infostealer logs plus credential stuffing, followed by resale of accounts. Server-side breaches are not the main risk. A product would therefore focus on credential-exposure monitoring, bot and credential-stuffing detection, session and device anomaly detection, and passkey adoption.
- "X passwords leaked" headlines regularly misattribute breaches to brands. Distinguishing a real breach from a compilation is itself a useful service, for example breach-intelligence triage for brand and PR teams.

### Gaps
- I did not check Disney+, Spotify, Max or Amazon Prime Video individually for 2025–2026 incidents. A search across Disney, Spotify, PlayStation, Ubisoft, SoundCloud and Pornhub returned nothing usable.
- No Netflix statement specifically addressing the 2025 credential compilations was found.

## 2. The most significant breaches at large consumer platforms, 2025–2026

### Takeaway
The defining campaign was the ShinyHunters / Scattered Spider / Lapsus$ alliance ("Scattered Lapsus$ Hunters"). It used help-desk and employee vishing, OAuth-connected SaaS apps (Salesforce Data Loader, Salesloft Drift) and third-party support vendors (Discord) to hit retail (M&S, Co-op, Harrods), airlines (Qantas), insurance (Allianz Life), credit bureaus (TransUnion), Google, autos (JLR) and telecoms (Odido, 2026). The other main vector was the bribed insider (Coinbase).

### Cited Findings

**UK retail (April–May 2025): Scattered Spider / DragonForce**
- **Marks & Spencer (April 2025):** ransomware (DragonForce) after social engineering. Online orders were halted for weeks and some store shelves were empty. Stolen customer data may include names, dates of birth, addresses and phone numbers; M&S said no usable card details or passwords were taken. Initial guidance was about a £300M operating-profit hit for FY2025/26. In November 2025 it reported a £136M net hit to annual profit, and half-year statutory pre-tax profit fell from £391.9M to £3.4M — [Euronews/AP](https://www.euronews.com/2025/11/05/cyberattack-on-marks-spencer-slices-profits-by-more-than-a-half); [Irish Times](https://www.irishtimes.com/business/2025/11/05/ms-takes-154m-profit-hit-from-cyber-attack); [Fortune](https://fortune.com/europe/2025/05/21/404-million-cyberattack-britain-ms-faces-pay-hit-expects-disruption-last-july); [The Register](https://www.theregister.com/2025/05/21/ms_cyberattack_disruption/)
- **Co-op (April–May 2025):** data for all 6.5M members was stolen, as confirmed by CEO Shirine Khoury-Haq in July 2025. Co-op estimated about £80M (reported September 2025) and later about £120M in full-year impact — [RTÉ](https://www.rte.ie/news/business/2025/0925/1535230-britains-co-op-says-cyberattack-cost-it-l80m); [Euronews](https://www.euronews.com/2025/11/05/cyberattack-on-marks-spencer-slices-profits-by-more-than-a-half)
- **Harrods:** an attempted attack in the same wave. DragonForce claimed M&S, Co-op and Harrods. UK police made four arrests across the three attacks — [Euronews](https://www.euronews.com/2025/11/05/cyberattack-on-marks-spencer-slices-profits-by-more-than-a-half)
- **Jaguar Land Rover (from 31 August 2025):** production shut for about 5–6 weeks, losing an estimated £50M per week. The Cyber Monitoring Centre estimated about £1.9bn in total UK economic cost, the costliest cyber event in UK history, affecting more than 5,000 organisations. The government backed a £1.5bn loan guarantee. JLR later confirmed personal data was accessed, possibly including SSNs, passport and ID numbers. Scattered Spider and ShinyHunters claimed it, saying they exploited a flaw at a third-party software provider (unverified) — [TechRadar](https://www.techradar.com/pro/security/jaguar-land-rover-cyberattack-could-be-the-costliest-in-uk-history); [Insurance Journal](https://www.insurancejournal.com/news/international/2025/10/07/842850.htm); [Mass. AG notice](https://www.mass.gov/doc/2026-1213-jaguar-land-rover-limited-jlr/download); [SecurityWeek](https://www.securityweek.com/jaguar-land-rover-admits-data-breach-caused-by-recent-cyberattack/amp/)

**Coinbase insider bribery (disclosed May 2025)**
- Overseas support contractors were bribed to hand over customer data: names, addresses, emails, phone numbers, the last 4 digits of SSNs, masked bank data, ID images and balances. Access began around 26 December 2024 and was detected 11 May 2025. 69,461 customers were affected (Maine AG filing). The attackers demanded a $20M extortion payment; Coinbase refused and offered a $20M bounty instead. The 8-K estimated $180M–$400M in remediation and customer reimbursements (the stolen data was used for impersonation scams). The contractors were fired, and the DOJ opened an investigation — [The Register](https://www.theregister.com/2025/05/21/coinbase_confirms_insider_breach_affects/); [SecurityWeek](https://www.securityweek.com/coinbase-says-rogue-contractor-data-breach-affects-69461-users/); [TechCrunch](https://techcrunch.com/2025/05/21/coinbase-says-its-data-breach-affects-at-least-69000-customers); [Maine AG](https://www.maine.gov/agviewer/content/ag/985235c7-cb95-4be2-8792-a1252b4f8318/f61fae18-f669-499e-9a87-f4d323d281f8.html)

**Salesforce-connected campaign (UNC6040 vishing, UNC6395 Salesloft Drift OAuth), 2025**
- Google Threat Intelligence (June 2025) described UNC6040, active since October 2024. Attackers vish employees into authorising a modified Salesforce Data Loader connected app (e.g. one branded "My Ticket Portal"), sometimes also asking for credentials and MFA codes. They then bulk-export CRM data and move laterally to Okta, M365 and Workplace. Google's own corporate Salesforce instance was also hit in June 2025 — [Google Cloud Threat Intelligence](https://cloud.google.com/blog/topics/threat-intelligence/voice-phishing-data-extortion); [MITRE ATT&CK C0059](https://attack.mitre.org/campaigns/C0059); [The Hacker News](https://thehackernews.com/2025/06/google-exposes-vishing-group-unc6040.html)
- October 2025: the group launched a leak site extorting 39 companies and claimed about 1 billion records stolen from Salesforce customer instances (FedEx, Qantas and TransUnion among those named). Salesforce said it would not pay. In the same month US and French police seized BreachForums — [TechCrunch](https://techcrunch.com/2025/10/03/hacking-group-claims-theft-of-1-billion-records-from-salesforce-customer-databases/); [Wikipedia: Scattered Lapsus$ Hunters](https://en.wikipedia.org/wiki/Scattered_Lapsus$_Hunters)
- BleepingComputer cited attacker claims of 1.5bn records from Salesforce instances via the Drift token theft, from about 760 companies. This is UNVERIFIED and attacker-claimed — [Wikipedia citing BleepingComputer](https://en.wikipedia.org/wiki/Scattered_Lapsus$_Hunters); [PKWARE 2025 roundup](https://www.pkware.com/blog/2025-data-breaches)
- **Qantas:** after a call-centre/third-party platform compromise around July 2025, data on 5.7M customers was published in October 2025 when extortion failed. It included names, dates of birth, phones, emails and frequent-flyer numbers, but no cards. Class actions and an OAIC complaint followed. A trade report says the OAIC concluded Qantas could not reasonably have foreseen or prevented the breach, so no large penalty was imposed. That finding's date is unverified — [Dawn/AFP](https://www.dawn.com/news/1948404); [SmartCompany](https://www.smartcompany.com.au/transport-logistics/inevitable-class-actions-qantas-major-data-leak-salesforce/); [IDM](https://www.idm.net.au/node/15713); [The New Daily](https://www.thenewdaily.com.au/travel/travel-news/2025/10/13/qantas-leak-cost-billions)
- **TransUnion:** about 4.4M US consumers, with SSNs and dates of birth. **Allianz Life:** about 1.4–1.5M notified (sources differ). Also named in this campaign: Farmers Insurance, Albertsons, LVMH brands and Adidas (per trackers). These figures come from aggregators; I did not verify them against the primary filings — [PKWARE](https://www.pkware.com/blog/2025-data-breaches); [Guardz](https://guardz.com/blog/top-recent-data-breaches/)

**Discord (October 2025): third-party support vendor**
- A compromised customer-service vendor (unnamed by Discord; reported as Zendesk-based, unconfirmed) exposed names, usernames, emails, support conversations, partial billing info, IPs and about 70,000 government-ID photos used for age-verification appeals. Attackers (SLH) claimed 5.5M users and 2.1M ID photos, which Discord disputes. Discord refused to pay. This is a key cautionary case for age-verification and KYC data retention under the UK OSA and EU rules — [Discord press release](https://discord.com/press-releases/update-on-security-incident-involving-third-party-customer-service); [NBC News](https://www.nbcnews.com/tech/tech-news/70000-government-id-photos-exposed-discord-user-hack-rcna236714); [Malwarebytes](https://www.malwarebytes.com/pt/blog/news/2025/10/discord-warns-users-after-data-stolen-in-third-party-breach)

**2026 incidents**
- **Odido (Netherlands telecom, February 2026):** attackers accessed the customer contact (CRM) system on 7 February and downloaded data on about 6.2M people, including customers of its brand Ben. Data: names, addresses, contacts, dates of birth, bank account numbers and ID-document numbers; no passwords, call records or ID scans. ShinyHunters claimed it. Forrester says a call-centre employee was socially engineered into approving a fraudulent MFA push into Salesforce; Odido has not confirmed this. In July 2026 Dutch police reported "strong indications" Dutch hackers were involved. This is the most EU-relevant large telecom case — [TechCrunch](https://techcrunch.com/2026/02/13/dutch-phone-giant-odido-says-millions-of-customers-affected-by-data-breach/); [The Register](https://www.theregister.com/2026/02/13/odido_breach/); [SecurityWeek](https://securityweek.com/dutch-carrier-odido-discloses-data-breach-impacting-6-million); [Forrester](https://www.forrester.com/blogs/inside-the-odido-breach-a-governance-thriller-unfolds); [BleepingComputer](https://www.bleepingcomputer.com/news/security/police-suspects-dutch-hackers-were-involved-in-odido-breach/)
- **March 2026:** a ShinyHunters campaign against Salesforce Experience Cloud (public-facing community) sites was reported — [Bright Defense list](https://www.brightdefense.com/resources/recent-data-breaches/)
- **Substack (disclosed February 2026):** an unauthorized third party accessed emails, phone numbers and internal metadata — [TechCrunch](https://techcrunch.com/2026/02/05/substack-confirms-data-breach-affecting-email-addresses-and-phone-numbers)
- **Instructure Canvas (April 2026, edtech):** compromised; a Wisconsin listing recorded 275M users. This is borderline consumer, and the figure comes via an aggregator — [Privacy Rights Clearinghouse 2026 midyear report](https://privacyrights.org/resources-tools/reports/2026-midyear-data-breach-report)
- **Revolve (online fashion retail, incident 11 September 2026; 8-K 29 October 2026):** names, addresses and saved payment card numbers plus expiry dates were obtained "through automated means." Texas recorded 127,200 residents; Malwarebytes cites a possible 1.5M total, unconfirmed. Revolve says there is no material impact — [PKWARE 2026 tracker](https://www.pkware.com/blog/2026-data-breaches)
- **Upbound (Rent-A-Center/Acima, July 2026):** cloud-application files were accessed and the data used for fraudulent lease agreements, contributing to about $13M in Q2 fraud losses (8-K) — [PKWARE 2026 tracker](https://www.pkware.com/blog/2026-data-breaches)
- **Gyazo (September 2026):** a vulnerability in its upload server was exploited — [TechRepublic via search](https://techrepublic.com/article/news-biggest-data-breaches-2026-ranked-impact)
- **UNVERIFIED, single aggregator, figures not checked:** DoorDash 273.9M customers; Suno 55.3M accounts; CarGurus 12M+; Nitori up to about 37.6M; Woolworths about 14M member records; Burger King Japan about 11.18M; ARARA (Japan) 82M emails — [Quartz list](https://qz.com/biggest-data-breaches-2026); [Invadel](https://invadel.com/blog/biggest-data-breaches-2026/). DoorDash is notable because it had a confirmed social-engineering breach in October 2025, but I did not verify that or the 273.9M figure.
- **Law enforcement:** "Rey", the alleged ShinyHunters/SLH leader, was detained in Jordan in 2026 and reported (Reuters) to be cooperating with the FBI — [Wikipedia citing Reuters/Krebs](https://en.wikipedia.org/wiki/Scattered_Lapsus$_Hunters)

**Poland and EU relevance**
- **Breach notifications to UODO:** 14,842 in 2024 and 22,435 in 2025 (+51%). Total fines in 2025 rose more than 330% year on year — [UODO/Demagog via search](https://demagog.org.pl/analizy_i_raporty/moje-dane-wyciekly-co-zrobic/); [UODO bulletin](https://nowybiuletyn.uodo.gov.pl/dwa-lata-kadencji-uodo-w-liczbach/?pdf=854)
- **Recent UODO fines:** DPD Polska more than PLN 11M (26 February 2026); Glovo about PLN 6M (17 March 2026) — [wiadomoscihandlowe.pl UODO tag](https://www.wiadomoscihandlowe.pl/tag/uodo-0)
- **Major Polish incidents:** MyDr (medical platform) — cloud data on about 19M Poles reportedly exposed, with UODO inspecting ([Interia](https://wydarzenia.interia.pl/kraj/news-kto-zaplaci-za-gigantyczny-wyciek-danych-polakow-prezes-uodo,nId,23531711)); EuroCert ransomware in 2025 exposing PESEL and ID data ([xyz.pl](https://xyz.pl/mydr-i-revolut-czyli-jak-firmy-traca-kontrole-nad-danymi-najslabszym-ogniwem-bywa-czlowiek/)); Wkręćdzik shop, 7–8 December 2025 ([android.com.pl](https://android.com.pl/tech/1000931-wyciek-danych-sklep-wk-dzik-reakcja/)); Fakturownia (SaaS invoicing), 2026 ([Telepolis](https://www.telepolis.pl/wiadomosci/fakturownia-wyciek-danych)). Note: these are mid-size and smaller platforms, likely covered in more depth by another researcher.

### Inferences
- The biggest-cost incidents (JLR £1.9bn economy-wide, M&S £136–300M, Co-op about £80–120M, Coinbase $180–400M) all started with humans: help-desk or employee social engineering, or bribed contractors. None came from a zero-day in the platform's own product.
- Data theft from CRM and support SaaS (Salesforce, Zendesk-like tools, Drift) is now the dominant pattern for large B2C brands. The "crown jewels" of customer PII sit in third-party SaaS, which security teams often monitor poorly.

### Gaps
- I did not verify primary filings for TransUnion, Allianz Life, Google, Adidas, LVMH or Farmers counts.
- I did not verify the 2026 DoorDash, Suno and Woolworths figures; the aggregator dates are inconsistent.
- I did not find whether M&S or Co-op received ICO fines. As far as I found, none had been announced.
- Gaming (e.g. Ubisoft or PlayStation 2025–26 incidents) and Disney+/Spotify were not covered.

## 3. Dominant attack vectors and repeating patterns

### Takeaway
Five vectors dominate:
1. Vishing and help-desk social engineering (password or MFA resets, approving malicious OAuth apps).
2. Third-party SaaS or vendor compromise (Salesforce connected apps, the Drift OAuth tokens, outsourced customer support).
3. Insiders and bribed outsourced support agents.
4. Credential stuffing and account takeover fed by infostealer logs, for consumer accounts.
5. Ransomware with double extortion after the initial human-driven access.

### Cited Findings
- UNC6040 playbook: phone the employee, have them authorise a rogue Data Loader app or give credentials and MFA codes, bulk-export via the API, then move laterally to Okta and M365 — [Google GTIG](https://cloud.google.com/blog/topics/threat-intelligence/voice-phishing-data-extortion); [Google hardening guide](https://cloud.google.com/blog/topics/threat-intelligence/unc6040-proactive-hardening-recommendations)
- Odido: a call-centre employee reportedly approved a fraudulent MFA prompt into the Salesforce CRM (Forrester; unconfirmed by Odido) — [Forrester](https://www.forrester.com/blogs/inside-the-odido-breach-a-governance-thriller-unfolds)
- Discord: compromise of an outsourced support provider — [Discord](https://discord.com/press-releases/update-on-security-incident-involving-third-party-customer-service)
- Coinbase: bribed overseas support contractors — [The Register](https://www.theregister.com/2025/05/21/coinbase_confirms_insider_breach_affects/)
- M&S, Co-op, JLR: social engineering followed by ransomware (DragonForce) or claimed third-party software flaws — [Euronews](https://www.euronews.com/2025/11/05/cyberattack-on-marks-spencer-slices-profits-by-more-than-a-half); [TechRadar](https://www.techradar.com/pro/security/jaguar-land-rover-cyberattack-could-be-the-costliest-in-uk-history)
- Consumer account takeover: infostealer-sourced credential compilations (184M; 16bn) — [BleepingComputer](https://bleepingcomputer.com/news/security/no-the-16-billion-credentials-leak-is-not-a-new-data-breach/)

### Inferences (product angles for the coordinator)
- **Help-desk identity verification:** verifying the caller before password or MFA resets, using out-of-band verification, deepfake and voice checks, and risk scoring. This addresses the M&S, Co-op, Odido and UNC6040 root cause.
- **SaaS posture and OAuth-app monitoring:** alert on newly authorised connected apps, unusual bulk API exports from CRM or support tools, and token anomalies. This addresses Salesforce, Drift and Discord.
- **Support-agent data minimisation and insider analytics:** just-in-time masked PII views and anomaly detection on agents' record lookups. This addresses Coinbase.
- **Account-takeover protection for consumer platforms (Netflix-type):** check user credentials against leaked and infostealer data, credential-stuffing and bot defence, device and session anomaly detection, and passkey rollout.
- **Retention and deletion of KYC and age-verification artefacts:** this addresses Discord, and is relevant to the EU DSA and age-assurance requirements.
- In crowded segments (SSPM: AppOmni, Obsidian; ATO: SpyCloud, Castle, Arkose; help-desk verification: Nametag and similar), a newcomer would need a niche, e.g. EU/PL mid-market, Polish-language help-desk verification, or a GDPR/NIS2-aligned bundle. These are my inferences; I did not research competitors in this task.

### Gaps
- No quantitative split of vectors across 2025–2026 incidents was gathered (e.g. Verizon DBIR 2025/2026 percentages).

## 4. Measurable costs and consequences

### Takeaway
Costs are dominated by operational disruption and remediation, not regulatory fines. Fines are slow and often absent (the Qantas OAIC outcome). Class actions follow quickly. Stock and churn data are sparse.

### Cited Findings
- **M&S:** about £300M initial operating-profit guidance; £136M net hit reported November 2025; H1 statutory PBT £3.4M vs £391.9M — [Euronews](https://www.euronews.com/2025/11/05/cyberattack-on-marks-spencer-slices-profits-by-more-than-a-half); [Business Standard](https://www.business-standard.com/world-news/marks-spencer-cyberattack-to-cost-403-million-in-operating-profit-125052100664_1.html)
- **Co-op:** about £80M (September 2025), about £120M full-year expected — [RTÉ](https://www.rte.ie/news/business/2025/0925/1535230-britains-co-op-says-cyberattack-cost-it-l80m)
- **JLR:** about £1.9bn UK economic cost (Cyber Monitoring Centre estimate); about £50M per week lost; £1.5bn government-backed loan — [TechRadar](https://www.techradar.com/pro/security/jaguar-land-rover-cyberattack-could-be-the-costliest-in-uk-history); [Insurance Journal](https://www.insurancejournal.com/news/international/2025/10/07/842850.htm)
- **Coinbase:** $180–400M estimated cost (8-K); $20M bounty; DOJ investigation — [The Register](https://www.theregister.com/2025/05/21/coinbase_confirms_insider_breach_affects/)
- **Qantas:** class actions and an OAIC complaint; speculative exposure of A$7bn+ that apparently did not materialise per the OAIC finding (unverified) — [SmartCompany](https://www.smartcompany.com.au/transport-logistics/inevitable-class-actions-qantas-major-data-leak-salesforce/); [The New Daily](https://www.thenewdaily.com.au/travel/travel-news/2025/10/13/qantas-leak-cost-billions)
- **Upbound:** about $13M in fraud losses linked to stolen data (Q2 2026) — [PKWARE](https://www.pkware.com/blog/2026-data-breaches)
- **Poland:** UODO fines of PLN 11M+ for DPD and about PLN 6M for Glovo in 2026; fine totals up more than 330% in 2025 — [wiadomoscihandlowe.pl](https://www.wiadomoscihandlowe.pl/tag/uodo-0); [Demagog](https://demagog.org.pl/analizy_i_raporty/moje-dane-wyciekly-co-zrobic/)
- **Arrests and takedowns:** four UK arrests over the M&S, Co-op and Harrods attacks; BreachForums seized in October 2025; alleged SLH leader detained in Jordan in 2026 — [Euronews](https://www.euronews.com/2025/11/05/cyberattack-on-marks-spencer-slices-profits-by-more-than-a-half); [Wikipedia](https://en.wikipedia.org/wiki/Scattered_Lapsus$_Hunters)

### Inferences
- The business case for buyers is best framed around operational resilience and avoided disruption (M&S, JLR) and fraud and reimbursement costs (Coinbase, Upbound), with regulatory fines secondary.

### Gaps
- No verified stock-price reactions or churn figures were collected for M&S, Coinbase or Qantas.
- No ICO fine decisions for the 2025 UK retail attacks were found as of this research.
- No IBM Cost of a Data Breach 2025/2026 averages were collected.
