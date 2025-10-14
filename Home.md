# HLAVNÍ FUNKCIONALITY SYSTÉMU – CORE LEARNING

## Příklad kurzu 
----

Nad tímto kurzem bude `sedět` AI mentor, tento mentor bude doprovázet studenta, komplet kurzem. bude mu radit, pomáhám a zodpovídat otázky k tématu.

Další ai Evaluator. tento AI bude hodnotit výstupy v kurzech podle nastavených metrik a pak bude hodnotit závěrečnou práci.

# Kurz: Jak upéct bábovku

## Modul 1: Příprava a suroviny  
- **Learn:** Základní suroviny a jejich role  
- **Practice:** Vyber správné ingredience a teplotu  
- **Assessment:** Napiš vlastní recept (hodnocení podle rubrik)

## Modul 2: Příprava těsta  
- **Learn:** Principy míchání a konzistence  
- **Practice:** Seřaď kroky míchání, popiš těsto  
- **Assessment:** Řešení problémů s hustotou/tekutostí těsta

## Modul 3: Pečení  
- **Learn:** Teorie pečení, teplota, doba  
- **Practice:** Urči, kdy je bábovka hotová  
- **Assessment:** Popiš vlastní proces pečení (AI hodnotí výsledek)

## Modul 4: Servírování a reflexe  
- **Learn:** Prezentace a dekorace  
- **Practice:** Návrh servírování  
- **Assessment:** Krátká reflexe (co se povedlo, co zlepšit)

**Výstup:**  
Badge „Master of Bábovka“ + certifikát + uložení do portfolia



## 1. Struktura kurzu a navigace

Každý kurz má vlastní **popis**, který určuje:
- téma a cíl kurzu,  
- počet a pořadí modulů,  
- způsob hodnocení,  
- výstup (např. badge, certifikát, portfolio).

Kurz se skládá z **modulů**, které na sebe **navazují sekvenčně** – nový modul se odemkne až po splnění předchozího.

Každý **modul** obsahuje několik aktivit (úkolů), které tvoří ucelený výukový cyklus:

- **Learn** – teoretická část s výkladem, vizuálními prvky a mini-kvízem („Concept Check“)  
- **Practice** – procvičování s podporou AI Tutora, který poskytuje rady a nápovědy  
- **Assessment** – ověření znalostí formou kvízu, mini-projektu nebo reflexe

Systém sleduje postup studenta:
- označuje splněné aktivity a moduly,  
- odemyká další části po dosažení stanovených kritérií,  
- umožňuje návrat k dokončeným aktivitám.

Celá struktura funguje jako **hierarchický strom**:

Pro lepší představu [roadmap.sh](https://roadmap.sh/frontend)

---

## 2. AI Tutor (Mentor)
Modul určený pro **aktivní podporu učení**:

- Odpovídá na dotazy studenta v reálném čase  
- Vysvětluje pojmy, poskytuje příklady a doplňující materiály  
- Nabízí **hinty a rady** při procvičování  
- Vyhodnocuje **Concept Check** (mini-ověření po teorii)  
- Pokud student nerozumí, nabídne alternativní vysvětlení nebo odkáže na mentora  

Databázově se všechny interakce ukládají do logů (`ai_tutor_chat`, `ai_hint`).


**Je otázkou, jak zpracovat jestli má mít přehled o všech kruzech nebo specializovaný na jeden.**
**To je předmětem testování.**

---

## 3. AI Evaluator (Hodnotitel)
Oddělená role AI určená pro **automatické hodnocení výstupů studenta**.

- Hodnocení podle **rubrik** (vážená kritéria s procenty)  
- Okamžitý výpočet skóre (celkové + podle kritérií)  
- Rozhodnutí o splnění: **≥ 70 % celkem a ≥ 50 % u kritických kritérií**  
- Generuje komentáře a doporučení  
- Umožňuje až **3 pokusy** + možnost odvolání k mentorovi  
- Ukládá detaily hodnocení do tabulek `evaluation` a `evaluation_criterion`

Námět na diskuzi, jakým způsobem se to bude realizovat. bude ke každému kurzu pro jednotlivé moduly nějaké kritéria... 

---

## 4. Concept Check (Mini self-check)
Aktivní ověření pochopení po každé teoretické části (modul).

- Shrnutí vlastními slovy nebo 1–3 otázky  
- AI Tutor okamžitě vyhodnotí pochopení  
- Při neúspěchu student vrácen k příslušné části  
- Cíl: nahradit pasivní klikání „Rozumím“ skutečnou validací

---

## 5. Practice (Procvičení s nápovědou)
Student řeší praktické úkoly s možností získat nápovědu od AI Tutora.
**Toto by mohlo být před testem pro ukončení kurzu?**

- Evidují se pokusy, poskytnuté hinty a stav dokončení  
- Umožňuje iterativní učení a samostatnou opravu chyb  
- Data se ukládají jako `attempt` a `submission`

---

## 6. Assessment (Hodnocení výkonu)
Ověření znalostí formou kvízu nebo mini-projektu. Zavísí to na to daném kurzu a jeho nastavení ukončení. 

- Zadání s jasnými **rubrikami** (váhy + kritická kritéria)  
- Automatické vyhodnocení AI Evaluatorem  
- Možnost **sebe-hodnocení** a **peer feedbacku**  
- Výsledky se ukládají jako **pokusy (attempts)**  
- Po splnění je aktivita označena jako **completed**

---

## 7. Mastery Learning a opakování
Každá hodnoticí aktivita má jasné podmínky úspěchu.

- Splnění: **≥ 70 % celkem + ≥ 50 % kritická kritéria**  
- Max. **3 pokusy** na jednu aktivitu  
- Při neúspěchu:
  - AI Tutor nabídne cílenou revizi  
  - Po 3 neúspěších automatická nabídka konzultace s mentorem  
- Cíl: garantovat pochopení a individuální tempo učení

---

## 8. Reflexe
Každý modul končí reflexí validovanou AI.

- Povinné otázky (3)  
- Min. 50 znaků, max. 500 znaků  
- Povinné vyplnění všech polí  
- Sémantická analýza smyslu odpovědi  
- Nevhodné odpovědi („nevím“, „OK“) jsou odmítnuty  
- Uložení do portfolia (`reflection`, `portfolio_entry`)

---

## 9. Výstupy a odměny
Po úspěšném splnění modulu systém automaticky:

- Udělí **Badge** (ocenění dovednosti)  
- Vygeneruje **certifikát** s možností sdílení (LinkedIn apod.)  
- Uloží všechny výstupy do **portfolia**  
- Uživatel tak získává viditelný záznam pokroku a úspěchů  

Tabulky: `badge`, `certificate`, `portfolio_entry`

---

## 10. Systém podpory
Integrovaný **ticket systém** rozpoznává typ problému a směruje ho správné osobě.

- **Mentor** – obsah, hodnocení, odvolání  
- **Správce platformy** – technické problémy  
- Evidence: `support_ticket`

---

## Shrnutí hlavních principů
- **3 typy aktivit:** Learn • Practice • Assessment  
- **Oddělené AI role:** Tutor (učí) × Evaluator (hodnotí)  
- **Mastery Learning:** 70 % celkem + 50 % kritická kritéria  
- **3 pokusy + podpora mentora**  
- **Validace reflexí a kontrola smyslu odpovědí**  
- **Automatické badge, certifikáty a portfolio**  
- **Záznamy o všech interakcích (AI, user, peer)**  

---
