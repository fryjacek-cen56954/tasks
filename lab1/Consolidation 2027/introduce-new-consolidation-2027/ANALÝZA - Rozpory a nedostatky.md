---
date: 2026-12-08T16:28
source: Automated Analysis of all documents in the directory
priority: HIGH - Needs resolution before implementation
---

# 🔴 NALEZENÉ ROZPORY, CHYBY A NEDOSTATKY

Komprehenzivní analýza všech dokumentů v `/introduce-new-consolidation-2027/` adresáři.

---

## 🚨 KRITICKÉ ROZPORY (Blocking)

Tyto položky **musí být vyřešeny** před implementací.

### 1. ❌ Návratnost z UT_FINAL_VARIANT_BANKER

**Pozadí:** BANKER modelace se vyskytuje 2x v tabulce s odlišnými kontexty a stavů:

| Zdroj     | Stav                    | Iniciátor             | Návrat                                          |
| --------- | ----------------------- | --------------------- | ----------------------------------------------- |
| DOPOKO    | UT_FINAL_VARIANT_BANKER | Klient (BANKER_MODEL) | RunTaskFlow(TF_AFTER_FINAL_VARIANT_CONS_BANKER) |
| REMOKO    | UT_FINAL_VARIANT_BANKER | ?                     | ChangeStateNext(TO_AHOD) → AHOD                 |
| OPZA_V/MO | UT_FINAL_VARIANT_BANKER | ?                     | RunTaskFlow(TF_AFTER_FINAL_VARIANT_BANKER)      |

**Otázka:**

- Jsou to 3 různé úkoly nebo jeden úkol s různými chováními?
- Jak se vrácená varianta z REMOKO UT_FINAL_VARIANT_BANKER vrací do DOPOKO?

**Impact:** 🔴 KRITICKÉ - Workflow navigace nebude funkční

---

### 3. ❌ ZAMI - Jaké jsou možnosti?

## ⚠️ TERMINOLOGICKÉ NEJASNOSTI (High Priority)

### 1. ✅ OPKD vs. ROZA - VYŘEŠENO

**Odpověď:**

- **ROZA** = "Rozpracovaná žádost" (úvodní stav konsolidace)
- **OPKD** = "Opravit klientská data" (samostatný stav pro editaci dat)

**Jsou to dva různé stavy:**

```
ROZA → UT_CLIENT_DATA → OPKD (via BACK - návrat na úpravu)
DOPOKO → EDIT_CLDATA → OPKD (při editaci z rozhodnutí)
```

**Status:** ✅ Není rozpor - jsou to dvě různé fáze

---

### 2. Rko - Překrývající se terminologie

**Problém:** V Q&A dokumentu se diskutuje o tom, že "Rko" se někdy používá pro všechny `UT_FINAL_VARIANT_*`, někdy jen pro `UT_FINAL_VARIANT_CONS_OK`.

**Běžný jazyk vs. Specifikace:**

- Běžně: "Rko" = rozhodnutí (všechny varianty)
- Přesně: "Rko" = jen finální rozhodnutí (ne BANKER, ne REMOKO)

**Impact:** Nebude jasno, když tým mluví o implementaci

---

### 3. ✅ Duplicate UT_FINAL_VARIANT_BANKER - VYŘEŠENO

Viz výše v "KRITICKÉ ROZPORY" - Stavy OPZA_V a OPZA_MO jsou dodatečné stavy pro specifické kontexty modelace. Obě řádky jsou korektní a UT_FINAL_VARIANT_BANKER se legitimně používá na více místech.

---

## 🔧 NEJASNOSTI V PROCESU (Medium Priority)

### 1. Trigger pro opakované hodnocení

**Problém:** Není jasné, jak se spouští nové hodnocení po změnách.

**Scénáře:**

- Klient změní klientská data (ROZA → OPKD → ?) → Kdy se spouští nové hodnocení?
- Bankéř edituje závazky (UT_FINAL_VARIANT_BANKER) → Kdy se vrací do DOPOKO a jak se re-modeluje?

**Q&A:** "Ve kterém kroku se po změně klientských dat nebo modelaci bankéřem spustí nové hodnocení?"

---

### 2. REMOKO vs. BANKER Modelace - Jaký je rozdíl?

**Problém:** Obě jsou "modelace", ale mají odlišné triggers a kontexty.

**REMOKO (UT_REMODEL_VARIANT_CONS):**

