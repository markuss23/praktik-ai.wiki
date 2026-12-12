## v1.2.0
 
### Novinky
 
Testy
- Nový systém testů s formáty `closed_questions`, `closed_questions_ai`, `open_question_ai`, `pretest` a `socratic_dialog_ai`
- Lektor připojuje testy ke kurzu přes `/courses/{course_id}/assessments`, student je plní přes `/courses/{course_id}/assessments/sessions`
- Testy jdou v pořadí `pretest`, `practice`, `assessment`, `course_final`
- Každý modul má povinný pretest (2 uzavřené a 1 otevřená otázka). Generátor kurzu ho vytváří sám, lektor mění texty přes `PUT /assessments/{course_assessment_id}/pretest`
- Dokončení kurzu se počítá ze splněných povinných testů modulů a závěrečného testu
 
AI
- AI styl: `GET/PATCH /auth/profile/ai-style` a `GET /catalogs/ai-styles`, nahrazuje `ai_tone` a `ai_expression_level`
- Spotřeba AI se ukládá do `ai_usage` i s cenou. `GET /ai-usage/me` vrací vlastní spotřebu, `GET /ai-usage/admin` smí jen superadmin
- `AI_DAILY_TOKEN_LIMIT` omezuje roli user, po překročení API vrací 429
- Podcast a myšlenková mapa modulu: `POST /agents/generate-module-podcast`, `POST /agents/generate-module-mindmap` a `GET /modules/{module_id}/podcast`
- Mentor: router dotazů, rerank top 5, nové parametry `use_history` a `scope=module|course`
 
Tikety
- Router `/tickets` nahrazuje `/module-tickets`
- Tiket jde navázat na modul, kurz, veřejný materiál, nebo být obecný
- Tiket řeší garant a superadmin, lektor jen u svých kurzů
- Nové stránky tiketů na frontendu
 
Kurzy a moduly
- Obrázky kurzu a modulu: `PUT/DELETE /courses/{course_id}/image` (lektor), `GET /courses/{course_id}/image/{filename}` a `GET /modules/{module_id}/image`
- Zapnuté mazání modulu `DELETE /modules/{module_id}` (soft delete, jen vlastník nebo superadmin)
- `POST /enrollments` obnoví opuštěný zápis. Studenta, kterého vyřadil lektor, smí vrátit jen garant nebo superadmin
 
Frontend
- Editor kurzu má 5 kroků
- Schvalování je náhled jen pro čtení s komentáři
- Modul má záložky Příručka, Procvičování a Test
 
Provoz
- `GET /health/ready` kontroluje DB a SeaweedFS, `GET /health` vrací `{"status":"ok"}`
 
### Úpravy
 
- Migrace 0011–0036 běží automaticky před startem API přes `scripts/migrate.py`. Migrace 0026 převádí staré procvičování do `assessment_session`, 0027 maže jeho tabulky
- Průběh generování je uložený v DB (`generation_progress`), takže je sdílený mezi workery
- Embeddingy: převod HTML na text, chunky 1500/200 s cestou Kurz > Modul > Blok
- Nové proměnné prostředí `ANTHROPIC_API_KEY`, `AI_DAILY_TOKEN_LIMIT` a `LOG_LEVEL`
- Aktualizované závislosti, Next.js 15.5.28
- Frontend: CSP Report-Only, bezpečnostní hlavičky, úpravy pro mobil
- Rys je dočasně skrytý, blokace kopírování je vypnutá
- Nové README a dokumentace, e2e testy v `qa/`
 
Odstraněno
- `/activities/practice-*` a `/activities/question-keywords`
- Staré `/agents/*` pro testy a `sql-agent-chat`
- `/superadmin/task-sessions*` a `/module-tickets`
- `/modules/{module_id}/complete`, `/modules/{module_id}/practice-questions`, `/modules/{module_id}/assessment` a `/modules/course/{course_id}/progress`
- `PUT /auth/profile`
 
### Opravy
 
- Skryté veřejné materiály vracejí 404
- Hodnotit jde jen schválené a cizí veřejné materiály
- Upload veřejného materiálu jen ve stavu draft nebo rejected
- Fork veřejného materiálu nedovolí změnit zamčená pole
- Editor obrázků zakazuje SVG (XSS), frontend sanitizuje HTML
- `DELETE /enrollments/{enrollment_id}` smí jen vlastník kurzu nebo superadmin
- Student vidí jen publikované kurzy a moduly, nebo ty, které jsou pro něj viditelné
 
## v1.0.0
 
### Novinky
 
Generování kurzů
- AI generování kurzu s automatickým opakováním při chybě
- Průběh generování kurzu se ukládá do databáze
- Podpora dalších typů souborů jako podkladů (markitdown)
 
Nové kategorie kurzů a modulů
- Úroveň kurzu, cílová skupina, předmět, požadavky, úroveň EQF a typ kurzu
- Kompetence KRAUU, Bloomova taxonomie, neuro principy a mezipředmětové vztahy
- Perex modulu
- Mezipředmětové vztahy a předmět jsou povinné jen u bloku C
- Sjednocené kódy kurzů
- Blok a úroveň se dají nastavit i u zdrojů
 
