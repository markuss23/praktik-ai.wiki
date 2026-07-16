# Průchod kurzem — Workflow

Kurz se skládá z N modulů. Každý modul má tři fáze: **Learn** (studijní obsah + AI mentor),
**Practice** (procvičování s nápovědou od chatbota) a **Assessment** (AI vygenerovaná a AI
vyhodnocená otázka). Popis níže je ověřený proti kódu (backend modely, LangGraph agenti,
frontend), ne proti návrhovým dokumentům — u každého tvrzení je uveden soubor, podle kterého
lze ověřit, že popis sedí.

> Tato stránka se týká jen *studentského průchodu jedním kurzem* — nepokrývá generování kurzu
> ani jeho recenzní proces.

---

## Role

| Role | Popis |
|---|---|
| **Uživatel** | Zapisuje se do kurzů, prochází Learn/Practice/Assessment |
| **Lektor** | Vše co uživatel + tvorba a správa vlastních kurzů/modulů |
| **Garant** | Vše co uživatel + review a schvalování kurzů |
| **Superadmin** | Plný přístup, dohled nad všemi assessment sessions |

Samotný průchod kurzem je pro všechny role stejný — `get_module`, `get_assessment_question`,
`complete_module` (`backend/api/src/modules/controllers.py`) nemají žádné role-based větvení.
Jediná výjimka: vlastník kurzu nebo superadmin může projít modul bez zápisu do kurzu —
`check_enrollment(db, user, course, bypass_for_owner=True)`, samotný bypass je v
`backend/api/src/common/utils.py`.

---

## Datový model

Fáze nejsou stavy jednoho enumu, ale oddělené entity navázané na `Module`
(`backend/api/models.py`):

| Entita | Soubor | Fáze |
|---|---|---|
| `LearnBlock` | `models.py` | Learn |
| `PracticeQuestion` / `PracticeOption` / `QuestionKeyword` | `models.py` | Practice (statická) |
| `UserPracticeQuestion` / `UserPracticeAttempt` | `models.py` | Practice (AI) |
| `ModuleTaskSession` / `TaskAttempt` | `models.py` | Assessment |
| `Enrollment` | `models.py` | Zápis do kurzu, pole `completed_at` |

Prahy jsou sloupce na `Module`: **`passing_score`** (default 75) a **`max_task_attempts`**
(default 3), oba v `models.py`.

---

## 1. Hlavní activity diagram

```mermaid
flowchart TD
    Start([Start]) --> EnterCourse[Vstup do kurzu]
    EnterCourse --> LoadModules[Načíst seznam N modulů]
    LoadModules --> CheckLast{Jsou dokončeny\nvšechny moduly?}
    CheckLast -->|Ne| SelectNext[Vybrat další modul]
    SelectNext --> ModuleFlow[["Průchod aktuálním modulem\nLEARN → PRACTICE → ASSESSMENT"]]
    ModuleFlow --> CheckLast
    CheckLast -->|Ano| CourseDone[Kurz dokončen\nEnrollment.completed_at]
    CourseDone --> End([Konec])
```

**Podmínky:**
- "Dokončeny všechny moduly" = každý aktivní modul kurzu má pro daného uživatele
  `ModuleTaskSessionStatus.passed`. Kontrola probíhá v `complete_module()`
  (`modules/controllers.py`), který také nastavuje `Enrollment.completed_at`.
- Moduly nemají vynucené pořadí na serveru — `get_module()` (`modules/controllers.py`) vrátí
  libovolný modul podle ID bez kontroly předchozích modulů. "Další modul" v diagramu je jen
  dopočítaný tip na frontendu (`frontend/src/app/(main)/courses/[slug]/page.tsx`).

---

## 2. Sub-diagram: fáze LEARN

```mermaid
flowchart TD
    LStart([Start]) --> Present[Prezentace látky]
    Present --> HasQuestion{Mám otázku k látce?}
    HasQuestion -->|Ano| AskBot[Zeptám se AI chatbota]
    AskBot --> HasQuestion
    HasQuestion -->|Ne| NextSection[Přesunu se na další sekci]
    NextSection --> LEnd([Konec])
```