- Trigger: Výše úvěru NEDOSTAČUJE (CPS_ADDMONEYNEG nebo CPS_PURPOSEAMOUNTISZERO)
- Pro koho: Klient vidí info, bankéř modeluje
- Příčina: Automatické hodnocení vrátilo REJECT_REMODEL

**BANKER Modelace (UT_FINAL_VARIANT_BANKER):**

- Trigger: Klient nebo bankéř chce manipulovat závazky (DOPOKO, ZAMIKO, ZAMI)
- Pro koho: Pouze bankéř
- Příčina: Ruční rozhodnutí

**Q&A:** "Modelace fin. varianty bankéřem vs. Remodelace - jaký je rozdíl v UI/UX?"

---

### 3. Komunikace o Snížení "Peníze Navíc"

**Problém:** Když se hodnota snižuje (z negativu na 0 nebo pozitiv), jak se klient dozví?

**Q&A:** "Jak se klient dozví o snížení požadované částky 'Peníze navíc' a musí změnu výslovně potvrdit?"

**Current State:** Není řešeno. Pouze zmiňka o tom, že REMOKO se spouští, když je nedostatek.

---

### 4. 📱 Mobile Responsiveness TODO

**Problém:** V meeting-2026-12-08 je poznámka:

> TODO: je třeba vzít v úvahu mobilní zařízení na všech představených stránkách.

**Status:** ❌ Nevyřešeno

**Kritické obrazovky:**

- Přehled úvěrů (ROZA) - dlouhá stránka
- Úprava závazků (9. krok) - "na mobilním zařízení to bude příliš dlouhá stránka"

---

## 📋 CHYBĚJÍCÍ SPECIFIKACE (Medium Priority)

### 1. CCB Callout v Nulté Fázi

**Problém:** Není definováno, jak CCB volání funguje v nulté fázi (AAPS).

**Q&A:** "Probíhá volání CCB v nulté fázi hodnocení ve stavu AAPS?"

**Current State:**

- Nultá fáze: AHOD → AAPS (s fází APP_FIRST_SCORING_CONS)
- Není vysvětleno, jak se CCB volá

---

### 2. Revolvingové Produkty

**Problém:** V meeting-2026-12-08 je poznámka:

> Nyní tam máme i revolvingové produkty. Jestli to tak zůstane se ještě řeší (Martin).

**Status:** ❌ Nerozhodnuto

**Impact:** Ovlivňuje strukturu ROZA obrazovky

---

### 3. Nebankovní Půjčky a Peníze Mimo ČS

**Problém:** Uvažuje se o "výši splátek mimo Českou spořitelnu", ale:

> CCB ale nemá "nebankovní půjčky", takže tam nemusí být všechno. A změna bude jen pro konsolidaci.

**Status:** ❌ Nespecifikováno pro KONS

**Who:** LAB2 řeší, ale dopad na KONS není jasný

---

### 4. Data Usage Agreement - Mazání v Q1

**Problém:** Část "Automatizované rozhodování" se bude mazat v Q1.

> První část "Automatizované rozhodování" se bude ale mazat v Q1. To druhé zústává.

**Status:** ❌ Q1 roadmap není v tomto dokumentu

**Impact:** UT_DATA_USAGE_AGREEMENT se bude měnit → workflow se změní

---

## 🔀 DISKREPANCE MEZI DOKUMENTY (Medium Priority)

### 1. ✅ React vs. Angular - Rozdělení úkolů - VYŘEŠENO

Viz výše v "VYŘEŠENÉ OTÁZKY" - LAB1 implementuje jen React část, některé úkoly zůstávají v Angularu.

---

### 2. ZAMIF vs. ZAMIKO - Bezpečnostní Binární

**Problém:** Různé dokumenty zmiňují různé stavy:

| Dokument                 | Stavy         | Popis                      |
| ------------------------ | ------------- | -------------------------- |
| KONS workflow tabulka    | ZAMIF, ZAMIKO | Oba se používají jako cíle |
| meeting-2026-12-08 tasks | ZAMIKO, ZAMI  | Diskutuje se rozlišení     |
| Q&A                      | ZAMIKO, ZAMI  | Sjednoceno - ZAMIF schází  |

**Otázka:** Existuje vůbec ZAMIF jako stav nebo jde o omyl v tabulce?

---

### 2. Pojmenování Hodnocení

**Problém:** Meeting a workflow mluví o hodnocení různě:

| Meeting             | Workflow    | Fáze                   |
| ------------------- | ----------- | ---------------------- |
| Nulté hodnocení     | AHOD → AAPS | APP_FIRST_SCORING_CONS |
| Nefinální hodnocení | AHOD → AAPS | APP_SCORING            |
| Finální hodnocení   | AHOD → AAPS | APP_FINAL_SCORING (?)  |

