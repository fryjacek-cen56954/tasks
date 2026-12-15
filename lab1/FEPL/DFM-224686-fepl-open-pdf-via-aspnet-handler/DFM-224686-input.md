---
jira: DFM-224686
application: fepl
---

# DFM-224686 PDF funkcemi(?) v Exploreru nezobrazí obsah

## Popis chyby z produkce

Pokud je na žádosti přiloženo daňové přiznání, pak se nezobrazí jeho obsah, ale pouze prázdné stránky. Například žádost č. 2085030741.

## Opakování situace na testovacích prostředích

Stav žádosti: Schválit Credit Risk

Pozor, uživatel musí mít příslušnou roli.

Vyhledám v CPS na záložce "Žádost". Otevře se mi asp.net: https://10.190.22.41/CPS_LOANS_WEB/LoanSales/Pages/Application/Detail/ApplicationDetail.aspx?CaseId=1000586760&Token=LOANS6830#/

Dále na záložce Dokumenty mohu otevřít dokument, např:
https://10.190.22.41/CPS_LOANS_WEB/LoanSales/Pages/Application/Detail/DmsDocumentViewer.ashx?documentOid=4490945&caseId=1000586760
nebo
https://10.190.22.40/CPS_LOANS_WEB/LoanSales/Pages/Common/Application/UploadDocuments.aspx?CaseId=1001201723&Token=LOANS1055#/

Vyhledám v CPS na záložce "Úkol". Pak se mi otevře aplikace FEPL a to chci. Musím úkol převzít (nutno mít roli) a pak mohu zobrazit dokumenty.
Příklad: https://cdn-int.csint.cz/applications/fepl/backoffice/manual-exception-risk-approval?caseId=1001201723&workflowTaskCode=ManualExceptionRiskApproval&mode=RO&taskId=4864918

### Environment: PRS

Nasimulováno na PRS na žádosti 1000586760 přímo ve FEPLU na úkolu Schválení žádosti výjimka:
https://prs-cdn-int.csint.cz/applications/fepl/backoffice/manual-exception-risk-approval?caseId=1000586760&workflowTaskCode=ManualExceptionRiskApproval&mode=RO&taskId=400000003087906

Komponenta: Dodané dokumenty
