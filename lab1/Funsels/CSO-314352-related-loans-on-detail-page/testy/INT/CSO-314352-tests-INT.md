---
application: funsels
environment: INT
creation-date: 2026-12-14
feature: case banker detail
---

# Funsels CSO-314352 Tests on INT environment

## Michal Mozghovoi 8013-04-08-12.43.14.114586

žádost 1001195571 (PH, ZAMIF)
souviselící žádost: 1001195573 (KONS, CLOS)

![Spuštění DETAIL na INT](funsels-debug-1001195571.png)

### Otevřít Detail žádosti

1. Připravit state ve Funsels na Debug Page
    1. Otevřít Debug page pro klienta+produkt+číslo žádosti+destination

<https://cdn.csast.csas.cz/loan/debug?cluid=8013-04-08-12.43.14.114586&productId=PH&caseId=1001195571&destination=DETAIL&idpOrigin=MEP&tokenGeneration=skip>

    2. Otevřít Detail žádosti

V autentizované záložce prohlížeče:

<https://cdn.csast.csas.cz/loan/#state=eyJjYXNlSWQiOiIxMDAxMTk1NTcxIiwicHJvZHVjdElkIjoiUEgiLCJzaGVsbE9yaWdpbiI6IkRFU0tUT1AiLCJpZHBPcmlnaW4iOiJNRVAiLCJkZXN0aW5hdGlvbiI6IkRFVEFJTCIsImNoYW5uZWwiOiJHVUwiLCJzZWN0aW9uIjoiL2xvYW4vZGVidWcifQ==>

Nebo neautentizované a v Alfredovi si vygenerovat token a připojit ho k url jako &access_token=<TOKEN>

![Case banker detail, caseid 1001195571](funsels_case-banker-detail_caseid-1001195571.png)

## Tomáš Poulíček

INT
8015-03-02-11.37.08.834534
![Alfred INT 8015-03-02-11.37.08.834534](alfred_cluid-8015-03-02-11.37.08.834534.png)

žádost 1001201823 (KONS, STOR)
související žádost: 1001201824
