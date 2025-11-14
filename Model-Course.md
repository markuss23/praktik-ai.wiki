## Model `Course`

Model `Course` představuje hlavní entitu pro správu kurzů v systému. Staví na mixinech `TimestampMixin` a `SoftDeleteMixin`, které zajišťují auditní metadata a měkké mazání. Tabulka je pojmenována `course` a obsahuje trigramový GIN index nad sloupcem `title` pro efektivní vyhledávání v PostgreSQL.

### Struktura sloupců

| Sloupec        | Typ                         | Popis |
|----------------|------------------------------|--------|
| `course_id`    | `BigInteger`, PK             | Primární klíč s automatickou sekvencí. |
| `title`        | `String(200)`                | Název kurzu. Povinný údaj. |
| `description`  | `Text`, nullable             | Volitelný popis kurzu. |
| `is_published` | `Boolean`, default `False`   | Příznak, zda je kurz publikovaný a dostupný uživatelům. |

### Indexy

Model definuje GIN index s trigramovým operátorem nad polem `title`:

- **`ix_course_title_trgm`**  
  Využívá `gin_trgm_ops` pro rychlé a efektivní vyhledávání podle podobnosti textu. Tento index výrazně zlepšuje výkon při hledání kurzů podle názvu.

### Vztahy

| Atribut   | Typ              | Popis |
|-----------|-------------------|--------|
| `modules` | `list[Module]`    | Jedna-to-mnoho vztah na `Module`. Používá `cascade="all, delete-orphan"` a moduly se automaticky řadí podle atributu `Module.order`. |

### Chování a vlastnosti

- Podpora měkkého mazání díky `SoftDeleteMixin`.
- Automatické ukládání časových údajů o vytvoření a aktualizaci přes `TimestampMixin`.
- Návrh podporuje hierarchickou strukturu obsahu (kurz → moduly).
