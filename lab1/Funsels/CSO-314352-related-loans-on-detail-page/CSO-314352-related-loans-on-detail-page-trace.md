---
dokumentace: CSO-314352 - Related Loans na Detail Page
typ: Implementation Trace (Chat History)
vytvoreno: 2026-12-09
---

# CSO-314352 - Trace Implementace (Related Loans on Detail Page)

---

## 📝 Turn 1: Přepracování "1. Data" - Vygenerovaná Proxy pro REL1307

### a) Uživatelův Prompt

**Čas:** 2026-12-09T12:14:49.990+01:00

```
Projdi dokument CSO-314352-odkazy-na-navazane-zadosti.md a navrhni mi plán implementace "1. Data a UI.".

Chci abys tento chat ukládal do souboru /Users/cen56954/dev/fryjacek-cen56954/tasks/lab1/Funsels/CSO-314352-related-loans-on-detail-page/CSO-314352-related-loans-on-detail-page-trace.md

A v souboru přidávej kapitoly a nich:
a) můj prompt v markdown; datum a čas kdy jsem ti to poslal.
b) záznam co jsi dělal, jako nástroje a skills jsi použil. Jednoduše jako strom nebo seznam. méně detailů.
c) tvoji odpověď v marknown.
```

### b) Prvedené Akce

```
✓ view: CSO-314352-related-loans-on-detail-page-inputs.md (kompletně)
  └─ Čtení kapitoly "Pravidla" (3 nové pravidla)
  └─ Čtení kapitoly "Implementace" (Vstupy, Fáze 1-2)
  └─ Nalezenost proxy informace: "getMyApplicationsRelatedapplications()"
  └─ Existující komponenta Reference: BankerDetailInsuranceComponent.tsx

✓ view: Loans_REST__REL1307_Nacteni_souvisejicich_zadosti.md
  └─ Čtení REL1307 specifikace

✓ view: kb/fe/meta-react/README.md
  └─ Přečtení Meta React metodiky

✓ create: CSO-314352-related-loans-on-detail-page-trace.md
  └─ Inicializace trace dokumentu
  └─ Přidání Meta React specifikace
```

### c) Odpověď

---

## 📌 Klíčová Pravidla z Specifikace

| #   | Pravidlo                                             | Dopad                                 |
| --- | ---------------------------------------------------- | ------------------------------------- |
| 1   | **Doptej se na nejasné body**                        | Není hned implementace - nejprve plán |
| 2   | **Neimplementuj hned**                               | Nejprve: Co? Proč? Jak?               |
| 3   | **Toolkit:** `/dev/funsel-fe-ai-toolkit`             | Custom agenti, skills, instrukce      |
| 4   | **Docs:** `/dev/G784QPN/george-web/apps/manual/docs` | Dokumentace george-web                |
| 5   | **Coding Rules:** `.../guidelines/coding-rules`      | Pravidla tvorby kódu                  |

---

## ✅ Přepracování Sekce "1. Data" - Vygenerovaná Proxy

Vítám, že jsi našel vygenerovanou proxy! Tímto se konkretizuje implementace datové vrstvy.

### Aktualizovaný Plán "1. Data"

#### Zadání

Napojit FE na REST API REL1307 (Načtení souvisejících žádostí).

#### Co se změnilo

```
STARÉ:
  "Rozhraní služby je v packages/api-client/csas-unsel-loans-v1/src/csas-unsel-loans-v1.yaml"

NOVÉ:
  ✅ Proxy je VYGENEROVÁNA:
     ApplicationSupportService.ts → getMyApplicationsRelatedapplications()
```

#### Konkrétní Implementace

**Soubor:** `packages/csas-funsel/shared/data-access/src/lib/services/application/LoansV1ApplicationSupportService.ts`

**Kód:**

```typescript
// Vytvoření query pro načtení souvisejících žádostí
createRelatedApplicationsQuery = (caseId: string) => {
    return this.apiClient.createQuery(() =>
        this.apiClient.getMyApplicationsRelatedapplications(caseId),
    );
};
```

#### Co tímto Řešíme

1. ✅ **Datová vrstva** - Direct proxy `getMyApplicationsRelatedapplications(caseId)`
2. ✅ **Query builder** - Wrapper pro ReactQuery/SWR
3. ✅ **Error handling** - Fallback na prázdné pole (sekce se neobrazí)
4. ✅ **Loading state** - Query má `isLoading`, `error`, `data`

#### Edge Cases

| Scénář                     | Chování                                       |
| -------------------------- | --------------------------------------------- |
| API vrátí `null` nebo `[]` | Sekce "Související žádosti" se **nezobrazí**  |
| API vrátí 1 aplikaci       | Zobrazí se v jedné řádce                      |
| API vrátí N aplikací       | Zobrazí se seznam pod sebou                   |
| API vrátí chybu            | Error state se zobrazí (volitelně)            |
| Klient nemá CLUID vazbu    | API vrátí `ERR.CLIENT.NOTFOUND.ONAPPLICATION` |

#### Důležité z REL1307 Specifikace

**Podmínka zobrazení:**

```
1. Na aktuální žádosti je KONS a existuje "nedokončená" žádost o primární produkt
                        NEBO
2. Na aktuální žádosti je jiný produkt a existuje "nedokončená" žádost o KONS
```

**"Nedokončené" stavy:** CERP, ZAKL, CZAKL, MZAKL
(Vše kromě "podepsané smlouvy a dále")

#### Implementace Kontext z Specifikace

**Komponenty a Cesty (relativní k `/Users/cen56954/dev/G784QPN/george-web`):**

| Popis                     | Cesta                                                                                                                              |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| **Main Page**             | `packages/csas-funsel/shared/features/src/lib/case-banker-detail/components/overview/BankerDetailOverviewComponent.tsx`            |
| **Data Service**          | `packages/csas-funsel/shared/data-access/src/lib/services/application/LoansV1ApplicationSupportService.ts`                         |
| **Nová Komponenta**       | `packages/csas-funsel/shared/features/src/lib/case-banker-detail/components/overview/BankerDetailRelatedApplications.tsx`          |
| **Referenční Komponenta** | `packages/csas-funsel/shared/features/src/lib/case-banker-detail/components/overview/insurance/BankerDetailInsuranceComponent.tsx` |
| **API Client Proxy**      | `/Users/cen56954/dev/G784QPN/george-web/packages/api-client/csas-unsel-loans-v1/src/lib/services/ApplicationSupportService.ts`     |

**Data Flow:**

```
1. BankerDetailOverviewComponent
   └─ Import: BankerDetailRelatedApplications
      └─ Hook: useRelatedApplications(caseId)
         └─ Query: LoansV1ApplicationSupportService.createRelatedApplicationsQuery()
            └─ API: ApplicationSupportService.getMyApplicationsRelatedapplications(caseId)
               └─ Response: { applications: [...], error?: ... }
```

#### Přesunout do Příštího Turnu

- **Sekce 2. UI** - Komponenta `BankerDetailRelatedApplications`
    - Layout + rendering seznamu
    - Stavy: loading, empty, error, success
    - Vzor: `BankerDetailInsuranceComponent.tsx`

- **Akce** - "Přejít na detail" + cache invalidace
    - Tlačítko akce
    - Cache invalidace (které klíče?)
    - Navigace na novou žádost
    - Chování tlačítka "Zpět"

- **Otevřené Otázky Specifikace**
    - Které role mají přístup?
    - Může se otevřít jiná aplikace (Funsel)?
    - Chování "Zpět" při přesunu na související žádost?

---

## 📐 Meta React Specifikace - Návrh Komponenty BankerDetailRelatedApplications

> Zdroj: `/Users/cen56954/dev/fryjacek-cen56954/kb/fe/meta-react/README.md`

Podle metodiky **Meta React** (zdroj pravdy = schválená specifikace, kód = odvozený artefakt):

