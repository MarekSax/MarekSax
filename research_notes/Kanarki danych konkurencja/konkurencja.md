# Kanarki danych — konkurencja i prior art (stan na grudzień 2026)

Koncepcja: platforma B2C wysiewa do **każdego** dostawcy SaaS (CRM, helpdesk, analityka, e-mail marketing, płatności/KYC) oraz do własnej bazy osobne, syntetyczne tożsamości klientów (unikalny e-mail w monitorowanej domenie, wirtualny numer telefonu, unikalne hasło, imię/adres). Serwis monitoruje: przychodzące e-maile/SMS/połączenia, próby logowania tymi poświadczeniami, pojawienie się w dumpach / dark webie / stealer logach. Unikalność per dostawca → atrybucja, KTÓRY dostawca wyciekł i kiedy.

Metoda: wyszukiwanie w sieci (WebSearch/WebFetch), 20.12.2026. Każde twierdzenie ma URL. Oznaczenia: **[pewne]** = potwierdzone na stronie źródłowej, **[niepewne]** = sprzeczne źródła / tylko marketing / brak weryfikacji.

---

## 1. Werdykt w skrócie

- **Mechanizm NIE jest nowy.** „Canary trap” / unikalny adres per podmiot do atrybucji wycieku to znana technika ([Wikipedia: Canary trap](https://en.wikipedia.org/wiki/Canary_trap)), zbadana akademicko (Tripwire 2017, CanaryTrap 2020) i już **sprzedawana komercyjnie jako produkt** przez **Assumed** (seed contacts: e-mail + telefon + SMS + voice, osobny seed per partner/vendor, od $1–$9 za seed/mies.).
- **Nowe (luka) jest opakowanie i rynek docelowy:** nikt (wg tego, co udało się znaleźć) nie sprzedaje *zautomatyzowanej platformy wykrywania naruszeń u dostawców SaaS/subprocesorów* dla firm B2C, która: (a) automatycznie wysiewa kanarki do konkretnych SaaS-ów przez ich API, (b) łączy kilka kanałów sygnału (inbound e-mail/SMS/voice + próby logowania poświadczeniami kanarka + breach dumpy/stealer logi), (c) dostarcza atrybucję per vendor + oś czasu jako dowód do TPRM/RODO art. 33. To jest kombinacja/produkt, nie wynalazek.
- Wniosek: **„przełomowe” w sensie technologii — nie. Przełomowe w sensie kategorii produktu dla TPRM/security B2C — możliwe, ale okno jest wąskie** (Assumed jest technicznie o krok obok, Tracebit/Thinkst mają markę „canary” i mogą to dodać jako feature).

---

## 2. Najbliżsi konkurenci (ranking bliskości)

### 2.1 Assumed (assumed.com) — NAJBLIŻSZY
- Co robi: sprzedaje „seeds” — realne, działające kontakty (e-mail, numer telefonu, SMS, voice) do wysiania w feedach partnerów, listach leadów, CRM; loguje każde połączenie/SMS/e-mail z timestampem, flaguje niezatwierdzony kontakt, eksportuje „evidence trail” do audytu/sporów; „no integration required”. [pewne] [assumed.com](https://assumed.com/)
- Wprost rekomenduje **osobny seed per partner dataset / vendor**, by wskazać, czyja kopia wyciekła; seedy można umieszczać w „databases, CRMs, marketing lists, third-party data deliveries”. [pewne] [blog Assumed](https://assumed.com/blog/canary-tokens-data-leak-prevention)
- Marketing obejmuje też CRM/HR i „security teams monitoring third-party vendors”, insider theft. [pewne] [assumed.com/home](https://assumed.com/home/), [detect-insider-theft](https://assumed.com/detect-insider-theft/), [is-your-vendor-lying](https://assumed.com/is-your-vendor-lying-heres-how-to-catch-them-red-handed-with-data-seeding/)
- Cennik: Email seed $1/seed/mies., Full seed (email+SMS+voice) $9/seed/mies., pakiety 25 = $179/mies., 50 = $249/mies., Compliance program — custom. [pewne] [assumed.com/pricing](https://assumed.com/pricing)
- Klient docelowy: głównie lead-gen / sprzedaż / compliance (TCPA-like), np. firma lead-gen z branży auto transport, insurance lead-gen. [pewne] [assumed.com](https://assumed.com/)
- Firma: Assumed LLC, Chicago. Finansowanie: nieznalezione [niepewne].
- Czego (wg stron) NIE robi: monitoringu dark webu / breach dumpów, wykrywania użycia poświadczeń (credential stuffing), automatycznego wysiewu przez API konkretnych SaaS, adresów pocztowych. [pewne co do braku na stronie głównej — może istnieć niezarejestrowane w źródłach]
- **Pokrycie koncepcji: ~60–70%** (rdzeń mechanizmu + atrybucja per vendor + cennik per seed). Różnica: rynek (lead-gen vs security/TPRM), brak kanałów credential/breach, brak integracji SaaS.

### 2.2 Thinkst Canary / Canarytokens
- Darmowe Canarytokens mają m.in. typ **„Unique email address”** i **„Credit Card”** oraz „MySQL Dump”, AWS keys, Fake App, itd. [pewne] [docs.canarytokens.org/guide](https://docs.canarytokens.org/guide/)
- Credit card canarytoken: prawdziwa, ważna karta (numer, data, CVC, generowane imię) — alert przy próbie użycia; rekomendacja „umieść wszędzie, gdzie przechowujesz dane płatnicze”; limity i opłata per wygenerowana karta; od 12.2024 stopniowo w konsolach Canary.tools. [pewne] [blog Thinkst 2023](https://blog.thinkst.com/2023/01/swipe-right-on-our-new-credit-card-tokens.html), [blog Thinkst 12.2024](https://blog.thinkst.com/2024/12/its-baaack-credit-card-canarytokens-are-now-on-your-consoles.html), [docs](https://docs.canarytokens.org/guide/credit-card-token)
- Pokrycie: **klocki** (pojedyncze tokeny e-mail/karta). Brak: tożsamości złożonej (telefon, hasło, adres), orkiestracji per vendor, atrybucji/raportu TPRM. Ale ma markę i bazę klientów — realne ryzyko, że doda „vendor canaries”.
- Pricing Thinkst Canary (sprzęt/licencje) — nie weryfikowałem w tym researchu [niepewne].

### 2.3 Tracebit
- Cloud-native „security canaries” (AWS, Azure, GCP, Kubernetes, CI/CD, stacje deweloperskie, canary credentials), Community Edition. [pewne] [tracebit.com/blog/series-a](https://tracebit.com/blog/series-a)
- Canary apps w Okta; Entra ID na roadmapie; Perimeter Sensors (decoy VPN/API na własnej domenie, Preview). [pewne] [tracebit.com/platform/identity](https://tracebit.com/platform/identity), [introducing-perimeter-sensors](https://tracebit.com/blog/introducing-perimeter-sensors)
- Artefakty decoy także w SaaS (Confluence, Salesforce) — ale chodzi o pliki-pułapki w środowisku klienta, nie o tożsamości u vendora. [pewne] [tracebit blog](https://tracebit.com/blog/canary-infrastructure-vs-real-world-ttps) (wg wyniku wyszukiwania)
- Finansowanie: seed $5M (lipiec 2024, Accel), Series A $20M (marzec 2026, FirstMark + Accel), łącznie ~$25M. [pewne] [SecurityWeek](https://www.securityweek.com/tracebit-raises-20m-for-cloud-native-deception-technology/), [tech.eu](https://tech.eu/2026/03/17/tracebit-raises-20m-series-a-to-expand-cloud-native-deception-tech/). Wycena ~$80M wg Dealroom [niepewne] [dealroom](https://dealroom.co/companies/tracebit/)
- Pokrycie: niskie (wnętrze własnej infrastruktury), ale mocny gracz w „canary” i dobrze dofinansowany.

### 2.4 Mine2 (mine2.io)
- Platforma deception („digital landmines”); blog o supply chain: fałszywe rekordy klientów/case’y i honeytoken API keys w Salesforce, decoy credentials w ticketach/wiki/repo, MineField, Cloud Mines. [pewne] [mine2 blog 03.2026](https://mine2.io/blog/2026-03-12-supply-chain-honeytokens/)
- Nie opisuje tożsamości per vendor z e-mailem/telefonem ani monitoringu inbound — rekordy wykrywają enumerację przez skompromitowaną integrację (OAuth), a nie wyciek u dostawcy. Firma prawdopodobnie z Indii (numer +91) [niepewne]. Free trial, cennik niepubliczny w źródle.
- Pokrycie: częściowe (pomysł „honey records w SaaS”).

### 2.5 Platformy enterprise deception (identity/AD/sieć) — niska bliskość
- **Zscaler Deception** (ex-Smokescreen, przejęty 2021): decoy users w katalogu, fałszywe konta w AD, automatyczna blokada. [pewne] [zscaler.com/products/deception-technology](https://zscaler.com/products/deception-technology), [SC Media](https://www.scworld.com/news/deception/sentinelone-adds-identity-to-xdr-portfolio-by-acquiring-attivo-networks)
- **Acalvio ShadowPlex**: automatyczne tworzenie/rotacja honeytokenów i decoy credentials w AD/chmurze, zasila ITDR. [pewne] [acalvio.com identity-protection](https://www.acalvio.com/preemptive-security/identity-protection/)
- **Attivo → SentinelOne** (przejęcie za $616.5M, 2022). [pewne] [TechCrunch](https://techcrunch.com/2022/03/16/sentinelone-scoops-up-attivo-networks-for-617m), [Forrester](https://www.forrester.com/blogs/sentinelone-secures-identity-first-deception-second-in-attivo-acquisition)
- **Illusive → Proofpoint** (Identity Threat Defense). Szczegóły transakcji niezweryfikowane. [niepewne] [Omdia](https://omdia.tech.informa.com/om029011/proofpoint-acquires-identity-detection-and-response-vendor-illusive)
- **CounterCraft**: deception + threat intel, ActiveBehavior (fałszywi użytkownicy z „pattern of life”), zewnętrzne kampanie deception. [pewne – materiały vendora] [countercraftsec.com](https://www.countercraftsec.com/landings/the-platform-that-turns-attacker-behavior-into-actionable-threat-intelligence/), [blog](https://www.countercraftsec.com/blog/canary-tokens-honeytokens-explained/)
- **Lupovis**: Snare (decoys), Prowl (feed threat intel), „leaked credentials” jako pre-breach event. [częściowo niepewne] [Infosecurity](https://www.infosecurity-magazine.com/directory/lupovis/), [G2](https://www.g2.com/de/sellers/lupovis)
- Wspólne: chronią **własną** sieć/tożsamości klienta; nie wysiewają tożsamości do vendorów i nie monitorują inbound na kanałach konsumenckich. Ale GigaOm Radar pokazuje dojrzały, skonsolidowany rynek deception. [GigaOm](https://portal.gigaom.com/reprint/gigaom-radar-for-deception-technology-241168-acalvio)

### 2.6 Threat intel / monitoring wycieków (komplementarne, potencjalni partnerzy/źródła danych)
- **Have I Been Pwned – Domain Search**: monitoring całej zweryfikowanej domeny, powiadomienia o nowych breachach; darmowe do 10 adresów w domenie, potem subskrypcja (np. Pwned 1 $3.95/mies.). [pewne – cena może być nieaktualna] [support HIBP](https://support.haveibeenpwned.com/hc/en-au/articles/15316197244559-How-do-I-get-started-with-Domain-Search-monitoring), [Troy Hunt](https://www.troyhunt.com/welcome-to-the-new-have-i-been-pwned-domain-search-subscription-service/). → Kanarek na własnej domenie + HIBP = tani kanał „breach dump” od ręki. Tu jest commodity.
- **SpyCloud**: odzyskane dane z breachy i stealer logów, moduł supply chain/third-party; cena per liczba chronionych tożsamości, tylko roczne kontrakty, brak cennika. [pewne] [spycloud.com/pricing](https://spycloud.com/pricing/), [AWS blog](https://aws.amazon.com/blogs/awsmarketplace/shorten-the-time-from-credential-exposure-to-remediation-with-spycloud/)
- **Flare**: Threat Exposure Management — clear/dark web, stealer logi, skompromitowane poświadczenia. [pewne] [flare.io stealer logs](https://flare.io/?p=15944)
- **Recorded Future Third-Party Intelligence**: alerty o breachach vendorów, wzmiankach na leak sites, wyciekach poświadczeń; cena per liczba monitorowanych vendorów (wg konkurenta Bitsight). [vendor marketing] [recordedfuture.com](https://www.recordedfuture.com/products/third-party-intelligence), [Bitsight](https://www.bitsight.com/guides/best-recorded-future-alternatives-third-party-intelligence)
- Różnica: wykrywają wyciek, gdy dane już **są** w obiegu/na forum i przypisują go po nazwie ofiary; nie mają deterministycznej atrybucji „to ten vendor, bo tylko on miał ten rekord” i nie łapią cichych wycieków (np. sprzedaż listy, phishing bez publikacji dumpu).

### 2.7 Konsumenckie aliasy / tożsamości per serwis (prior art po stronie konsumenta)
- **SimpleLogin** (Proton): inny alias e-mail dla każdej strony, open source. [pewne] [simplelogin.io](https://simplelogin.io/)
- **Firefox Relay, addy.io, EmailAlias.io** (ten ostatni reklamuje „built-in leak detection”). [pewne] [Techlore](https://techlore.tech/email-aliasing-how-to-stop-handing-out-your-real-email-address/), [ghacks addy.io](https://www.ghacks.net/2019/11/25/a-look-at-the-email-forwarding-service-anonaddy/), [EmailAlias.io addon](https://addons.mozilla.org/addon/emailalias-io/)
- **Cloaked**: e-mail + numer telefonu per strona, wbudowany menedżer haseł; Series A $25M (2023), łącznie ~$29M; doniesienie BusinessWire o $375M Series B — **niezweryfikowane/sprzeczne**. [TechCrunch](https://techcrunch.com/2023/10/03/cloaked-manages-your-logins-with-proxy-emails-phone-numbers-and-a-built-in-password-manager), [BusinessWire](https://www.businesswire.com/news/home/20231003956240/en)
- **MySudo** (Anonyome): „Sudo” = osobna tożsamość z telefonem, e-mailem i wirtualną kartą per cel (tel. US/CA/UK, karty tylko US). [pewne] [support MySudo](https://support.mysudo.com/hc/en-us/articles/360019976014-MySudo-Overview), [Anonyome](https://anonyome.com/resources/blog/mysudo-virtual-cards-are-here/)
- HN: użytkownicy z adresem per serwis atrybuują wycieki (np. przypadek Apollo „Contributor Network”). [mirror HN, niepewny co do kompletności] [hn.svelte.dev/item/47649117](https://hn.svelte.dev/item/47649117)
- Wniosek: idea „unikalny identyfikator per podmiot → wiem, kto wyciekł” jest powszechnie znana konsumentom. Nowe byłoby tylko odwrócenie: **firma** robi to systemowo wobec własnych dostawców.

### 2.8 Branża mailingowa / spamtrapy (prior art „seedingu”)
- Seeded spam traps — adresy rozsiewane celowo, by wykryć scraping/kupowanie list; M3AAWG wymienia „list leakage” jako cel trapów. [pewne] [M3AAWG BCP 2016](https://m3aawg.org/sites/default/files/m3aawg-spamtrap-operations-bcp-2016-08.pdf), [Spamhaus](https://www.spamhaus.org/resource-hub/deliverability/spamtraps-fix-the-problem-not-the-symptom/), [DomainTools](https://www.domaintools.com/blog/spamtraps-creating-and-seeding)
- „Seed names” w wynajmowanych listach direct-mail (salting) — praktyka powszechnie znana w branży, ale w tym researchu **nie znalazłem dobrego źródła pierwotnego** [niepewne — do uzupełnienia].

### 2.9 Prior art akademicki (ważne dla patentowalności i „przełomowości”)
- **Tripwire** (DeBlasio i in., UCSD, IMC 2017): bot zarejestrował konta na ~2300 stronach, każde z unikalnym e-mailem i różną siłą hasła; logowania do skrzynek u dużego providera = dowód włamania do strony (reuse hasła); 19 stron (~1%) skompromitowanych, w tym serwis z top-500 Alexa; praktycznie zero false positives; 100 000 kont kontrolnych. **To dokładnie kanał „próby logowania poświadczeniami kanarka” + atrybucja per serwis.** [pewne] [UCSD](https://today.ucsd.edu:443/story/tripwire), [paper PDF](https://www.escholarship.org/content/qt8wv360xq/qt8wv360xq.pdf?t=pf1mah), [CSO](https://www.csoonline.com/article/3242148/researchers-tool-uncovers-website-breaches.html)
- **CanaryTrap** (Farooqi, Musa, Shafiq, Zaffar, 2020): honeytoken e-mail udostępniany aplikacjom third-party na Facebooku, monitoring maili; 1024 aplikacje, wykryte nadużycia (ransomware, spam, targetowanie). [pewne] [arXiv 2006.15794](https://arxiv.org/abs/2006.15794). Publikacja na PETS 2021 — [niepewne, nie zweryfikowano].
- SMTP honeypots + canary e-maile do wykrywania wycieków poświadczeń. [ResearchGate](https://www.researchgate.net/publication/341056699_Detecting_credential_leaks_using_SMTP_honeypots)
- Patenty na honeytoken rekordy w bazach (sformatowane jak prawdziwi klienci) — z uwagą, że „sophisticated fraud rings are adept at identifying honeytoken data”. [USPTO 8880435](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/8880435); Acra (Cossack Labs) „poison records” w DB. [dev.to](https://dev.to/cossacklabs/acra-features-data-leakage-detection-57aj)
- → **Patent na samą metodę raczej nie przejdzie** (prior art z 2017/2020 + komercyjny Assumed). Ewentualnie na konkretną orkiestrację/scoring.

### 2.10 DSPM/DLP (Imperva, Cyera, Varonis)
- Nie znalazłem dowodu, że Imperva/Cyera/Varonis oferują honey records jako funkcję; DSPM to discovery/klasyfikacja, honeytokeny byłyby warstwą uzupełniającą. [niepewne] [Palo Alto DSPM](https://www.paloaltonetworks.com/cyberpedia/dspm-enterprise-data-security), [Aikido](https://www.aikido.dev/blog/what-is-dspm)

### 2.11 Wyszukiwania „startupów od vendor-breach canaries”
- Zapytania: „synthetic identity canary vendor breach detection”, „honeytoken SaaS third party”, „seeded identities SaaS vendor subprocessor early warning”, „startup plants fake customer identities in vendors” — **brak dedykowanego produktu poza Assumed** (i blogami Mine2). Jeden poradnik zaleca „zero-privilege canary identities in each cloud and key SaaS platform”, ale to wewnątrz tenantów klienta. [decryptiondigest](https://www.decryptiondigest.com/blog/how-to-deploy-canary-tokens-honeytokens-breach-detection), [nhimg](https://nhimg.org/honeytokens-and-canary-credentials-guide)
- Uwaga: brak wyniku w wyszukiwarce ≠ brak konkurenta (stealth startupy, funkcje w produktach TPRM). [niepewne]

---

## 3. Mapa: co jest commodity, co jest luką

| Element koncepcji | Status | Kto już ma |
|---|---|---|
| Unikalny e-mail per podmiot do atrybucji | **Commodity** | Canarytokens (email), SimpleLogin/Relay/Cloaked, Assumed |
| Wirtualny numer + SMS/voice monitoring seedów | **Istnieje komercyjnie** | Assumed ($9/seed), MySudo/Cloaked (konsument) |
| Kanarek-karta płatnicza | **Istnieje** | Thinkst credit card token |
| Próby logowania poświadczeniami kanarka jako dowód wycieku | **Prior art** (badawczo), brak gotowego B2B produktu | Tripwire (2017) |
| Monitoring breach dumpów / stealer logów dla domeny | **Commodity** | HIBP Domain Search, SpyCloud, Flare, Recorded Future |
| Honey records w Salesforce/SaaS | **Częściowo** | Mine2, Tracebit (artefakty) |
| **Automatyczny wysiew per vendor przez API SaaS (HubSpot, Zendesk, Mixpanel, Klaviyo…) + rejestr „kto dostał który kanarek”** | **Luka** (nie znalazłem) | — |
| **Fuzja wielu kanałów (inbound + credential use + dumpy) → jedna oś czasu i scoring pewności atrybucji** | **Luka** | — |
| **Raport dowodowy dla TPRM / RODO art. 33 (72h) / umów DPA z subprocesorami** | **Luka** (Assumed robi evidence trail, ale pod lead-gen/compliance) | częściowo Assumed |
| Rozróżnianie „legalny marketing vendora” vs „wyciek” (baseline per vendor) | **Luka / trudne** | — |
| Sieć/benchmark: ten sam vendor wycieka u wielu klientów → wczesne ostrzeżenie dla wszystkich | **Luka, potencjalny moat (efekt sieciowy)** | — |

---

## 4. Ryzyka praktyczne i prawne

### 4.1 ToS dostawców
- **CRM/helpdesk/analityka/e-mail marketing**: kanarek to rekord kontaktu w *własnym* tenancie klienta, a nie fałszywe konto u vendora → zwykle niskie ryzyko ToS (klient kontroluje swoje dane). Nie znalazłem zapisów ToS HubSpot/Salesforce zakazujących testowych kontaktów — **nie weryfikowano** [niepewne]. Ryzyko praktyczne: kanarki zużywają limity kontaktów (koszt w modelach per-contact) i trafiają do kampanii (szum).
- **Płatności/KYC — wysokie ryzyko.** Stripe AUP zakazuje podawania „false, inaccurate, or misleading information”; fałszywe dane mogą skutkować zawieszeniem konta. [Stripe AUP](https://stripe.com/en-jp/legal/consumer/acceptable-use), [Stripe SSA](https://stripe.com/ssa). Syntetyczna tożsamość przechodząca KYC to w praktyce **synthetic identity fraud** (fałszywe dokumenty) — nie robić; zamiast tego kanarki uzgodnione z vendorem lub karta-kanarek typu Thinkst (prawdziwa karta, wydana legalnie). Wnioski prawne = moja interpretacja, wymaga prawnika.
- Telekom: numery w PL wymagają dokumentów (rejestracja firmy, adres w obszarze numeracji) — skalowanie tysięcy numerów pod jedną firmą jest widoczne i może zostać zakwestionowane. [Twilio PL regulatory](https://www.twilio.com/en-us/guidelines/pl/regulatory)

### 4.2 RODO
- Rozumowanie: dane fikcyjnej osoby, która nie istnieje, nie dotyczą „zidentyfikowanej lub możliwej do zidentyfikowania osoby fizycznej” (art. 4 pkt 1), a do informacji anonimowych RODO nie stosuje się (motyw 26). EDPS traktuje status danych syntetycznych jako kwestię otwartą, ale głównie w kontekście danych syntetycznych generowanych **z** prawdziwych zbiorów (ryzyko re-identyfikacji). [EDPS blog](https://edps.europa.eu/press-publications/press-news/blog/future-privacy-synthetic_en), [EDPB wytyczne 02/2026 o anonimizacji (projekt)](https://www.edpb.europa.eu/system/files/2026-09/edpb_guidelines_202602_anonymisation_v1_en_0.pdf)
- Zastrzeżenia (moja analiza, do potwierdzenia prawnie):
  1. Kanarki generowane „od zera” (nie z danych realnych klientów) → najmocniejszy argument, że to nie są dane osobowe.
  2. **Kolizja z realną osobą** (imię+nazwisko+adres istniejący) może uczynić rekord danymi osobowymi realnej osoby → używać nieistniejących adresów / kontrolowanych skrytek, nazwisk z kontrolą kolizji.
  3. **Monitorowane wiadomości przychodzące zawierają dane osobowe nadawców** (pracownicy vendorów, marketerzy, przestępcy, numery dzwoniących) → przetwarzanie danych osobowych przez platformę; podstawa: prawnie uzasadniony interes (bezpieczeństwo), retencja, DPA z klientem.
  4. Numer telefonu/ e-mail kanarka jest przypisany do firmy-operatora — to dane firmy, nie osoby (OK).

### 4.3 Koszty numerów
- Twilio: numer komórkowy PL ~$4.00/mies. (+ wymogi regulacyjne). [Twilio Voice PL](https://www.twilio.com/en-us/voice/pricing/pl). 10 vendorów × 3 kanarki × 50 klientów = 1500 numerów ≈ $6000/mies. samych numerów → telefon tylko dla wybranych vendorów, e-mail (prawie darmowy na catch-all) jako domyślny.
- Benchmark: Assumed full seed $9/mies., e-mail seed $1/mies. [assumed.com/pricing](https://assumed.com/pricing) — wyznacza oczekiwania cenowe za „seed”.

### 4.4 False positives
- Kanarek wpisany do e-mail marketingu **dostaje legalne maile** od tego vendora/klienta → potrzebny baseline (whitelista nadawców per vendor). Blog podkreśla, że kanarki mailowe mogą być zakłócane legalnymi wysyłkami vendora. [Assumed blog](https://assumed.com/blog/canary-tokens-data-leak-prevention)
- Spam do nowych adresów bez wycieku: zgadywanie adresów (słownikowe na catch-all), scraping, przejęcia list przez enrichment (np. Apollo „Contributor Network” — legalne(?) udostępnianie danych przez vendora to też „wyciek”, ale innego typu). [HN mirror](https://hn.svelte.dev/item/47649117) → używać losowych, niezgadywalnych local-partów; catch-all odrzucać/oznaczać adresy spoza rejestru.
- Tripwire: kanał „logowanie do skrzynki” praktycznie bez FP (100k kont kontrolnych bez dostępu). [UCSD](https://today.ucsd.edu:443/story/tripwire)
- Sygnał rzadki: w Tripwire tylko ~1% stron w kilka lat → produkt przez większość czasu „milczy”; trudność z udowodnieniem wartości (problem retencji/sprzedaży).

### 4.5 Wykrywanie kanarków przez atakujących
- Numery wirtualne są łatwo filtrowane przez Line Type Intelligence (non-fixed VoIP) — to standard w antyfraudzie. [Twilio Lookup](https://www.twilio.com/en-us/blog/products/launches/generally-available-lookup-line-type-intelligence), [Twilio blog](https://www.twilio.com/en-us/blog/filter-voip-before-otp-verification)
- Wspólna domena kanarków (np. @canary-xyz.com) lub wzorce (te same nazwy, brak historii aktywności) → po pierwszym ujawnieniu atakujący wytną całą domenę. Potrzebne: wiele domen, domeny „wyglądające jak prawdziwe”, e-maile u dużych providerów (jak Tripwire — duży provider pocztowy), historia/„pattern of life” (por. CounterCraft ActiveBehavior).
- Patent USPTO wprost zauważa, że wyrafinowane grupy fraudowe rozpoznają honeytokeny. [USPTO 8880435](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/8880435)
- Ale: przy masowym dumpie (miliony rekordów) atakujący rzadko filtruje; kanał „pojawienie się w dumpie” jest odporny. Thinkst: samo ryzyko, że karta jest kanarkiem, odstrasza („conspicuous deception”). [Thinkst](https://blog.thinkst.com/2023/01/swipe-right-on-our-new-credit-card-tokens.html)

### 4.6 Ryzyko konkurencyjne
- Thinkst/Tracebit mogą dodać „vendor canaries” jako feature (mają markę, klientów, $25M Tracebit). Assumed może zmienić pozycjonowanie z lead-gen na security. SpyCloud/Recorded Future mogą zbudować wysiew i od razu mieć kanał dumpów.

---

## 5. Co mogłoby uczynić produkt faktycznie wyróżniającym się (nie powielającym)
1. **Integracje „seed-by-API”** z top 30 SaaS w B2C (HubSpot, Salesforce, Zendesk, Intercom, Mixpanel, Amplitude, Segment, Klaviyo, Braze, Mailchimp…), z automatyczną rotacją i rejestrem przypisań — tego nikt nie sprzedaje.
2. **Efekt sieciowy / „Waze dla wycieków vendorów”**: ten sam vendor wycieka u wielu klientów → alert dla całej sieci, zanim vendor ogłosi incydent; ranking vendorów oparty na faktach, nie kwestionariuszach (vs. Bitsight/SecurityScorecard/RF).
3. **Fuzja sygnałów + scoring pewności atrybucji** (inbound + credential use à la Tripwire + dumpy przez HIBP/partnerów).
4. **Pakiet dowodowy RODO/NIS2/DORA** (oś czasu, łańcuch dowodowy) dla zgłoszeń 72h i roszczeń z DPA wobec subprocesorów.
5. Kanarki „uzgodnione z vendorem” dla płatności/KYC zamiast fałszywego KYC.

---

## 6. Otwarte / do weryfikacji
- Finansowanie i skala Assumed (Crunchbase niesprawdzony).
- Źródło pierwotne o „seed names” w branży list rental/direct mail.
- ToS HubSpot/Salesforce/Zendesk co do testowych/fikcyjnych kontaktów i limitów.
- Czy produkty TPRM (Bitsight, SecurityScorecard, UpGuard, Black Kite) mają funkcje seedingu — nie sprawdzono.
- Status publikacji CanaryTrap (PETS?), Cloaked $375M (prawdopodobnie błąd).
- Opinia prawnika co do RODO (dane nadawców w monitorowanych skrzynkach) i telekomu PL.
