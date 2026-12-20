# Wycieki danych w mniejszych i średnich platformach, wycieki przez łańcuch dostaw SaaS oraz statystyki zbiorcze (2025–2026)

Stan wiedzy na 2026-12-20. Wszystkie liczby pochodzą ze źródeł podanych przy każdym punkcie. Wyniki wyszukiwania i pobrane strony były streszczane przez narzędzia pośredniczące. Tam, gdzie źródła są wtórne lub się różnią, zaznaczono to wprost.

## 1. Które mniejsze i średnie platformy padły ofiarą wycieku w latach 2025–2026, w jaki sposób i z jakimi skutkami (w tym przykłady z Polski)?

### Wniosek
Mniejsze platformy rzadko tracą dane przez zaawansowane ataki. Najczęstsze przyczyny to źle skonfigurowane lub publicznie dostępne bazy danych w chmurze (Tea/Firebase, TeaOnHer), skradzione dane logowania do wewnętrznego portalu bez MFA (PowerSchool), phishing lub smishing na pracowników SaaS (Mixpanel, lista mailingowa Troya Hunta w Mailchimp) oraz przejęcie zewnętrznego dostawcy obsługi klienta (Discord). W Polsce w latach 2025–2026 wycieki dotknęły głównie sklepy internetowe średniej wielkości (Smyk – ransomware, SmartSPOT – ok. 75 tys. klientów, WK Dzik, Grycan, Deichmann). Wszystkie zgłosiły incydent do UODO i/lub CERT Polska.