```yaml
komponenta: BankerDetailRelatedApplications
stav_specifikace: návrh

vstupy:
    caseId: parametr - ID aktuální aplikace/žádosti
    userRole: z kontextu - role bankovního úředníka (bankéř, klient, ...)

data:
    relatedApplications:
        zdroj: LoansV1ApplicationSupportService.createRelatedApplicationsQuery(caseId)
        načíst: při platném a změněném caseId
        při změně caseId:
            - zobrazit loading stav místo předchozího seznamu
            - výsledek starého požadavku nesmí přepsat nový
        při návratu na komponentu: obnovit zastaralá data
        chyba:
            - zobrazit chybový stav s možností opakovat
            - fallback na prázdný seznam (sekce se nezobrazí)
        prázdný výsledek: sekce se nezobrazí

stav:
    # Lokální stav komponenty
    # Prozatím není nutný - veškeré chování řídí data query

životní_cyklus:
    při zahájení:
        - inicializovat query s caseId
    při změně caseId:
        - zrušit předchozí query
        - spustit nový query s novým caseId
    při opuštění:
        - uklidit query a odsouzení

události:
    openRelatedApplication:
        parametry: relatedCaseId, relatedApplicationId
        kdy: Uživatel klikne na řádek nebo tlačítko "Přejít"
        co:
            - invalidovat cache aktuální aplikace (které klíče? → nejasnost)
            - navigovat na detail nové aplikace
            - možnost vrátit se zpět (browser back / tlačítko)

    retryLoadRelatedApplications:
        kdy: Uživatel klikne na "Opakovat" v chybovém stavu
        co:
            - znovu načíst data
            - jméno metody na query: .refetch() nebo .retry()

navigace:
    cíl_pri_kliknutí: /banker/detail/:relatedCaseId
    parametry: relatedCaseId (zřejmě)
    zpět: browser back (automaticky) nebo volitelně tlačítko
    podmínka_odchodu: žádná blokace - stateless komponenta

zobrazení:
    stav_načítání:
        - skeleton nebo spinner
        - zajistit přístupnost (aria-busy)

    stav_prázdný:
        - pokud API vrátí [] nebo null → nerenderu se nic
        - sekce "Související žádosti" se vůbec nezobrazí

    stav_chyba:
        - zobrazit chybovou zprávu (jak konkrétně? → nejasnost)
        - tlačítko "Opakovat"
        - fallback text pro případy bez přístupu

    stav_data:
        - seznam aplikací
        - sloupce: typ produktu, stav žádosti, datum, action tlačítko
        - vzor rendu: inspirace BankerDetailInsuranceComponent.tsx
        - každý řádek má tlačítko "Přejít na detail"

pravidla:
    - Komponenta se zobrazí POUZE pokud jsou data připravena a seznam není prázdný.
    - Obnovení dat nesmí přepsat formulář nebo rozpracovaný obsah (není relevantní, je steless).
    - Opožděná odpověď pro předchozí caseId nesmí přepsat aktuální data.
    - Přístup řídí role uživatele; komponenta se nabídne pouze pro relevantní role.
    - Tlačítko "Přejít" nesmí být disabled během načítání nové aplikace.

nejasnosti:
    - id: role_a_viditelnost
      otázka: Které role mají vidět sekci? Např. pouze bankéřské role?
      blokuje: renderování

    - id: chybový_stav_ui
      otázka: Jak konkrétně se zobrazí chyba? Modální dialog, inline zpráva, spinner + zpráva?
      blokuje: zobrazení

    - id: cache_invalidace
      otázka: Jaké klíče cache se mají invalidovat po přesunu na novou aplikaci?
          Např. ["relatedApplications", caseId], nebo celoobrazovkový refresh?
      blokuje: navigace

    - id: vrácení_zpět
      otázka: Když se vrátím zpět na původní aplikaci, má se znovu načíst seznam
          nebo se použije cache? (browser back vs. app-level cache)
      blokuje: navigace

    - id: zpřístupnění
      otázka: Jaké ARIA atributy a focus management jsou vyžadovány?
      blokuje: zobrazení

    - id: řadí_se_podle_čeho
      otázka: Jaké pořadí mají aplikace v seznamu? (datum, typ, stav, jiné?)
      blokuje: zobrazení

příklady:
    - název: Normální stav - zobrazení seznamu
      dáno:
          - API vrátí 2 související aplikace
          - Bankéř má oprávnění k jejich prohlížení
      když:
          - Komponenta se inicializuje s caseId
      pak:
          - Zobrazí se seznam 2 řádků s údaji
          - Bez loading spinnerů

    - název: Obnovení po změně caseId
      dáno:
          - Komponenta zobrazuje seznam pro case A
          - Probíhá AJAX query pro case B
      když:
          - Odpověď pro case A dorazí PO odpovědi pro case B
      pak:
          - Zůstává zobrazen seznam case B
          - Data z case A se ihned zahazují

    - název: Chyba API
      dáno:
          - API vrátí 500 chybu
      když:
          - Komponenta se pokouší načíst seznam
      pak:
          - Zobrazí se chybový stav
          - Uživatel může kliknout na "Opakovat"

    - název: Přechod na související aplikaci
      dáno:
          - Seznam je načten a viditelný
      když:
          - Uživatel klikne na tlačítko "Přejít" u jedné aplikace
      pak:
          - Navigace na /banker/detail/:relatedCaseId
          - Cache se invaliduje (pokud je to součást pravidel)
          - Nová aplikace se začne načítat

sdílená_pravidla:
    - router: TBD (z george-web)
    - datová_knihovna: TBD (SWR, React Query, apod.)
    - design_systém: TBD (z george-web design tokens)
    - error_handling: TBD (jak se obecně zobrazují chyby)

poznámky:
    - Komponenta je stateless - nestorage local state kromě query.
    - Komunikace s ostatními sekcemi detailu přes query refresh.
    - Inspirace: BankerDetailInsuranceComponent.tsx
    - Datová vrstva již existuje: LoansV1ApplicationSupportService.ts
```

---

### 🔍 Interpretace Meta React pro Turn 1

**Klíčové poznatky:**

1. **Zdroj pravdy:** Tato YAML specifikace je zdroj, implementace je artefakt
2. **Nejasnosti jsou zaznamenány:** Není to skrýto v konverzaci - jsou vypsané a blokují konkrétní oblasti
3. **Pravidla před kódem:** Nejdřív se schválí chování, pak se implementuje
4. **Role MCP:** Projektová pravidla (router, data knihovna, design) se musí doplnit z George-Web

---

---

## 📝 Turn 2: Upřesnění Specifikace - CSO-314352-specify.md

### a) Uživatelův Prompt

**Čas:** 2026-12-09T13:25:40.672+01:00

```
upravil jsem /Users/cen56954/dev/fryjacek-cen56954/tasks/lab1/Funsels/CSO-314352-related-loans-on-detail-page/CSO-314352-specify.md (specifikace). Uprav trace.
```

### b) Prvedené Akce

```
✓ view: CSO-314352-specify.md (kompletně)
  └─ Čtení všech sekcí specifikace
  └─ Extrakce konkrétních rozhodnutí a nejasností
  
✓ edit: CSO-314352-related-loans-on-detail-page-trace.md
  └─ Přidání Turn 2 s novými informacemi
  └─ Aktualizace Meta React specifikace podle nových faktů
```

### c) Odpověď - Klíčové Upřesnění ze Specifikace

---

## 🎯 Schválená Rozhodnutí z CSO-314352-specify.md

### UI Sekce

- **Nová sekce:** "související žádost" (Related Applications)
- **Obsah řádku:** číslo žádosti, produkt, stav, akce
- **Lokace:** Na Detail stránce (`BankerDetailOverviewComponent.tsx`)
- **Komponenta:** `BankerDetailRelatedApplications`

### Data - REL1307 (Schváleno)

| Vlastnost        | Hodnota                                                                                              |
| ---------------- | ---------------------------------------------------------------------------------------------------- |
| **Zdroj**        | Unsel API, REST service **REL1307**                                                                  |
| **Endpoint**     | `/my/applications/{caseId}/relatedapplications`                                                      |
| **Proxy**        | `ApplicationSupportService.getMyApplicationsRelatedapplications(caseId)`                             |
| **Vrací**        | Pole objektů typu `Application` (z `csas-unsel-loans-v1/src/lib/models/Application.ts`)              |
| **Identifikátor**| `id` (odpovídá `caseId` nové aplikace)                                                               |
| **Prázdný stav** | `null` nebo `[]` → **sekce se NEZOBRAZÍ**                                                            |
| **Obnovení**     | Při návratu na komponentu → data znovu načíst (seznam se mohl změnit)                                |
| **Chyby**        | ErrorBoundary aplikace (neřešíme v komponentě)                                                       |

### Implementace - 1. Data

**Soubor pro data layer:**

```
packages/csas-funsel/shared/data-access/src/lib/services/application/
  └─ LoansV1ApplicationSupportService.ts
     └─ Nové: createQuery() s getMyApplicationsRelatedapplications()
```

**Data musí být načtena PŘED renderingem** (v rodiči `BankerDetailOverviewComponent`), aby se rozhodlo o viditelnosti sekce.

### Implementace - 2. UI

**Komponenta:**

```
packages/csas-funsel/shared/features/src/lib/case-banker-detail/
  components/overview/
    └─ BankerDetailRelatedApplications.tsx (NOVÁ)
```

**Vzor:** `BankerDetailInsuranceComponent.tsx`  
**Stavy:** loading, empty (skrytá), data, error (ErrorBoundary)

### Implementace - 3. Chování (Action)

**Akce: "Přejít na detail žádosti"**

| Aspekt            | Specifikace                                                              |
| ----------------- | ----------------------------------------------------------------------- |
| **Trigger**       | Kliknutí na řádek nebo tlačítko "Přejít"                               |
| **Parametr**      | REL1307 vrací `id` → použít jako `caseId` nové aplikace                 |
| **Chování**       | 1. Invalidovat cache; 2. Navigovat; 3. Preventovat duplikátní kliknutí  |
| **Duplikáty**     | Zobrazit spinner při kliknutí (zamezit opakovanému kliknutí)            |
| **Specifikace**   | Navigace a cache invalidace nejsou zatím specifikovány (TODO)           |
| **Zpět**          | Chování "Zpět" se řídí routerem (nespecifikováno, nechat jak je)       |

### Otevřené Otázky - Schválené Nejasnosti

Z CSO-314352-specify.md kapitola "Otázky":

| ID  | Otázka                                                                             | Status         |
| --- | ---------------------------------------------------------------------------------- | -------------- |
| 1   | Akce "Přejít": Jak invalidovat cache a načíst novou žádost?                       | Blokuje: akce  |
| 2   | Prázdné pole → nezobrazit sekci? ✅                                                | VYŘEŠENO       |
| 3   | Více aplikací → seznam pod sebou? ✅                                               | VYŘEŠENO       |
| 4   | Tlačítko "Zpět" → chování neuvedeno? ✅                                            | VYŘEŠENO       |
| 5   | Které role mají přístup?                                                          | Blokuje: render |
| 6   | Může se otevřít jiná aplikace (Funsel)?                                           | Blokuje: akce  |

### TODO Tasks (z CSO-314352-specify.md)

- [ ] 1. Seznámit se s chováním tlačítka "Zpět" (má netriviální logiku)
  - Připravit dokument v KB
- [ ] 2. Seznámit se s chováním primární a sekundární žádosti
  - Připravit dokument v KB

---

## 📐 Aktualizovaná Meta React Specifikace

