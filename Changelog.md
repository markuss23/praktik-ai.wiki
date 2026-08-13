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