**Current State:** Terminologie je konzistentní - AHOD je obecný stav, konkrétní fáze určuje kontext

**Status:** ✅ VYŘEŠENO - AHOD znamená "Automatické Hodnocení"

---

### 4. React vs. Angular - Nejasné Hranice

**Pozadí:** Není jasně definováno, které úkoly jsou v Reactu a které v Angularu.

| Úkol                                           | Framework | Status |
| ---------------------------------------------- | --------- | ------ |
| UT_START_CONSOLIDATION                         | React     | ✅     |
| UT_CLIENTS_LOAN_OVERVIEW                       | React     | ✅     |
| UT_FINAL_VARIANT_CONS_OK / CONS_REJ / REJECTED | React     | ✅     |
| UT_FINAL_VARIANT_BANKER                        | React (?) | ❓     |
| UT_REMODEL_VARIANT_CONS                        | React (?) | ❓     |

**Current State:** LAB1 implementuje jen React část, některé úkoly mohou zůstat v Angularu

**Status:** ✅ VYŘEŠENO - LAB1 fokusuje se jen na React, ostatní řeší jiný tým

---

## ❓ OPEN ITEMS Z meeting-2026-12-07

Těchto 9 otázek zůstalo v "Nevyřešené body" sekcí iniciální meeting. Není jasné, zda byly řešeny v later meetings.

### 1. ✅/❓ Probíhá volání CCB v nulté fázi hodnocení ve stavu AAPS?

- **Status:** Nerozhodnuto

### 2. ✅/❓ Do jakých stavů vedou výsledky REJECT_GOING, REJECT_CLIENT_DATA a UNACCEPT pro nulté hodnocení?

- **Status:** Workflow specifikuje ROZA, OPKD, OPDATA - ale nejsou to přechody zmíněné v meetingu
- **Note:** Jsou "TODO" v tabulce

### 3. ✅/❓ Stačí fáze žádosti a PRE_CONS_NEW_PROCESS k rozlišení nultého, nefinálního a finálního hodnocení?

- **Status:** Workflow předpokládá ano, ale ověřeno?

### 4. ✅/❓ Má být v AHOD APP_FINAL_SCORING, nebo je APP_SCORING správně?

- **Status:** V tabulce vidíme obojí - **KRITICKÉ**

### 5. ✅/❓ Jsou možnosti v ZAMI omezeny jen na nastavení VR?

- **Status:** Workflow ukazuje BANKER_MODEL, EDIT_CLDATA, OFFER_CASHLOAN - **ROZPOR**

### 6. ✅/❓ Má výsledek REPEAT úkolu UT_APPLICATION_SIGN ukončovat HT 2120?

- **Status:** Workflow specifikuje ano - ale zdůvodnění?

### 7. ✅/❓ Ve kterém kroku se po změně klientských dat nebo modelaci bankéřem spustí nové hodnocení?

- **Status:** ❌ NESPECIFIKOVÁNO

### 8. ✅/❓ Jak se klient dozví o snížení požadované částky "Peníze navíc"?

- **Status:** ❌ NESPECIFIKOVÁNO

### 9. ✅/❓ Zachová se u stavu ZAMIF důvod ukončení a původní stav?

- **Status:** ❌ ZAMIF není definován

---

## 📊 SHRNUTÍ PODLE KRITIČNOSTI

### ✅ VYŘEŠENO

1. ✅ ZAMIF - Je existující stav (jen se na něj odkazujeme)
2. ✅ OPKD vs. ROZA - OPKD = "Opravit klientská data", ROZA = "Rozpracovaná žádost" (dva různé stavy)
3. ✅ Duplicate UT_FINAL_VARIANT_BANKER - Korektní, legitimní duplikace v různých stavech

### 🔴 BLOCKING (Musí být vyřešeno před dev startem)

1. AHOD fáze - specifikovat APP_FINAL_SCORING
2. UT_FINAL_VARIANT_BANKER návratnost - specifikovat workflow
3. ZAMI možnosti - vyjasnit úpravy vs. jen VR

### 🟠 HIGH (Mělo by být vyřešeno před dev startem)

4. Rko terminologie - sjednotit
5. CCB callout v nulté fázi - specifikovat
6. Mobile responsiveness - určit strategie
7. ZAMIF vs. ZAMIKO - rozjasnit (nyní by mělo být jasné)

