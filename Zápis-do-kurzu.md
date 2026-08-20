# Zápis do kurzu — Workflow

Jak se student zapisuje do kurzu, jak funguje dashboard "Moje kurzy" (pokračování, aktivita) a
co se stane, když kurz opustí. Předchází stránce [Průchod kurzem](Prubeh-kurzem) — tahle popisuje,
jak se do kurzu vůbec dostat a jak systém sleduje, kde student skončil. Popis je ověřený proti
kódu.

---

## Role

| Role | Co může |
|---|---|
| **Uživatel (student)** | Zapíše/odhlásí sám sebe, vidí "Moje kurzy" a svou aktivitu |
| **Garant / Superadmin** | + může zapsat jiného uživatele do kurzu |
| **Lektor a výš** | + může kohokoliv z kurzu odebrat (`DELETE /enrollments/{id}`) |
| **Superadmin** | + jediný může zápis tvrdě zneaktivnit (`.../delete`) |

---

## Podmínky zápisu

- Kurz musí být publikovaný a ve stavu `approved` (`Status` enum) — jinak `400`.
- Jeden aktivní zápis na dvojici uživatel+kurz — druhý pokus vrátí `409`, i když předchozí zápis
  student už opustil (viz [Poznámky](#poznámky)).
- Nic nebrání lektorovi ani superadminovi zapsat se do vlastního kurzu jako běžný student —
  žádná kontrola vlastnictví v `create_enrollment()` není.

---

## Životní cyklus zápisu

```mermaid
flowchart TD
    Start([Student klikne tlačítko Zapsat se]) --> Create["POST /enrollments"]
    Create --> Active["Aktivní zápis\nis_active=true, left_at=null"]
    Active --> Progress["Průchod moduly\n(viz Průchod kurzem)"]
    Progress -->|"všechny moduly passed"| Completed[completed_at nastaveno]
    Active -->|"DELETE /enrollments/{id}/leave"| Left["left_at nastaveno\n(is_active zůstává true)"]
    Left -->|"nový POST /enrollments"| Blocked["409 — záznam pro tuto\ndvojici uživatel+kurz už existuje"]
```

---

## Moje kurzy — pokračování a progres

`GET /enrollments/my` vrací pro každý aktivní zápis, který student neopustil:

| Pole | Co znamená |
|---|---|
| `next_module` | první aktivní modul kurzu (podle `module_id`), který student ještě nemá `passed` |
| `last_visited_module_id` | poslední navštívený modul — zapisuje se při každém otevření modulu (`POST /enrollments/my/visit/{id}`) |
| `last_activity_at` | čas poslední návštěvy; pokud chybí, dopočítá se ze starších `ModuleTaskSession` |
| pořadí výsledků | sestupně podle `last_activity_at` (fallback `enrolled_at`) — frontend bere první nedokončený záznam jako "pokračovat" |

Odkaz "Pokračovat" na frontendu (`ContinueHeroCard.tsx`, `EnrollmentCardWithNext.tsx`) jde v
tomto pořadí priorit: `last_visited_module_id` → `next_module.module_id` → detail kurzu.

---

## Aktivita (heatmapa)

`GET /enrollments/my/activity` agreguje tři typy událostí po dnech (UTC):

| Událost | Zdroj | Popisek |
|---|---|---|
| Splněný modul | `ModuleTaskSession.status = passed` | " Kurz: Modul" |
| Zápis do kurzu | `Enrollment.created_at` | " Zápis: Kurz" |
| Dokončení kurzu | `Enrollment.completed_at` | " Dokončen: Kurz" |

Streak a další statistiky (aktuální/nejdelší série, aktivní dny, nejčastější den) se počítají
čistě na frontendu (`ActivityHeatmap.tsx`) — backend vrací jen syrová data po dnech.

---

## Poznámky

- **Není cesta zpět po opuštění kurzu** — `create_enrollment()` odmítne nový zápis (`409`),
  pokud pro dvojici uživatel+kurz existuje jakýkoliv starší záznam, i s nastaveným `left_at`.
  Reset umí jen superadmin (`.../delete`, nastaví `is_active=false`), ale ten sám o sobě
  nevytváří nový aktivní zápis — self-service re-enrollment dnes neexistuje.
- **"Opustit kurz" v UI je vypnuté** — `handleLeave` v `courses/[slug]/page.tsx` není napojený na
  žádné tlačítko (komentář v kódu: "TODO: Opustit kurz button temporarily disabled"). Backend
  endpoint existuje a funguje, ale reálně ho dnes nejde z aplikace vyvolat.
- **`DELETE /enrollments/{id}` nekontroluje vlastnictví kurzu** — docstring uvádí "jen autor
  kurzu, garant nebo superadmin", kód ale ověřuje jen roli `lector` a výš, ne vztah k danému
  kurzu. Kterýkoliv lektor tak může odebrat zápis z cizího kurzu.
- Odhad zbývajícího času na `ContinueHeroCard` (`(zbývá modulů) × 20 min`) je natvrdo daná
  konstanta, ne odvozená z reálných dat.

---

## Odkazy

Co se děje po zápisu viz [Průchod kurzem](Prubeh-kurzem). Kontrola zápisu při vstupu do modulu
(`check_enrollment`, včetně `bypass_for_owner`) je v `backend/api/src/common/utils.py`.
