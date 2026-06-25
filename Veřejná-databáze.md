# Veřejná databáze — Workflow

Veřejná databáze slouží ke sdílení vzdělávacích materiálů mezi uživateli.
Materiál prochází schvalovacím procesem před tím, než je viditelný ostatním.

---

## Role

| Role | Popis |
|---|---|
| **Uživatel** | Vytváří a spravuje vlastní materiály, hodnotí cizí materiály, spravuje vlastní kolekce |
| **Garant** | Vše co uživatel + recenzuje materiály čekající na schválení |
| **Admin** | Plný přístup ke všemu |

---

## 1. Životní cyklus materiálu

Materiál vždy začíná jako **koncept** (draft) a musí projít recenzí garanta, než ho ostatní uvidí.

```mermaid
flowchart TD
    A([Autor vytvoří materiál]) --> B["Materiál je ve stavu koncept (draft)"]
    B --> C[Upravuje obsah\na nahrává soubory]
    C --> D[Odešle ke kontrole]
    D --> E[Čeká na recenzi]
    E --> F{Garant rozhodne o stavu}
    F -->|Schváleno| G[Materiál se schválí]
    F -->|Zamítnuto| H[Materiál bude zamítnut]
    F -->|Nutná úprava| I[Autor opraví chyby podle komentáře garanta]
    G --> J([Autor může zveřejnit materiál])
    I --> D
```

### Stavy materiálu

| Stav | Kdo vidí materiál |
|---|---|
| Koncept | Jen autor |
| Čeká na recenzi | Autor + Garant |
| Schváleno | Autor + Garant (a veřejnost po zveřejnění) |
| Zamítnuto | Jen autor |

> Schválený materiál **neznamená automaticky veřejný** — autor se sám rozhodne, jestli ho zveřejní.

---

## 2. Fork materiálu

Fork umožňuje vytvořit vlastní upravitelnou kopii cizího materiálu.

```mermaid
flowchart TD
    A([Uživatel najde veřejný materiál]) --> B{Má materiál povolené forkování?}
    B -->|Ano| C[Může vytvořit fork]
    B -->|Ne| Z([Forkování není možné])
    C --> D[Vznikne nová kopie materiálu\npatřící uživateli]
    D --> E["Nový materiál začíná jako Koncept (draft)"]
    E --> F([Prochází standardním\nschvalovacím procesem])
```

**Podmínky:**
- Originální materiál musí být veřejný
- Autor originálu musí mít povolené forkování
- Forknutý materiál bude mít stejný tématický blok a cílovou skupinu jako originál a tyto údaje nepůjdou upravovat
- Materiál který má povolené forkování a je schválený nepůjde smazat

---

## 3. Hodnocení materiálu

Každý přihlášený uživatel může ohodnotit veřejný materiál jednou známkou (1–5) a přidat komentář. Hodnocení lze kdykoliv upravit nebo smazat.

```mermaid
flowchart TD
    A([Uživatel zobrazí veřejný materiál]) --> B[Přidá hodnocení\n1–5 a volitelný komentář]
    B --> C[Hodnocení se zobrazí u materiálu]
    C --> D{Chce změnit hodnocení?}
    D -->|Upravit| E[Upraví hodnocení]
    D -->|Smazat| F[Smaže hodnocení]
    D -->|Ne| G([Konec])
    E --> G
    F --> G
```

---

## 4. Kolekce

Kolekce jsou seznamy materiálů, které si uživatel může sestavit pro vlastní potřebu nebo sdílet s ostatními.

```mermaid
flowchart TD
    A([Uživatel vytvoří kolekci]) --> B[Kolekce je privátní]
    B --> C[Přidává nebo odebírá materiály]
    C --> D{Chce kolekci sdílet?}
    D -->|Ano| E[Zveřejní kolekci]
    D -->|Ne| F([Kolekce zůstane privátní])
    E --> G([Ostatní uživatelé ji vidí\na mohou procházet])
```

**Podmínky:**
- Sbírku může vytvořit jen přihlášený uživatel 
- Do sbírky bude moct být přidán jen schválený materiál
- Pokud je materiál privátní, uvidí ho jen vlastník sbírky

---

## 5. Recenzní proces (pohled garanta)

```mermaid
flowchart TD
    A([Garant vidí materiály\nčekající na recenzi]) --> B[Prostuduje obsah materiálu]
    B --> C{Rozhodnutí}
    C -->|Schválí| D[Materiál může být zveřejněn]
    C -->|Zamítne| E[Materiál nelze zveřejnit]
    C -->|Vrátí k úpravě| F[Autor dostane zpětnou vazbu]
    F --> G([Autor opraví a znovu odešle])
```

---

## Přehledový diagram

```mermaid
flowchart LR
    subgraph Autor
        A1[Vytvoří materiál] --> A2[Koncept]
        A2 --> A3[Odešle ke kontrole]
        A6[Opraví materiál] --> A3
    end

    subgraph Garant
        G1{Recenzuje} -->|Schválí| G2[Schváleno]
        G1 -->|Zamítne| G3[Zamítnuto]
        G1 -->|Nutná úprava| G4[Zpětná vazba]
    end

    subgraph Veřejnost
        V1[Prohlíží materiály]
        V2[Hodnotí materiály]
        V3[Forkuje materiály]
        V4[Spravuje kolekce]
    end

    A3 --> G1
    G4 --> A6
    G2 --> A5[Autor zveřejní]
    A5 --> V1
    V1 --> V2
    V1 --> V3
    V1 --> V4
```