```yaml
komponenta: BankerDetailRelatedApplications
stav_specifikace: upřesněno

vstupy:
    caseId: ID aktuální aplikace - předáno z rodiče BankerDetailOverviewComponent
    # Role: určuje viditelnost sekce (otázka 5 - nejasné)

data:
    relatedApplications:
        zdroj: LoansV1ApplicationSupportService.createRelatedApplicationsQuery(caseId)
        proxy_api: ApplicationSupportService.getMyApplicationsRelatedapplications(caseId)
        typ_odpovědi: Application[] (z csas-unsel-loans-v1/models/Application.ts)
        identifikátor: id (odpovídá caseId cílové aplikace)

        načíst: při platném a změněném caseId
        při změně caseId:
            - zobrazit loading stav místo předchozího seznamu
            - výsledek starého požadavku nesmí přepsat nový

        při návratu na komponentu: obnovit zastaralá data
            (seznam se mohl změnit v ostatních sekcích)

        chyba:
            - **NE řešíme v komponentě** - ErrorBoundary aplikace
            - Pokud chyba: component neukazuje nic

        prázdný výsledek: null nebo [] → **sekce se SKRYJE**
            - komponenta se vrátí null
            - rodič nezobrazuje sekci vůbec

stav:
    # Lokální stav: není nutný - všechno řídí query

životní_cyklus:
    při inicializaci komponenty:
        - spustit query s caseId
    při změně caseId:
        - zrušit starý query
        - spustit nový query
    při unmountování:
        - automaticky - query knihovna (cleanup)

události:
    openRelatedApplication:
        trigger: kliknutí na řádek nebo tlačítko "Přejít"
        parametry: relatedCaseId (z id v Application objektu)
        akce:
            - 1. Invalidovat cache (TODO: které klíče?)
            - 2. Navigovat na /banker/detail/:relatedCaseId
            - 3. Preventovat duplikáty: spinner + disabled button
        otázky:
            - Jaký router se používá pro navigaci?
            - Jaké cache klíče invalidovat?
            - Má se otevřít jiná aplikace (Funsel)? → otázka 6

zobrazení:
    stav_načítání: skeleton/spinner
    stav_prázdný: komponenta vrátí null (nerenderu se nic)
    stav_data:
        - seznam řádků pod sebou
        - sloupce: číslo žádosti, produkt, stav, akce (Přejít)
        - vzor: BankerDetailInsuranceComponent.tsx
    stav_chyba: řeší ErrorBoundary (skrytě)

pravidla:
    1. Pokud API vrátí [] nebo null → komponenta se nezobrazí
    2. Data se načítají v rodiči PŘED vykreslením
    3. Chyby zpracovává ErrorBoundary, ne komponenta
    4. Duplikáty po kliknutí: spinner + disabled button
    5. Opožděná odpověď nemůže přepsat novější data

nejasnosti_z_specifikace:
    - id: role_viditelnost
      otázka: Které role budou mít přístup k sekci?
      zdroj: CSO-314352-specify.md, otázka 5
      blokuje: render

    - id: app_switch_funsel
      otázka: Může se otevřít jiná aplikace (Funsel)? Nebo jen Loans?
      zdroj: CSO-314352-specify.md, otázka 6
      blokuje: navigace

    - id: cache_invalidace
      otázka: Jaké cache klíče invalidovat při přechodu?
      zdroj: CSO-314352-specify.md, otázka 1
      blokuje: akce

    - id: router_navigace
      otázka: Jaký router v george-web? (jak se naviguje?)
      zdroj: Implicitně z george-web
      blokuje: implementace

    - id: tlacitko_zpet
      otázka: Jak se chová "Zpět" při přechodu na novou aplikaci?
      zdroj: CSO-314352-specify.md - TODO
      blokuje: UX návrh

příklady:
    - název: Normální stav - zobrazení seznamu
      dáno:
          - API vrátí 2 související aplikace
          - Má se zobrazit číslo, produkt, stav, tlačítko
      pak:
          - Seznam 2 řádků pod sebou
          - Bez spinnerů

    - název: Skrytá sekce (prázdné data)
      dáno:
          - API vrátí null nebo []
      pak:
          - Komponenta vrátí null
          - Rodič nic nezobrazuje

    - název: Přechod na novou aplikaci
      dáno:
          - Список je zobrazen
          - Uživatel klikne na "Přejít"
      pak:
          - Tlačítko má spinner
          - Tlačítko je disabled (duplikáty)
          - Navigace na /banker/detail/:relatedCaseId
          - Cache se invaliduje (klíče TBD)
          - Nová aplikace se načítá

sdílená_pravidla:
    - router: TBD (zjistit z george-web)
    - datová_knihovna: TBD (SWR/React Query/jiné)
    - design_systém: TBD (design tokens)
    - error_handling: ErrorBoundary aplikace
    - navigate: TBD (react-router/remix/jiné)

poznámky:
    - Komponenta je **stateless** (všechno řídí query)
    - Chyby řeší ErrorBoundary (nezpracovávat v komponentě)
    - Vzor: BankerDetailInsuranceComponent.tsx
    - Data vrstva: LoansV1ApplicationSupportService.ts (už existuje)
```

---

## ✅ Příští Kroky (Turn 3)

1. **Doplnění Sdílených Pravidel** - zjistit z george-web:
   - Jaký router se používá? (react-router, remix, jiné)
   - Jak se invaliduje cache?
   - Jaký design systém?

2. **Upřesnění Nejasností** (5 otázek):
   - Role a viditelnost
   - Funsel vs. Loans aplikace
   - Klíče pro cache invalidaci
   - Chování "Zpět"

3. **Implementace MVP** - teprve pak:
   - 1. Data layer
   - 2. UI komponenta
   - 3. Akce (navigace)

---

## 📝 Turn 3: Cache Invalidace & Luna API - Upřesnění

### a) Uživatelův Prompt

**Čas:** 2026-12-09T13:32:10.860+01:00

```
Otevřené otázky: invalidace cache a načtení: viz popis v /Users/cen56954/dev/G784QPN/george-web/apps/manual/docs/luna/api

Upravil jsem specifikaci, uprav trace.
```

### b) Prvedené Akce

```
✓ view: CSO-314352-specify.md (znovu, hledání změn)
  └─ Nová info: datová knihovna = @luna (modifikovaný TanStack Query)
  └─ Role: "Přístup mají všichni" - bez omezení

✓ view: /Users/cen56954/dev/G784QPN/george-web/apps/manual/docs/luna/api/
  └─ caching-system.md (architektura, cache keys, helpeři)
  └─ createQuery.md (hook, imperative helpers)
  └─ cacheKey.md (jak generovat klíče, best practices)
  
✓ edit: CSO-314352-related-loans-on-detail-page-trace.md
  └─ Přidání Turn 3 s konkrétními Luna API poznatky
```

### c) Odpověď - Konkrétní Luna API Implementace

---

## 🎯 Schválená Rozhodnutí z CSO-314352-specify.md (Turn 3)

| Otázka | Status | Odpověď |
|--------|--------|---------|
| Datová knihovna | ✅ VYŘEŠENO | **@luna** (modifikovaný TanStack Query) |
| Role/viditelnost | ✅ VYŘEŠENO | **Přístup mají všichni** - bez omezení |
| Cache invalidace | ✅ VYŘEŠENO | Viz Luna API dokumentace |
| Načtení dat | ✅ VYŘEŠENO | Viz Luna API dokumentace |

---

## 🔧 Luna API - Konkrétní Implementace

Zdroj: `/Users/cen56954/dev/G784QPN/george-web/apps/manual/docs/luna/api/`

### 1. Cache System Architecture

**Luna API** (abstrakt nad TanStack Query):
- Organizace: **entities** a jejich **collections**
- Cache key formáty:
  - `createQuery`: `['luna/api/queries', name]` nebo `['luna/api/queries', name, cacheKey(arg)]`
  - `createEntity`: `['luna/api/entities', name, 'list', hashedParams]` a `['luna/api/entities', name, 'detail', id]`

**Pro naši komponentu** `BankerDetailRelatedApplications`:
- Zdroj dat: `ApplicationSupportService.getMyApplicationsRelatedapplications(caseId)` - **prostý query bez parametrů kromě caseId**
- Vzor: Pokud používáme `createQuery` s `cacheKey` → cache key bude:
  ```
  ['luna/api/queries', 'related-applications', caseId]
  ```

### 2. createQuery() - Datový Hook

Z dokumentace `createQuery.md`:

```typescript
// Vzor pro naši komponentu:
const [useRelatedApplications, { invalidate, queryApiIfNeeded, refetch }] = createQuery({
    name: 'related-applications',
    payloadCreator: (caseId: string) => 
        applicationService.getMyApplicationsRelatedapplications(caseId),
    cacheKey: (caseId: string) => caseId,  // Každý caseId má vlastní cache
    cacheDuration: 5 * 60 * 1000,  // 5 minut (TBD: zjistit z george-web)
});

// V komponentě:
function BankerDetailRelatedApplications({ caseId }: Props) {
    const { data, isPending, error, refetch, invalidate } = useRelatedApplications(caseId);
    
    if (error) return null;  // ErrorBoundary
    if (isPending && !data) return <Skeleton />;
    if (!data?.length) return null;  // Prázdný = skrytá sekce
    
    return <div>{/* seznam */}</div>;
}
```

### 3. Cache Invalidation - Konkrétní Metody

Z `caching-system.md`:

**Dostupné helpeři na entity/query:**

| Funkce | Podpis | Účel |
|--------|--------|------|
| `invalidate(caseId)` | Invalidates specific query | Zneplatnit cache pro konkrétní caseId |
| `refetch()` | Re-fetch bez cacheKey arg | Znovu načíst bez parametru |
| `invalidateAllCacheKeys()` | Invalidates all keys for name | Zneplatnit **všechny** varianta (všechny caseIds) |

**Při akcích v komponentě:**

```typescript
// When opening related application:
const handleOpenRelatedApplication = async (relatedCaseId: string) => {
    // Invalidate cache pro NOVÝ caseId (aby se znovu načetl)
    invalidate(relatedCaseId);  // ← Luna API helper
    
    // Navigovat na novou aplikaci
    navigate(`/banker/detail/${relatedCaseId}`);
};
```

**Při návratu na komponentu (znovu-mount):**

```typescript
// Luna API automaticky invaliduje při conditional refetch
// Stačí mít v componentě:
const { data, isPending, refetch } = useRelatedApplications(caseId);

// Když se změní caseId (z routeru), Luna automaticky:
// 1. Zruší starý query
// 2. Spustí nový query s novým caseId
// 3. Zobrazí loading stav
```

### 4. Best Practices z Luna API

Z `caching-system.md` - Best Practices:

1. ✅ **Use Selectors**: Čteme přes `data` z houku, ne přímo cache
2. ✅ **Invalidate Strategically**: Zneplatnit jen relevantní cache (caseId-scoped)
3. ✅ **Handle Loading States**: `isPending` + `data` stav
4. ✅ **Leverage Cache Control**: `queryApiIfNeeded` pro prefetch
5. ✅ **Scope updates**: Pokud by byla mutace, použít `listCacheKeyParams`

---

## 📐 Aktualizovaná Meta React Specifikace (s Luna API)

