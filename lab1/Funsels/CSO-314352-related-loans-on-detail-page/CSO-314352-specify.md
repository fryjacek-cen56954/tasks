---
datum: 2026-12-08
author: Filip Ryjáček
application: funsels
---

# Odkazy na navázané žádosti (related loans) ze stránky Detail žádosti

## Termíny

Anglický název: related applications
"application" je totéž co česky "žádost o úvěrový produkt".

## Pravidla

1. Doptej se na nejasné body
2. Neimplementuj hned, ale nejprve napiš co, proč a jak hodláš implementovat.
3. Načti si složku /Users/cen56954/dev/funsel-fe-ai-toolkit. Tam jsou custom agenti, skills, instrukce. Těmi se řiď.
4. Načti si složku /Users/cen56954/dev/G784QPN/george-web/apps/manual/docs. Tam je dokumentace k projektu george-web.
5. pravidla pro tvorbu kódu jsou v /Users/cen56954/dev/G784QPN/george-web/apps/manual/docs/guidelines/coding-rules.
6. Použij LLM model GPT-6.1 Sol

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

Implementace v React. Použij jako vzor skill a instrukce pro agenta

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
- Komponenta neřeší přístup rolí. Přístup mají všichni.
- Komentáře v kódu puze anglicky.
- Komentáře v kódu jen tam, kde je logika složitější.

### 1. Data

První fází implementace bude napojení na Data a kostra UI.

Implementace bude rozšíření stránky "" o další sekci a čtení dat jedné služby REST API z projektu Unsel API.

#### Unsel API REL1307

Zdrojem dat je REL1307 - Načtení souvisejících žádostí: [Loans_REST\_\_REL1307_Nacteni_souvisejicich_zadosti.md](Loans_REST__REL1307_Nacteni_souvisejicich_zadosti.md)
Originál: https://csas.atlassian.net/wiki/spaces/UL/pages/17008770/Loans_REST__REL1307_Nacteni_souvisejicich_zadosti?xpis=eyJicmlkZ2UiOiJxdWlja0ZpbmQiLCJpZCI6IjE3OTY3MzUzODA0NjgiLCJzb3VyY2UiOiJjb25mbHVlbmNlIn0%3D

Služba vrací pole objektů typu Application: packages/api-client/csas-unsel-loans-v1/src/lib/models/Application.ts
Unikátní identifikátor žádosti je v "id" a odpovídá "caseId".

Data je třeba načíst při otevření stránky.

Pokud služba varí null nebo prázdné pole, považuje se to jako situace že nemáme navázané žádosti.

Datová knihovna je @luna, a to je modifikovaný TanstackQuery - viz dokumentace v /Users/cen56954/dev/G784QPN/george-web/apps/manual/docs/luna/api

Rozhraní služby je v packages/api-client/csas-unsel-loans-v1/src/csas-unsel-loans-v1.yaml jako "/my/applications/{caseId}/relatedapplications".
Proxy vygenerovaná IBO je v /Users/cen56954/dev/G784QPN/george-web/packages/api-client/csas-unsel-loans-v1/src/lib/services/ApplicationSupportService.ts jako getMyApplicationsRelatedapplications()

#### Luna query a hook

Připrav do packages/csas-funsel/shared/data-access/src/lib/services/application/LoansV1ApplicationSupportService.ts nové createQuery() s getMyApplicationsRelatedapplications().
Parametr volání je: { caseId }.
Nazvi useGetRelatedApplicationsQuery.
Exportuj v nejbližším nadřazeném index.ts

Nový hook useGetRelatedApplications:

- struktura po vzoru useGetDetailApplicationInsurance s parametrem throwOnError.
- umísti do stejného adresáře jako novou komponentu BankerDetailRelatedApplications
- poskytuje vlastnosti: data, loading, error, refetch
- hook načte caseId pomocí hooku useCase()
- useCase se importuje jako: import { getCase } from '@shared/csas-funsel-shared/data-access';
- vracej "data" právě tak jak je vrací Luna query - nevybírej vlastnosti a netransformuj.
- v JSDoc uváděj také cacheDuration - pokud je nastavena.
- v JSDoc uváděj @returns.
- testy pro hook přidávaj až po vyzvání.
- nepřeváděj "isPending" na "loading". Používej "isPending".
- vracej celý typ z luna query - nedělej vlastní podtyp pro podmnožinu vlastností.

Při návratu na komponent znovu načíst data. Seznam navázených žádostí se mohl změnit. cache duration je 0 - tedy necachovat (ověř v dokumentaci luna api).

### 2. UI

UI je prozatím k dispozici zde: lab1/Funsels/CSO-314352-odkazy-na-navazane-zadosti/CSO-314352-odkazy-na-navazane-zadosti - UI snippet.png

Rodičovská komponenta: BankerDetailOverviewComponent.tsx.

#### Načítání dat:

Pokud data nejsou a nedošlo k chybě a dotaz neprobíhá, tak sekci nezobrazujeme -> tedy vracíme null.

Pokud došlo k chybě, tak zobrazit skeleton: <SectionLoadingErrorComponent> a předat mu funkci "refetch".

Pokud dotaz probíhá (isPending), tak zobrazit skeleton, jako v BankerDetailInsuranceComponent. Nezobrazovat ale nadpis a vůbec celoou tu sekci. Zobrazit pouze jenom skeleton.

Komponentu umístit jako poslední, za BankerDetailDealsComponent.
Styly nedávej do odděleného souboru.

Nepřidávej atributy "data-cy" do elementů jsx, ale jen na vyžádání.

V komponentě BankerDetailRelatedApplications procházej pole data.relatedApplications a renderuj novou dceřinou komponentu BankerDetailRelatedApplication. Předávaj jí celý objekt Application.
Tlačítko s akcí připrav, ale akci ne. Bude doplněno později. Tlačítko vypadá jako odkaz (link).

unit testy pro komponenty dělej až po vyzvání.

#### i18n

Texty v češtině dávej do /Users/cen56954/dev/G784QPN/george-web/apps/csas-funsel/public/locales/cs/common.cs.json
Do "app.bankerDetail" přidej sekci "relatedApplicationsSection".

### 3. Chování

Komponenta nemá vstupní data, protože caseId si vezme hook z jiného hooku getCase().

#### 3.1. Otevření navázané žádosti

Parametr: REL1307 vrací "id" a to použít jako identifikátor nově otevírané žádosti.
Neošetřujeme chybový stav, proto nespecifikuju opakování otevření.
Při kliknutí zamezit opakovanému kliknutí. Možná zobrazit spinner.

Vyčistit data uložená v aplikaci (cache v api, v prohlížeči, slice atd). Je to jako nové otevření aplikace. Zkus najít precendent v /Users/cen56954/dev/G784QPN/george-web/apps/csas-funsel.

Varianta pro POC: otevřeme stejnou stránku s jiným caseId. Použijeme hook useProductNavigate() a z něj funkci productNavigate('case-banker-detail').
Hook importuj: import { useProductNavigate } from '@csas-funsel/shared/features';

### 4. Kompozice

Nová komponenta BankerDetailRelatedApplications:

- je součástí nadřezené BankerDetailOverviewComponent
- Je oddělena komponentou Separator a ta je uvnitř komponenty.
- nemá na vstupu žádná data

Zdrojem dat pro komponentu je hook useGetRelatedApplications:

- je to jediný zdroj dat
