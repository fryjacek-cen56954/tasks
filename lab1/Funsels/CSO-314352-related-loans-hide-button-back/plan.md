# Plan: CSO-314352 — Hide Back button on related application detail

## 1. Assignment

On the banker case detail page (`case-banker-detail`) the banker can open the detail of a
**related application** from the "Related applications" section. Opening it reloads the app
with the related case. The **Back** button at the bottom of the detail then leads to the
process of the *related* case, while the banker expects to return to the *original* case.

Required behaviour:

- The case on which the banker first entered the detail is the **primary case**
  (`primaryCaseId`). Every detail opened with a different `caseId` is a **related application**.
- On a related application detail:
  1. the **Back** button is not shown,
  2. an informational `Alert` is shown in the footer area of the detail with the text
     „Prohlížíte si související žádost. Na původní žádost se vrátíte přes seznam
     souvisejících žádostí.“
- No other actions on the related detail are restricted. The Soul app is out of scope.

Full analysis and answered questions: [analysis.md](./analysis.md).

## 2. Inputs

- [README.md](./README.md) — original assignment (Czech).
- [analysis.md](./analysis.md) — codebase findings, proposal, rejected alternatives, answers to
  open questions.
- Previous task that introduced the related applications section:
  [../CSO-314352-related-loans-on-detail-page](../CSO-314352-related-loans-on-detail-page/).
- No Figma — the notice is a GDS `Alert` (info), as agreed with the user.

## 3. Implementation plan

- Carry `primaryCaseId` in the existing handover `#state` (persisted per tab in
  `sessionStorage` by `@shared/csas-handover-state`, survives the reload).
- Do not store anything on the first entry: a state **without** `primaryCaseId` means the
  current case is the primary one. When navigating to a related detail, set
  `primaryCaseId = state.primaryCaseId ?? currentCase.id` (keeps the original in chains
  A → B → C; returning B → A makes A primary again).
- A related application is `primaryCaseId !== undefined && primaryCaseId !== caseId`
  (pure helper next to the page).
- `CaseBankerDetailPage` hides Back and renders an info `Alert` for a related application.
- `primaryCaseId` is removed from the state forwarded to other applications by the desktop
  redirect (same as `destination`). Mobile redirect is not affected — the banker detail is
  never opened on a client device (`ERROR_DETAIL_ON_CLIENT_DEVICE`).

## 4. Task breakdown

### T1 — Hide Back button and show notice on related application detail

- **Order:** 1 (single task)
- **Branch:** `feat/agent/CSO-314352-related-application-back-button`, base `origin/master`
- **Worktree:** `~/IdeaProjects/copilot-worktrees/feat-agent-CSO-314352-related-application-back-button`
  created with
  `git worktree add --no-track -b feat/agent/CSO-314352-related-application-back-button <path> origin/master`
  (the branch must have no upstream), then `npm run g:i` in the worktree.

#### Content

1. **Handover state model** —
   `packages/shared/csas-funsel-shared/data-access/src/models/funselExtendedHandoverState.ts`:
   add optional `primaryCaseId?: string` with a short JSDoc in the style of the existing fields:
   the case on which the banker first entered the banker detail; set only when navigating to
   a related application detail; absent = the current case is the primary one.
2. **Navigation to a related detail** —
   `packages/csas-funsel/shared/features/src/lib/routing/hooks/useCaseDetailNavigate.ts`,
   `useFreshCaseDetailNavigate`:
   - read `primaryCaseId` from `useFunselDecodedParamsState()` (next to `interactionMode`,
     `idpOrigin`, `shellOrigin`),
   - pass `primaryCaseId: primaryCaseId ?? getCase().id` to `redirectToHandoverDestination`
     (`getCase` from `@shared/csas-funsel-shared/data-access`; the hook is only used on the
     detail page, where the case is always loaded). Call `getCase()` inside the callback, not
     during render.
3. **Do not forward `primaryCaseId`** —
   `packages/shared/csas-funsel-shared/features/src/lib/redirect/services/FunselDesktopRedirectService.ts`,
   `getEnrichedState`: add `delete enrichedState.primaryCaseId;` next to
   `delete enrichedState.destination;` and extend the existing DFM-203544 comment so it covers
   both fields (one comment, no new one).
