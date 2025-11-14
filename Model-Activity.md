## Model `Activity`

Model `Activity` představuje nejmenší obsahovou jednotku v hierarchii kurz → moduly → aktivity. Podobně jako ostatní entity využívá `TimestampMixin` a `SoftDeleteMixin`, které poskytují auditní metadata a podporu měkkého mazání. Tabulka `activity` definuje unikátní omezení pro pořadí aktivit v rámci modulu a index pro rychlé filtrování podle typu aktivity.

### Struktura sloupců

| Sloupec       | Typ                                                | Popis |
|---------------|-----------------------------------------------------|--------|
| `activity_id` | `BigInteger`, PK                                    | Primární klíč s automatickou sekvencí. |
| `module_id`   | `ForeignKey(module.module_id)`                      | Odkaz na modul, povinné. Odstranění modulu maže i jeho aktivity díky `CASCADE`. |
| `title`       | `String(200)`                                       | Název aktivity. Povinný údaj. |
| `kind`        | `Enum(ActivityKind)`                                | Typ aktivity (např. lekce, test, úkol). Povinný údaj. |
| `order`       | `Integer`, default `1`                              | Pořadí aktivity v rámci modulu. |
| `content`     | `JSONB`, nullable                                   | Volný JSON obsah aktivity – může obsahovat zadání, materiály, ukázky, instrukce a další strukturovaná data. |

### Omezení a indexy

- **`uq_activity_module_order`**  
  Unikátní omezení zabraňující duplicitnímu pořadí aktivit v rámci jednoho modulu.

- **`ix_activity_kind`**  
  Index nad sloupcem `kind` pro rychlé filtrování podle typu aktivity.

### Vztahy

| Atribut  | Typ       | Popis |
|----------|------------|--------|
| `module` | `Module`   | Vazba mnoho-k-jednomu na modul, ke kterému aktivita náleží. |

### Chování a vlastnosti

- Měkké mazání pomocí `SoftDeleteMixin`.
- Sledování času vytvoření a aktualizace přes `TimestampMixin`.
- Podpora flexibilního obsahu díky JSONB umožňuje ukládat různé typy dat bez nutnosti měnit strukturu databáze.
- Jasně definovaná hierarchie: každá aktivita je přesně přiřazena jednomu modulu a má unikátní pořadí v jeho rámci.
