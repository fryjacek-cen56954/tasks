---
date: 2026-12-07
source: Pavel Kvita
---

# Představení nové konsolidace 2027

## Zdroje

https://csas.atlassian.net/wiki/spaces/UL/pages/66116608/KONS+-+N+vrh+workflow+pro+zm+nu+procesu+KONS+2027

## První interace v O1

Z úvodní modelace půjdeme do CCB (Credit bureau). Představíme závazky klientovi. 
Tam si to klient nakliká.
Dále klientská data a finální hodnocení. 
Zobrazíme klientovi posouzení jeho vybrané kombinace a další možné varianty.
Když ok, jdeme do hodnocení příjmu a dále jako nyní.

### Technologie

Bude s AVOS a řízená workflow. Tuto technologii používáme nyní.
Nebudeme přepisovat celé z Angularu do Reactu. Budeme přepisovat jen to nové - až do fáze rozhodnutí včetně. V Angularu zbyde všechno ostatní

### Workflow

[Návrh workflow pro změnu procesu KONS 2027](<KONS - Návrh workflow pro změnu procesu KONS 2027.md>)

<!-- Stav - Úkol - Podmínka přechodu - Fáze žádosti v AVOS - Výsledek úkolu
![Příklad workflow 1: Stav-Úkol](sample-state-task-1.png)
![Příklad workflow 2: Stav-Úkol](sample-state-task-2.png)
![Příklad workflow 3: Stav-Úkol](sample-state-task-3.png)
![Příklad workflow 4: Stav-Úkol](sample-state-task-4.png)
![Příklad workflow 5: Stav-Úkol](sample-state-task-5.png)
![Příklad workflow 6: Stav-Úkol](sample-state-task-6.png)
![Příklad workflow 7: Stav-Úkol](sample-state-task-7.png) -->

### Návrh UI

https://cdn.csast.csas.cz/pdgit-gds-prototypes/smrazek-konsolidace/1.0.0/index.html#/prototype/smrazek/konsolidace

![Prototyp návrhu UI](UI-KONS-Prototype.png)

### Nevyřešené body a otázky

- **Nulté hodnocení:**
  - Probíhá volání CCB v nulté fázi hodnocení ve stavu AAPS?
  - Do jakých stavů vedou výsledky `REJECT_GOING`, `REJECT_CLIENT_DATA` a `UNACCEPT`? Pro nulté hodnocení mají být přechody jiné než pro nefinální hodnocení.
- **Rozlišení hodnocení:** Stačí fáze žádosti a `PRE_CONS_NEW_PROCESS` k rozlišení nultého, nefinálního a finálního hodnocení ve společném stavu AAPS a úkolu HT?
- **Fáze finálního hodnocení:** Má být v AHOD `APP_FINAL_SCORING`, nebo je uvedené `APP_SCORING` správně? V AAPS je pro finální hodnocení `APP_FINAL_SCORING`.
- **Možnosti v ZAMI:** Týká se omezení na nastavení VR jen modelace varianty? Tabulka zároveň uvádí úpravu klientských dat, nabídku jiné půjčky a další akce.
- **Opakování podpisu žádosti:** Má výsledek `REPEAT` úkolu `UT_APPLICATION_SIGN` ukončovat HT 2120 (`CREATE_APPLICATION`), když související větve uvádějí HT 2250 a fáze založení žádosti se ukončuje již při zahájení konsolidace?
- **Opakované hodnocení:** Ve kterém kroku se po změně klientských dat nebo modelaci bankéřem spustí nové hodnocení?
- **Snížení částky:** Jak se klient dozví o snížení požadované částky „Peníze navíc“ a musí změnu výslovně potvrdit?
- **Důvod ukončení:** Zachová se u stavu ZAMIF důvod ukončení a původní stav? Volba jiné půjčky do něj vede jak z dostupné varianty (DOPOKO), tak ze zamítnuté (ZAMI nebo ZAMIKO).
- **Hodnocení příjmu:** Může změnit již vybranou variantu nebo předchozí rozhodnutí? Jaký bude postup, pokud kombinace přestane být dostupná?

#### **Předání do Angularu:**

Q:Kde přesně po rozhodnutí proběhne předání z Reactu do Angularu a jak se zachová návrat nebo obnovení rozpracované žádosti?
A: Každý úkol je nakonfigurovaný buď v Angularu nebo v Reactu. Přechody mezi frameworky, návrat a obnovení rozpracované žádosti zajišťuje stávající infrastruktura.

#### **Souběh s druhou iterací:**

Q: Podle čeho se pro žádost vybere AVOS nebo SMART a co se stane s rozpracovanými žádostmi?

## Druhá interace

Poběží souběžně s první iterací.
Přepis do SMARTu.
Frontend je zde už cele v Reactu.


