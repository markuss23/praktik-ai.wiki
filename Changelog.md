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