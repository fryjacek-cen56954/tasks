---
created: 2026-12-16
applications: [unsel, funsels]
analyst: Pavel Kvita
---

# Refinement k CSO-323080 Nová KONS - bonusová sazba

## Inputs

Jira: https://csas.atlassian.net/jira/browse/CSO-323080
Parent task Jira: https://csas.atlassian.net/jira/browse/CSO-322861

### Copy from Jira CSO-323080 2026-12-16

Popis

Já, jako zástupce Business, chci spustit novou časově limitovanou propozici pro konsolidaci s externími závazky.

Motivace:

Abychom se přiblížili cenově agresivní konkurenci a byli stále volbou pro naše i nové klienty, chceme spustit novou časově omezenou akci, která klientovi po splnění podmínek zajistí garantovanou maximální bonusovou sazbu (sazbu po odpuštění splátek) ve výši 5,9 %. Kontraktuální sazba (před odpuštěním splátek) bude dopočtena tak, aby výsledná bonusová sazba byla co nejblíže sazbě 5,9% a za žádných okolností ji nepřekročila.

Podmínky akce:

Sazba bude platit pro všechny žádosti o produkt konsolidace, kde bude zahrnut minimálně jeden externí závazek (částka k doplacení externích závazků bude > 0), nebude zahrnut žádný interní závazek (částka k doplacení interních závazků bude = 0) a celková výše nových peněz pro banku (tzv. FreshMoney) musí být minimálně 300 000 Kč.

Akce platí pro všechny druhy splatnosti a pro všechny kanály v definovaném časovém období, které bude upřesněno konfigurací.

### Copy from Jira CSO-322861 2026-12-16

Chceme spustit novou časově limitovanou propozici pro externí konsolidaci.

Abychom se přiblížili cenově agresivní konkurenci a byly stále volbou pro naše i nové klienty, tak chceme spustit akční garantovanou maximální sazbu 5,9 %. Stále platí zachování principu odpuštění splátek a tato sazba je po odpuštění splátek (bonusová).

Sazba bude platit pro všechny externí konsolidace, které se budou skládat z minimálně jednoho externího závazku a peněz navíc (TOP UP) a zároveň v nich nebude interní závazek. Zároveň minimální hodnota této půjčku musí být 300 000 Kč.

Platí pro všechny druhy splatnosti a pro všechny kanály.

## Introduction

Speaker: Pavel Kvita

KONS pouze s externími závazky. Nic k doplacení interních závazků. Celková částka více jako 300 000Kč.
Dříve jsme vypínali odpuštšní splátek, nyní nevypneme.
Bude k tomu kampaň pro veřejnost.
Budeme upravovat Product Page apod.

Pojmy: bonusová a kontraktuální sazba.
Pošleme Xpress kontraktuální sazbu a snažíme se odhadnout bonusovou sazbu.

Použijeme naming z loňské kampaně. Ten použijeme i pro kalkulaci na webu.
Xpress: systém pro výpočet sazeb a limitů klienta.

Pojmy: modelace proporcionální a neproporcionální. Viz záznam schůzky.

## Backend

Pomocné služby k odhadu bonusové sazby z kontraktuální sazby.
Autor: Lukáš Zouzal

## Q/A

1. Kdo určí a potvrdí kontraktuální a bonusovou sazbu? Kdo dopočítá vstupní kontraktuální sazbu pro Xpress a může ji Xpress změnit? Kdo ověří, že bonusová sazba vypočtená z kontraktuální sazby skutečně použité v nabídce nepřekročí 5,9 %? Jak FE pozná, že jde o potvrzenou sazbu, a ne pouze o odhad?

2. Jaké konkrétní texty/naming z loňské kampaně použijeme (odkaz)? Které obrazovky budeme měnit a co na každé zobrazíme: obecné podmínky kampaně, předběžnou kalkulaci, nebo individuální nabídku? Ví webová kalkulačka FreshMoney a skladbu závazků, aby určila nárok? Pokud ne, jak zajistíme, že texty pouze popíšou podmínky kampaně a nebudou naznačovat, že konkrétní klient už na sazbu dosáhl? Rozlišit bonusovou sazbu nejvýše 5,9 % po splnění podmínek od kontraktuální sazby a nepoužívat nepodmíněné tvrzení „dostanete 5,9 %“.

3. BE / business: ověření stropu. Kde a s jakou přesností se ověřuje ≤ 5,9%? Co se stane, pokud pro některou splatnost nebo kombinaci parametrů nelze sestavit nabídku splňující strop? Zobrazení 5,9 % po zaokrouhlení samo o sobě splnění garance nedokazuje.

4. Klient otevře rozpracovanou žádost (založenou během kampaně) po skončení kampaně. Má stále nárok?

5. Q: Klient přidá interní závazek během přepočtu. Má stále nárok? A: Ne. Přepočítá se varianta KONS a pro bonusovou sazbu nesplní podmínky.
