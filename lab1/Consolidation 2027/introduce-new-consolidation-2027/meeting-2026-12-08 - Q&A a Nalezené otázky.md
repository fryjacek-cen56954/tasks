---
date: 2026-12-08
source: Monitoring - Copilot
reference_document: meeting-2026-12-08 tasks and prototype.md
---

# Q/A a Nalezené otázky - Meeting 2026-12-08

Doplňující dokument k [meeting-2026-12-08 tasks and prototype.md](./meeting-2026-12-08%20tasks%20and%20prototype.md).

Obsahuje Q/A sekce ke každé číslované kapitole a centrální přehled nesouladů a nedohodnutých bodů z korelace s ostatními dokumenty.

---

## Q/A ke kapitolám

### 1. Úvodní obrazovka

**Q:** Jaké konkrétně změny budou v souvislostech s jinými tasky?

**Q:** Bude úvodní obrazovka součástí prototypu, nebo se fokusujeme jen na React část (od ROVY dál)?
A: Úvodní není součástí, je zde jen zmíněna pro přehled. Některé stránky procesu už existují.

---

### 2. Úvodní modelace

**Q:** Je přibližná hodnota půjček součástí Unsel API (REL1307) nebo se musí zadávat ručně?

**Q:** Jedná se o starou UI (bez KONS) nebo novou UI (s KONS features)? Workflow tabulka zmiňuje UT_MODELLING a UT_START_CONSOLIDATION jako alternativy.

**A:** Podle "NáVR (Vyjímka risk))"

### ⚠️ Stav REMOKO - "Remodelace konsolidace"
- **Úkol:** UT_REMODEL_VARIANT_CONS [CSO-321900]
- **Příčina:** Výše úvěru NEDOSTAČUJE (CPS_ADDMONEYNEG nebo CPS_PURPOSEAMOUNTISZERO)
- **Co klient vidí:** Info o nedostatečné částce
- **Speciální:** Pokud je CV/VR (Vyjímka risk)) není jasné
- "Jediná možnost je nastavit na žádost VR (Vyjímka risk)" (jak bylo chybně interpretováno)

**Správně:** 
- **VR** = "Vyjímka risk" 
- Situace: Žádost posuzuje specializované oddělení banky
- Kontext: "nastavit na žádost VR" = předat žádost na risk management

**Důsledky pro implementaci:**
- UI pro ZAMI: Nabízí "Poslat na VR" (na místo "Věcného rozhodnutí")
- Možný workflow: ZAMI + "REJECT" → VR (speciální oddělení)
- FE kontakt: Jaký je workflow pro komunikaci s VR oddělením?

---

### ZAMIKO vs. ZAMI - RŮZNÉ STAVY (potvrzeno)

**ZAMIKO** (Kombinace nedostupná)
- Příčina: REJECT_NOMAXVAR
- Řešení: Klient/Bankéř může modelovat novou kombinaci
- Není zamítnutí, jen požadovaná kombinace není dostupná
- Lze opravit: EDIT_CLDATA, BANKER_MODEL

**ZAMI** (Žádost zamítnuta)
- Příčina: REJECT_GOING (z nefinálního hodnocení)
- Řešení: Pouze VR (Vyjímka risk)
- Konsolidace je zamítnutá - definitivní rozhodnutí
- Nelze opravit kombinací, jen riziko management

**Klíčový rozdíl:** 
- ZAMIKO = problém s kombinací (řešitelné)
- ZAMI = zamítnutí (jen VR)


---

### CV = "Cenová výjimka"
**Ne** něco jiného

**Správně:** 
- **CV** = "Cenová výjimka" 
- Situace: Žádost schvaluje speciální oddělení banky
- Kontext: "Pokud je na žádosti CV" = pokud je potřeba cenová výjimka
- Používáno v REMOKO: Pokud je CV, klient vidí jen info, bankéř musí spustit modelaci

**Důsledky pro implementaci:**
- UI pro REMOKO: Speciální logika když je CV na žádosti
- FE kontakt: Jak se CV liší od běžné žádosti?
- Workflow: Kdy se CV přiděluje na žádost?

---

### SHRNUTÍ: CV a VR v procesu KONS

| Zkratka | Název | Situace | Oddělení | Workflow |
|---------|-------|---------|----------|----------|
| **CV** | Cenová výjimka | Cena/sazba mimo standard | Price/Risk team | Modelace, special handling |
| **VR** | Vyjímka risk | Riziko mimo standard | Risk management | Poslední možnost (ZAMI) |