AI chatbot = mentor agent, endpoint `POST /agents/learn-blocks-chat`
(`backend/api/src/agents/routers.py`, `operation_id="learn_blocks_chat"`), služba
`MentorService.chat()` (`backend/agents/mentor/service.py`). Pipeline je lineární, bez větvení
(`backend/agents/mentor/graph.py`):

```mermaid
flowchart LR
    A[load_learn_block_data] --> B[query_vector_store] --> C[rerank_documents] --> D[generate_answer]
```

| Krok | Soubor | Co dělá |
|---|---|---|
| `load_learn_block_data` | `mentor/nodes/load_learn_block_data.py` | Načte `LearnBlock` + `User.ai_tone`/`ai_expression_level` pro personalizaci |
| `query_vector_store` | `mentor/nodes/query_vector_store.py` | pgvector `similarity_search` (10 nejbližších), filtr `course_id`/`module_id` |
| `rerank_documents` | `mentor/nodes/rerank.py` | LLM přeřadí chunky dle relevance (přeskočeno při ≤3 chunkách), vybere top 3 |
| `generate_answer` | `mentor/nodes/generate_answer.py` | Model `gpt-5-mini`, odpovídá jen z kontextu, česky, max 500 znaků; bez kontextu vrátí fixní omluvnou hlášku |

Widget `AiTutorChat` je viditelný v Learn i Practice, skrytý na Assessment tabu — podmínka
`activeTab !== 'test'` v `frontend/src/app/(main)/modules/[slug]/page.tsx`.

---

## 3. Sub-diagram: fáze PRACTICE

Practice má dvě podfáze, v kódu reprezentované stavem `phase: 'static' | 'ai'`
(`frontend/src/components/module/PracticeTab.tsx`):

- **statická fáze** (`phase === 'static'`) — pevná dávka otázek `PracticeQuestion`, které do
  modulu předem vložil lektor (entita `PracticeQuestion`, viz [Model-Module](Model-Module)).
  Pokud modul žádné takové otázky nemá, tato fáze se přeskočí.
- **AI fáze** (`phase === 'ai'`) — volitelné pokračování, ve kterém si student sám nechává
  generovat libovolný počet **personalizovaných** otázek přes AI (entita
  `UserPracticeQuestion`/`UserPracticeAttempt`, endpointy `POST /agents/generate-practice-question`
  a `POST /agents/evaluate-practice-answer`). Na rozdíl od statické fáze nejde o pevně dané
  otázky od lektora, ale o otázky vygenerované LLM na základě obsahu `LearnBlock` modulu, zvlášť
  pro každého uživatele.

```mermaid
flowchart TD
    PStart([Start]) --> HasStatic{Má modul statické otázky?}

    HasStatic -->|Ano| ShowStatic[Zobrazit všechny otázky najednou]
    ShowStatic --> AnswerAll[Vyplnit odpovědi]
    AnswerAll --> SubmitAll[Odevzdat dávku]
    SubmitAll --> StaticPassed{Skóre ≥ 75 %?}
    StaticPassed -->|Ne| RetryStatic[Zkusit znovu]
    RetryStatic --> AnswerAll
    StaticPassed -->|Ano| ChooseNext{Pokračovat do AI fáze,\nnebo dokončit?}
    ChooseNext -->|Dokončit| PEnd

    HasStatic -->|Ne| AIEntry[Vstup do AI fáze]
    ChooseNext -->|AI fáze| AIEntry

    AIEntry --> AddQuestion[Přidat otázku]
    AddQuestion --> GenQuestion[Generuji otázku]
    GenQuestion --> AnswerQuestion[Zpracovávám otázku]
    AnswerQuestion --> WantHelp{Chci se zeptat chatbota?}
    WantHelp -->|Ano| AskMentor[Nechám si poradit]
    AskMentor --> AnswerQuestion
    WantHelp -->|Ne| SubmitAnswer[Odevzdat odpověď]
    SubmitAnswer --> IsCorrect{Je odpověď správně?}
    IsCorrect -->|Ne| RetrySame[Zkusit znovu]
    RetrySame --> AnswerQuestion
    IsCorrect -->|Ano| WantMore{Chci další otázku?}
    WantMore -->|Ano| AddQuestion
    WantMore -->|Ne| PEnd

    AnswerQuestion -.->|kdykoliv: Dokončit| PEnd
    IsCorrect -.->|kdykoliv: Dokončit| PEnd

    PEnd([Konec])
```