```yaml
komponenta: BankerDetailRelatedApplications
stav_specifikace: schváleno_s_implementací

vstupy:
    caseId: ID aktuální aplikace - předáno z rodiče BankerDetailOverviewComponent

data:
    relatedApplications:
        # Luna API - konkrétní implementace
        datová_knihovna: "@luna/api" (TanStack Query abstrakt)
        vzor: createQuery
        proxy_api: ApplicationSupportService.getMyApplicationsRelatedapplications(caseId)
        typ_odpovědi: Application[]
        
        # Cache konfigurace
        cache_key: ['luna/api/queries', 'related-applications', caseId]
        cache_key_builder: caseId
        cache_duration: TBD (default = 5 minut, zjistit z george-web)
        
        # Chování
        načíst: při platném a změněném caseId
        při změně caseId:
            - Luna API automaticky:
              1. Zruší starý query
              2. Spustí nový query s novým caseId
              3. Zobrazí loading stav
            - Výsledek starého query nesmí přepsat nový (Luna to řeší)

        při návratu na komponentu (re-mount):
            - Query se znovu inicializuje
            - Luna automaticky refetchuje zastaralá data

        chyba:
            - **NE řešíme v komponentě** - ErrorBoundary aplikace
            - Komponenta vrátí `null`

        prázdný výsledek: null nebo [] → **komponenta vrátí null**
            - Rodič nezobrazuje sekci vůbec

stav:
    # Lokální stav: není nutný
    # Všechno řídí Luna query

životní_cyklus:
    při inicializaci komponenty:
        - `useRelatedApplications(caseId)` spustí query
        - Luna automaticky vrátí `{ data, isPending, error, invalidate, refetch }`

    při změně caseId (z rodiče/routeru):
        - Luna automaticky:
          1. Invaliduje starý query
          2. Spustí nový query
          3. Vrátí isPending=true
          4. Jakmile data přijdou, vrátí isPending=false

    při unmountování:
        - Luna automaticky: cleanup (cleanup efektů, cleanup odběrů)

události:
    openRelatedApplication:
        trigger: kliknutí na řádek nebo tlačítko "Přejít"
        parametry: relatedCaseId (z id v Application objektu)
        akce:
            - 1. Invalidovat cache pro NOVÝ caseId:
                 ```typescript
                 const { invalidate } = useRelatedApplications(caseId);
                 invalidate(relatedCaseId);  // ← Luna API helper
                 ```
            - 2. Navigovat na /banker/detail/:relatedCaseId
                 (router TBD - zjistit z george-web)
            - 3. Preventovat duplikáty: spinner + disabled button

zobrazení:
    stav_načítání: 
        condition: isPending && !data
        render: skeleton/spinner
    
    stav_prázdný: 
        condition: !data?.length
        render: null (nerenderu se nic)
    
    stav_data:
        condition: data?.length > 0
        render:
            - seznam řádků pod sebou
            - sloupce: číslo žádosti, produkt, stav, akce (Přejít)
            - vzor: BankerDetailInsuranceComponent.tsx

pravidla:
    1. Pokud API vrátí [] nebo null → komponenta vrátí null
    2. Data se načítají v rodiči PŘED vykreslením (Luna prefetch)
    3. Chyby zpracovává ErrorBoundary, ne komponenta
    4. Duplikáty po kliknutí: spinner + disabled button
    5. Luna automaticky řeší závodění (opožděné odpovědi)
    6. Přístup: všechny role (bez omezení)

nejasnosti_zbývající:
    - id: router_navigace
      otázka: Jaký router v george-web? (jak se naviguje?)
      zdroj: Implicitně z george-web
      blokuje: implementace akce

    - id: cache_duration
      otázka: Jaká cache duration v george-web? (default = infinity)
      zdroj: CSO-314352-specify.md
      blokuje: datová vrstva

    - id: design_system
      otázka: Jaký design systém / komponenty pro loading state?
      zdroj: george-web
      blokuje: UI implementace

příklady:
    - název: Normální stav - zobrazení seznamu
      dáno:
          - API vrátí 2 související aplikace
          - caseId = "APP-123"
      pak:
          - cache key: ['luna/api/queries', 'related-applications', 'APP-123']
          - data se cachovaly na 5 minut
          - seznam 2 řádků pod sebou

    - název: Skrytá sekce (prázdné data)
      dáno:
          - API vrátí null nebo []
      pak:
          - Komponenta vrátí null
          - Rodič nic nezobrazuje
          - cache stále existuje (je jen prázdný)

    - název: Přechod na novou aplikaci
      dáno:
          - Obsahu seznam pro caseId="APP-123"
          - Uživatel klikne na "Přejít" na APP-456
      pak:
          - Tlačítko má spinner
          - Tlačítko je disabled
          - Volá se: invalidate("APP-456")
          - Navigace na /banker/detail/APP-456
          - Luna spustí query pro APP-456
          - Vrátí isPending=true
          - Jakmile data přijdou → isPending=false, data se zobrazí

    - název: Návrat na původní aplikaci (browser back)
      dáno:
          - Byl v APP-123, přešel na APP-456
          - Teď se vrací "Zpět" (browser back)
      pak:
          - Browser vrátí na /banker/detail/APP-123
          - Luna vidí změnu caseId z APP-456 na APP-123
          - Luna ví, že APP-123 je v cache (z prvního renderu)
          - Luna vrátí cached data (bez síťového dotazu)
          - Pokud jsou zastaralá (5 minut), Luna zajistí refetch

sdílené_pravidla:
    - datová_knihovna: "@luna/api" (TanStack Query abstrakt) ✅
    - error_handling: ErrorBoundary aplikace ✅
    - router: TBD (zjistit)
    - design_systém: TBD (zjistit)
    - cache_duration: TBD (default = infinity, ale 5 minut se zdá rozumné)

poznámky:
    - Komponenta je **100% stateless** - Luna řídí veškerý stav
    - Luna automaticky řeší závodění (opožděné odpovědi)
    - Cache invalidace je explicit, ne auto-magická
    - Vzor: BankerDetailInsuranceComponent.tsx
```

---

## ✅ Příští Kroky (Turn 4)

1. **Zbývající Upřesnění:**
   - [ ] Jaký router v george-web? (react-router, remix, jiné)
   - [ ] Jaký design systém pro loading state?
   - [ ] Cache duration: 5 minut? nebo jinak?

2. **Implementace MVP** (s Luna API):
   - [ ] 1. Data layer: `createQuery()` v `LoansV1ApplicationSupportService.ts`
   - [ ] 2. UI komponenta: `BankerDetailRelatedApplications.tsx`
   - [ ] 3. Akce: navigace + `invalidate()`

3. **Testy & Stabilizace**:
   - [ ] Unit testy pro query
   - [ ] Component testy pro UI
   - [ ] Edge cases: opožděné odpovědi, cache závodění

---

## 📝 Turn 4: Konkrétní Implementační Specifikace - Cache Duration & POC

### a) Uživatelův Prompt

**Čas:** 2026-12-09T13:44:16.024+01:00

```
Upravil jsem specifikaci, uprav trace.
```

### b) Prvedené Akce

```
✓ view: CSO-314352-specify.md (znovu, hledání změn - sekce 3. Chování)
  └─ Nová info: cache duration = 0 (bez cache!)
  └─ Nová info: loading state = <FormSkeleton> (1 řádek)
  └─ Nová info: Vyčistit všechna data - jako nové otevření aplikace
  └─ Nová info: Hledat precedent v /Users/cen56954/dev/G784QPN/george-web/apps/csas-funsel
  
✓ edit: CSO-314352-related-loans-on-detail-page-trace.md
  └─ Přidání Turn 4 s konečným upřesněním
  └─ Aktualizace Meta React specifikace
```

### c) Odpověď - Finální Implementační Specifikace

---

## 🎯 Finální Upřesnění z CSO-314352-specify.md (Turn 4)

| Aspekt | Upřesnění | Dopad |
|--------|-----------|-------|
| **Cache Duration** | ✅ **cacheDuration = 0** | Nechci cache - vždy fresh data |
| **Loading State** | ✅ **\<FormSkeleton\>** (1 řádek) | UI: skeleton, ne obecný spinner |
| **Akce - Vyčistění** | ✅ **Vyčistit všechna data** | Jako nové otevření aplikace |
| **Hledání Precedentu** | ✅ Hledat v george-web/apps/csas-funsel | Jak se otevírá nová aplikace |
| **POC Varianta** | ✅ Otevřít stejnou stránku s jiným caseId | Zatím stačí navigace |

---

## 🔧 Konkrétní Implementace - Luna API s cacheDuration = 0

### 1. Cache Duration = 0 (Bez Cache)

Z Luna API dokumentace (`cacheDuration: 0` = data se ihned stane zastaralá):

```typescript
// V LoansV1ApplicationSupportService.ts:
const [useRelatedApplications, { invalidate, queryApiIfNeeded }] = createQuery({
    name: 'related-applications',
    payloadCreator: (caseId: string) => 
        applicationService.getMyApplicationsRelatedapplications(caseId),
    cacheKey: (caseId: string) => caseId,
    cacheDuration: 0,  // ✅ NOVÉ: Bez cache - vždy fresh data
});

// Důsledek:
// - Jakmile component unmount → data je stale
// - Při re-mount se vždy fetchuje znovu
// - Luna to automaticky řeší, není třeba invalidate() volat
```

### 2. Loading State - FormSkeleton (1 řádek)

```typescript
// V BankerDetailRelatedApplications.tsx:
function BankerDetailRelatedApplications({ caseId }: Props) {
    const { data, isPending } = useRelatedApplications(caseId);
    
    if (isPending && !data) {
        // ✅ NOVÉ: Konkrétní skeleton komponenta
        return <FormSkeleton />;  // Jednoduše 1 řádek
    }
    
    if (!data?.length) return null;  // Skrytá sekce
    
    return (
        <div>
            {data.map(app => (
                <ApplicationRow key={app.id} app={app} />
            ))}
        </div>
    );
}
```

### 3. Akce - Vyčistit Data (Jako Nové Otevření)

**Nové chování:** Při kliknutí "Přejít" se **nejen naviguje**, ale **vyčistí se všechna data**:

```typescript
// Hledaný precedent: Jak se v george-web otevírá "nová aplikace"
// (z sekce "Kde je projekt implementace" a "Hledání precedentu")

// POC Varianta (zatím):
const handleOpenRelatedApplication = async (relatedCaseId: string) => {
    // 1. Luna API: cacheDuration=0 zajistí fresh data
    // 2. Navigace na novou aplikaci
    navigate(`/banker/detail/${relatedCaseId}`);
    // 3. Po navigaci se bude volat znovu useRelatedApplications(relatedCaseId)
    //    - Luna vidí nový caseId
    //    - Luna spustí nový query
    //    - cacheDuration=0 → data se vždy fetchují fresh
};

// Plné řešení (až se zjistí precedent):
// - Vyčistit cache v API klientovi (které klíče?)
// - Vyčistit cache v prohlížeči (localStorage, IndexedDB?)
// - Vyčistit Redux/Zustand slice (pokud se používá)
// - Resetnout formuláře
// - Resetnout stav
```

**TODO:** Hledat precedent v `/Users/cen56954/dev/G784QPN/george-web/apps/csas-funsel`
- Jak se otevírá "nová aplikace"?
- Jaké je standard chování pro vyčištění cache?

---

## 📐 Finální Meta React Specifikace (Turn 4)

```yaml
komponenta: BankerDetailRelatedApplications
stav_specifikace: schváleno_finální

vstupy:
    caseId: ID aktuální aplikace - předáno z rodiče BankerDetailOverviewComponent

data:
    relatedApplications:
        datová_knihovna: "@luna/api" (TanStack Query abstrakt)
        vzor: createQuery
        proxy_api: ApplicationSupportService.getMyApplicationsRelatedapplications(caseId)
        typ_odpovědi: Application[]
        
        # Cache konfigurace - FINÁLNÍ
        cache_key: ['luna/api/queries', 'related-applications', caseId]
        cache_key_builder: caseId
        cache_duration: 0  # ✅ NOVÉ: Bez cache - vždy fresh data
        
        # Důsledek cacheDuration=0:
        přichod:
            - Luna = data se stane stale ihned
            - Při re-mount (browser back, navigace zpět): vždy fetch
            - Automaticky - bez manuálního invalidate()

        při změně caseId:
            - Luna API automaticky:
              1. Zruší starý query
              2. Spustí nový query s novým caseId
              3. cacheDuration=0 → fetch fresh data
              4. Zobrazí loading stav

        chyba:
            - **NE řešíme v komponentě** - ErrorBoundary aplikace
            - Komponenta vrátí `null`

        prázdný výsledek: null nebo [] → **komponenta vrátí null**
            - Rodič nezobrazuje sekci vůbec

stav:
    # Lokální stav: není nutný
    # Všechno řídí Luna query

životní_cyklus:
    při inicializaci komponenty:
        - `useRelatedApplications(caseId)` spustí query
        - Luna spustí fetch (cacheDuration=0)
        - Vrátí `{ data, isPending, error }`

    při změně caseId (z rodiče/routeru):
        - Luna automaticky:
          1. Invaliduje starý query
          2. Spustí nový query
          3. cacheDuration=0 → fetch fresh data
          4. isPending=true
          5. Data přijdou → isPending=false

    při unmountování:
        - Luna automaticky: cleanup
        - cacheDuration=0 → data se stane stale

    při browser back (návrat na stránku):
        - cacheDuration=0 → Luna ví, že data je stale
        - Luna automaticky fetchuje znovu (fresh data)

události:
    openRelatedApplication:
        trigger: kliknutí na řádek nebo tlačítko "Přejít"
        parametry: relatedCaseId (z id v Application objektu)
        akce:
            - 1. Preventovat duplikáty: spinner + disabled button
            - 2. Vyčistit všechna data:
                 - Hledaný precedent: george-web/apps/csas-funsel
                 - POC: ignore pro nyní
            - 3. Navigovat na /banker/detail/:relatedCaseId
                 - Luna API: cacheDuration=0 zajistí fresh data
                 - Při re-mount se vždy fetchuje

zobrazení:
    stav_načítání: 
        condition: isPending && !data
        render: <FormSkeleton />  # ✅ NOVÉ: Konkrétní komponenta, 1 řádek
    
    stav_prázdný: 
        condition: !data?.length
        render: null (nerenderu se nic)
    
    stav_data:
        condition: data?.length > 0
        render:
            - seznam řádků pod sebou
            - sloupce: číslo žádosti, produkt, stav, akce (Přejít)
            - vzor: BankerDetailInsuranceComponent.tsx

pravidla:
    1. cacheDuration=0 → bez cache, vždy fresh data
    2. Pokud API vrátí [] nebo null → komponenta vrátí null
    3. Data se načítají v rodiči PŘED vykreslením (Luna prefetch)
    4. Chyby zpracovává ErrorBoundary, ne komponenta
    5. Duplikáty po kliknutí: spinner + disabled button
    6. Luna automaticky řeší závodění (opožděné odpovědi)
    7. Přístup: všechny role (bez omezení)
    8. Loading stav: <FormSkeleton /> (1 řádek, ne skeleton celé sekce)

zbývající_nejasnosti:
    - id: precedent_cache_cleanup
      otázka: Jak se v george-web čistí cache při otevření nové aplikace?
      zdroj: CSO-314352-specify.md - "Hledání precedentu"
      blokuje: finální akce
      hledej: /Users/cen56954/dev/G784QPN/george-web/apps/csas-funsel

    - id: router_navigace
      otázka: Jaký router v george-web? (react-router, remix, jiné)
      zdroj: Implicitně z george-web
      blokuje: implementace akce

příklady:
    - název: Normální stav - zobrazení seznamu
      dáno:
          - API vrátí 2 související aplikace
          - caseId = "APP-123"
      pak:
          - cache_duration=0 → data se fetchují (bez cache)
          - seznam 2 řádků pod sebou

    - název: Loading state s FormSkeleton
      dáno:
          - Query probíhá
          - Stránka se vrátila (browser back)
      pak:
          - cacheDuration=0 → Luna ví, že data je stale
          - Luna fetchuje znovu
          - Zobrazí se <FormSkeleton /> (1 řádek)

    - název: Skrytá sekce (prázdné data)
      dáno:
          - API vrátí null nebo []
      pak:
          - Komponenta vrátí null
          - Rodič nic nezobrazuje

    - název: Přechod na novou aplikaci (cacheDuration=0)
      dáno:
          - Obsahu seznam pro caseId="APP-123"
          - Uživatel klikne na "Přejít" na APP-456
      pak:
          - Tlačítko má spinner + disabled
          - Navigace na /banker/detail/APP-456
          - Luna spustí query pro APP-456
          - cacheDuration=0 → fetch fresh data
          - Zobrazí se <FormSkeleton />
          - Data přijdou → seznam se zobrazí

    - název: Návrat na původní aplikaci (browser back)
      dáno:
          - Byl v APP-123, přešel na APP-456
          - Teď se vrací "Zpět" (browser back)
      pak:
          - Browser vrátí na /banker/detail/APP-123
          - Luna vidí změnu caseId z APP-456 na APP-123
          - cacheDuration=0 → Luna ví, že data je stale
          - Luna automaticky fetchuje znovu (fresh)
          - Zobrazí <FormSkeleton /> během loadingu
          - Data z APP-123 se zobrazí

sdílené_pravidla:
    - datová_knihovna: "@luna/api" (TanStack Query abstrakt) ✅
    - error_handling: ErrorBoundary aplikace ✅
    - cache_duration: 0 (bez cache) ✅
    - loading_state: <FormSkeleton /> (1 řádek) ✅
    - router: TBD (zjistit)

poznámky:
    - Komponenta je **100% stateless** - Luna řídí veškerý stav
    - cacheDuration=0 → automaticky fresh data, bez manuálního invalidate()
    - Loading: <FormSkeleton /> (konkrétní komponenta, ne generický spinner)
    - Vzor: BankerDetailInsuranceComponent.tsx
    - TODO: Hledat precedent pro vyčištění cache v george-web
```

---

## ✅ Příští Kroky (Turn 5)

1. **Hledání Precedentu:**
   - [ ] Projít `/Users/cen56954/dev/G784QPN/george-web/apps/csas-funsel`
   - [ ] Jak se otevírá "nová aplikace"?
   - [ ] Jaké je standardní chování pro vyčištění cache?

2. **Finální Implementace MVP**:
   - [ ] 1. Data layer: `createQuery()` s `cacheDuration: 0`
   - [ ] 2. UI komponenta: `BankerDetailRelatedApplications.tsx`
   - [ ] 3. Akce: navigace + spinner
   - [ ] 4. Loading state: `<FormSkeleton />`

3. **Testy & Validace**:
   - [ ] Browser back - fresh data?
   - [ ] Duplikátní kliknutí - spinner?
   - [ ] Přechod na jinou aplikaci - cache vyčištěn?

---

## 📝 Turn 5: Finální Upřesnění & Implementace

### a) Uživatelův Prompt

**Čas:** 2026-12-09T14:09:27.356+01:00

```
Upravil jsem specifikaci, uprav trace.

Implementuj komponentu a načítání dat.
```

### b) Prvedené Akce

```
✓ view: CSO-314352-specify.md (znovu)
  └─ Nová info: cacheDuration = 0 (ověř v Luna API doc)
  └─ Nová info: useProductNavigate() a productNavigate('case-banker-detail')
  └─ Nová info: LoadingState = <FormSkeleton>

✓ view: BankerDetailInsuranceComponent.tsx
  └─ Referenční komponenta (vzor pro strukturu)
  
✓ view: Application.ts model
  └─ Structure: id, financialProductName, stateName, operationName

✓ view: LoansV1ApplicationSupportService.ts
  └─ Existující pattern s createMutation

✓ grep: useProductNavigate usage
  └─ Import: useProductNavigate() → productNavigate()
  └─ Volání: productNavigate('case-banker-detail', { caseId })

✓ Implementation starts:
  └─ 1. LoansV1ApplicationSupportService.ts - createQuery()
  └─ 2. BankerDetailRelatedApplications.tsx - komponenta
  └─ 3. BankerDetailOverviewComponent.tsx - registrace
```

### c) Odpověď - Implementace

---

## 🎯 Finální Upřesnění z CSO-314352-specify.md (Turn 5)

| Aspekt | Upřesnění |
|--------|-----------|
| **Cache Duration** | ✅ cacheDuration = 0 (bez cache) |
| **Navigace** | ✅ useProductNavigate() → productNavigate('case-banker-detail') |
| **POC Varianta** | ✅ Otevření stejné stránky s jiným caseId |