### Cytowane ustalenia
**Aplikacje randkowe i typu „bezpieczeństwo w randkowaniu”**
- Tea Dating Advice (lipiec 2025): dane leżały w publicznie dostępnej bazie Google Firebase. Wyciekło ok. 72 tys. zdjęć (13 tys. zdjęć dowodów tożsamości, 59 tys. selfie) i ponad 1,1 mln prywatnych wiadomości, część z numerami telefonów i rozmowami o aborcji czy zdradzie. Około tydzień później doszło do drugiego wycieku. Tea czasowo wyłączyła czat. — [EFF Breachies 2025](https://www.eff.org/deeplinks/2025/12/breachies-2025-worst-weirdest-most-impactful-data-breaches-year)
- Przeciwko Tea złożono w Kalifornii dwa pozwy zbiorowe. — [NPR](https://www.npr.org/2025/08/02/nx-s1-5483886/tea-app-breach-hacked-whisper-networks); Tea wyłączyła DM — [CBS News](https://www.cbsnews.com/amp/miami/news/tea-dating-advice-app-data-breach)
- TeaOnHer (sierpień 2025): dane użytkowników były dostępne pod publicznym adresem URL, ujawniono też e-mail i hasło administratora. Wyciekły e-maile, nazwy użytkowników, zdjęcia dowodów i selfie. — [EFF](https://www.eff.org/deeplinks/2025/12/breachies-2025-worst-weirdest-most-impactful-data-breaches-year)
- Color Dating, Hello Cake i Lovense to kolejne mniejsze platformy z branży randkowej i intymnej, które EFF wymienia wśród naruszeń 2025 r. (bez szczegółów). — [EFF](https://www.eff.org/deeplinks/2025/12/breachies-2025-worst-weirdest-most-impactful-data-breaches-year)

**EdTech**
- PowerSchool (dostęp w grudniu 2024, ujawnienie w styczniu 2025): napastnik użył skradzionych danych logowania do wewnętrznego portalu wsparcia klienta, na którym nie było MFA. Dane ponad 60 mln uczniów i nauczycieli, w tym numery SSN, dokumentacja medyczna, oceny i informacje o edukacji specjalnej. Firma zapłaciła okup w nieujawnionej kwocie. Pozwali ją prokurator generalny Teksasu i okręg szkolny Memphis-Shelby. Student z Massachusetts przyznał się do włamania i wymuszenia 2,85 mln USD w BTC. — [EFF](https://www.eff.org/deeplinks/2025/12/breachies-2025-worst-weirdest-most-impactful-data-breaches-year)

**Analityka SaaS / dostawcy SDK**
- Mixpanel (listopad 2025): incydent zaczął się od kampanii phishingu SMS (smishing) wymierzonej w pracowników. Mixpanel poinformował OpenAI 25.11, a OpenAI ujawniło incydent dzień później i zrezygnowało z usług Mixpanel. — [secure.com](https://www.secure.com/news/mixpanel-breach); [EFF](https://www.eff.org/deeplinks/2025/12/breachies-2025-worst-weirdest-most-impactful-data-breaches-year)
- Wśród danych objętych incydentem Mixpanel była historyczna lista płacących subskrybentów PornHub. EFF krytykuje lakoniczny komunikat firmy. — [EFF](https://www.eff.org/deeplinks/2025/12/breachies-2025-worst-weirdest-most-impactful-data-breaches-year)
- Źródła wtórne podają, że 4 grudnia (wg tych źródeł w 2026 r.) Mixpanel ujawnił drugi incydent, spowodowany luką w zewnętrznym oprogramowaniu open source w aplikacji webowej. Nie zweryfikowano tego w źródle pierwotnym. — [secure.com](https://www.secure.com/news/mixpanel-breach)

**Platformy społecznościowe i komunikatory (wektor przez dostawcę)**
- Discord (wrzesień 2025): Discord nie został zhakowany bezpośrednio, dane wykradziono od zewnętrznego dostawcy obsługi klienta. NBC podaje ok. 70 tys. zdjęć dowodów tożsamości. Wyciekły też selfie z weryfikacji wieku, adresy, numery telefonów, adresy IP, wiadomości do supportu, typ płatności, 4 ostatnie cyfry karty i historia zakupów. — [NBC News](https://www.nbcnews.com/tech/tech-news/70000-government-id-photos-exposed-discord-user-hack-rcna236714); [EFF](https://www.eff.org/deeplinks/2025/12/breachies-2025-worst-weirdest-most-impactful-data-breaches-year). EFF wskazuje jako dostawcę Zendesk. Innej, często cytowanej nazwy dostawcy (5CA) nie udało się potwierdzić w żadnym źródle.

**Streaming i media (mniejsi gracze)**
- Plex (2025): wyciekły e-maile, nazwy użytkowników i hasze haseł, użytkownicy musieli zmienić hasła. Wcześniejszy wyciek z 2022 r. objął 15 mln użytkowników. — [EFF](https://www.eff.org/deeplinks/2025/12/breachies-2025-worst-weirdest-most-impactful-data-breaches-year)

**Inne mniejsze przypadki z 2025 r.**
- Catwatchful (stalkerware, lipiec 2025): dane z 26 tys. urządzeń ofiar oraz e-maile i hasła klientów. — [EFF](https://www.eff.org/deeplinks/2025/12/breachies-2025-worst-weirdest-most-impactful-data-breaches-year)
- TeslaMate (samodzielnie hostowane narzędzie): ponad 1300 publicznie dostępnych dashboardów z lokalizacją pojazdów. — [EFF](https://www.eff.org/deeplinks/2025/12/breachies-2025-worst-weirdest-most-impactful-data-breaches-year)
- Gravy Analytics (broker danych lokalizacyjnych, styczeń 2025): wykradziono historie lokalizacji milionów osób. — [EFF](https://www.eff.org/deeplinks/2025/12/breachies-2025-worst-weirdest-most-impactful-data-breaches-year)
- Troy Hunt (Mailchimp): phishing przechwycił dane logowania i wyeksportowano całą listę subskrybentów. — [EFF](https://www.eff.org/deeplinks/2025/12/breachies-2025-worst-weirdest-most-impactful-data-breaches-year)
- Według EFF do października 2025 zgłoszono w USA 2563 naruszenia. — [EFF](https://www.eff.org/deeplinks/2025/12/breachies-2025-worst-weirdest-most-impactful-data-breaches-year)

**Polska / CEE**
- Smyk (marzec 2025): atak ransomware, wyciekły dane klientów i projekty odzieży. Grupa Smyk zgłosiła naruszenie do UODO 18 marca, dzień po ataku. — [Fakt](https://www.fakt.pl/pieniadze/cyberatak-na-smyk-wyciekly-dane-klientow-i-projekty-odziezy/2jx7m1e)
- SmartSPOT (sklep internetowy): wyciekły dane ok. 75 tys. klientów (imię i nazwisko, adres, e-mail, telefon, historia zamówień, hasze haseł, bez PESEL). Firma zgłosiła incydent do UODO, operatora płatności, CERT Polska i policji. Jedno ze źródeł datuje powiadomienie klientów na 1.12.2026, ale daty w źródłach są niespójne. — [PropertyNews](https://www.propertynews.pl/technologie/wyciek-danych-klientow-smartspot-poszkodowanych-moze-byc-75-tys-osob,204197.html); [Wolne Media](https://wolnemedia.net/ze-sklepu-internetowego-wyciekly-dane-ok-75-tys-klientow)
- WK Dzik (marka sportowa): firma zgłosiła wyciek do UODO i CERT Polska i zadeklarowała przekazanie przejętych e-maili i telefonów do serwisu bezpiecznedane.gov.pl. — [android.com.pl](https://android.com.pl/tech/1000931-wyciek-danych-sklep-wk-dzik-reakcja/)
- Deichmann (PL): firma zawiadomiła UODO i ostrzegła klientów przed oszustami. — [ESKA](https://www.eska.pl/news/biznes/wyciek-danych-klientow-sieci-deichmann-spolka-ostrzega-przed-oszustami-aa-Fte4-mGup-e3jc.html)
- Dwa polskie sklepy z pościelą: dziennikarze odnaleźli dane ok. 130 tys. klientów. — [CyberDefence24](https://cyberdefence24.pl/cyberbezpieczenstwo/wycieki-danych/wyciekly-dane-130-tysiecy-klientow-dwoch-polskich-sklepow)
- Grycan zgłosił incydent do UODO (klienci kupujący jako „gość” nie byli objęci wyciekiem). — wg zbiorczego wyniku wyszukiwania, bez pierwotnego URL w wynikach; zob. [Warszawa W Pigułce](https://warszawawpigulce.pl/wyciek-danych-klientow-popularnej-firmy-hakerzy-zaatakowali-sklep-internetowy/) (przypisanie do Grycana niepotwierdzone)
- CERT Polska w raporcie rocznym 2025 (opublikowanym 8.04.2026) ma osobny rozdział „Wycieki danych” (s. 69). W kalendarium jest m.in. komunikat z 13.01.2025 o wycieku ze sklepbaterie.pl oraz udostępnienie danych z Genesis Market przez moje.cert.pl (marzec 2025). — [CERT Polska – Raport 2025 (PDF)](https://cert.pl/uploads/docs/Raport_CP_2025.pdf); [strona raportu EN](https://cert.pl/en/posts/2026/04/annual-report-2025/)
- Raport CSIRT GOV (ABW) za 2025 r. podaje, że liczba zarejestrowanych incydentów wzrosła o ponad jedną czwartą rok do roku. — [ABW raport 2025](https://abw.gov.pl/pl/aktualnosci/2841,Raport-o-stanie-bezpieczenstwa-cyberprzestrzeni-RP-w-2025-roku.pdf)
- Obowiązek z RODO: administrator ma 72 godziny od stwierdzenia naruszenia na zgłoszenie go Prezesowi UODO, a przy wysokim ryzyku musi też zawiadomić osoby, których dane dotyczą. — [poradnik websky-studio](https://websky-studio.pl/strefa-wiedzy/bezpieczenstwo/wyciek-danych-co-zrobic-pesel-bezpiecznedane/) (źródło wtórne; podstawa prawna: art. 33–34 RODO)

### Wnioski własne
- Powtarza się kilka schematów: (1) błędna konfiguracja chmury lub BaaS (Firebase, publiczne URL-e, wystawione dashboardy), (2) brak MFA na kontach wsparcia i administracji, (3) socjotechnika wobec pracowników SaaS (smishing, phishing), (4) przejęcie dostawcy obsługi klienta. Każdy z nich da się wykryć narzędziami do ciągłej kontroli konfiguracji (CSPM/SSPM), wymuszania MFA i inwentaryzacji dostawców.
- Szczególnie dotkliwe są wycieki danych KYC i weryfikacji wieku (dowody, selfie), bo tych danych nie da się „zmienić” jak hasła (Discord, Tea). Regulacje dotyczące weryfikacji wieku zwiększają ilość takich danych u małych platform.
- W Polsce wyciekom ze sklepów towarzyszy typowa sekwencja: zgłoszenie do UODO i CERT, powiadomienie klientów i ostrzeżenie przed oszustami, czasem przekazanie danych do bezpiecznedane.gov.pl. To potencjalny moduł „compliance i reagowania” w produkcie.

### Luki
- Nie udało się pobrać rozdziału „Wycieki danych” z raportu CERT Polska 2025 (PDF ma 41,8 MB). Brak liczb: ile było wycieków i zgłoszeń incydentów w PL.
- Brak potwierdzonych dat dla części polskich incydentów (SmartSPOT, WK Dzik, Grycan, Deichmann). Źródła są niespójne, a część może dotyczyć 2024 lub 2026 r.
- Nie znaleziono statystyk UODO o liczbie zgłoszonych naruszeń w 2025 r.
- Brak szczegółów incydentów w niszowych serwisach streamingowych i fintechach z CEE.

## 2. Jak działają ataki przez zewnętrzne integracje (OAuth, integracje SaaS, łańcuch dostaw) i dlaczego są tak skuteczne?

### Wniosek
W latach 2025–2026 napastnicy (UNC6395, ShinyHunters) przestali atakować samą platformę, np. Salesforce. Zamiast tego kradną tokeny OAuth zaufanych aplikacji zewnętrznych (Salesloft Drift, Gainsight). Jeden skompromitowany dostawca daje dostęp API do setek tenantów, bez phishingu i bez łamania MFA. W skradzionych danych napastnicy szukają potem kolejnych sekretów (kluczy AWS, tokenów Snowflake), co prowadzi do kaskady włamań. Podobnie działają robaki w ekosystemie npm (Shai-Hulud): kradną tokeny deweloperów i same się rozprzestrzeniają.

### Cytowane ustalenia
**Salesloft Drift → Salesforce (UNC6395, sierpień 2025)**
- Aktywność wobec klientów Salesforce trwała od 8 do 18 sierpnia 2025. Napastnik używał skradzionych tokenów OAuth integracji Drift. Salesforce podkreśla, że nie wykorzystano żadnej podatności platformy. — [Google GTIG](https://cloud.google.com/blog/topics/threat-intelligence/data-theft-salesforce-instances-via-salesloft-drift)
- Przebieg ataku: rekonesans przez zapytania `SELECT COUNT()` na obiektach Account, Opportunity, User i Case, potem masowy eksport (np. `FROM Case LIMIT 10000`). Następnie napastnik przeszukiwał dane w poszukiwaniu sekretów: kluczy AWS (`AKIA`), haseł i tokenów Snowflake. Kasował zadania zapytań, żeby utrudnić wykrycie, ale logi zostały. Użyte User-Agenty to m.in. `Salesforce-Multi-Org-Fetcher/1.0` i `python-requests/2.32.4`, ruch szedł przez Tor, DigitalOcean i AWS. — [Google GTIG](https://cloud.google.com/blog/topics/threat-intelligence/data-theft-salesforce-instances-via-salesloft-drift)
- 9 sierpnia napastnik użył też tokenów „Drift Email”, by dostać się do poczty w niewielkiej liczbie kont Google Workspace. 28.08 GTIG zalecił traktować wszystkie tokeny powiązane z Drift jako skompromitowane. 20.08 Salesloft i Salesforce unieważniły wszystkie tokeny, a Drift zniknął z AppExchange. — [Google GTIG](https://cloud.google.com/blog/topics/threat-intelligence/data-theft-salesforce-instances-via-salesloft-drift)
- Źródło włamania: już w marcu 2025 napastnik przejął konto GitHub Salesloft, następnie dostał się do środowiska AWS Drift i stamtąd wykradł tokeny OAuth. — [TechCrunch](https://techcrunch.com/2025/09/08/salesloft-says-drift-customer-data-thefts-linked-to-march-github-account-hack/)
- Szacunki mówią o ponad 700 poszkodowanych organizacjach na świecie (źródła wtórne). — [CSA](https://cloudsecurityalliance.org/articles/unpacking-the-salesloft-incident); [BleepingComputer](https://www.bleepingcomputer.com/news/security/salesloft-breached-to-steal-oauth-tokens-for-salesforce-data-theft-attacks)
- Zalecenia GTIG: ograniczyć zakresy uprawnień (scopes) aplikacji połączonych i unikać `full`, wymusić ograniczenia IP dla Connected App, odebrać „API Enabled” z profili i nadawać je przez Permission Sets, ustawić timeouty sesji, przeskanować obiekty CRM narzędziem TruffleHog, zrotować sekrety, monitorować zdarzenia `UniqueQuery`. — [Google GTIG](https://cloud.google.com/blog/topics/threat-intelligence/data-theft-salesforce-instances-via-salesloft-drift)

**Gainsight → Salesforce (ShinyHunters, listopad 2025)**
- Nieautoryzowany dostęp odbywał się przez aplikacje Gainsight zainstalowane u klientów, a nie przez lukę w Salesforce. Salesforce unieważnił tokeny i zdjął aplikacje z AppExchange. Zendesk, Gong.io i HubSpot zawiesiły swoje integracje z Gainsight. — [TechCrunch](https://techcrunch.com/2025/11/20/salesforce-says-some-of-its-customers-data-was-accessed-after-gainsight-breach/); [CPO Magazine](https://www.cpomagazine.com/cyber-security/third-party-breach-hits-salesforce-via-gainsight-app-integrations-impacting-over-200-organizations/)
- Według GTIG potencjalnie dotknięte jest ponad 200 instancji Salesforce. ShinyHunters twierdzą, że okradli prawie 1000 firm. Członek grupy twierdzi, że weszli do Gainsight dzięki sekretom wykradzionym w incydencie Salesloft (Gainsight sam był ofiarą tamtej kampanii), co pokazuje kaskadę włamań. — [The Register](https://www.theregister.com/2025/11/20/salesforce_gainsight_breach); [The Hacker News](https://thehackernews.com/2025/11/gainsight-expands-impacted-customer.html)

**Oracle Cloud (rose87168, marzec 2025, sporne)**
- Napastnik twierdzi, że wykradł ok. 6 mln rekordów z systemu logowania SSO (login.us2.oraclecloud.com), a potencjalnie dotkniętych jest ponad 140 tys. tenantów. Badacze przypuszczają, że wykorzystano lukę CVE-2021-35587 w Oracle Access Manager, która od grudnia 2022 jest w katalogu CISA KEV. Oracle zaprzeczył („No breach of Oracle Cloud”), ale The Register przedstawił dowody podważające to stanowisko. — [CloudSEK](https://www.cloudsek.com/blog/the-biggest-supply-chain-hack-of-2025-6m-records-for-sale-exfiltrated-from-oracle-cloud-affecting-over-140k-tenants); [Orca](https://orca.security/resources/blog/oracle-cloud-breach-exploiting-cve-2021-35587/); [The Register](https://www.theregister.com/2025/03/25/oracle_breach_update/)

**Kontekst: Snowflake (2024)**
- W kampanii Salesloft napastnik szukał tokenów Snowflake, co nawiązuje do kampanii z 2024 r. wymierzonej w konta Snowflake bez MFA. — [Google GTIG](https://cloud.google.com/blog/topics/threat-intelligence/data-theft-salesforce-instances-via-salesloft-drift) (szczegółów kampanii z 2024 r. w tym badaniu nie weryfikowano)

**Robaki npm (Shai-Hulud)**
- Pierwsza fala (wrzesień 2025) objęła co najmniej 187 pakietów, w tym ok. 25 pakietów CrowdStrike. Kroll szacuje ponad 700 pakietów. — [Krebs](https://krebsonsecurity.com/2025/09/self-replicating-worm-hits-180-software-packages/); [Kroll](https://www.kroll.com/en/publications/cyber/shai-hulud-returns-with-mass-credential-theft)
- Shai-Hulud 2.0 (listopad 2025) ujawnił ok. 400 tys. surowych sekretów, opublikowanych w ok. 30 tys. repozytoriów GitHub. Zainfekowanych było ok. 640 pakietów (SecurityWeek) lub 492 pakiety z ok. 132 mln pobrań miesięcznie (SOCRadar). — [BleepingComputer](https://www.bleepingcomputer.com/news/security/shai-hulud-20-npm-malware-attack-exposed-up-to-400-000-dev-secrets/); [SecurityWeek](https://www.securityweek.com/640-npm-packages-infected-in-new-shai-hulud-supply-chain-attack/amp/); [SOCRadar](https://socradar.io/shai-hulud-the-second-coming-npm-campaign/)
- Robak używa TruffleHog do wyszukiwania tokenów GitHub PAT, kluczy AWS, GCP i Azure oraz tokenów npm, a następnie publikuje zainfekowane wersje pakietów ofiary. — [UpGuard](https://www.upguard.com/blog/the-shai-hulud-attack-explained); [Trend Micro](https://www.trendmicro.com/tr_tr/research/25/i/npm-supply-chain-attack.html)
- Kolejne warianty w 2026 r.: ChainDrop (Aikido: co najmniej 868 pakietów i 1381 wersji, TechRadar: ponad 1300 pakietów) oraz „Mini Shai-Hulud” w ekosystemach keyv i cacheable (Sonatype: ponad 2200 komponentów). — [TechRadar](https://techradar.com/pro/security/new-chaindrop-worm-poisons-over-1-300-npm-packages-keyv-and-cacheable-among-those-hit); [Sonatype](https://www.sonatype.com/blog/mini-shai-hulud-npm-attack-more-than-2200-components-impacted)

**Inne przypadki z udziałem dostawców (2025)**
- TransUnion: dane 4,4 mln osób wyciekły przez „aplikację zewnętrzną” używaną w obsłudze klienta. — [EFF](https://www.eff.org/deeplinks/2025/12/breachies-2025-worst-weirdest-most-impactful-data-breaches-year)
- Blue Shield of California: błędnie skonfigurowany tag Google Analytics przez prawie 3 lata wysyłał dane 4,7 mln osób do Google. — [EFF](https://www.eff.org/deeplinks/2025/12/breachies-2025-worst-weirdest-most-impactful-data-breaches-year)

### Wnioski własne
- Dlaczego te ataki działają: (1) tokeny OAuth i refresh tokeny omijają MFA i SSO, bo integracja jest już „zaufana”, (2) integracje często mają szerokie zakresy uprawnień (`full`, „API Enabled”) i brak ograniczeń IP, (3) firmy nie mają spisu połączonych aplikacji i nie monitorują nietypowych wolumenów zapytań API, (4) w CRM, ticketach i repozytoriach leżą otwartym tekstem sekrety (klucze AWS, hasła), które otwierają drogę do kolejnych systemów, (5) jeden dostawca to jeden punkt awarii dla setek klientów, a wyciek sekretów u jednego dostawcy prowadzi do ataku na następnego (Salesloft → Gainsight).
- Wszystkie zalecenia GTIG (inwentaryzacja integracji, minimalne uprawnienia, monitoring zapytań, skanowanie sekretów, rotacja tokenów) to kategorie produktowe: SSPM, ITDR dla tożsamości nietechnicznych i NHI oraz secret scanning. Mniejsze firmy rzadko mają je wdrożone.

### Luki
- Brak oficjalnej, potwierdzonej liczby ofiar Salesloft Drift. Liczba ponad 700 pochodzi ze źródeł wtórnych.
- Nie zweryfikowano ostatecznych ustaleń w sprawie Oracle Cloud (np. pozwów, potwierdzenia przez Oracle) po marcu 2025.
- Nie zbadano kampanii vishingowej ShinyHunters/UNC6040 (fałszywa aplikacja Data Loader w Salesforce) ani incydentu Snowflake 2024 na podstawie źródeł pierwotnych.

## 3. Co mówią raporty branżowe (Verizon DBIR 2025/2026, IBM Cost of a Data Breach 2025/2026, ENISA, CERT Polska) o głównych wektorach ataków i kosztach?

### Wniosek
DBIR 2026 (dane z 2025 r.) po raz pierwszy w historii raportu wskazuje wykorzystanie podatności (31%) jako główny wektor wejścia, przed skradzionymi danymi logowania. Udział stron trzecich w naruszeniach wzrósł do 48%: z 15% (DBIR 2024) przez 30% (DBIR 2025). Według IBM 2026 średni koszt naruszenia to rekordowe 4,99 mln USD, a wykrycie i opanowanie trwa 247 dni. Kompromitacja łańcucha dostaw podnosi koszt bardziej niż jakikolwiek inny pojedynczy czynnik. W MŚP ransomware występuje w 88% naruszeń (DBIR 2025).

### Cytowane ustalenia
**Verizon DBIR 2025 (dane 11/2023–10/2024)**
- Raport objął 22 052 incydenty i 12 195 potwierdzonych naruszeń. Główne wektory wejścia: nadużycie danych logowania (22%) i wykorzystanie podatności (20%, wzrost o 34% r/r). — [Infosecurity Magazine](https://www.infosecurity-magazine.com/news/verizon-dbir-jump-vulnerability/); [Verizon](https://www.verizon.com/about/news/2025-data-breach-investigations-report)
- Udział stron trzecich w naruszeniach podwoił się z 15% do 30%. — [Help Net Security](https://www.helpnetsecurity.com/2025/04/23/verizon-2025-data-breach-investigations-report-dbir/); [The Register](https://www.theregister.com/2025/04/24/security_snafus_third_parties/)
- Ransomware występował w 44% naruszeń (wcześniej 32%). W MŚP było to 88%, w dużych organizacjach 39%. Mediana okupu spadła do 115 tys. USD (ze 150 tys.), a 64% ofiar odmówiło zapłaty. — [Infosecurity Magazine](https://infosecurity-magazine.com/news/verizon-dbir-smb-ransomware-attacks); [Verizon SMB snapshot (PDF)](https://www.verizon.com/business/resources/infographics/2025-dbir-smb-snapshot.pdf); [The Record](https://therecord.media/ransomware-in-half-of-all-data-breaches-verizon)

**Verizon DBIR 2026 (dane 11/2024–10/2025, publikacja 19.05.2026)**
- 31% naruszeń zaczyna się od wykorzystania podatności, pierwszy raz w 19-letniej historii raportu przed skradzionymi danymi logowania. — [Verizon](https://www.verizon.com/about/news/breach-industry-wide-dbir-finds)
- Udział stron trzecich wzrósł o 60% i obejmuje 48% wszystkich naruszeń. — [Verizon](https://www.verizon.com/about/news/breach-industry-wide-dbir-finds)
- Socjotechnika mobilna (SMS, połączenia głosowe) jest o 40% skuteczniejsza niż klasyczny phishing e-mailowy. Odsetek pracowników korzystających z shadow AI wzrósł z 15% do 45%. — [Verizon](https://www.verizon.com/about/news/breach-industry-wide-dbir-finds)
- Ransomware występował w 48% naruszeń (wcześniej 44%), 69% ofiar nie zapłaciło. Połowa ofiar ransomware, których dane logowania wcześniej wyciekły, została zaatakowana w ciągu 95 dni. Mediana czasu do pełnego wdrożenia poprawki to 43 dni (wcześniej 32). W pełni załatano tylko 26% podatności z katalogu CISA KEV (wcześniej 38%). Tylko 23% zewnętrznych organizacji w pełni naprawiło problemy z MFA. — [Help Net Security](https://helpnetsecurity.com/2026/05/20/verizon-2026-dbir-findings)
- Źródła wtórne różnie podają udział nadużycia danych logowania w DBIR 2026: 13% albo 36%. — [TechRepublic](https://www.techrepublic.com/article/news-verizon-dbir-vulnerability-exploitation-2026/); [TechTarget](https://www.techtarget.com/cybersecurity/news/366643420/Verizon-2026-DBIR-6-key-takeaways-for-CISOs). Sprzeczność nierozstrzygnięta.

**IBM Cost of a Data Breach 2025**
- Globalna średnia to 4,44 mln USD, spadek o 9% z 4,88 mln (pierwszy spadek od 5 lat). — [Help Net Security](https://helpnetsecurity.com/2025/08/04/ibm-cost-data-breach-report-2025); [IBM](https://www.ibm.com/think/x-force/2025-cost-of-a-data-breach-navigating-ai)
- 20% organizacji doświadczyło naruszenia związanego z shadow AI, co podnosiło koszt o 670 tys. USD. Polityki dotyczące AI ma tylko 37% firm. 13% zgłosiło naruszenie modeli lub aplikacji AI, z czego 97% nie miało właściwej kontroli dostępu. — [IBM newsroom](https://newsroom.ibm.com/2025-07-30-ibm-report-13-of-organizations-reported-breaches-of-ai-models-or-applications,-97-of-which-reported-lacking-proper-ai-access-controls)

**IBM Cost of a Data Breach 2026 (ponad 600 organizacji, naruszenia 03/2025–02/2026)**
- Globalna średnia to rekordowe 4,99 mln USD (+12%), w USA 11,5 mln USD. Naruszenia z udziałem AI kosztują średnio ok. 6 mln USD. — [IBM newsroom](https://newsroom.ibm.com/2026-07-29-ibm-study-one-in-four-malicious-breaches-are-ai-enabled,-costing-companies-6-million-on-average); [Help Net Security](https://www.helpnetsecurity.com/2026/07/30/ibm-cost-of-a-data-breach-2026/)
- Średni czas wykrycia i opanowania to 247 dni (183 dni na wykrycie i 64 na opanowanie), co odwraca pięcioletni trend spadkowy. Naruszenia trwające ponad 200 dni kosztują o ok. 1/3 więcej. — [eSecurityPlanet](https://www.esecurityplanet.com/cybersecurity/ibm-2026-cost-of-a-data-breach-report-key-findings/); [Help Net Security](https://www.helpnetsecurity.com/2026/07/30/ibm-cost-of-a-data-breach-2026/)
- Phishing jest głównym wektorem wejścia czwarty rok z rzędu. Najdroższe wektory to vishing i smishing, a następnie podszywanie się pod helpdesk. Kompromitacja łańcucha dostaw podnosi koszt najbardziej ze wszystkich pojedynczych czynników i, obok nośników wymiennych, najdłużej trwa jej wykrycie i opanowanie. — [Help Net Security](https://www.helpnetsecurity.com/2026/07/30/ibm-cost-of-a-data-breach-2026/)
- Ok. 1 na 6 naruszeń ujawnił sam napastnik i to najdroższa ścieżka wykrycia. Własne zespoły wykryły ok. 4 na 10 naruszeń i zamknęły je ok. 5 tygodni szybciej. — [Help Net Security](https://www.helpnetsecurity.com/2026/07/30/ibm-cost-of-a-data-breach-2026/)
- Shadow AI pojawiło się w 43% incydentów. 92% firm z incydentem AI nie miało RBAC ani MFA. Mniej niż połowa zabezpiecza tożsamości nietechniczne (NHI) w przepływach AI. Ponad połowa nie szyfrowała danych wrażliwych. Ransomware dotknął ok. 4 na 10 organizacji, które miały naruszenie. — [Help Net Security](https://www.helpnetsecurity.com/2026/07/30/ibm-cost-of-a-data-breach-2026/)
- Firmy stosujące AI i automatyzację w bezpieczeństwie zamykały naruszenia ok. 2 miesiące szybciej i płaciły średnio o 1,93 mln USD mniej. Drugim po DevSecOps czynnikiem obniżającym koszty jest IAM. — [IBM](https://www.ibm.com/reports/data-breach); [Help Net Security](https://www.helpnetsecurity.com/2026/07/30/ibm-cost-of-a-data-breach-2026/)

**ENISA Threat Landscape**
- ETL 2025 (4875 incydentów, 07/2024–06/2025): phishing odpowiadał za ok. 60% początkowych włamań, wykorzystanie podatności za 21,3%. Na początku 2025 r. phishing wspierany przez AI stanowił ponad 80% obserwowanej socjotechniki. — [ENISA](https://www.enisa.europa.eu/news/etl-2025-eu-consistently-targeted-by-diverse-yet-convergent-threat-groups); [Infosecurity Magazine](https://www.infosecurity-magazine.com/news/phishing-dominates-euwide/)
- Edycja 2026 (obejmująca rok 2025) stosuje inną metodologię. Wektor udało się ustalić tylko w 5% przypadków, a w 60% z nich była to podatność. — wg zbiorczego wyniku wyszukiwania; [ENISA ETL PDF v1.3](https://www.enisa.europa.eu/sites/default/files/2026-09/ENISA%20Threat%20Landscape%202025_v1.3_September2026_0.pdf) (wymaga weryfikacji w źródle)

**CERT Polska / PL**
- Raport roczny CERT Polska 2025 opublikowano 8.04.2026. Zawiera rozdziały o ransomware, APT, podatnościach i wyciekach danych (s. 28–71) oraz statystyki (od s. 114). Liczb nie udało się wyciągnąć. — [CERT Polska](https://cert.pl/en/posts/2026/04/annual-report-2025/)
- CSIRT GOV: liczba incydentów w 2025 r. wzrosła o ponad 25% r/r. — [ABW](https://abw.gov.pl/pl/aktualnosci/2841,Raport-o-stanie-bezpieczenstwa-cyberprzestrzeni-RP-w-2025-roku.pdf)

### Wnioski własne
- Trend jest jednoznaczny: udział stron trzecich rośnie z 15% przez 30% do 48%. Dostawcy i integracje odpowiadają dziś za prawie połowę naruszeń, a koszt kompromitacji łańcucha dostaw jest najwyższy spośród pojedynczych czynników.
- Raporty różnią się co do głównego wektora (DBIR: podatności, IBM i ENISA 2025: phishing), bo mają różne zbiory danych i metodologie. W materiałach sprzedażowych warto podawać oba ujęcia.
- Dla MŚP najważniejsza liczba to 88% naruszeń z ransomware. W połączeniu z faktem, że połowa ofiar z wcześniejszym wyciekiem danych logowania zostaje zaatakowana w ciągu 95 dni, przemawia to za produktem monitorującym wycieki danych logowania i wymuszającym rotację.

### Luki
- Brak precyzyjnych odsetków „human element”, phishingu i nadużycia danych logowania w DBIR 2026. Brak danych DBIR 2026 o MŚP i medianie okupu.
- Brak danych IBM 2026 według wielkości firmy, dla Polski lub UE oraz kwot dla poszczególnych wektorów. Nie potwierdzono średniego czasu wykrycia w IBM 2025.
- Brak liczb z raportu CERT Polska 2025 o wyciekach i ogólnej liczbie incydentów.

## 4. Jakich zabezpieczeń zwykle brakuje małym i średnim firmom?

### Wniosek
Analizy incydentów i raporty wskazują na powtarzalne braki: brak MFA na kontach administracyjnych i wsparcia, brak inwentaryzacji integracji i tokenów SaaS, brak skanowania sekretów, wolne łatanie podatności, brak monitoringu nietypowych zapytań API, brak szyfrowania i ładu nad AI. Do tego dochodzi brak własnego zespołu wykrywania (SOC), więc incydent często ujawnia dopiero napastnik.

### Cytowane ustalenia
- Brak MFA: w PowerSchool portal wsparcia nie miał MFA. — [EFF](https://www.eff.org/deeplinks/2025/12/breachies-2025-worst-weirdest-most-impactful-data-breaches-year). Tylko 23% zewnętrznych organizacji w pełni naprawiło problemy z MFA. — [Help Net Security / DBIR 2026](https://helpnetsecurity.com/2026/05/20/verizon-2026-dbir-findings)
- Błędne konfiguracje: publiczna baza Firebase w Tea, publiczne URL-e w TeaOnHer, ponad 1300 wystawionych dashboardów TeslaMate. — [EFF](https://www.eff.org/deeplinks/2025/12/breachies-2025-worst-weirdest-most-impactful-data-breaches-year). Połowa przypadków słabych haseł i błędnych uprawnień jest naprawiana dopiero po ok. 8 miesiącach. — [Help Net Security / DBIR 2026](https://helpnetsecurity.com/2026/05/20/verizon-2026-dbir-findings)
- Łatanie: mediana 43 dni do pełnego wdrożenia poprawki, załatano tylko 26% podatności z CISA KEV. — [Help Net Security](https://helpnetsecurity.com/2026/05/20/verizon-2026-dbir-findings). Oracle Cloud prawdopodobnie zaatakowano przez lukę z 2021 r., od 2022 r. obecną w KEV. — [Orca](https://orca.security/resources/blog/oracle-cloud-breach-exploiting-cve-2021-35587/)
- Sekrety otwartym tekstem i uprawnienia integracji: GTIG zaleca skanowanie obiektów CRM pod kątem `AKIA`, haseł i tokenów Snowflake, ograniczenie scopes, ograniczenia IP i odebranie „API Enabled”. Sam fakt tych zaleceń wskazuje, że te ustawienia zwykle są pozostawione domyślne. — [Google GTIG](https://cloud.google.com/blog/topics/threat-intelligence/data-theft-salesforce-instances-via-salesloft-drift)
- Wykrywanie: 1 na 6 naruszeń ujawnia napastnik, a własne zespoły wykrywają ok. 40%. — [Help Net Security / IBM 2026](https://www.helpnetsecurity.com/2026/07/30/ibm-cost-of-a-data-breach-2026/)
- Szyfrowanie, NHI i AI: ponad połowa firm nie szyfruje danych wrażliwych, mniej niż połowa zabezpiecza NHI, ok. 7 na 10 nie ma polityk AI. — [Help Net Security / IBM 2026](https://www.helpnetsecurity.com/2026/07/30/ibm-cost-of-a-data-breach-2026/). W 2025 r. polityki AI miało tylko 37% firm. — [IBM newsroom](https://newsroom.ibm.com/2025-07-30-ibm-report-13-of-organizations-reported-breaches-of-ai-models-or-applications,-97-of-which-reported-lacking-proper-ai-access-controls)
- Ransomware w MŚP: 88% naruszeń. — [Verizon SMB snapshot](https://www.verizon.com/business/resources/infographics/2025-dbir-smb-snapshot.pdf)
- Monitorowanie zależności: Shai-Hulud kradnie tokeny npm, GitHub i chmury ze stacji deweloperskich i CI. — [UpGuard](https://www.upguard.com/blog/the-shai-hulud-attack-explained)

### Wnioski własne
- Najbardziej obiecująca nisza produktowa dla małych i średnich platform to lekki, przystępny cenowo pakiet łączący: (1) inwentaryzację integracji SaaS i OAuth z oceną zakresów uprawnień i alertami o anomaliach wolumenu API, (2) skanowanie sekretów w repozytoriach, CRM i ticketach z automatyczną rotacją, (3) audyt konfiguracji chmury i BaaS (Firebase, S3, publiczne endpointy), (4) monitoring wycieków danych logowania i wymuszanie MFA, (5) moduł zgodności z RODO i NIS2 (72-godzinne zgłoszenie do UODO, rejestr naruszeń). Każdy element odpowiada konkretnemu incydentowi z lat 2025–2026.
- Firmy bez SOC potrzebują przede wszystkim alertów o wysokiej precyzji i gotowych playbooków (np. „odwołaj wszystkie tokeny aplikacji X”), a nie pełnego SIEM.

### Luki
- Nie znaleziono ankiet ilościowych o odsetku MŚP z MFA, SOC lub inwentaryzacją SaaS (np. raport CERT Polska o MŚP, Eurostat ICT security). Te dane trzeba uzupełnić.
- Brak danych o wydatkach MŚP na bezpieczeństwo w Polsce i CEE.
