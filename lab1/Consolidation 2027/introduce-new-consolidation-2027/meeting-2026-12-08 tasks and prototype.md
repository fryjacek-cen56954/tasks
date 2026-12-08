---
date: 2026-12-07
author: Filip Ryjáček
source: meeting 2026-12-08
team: LAB1
---

# Rozdělení na úkoly a plán implementace prototypu

## Zdroje

### Business specification: https://csas.atlassian.net/wiki/spaces/UL/pages/66116608/KONS+-+N+vrh+workflow+pro+zm+nu+procesu+KONS+2027

### UI: prototyp od Štěpána: https://cdn.csast.csas.cz/pdgit-gds-prototypes/smrazek-konsolidace/1.0.0/index.html#/prototype/smrazek/konsolidace/navyseni

##

## Poznámky

Všechny kódu úkolů jsou v lab1/Consolidation 2027/introduce-new-consolidation-2027/KONS - Návrh workflow pro změnu procesu KONS 2027.md. A tento dokument je také braný jako základní pravda. Tento dokument je tvořený mnou a může být chybný.

## Plán prototypu

### 1. Úvodní obrazovka:

Beze změn. budou tam změny, ale v souvislostech s jinými tasky.
(Obecně jse jí snažíme vyhnout)

UI tady nemám.

### 2. Úvodní modelace

![Úvodní modelace](02-uvodna-modelace.png)

[CSO-300651](https://csas.atlassian.net/browse/CSO-300651)
Možná se tam bude dávat přibližná hodnota půjček. My bychom raději nezadávali. Ale možná to je nutné pro CCB. Martin bojuje abychom to tam nezadávali.
Obecně: texty se mohou ještě hodně měnit.

### 3. Zahájení konsolidce

ROVY:UT_START_CONSOLIDATION

Klik na odkaz ukáže modál s textem a dalším odkazem na dokument.
![Zahájení konsolidace](03-zahajeni-konsolidace.png)

Hodnocení
Běží na pozadí. Klient vidí spinner.
AHOD: HT (AVOS)
AAPS: HT (AVOS)
[CSO-300653](https://csas.atlassian.net/browse/CSO-300653)
[CSO-300654](https://csas.atlassian.net/browse/CSO-300654)

![Hodnocení konsolidace](03b-hodnoceni.png)

###

###

### 4. Přehled úvěrů klienta

ROZA: UT_CLIENTS_LOAN_OVERVIEW
[CSO-300657](https://csas.atlassian.net/browse/CSO-300657) |

![Přehled úvěrů klienta](04-prehled-uveru.png)

Stránka reaguje na odebírání/přidání produktů.
Nyní tam máme i revolvingové produkty. Jestli to tak zůstane se ještě řeší (Martin).

#### Klient může i přidat další půjčku:

![Přidání další půjčky](04b-pridat-pujcku.png)

V panelu vpravo jsou aktualizované informace.

### 5. Klientská data

řeší LAB2. My jako LAB1 do klientských dat nechceme zasahovat - obecně.
Budou tam ale malé dílčí změny. Uvažuje se o "výše splátek mimo Českou spořitelnu". Bude se o tom jednat. CCB ale nemá "nebankovní půjčky", takže tam nemusí být všechno. A změna bude jen pro konsolidaci. bude se o toom ještě jednat.

LAB2: má úkol upravit klientská data, aby vyhovovala všem produktům.
V Unsecured se jedná i nových oblastech jako je "profil klienta" a to s tím možná souvisí.

### 6. Souhlas se zpracováním os. údajů

Jedna obrazovka se dvěma částmi:

1. Souhlasy s automatizovaným rozhodováním
2. Alternativní posouzení rizik.

První část "Automatizované rozhodování" se bude ale mazat v Q1. To druhé zústává.
ROZA: UT_DATA_USAGE_AGREEMENT

### 7. Druhé hodnocení

tzv "Prostřední hodnocení". Specifické pro konsolidaci.

![Druhé hodnocení](07-druhe-hodnoceni.png)

Po vyhodnocení zobrazíme finání (najít lepší český název!) variantu konsolidace.

## 8. Rozhodnutí o fin. variantě

DOPOKO: UT_FINAL_VARIANT_CONS_OK
[CSO-300645](https://csas.atlassian.net/browse/CSO-300645)

![Rozhodnutí o finální variantě](08-rozhodovani-varianta.png)

#### Klik na tlačítko "Chci půjčit více"

Dostanu se na 9. Úprava závazků, ale závzky klienta jsou skryté (nahoře je "skrýt" a "rozbalit").
Tohle by měl dělat frontend nebo backend? Pro Backend je to komplikované.
Každopádně ale backend zavolá data pro novou variantu (PROPOSED nastavím místo varianty WORK). Co se ale stane při kroku Zpět.
Zde je třeba to prodiskutovat. Je tu složitější logika. Při opakovaných vstupech se tohle komplikuje.
Tohle téma vyvolalo velkou diskuzi!

## 9. Úprava závazků

co je to za stav a úkol? Jeden z UT_FINAL_VARIANT_xxx.

- Na mobilním zařízení to bude příliš dlouhá stránka.

TODO: je třeba vzít v úvahu mobilní zařízení na všech představených stránkách.

![Úprava závazků](09-uprava-zavazku.png)

#### Bankéř zde může také upravovat závazky.

Tohle bude samostatná story v Jira (story má vlastní kód UT).

Tlačítko "Pokračovat" vede na UT_LOAN_PARAMS, krok č. 10.

## 10. Parametry

UT_LOAN_PARAMS
Tato obrazovka už existuje. Neměníme ji. Proces pokračuje ještě dále, ale to není předmětem implementace.

## Navázané ale přímo nesouvisející tasky

| ID                                                         | Popis                                                  | Poznámka                                                      |
| ---------------------------------------------------------- | ------------------------------------------------------ | ------------------------------------------------------------- |
| [CSO-321913](https://csas.atlassian.net/browse/CSO-321913) | FUNSEL - KONS new - kl. data změny                     |                                                               |
| [CSO-321914](https://csas.atlassian.net/browse/CSO-321914) | FUNSEL - KONS new - topUp - proces pro navýšení půjčky | Je tento nový proces vhodný pro TopUp?                        |
| [CSO-321937](https://csas.atlassian.net/browse/CSO-321937) | FUNSEL - KONS new - TDR - multi-klientská žádost       | Tohle vyvolalo velkou diskuzi jestli to bude vůbec realizovat |
