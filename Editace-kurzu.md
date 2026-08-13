# Editace kurzu — Workflow

Jak lektor upravuje obsah kurzu po jeho vytvoření/vygenerování, a jak probíhá recenzní smyčka s
garantem (feedback → oprava → opětovné odeslání). Navazuje na krok "4. Editace" ze stránky
[Vytváření kurzu](Vytvoreni-kurzu) — tahle stránka ho rozebírá do detailu. Popis je ověřený proti
kódu, ne proti návrhu.

---

## Role

| Role | Co může |
|---|---|
| **Lektor** (vlastník kurzu) | Edituje kurz, moduly i obsah aktivit; odpovídá na feedback garanta |
| **Garant** | Přidává feedback k modulům kurzu ve stavu `in_review`; jinak obsah needituje |
| **Superadmin** | Cokoliv výše + jako jediný může vrátit schválený kurz zpět do editace |

Garant **nemůže** editovat cizí (ani žádný) obsah kurzu — `validate_owner_or_superadmin()`
(`backend/api/authorization.py`) explicitně počítá jen s vlastníkem nebo superadminem, garant
zde není zvýhodněná role. Editace navíc vyžaduje roli `lector` na úrovni routeru
(`require_role("lector")`, `backend/api/src/activities/routers.py:35`).

---

## Kdy lze obsah editovat

Editaci kurzu, modulů i aktivit (LearnBlock/PracticeQuestion/...) hlídá jedna společná funkce —
`assert_course_editable()` (`backend/api/src/common/utils.py:39-47`):

| Status kurzu | Editace obsahu |
|---|---|
| `draft`, `generated`, `edited` |  povoleno |
| `in_review`, `approved`, `archived` |  zamítnuto (HTTP 400) |

Uložení změny na kurzu ve stavu `draft`/`generated` ho automaticky přepne na `edited`
(`courses/controllers/update.py:53-55`). Návrat ze schváleného kurzu zpět na `edited` (a tedy
znovu editovatelný) může udělat jen superadmin (`update_course_status()`,
`courses/controllers/update.py:91-93`) — plný stavový diagram kurzu viz
[Vytváření kurzu](Vytvoreni-kurzu).

---

## Co se dá editovat

| Entita | Endpointy | Editovatelná pole |
|---|---|---|
| **Course** | `PUT /courses/{id}` | název, popis, blok/cílová skupina/obor, počty modulů, obtížnost, délka |
| **Module** | `PUT /modules/{id}` | jen `title` a `max_task_attempts` |
| **LearnBlock** | `POST` `/activities/learn-blocks`, `PUT`/`DELETE .../{id}` | `title`, `content` |
| **PracticeQuestion** | `.../activities/practice-questions[/{id}]` | otázka, typ, `correct_answer`, `example_answer` |
| **PracticeOption** | `.../activities/practice-options[/{id}]` | text možnosti |
| **QuestionKeyword** | `.../activities/question-keywords[/{id}]` | klíčové slovo (pro hodnocení open otázek) |

Všechny mutace v `activities/` procházejí stejným řetězcem kontrol — vlastnictví
(`validate_owner_or_superadmin`) a `assert_course_editable` na kurzu, ke kterému entita patří
přes FK (option → question → module → course atd.), viz `backend/api/src/activities/controllers.py`.
Mazání je vždy soft-delete (`is_active = False`).

> **Nekonzistence:** `delete_module()` (`backend/api/src/modules/controllers.py:105-112`) na
> rozdíl od ostatních mutací **nevolá** `assert_course_editable` — modul lze smazat i mimo
> editovatelné stavy kurzu. Nejasné, zda je to záměr.

---

## Recenzní smyčka (feedback od garanta)

```mermaid
flowchart TD
    Submit["Lektor odešle ke schválení\nstatus -> in_review"] --> Review[Garant recenzuje moduly]
    Review -->|"Přidá feedback k modulu"| Comment["FeedbackItem vytvořen\nPOST /feedbacks"]
    Comment --> Reply["Lektor odpoví\nPATCH /feedbacks/{id}/reply"]
    Reply --> Resolve["Feedback vyřešen\nPATCH /feedbacks/{id}/resolve"]
    Review -->|"Vrátí k editaci"| Edited["status -> edited"]
    Edited --> Fix[Lektor upraví obsah]
    Fix --> Resubmit["Znovu odeslat ke schválení\nstatus -> in_review"]
    Resubmit --> Review
    Review -->|"Schválí"| Approved["status -> approved"]
```

Feedback se váže na konkrétní modul (`FeedbackItem.module_id`), lektor na něj odpovídá
(`reply_to_feedback`) a označuje jako vyřešený (`resolve_feedback`) — vše
`backend/api/src/feedbacks/`. Vytvořit feedback může jen garant a jen na kurzu ve stavu
`in_review` (`create_feedback`, `dependencies=[require_role("guarantor")]`,
`backend/api/src/feedbacks/routers.py:29-30`).

---

## Poznámky

- **Frontend nemá samostatný "editor"** — tlačítko *Upravit* na již existujícím kurzu otevírá
  ty samé obrazovky jako tvorba kurzu (`CourseContentView`/`CourseTestsView`,
  `frontend/src/components/admin/views/`), jen s panelem feedbacku a tlačítkem *Odeslat znovu*
  navíc, pokud je kurz ve stavu `edited`.
- **Audit log neběží** — model `AuditLog` (`backend/api/models.py:164-186`) existuje a README
  ho zmiňuje jako "AuditLog listener (before_flush)", ale žádný takový listener v kódu neexistuje
  — editace se dnes nikam nezaznamenávají.

---

## Odkazy

Kompletní stavový diagram kurzu a proces AI generování viz [Vytváření kurzu](Vytvoreni-kurzu).
Datový model kurzu/modulu viz [Model-Course](Model-Course), [Model-Module](Model-Module).