Hodnocení a výuka
- Hodnocení otevřených otázek pomocí AI
- Rozšířené blokování kopírování a vkládání ve finálním testu
 
Tikety
- Nový systém tiketů (wiki), první verze
 
Administrace a UI
- Nový sidebar pro adminy a vylepšený admin dashboard
- Chatovací widget s nápovědou
- Karta s kroky kurzu a náhled kurzu z pohledu studenta
- Obrázky modulů, nová domovská stránka a nová sekce pod hero sekcí
- Stránka s UI kitem a nový segment control
 
Veřejná databáze
- Nové veřejné endpointy a filtry
 
### Úpravy
 
- Výpis kurzů má stránkování, řazení a filtry, které se pamatují
- Generátor obrázků pro kurzy a moduly byl sjednocen a používá jeden model ze systémového nastavení
- Upravené prompty pro plánování a obohacování kurzu, vyšší limit tokenů pro sumarizaci
- Model v systémovém nastavení byl aktualizován na `claude-opus-5-5`
- Nový příkaz `make update-settings` pro správu systémového nastavení
- Upravené popisy kompetencí KRAUU, neuro principů, cílových skupin a předmětů
- Aktualizované logo UJEP
- Vylepšené karty a selecty v UI, UX a QoL úpravy
 
### Opravy
 
- Publikované kurzy už nejde editovat
- Kopírování (fork) zdrojů
- Opravený AI tutor a chyby u otázek
- Automatické ukládání při načtení stránky
- Chyba při buildu odznaků (badge)
- Chyba u souborů `.doc`
- Špatné vlastnictví záznamů a chování složek ve veřejné databázi
- Perex, KRAUU a Bloom se dají editovat a správně se zobrazují
- Zpracování odpovědí LLM (`response.text`)
- Texty ve wiki
- Bezpečnostní opravy závislostí (npm audit)
 
## v0.7.2
 
### Novinky
 
- Strukturovaný výstup (JSON schema) pro generování kurzu
- Data wiki přesunuta do samostatného adresáře, wiki se pravidelně synchronizuje
- Nová příručka k tvorbě kurzu, screenshoty se obnovují automaticky přes CI
 
### Úpravy
 
- Celý frontend převeden na shadcn, plus optimalizace výkonu
- Na profilu se data načítají postupně (lazy loading)
 
### Opravy
 
- Zpracování odpovědí LLM (`text` místo `content`)
- `repo_url` a `local_path` wiki se načítají z env
- Lint chyby
- Bezpečnostní opravy závislostí (npm audit)
 
 
 
## v0.7.1
 
### Novinky
 
### Úpravy
 
### Opravy
 
- Stahování souborů ve veřejné db
- Veřejný výpis ve veřejné db 
 
## v0.7.0
 
### Novinky
 
Tikety
- Mazání tiketů — ikona koše na kartě tiketu, jen u tiketů bez odpovědi
  - Nový potvrzovací modal `TicketDeleteModal` (nad sdíleným `ConfirmModal`)
  - Funguje v seznamu, na detailu (přesměruje zpět) i na profilu (zavře sidebar)
- `/moje-tikety` má filtry podle kurzu a typu dotazu
- Profilová karta ukazuje badge s počtem nevyřešených tiketů
- Karta tiketu nově zobrazuje kurz a typ dotazu
 
 Příručka
- Editor příručky zapnut (je static, spíš jen pro pochopení interakce s ním)
- Nové levitující kolečko vpravo dole pro sjetí na konec příručky — skryje se u konce obsahu
- Každý list má nově číslo dole uprostřed (jen když je listů víc)
 
### Úpravy
 
Tikety
- Nefunkční vstupy pro odpověď jsou nově deaktivované s vysvětlením místo chybové hlášky po odeslání
- Tlačítko „Označit jako vyřešené" skryto (nemá endpoint)
- Podtitulek sidebaru změněn z „AI asistent" na „Na dotaz odpoví lektor kurzu"
 
Příručka
- Vkládání obrázku přes URL 
- Odstraněn plovoucí badge „List n z x" vpravo nahoře (nahrazeno číslem dole uprostřed listu)
 
Moje kurzy
- Hero karta — odstranění gradientu
- Překryv obrázku: gradient nahrazen plochým tónem, i tlačítka
 
### Opravy
 
- Opraven překlep „není implementovat" — nová konstanta `TICKET_MESSAGING_UNAVAILABLE`
- Přepnutí na procvičování (a jakýkoli tab) začíná nahoře — opraven scroll vnitřního kontejneru
- Přidáno odsazení pod tlačítky (`pb-12`), takže „Dokončit příručku" je vždy celé vidět
 
## v0.6.0
 
### Novinky
 
- Stránka Moje kurzy – nová stránka s přehledem kurzů.
- Nové statistiky – rozšířené statistiky dostupné pro lektory i pro správu platformy.
 
### Úpravy
 
- Admin dashboard – přidána možnost smazat kurz ve stavech "generated" a "edited".
- Generace kurzu – změněn způsob výpisu souborů.
- Editace kurzu – přepsáno tlačítko "dokončit" na "Uložit"
- Aktualizován prompt pro generaci a sumarizaci kurzu.
 
### Opravy
 
- Opravena chyba s kódováním znaků na profilové stránce.