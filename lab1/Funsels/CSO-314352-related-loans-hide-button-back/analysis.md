# CSO-314352 — Related application detail: hide Back button — analysis and proposal

Source assignment: [README.md](./README.md). Related previous task (related applications list):
[../CSO-314352-related-loans-on-detail-page](../CSO-314352-related-loans-on-detail-page/).

## 1. Findings in the codebase

### Case banker detail page

- The page is `CaseBankerDetailPage`
  (`packages/csas-funsel/case/shared-pages/src/lib/case-banker-detail/CaseBankerDetailPage.tsx`).
  It is used by 5 product routes (`overdraft`, `building-savings-loan`, `construction-loan`,
  `credit-card`, `revolving-loan`), each passing `redirectAction={useCaseStepNavigate()}`.
- The **Back** button is the primary button of `FunselFooter` (`t('common.back')`). It calls
  `redirectAction`, i.e. it navigates to the process step of the **currently loaded case**.
- The button is already hidden when:
  `hideBackButton = isCancelState (applicationState === 'STOR') || handoverState.sourceApp`.
  The new rule extends this condition.
- The Soul app has its own detail page (`SoulCaseBankerDetailPage`) without the related
  applications section → out of scope.

### Navigation to a related application

- `BankerDetailRelatedApplicationsSection` → `useFreshCaseDetailNavigate().navigateToFreshCaseDetail`
  (`packages/csas-funsel/shared/features/src/lib/routing/hooks/useCaseDetailNavigate.ts`)
  → `redirectToHandoverDestination` (`FunselHandoverRedirectService.ts`).
- This is a **full app reload** with a **new** `#state=` built from scratch:
  `{ caseId, productId, interactionMode, idpOrigin, shellOrigin, destination: 'DETAIL' }`.
  Other fields of the current handover state are not carried over.
- On load `FunselBusinessInit` resolves status `NAVIGATE_TO_DETAIL`, loads the case by
  `state.caseId` (`getCases`) and navigates to `case-banker-detail`. From then on `getCase()`
  returns the related case, so **Back leads to the related case's process** — the reported problem.

### First entry to the detail from the process

- `useCaseDetailNavigate` performs an **in-app** navigation (no reload). The handover state
  stays unchanged, so it contains no information about a "primary" case.

### Handover state persistence

- `ParamStateService` (`@shared/csas-handover-state`) keeps the encoded state in
  `sessionStorage` and caches the decoded state. `redirectToHandoverDestination` calls
  `clearParamState()` before redirecting; the new `#state` replaces it.
- Consequence: any field added to the `#state` survives a page refresh within the tab and is
  per-tab (no cross-tab interference).

### Redirects to other applications

- `FunselDesktopRedirectService.getEnrichedState` forwards the decoded handover state to the
  target application and deletes only `destination` (DFM-203544).
- `FunselMobileRedirectService` does not delete `destination` (to be checked whether it forwards
  the decoded state at all).

## 2. Proposal

### 2.1 Carry `primaryCaseId` in the handover `#state`

- Add an optional field `primaryCaseId?: string` to `FunselExtendedHandoverState`
  (`packages/shared/csas-funsel-shared/data-access/src/models/funselExtendedHandoverState.ts`).
- **Do not store it on the first entry.** Derive it instead: if the state has no
  `primaryCaseId`, the current case _is_ the primary case. This avoids any extra storage and
  needs no change in the first-entry flow.
- In `navigateToFreshCaseDetail` add
  `primaryCaseId: primaryCaseId ?? getCase().id` (where `primaryCaseId` comes from
  `useFunselDecodedParamsState()`).
    - A → B: state of B gets `primaryCaseId = A`.
    - B → C (chain): `primaryCaseId` stays `A`.
    - B → A (back via the related list of B): `caseId === primaryCaseId` → A is primary again,
      Back is visible and leads to A's process.

### 2.2 Identify a related application

- A small pure helper next to the detail feature, e.g.
  `isRelatedApplication({ caseId, primaryCaseId }: { caseId: string; primaryCaseId?: string }): boolean`
  → `primaryCaseId !== undefined && primaryCaseId !== caseId`.
  (Simple primitive parameter types — decision 2026-10-09.)
- Optionally wrapped in a hook `useIsRelatedApplication()` that reads `getCase().id` and
  `useFunselDecodedParamsState().primaryCaseId`, so the page does not repeat the wiring.

### 2.3 Detail page changes (`CaseBankerDetailPage`)

