# Vytváření kurzu — Workflow

Jak vzniká kurz od založení po publikaci. Kratší a jednodušší protějšek stránky
[Průchod kurzem](Prubeh-kurzem) — ten popisuje pohled studenta, tahle stránka pohled
lektora/garanta. Popis je ověřený proti kódu, ne proti návrhu.

---

## Role

| Role | Co může |
|---|---|
| **Lektor** | Založí kurz, nahraje podklady, spustí AI generování, edituje, odešle ke schválení, publikuje |
| **Garant** | Schvaluje nebo vrací kurz z review zpět k editaci |
| **Superadmin** | Cokoliv výše + jako jediný může vrátit už schválený kurz zpět do editace |

---

## Životní cyklus

Nejdřív hlavní stav kurzu (`status`):

```mermaid
flowchart TD
    Start([Start]) --> Draft
    Draft -->|AI vygenerovala obsah| Generated
    Draft -->|AI generování selhalo| Failed
    Failed -->|opakované spuštění generování| Generated
    Generated -->|lektor upravil obsah| Edited
    Generated -->|odeslání ke schválení| InReview[In Review]
    Edited -->|odeslání ke schválení| InReview
    InReview -->|garant schválil| Approved
    InReview -->|garant vrátil k editaci| Edited
    Approved -->|archivace| Archived
    Archived --> End([Konec])
```

Publikace (`is_published`) je oddělený přepínač, ne krok v tomhle řetězu — dá se zapnout/vypnout
u kurzu ve stavu `Approved` i `Archived`, nezávisle na tom, kdy k archivaci došlo
(`update_course_published()`, `backend/api/src/courses/controllers/update.py`):

```mermaid
flowchart LR
    Hidden[skryto] -->|publikace| Open[viditelné studentům]
    Open -->|odpublikování| Hidden
```

Nahrávání podkladů (souborů/odkazů) není v diagramu — je to akce dostupná kdykoli v rámci stavu
`Draft`, neposouvá kurz do jiného stavu (viz krok 2 níže).

---

## Kroky

| Krok | Kdo | Co se děje |
|---|---|---|
| 1. Založení kurzu | Lektor | Vyplní název, popis, cílovou skupinu, obor, obtížnost. Vznikne ve stavu `draft`. |
| 2. Nahrání podkladů | Lektor | Nahraje soubory (PDF, DOCX...) nebo odkazy — jen ve stavu `draft`. Ukládá se do SeaweedFS. |
| 3. AI generování | Lektor spustí, AI vykoná | Spustí se na pozadí, viz níže. Po dokončení kurz přejde do `generated` a vzniknou moduly s obsahem. |
| 4. Editace | Lektor | Upraví vygenerovaný obsah (kurz, moduly). Uložení automaticky přepne stav na `edited`. |
| 5. Odeslání ke schválení | Lektor | Přepne stav na `in_review`. |
| 6. Schválení / vrácení | Garant | Buď schválí (`approved`), nebo vrátí zpět k editaci (`edited`) s komentářem. |
| 7. Publikace | Lektor | Zveřejní schválený kurz studentům (`is_published = true`). |

### AI generování — co se děje uvnitř

Endpoint `POST /agents/generate-course` spustí na pozadí LangGraph pipeline
(`backend/agents/course_generator/graph.py`), pět kroků za sebou:

1. **load_data_db** — načte metadata kurzu a seznam nahraných souborů z databáze.
2. **load_data** — stáhne soubory ze SeaweedFS a extrahuje z nich text.
3. **summarize_content** — LLM vytvoří shrnutí zdrojového obsahu.
4. **plan_content** — LLM na základě shrnutí navrhne moduly, jejich texty a procvičovací otázky.
5. **save_to_db** — uloží moduly, `LearnBlock` a `PracticeQuestion` do databáze a přepne kurz do
   stavu `generated`.

Postup lze sledovat pollingem přes `GET /agents/course-progress/{course_id}`. Pokud generování
selže, kurz přejde do stavu `failed` a lektor ho může spustit znovu.

Detailní datový model kurzu viz [Model-Course](Model-Course).
