# Loans\_REST\_\_REL1307\_Nacteni\_souvisejicich\_zadosti

# [REST REL1307 Načtení souvisejících žádostí (loans/my/applications/{caseId}/relatedapplications.GET)](https://csas.atlassian.net/wiki/spaces/UL/pages/17008770/Loans_REST__REL1307_Nacteni_souvisejicich_zadosti)

REST služba vzniká na základě požadavku RB\_06450 – Úvěrový proces v aplikaci MZF (LR2018).

**Původní makro: set-color**. Makro bylo nahrazeno statickým výpisem původních parametrů.  
**color:** `#32cd32`  
**text:** `RB_06450`

## Stručný popis

Služba slouží k načtení souvisejících žádostí klienta.

Tato REST služba je potomkem [REST RSL1001 Obecný předek veřejných REST služeb](https://csas.atlassian.net/wiki/spaces/UL/pages/17008821/Loans_REST__REL1001_Obecny_predek_REST_sluzeb).

Popis Apiary: <https://cpsloansstoreapi.docs.apiary.io/#reference/application-suport/related-applications/get-related-applications>.

## UC kontext

**Původní makro: ea-diagram**. Makro bylo nahrazeno statickým výpisem původních parametrů.  
**imageName:** `NewWorld.Systems (BE).CPS.UseCase Model.REST.LoanSales.Sprava zadosti.RSL1307 Nacteni souvisejicich zadosti.RSL1307`

## Popis rozhraní služby


**Původní makro: ext-excel**. Makro bylo nahrazeno statickým výpisem původních parametrů.  
**fileName:** `/Analysis/INTEGRATION/MAPPING/CPS/CPS_Loans_REST_Services_STORE.xls`  
**sheets:** `relatedApplicationGet`  
**columns:** `1,2,3,4,5,6,7`  
**encoding:** `Windows-1250`  
**formatCell:** `true`


## Vstupní podmínky

Nemá vstupní podmínky.

## Scénář

### Hlavní scénář

1. Systém ověří, platnost zaslaných hodnot:
	
    - Systém ověří validnost kombinace vstupů:
    - Pokud je na vstupu číslo žádosti (tj. *caseId* `is not null`), pak je vyhledatelná žádost s požadovaným *caseId*.
		
        - Pokud není žádost nalezena, pak je nastaven chybový kód ERR.APPLICATION.NOTFOUND a scénář končí.
    - Pokud je na vstupu číslo žádosti (tj. *caseId* `is not null`), pak je na žádosti CLUID klienta v roli žadatel shodný s *cluid* na vstupu.
		
        - Pokud se neshodují, pak je nastaven chybový kód ERR.CLIENT.NOTFOUND.ONAPPLICATION a scénář končí.
    - Jinak systém pokračuje dalším bodem scénáře.
2. Systém ověří, zda existuje související žádost. Tedy je splněna alespoň jedna z následujících podmínek:
	
    1. Na aktuální žádosti (na vstupu) je finanční produkt KONS a zároveň existuje "nedokončená" žádost o primární produkt, která má vazbu na aktuální žádost.
    2. Na aktuální žádosti je finanční produkt jiný než KONS a zároveň existuje "nedokončená" žádost o KONS, která má vazbu na aktuální žádost.  

Pozn.: "Nedokončená" žádost = jiný stav žádosti od podepsané smlouvy a dále. Jedná se o stavy CERP, ZAKL, CZAKL, MZAKL.
3. Pokud existuje související žádost, pak systém data této žádosti načte a uloží je do nové kolekce *relatedApplications.application*.
	
    - Jinak pokud neexistuje žádná související žádost, tak systém nastaví chybový kód ERR.NO.APPLICATION.FOUND a UC končí.
4. Systém vrátí připravený výstup.

### Alternativní scénáře

REST služba nemá žádné alternativní scénáře.

## Algoritmy

REST služba neobsahuje složitější algoritmy.

## Implementace

TODO