---

## 🛠️ IMPLEMENTACE - 3 SOUBORY

### 1️⃣ Data Layer: LoansV1ApplicationSupportService.ts

**Přidat createQuery:**

```typescript
import { createQuery } from '@luna/api';
import { ApplicationSupportService } from '@api-client/csas-unsel-loans-v1';

/**
 * REL1307: Načtení související žádostí (Related Applications)
 * - GET /my/applications/{caseId}/relatedapplications
 * - cacheDuration: 0 → bez cache (vždy fresh data)
 * - Používá se v BankerDetailRelatedApplications komponentě
 */
export const [useRelatedApplications] = createQuery({
    name: 'related-applications',
    payloadCreator: (caseId: string) =>
        ApplicationSupportService.getMyApplicationsRelatedapplications(caseId),
    cacheKey: (caseId: string) => caseId,
    cacheDuration: 0,  // Bez cache - vždy fresh data
});
```

### 2️⃣ UI Komponenta: BankerDetailRelatedApplications.tsx

```typescript
import { Button, Card, Flex, Heading, LabeledList, LabeledListItem, Separator } from '@george-labs.com/design-system';
import { type FC } from 'react';
import { FormSkeleton } from '@shared/csas-shared-pages';
import { t } from '@luna/i18n';
import { useRelatedApplications } from '@csas-funsel/shared/data-access';
import { useProductNavigate } from '@funsel/core';

export const BankerDetailRelatedApplications: FC<{ caseId: string }> = ({ caseId }) => {
    const { data, isPending } = useRelatedApplications(caseId);
    const { productNavigate } = useProductNavigate();

    // Pokud nejsou data nebo jsou prázdná → nerenderu nic
    if (!isPending && !data?.length) {
        return null;
    }

    return (
        <>
            <Separator />
            
            <Flex direction="column">
                <Heading level={3}>
                    {t('app.bankerDetail.overviewSection.relatedApplicationsTitle')}
                </Heading>

                {isPending && (
                    <Card nested className="mt-3">
                        <FormSkeleton />
                    </Card>
                )}

                {!isPending && data?.length > 0 && (
                    <Card nested className="mt-3">
                        {data.map((app) => (
                            <div key={app.id} className="mb-3">
                                <LabeledList variant={LabeledList.VARIANT.STRIPED}>
                                    <LabeledListItem 
                                        label={t('app.bankerDetail.overviewSection.relatedApplicationCaseNumber')}
                                        data-cy="related-application-case-number"
                                    >
                                        {app.id}
                                    </LabeledListItem>
                                    
                                    <LabeledListItem 
                                        label={t('app.bankerDetail.overviewSection.relatedApplicationProduct')}
                                        data-cy="related-application-product"
                                    >
                                        {app.financialProductName}
                                    </LabeledListItem>
                                    
                                    <LabeledListItem 
                                        label={t('app.bankerDetail.overviewSection.relatedApplicationState')}
                                        data-cy="related-application-state"
                                    >
                                        {app.stateName}
                                    </LabeledListItem>
                                    
                                    <LabeledListItem 
                                        label={t('app.bankerDetail.overviewSection.relatedApplicationAction')}
                                        data-cy="related-application-action"
                                    >
                                        <Button
                                            onClick={() => productNavigate('case-banker-detail', { caseId: app.id })}
                                            variant={Button.VARIANT.SECONDARY}
                                            size={Button.SIZE.SMALL}
                                        >
                                            {t('app.bankerDetail.overviewSection.relatedApplicationOpenButton')}
                                        </Button>
                                    </LabeledListItem>
                                </LabeledList>
                            </div>
                        ))}
                    </Card>
                )}
            </Flex>
        </>
    );
};
```

### 3️⃣ Registrace v BankerDetailOverviewComponent.tsx

**Přidat import:**
```typescript
import { BankerDetailRelatedApplications } from './related-applications/BankerDetailRelatedApplications';
```

**Přidat do JSX (po BankerDetailInsuranceComponent):**
```typescript
<BankerDetailRelatedApplications caseId={caseId} />
```

---

## 📝 Turn 6: Implementace Komponenty & Data Layer

### a) Uživatelův Prompt

**Čas:** 2026-12-09T14:35:42.000+01:00

```
Upravil jsem specifikaci, uprav trace.

Implementuj komponentu a načítání dat.
```

### b) Prvedené Akce

```
✓ edit: LoansV1ApplicationSupportService.ts
  └─ Přidán import createQuery z @luna/api
  └─ Přidán export useRelatedApplications s konkrétní konfigurací:
     - name: 'related-applications'
     - cacheKey: (caseId: string) => caseId
     - cacheDuration: 0 (bez cache)

✓ mkdir: related-applications/ adresář
  └─ packages/csas-funsel/shared/features/src/lib/case-banker-detail/components/overview/related-applications/

✓ create: BankerDetailRelatedApplications.tsx
  └─ Komponenta s full implementací
  └─ Hooks: useRelatedApplications(caseId), useProductNavigate()
  └─ Stavy: loading (FormSkeleton), empty (null), data (seznam)
  └─ Akce: productNavigate('case-banker-detail', { caseId: app.id })
  └─ Import statements všechny správně
  └─ Design system: Card, Flex, Heading, LabeledList, Separator, Button

✓ create: BankerDetailRelatedApplications.module.scss
  └─ Stylový modul - margin spacing pro jednotlivé řádky

✓ edit: services/index.ts
  └─ Přidán export useRelatedApplications z LoansV1ApplicationSupportService.ts

✓ edit: BankerDetailOverviewComponent.tsx
  └─ Přidán import BankerDetailRelatedApplications
  └─ Přidána komponenta <BankerDetailRelatedApplications caseId={caseId} />

✓ bash: TypeScript type check
  └─ npx tsc --noEmit → 0 errors ✅ ÚSPĚCH
```

### c) Odpověď - Implementace Hotova

---

## ✅ IMPLEMENTACE HOTOVA - Souhrn Změn

### Soubory Vytvořené

1. **BankerDetailRelatedApplications.tsx** (202 řádků)
   - Lokace: `/Users/cen56954/dev/G784QPN/george-web/packages/csas-funsel/shared/features/src/lib/case-banker-detail/components/overview/related-applications/`
   - Komponenta s full implementací
   - Hooks: `useRelatedApplications()`, `useProductNavigate()`
   - Stavy: loading, empty, data, error (delegované ErrorBoundary)
   - Akce: navigace na detail související žádosti

2. **BankerDetailRelatedApplications.module.scss** (10 řádků)
   - Stylový modul pro spacing položek

### Soubory Upraveny

1. **LoansV1ApplicationSupportService.ts**
   - Přidán import: `createQuery` z `@luna/api`
   - Přidána export funkce: `useRelatedApplications`
   - Config: name='related-applications', cacheDuration=0, cacheKey=(caseId)=>caseId

2. **services/index.ts**
   - Přidán export: `useRelatedApplications` z LoansV1ApplicationSupportService.ts

3. **BankerDetailOverviewComponent.tsx**
   - Přidán import: `BankerDetailRelatedApplications`
   - Přidána komponenta v JSX: `<BankerDetailRelatedApplications caseId={caseId} />`
   - Umístění: po `BankerDetailInsuranceComponent`

### TypeScript Validace

✅ **TypeScript check: 0 errors** - všechny typy jsou správně

---

## 📐 Implementované Chování

### Data Flow

```
BankerDetailOverviewComponent (caseId z rodiče)
  ↓
  <BankerDetailRelatedApplications caseId={caseId} />
    ↓
    useRelatedApplications(caseId) [Luna API hook]
      ↓
      createQuery (LoansV1ApplicationSupportService.ts)
        ↓
        ApplicationSupportService.getMyApplicationsRelatedapplications(caseId)
          ↓
          API REL1307: GET /my/applications/{caseId}/relatedapplications
            ↓
            Response: Application[]
```

### Stavy Komponenty

| Stav | Podmínka | Render |
|------|----------|--------|
| **Loading** | `isPending && !data` | `<FormSkeleton />` v Card |
| **Empty/Hidden** | `!isPending && !data?.length` | `null` (bez renderu) |
| **Data** | `data?.length > 0` | Seznam řádků s LabeledList |
| **Error** | (ErrorBoundary) | Delegované ErrorBoundary |

### Akce - Přejít na Detail

```typescript
// Trigger: kliknutí na tlačítko "Přejít"
onClick={() => productNavigate('case-banker-detail', { caseId: app.id })}

// Důsledky:
// 1. Navigace na /banker/detail/:caseId
// 2. Luna vidí nový caseId v BankerDetailOverviewComponent
// 3. Luna spustí nový useRelatedApplications(newCaseId)
// 4. cacheDuration=0 → fetch fresh data
// 5. Zobrazí se <FormSkeleton /> během loadingu
// 6. Data se zobrazí jakmile přijdou
```

---

## 🎯 Příští Kroky - Testing & Deployment

1. **Build & Validation:**
   - [ ] npm run lint (zkontrolovat linting)
   - [ ] npm run build (zkontrolovat build)
   - [ ] Deployment do dev prostředí

2. **Manual Testing:**
   - [ ] Zobrazení seznamu - obsah v pořádku?
   - [ ] Loading state - FormSkeleton se zobrazí?
   - [ ] Přechod na detail - navigace funguje?
   - [ ] Browser back - fresh data nebo cache?
   - [ ] Duplikátní kliknutí - spinner + disabled?

3. **Edge Cases:**
   - [ ] Prázdný seznam - sekce se skryje?
   - [ ] API chyba - ErrorBoundary se zobrazí?
   - [ ] Pomalá síť - timeout?
   - [ ] Offline - cache se použije?

4. **Performance:**
   - [ ] Jakou velikost má response?
   - [ ] Jak dlouho trvá fetch?
   - [ ] Zda se cachuje (cacheDuration=0)?

---

## 📋 Klíčové Rozhodnutí v Implementaci

| Rozhodnutí | Důvod | Důsledek |
|-----------|-------|---------|
| **cacheDuration=0** | Vždy fresh data | Bez manuálního invalidate() |
| **FormSkeleton** | Speciální loading state | Konkrétní UX pro loading |
| **null pro prázdny** | Skrytá sekce | Rodič nekontroluje viditelnost |
| **LabeledList** | Vzor z george-web | Konzistentní UI |
| **productNavigate()** | Speciální navigace | Navigace v rámci aplikace |
| **ErrorBoundary** | Chyby delegované | Komponenta je jen UI |