- Extend: `hideBackButton = isCancelState || handoverState.sourceApp || isRelatedApplication`.
- When `isRelatedApplication`, render an informational element in the footer area (where
  `FunselFooter` is rendered) — a new small component, e.g.
  `BankerDetailRelatedApplicationNotice`, using GDS `Alert` (info), already used in
  `csas-funsel` (`RiskExceptionInfo`, `DocumentsSection`).
- New translation keys in `apps/csas-funsel/public/locales/{cs,en}/translation.*.json`
  under `app.bankerDetail.relatedApplicationNotice.*` (static keys).

### 2.4 Prevent leaking `primaryCaseId` to other applications

- In `FunselDesktopRedirectService.getEnrichedState` delete `primaryCaseId` next to
  `destination` — it only makes sense inside the detail flow and must not be forwarded to
  Angular Funsel or back to the source app.
- Check `FunselMobileRedirectService` for the same.

### 2.5 Alternatives considered (rejected)

| Alternative                                     | Why rejected                                                                                                                                      |
| ----------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| React context / Redux store                     | Lost on the full reload caused by the redirect.                                                                                                   |
| Dedicated `sessionStorage` key                  | Duplicates the existing handover mechanism; needs its own lifecycle/cleanup; stale value risk when the banker opens another case in the same tab. |
| New `destination` value (e.g. `RELATED_DETAIL`) | Cannot tell which case is primary in chains (A → B → C) and cannot recognise returning to A.                                                      |

### 2.6 Tests

- `useCaseDetailNavigate.test.ts`: `navigateToFreshCaseDetail` sets `primaryCaseId` from the
  current case when absent and preserves an existing one.
- Helper `isRelatedApplication`: undefined / equal / different `primaryCaseId`.
- `CaseBankerDetailPage`: Back hidden and notice shown for a related application; Back shown
  for the primary one (check whether a test file exists; otherwise add a focused one).
- `FunselDesktopRedirectService.test.ts`: `primaryCaseId` is removed from the forwarded state.

## 3. Preliminary task breakdown

One task, one branch `feat/agent/CSO-314352-related-application-detail` (prefix to be confirmed):

1. `feat(csas-funsel): carry primary case id when navigating to related application`
   — state model, `navigateToFreshCaseDetail`, helper, removal in redirect services, unit tests.
2. `feat(csas-funsel): hide back button and show notice on related application detail`
   — page change, notice component, translations, tests.

The final plan (with verification and mermaid overview) will be written once the open
questions are answered.

## 4. Open questions

1. **Notice content and "further options":** ✅ **Answered: a) text only.** No
   `primaryProductId` is needed in the state. Original options:
    - a) text only (e.g. "You are viewing a related application. To return to the original
      application, use its link in the Related applications section."),
    - b) text + button "Back to original application" → opens the primary case detail. This
      requires also carrying the primary `productId` (`primaryProductId`) in the state,
      because `navigateToFreshCaseDetail` needs it,
    - c) something else.
2. **Design:** ✅ **Answered: GDS `Alert` (info), no Figma.**
3. **Exact texts:** ✅ **Answered:**
    - cs: „Prohlížíte si související žádost. Na původní žádost se vrátíte přes seznam
      souvisejících žádostí.“
    - en: "You are viewing a related application. To return to the original application, use
      the related applications list."
4. **Scope:** ✅ **Answered:** only hide Back and show the `Alert`; no other actions are
   restricted.
5. **Soul app:** ✅ **Answered:** out of scope.
6. **Commit type:** ✅ **Answered:** `feat`.

## 5. Possible problems

1. Odkaz na původní žádost nemusí být v seznamu. Podle specifikace REL1307 se seznam filtruje podle produktu a stavu žádosti. To, že z A lze otevřít B, tedy nezaručuje návrat z B na A. Při A → B → C navíc plán zachová A jako původní žádost, ale nezaručí, že na ni C odkazuje.
   Solution: Tohle v první fázi nebudeme řešit. Zvážíme v budoucnu, že při této situaci upravíme zprávu pro uživatele.

2. Problem: Po návratu na A se může tlačítko Zpět ukázat, i když původně bylo skryté. Jedním z důvodů pro skrytí je vstup z jiné aplikace (sourceApp). Přechod mezi souvisejícími žádostmi podle analýzy tento údaj nepřenáší. Scénář A → B → A tak může změnit chování i na původní žádosti.
   Solution: Situace "jsem na sekundární (související) žádosti" přebíjí ostatní podmínky. Tlačítko Zpet v takové situaci nezobrazujeme.
