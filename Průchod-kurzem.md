# Průchod kurzem — Workflow

Jak student prochází kurzem od zápisu po dokončení. Podrobnější protějšek stránky
[Vytvoření kurzu](Vytvoreni-kurzu) — ta popisuje pohled lektora/garanta, tahle stránka pohled
studenta. Popis je ověřený proti kódu, ne proti návrhu.

---

## Role

Průchod kurzem je pro všechny role stejný — `get_module`, `get_assessment_question`,
`complete_module` (`backend/api/src/modules/controllers.py`) nemají žádné role-based větvení.
Jediná výjimka: vlastník kurzu nebo superadmin může projít modul i bez zápisu do kurzu
(`check_enrollment(..., bypass_for_owner=True)`, `backend/api/src/common/utils.py`).

---

## Životní cyklus

Kurz = N modulů, každý se třemi fázemi:

```mermaid
flowchart TD
    Start([Start]) --> Learn[Learn: obsah + AI mentor]
    Learn --> Practice[Practice: procvičování]
    Practice --> Assessment[Assessment: AI otázka + AI hodnocení]
    Assessment -->|"neúspěch, pokusy zbývají"| Assessment
    Assessment -->|úspěch| Passed[Modul splněn]
    Assessment -->|"pokusy vyčerpané"| Failed[Modul selhal]
    Failed -->|"Opakovat modul"| Learn
    Passed --> Next{Zbývá nesplněný\nmodul kurzu?}
    Next -->|Ano| Learn
    Next -->|"Ne, vše splněno"| Done([Kurz dokončen])
```

> Úspěch v Assessmentu = skóre ≥ `Module.passing_score` (výchozí 75), max.
> `Module.max_task_attempts` pokusů (výchozí 3). Dokončení kurzu = `Enrollment.completed_at` se
> nastaví, jakmile mají všechny aktivní moduly stav `passed` (`complete_module()`,
> `modules/controllers.py`).
>
> **"Final Exam" po N modulech a "Ocenění" (badge/certifikát) nejsou implementovány** — existuje
> jen nepoužité pole `Course.min_modules_to_open_final_exam` a placeholder stránka `/odmeny`.

---

## Fáze modulu

| Fáze | Co se děje |
|---|---|
| **Learn** | Student čte obsah (`LearnBlock`); AI mentor (RAG chatbot) odpoví na dotazy k látce (`POST /agents/learn-blocks-chat`) |
| **Practice** | Nejdřív statické otázky od lektora, pokud je modul má (hodnotí se jen na klientovi); pak volitelně libovolný počet AI-generovaných otázek (`POST /agents/generate-practice-question`, `POST /agents/evaluate-practice-answer`) — chatbot pomáhá stejným mentorem |
| **Assessment** | AI vygeneruje otevřenou otázku (`POST /agents/generate-assessment`), student odpoví, LLM ohodnotí skóre 0–100 (`POST /agents/evaluate-assessment`) — o úspěchu ale nakonec rozhoduje jen `skóre ≥ passing_score`, ne vlastní verdikt LLM |

Practice nemá pevný počet otázek — tlačítko "Dokončit" je v AI fázi dostupné kdykoliv:

```mermaid
flowchart LR
    Static[Statické otázky\nod lektora] -->|"dokončeno / žádné nejsou"| AI[AI otázky\nlibovolný počet]
    AI -->|"Přidat otázku"| AI
    AI -->|"Dokončit (kdykoliv)"| Done([Practice hotovo])
```

---

## AI agenti — co se děje uvnitř

- **mentor** (Learn i Practice chatbot) — `load_learn_block_data → query_vector_store →
  rerank_documents → generate_answer`. RAG nad pgvector (`backend/agents/mentor/`).
- **practice_question_generator** / **practice_answer_evaluator** — generují a hodnotí AI
  otázky v Practice; obsah bez pgvector, přímo z prvního `LearnBlock` modulu. Closed otázky se
  vyhodnocují bez LLM (exact-match), open otázky binárně přes LLM
  (`backend/agents/practice_question_generator/`, `practice_answer_evaluator/`).
- **assessment_generator** / **assessment_evaluator** — generují a hodnotí otevřenou Assessment
  otázku; při neúspěchu se stejná session pokračuje s přegenerovanou otázkou
  (`backend/agents/assessment_generator/`, `assessment_evaluator/`).

---

## Odkazy

Detailní datový model modulu viz [Model-Module](Model-Module). Pohled lektora/garanta na vznik
kurzu viz [Vytvoreni-kurzu](Vytvoreni-kurzu).