4. **Helper** — new file
   `packages/csas-funsel/case/shared-pages/src/lib/case-banker-detail/utils/isRelatedApplication.ts`:
   ```ts
   export const isRelatedApplication = ({
       caseId,
       primaryCaseId,
   }: {
       caseId: string;
       primaryCaseId?: string;
   }): boolean => primaryCaseId !== undefined && primaryCaseId !== caseId;
   ```
   Simple inline parameter types, no `Pick<>` from DTOs, no comment.
5. **Page** —
   `packages/csas-funsel/case/shared-pages/src/lib/case-banker-detail/CaseBankerDetailPage.tsx`:
   - `const isRelated = isRelatedApplication({ caseId, primaryCaseId: handoverState.primaryCaseId });`
   - `hideBackButton = isCancelState || handoverState.sourceApp || isRelated`,
   - inside the `Card`, after `CardBody` (where `FunselFooter` is rendered), render
     `{isRelated && (<Alert variant={Alert.VARIANT.INFO} ...>{t('app.bankerDetail.relatedApplicationNotice')}</Alert>)}`
     using `Alert` from `@george-labs.com/design-system` (see
     `packages/csas-funsel/shared/smart-ui/src/lib/components/risk-exception/RiskExceptionInfo.tsx`
     for usage). Keep spacing consistent with the footer (GDS spacing utility classes, no
     inline styles). No new component.
6. **Translation** — `apps/csas-funsel/public/locales/cs/common.cs.json`, under
   `app.bankerDetail` (sibling of `relatedApplicationsSection`):
   `"relatedApplicationNotice": "Prohlížíte si související žádost. Na původní žádost se vrátíte přes seznam souvisejících žádostí."`
   (the app has only the `cs` locale; do not create `en`).

#### Rules to respect (from decisions and Coding Rules)

- Simple primitive parameter types instead of `Pick<>` from API DTOs (also for return and
  local types).
- No comments that only restate the function name or reference the specification.
- Static translation keys via `t` from `@luna/i18n` (STATIC-TRANSLATION-KEY); no inline
  styles (NO-INLINE-STYLES); no manual memoization (NO-MANUAL-MEMOIZATION).

#### Commit plan

1. `feat(csas-funsel): CSO-314352 carry primary case id to related application detail`
   — content items 1–3 + tests:
   - `packages/csas-funsel/shared/features/src/lib/routing/hooks/__test__/useCaseDetailNavigate.test.ts`
     (`useFreshCaseDetailNavigate`): sets `primaryCaseId` to the current case id when the
     state has none; preserves an existing `primaryCaseId`.
   - `packages/shared/csas-funsel-shared/features/src/lib/redirect/services/__tests__/FunselDesktopRedirectService.test.ts`:
     `primaryCaseId` is not present in the forwarded state.
2. `feat(csas-funsel): CSO-314352 hide back button on related application detail`
   — content items 4–6 + test
   `packages/csas-funsel/case/shared-pages/src/lib/case-banker-detail/utils/__tests__/isRelatedApplication.test.ts`
   (no `primaryCaseId` → false; equal → false; different → true).

Follow the commit message convention of `git-commit-workflow` (Jira key placement). Never push.

#### Verification

- Lint:
  `pnpm nx run-many -t lint -p csas-funsel-shared-features csas-funsel-case-shared-pages shared-csas-funsel-shared-features shared-csas-funsel-shared-data-access`
- Types: `pnpm nx run shared-csas-funsel-shared-features:tsc`,
  `pnpm nx run shared-csas-funsel-shared-data-access:tsc`, `pnpm nx run csas-funsel:tsc`
- Unit tests:
  `pnpm nx run-many -t test -p csas-funsel-shared-features csas-funsel-case-shared-pages shared-csas-funsel-shared-features`
- Acceptance criteria (manual / reviewer check of the logic):
  - entering the detail from the process (state without `primaryCaseId`) → Back shown, no Alert;
  - detail of a related application → Back hidden, info Alert shown;
  - chain A → B → C → `primaryCaseId` stays A;
  - B → A via related list → Back shown again, no Alert;
  - redirect to another app from the detail → `primaryCaseId` not forwarded.

## 5. Overview

```mermaid
flowchart LR
    start([Plan approved]) --> T1["T1: Hide Back button and show notice<br/>feat/agent/CSO-314352-related-application-back-button"]
    T1 --> review["george-code-review + decisions check"]
    review -->|findings| T1
    review -->|clean| done([Report to user])
```
