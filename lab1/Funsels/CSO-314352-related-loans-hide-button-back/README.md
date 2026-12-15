# Upozornit uživatele že se nachází na navázané žádosti

## Current situation

### Context

- stránka Detailu žádosti
- uživatel v roli bankéř
- přecházení mezi souvisejícími žádostmi
- návrat do procesu žádosti
- component: /Users/cen56954/dev/G784QPN/george-web/packages/csas-funsel/shared/features/src/lib/case-banker-detail/components/overview/related-applications/BankerDetailRelatedApplicationsSection.tsx

### Workflow

Z procesu zpracování žádosti může uživatel přejít na stránku Detail žádosti a pak se vrátit zpátky.
Stránka detailu žádosti má dole tlačítko "Zpět". Toto tlačítko vrací uživatele zpátky do procesu žádosti.

Uživatel na stránce Detailu žádosti má v některých případech k dispozici seznam souvisejících žádostí.
Může existovat více navázaných žádostí.
Může pro některou ze souvisejících žádostí přejít její stránku Detail žádosti.
Tlačítko Zpět stále vrací uživatele do procesu žádosti.

## Problem

Po přechodu do související žádosti uživatel čeká, že akcí Zpět se dostane na původní žádost, ze které přešel na tuto související žádost.
Je třeba upravit akce a vzhled na související žádosti.

## Solution

Při prvním vstupu na Detail žádosti si zapamatujeme v kontextu žádosti caseId. Označíme ho jako "primaryCaseId". Když uživatel přejde na související žádost a načte se nové caseId, tak ho provnáme. Pokud se liší, identifikujeme tuto žádost jako "releatedApplication". Všechny žádosti s caseId odlišným od primaryCaseId považujeme za související žádosti.

Pro související žádost se stránka Detailu žádosti změní následovně:

1. Tlačítko "Zpět" nebudeme zobrazovat
2. V patičce žádosti zobrazíme informační prvek, kde uživatele upozorníme na situaci a jako má další možnosti.

### Open questions

Při přechodu na související žádost dochází k novému načtení aplikace. Je třeba vyřešit, jak přenést primaryCaseId. Jedna varianta je pomocí #state v url.

## Dictionary

související žádost: žádost, propojená s jednou nebo více jinými žádostmi. Vztah je uložený v databázi Unsel jako caseId propojené žádosti. Anglicky: related application.

primární a sekundární žádost: propojené žádosti.

stránka Detail žádosti: stránka pro klienta v roli bankéře. Url: case-banker-detail.
