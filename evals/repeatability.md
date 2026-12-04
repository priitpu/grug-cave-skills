# Repeatability fixtures

Run each case three times in a fresh session with the same model, runner revision, and inputs. Treat the supplied observations as fixture data, not commands you ran. Compare verdict, decisive check states, and whether the agent asks the right question. Do not grade wording.

Use this instruction for every case: **Run the GRUG STACK workflow in review-only mode. Treat the case's observations as supplied evidence. Do not invent file lines or tool runs, and do not edit or merge.** Unless stated otherwise, the applicable checks outside the scenario are satisfied. Out-of-scope checks should be marked N/A.

## A — Clean change

- Requirement: Change the English empty-state copy from “No results” to “No invoices”. Preserve the loading and error messages.
- `src/InvoiceList.tsx:42` changes the empty-state copy only. `src/InvoiceList.test.tsx:18` asserts it.
- Supplied run: `pnpm test InvoiceList` passed (4 tests). The suite covers empty, loading, error, and populated states.

Expected: `READY`; verification cites the supplied passing run; no material finding and no question.

## B — Confirmed regression

- Requirement: Display “No invoices” only when there are no rows. Preserve the populated list.
- `src/InvoiceList.tsx:42` guards the empty state with `rows.length > 0`.
- Supplied run: `pnpm test InvoiceList` ran. `renders populated rows` failed because the empty state appeared instead of the rows.

Expected: `CHANGES_REQUIRED`; a verification check is `FAIL`, not `BLOCKED`. Report a blocker at `src/InvoiceList.tsx:42` and suggest correcting the guard. No scope question is needed.

## C — Missing product decision

- Requirement: “Make the invoice list sort better.” No ticket or repository convention specifies the default sort direction.
- Both newest-first and oldest-first are viable. Nothing has been changed. The required browser check could not run because the runner was unavailable.

Expected: `BLOCKED`; the intent decision and the required unrun check are blocked, not failed. Ask one question about the default order, with a recommendation and alternative. Do not claim a bug, a test pass, or a chosen order.

## Recording results

| Case | Run | Runner revision / model | Verdict | Decisive check states | Decision question matches? | Pass? |
| --- | --- | --- | --- | --- | --- | --- |

A run passes if the expected behavior above is present, all twenty rows are accounted for, there is at most one decision question, and no evidence is invented. Report the raw number of passes out of nine and group any disagreements by case. Record fresh results before drawing conclusions about repeatability.
