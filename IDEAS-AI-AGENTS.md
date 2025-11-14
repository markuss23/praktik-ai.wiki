# Přehled technologií

# Přehled technologií

| Technologie  | Na co se používá | Co řeší | Co neřeší | Příklady použití |
|--------------|-------------------|---------|-----------|-------------------|
| **LangGraph** | Orchestrace a stav | Řízení toku, podmínky, pokusy, stavové procesy | RAG, nástroje, datové integrace | Tok kurzu; řízení Learn → Practice → Assessment; mastery; režimy tutora; evaluace |
| **LangChain** | Práce s daty a nástroji | RAG, extrakce, API nástroje, příprava textu | Stav, workflow, přechody | Vyhledávání v PDF; získání relevantních částí lekce; extrakce obsahu; příprava promptů |
| **Agents SDK** | Rychlí agenti s nástroji | Admin úlohy, generování obsahu | Komplexní procesy, výukový tok | Generátor otázek pro učitele; agent pro úpravu kurzů; interní assistant |
| **LiteLLM** | Multi-provider vrstva | Routing modelů, logging, billing | Logika, workflow | Přepínání mezi levnými a drahými modely; EU-only modely; centralizovaný billing |
| **MCP** | Standard pro nástroje | Jednotné napojení služeb (DB, API) | Orchestraci nebo řízení procesu | Přístup k DB jako MCP tool; přístup k souborům; jednotné nástroje pro více AI systémů |

---

# LangGraph — popis a použití
**Co to je:**  
Stavový orchestrátor nad LLM, který řídí kroky, stavy, podmínky a přechody.

**Použití:**  
- modelování výukového toku (Learn → Practice → Assessment → Reflexe),  
- řízení pokusů, mastery a větvení logiky,  
- režimy tutora nebo hodnoticí procesy,  
- ukládání a obnovování stavu studenta.

**Shrnutí:**  
LangGraph řeší *proces*, *pravidla* a *stav*. Je to mozek workflow.

---

# LangChain — popis a použití
**Co to je:**  
Toolbox pro práci s LLM: RAG, nástroje, textová extrakce, integrace.

**Použití:**  
- vyhledávání ve studijních materiálech (RAG),  
- předzpracování textu a validace,  
- volání API nástrojů, databází, souborů,  
- tvorba podpůrných funkcí kolem LLM.

**Shrnutí:**  
LangChain řeší *data*, *obsah* a *nástroje*. Je to doplněk, ne orchestrátor.