**Lokace v procesu:**
- **CV** se zmíňuje v REMOKO: Speciální FE logika
- **VR** se zmíňuje v ZAMI: Poslední možnost po zamítnutí


---

### REJ = "Rejected" (zkrácené)
**Správně:** 
- **REJ** = zkratka pro "rejected"
- Není nejasné - je to prostě běžná zkratka
- Používá se v: UT_FINAL_VARIANT_CONS_REJ

**Upřesnění:**
- Zkratky jsou OK, REJ je jasné = "zamítnuté/nedostupné"
- Není třeba přejmenovat na "UNAVAILABLE"

---

### UT_FINAL_VARIANT_CONS_OK: Všechno v pořádku ✓

Bez dodatečných problémů.

---

### UT_FINAL_VARIANT_BANKER: Pouze pro bankéře, manipulace se závazky

**Správně:** 
- **UT_FINAL_VARIANT_BANKER** není pouze modelace
- Je to opět **manipulace se závazky** (stejně jako ostatní úkoly v DOPOKO)
- Určeno **pouze pro bankéře** (klient to nevidí)
- Bankéř modeluje variantu a vrací ji do DOPOKO pro potvrzení klientem

**Důsledky pro implementaci:**
- UI/Access: Pouze pro roli bankéř
- Formulář: Manipulace se závazky (přidání/odebrání produktů, změna výší)
- Workflow: Varianta se vrací do DOPOKO (ne do ZAMIKO/ZAMI)

---

### "Rko" = Neformální výraz pro "Rozhodnutí"

**Správně:**
- Celému UT_FINAL_VARIANT_xxx se někdy říká **"Rko"** (rozhodnutí)
- Není to ale zcela přesné, protože **Rko je jen podmnožina**

**Příklad:**
- UT_FINAL_VARIANT_CONS_OK = "Rko" (dostupná - to je rozhodnutí)
- UT_FINAL_VARIANT_BANKER = NE "Rko" (to je ještě modelace, ne finální rozhodnutí)
- UT_REMODEL_VARIANT_CONS = NE "Rko" (to je remodelace, ne rozhodnutí)

**Doporučení:**
- Používat "Rko" opatrně - jen pro finální rozhodnutí
- Pro BANKER úkoly používat "Modelace" místo "Rko"

---

## ✅ SJEDNOCENÁ TERMINOLOGIE (2026-12-08 16:11)

### Klíčové zkratky a pojmy:

| Zkratka | Název | Popis |
|---------|-------|-------|
| **VR** | Vyjímka risk | Speciální oddělení banky pro rizikové žádosti (ZAMI) |
| **CV** | Cenová výjimka | Speciální oddělení banky pro cenu/sazbu (REMOKO) |
| **REJ** | Rejected | Zkratka pro "zamítnuté" - je správná |
| **Rko** | Rozhodnutí | Neformálně, ale jen podmnožina (ne pro BANKER) |

### Stavy konsolidace - sjednoceno:

#### 🟢 DOPOKO (UT_FINAL_VARIANT_CONS_OK)
- Kombinace dostupná
- Všechno v pořádku
- Klient vidí variantu, může ji potvrdit nebo editovat

#### 🔴 ZAMIKO (UT_FINAL_VARIANT_CONS_REJ)
- Kombinace nedostupná
- REJ = rejected - zkratka je OK
- Klient může zkusit jinou kombinaci (EDIT_CLDATA) nebo nechat bankéře (BANKER_MODEL)

#### ⚫ ZAMI (UT_FINAL_VARIANT_REJECTED)
- Žádost zamítnuta (definitiva)
- Jediná možnost: VR (Vyjímka risk)
- Nelze opravit kombinací

#### ⚠️ REMOKO (UT_REMODEL_VARIANT_CONS)
- Remodelace - částka nedostatečná
- Speciální logika: Pokud je CV (Cenová výjimka), klient vidí jen info
- Bankéř musí spustit modelaci

### Úkoly bankéře:

#### 🏦 UT_FINAL_VARIANT_BANKER
- Manipulace se závazky (přidání/odebrání produktů, změna výší)
- Určeno **pouze pro bankéře** (klient to nevidí)
- Vrací variantu do DOPOKO pro potvrzení klientem
- **Není to "Rko" (rozhodnutí)** - je to modelace

### Terminologie v komunikaci:

- **"Rko" = rozhodnutí** - ale opatrně, jen pro finální rozhodnutí (DOPOKO, ZAMIKO, ZAMI)
- **Ne pro BANKER úkoly** - tam je "modelace"
- **Není to úplně přesné**, ale běžně se používá v týmu