**Podmínky (statická fáze):**
- Vyhodnocení běží **čistě na frontendu** — `calculateStaticScore()` (`PracticeTab.tsx`), práh
  úspěšnosti 75 % je natvrdo v kódu, **nesouvisí s `Module.passing_score`** a žádný backend
  endpoint tuto dávku odpovědí nepřijímá ani neověřuje.
- Tlačítko "Zkusit znovu" po neúspěchu jen vymaže odpovědi a vrátí se na formulář; do AI fáze
  lze pokračovat jen při úspěchu.
- **Zjištění:** API schéma `PracticeQuestionBase` (`backend/api/src/activities/schemas.py`)
  posílá `correct_answer`/`example_answer`/`open_keywords` přímo v odpovědi na `GET /modules/{id}`
  spolu s `Module.practice_questions` — tedy i klíč ke správným odpovědím je technicky
  viditelný v odpovědi API (např. v devtools), protože se hodnocení odehrává jen na klientovi.

**Podmínky (AI fáze):**
- Tlačítko "Dokončit" je vždy dostupné bez ohledu na počet nebo správnost odpovědí —
  neexistuje pevná "poslední otázka".
- Vyhodnocení: **closed** otázky = exact-string-match bez LLM (`_evaluate_closed()`,
  `backend/api/src/agents/practice_controllers.py`); **open** otázky = `PracticeAnswerEvaluator`,
  LLM vrací binární `CORRECT: true/false` + feedback
  (`backend/agents/practice_answer_evaluator/nodes/evaluate_answer.py`).
- Otázka se generuje z obsahu prvního aktivního `LearnBlock` modulu
  (`backend/agents/practice_question_generator/nodes/load_context.py`), bez pgvector.
- Jakmile uživatel jednou odpoví správně, další pokusy na tu samou otázku endpoint odmítne
  (409, `practice_controllers.py`).
- Chatbot je stejný sdílený mentor widget jako v Learn fázi (viz sekci 2).

Endpointy: `POST /agents/generate-practice-question`, `POST /agents/evaluate-practice-answer`,
`GET /modules/{module_id}/practice-questions` (`list_practice_questions()`) — vše v
`backend/api/src/agents/practice_controllers.py`.

---

## 4. Sub-diagram: fáze ASSESSMENT

Domodelováno z kódu (`AssessmentTab.tsx`, `assessment_generator`, `assessment_evaluator`,
`modules/controllers.py`).

```mermaid
flowchart TD
    AStart([Start]) --> CheckSession[Zjistit existující session]
    CheckSession --> SessionStatus{Stav session?}

    SessionStatus -->|passed| AlreadyDone[Zobrazit dokončeno]
    SessionStatus -->|"in_progress, pokusy vyčerpány"| FailedState[Zobrazit vyčerpané pokusy]
    SessionStatus -->|"in_progress, pokusy zbývají"| ShowQuestion[Zobrazit otázku]
    SessionStatus -->|"žádná / failed"| GenerateNew[Vygenerovat novou otázku]
    GenerateNew --> ShowQuestion

    ShowQuestion --> WriteAnswer[Napsat odpověď]
    WriteAnswer --> SubmitAnswer[Odevzdat odpověď]
    SubmitAnswer --> ScoreCheck{Skóre ≥ passing_score?}

    ScoreCheck -->|Ano| Passed[session = passed]
    Passed --> CompleteModule[Dokončit modul]
    CompleteModule --> AEnd1([Konec — modul dokončen])

    ScoreCheck -->|Ne| AttemptsCheck{Dosažen max_task_attempts?}
    AttemptsCheck -->|Ne| StayInProgress[session zůstává in_progress]
    StayInProgress --> WriteAnswer
    AttemptsCheck -->|Ano| Failed[session = failed]
    Failed --> RestartBtn[Opakovat modul]
    RestartBtn --> AEnd2([Konec — zpět na začátek modulu])

    AlreadyDone --> AEnd1
    FailedState --> RestartBtn
```

