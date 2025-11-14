# IDEAS – AI AGENTS  
Srovnání orchestrací pro AI Tutora, AI Evaluatora a řízení toku kurzu

Tato stránka porovnává dvě hlavní cesty, jak implementovat AI agenty a orchestraci výukového toku v projektu:

1. **Low-code / no-code orchestrace** (n8n, Make, Zapier, Pipedream…)  
2. **Programová orchestracie a agenti** (LangChain, LangGraph, vlastní workflow v Pythonu)

Cílem je vybrat vhodný přístup pro AI Tutora, AI Evaluatora a celkový tok kurzu (Learn → Practice → Assessment → Reflexe → Badge).

---

# 1. Přehledové srovnání

| Kritérium | n8n / Make (no-code) | LangChain / LangGraph (programově) |
|-----------|-----------------------|------------------------------------|
| **Složitost workflow** | Vhodné pro jednoduché až středně komplexní procesy | Vhodné pro složitou logiku, podmínky, iterace, stavové agenty |
| **AI Tutor – chat, hinty, adaptivní logika** | Omezené, obtížné udržet kontext a stav | Silné – paměť, kontext, specializované agenty |
| **AI Evaluator – rubriky, váhy, kritéria, opakované pokusy** | Komplikované na údržbu, málo strukturované | Přirozené – pythonové struktury, funkce, validace |
| **Sekvenční logika kurzu (odemčení modulů)** | Nutná ruční tvorba mnoha scénářů | Jednoduše implementovatelné stavovým grafem (LangGraph) |
| **Škálování** | Složitější, dražší na provoz | Přirozené, vysoce škálovatelné |
| **Debugging a testování** | Obtížné, vizuální logy jsou omezené | Standardní testy, ladění v kódu |
| **Rychlé prototypování** | Velmi rychlé | Střední rychlost |
| **Integrace s API, databází** | Jednoduché, ale omezené | Maximální kontrola, vlastní logika |
| **Cena provozu** | Může růst rychle s počtem operací | Stabilnější a levnější při větším objemu |
| **Flexibilita** | Omezená možnost přepisovat chování agentů | Maximální flexibilita a vlastní chování |

---

# 2. Vhodnost pro jednotlivé části projektu

## AI Tutor (Mentor)
### Co Tutor potřebuje:
- dlouhodobý kontext studenta  
- logování chatů  
- adaptivní vysvětlování  
- hinty při Practice aktivitách  
- vyhodnocení Concept Checku  
- přepínání režimů podle situace  

### Hodnocení řešení:
**n8n/Make:**  
- obtížné udržovat stav a kontext  
- špatně se implementují víceotázekové dialogy  
- komplexní větvení workflow vede ke zmatku  

**LangChain/LangGraph:**  
- stavové agenty jsou přirozené  
- snadné řízení paměti i kontextu  
- možnost specializace Tutoru podle kurzu  

**Doporučení:**  
Tutor by měl jednoznačně běžet v **LangChain/LangGraph**, ne v n8n.

---

## AI Evaluator (Hodnotitel)
### Co Evaluator potřebuje:
- rubriky s váhami (např. kritéria: obsah, struktura, správnost, jazyk)  
- kritická kritéria s minimálními prahy (≥ 50 %)  
- výpočet celkového skóre  
- generování zpětné vazby  
- práce s pokusy (max 3)  
- uložení výsledků do DB  

### Hodnocení řešení:
**n8n/Make:**  
- neefektivní pro výpočty a validace  
- zpracování rubrik je nepohodlné  
- verzování rubrik problematické  

**LangChain/LangGraph / Python:**  
- snadné zpracování rubrik a kritérií  
- plná kontrola nad výpočty  
- možnost komplexních validací a fallbacků  

**Doporučení:**  
Evaluator je výrazně vhodnější jako **kódová logika**, nikoli no-code workflow.

---

## Řízení kurzu (Learn → Practice → Concept Check → Assessment → Reflexe)
### Potřeby:
- odemykání dalšího modulu po splnění kritérií  
- ukládání pokusů (attempts, submissions)  
- řízení stavu studenta  
- generování badge, certifikátů, portfolia  
- nabídka revize při neúspěchu  

### Hodnocení:
**n8n/Make:**  
- zvládne jednoduché lineární flow  
- obtížné verze, větve, retry logika  

**LangGraph:**  
- stavový graf je pro tento model ideální  
- řízení modulů a aktivit lze elegantně modelovat  
- přehledné i při větší komplexitě  

**Doporučení:**  
Hlavní řízení toku kurzu je vhodnější řešit **LangGraphem nebo vlastním backendem**.

---

# 3. Kdy dává smysl n8n / Make

### Vhodné situace:
- rychlé prototypy na začátku
- jednoduché notifikace (email, slack, webhook)
- integrace s externími službami
- schedulery a background úlohy, např.:
  - připomenutí studentovi po 3 dnech neaktivity  
  - upozornění mentorovi na odvolání  
  - logování do externího systému  

### Nevhodné situace:
- přemýšlející AI agent  
- složité podmínkové logiky  
- stavové procesy  
- evaluace rubric  
- tutorování s dlouhým kontextem  

---

# 4. Doporučení pro tvůj projekt

Na základě architektury a požadavků:

### ✔️ Co by mělo běžet v LangChain / LangGraph
- AI Tutor  
- AI Evaluator  
- koncept "state machine" pro kurz, moduly, aktivity  
- logika mastery learning (≥ 70 %, ≥ 50 % kritická kritéria)  
- evidence pokusů, fallbacky, revize  
- generování zpětné vazby  
- validace reflexí  

### ✔️ Co může běžet v n8n / Make
- notifikace (email, discord, Slack)  
- plánované úlohy (remindery)  
- jednoduché podpůrné utility  
- propojení se službami třetích stran  
- webhook triggery  

### ✔️ Co by rozhodně nemělo být v n8n
- evaluace studenta  
- chat s Tutorem  
- logika postupu kurzem  
- práce s rubrikami  
- dlouhodobá paměť AI  
- agenty s kontextem  

---

# 5. Závěrečné shrnutí

- n8n/Make jsou skvělé **na okrajové procesy** – notifikace, integrace, automatizace.  
- LangChain/LangGraph jsou nezbytné **pro samotné jádro** systému – AI Tutor, Evaluator, tok kurzu, rubriky, komplexní logiku.  
- Pro projekt založený na Mastery Learningu, rubrikách a interaktivním tutorovi je klíčová **programová orchesttrace**, nikoliv vizuální workflow.