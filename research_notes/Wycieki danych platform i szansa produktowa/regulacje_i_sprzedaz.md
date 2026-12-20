# Regulatory drivers and buyer/procurement dynamics for a breach-prevention product (EU/PL, briefly US), as of 2026-12-20

Scope note: research done 2026-12-20 with about 16 search and fetch calls. Many sources are secondary (law-firm notes, vendor blogs). Statuses marked "(verify)" may have changed or could not be confirmed against a primary source.

## 1. Regulations: what forces platforms to invest in breach prevention

### Takeaway
Pressure on EU and Polish consumer platforms is rising sharply. GDPR fines for weak security (Art. 32) now regularly reach tens of millions of euros in the EU, and UODO set a Polish record of PLN ~30m in December 2026 for a ransomware breach. Poland's NIS2 (KSC) amendment has applied since 3 April 2026, with security systems due by April 2027, personal fines for management and most fines enforceable from about April 2028. DORA (since Jan 2025) and CRA reporting (since 11 Sep 2026) add sector duties. In the US, the SEC 8-K Item 1.05 rule still stands despite repeal lobbying. The pattern across cases points to specific failures that a product could address: weak authentication, unpatched or legacy systems, weak password enforcement, poor logging and over-broad access.

### Cited Findings

**GDPR: legal frame**
- Art. 32 (security of processing) falls in the lower fine tier: up to €10m or 2% of global annual turnover. Larger totals come from other articles: Meta's €251m was for Art. 25 and Art. 33 failures. — [Sprinto GDPR fines](https://sprinto.com/gdpr/fines/); text of GDPR: [EUR-Lex 2016/679](https://eur-lex.europa.eu/eli/reg/2016/679/oj)
- Cumulative GDPR fines reached about €7.1bn by January 2026, with about €1.2bn issued in 2025 (secondary citation of the DLA Piper survey). Per CMS, "insufficient technical and organisational measures" is the 3rd most common violation type. — [Sprinto](https://sprinto.com/gdpr/fines/) (secondary; verify against DLA Piper and CMS originals)

**GDPR: notable breach and security fines, 2025–2026**
- **Poland, ALAB laboratoria (Dec 2026):** PLN 29,994,426, the largest UODO fine ever. Case ref. DKN.5112.46.2023, press release 10 Dec 2026, under Art. 32(1).
  - The breach: ransomware encrypted and leaked data, including medical data, of more than 200,000 people (2023).
  - UODO found: a risk analysis done "w sposób dowolny" (arbitrarily) and focused on business continuity rather than data protection; unsupported legacy systems that were "krytyczna luka" (a critical gap), used for lateral movement; a password policy not enforced; inadequate backups; poor cooperation.
  - Corrective order: regularly test and assess the effectiveness of security measures.
  - Status: ALAB announced an appeal (press reports).
  - Sources: [UODO press release](https://uodo.gov.pl/pl/138/4719), [UODO on informing about the decision](https://uodo.gov.pl/pl/138/4724), [rp.pl](https://www.rp.pl/dane-osobowe/art45616661-rekordowa-kara-dla-alab-laboratoria-za-glosny-wyciek-danych), [money.pl](https://www.money.pl/gospodarka/final-glosnej-sprawy-rekordowa-kara-za-wyciek-danych-pacjentow-7360063640631328a.html)
- After the ALAB fine, the Minister of Digital Affairs said the state "będzie bezwzględnie karało za wycieki danych" (will punish data leaks without exception). — [26pietro.pl](https://26pietro.pl/uodo-nalozylo-blisko-30-mln-zl-kary-minister-cyfryzacji-panstwo-bedzie-bezwzglednie-karalo-za-wycieki-danych/)
- **Poland, earlier precedents:**
  - Morele.net (e-commerce) was fined PLN 3.8m+ for a breach affecting 2.2m people. A court set aside the original decision and the proceedings were repeated (year of the latest decision unclear). — [GazetaPrawna](https://www.gazetaprawna.pl/wiadomosci/kraj/artykuly/9427650,uodo-ukaral-znany-serwis-za-wyciek-milionow-danych-osobowych.html)
  - ING Bank Śląski was fined PLN 18.4m, upheld by WSA Warsaw (this concerned ID-card scanning, not a breach). — [UODO](https://uodo.gov.pl/pl/138/4649)
  - Santander Bank Polska's fine was upheld by NSA. — [UODO](https://uodo.gov.pl/pl/138/4096)
- **France, Free Mobile and Free (Jan 2026):** the CNIL fined them €27m and €15m (€42m combined) for an intrusion affecting about 24m contracts. Findings included remote-access authentication that was too weak (Arts. 32 and 34). — [Kiteworks](https://www.kiteworks.com/gdpr-compliance/gdpr-fines-security-controls-plumbing/), [GDPRfine Art. 32](https://gdprfine.com/articles/article-32-security) (secondary; verify on cnil.fr)
- **France, France Travail (Jan 2026):** €5m from the CNIL. Weak authentication, poor logging and over-broad access rights let social-engineering attackers reach data on people registered over 20 years. — [GDPRfine](https://gdprfine.com/articles/article-32-security) (secondary)
- **Germany, Vodafone (2025):** €45m from the BfDI: €15m for weak oversight of partner shops and €30m for weak authentication in the portal and hotline, which allowed eSIM fraud. — aggregator cited in search: [GDPRfine](https://gdprfine.com/articles/article-32-security) (verify on bfdi.bund.de)
- **Italy, Wind Tre (May 2026):** €1,715,600 from the Garante under Arts. 5(1)(f) and 32(1)(b), for certificate and API control weaknesses. — [Kiteworks](https://www.kiteworks.com/gdpr-compliance/gdpr-fines-security-controls-plumbing/) (secondary)

**NIS2 / Polish KSC amendment**
- The KSC amendment implementing NIS2 is the act of 23 Jan 2026 (Dz.U. 2026 poz. 252). It was published 2 Mar 2026 and has applied since **3 April 2026**. Poland transposed late: the deadline was 17 Oct 2024. — [ksc.expert](https://ksc.expert/artykul/nowelizacja-ksc-2026), [ITwiz](https://itwiz.pl/nowelizacja-ustawy-o-ksc-zaczyna-obowiazywac-rusza-harmonogram-wdrozenia-nis2-w-polsce/), [legalgeek.pl](https://legalgeek.pl/en/blog/nis2-ksc-2026-wprowadzenie/)
- **Who is covered:** medium and large enterprises in 18 sectors (annexes 1–2), plus public entities.
  - Two categories: essential entities (podmioty kluczowe) and important entities (podmioty ważne), under art. 5.
  - Entities self-assess and register in the S46 system (art. 7, 7c). — [ksc.expert](https://ksc.expert/artykul/nowelizacja-ksc-2026)
  - The NIS2 Directive annexes include, among others, "digital infrastructure" (cloud, data centres, CDN, DNS and others) and "digital providers" (online marketplaces, search engines, social networking platforms). — [NIS2 Directive, EUR-Lex 2022/2555](https://eur-lex.europa.eu/eli/dir/2022/2555/oj)
- **Obligations:**
  - An information security management system (SZBI) under art. 8, which must account for supply-chain and ICT-supplier vulnerability risks (art. 8 ust. 2).
  - Staged incident reporting under art. 11: early warning within 24h, notification within 72h, final report within 1 month.
  - An audit every 3 years for essential entities (art. 15).
  - A procedure to designate high-risk vendors and order withdrawal of their products (art. 67b–67c). — [ksc.expert](https://ksc.expert/artykul/nowelizacja-ksc-2026)
- **Deadlines:**
  - 3 Oct 2026: self-registration (has passed).
  - 3 Apr 2027: SZBI and chapter 3 obligations implemented.
  - 3 Apr 2028: first audit of essential entities. — [ksc.expert](https://ksc.expert/artykul/nowelizacja-ksc-2026), [ITwiz](https://itwiz.pl/nowelizacja-ustawy-o-ksc-zaczyna-obowiazywac-rusza-harmonogram-wdrozenia-nis2-w-polsce/)
  - Some sources give 3 May 2026 as the date the Minister of Digital Affairs creates the register. (verify)
- **When fines bite:** most administrative fines can only be imposed 2 years after entry into force, i.e. after April 2028. — [stabilnafirma.pl](https://www.stabilnafirma.pl/nowelizacja-ustawy-o-krajowym-systemie-cyberbezpieczenstwa-zmiany-w-2026-roku/), [kluczesoft](https://kluczesoft.pl/wiedza/poradniki/nis2-polska-2026-kogo-dotyczy-obowiazki-terminy) (verify the exact transitional provision)
- **Penalties:** essential entities up to €10m or 2% of turnover; important entities up to €7m or 1.4% of turnover; up to PLN 100m in extreme cases (art. 73). Before the amendment the maximum was PLN 1m. — [ksc.expert](https://ksc.expert/artykul/nowelizacja-ksc-2026)
- **Management liability:** management (kierownik) can be personally fined up to 300% of salary, or up to 100% for public entity heads (art. 8e, 73a). Annual training is mandatory. — [ksc.expert](https://ksc.expert/artykul/nowelizacja-ksc-2026)

**DORA (financial / fintech)**
- DORA has applied since 17 January 2025.
  - Advanced threat-led penetration testing (TLPT) applies only to selected financial entities, identified under the RTS criteria.
  - DORA sets requirements for all ICT third parties supporting EU financial entities, scaled by criticality.
  - The list of Critical ICT Third-Party Providers was published in November 2025. — [EIOPA DORA](https://www.eiopa.europa.eu/digital-operational-resilience-act-dora_fi), [KPMG IE on ICT TPPs](https://assets.kpmg.com/content/dam/kpmg/ie/pdf/2025/08/ie-dora-ict-third-party-service-providers.pdf), [CMS DORA guide](https://cms.law/en/int/publication/digital-operational-resilience-act-dora-regulation-guide/ict-tpps-third-party-service-providers)

**EU Cyber Resilience Act (CRA)**
- Manufacturers' reporting duties (Art. 14) have applied since **11 September 2026**. They cover actively exploited vulnerabilities and severe incidents in products with digital elements.
  - Reports go through ENISA's Single Reporting Platform, which went live on 11 Sep 2026 and was upgraded to v1.2.1 on 20 Oct 2026.
  - The main cybersecurity requirements apply from **11 December 2027**. — [ENISA SRP FAQ](https://www.enisa.europa.eu/topics/product-security/single-reporting-platform-srp/frequently-asked-questions), [ENISA SRP launch](https://www.enisa.europa.eu/news/the-cra-single-reporting-platform-is-launched), [EC CRA reporting](https://digital-strategy.ec.europa.eu/en/policies/cra-reporting)
  - Staged deadlines are reported as 24h / 72h / 14 days or 1 month. — [CSA note](https://labs.cloudsecurityalliance.org/wp-content/uploads/2026/09/CSA_research_note_cra_srp_launch_20260914-csa-styled.pdf), [CMS](https://cms.law/en/esp/legal-updates/ready-respond-report-the-cyber-resilience-act-s-reporting-regime-is-here) (verify against Art. 14)
- If our startup ships a software product in the EU, the CRA also applies to *us* as a manufacturer (see Inferences).

**US**
- **SEC Form 8-K Item 1.05** (material cyber incidents, due within 4 business days of the materiality determination) and **Reg S-K Item 106** (annual disclosure of risk management and governance) remain in force.
  - In 2025 trade groups petitioned for rescission of Item 1.05.
  - Chairman Atkins opened a Reg S-K review on 13 Jan 2026, and commenters (SIFMA joint trades and others) urged rescission.
  - As of about Nov 2026 the SEC had no proposed rule to rescind or amend either item.
  - Companies are still filing, e.g. 8x8 in June 2026. — [SIFMA letter](https://www.sifma.org/advocacy/letters/reforming-regulation-s-ks-cybersecurity-disclosures-joint-trades), [SEC comment letter, Oct 2026](https://www.sec.gov/comments/CLL-15/cll15-1082159-3759646.pdf), [8x8 8-K](https://www.sec.gov/Archives/edgar/data/0001023731/000102373126000084/eght-20260617.htm) (status could change; check sec.gov rulemaking)
- **State privacy laws:**
  - About 20 comprehensive state laws were in effect in 2026; Kentucky, Indiana and Rhode Island took effect 1 Jan 2026.
  - Alabama, Louisiana, Oklahoma and Vermont were enacted in 2026, bringing the total adopted to about 23–24, most effective in 2027 (e.g. Alabama on 1 May 2027). — [Bloomberg Law](https://news.bloomberglaw.com/privacy-and-data-security/industry-bets-state-privacy-laws-clear-way-for-federal-standard), [ByteBack Law](https://www.bytebacklaw.com/2026/06/u-s-state-privacy-law-landscape-expands-to-24-states-what-the-latest-legislative-wave-means-for-businesses/), [MultiState](https://www.multistate.us/insider/2026/10/28/twenty-four-states-now-have-comprehensive-consumer-privacy-laws), [Venable mid-2026](https://www.venable.com/insights/publications/2026/07/2026-mid-year-state-privacy-law-update)
  - Counts differ depending on whether Florida's narrow law is included.

### Inferences
- **Recurring failures in the cases:**
  - Regulator findings in 2025–2026 repeat the same handful of failures: weak or remote-access authentication (Free, France Travail, Vodafone), unenforced password policy and legacy systems (ALAB), and poor logging, access rights and API/certificate controls (France Travail, Wind Tre).
  - That makes the case for products that do continuous, evidenced control validation: credential and account-takeover protection, exposure management, and audit-ready evidence.
  - UODO's corrective order to "regularly test and assess effectiveness" fits this especially well.
- **NIS2 / KSC timing:**
  - The key buying window for Polish entities is now through 3 April 2027 (SZBI deadline), with audit and enforcement pressure rising toward 2028.
  - Personal liability for management makes the board a buyer audience.
  - Streaming or entertainment platforms like Netflix are not an explicit NIS2 sector, so coverage depends on whether they also act as a marketplace, social network, cloud or other covered service. GDPR applies to all of them.
- **GDPR fine sizes:** a typical 2025–2026 Art. 32 fine for a mid-size EU platform is in the single-digit to tens of millions of euros. That makes a prevention tool at €20–100k per year easy to justify on paper.
- **CRA for us:**
  - From 11 Sep 2026 we would have to report actively exploited vulnerabilities in our own product within 24h.
  - From Dec 2027 we would need to meet the essential requirements (secure-by-design, vulnerability handling, SBOM).
  - Budget for this from day one.
- **US angle:** the SEC rule drives public-company boards to want quantifiable cyber-risk evidence, but it is under political pressure. Treat it as an unstable driver.

### Gaps
- Exact text of the KSC transitional provision on when fines start (2026 vs 2028); sources are secondary.
- Whether the Polish act's sector list matches NIS2 Annex II "digital providers" one to one; not confirmed on the Polish text.
- Final and appeal status of the Vodafone, Free and Wind Tre fines.
- A full list of 2025–2026 UODO breach decisions; only ALAB and older cases were found. enforcementtracker.com was not queried directly.
- Whether the SIFMA-style rescission push produced an SEC proposal after Nov 2026.

## 2. What security buyers (CISOs) require from a new vendor; sales cycle and deal size

### Takeaway
Mid-market and enterprise buyers screen new vendors through security questionnaires (30–300 questions) and increasingly expect SOC 2 Type II or ISO 27001. A recent third-party pentest plus a solid questionnaire can get an early vendor through with smaller buyers. DORA- and NIS2-regulated buyers must now formally assess ICT supplier risk, which makes the screening stricter. Sales cycles run roughly 1–3 months for SMB, 2–6 months for mid-market and 4–18 months for enterprise; breach-triggered deals can close in 30–60 days. All benchmarks are weak, vendor-sourced data.

### Cited Findings
- **Certifications:**
  - Larger, more lucrative clients often only buy from organisations meeting ISO 27001 or SOC 2. — [Vanta global guide](https://www.vanta.com/downloads/global-guide-security-compliance) (Vanta sells compliance, so it is biased)
  - Questionnaires are typically 30–300 yes/no questions with no standard format. Sending a SOC 2 or audit report instead of answering bespoke questionnaires speeds deals up. — [Vanta: security reviews for startups](https://vanta.com/resources/security-reviews-for-startups-how-to-navigate-questionnaires-third-party-audits)
  - You can pass vendor questionnaires without SOC 2; a recent third-party assessment or pentest is the most useful evidence. — [DEV Community](https://dev.to/bugcircuit/answering-a-security-questionnaire-no-security-team-4adb); a template for early vendors without SOC 2: [Safe Security](https://safe.security/resources/templates/startup-vendor-security-questionnaire-no-soc-2/)
  - Many startups claim SOC 2 or ISO alignment but few achieve audit-grade implementation. — [Sprinto](https://sprinto.com/blog/security-questionnaires-for-startups/)
- **Regulatory pass-down:** KSC art. 8 ust. 2 requires covered entities to account for ICT supplier vulnerabilities, and DORA imposes requirements on all ICT third parties of financial entities. — [ksc.expert](https://ksc.expert/artykul/nowelizacja-ksc-2026), [KPMG IE](https://assets.kpmg.com/content/dam/kpmg/ie/pdf/2025/08/ie-dora-ict-third-party-service-providers.pdf)
- **References:** enterprises struggle to take young startups seriously without references, so ask design partners to go on record. — [TechCrunch, May 2023](https://techcrunch.com/2023/05/02/3-questions-cisos-expect-you-to-answer-during-a-security-pitch/amp)
- **Sales cycle:**
  - SMB (<$25k ACV): about 30–90 days.
  - Mid-market: 60–180 days.
  - Enterprise: 4–9 months, or 12–18+ months for large enterprise with 6+ decision makers.
  - Breach-driven deals: 30–60 days.
  - — [Gangly cybersecurity sales cycle](https://getgangly.com/blog/cybersecurity-sales-cycle), [CyberTech Acceleration](https://cybertechacceleration.com/blog/cybersecurity-sales-cycle), [42agency](https://intel.42agency.com/b2b-benchmarks/sales-cycle-by-acv/) (vendor blogs)
  - Fortune 1000 CISO deals take on average 4–9 months from first meeting to signature. — [Dreamit (Apr 2026)](https://www.dreamit.com/journal/2026/4/16/gr10126oy0efqv6ll55t9scw0tcg38) / practitioner post in search results
  - The general B2B new-business average is 91 days (Ebsta/Pavilion, 655k opportunities; not security-specific). — cited in [getboomerang](https://www.getboomerang.ai/glossaries/b2b-sales-cycle-benchmarks-2026)
- **Deal size:** cybersecurity mid-market average ACV is cited at about $85k; $50–300k for enterprise security SaaS; $100–400k for mid-market platform deals. — [growthspree ACV benchmarks](https://www.growthspreeofficial.com/blogs/b2b-saas-average-deal-size-acv-benchmarks-2026-by-vertical-segment-arr-stage-gtm-motion), [danishleadco](https://danishleadco.io/blog/outbound-for-cybersecurity-firms-selling-into-mid-market) (vendor blogs; ranges conflict)
- **Data residency:** no specific source found in this pass; see Gaps.

### Inferences
- **What a 2–4 person team needs:**
  - Plan for ISO 27001 (more valued in the EU) or SOC 2 Type II within 12–18 months of the first paying customers. Type II needs an observation period of typically 3–12 months.
  - Before then, get a pentest report, a pre-filled questionnaire (CAIQ or SIG-lite style) and a trust page.
- **EU data residency:** EU-hosted processing and a clean DPA will be near-mandatory for EU platforms buying a tool that touches user credentials or PII, given GDPR Chapter V.
- **Who to sell to first:** enterprise logos (Netflix-scale) are unrealistic as first customers for a small startup. Mid-size Polish and CEE platforms (e-commerce, marketplaces, fintechs, SaaS) with 2–6 month cycles and €10–80k ACV are the realistic beachhead.

### Gaps
- No CISO survey with hard numbers on how often SOC 2 or ISO 27001 is a hard requirement (Gartner or Vanta survey not retrieved).
- No Poland- or EU-specific sales-cycle or ACV benchmarks.
- No source on data-residency requirements in security procurement.

## 3. Go-to-market patterns that work for early security startups

### Takeaway
Early security startups typically win through design partners found via warm introductions (CISOs help define the pilot scope and success metrics), then expand through peer referrals. Cloud marketplaces help larger buyers pay from committed cloud budgets, but only if the product is deployed on AWS.

### Cited Findings
- **Design partners:**
  - CISOs who engage with early startups help define the pilot scope, success metrics and operational guardrails, and give candid input. — [Dreamit, Apr 2026](https://www.dreamit.com/journal/2026/4/16/gr10126oy0efqv6ll55t9scw0tcg38)
  - First customers should come through a trusted mutual connection, invited as design partners to shape the product. — [Expert Insights, John Funge (DataTribe)](https://expertinsights.com/insights/interview-john-funge-datatribe/)
  - Use one or two design partners to get peer introductions, and focus on a narrow target. — [Blumberg Capital](https://blumbergcapital.com/?p=29483), [TLV Partners](https://www.tlv.partners/sometimes-its-better-to-speak-to-fewer-cisos/)
  - Do not judge GTM at day 30, given multi-month cycles. — [Dreamit](https://www.dreamit.com/journal/2026/4/16/gr10126oy0efqv6ll55t9scw0tcg38)
  - How cybersecurity startups can win CISOs (Google Cloud CISO perspective). — [Google Cloud blog](https://cloud.google.com/blog/products/identity-security/cloud-ciso-perspectives-how-cybersecurity-startups-can-win-cisos)
- **AWS Marketplace:**
  - Marketplace purchases can draw down AWS EDP commitments, commonly capped at about 25% of the annual commitment; Snyk cites 50% of a purchase counting toward commitment, so terms vary. — [QuotaGuard](https://www.quotaguard.com/blog/aws-marketplace-static-ip-committed-spend), [Snyk](https://snyk.io/blog/snyk-aws-marketplace-private-offer-sppo), [Redress Compliance](https://redresscompliance.com/aws-edp-marketplace-mpe-2026)
  - Since 1 May 2025 only products fully deployed on AWS ("Deployed on AWS" tag) qualify. — [Vertice](https://www.vertice.one/blog/what-the-new-aws-marketplace-rules-mean-for-you), [QuotaGuard](https://www.quotaguard.com/blog/aws-marketplace-static-ip-committed-spend)
- **Public programmes:** PARP "Start-ups Are Us – cybersecurity branch" offers acceleration and up to three trips abroad for startups aged 1–5 years. It also works as a GTM channel; see section 5. — [PARP](https://en.parp.gov.pl/component/grants/grants/start-ups-are-us---branza-cyberbezpieczenstwo)

### Inferences
- **Recommended sequence for this team:**
  1. Recruit 3–5 design partners among Polish and CEE mid-size platforms via warm intros and local communities (e.g. CONFidence, Polish CISO groups, PARP programmes), with free or discounted pilots and explicit success metrics.
  2. Add a developer-first or self-serve entry point, such as an API or SDK for login and credential protection or a free exposure check limited to domains the customer verifies.
  3. Later, add MSSP or integrator channels (Polish integrators already selling KSC/NIS2 compliance) and an AWS Marketplace listing once the product is hosted on AWS.
- **NIS2 / KSC compliance demand** makes integrators and consultancies a natural channel in Poland through 2027.

### Gaps
- No primary data on PLG success rates for security, MSSP channel economics in Poland, or YL Ventures, Ballistic or Picus GTM write-ups (not retrieved within the call budget).

## 4. Ethical and legal constraints

### Takeaway
Two activities carry legal risk: processing leaked credentials, and scanning prospects without permission. Leaked credentials remain personal data under GDPR and need a lawful basis (likely legitimate interest, with a documented balancing test), minimisation (e.g. hashed or k-anonymity matching) and source hygiene; we found no authoritative DPA guidance. Unsolicited scanning or access attempts against prospects risk criminal liability under Polish Kodeks karny art. 267/269b, which was amended in 2026 to widen the scope of art. 269b.

### Cited Findings
- **Leaked credentials:**
  - HIBP frames its purpose as helping individuals and organisations combat breaches. It verifies data authenticity before loading and flags "unverified" sets.
  - Its founder has acknowledged that GDPR imposes "pretty tight rules" on such data. — [HIBP Privacy](https://haveibeenpwned.com/Privacy), [Troy Hunt: random thoughts on breach data](https://troyhunt.com/random-thoughts-on-the-use-of-breach-data), [Troy Hunt: legitimisation of HIBP](https://troyhunt.com/the-legitimisation-of-have-i-been-pwned)
  - Cloudflare operates a leaked-credentials database for customers. — [Cloudflare changelog, Mar 2025](https://developers.cloudflare.com/changelog/2025-03-07-updated-leaked-credentials-database/)
  - Pwned Passwords lets you check whether a password appeared in a breach. — [HIBP](https://haveibeenpwned.com/Privacy)
- **Polish criminal law:**
  - A 2026 government bill (Sejm print 2398, adopted as an act of 15 May 2026; amending act apparently Dz.U. 2026 poz. 902) extends art. 269b §1 to cover tools for offences under art. 267 §1–2, to fully transpose Directive 2013/40/EU. — [Sejm print 2398](https://api.sejm.gov.pl/sejm/term10/prints/2398/2398.pdf), [prawo.pl](https://www.prawo.pl/prawnicy-sady/ataki-na-systemy-informatyczne-maja-byc-w-polsce-skuteczniej-karane,536685.html), [ELI Dz.U. 2026/902](https://eli.gov.pl/api/acts/DU/2026/902/text/T/D20260902L.pdf) (verify entry into force)
  - The security-research exemption (art. 269b §1a, in force since 2017) remains, but its scope has been unclear in practice. — [lexlege art. 269b](https://lexlege.pl/kk/art-269b/)
- **UODO enforcement** shows the regulator scrutinises vendors' and controllers' handling of data. A tool that itself holds leaked data would be a controller or processor subject to Art. 32. — [UODO ALAB](https://uodo.gov.pl/pl/138/4719)

### Inferences
- **Product design rules:**
  - (a) Only monitor assets the customer proves it owns (DNS or email verification).
  - (b) Match credentials by hash or k-anonymity, as HIBP's range API does, and avoid storing plaintext passwords.
  - (c) Do a DPIA and a legitimate-interest assessment, and sign a DPA with every customer.
  - (d) Do not buy data from criminal markets; document data provenance.
  - (e) Publish a responsible-disclosure policy and security.txt, since the CRA also requires vulnerability handling.
  - (f) Never scan or test prospects without written authorisation as a sales tactic. Use only passive, public OSINT, and treat even that cautiously.
- Get legal advice on whether breach data revealing e.g. criminal victimisation or special categories triggers Art. 9 or Art. 10 GDPR.

### Gaps
- No EDPB or UODO guidance found on the lawful basis for processing breach or leaked-credential corpora.
- The enacted text and entry-into-force date of the 2026 art. 269b amendment, and any case law on good-faith scanning, were not confirmed.
- Responsible-disclosure frameworks in Poland (CERT Polska / NASK coordinated vulnerability disclosure under KSC) were not researched in this pass.

## 5. Public funding and support for cybersecurity startups in Poland/EU

### Takeaway
There are real but mostly closed or competitive programmes. PARP's "Start-ups Are Us – cybersecurity" (2026) supports acceleration and expansion, though the windows to 8 Dec 2026 have passed. NCBR's STEP Digital (R&D, PLN 150m, closed June 2026) is another route. The current EU option is the ECCC Digital Europe call (up to €96m total; €20m topic on cybersecure AI solutions for SMEs), reportedly closing 14 Jan 2027. CyberSecIdent was an older NCBR programme, with no 2026 round found.

### Cited Findings
- **PARP Start-ups Are Us, cybersecurity branch (FENG 2.28):**
  - First call 12 May–7 Jul 2026, later extended; supplementary call 24 Nov–8 Dec 2026, now closed.
  - For startups aged 1–5 years. Covers training in Poland and up to three trips abroad, up to 100% of eligible costs; total budget PLN 35m. — [PARP EN](https://en.parp.gov.pl/component/grants/grants/start-ups-are-us---branza-cyberbezpieczenstwo), [PARP supplementary call](https://www.parp.gov.pl/component/content/article/91585:start-ups-are-us-rusza-nabor-uzupelniajacy-dla-projektow-z-obszarow-smart-city-i-cyberbezpieczenstwa), [nowoczesnagospodarka.gov.pl](https://nowoczesnagospodarka.gov.pl/aktualnosci-parp-uruchamia-program-start-ups-are-us-dla-startupow-z-sektora-cyberbezpieczenstwa/)
- **NCBR / PARP STEP Digital 2026:** R&D for digital and deep tech, 14 Apr–17 Jun 2026, PLN 150m, plus a PARP investment track. — [PwC Studio](https://studio.pwc.pl/aktualnosci/dotacje/step-digital-2026-nabory-ncbr-i-parp-dla-technologii-cyfrowych-i-deep-tech)
- **NCBR CyberSecIdent:** the IV competition (cybersecurity and e-identity) funded about 10 projects for about PLN 90m. It is an older round. — [gov.pl NCBR](https://www.gov.pl/web/ncbr/iv-konkurs-cybersecident--cyberbezpieczenstwo-i-e-tozsamosc), [perspektywy.pl](https://perspektywy.pl/portal/index.php?option=com_content&view=article&id=5367%3Aniemal-90-mln-zl-dofinansowania-z-ncbr-na-innowacyjne-projekty&catid=24&Itemid=119)
- **ECCC / Digital Europe:**
  - A call opened 1 Sep 2026 with a budget of up to €96m, including DIGITAL-ECCC-2027-DEPLOY-CYBER-11 "strengthening cybersecurity capacities of European SMEs with cybersecure AI-powered solutions" (€20m).
  - Deadline reportedly 14 Jan 2027 (verify). — [ECCC news](https://cybersecurity-centre.europa.eu/news/new-eccc-call-proposals-under-digital-europe-programme-open-applications-2026-09-01_en), [Iniziativa](https://www.iniziativa.cc/en/2026/09/04/digital-europe-il-centro-europeo-di-competenza-in-materia-di-cybersicurezza-ha-aperto-un-bando-da-96-milioni/)
  - An earlier 2026 "uptake of innovative cybersecurity solutions for SMEs" call (€15m, 50% funding, 75% for SMEs, open to entities implementing NIS2 or CRA) closed in March 2026. — [tiko-pro](https://www.tiko-pro.eu/eu-programmes/digital-europe-programme-dep/digital-europe-eccc-uptake-of-innovative-cybersecurity-solutions-for-smes)
  - Work programme 2025–2027. — [DEP WP PDF](https://www.ffg.at/sites/default/files/2025-03/DEP%20WP2025-2027_March2025.pdf)

### Inferences
- ECCC SME-uptake calls fund *buyers* (SMEs implementing NIS2 or CRA) to adopt solutions. This could subsidise our customers' purchases, so it is worth tracking for future rounds and consortium bids.
- Watch PARP and NCBR for 2027 rounds. Polish NCC (NCC-PL, hosted by NASK) is the national contact for ECCC calls (not verified in this pass).

### Gaps
- NCC-PL's current offers and any 2027 PARP/NCBR cyber calls were not found.
- Polish VC or CVC funds focused on cyber were not researched.
- Exact deadline of the €96m ECCC call not confirmed on the official call document.