**Podmínky:**
- Stav session se na frontendu zjišťuje v `initAssessment()` (`AssessmentTab.tsx`) přes
  `GET /modules/{id}/assessment`.
- Skóre (0–100) i pass/fail určuje LLM (model `gpt-5.2`,
  `assessment_evaluator/nodes/evaluate_answer.py`), ale kód finální rozhodnutí přebíjí:
  `is_passed = score >= passing_score` (komentář v kódu: "Bezpečnostní pojistka — score
  rozhoduje").
- Zápis výsledku a přechod stavu session řeší `persist_result()`
  (`backend/agents/assessment_evaluator/nodes/persist_result.py`): `passed` při úspěchu, jinak
  porovnání počtu vyhodnocených pokusů s `max_task_attempts` — `failed` při vyčerpání, jinak
  `in_progress`.
- Duplicitní pojistky na úrovni API: `generate-assessment` vrátí 409, pokud už existuje
  `passed`/`in_progress` session; `evaluate-assessment` vrátí 409, pokud jsou pokusy vyčerpané
  nebo session není `in_progress` (obojí `backend/api/src/agents/routers.py`).
- Neúspěch se zbývajícími pokusy → **stejná session**, otázka se při dalším pokusu přegeneruje —
  `persist_session()` aktualizuje `generated_task` existující `in_progress` session
  (`backend/agents/assessment_generator/nodes/persist_session.py`); teprve když žádná taková
  session neexistuje, vytvoří se nová.
- Po vyčerpání pokusů (`failed`) je "Opakovat modul" čistě klientská akce (`AssessmentTab.tsx`
  volá `onRestartModule`), která resetuje stav taby zpět na Learn (`handleRestartModule()`,
  `frontend/src/app/(main)/modules/[slug]/page.tsx`); tento stav se následně přepíše i do
  `sessionStorage`. Nová generace otázky pak založí novou `ModuleTaskSession`.
- Assessment otázka je vždy typu open, ze stejného zdroje jako Practice (bez pgvector).
- Úspěšné odevzdání automaticky zavolá `POST /modules/{id}/complete` (`AssessmentTab.tsx`), který
  v `complete_module()` zkontroluje, zda mají všechny aktivní moduly kurzu `passed`, a případně
  nastaví `Enrollment.completed_at` (`modules/controllers.py`) — viz sekci 1.

Endpointy: `GET /modules/{module_id}/assessment`, `POST /agents/generate-assessment`,
`POST /agents/evaluate-assessment` (vše `backend/api/src/agents/routers.py`),
`POST /modules/{module_id}/complete`.

---

## 5. Sequence diagram: jedna iterace v Practice (AI fáze)

```mermaid
sequenceDiagram
    actor Student
    participant FE as Frontend (PracticeTab.tsx)
    participant API as Backend API (/agents)
    participant Agent as Practice agent (LangGraph)
    participant DB as PostgreSQL

    Student->>FE: Klikne "Přidat otázku"
    FE->>API: POST /agents/generate-practice-question
    API->>Agent: PracticeQuestionGenerator.generate()
    Agent->>DB: SELECT Module + aktivní LearnBlock
    DB-->>Agent: learn_content
    Agent->>Agent: LLM generate_question
    Agent->>DB: INSERT UserPracticeQuestion
    Agent-->>API: generatedQuestion, options
    API-->>FE: userQuestionId, generatedQuestion
    FE-->>Student: Zobrazí otázku

    Student->>FE: Odevzdá odpověď
    FE->>API: POST /agents/evaluate-practice-answer
    alt otázka typu closed
        API->>API: _evaluate_closed — exact-match, bez LLM
    else otázka typu open
        API->>Agent: PracticeAnswerEvaluator.evaluate()
        Agent->>DB: SELECT UserPracticeQuestion + learn_blocks
        Agent->>Agent: LLM evaluate_answer → CORRECT: true/false
    end
    API->>DB: INSERT UserPracticeAttempt
    API-->>FE: isCorrect, aiResponse
    FE-->>Student: Zobrazí výsledek
```

Zdroj: `backend/api/src/agents/practice_controllers.py` (generate i evaluate),
`backend/agents/practice_question_generator/nodes/generate_question.py`,
`backend/agents/practice_answer_evaluator/nodes/evaluate_answer.py`. Na rozdíl od Learn fáze
zde není použit pgvector — obsah se čte přímo z `Module.learn_blocks[0].content`
(`practice_question_generator/nodes/load_context.py`).

---

## Soubory v repu

| Soubor | Co dělá |
|---|---|
| `backend/api/models.py` | Entity: `LearnBlock`, `PracticeQuestion*`, `UserPracticeQuestion*`, `ModuleTaskSession`, `TaskAttempt`, `Enrollment` |
| `backend/api/enums.py` | `ModuleTaskSessionStatus`, `AttemptStatus`, `QuestionType`, `UserRole` |
| `backend/api/src/modules/controllers.py` | `get_module`, `complete_module`, `get_assessment_question` |
| `backend/api/src/agents/routers.py` | HTTP routy `/agents/*` — mentor chat, assessment |
| `backend/api/src/agents/practice_controllers.py` | Business logika Practice AI fáze — generování, vyhodnocení, výpis |
| `backend/agents/mentor/` | RAG chatbot pro Learn — `graph.py`, `nodes/{load_learn_block_data,query_vector_store,rerank,generate_answer}.py` |
| `backend/agents/practice_question_generator/`, `practice_answer_evaluator/` | Practice AI fáze — generování a hodnocení otázek |
| `backend/agents/assessment_generator/`, `assessment_evaluator/` | Assessment — generování úkolu a jeho hodnocení |
| `frontend/src/app/(main)/modules/[slug]/page.tsx` | Hlavní stránka průchodu modulem — zamykání tabů, reset při restartu |
| `frontend/src/components/module/PracticeTab.tsx` | UI Practice — fáze `static`/`ai`, statické skóre |
| `frontend/src/components/module/AssessmentTab.tsx` | UI Assessment — inicializace session, odevzdání a auto-complete |
| `frontend/src/components/admin/AiTutorChat.tsx` | Chatbot widget |

---

## Otevřené otázky / TODO

- **Vynucení pořadí modulů** — server (`get_module()`, `modules/controllers.py`) nekontroluje,
  zda student otevírá moduly v pořadí; zamykání je jen ve frontendu
  (`frontend/src/app/(main)/courses/[slug]/page.tsx`).
- **Statické Practice otázky odhalují správné odpovědi v API odpovědi** a jejich vyhodnocení
  běží jen na klientovi (`activities/schemas.py`, `PracticeTab.tsx`) — stojí za zvážení, zda to
  je přijatelné, protože jde jen o procvičování, ne o Assessment.
- **`module_tickets`** — samostatný dispute systém (reklamace AI hodnocení), nesouvisí s retry
  flow Assessmentu popsaným výše.
- **Přegenerování otázky při retry v Assessmentu** — při dalším pokusu se otázka mění
  (`assessment_generator/nodes/persist_session.py`), student tedy neodpovídá znovu na stejnou
  otázku — stojí za potvrzení s týmem, zda je to záměr.