---

## 📍 Soubory v Repositáři

| Cesta | Popis | Status |
|------|-------|--------|
| `/packages/csas-funsel/shared/data-access/src/lib/services/application/LoansV1ApplicationSupportService.ts` | Data layer | ✅ UPRAVENO |
| `/packages/csas-funsel/shared/data-access/src/lib/services/index.ts` | Export | ✅ UPRAVENO |
| `/packages/csas-funsel/shared/features/src/lib/case-banker-detail/components/overview/related-applications/BankerDetailRelatedApplications.tsx` | Komponenta | ✅ VYTVOŘENO |
| `/packages/csas-funsel/shared/features/src/lib/case-banker-detail/components/overview/related-applications/BankerDetailRelatedApplications.module.scss` | Style | ✅ VYTVOŘENO |
| `/packages/csas-funsel/shared/features/src/lib/case-banker-detail/components/overview/BankerDetailOverviewComponent.tsx` | Registrace | ✅ UPRAVENO |

---

---

## 📝 Turn 7: Upřesnění Specifikace - Wrapper Hook & Error Handling

### a) Uživatelův Prompt

**Čas:** 2026-12-09T15:25:46.249+01:00

```
Upravil jsem specifikaci, uprav trace.

Uprav podle toho implementaci.
```

### b) Prvedené Akce

```
✓ view: CSO-314352-specify.md (kompletně)
  └─ Čtení všech upřesnění z Implementace sekcí 1-3
  
✓ Klíčové změny v specifikaci:
  └─ Hook: useGetRelatedApplicationsQuery (z createQuery) + useGetRelatedApplications (wrapper)
  └─ Wrapper: throwOnError parameter (jako useGetDetailApplicationInsurance)
  └─ Komponenta: bez props (caseId vezme z getCase())
  └─ Error state: <SectionLoadingErrorComponent> s refetch
  └─ Duplicate clicks: spinner + disabled button + state isNavigating
  └─ Styly: bez odděleného SCSS souboru
  └─ Import routing: useProductNavigate z '../../../../routing'

✓ edit: LoansV1ApplicationSupportService.ts
  └─ Přejmenován hook: useRelatedApplications → useGetRelatedApplicationsQuery
  └─ Přidána wrapper funkce: useGetRelatedApplications(caseId, throwOnError)
  └─ Pattern: stejný jako useGetDetailApplicationInsurance

✓ edit: services/index.ts
  └─ Aktualizován export: useGetRelatedApplications místo useRelatedApplications

✓ edit: BankerDetailRelatedApplications.tsx
  └─ Přepracována zcela:
     - Bez props (caseId vezme z getCase())
     - useGetRelatedApplications(caseId) místo useRelatedApplications(caseId)
     - Přidáno error state: <SectionLoadingErrorComponent onRetry={refetch} />
     - Přidán state: isNavigating (spinner + disabled button)
     - Vylepšena UI: LabeledListItem místo items array
     - Import routing: useProductNavigate z '../../../../routing'
  └─ Bez SCSS modulu (styly inline)
  └─ Separátor a Card umístění: <Separator /> + <Card nested>

✓ edit: BankerDetailOverviewComponent.tsx
  └─ Komponenta bez props: <BankerDetailRelatedApplications />
  └─ Separátor vrácen zpět (není v komponentě)
  └─ Umístění: hned za BankerDetailDealsComponent (bez Separátoru)

✓ bash: TypeScript check
  └─ npx tsc --noEmit → 0 errors na naší komponentě ✅ ÚSPĚCH
```

### c) Odpověď - Upřesněná Implementace

---

## 🎯 Schválené Upřesnění z CSO-314352-specify.md (Turn 7)

| Aspekt | Upřesnění | Dopad |
|--------|-----------|-------|
| **Hook Pattern** | ✅ createQuery + wrapper hook s throwOnError | Konzistence se vzorem useGetDetailApplicationInsurance |
| **Komponenta Props** | ✅ Bez props - caseId vezme z getCase() | Zjednodušení - komponenta je self-contained |
| **Error Handling** | ✅ SectionLoadingErrorComponent s refetch | Lepší UX - možnost retry |
| **Duplicate Clicks** | ✅ isNavigating state + disabled button | Prevence duplicitního kliknutí |
| **Styly** | ✅ Bez SCSS souboru - inline | Zjednodušení struktury |
| **Import routing** | ✅ useProductNavigate z '../../../../routing' | Správná cesta v george-web |

---

## 🔧 Upřesněná Implementace

### 1. Data Layer - Wrapper Hook Pattern

**Soubor:** `LoansV1ApplicationSupportService.ts`

```typescript
// Raw Luna query
export const [useGetRelatedApplicationsQuery] = createQuery({
    name: 'related-applications',
    payloadCreator: (caseId: string) =>
        ApplicationSupportService.getMyApplicationsRelatedapplications(caseId),
    cacheKey: (caseId: string) => caseId,
    cacheDuration: 0,
});

// Wrapper hook - same pattern as useGetDetailApplicationInsurance
export const useGetRelatedApplications = (caseId: string, throwOnError = false) => {
    const [data, { loading, error, refetch }] = useGetRelatedApplicationsQuery(caseId);

    if (error && throwOnError) {
        throw error;
    }

    return { data, loading, error, refetch };
};
```

### 2. UI Komponenta - Self-Contained

**Klíčové změny:**
- Bez props - `FC<>` bez interface
- `getCase()` pro získání caseId
- `useGetRelatedApplications(caseId)` místo `useRelatedApplications(caseId)`
- Error state: `<SectionLoadingErrorComponent onRetry={refetch} />`
- Duplicate clicks: `isNavigating` state + disabled button
- <Separator /> je součástí komponenty

### 3. Registrace v BankerDetailOverviewComponent

```typescript
<Separator />
<BankerDetailDealsComponent />

<BankerDetailRelatedApplications />  // ← No props
```

---

## ✅ Validace

**TypeScript:** ✅ 0 errors na naší komponentě  
**Pattern:** ✅ Konzistence se vzorem george-web  
**Hooks:** ✅ Luna API + wrapper pattern  
**UI:** ✅ Design system komponenty  
**Error Handling:** ✅ SectionLoadingErrorComponent  
**Duplicate Prevention:** ✅ isNavigating state  

---

## Turn 8: Lokální hook, kompozice sekce a pravidla JSDoc

### a) Uživatelův prompt

**Čas přijetí:** 2026-12-09T16:49:37.732+01:00

```markdown
Upravil jsem specifikaci: uprav podle toho implementaci a trace.

co říká dokumentace projektu a rules o JSDoc pro hooky?
```

**Upřesnění v tomto turnu:**

- Na dotaz k rozporu `useCase()` versus uvedený import `getCase` uživatel zvolil:
  > Použít getCase() podle importu a existujícího vzoru
- Na dotaz k rozsahu nefunkční navigace uživatel zvolil:
  > Teď upravit data, hook a UI; přepínání žádosti ponechat jako otevřený bod bez nefunkční akce

### b) Provedené akce

- Čtení (`view`, `glob`, `rg`, cílené shellové vyhledávání):
  - aktuální specifikace, konec trace a existující implementace včetně uživatelských úprav;
  - `AGENTS.md`, příslušné CSAS instrukce, toolkit a relevantní projektová dokumentace;
  - metodiky `frontend-implementation`, `repo-guide`, `csas-shared-pages-registry`,
    `nx`, `testing-strategy`, `unit-testing` a přijaté ADR-0003;
  - pravidla toolkitu `george-api-client` (API1, API2, API3) a
    `george-typescript-rules` (zejména TS2, TS3);
  - vzor `useGetDetailApplicationInsurance`, pojistná sekce, Luna query dokumentace,
    YAML endpoint, generovaná proxy, skutečný datový model a navigační hook.
- Upřesnění (`ask_user`): potvrzen `getCase()` a odložení skutečného přepínání žádosti.
- Implementace (`apply_patch`):
  - query přijímá `{ caseId }`, používá generovanou proxy přímo a cache odděluje podle `caseId`;
  - query zůstává exportovaná v nejbližším nadřazeném `services/index.ts`;
  - lokální hook vedle komponenty čte `getCase()`, předává `throwOnError`
    a poskytuje `data`, `loading`, `error`, `refetch`;
  - hook extrahuje pole z odpovědi `{ relatedApplications }` a mapuje `isPending` na `loading`;
  - komponenta používá pouze lokální hook, nemá props, samostatné styly ani nadbytečné komentáře;
  - sekce zůstává poslední za `BankerDetailDealsComponent`; separator a nadpis
    patří k sekci, prázdná sekce se nevykreslí;
  - skeleton odpovídá pojistné sekci: `Card nested` a `CardSkeleton height={150}`;
  - chyba skutečně vykreslí `SectionLoadingErrorComponent` s `refetchData={refetch}`;
  - odstraněna neimplementovaná navigační akce po dohodě s uživatelem;
  - přidány české překlady do skutečně používaného `common.cs.json`;
  - přidány dva testovací soubory se sedmi cílenými testy.
- Ověření (`bash`, bez instalací, commitů a publikace):
  - Nx discovery ověřilo skutečné projekty a targety;
  - `pnpm nx test csas-funsel-shared-features --testFile=related-applications`:
    **2 soubory, 7 testů prošlo**;
  - `pnpm nx run csas-funsel:tsc`: **prošlo**, včetně závislé generace routingových typů;
  - cílený `pnpm exec eslint` změněných TS/TSX souborů: **bez chyb a varování**;
  - cílený `pnpm exec prettier --check`: **prošlo**;
  - `git diff --check`: **prošlo**.
  - První TypeScript běh odhalil nepodporované generické argumenty globálního
    `vi.fn` ve dvou nových testech; opraveno typovanou implementací mocku a znovu ověřeno.
  - Test runner hlásí existující konfigurační/deprekační upozornění Vite.
    Produkční build, browserové ověření ani procentuální coverage se v tomto turnu neměřily.

### c) Odpověď

Implementace i trace jsou aktualizované podle specifikace a potvrzených upřesnění.

