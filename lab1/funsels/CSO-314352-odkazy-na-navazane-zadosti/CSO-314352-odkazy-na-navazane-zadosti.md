---
datum: 2026-12-08
author: Filip Ryjáček
application: funsels
---

# Odkazy na navázané žádosti ze stránky Detail žádosti

## Schůze 2026-12-08

## UI

Na obrazovce "Detail žádosti". Je tak mezi sekcemi nová sekce "související žádost". Zobrazuju: číslo žádosti, produkt, stav, akci. Akce při kliknutí vyvolá reakci - promazat cache a otevřít žádost.

## Data

Zdrojem je Unsel API, REST service REL1307. Vrací pole objektů s detaily o žádosti.

## Zdroje

### Specifikace

https://csas.atlassian.net/browse/CSO-314352

### UI

Ve Figma (přidat odkaz)

Preview: [Preview](./CSO-314352-odkazy-na-navazane-zadosti - UI.png)

## Otázky

1. Akce: "Přejít na detail žádosti".
   Musím invalidovat cache a načíst novou žádost. Máme načtenou řadu dat. To musíme ošetřit.
2. REST API REL1307 vrátí prázdné pole z API: \*\*nezobrazujeme tu sekci
3. REST API REL1307 vrací seznam žádostí. Jak řeším když jich je víc? zobrazíme je všechny, pod sebou.
4. Co dělá tlačítko "Zpět", když přejdu na tu novou žádost přes akci? Varianty: ideál je vrátit se skutečně zpět, sem. Realita: ani tam tlačítko "Zpět" nemusí být. Necháme jeho chování tak jak je.
5. Které role k tomu budou mít přístup? Service mode?
6. Může při akci otevření dojít k otevření jiné aplikace, tedy Funsel?

## Odhad pracnosti FE (AI)

- UI sekce „Související žádosti“ (layout + rendering seznamu): **0.5–1 MD**
- Napojení na REL1307 + mapování + stavy (loading/empty/error): **0.5–1 MD**
- Akce „Přejít na detail žádosti“ + invalidace cache + reload detailu: **1–2 MD**
- Testy (unit/integration) + základní regrese: **0.5–1 MD**

### Celkem

**2.5–5 MD**

### Realistický plán

- MVP: **~3 MD**
- Včetně stabilizace edge casů (cache/navigace/role): **4–5 MD**

## TO DO

1. Seznámi se s chováním tlačítka "Zpět". Má to svojí netriviální logiku. Bude s tím asi zmatek. Dost se to řešilo.
   Připravit na to dokument v KB.
2. Seznámit se s chováním primární a sekundární žádosti. Připravit na to dokument v KB.
