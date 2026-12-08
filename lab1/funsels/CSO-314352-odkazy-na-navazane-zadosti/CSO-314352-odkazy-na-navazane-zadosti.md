---
datum: 2026-12-08
author: Filip Ryjáček
application: funsels
---

# Odkazy na navázané žádosti (related loans) ze stránky Detail žádosti

## Termíny

Anglický název: related applications
"application" je totéž co česky "žádost o úvěrový produkt".

Pravidla

1. Doptej se na nejasné body
2. Neimplementuj hned, ale nejprve napiš co, proč a jak hodláš implementovat.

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

## Implementace

### Vstupy

- Cesta k repository: /Users/cen56954/dev/G784QPN/george-web
- Tento dokument je nazýván jako "specifikace"
- Cesty jsou relativní vzhledem k repository (může být uvedena značka "<repo>", ale nemusí)
- funsel/shared/features/src/lib/case-banker-detail/components/overview/BankerDetailOverviewComponent.tsx
- Kde je projekt implementace: ~/dev/G784QPN/george-web/packages/csas-funsel/shared/features/src/lib/case-banker-detail
- Komponenta, kde se bude rozšiřovat UI: /Users/cen56954/dev/G784QPN/george-web/packages/csas-funsel/shared/features/src/lib/case-banker-detail/components/overview/BankerDetailOverviewComponent.tsx
- Souhrná stránka používá prefix BankerDetail
- Název nové sekce: BankerDetalRelatedApplications
- Existující komponenta jako příklad implementace: packages/csas-funsel/shared/features/src/lib/case-banker-detail/components/overview/insurance/BankerDetailInsuranceComponent.tsx

### 1. Data

První fází implementace bude napojení na Data a kostra UI.

Implementace bude rozšíření stránky "" o další sekci a čtení dat jedné služby REST API z projektu Unsel API.

#### Data

Zdrojem dat je REL1307 - Načtení souvisejících žádostí: [Loans_REST\_\_REL1307_Nacteni_souvisejicich_zadosti.md](Loans_REST__REL1307_Nacteni_souvisejicich_zadosti.md)
Originál: https://csas.atlassian.net/wiki/spaces/UL/pages/17008770/Loans_REST__REL1307_Nacteni_souvisejicich_zadosti?xpis=eyJicmlkZ2UiOiJxdWlja0ZpbmQiLCJpZCI6IjE3OTY3MzUzODA0NjgiLCJzb3VyY2UiOiJjb25mbHVlbmNlIn0%3D

Data je třeba načíst před otevřením stránky, protože tím se rozhodne jestli sekce "Související žádosti" bude vůbec zobrazena.

Problém: služba ještě není připravená. Nemáme yaml a tedy ani vygenerovaníé proxy služby. Dočasně do packages/csas-funsel/shared/data-access/src/lib/services/application/LoansV1ApplicationSupportService.ts přidat nové createQuery(), datové typy definovat na místě a přidate falešná data s jednou žádostí (application).

### 2. UI

UI je prozatím k dispozici zde: lab1/Funsels/CSO-314352-odkazy-na-navazane-zadosti/CSO-314352-odkazy-na-navazane-zadosti - UI snippet.png