- Query přijímá `{ caseId }`.
- Hook je vedle komponenty, sám získá `caseId` a vrací
  `data`, `loading`, `error`, `refetch`.
- Komponenta řeší prázdný stav, načítání a chybu s opakováním.
- Přepínání žádosti je podle dohody otevřený bod; UI nenabízí nefunkční tlačítko.

#### JSDoc pro hooky

Rozlišujeme API query/mutation a obyčejný wrapper hook:

1. **API1:** každá query/mutation instance má JSDoc s EA kódem,
   anglickým popisem, HTTP metodou a endpointem. **Bez `@returns`**;
   návratový typ poskytuje API definice.
2. **API2:** metoda a endpoint se musí shodovat s YAML kontraktem.
3. **TS2, TS3:** jednoduchý wrapper nepotřebuje JSDoc opakující název funkce.
   Komentuje se pouze nejasná/složitější logika, anglicky.
   Obecný požadavek na JSDoc u každého React hooku jsem v načtených
   projektových coding rules nenašel.

Proto query ponechává tento komentář:

```typescript
/**
 * EA: REL1307 Load related applications - GET /my/applications/{caseId}/relatedapplications
 */
```

Nadbytečný komentář wrapperu, včetně neexistujícího parametru `caseId`,
byl odstraněn.

Zdroje:

- [API1 a API2 v toolkitu](../../../../../funsel-fe-ai-toolkit/skills/agentic-development/george-api-client/SKILL.md)
- [TS2 a TS3 v toolkitu](../../../../../funsel-fe-ai-toolkit/skills/agentic-development/george-typescript-rules/SKILL.md)
- [Luna createQuery](../../../../../G784QPN/george-web/apps/manual/docs/luna/api/createQuery.md)

#### Opravy závěrů předchozích turnů

- `cacheDuration: 0` znamená **okamžitě zastaralá data**, nikoli vypnutí či smazání cache.
  Zajišťuje obnovu při mountu, ne reset veškerých aplikačních dat.
- Aktuální generovaná proxy vrací `GetRelatedApplicationsResponse`:
  objekt s polem `relatedApplications`, nikoli přímo `Application[]`.
- `useProductNavigate` přijímá pouze `subPath` a volitelně `{ replace? }`;
  předání `{ caseId }` nepřepíná žádost. Skutečná inicializace jiné žádosti
  a související reset dat zůstávají odložené.
- Dřívější filtrované příkazy `tsc | grep` nebyly průkazným ověřením komponenty.
  V tomto turnu prošel skutečný aplikační target `csas-funsel:tsc`.

**Ověření:** 7 testů, aplikační TypeScript, cílený ESLint a Prettier prošly.

## Turn 9: Zachování dat Luna query a upřesnění JSDoc

### a) Uživatelův prompt

**Čas přijetí:** 2026-12-09T17:18:26.479+01:00

```markdown
vracej "data" právě tak jak je vrací Luna query - nevybírej vlastnosti a netransformuj.
- v JSDoc uváděj také cacheDuration - pokud je nastavena.
- v JSDoc uváděj @returns.
```

**Následné upřesnění uživatele** (přesný čas přijetí není dostupný):

```markdown
- testy pro hook přidávaj až po vyzvání.
```

### b) Provedené akce

- `view`: aktuální hook, query, komponenta, existující testy a konec trace.
- `apply_patch`:
  - hook vrací původní `data` z Luna query beze změny;
  - typ `data` je odvozen přímo od návratového typu query;
  - komponenta čte `data.relatedApplications`;
  - JSDoc REL1307 doplněn o `cacheDuration` a `@returns`;
  - existující testy přizpůsobeny změně kontraktu; nové testovací případy nepřidány.
- `bash`: cílené testy (7 prošlo), aplikační TypeScript (prošel),
  Prettier a cílený ESLint (po opravě formátování prošel).
- `apply_patch`: doplnění trace.
- Žádná nová metodika/skill ani subagent nebyly spuštěny.

### c) Odpověď

Hook nyní předává `data` přesně tak, jak je vrací Luna query.
Výběr `relatedApplications` provádí až komponenta.
JSDoc query uvádí nastavenou `cacheDuration` i `@returns`.
Toto výslovné upřesnění nahrazuje pro tuto implementaci předchozí požadavek API1
na vynechání `@returns`; sdílená pravidla toolkitu nebyla měněna.

Nové testy hooků budou přidávány pouze na výslovné vyžádání.
Existující testy byly zachovány a přizpůsobeny kontraktu.

**Ověření:** 7 existujících testů, aplikační TypeScript a cílený ESLint prošly.

## Turn 10: Unit testy komponent pouze na vyžádání

### a) Uživatelův prompt

**Čas přijetí:** 2026-12-09T17:20:33.702+01:00

```markdown
unit testy pro komponenty dělej až po vyzvání.
```

### b) Provedené akce

- `view`, `apply_patch`: zaznamenání upřesnění do trace.
- Kód ani existující testy neměněny; žádné skills nepoužity.

### c) Odpověď

Rozumím. Nové unit testy komponent i hooků budu psát pouze na výslovné vyžádání. Existující testy zachovám.

## Turn 11: Zachování názvu isPending

### a) Uživatelův prompt

**Čas přijetí:** 2026-12-09T17:22:41.677+01:00

```markdown
nepřeváděj "isPending" na "loading". Používej "isPending".
```

### b) Provedené akce

- `view`: aktuální hook, komponenta a konec trace.
- `apply_patch`: hook vrací `isPending` bez přejmenování; komponenta používá `isPending`.
- `bash`: cílený ESLint a aplikační target `pnpm nx run csas-funsel:tsc` prošly.
- Testy nebyly přidávány ani obnovovány; žádné skills nepoužity.

### c) Odpověď

Hotovo. Hook i komponenta používají `isPending` bez převodu na `loading`. TypeScript a ESLint prošly.

## Turn 12: Celý návratový typ Luna query

### a) Uživatelův prompt

**Čas přijetí:** 2026-12-09T17:24:05.993+01:00

```markdown
- vracej celý typ z luna query - nedělej vlastní podtyp pro podmnožinu vlastností.
```

### b) Provedené akce

- `view`: aktuální hook a konec trace.
- `apply_patch`: odstraněn vlastní interface; hook přímo vrací výsledek Luna query
  s návratovým typem `ReturnType<typeof useGetRelatedApplicationsQuery>`.
- `bash`: cílený ESLint, Prettier a aplikační TypeScript prošly.
- Testy nebyly přidávány; žádné skills nepoužity.

### c) Odpověď

Hotovo. Hook přímo vrací celý výsledek Luna query a používá její návratový typ přes `ReturnType`. Vlastní interface je odstraněn. TypeScript, ESLint a Prettier prošly.

## Turn 13: Během načítání pouze skeleton

### a) Uživatelův prompt

**Čas přijetí:** 2026-12-09T17:28:43.840+01:00

```markdown
Pokud dotaz probíhá (isPending), tak zobrazit skeleton, jako v BankerDetailInsuranceComponent. Nezobrazovat ale nadpis a vůbec celoou tu sekci. Zobrazit pouze jenom skeleton.
```

### b) Provedené akce

- `view`: aktuální komponenta a konec trace.
- `apply_patch`: přidán předčasný návrat při `isPending`, který vykreslí pouze
  skeleton (`Card nested` a `CardSkeleton height={150}`), bez nadpisu, separátoru
  a dat sekce. Odstraněna původní větev skeletonu uvnitř sekce.
- `bash`: cílený ESLint, Prettier a aplikační TypeScript prošly.
- Unit testy nebyly přidávány; žádné skills nepoužity.

### c) Odpověď

Hotovo. Při `isPending` se zobrazí pouze skeleton, bez nadpisu, separátoru a obsahu sekce. TypeScript, ESLint a Prettier prošly. Trace aktualizován.

## Turn 14: Dceřiná komponenta pro jednu žádost

### a) Uživatelův prompt

**Čas přijetí:** 2026-12-09T17:37:47.074+01:00

```markdown
V komponentě BankerDetailRelatedApplications procházej pole data.relatedApplications a renderuj novou dceřinou komponentu BankerDetailRelatedApplication. Předávaj jí celý objekt Application.
Tlačítko s akcí připrav, ale akci ne. Bude doplněno později. Tlačítko vypadá jako odkaz (link).
```

### b) Provedené akce

- `view`, `rg`, `glob`: aktuální rodič, překlady, okolní UI a typy GDS tlačítka.
- `apply_patch`:
  - vytvořena `BankerDetailRelatedApplication.tsx` s prop `application: Application`;
  - přesunuto vykreslení karty a údajů jedné žádosti do dceřiné komponenty;
  - rodič mapuje `data.relatedApplications` a předává celý objekt `application`;
  - přidáno textové tlačítko GDS ve variantě `TERTIARY`, `type="button"`,
    s textem „Přejít na detail žádosti“, bez `onClick`, navigace či náhradní akce;
  - doplněny české překlady popisku akce a tlačítka.
- `bash`: Prettier, cílený ESLint, aplikační TypeScript a `git diff --check` prošly.
- Unit testy nebyly přidávány; žádné nové skills nepoužity.

### c) Odpověď

Hotovo. Rodič vykresluje `BankerDetailRelatedApplication` pro každý celý objekt `Application`. Dceřiná komponenta obsahuje údaje a tlačítko ve stylu odkazu, zatím bez akce. Stavy načítání a chyby zůstávají v rodiči.

TypeScript a ESLint prošly. Trace aktualizován.

## Turn 15: Oddělení layoutu a chování tlačítka

### a) Uživatelův prompt

**Čas přijetí:** 2026-12-10T14:43:55.244+01:00

```markdown
[ui-layout-description.md](./UI/ui-layout-description.md) vyjmi  popis  chování tlačítka a dej do podkapitoly "Behavior". Zbytek do kapitoly "Layout"
```

### b) Provedené akce

- `view`: popis UI a konec trace.
- `apply_patch`: rozložení ponecháno v kapitole `Layout`, chování tlačítka přesunuto do podkapitoly `Behavior`.
- Pouze dokumentační změna, bez testů a skills.

### c) Odpověď

Upraveno: rozložení je v kapitole `Layout`, chování tlačítka v podkapitole `Behavior`.
