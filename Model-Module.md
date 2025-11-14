## Model `Module`

Model `Module` představuje dílčí jednotku obsahu spadající pod konkrétní kurz. Stejně jako ostatní entity staví na `TimestampMixin` a `SoftDeleteMixin`, které poskytují auditní metadata a logiku měkkého mazání. Tabulka je pojmenována `module` a obsahuje několik klíčových omezení a indexů zajišťujících konzistenci dat a efektivní vyhledávání.

### Struktura sloupců

| Sloupec     | Typ                                      | Popis |
|-------------|-------------------------------------------|--------|
| `module_id` | `BigInteger`, PK                          | Primární klíč s automatickou sekvencí. |
| `course_id` | `ForeignKey(course.course_id)`            | Vazba na kurz, povinný údaj. Při smazání kurzu jsou moduly odstraněny díky `CASCADE`. |
| `title`     | `String(200)`                             | Název modulu. Povinný údaj. |
| `order`     | `Integer`, default `1`                    | Pořadí modulu v rámci kurzu. |

### Omezení a indexy

- **`uq_module_course_order`**  
  Unikátní omezení zajišťující, že v rámci jednoho kurzu nemohou existovat dva moduly se stejným pořadím.

- **`ix_module_title`**  
  Běžný index nad sloupcem `title` pro rychlejší filtrování a vyhledávání podle názvu.

### Vztahy

| Atribut      | Typ                | Popis |
|--------------|---------------------|--------|
| `course`     | `Course`            | Vazba typu mnoho-k-jednomu ke kurzu. |
| `activities` | `list[Activity]`    | Jedna-k-mnoha vazba na aktivity v rámci modulu. Používá `cascade="all, delete-orphan"` a řadí aktivity podle `Activity.order`. |

### Chování a vlastnosti

- Měkké mazání zajištěné přes `SoftDeleteMixin`.
- Automatická evidence času vytvoření a aktualizace přes `TimestampMixin`.
- Unikátní pořadí modulu v rámci kurzu umožňuje jednoznačnou a stabilní hierarchii.
- Navazuje na architekturu kurz → moduly → aktivity a tvoří klíčový mezistupeň této struktury.
