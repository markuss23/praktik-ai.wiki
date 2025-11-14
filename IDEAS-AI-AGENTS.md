# Přehled technologií

| Technologie  | Na co se používá | Co řeší | Co neřeší |
|--------------|-------------------|---------|-----------|
| **LangGraph** | Orchestrace a stav | Řízení toku, podmínky, pokusy, stavové procesy | RAG, nástroje, datové integrace |
| **LangChain** | Práce s daty a nástroji | RAG, extrakce, API nástroje, příprava textu | Stav, workflow, přechody |
| **Agents SDK** | Rychlí agenti s nástroji | Admin úlohy, generování obsahu | Komplexní procesy, výukový tok |
| **LiteLLM** | Multi-provider vrstva | Routing modelů, logging, billing | Logika, workflow |
| **MCP** | Standard pro nástroje | Jednotné napojení služeb (DB, API) | Orchestraci nebo řízení procesu |

---

# LangGraph — popis a použití (stručně)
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

# LangChain — popis a použití (stručně)
**Co to je:**  
Toolbox pro práci s LLM: RAG, nástroje, textová extrakce, integrace.

**Použití:**  
- vyhledávání ve studijních materiálech (RAG),  
- předzpracování textu a validace,  
- volání API nástrojů, databází, souborů,  
- tvorba podpůrných funkcí kolem LLM.

**Shrnutí:**  
LangChain řeší *data*, *obsah* a *nástroje*. Je to doplněk, ne orchestrátor.