### 🟡 MEDIUM (Mělo by být vyřešeno během dev)

10. REMOKO vs. BANKER modelace - sjednotit UX
11. Trigger pro opakované hodnocení - specifikovat
12. Peníze navíc komunikace - designovat UX
13. Revolvingové produkty - rozhodnout
14. Data Usage Agreement Q1 - roadmap

---

## 📋 DOPORUČENÉ AKCE

1. **Urgent:** Sejít si s Pavel Kvita a vyjasnit ZAMIF, AHOD fáze, BANKER návratnost
2. **Review:** Porovnat meeting poznámky s workflow tabulkou a identifikovat dalších diskrepancí
3. **Document:** Vytvořit "Workflow Resolution Document" s odpověďmi na všechny otázky
4. **Implement:** Aktualizovat tabulku workflow s jasnými, konzistentními přechody
5. **Test:** Vytvořit test cases pro všechny edge cases zmíněné v Q&A

---

## ✅ VYŘEŠENÉ OTÁZKY - ODPOVĚDI UŽIVATELE (2026-12-08 16:34)

### 1. ✅ ZAMIF - Existující stav

**Odpověď:** ZAMIF je **existující samostatný stav** v systému. V tabulce workflow se na něj pouze odkazujeme jako na cíl přechodu.

**Vysvětlení:** Není to nový stav, který je potřeba definovat - je to stav, který již v systému existuje a workflow se na něj jen odkazuje.

---

### 2. ✅ OPKD a ROZA - Dva různé stavy

**Odpověď:**

- **ROZA** = "**Rozpracovaná žádost**" (vstupní stav konsolidace)
- **OPKD** = "**Opravit klientská data**" (samostatný stav pro editaci klientských dat)

**Vysvětlení:** Jsou to dva odlišné stavy v procesu:

- ROZA je fáze, kdy je žádost rozpracovaná a čeká na pokračování
- OPKD je stav, kdy jde o editaci/opravu klientských dat (může se dostat tam z více cest: ROZA → back, DOPOKO → EDIT_CLDATA, atd.)

---

### 3. ✅ OPKD je samostatný stav

**Odpověď:** Ano, **OPKD je vlastní, samostatný stav** - není to alias ani synonymum pro ROZA.

---

### 6. ✅ React vs. Angular - Rozdělení úkolů

**Odpověď:** Některé úkoly jsou implementovány v Angularu a některé v Reactu. **LAB1 provádí úpravy jen v Reactu**.

**Vysvětlení:**

- Úkoly mohou být rozděleny mezi Angular (starý framework) a React (nový framework)
- LAB1 fokusuje se jen na React implementaci
- Angular úkoly řeší jiný tým (nebo v jiném čase)

**Důsledek:** Není problém, že dokumentace zmiňuje hranice mezi Angular a React - je to standardní architektura během migrace.

**Status:** ✅ Není rozpor - LAB1 implementuje jen React část

---

## 📝 AKTUALIZOVANÝ SEZNAM OTÁZEK

Položky označené jako ✅ byly vyřešeny a smazány z "Open Items" sekce.

### Zbývající KRITICKÉ otázky:

1. 🔴 UT_FINAL_VARIANT_BANKER návratnost - Jaký je workflow z REMOKO zpět?
2. 🔴 ZAMI možnosti - Pouze VR nebo i BANKER_MODEL, EDIT_CLDATA?

### Zbývající HIGH otázky:

4. 🟠 Rko terminologie - Sjednocení použití
5. 🟠 CCB callout v nulté fázi - Jak funguje?
6. 🟠 Mobile responsiveness - TODO bez řešení
7. 🟠 Probíhá volání CCB v nulté fázi hodnocení?
8. 🟠 Kam vedou výsledky REJECT_GOING v nulté fázi?
9. 🟠 Stačí PRE_CONS_NEW_PROCESS k rozlišení hodnocení?
10. 🟠 Jsou omezení v ZAMI jen na VR?
11. 🟠 Má REPEAT ukončovat HT 2120?

### Zbývající MEDIUM otázky:

12. 🟡 Ve kterém kroku se spouští nové hodnocení po změnách?
13. 🟡 Jak se klient dozví o snížení 'Peníze navíc'?
14. 🟡 REMOKO vs. BANKER modelace - Jaký je rozdíl v UX?
15. 🟡 Revolvingové produkty - Zůstanou v ROZA?
16. 🟡 Nebankovní půjčky a speciální logika pro KONS?
17. 🟡 Data Usage Agreement - Mazání v Q1 a dopad na workflow?
