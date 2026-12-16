# Run log: CSO-314352 — Hide Back button on related application detail

## T1 — Hide Back button and show notice on related application detail

- **Branch:** feat/agent/CSO-314352-related-application-back-button
- **Inspect:** `git switch feat/agent/CSO-314352-related-application-back-button` · `git diff origin/master...feat/agent/CSO-314352-related-application-back-button`
- **Scope so far:** content items 1–4 and the first two bullets of item 5 done (on user request in steps). Item 5 Alert bullet and item 6 not started.
- **Setup change:** worktree under `~/IdeaProjects/copilot-worktrees` was blocked by the sandbox; on user request the branch is used directly in the main checkout (no worktree).
- **Commits:**
  - `8acfdb662e1` feat(csas-funsel): CSO-314352 Carry primary case id to related application detail (items 1–2)
  - `23b5f4a76ec` feat(csas-funsel): CSO-314352 Do not forward primary case id in desktop redirect (item 3)
  - `11b3fa425b1` feat(csas-funsel): CSO-314352 Hide back button on related application detail (item 4 + item 5 bullets 1–2; amended review fix, was `442a92d988c`)
  - `4591e6d01ce` refactor(csas-funsel): CSO-314352 Remove manual memoization from fresh case detail navigation (review fix)
- **Developer questions:**
  1. Q: Worktree creation blocked by sandbox — allow path? — A: (user) no worktree, use the branch directly in the main checkout.
  2. Q: `george-ui-generator` skill missing — use `frontend-implementation`? — A: yes.
  3. Q: Commit message fails commitlint sentence-case — capitalize `Carry`? — A: yes.
- **Code review findings (items 1–2):**
  - none — clean. Verified: `getCase()` is called only inside the callback; the hook's only consumer is `BankerDetailRelatedApplicationsSection` (case always loaded); `redirectToHandoverDestination` does not go through `getEnrichedState`, so item 3 will not strip `primaryCaseId` from this navigation; decisions.md respected.
  - Domain skills (`george-typescript-rules`, `george-development-guidelines`, `george-unit-tests`) read from the toolkit afterwards on user request and applied retroactively: clean (test cast `as ReturnType<typeof getCase>` on a partial mock is unavoidable, TS8).
- **Code review findings (item 3):**
  - none — clean (incl. domain skills TS/DG/UT). Test uses strict `toEqual`, so absence of `primaryCaseId` is asserted; developer confirmed the test failed before the fix.
  - Pre-existing, not part of this change: `FunselDesktopRedirectService.test.ts` uses `(x as Mock)` instead of `asMock()` (UT2).
- **Plan deviation (item 5):** page destructures `{ sourceApp, primaryCaseId }` from `useFunselDecodedParamsState()` instead of `handoverState.primaryCaseId` (rule TS14).
- **Code review findings (item 4 + item 5 bullets 1–2):**
  1. Minor inconsistency: `isRelatedApplication.test.ts` annotates `describe`/`it` callbacks with `(): void` (TS7 applied literally); only 2 of 293 test files in csas-funsel do this. — user: remove; fixed by amending the unpushed commit → `11b3fa425b1`.
  2. (raised by user) `useFreshCaseDetailNavigate` keeps `useCallback` although the hook was touched in `8acfdb662e1` — NO-MANUAL-MEMOIZATION says to remove it in touched code (React Compiler is enabled for csas-funsel; the only consumer does not need a stable reference). Architect's mistake: the item 1–2 task explicitly told the developer to keep it. — user: remove only in the touched hook; user's uncommitted inline comment on `primaryCaseId` dropped on user request; fixed in `4591e6d01ce` (re-reviewed: clean; lint, `csas-funsel:tsc`, `csas-funsel-shared-features:test` 813 tests passed).
  - Otherwise clean (TS/DG/UT/DS): logic matches the plan, helper not exported publicly, test in `__tests__`.
- **Verification (by developer):**
  - items 1–2: lint, `shared-csas-funsel-shared-data-access:tsc`, `csas-funsel:tsc`, `csas-funsel-shared-features:test` (813 tests) passed.
  - item 3: `shared-csas-funsel-shared-features:lint`, `:tsc`, `csas-funsel:tsc`, `shared-csas-funsel-shared-features:test` (423 tests) passed.
  - item 4 + 5: `csas-funsel-case-shared-pages:lint`, `csas-funsel:tsc`, `csas-funsel-case-shared-pages:test` (145 tests) passed.
- **Implementation:** n/a (not measured; two attempts interrupted/stopped on questions)
- **Code review:** n/a (done directly by FE-architect)

## Summary

- **Total implementation:** n/a
- **Plan creation:** n/a
