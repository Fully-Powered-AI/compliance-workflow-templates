# Compliance due list: a trial on its own example

- **Product:** Claude, run in Claude Code
- **Model:** Claude Sonnet 5.5 (model ID `claude-sonnet-5-5`), run by an agent that did not write the template.
- **Date:** 2026-12-01

The inputs are the template's own example: illustrative sample inputs, the settings, people list, policy export, control test export and attestation export shown under "What was supplied" in `public/example.md`. No client data was used.

I followed the instruction block and the output format in `member/template.md` on those inputs. I worked out the figures before I read the example's output, then compared the two.

## What came out

All nine sections and the closing line were produced. The substantial parts:

- **Inputs checked.** Policies: 7 rows, 1 left out (Draft: P-06), 6 in scope, all 6 on a list, 0 in record gaps only, 0 on no list, due after the window P-04 (2027-03-01). Control tests: 8 rows, 1 left out (T-106), 7 not left out; 5 on a list (T-101, T-102, T-103, T-105, T-108), 1 in record gaps only (T-107), 1 on no list (T-104). Attestations: 10 rows, 1 left out (Exempt, P-01 Staff E), 9 not left out: acknowledged 3, pending not yet due 2, pending past due 4; 4 on a list, 1 in record gaps only, 4 on no list. Window to 2026-12-30. Defaults used: none.
- **1. Policy reviews overdue.** P-03, 181 days past due; P-01, 10 days.
- **2. Policy reviews coming up.** P-02, in 15 days; P-07, in 30 days (due on the last day of the window).
- **3. Control tests overdue.** T-108, 60 days past due; T-102, 20 days.
- **4. Control tests coming up.** T-105, in 1 day; T-103, in 14 days.
- **5. Tested without the expected evidence.** T-101 (Missing); T-105 (Expired).
- **6. Attestations not acknowledged.** P-01: Staff B and Staff C, 30 days past due, Staff C marked not active. P-07: Staff D, 1 day past due. P-09 (policy not in the policy export): Staff F, 61 days past due. Staff E on P-07, due on the review date, is counted as pending not yet due and not listed.
- **7. No current owner.** P-04 (owner "Operations director", marked not active); P-05 (owner blank); T-108 (owner "Former IT contractor", not in the people list).
- **8. Record gaps.** P-05 with frequency "Annual"; T-107 with no next test due; P-02 Staff B acknowledged with no acknowledged date (row 8); P-09 not in the policy export (row 11). The other four lines read "none".
- **9. Questions.** 16 numbered questions: six on policies, five on tests (T-101, T-102, T-103, T-105, T-108) plus T-107, then four on attestations (P-01, P-02, P-07, P-09). Each asks for facts only. There were no look-alike owner spellings, so no question about them.

## What was observed

**Every required part was produced, and nothing told me to stop.** The headers matched, IDs were unique, every date was YYYY-MM-DD, every status was in a list, and no person was listed twice. The template's stop conditions did not apply to this example.

**Difference from the published example: none in the lists, counts or day figures.** Every ID, row number, day count, window end date and count on the "Inputs checked" lines matched the example. The one difference was in the questions. My first pass produced 15, because I overlooked T-107, a test that is only in record gaps. Step 12 says to ask one question for each test "in record gaps", so the example's 16 is correct. That was my slip, not an ambiguity in the template, and I added it when I compared.

**Facts not in the inputs: none** in either output. The questions use phrases such as "outside the platform", "has left" and "on track". These come from the template's question rules, not from the inputs, and they ask rather than assert.

**Ambiguities and weak spots in the template**

1. **Ties in the attestation order.** Step 8 says "most days first". Staff B and Staff C are both 30 days past due on P-01 and the template does not say how to order a tie. I kept the export's order, as the example does.
2. **Order inside "No current owner".** The template does not say how to order the items. The example, and I, put policies first and then tests, each by ID.
3. **Awkward wording in section 6.** The format reads "policy owner [owner, or "policy not in the policy export", ...]". For P-09 that prints "policy owner policy not in the policy export", which reads badly. The example prints it that way. The wording is a small defect in the format.
4. **"Due after the window" for items with no due date.** An item with a blank due date (P-05) has no date to print. I left it out of that line, as the example does. The template does not say so.
5. **Items on both a list and in record gaps.** P-05 is in section 7 and in record gaps, and counts as "on at least one list". The template is clear that a row in record gaps "still follows every other rule", but a reader could count P-05 as "in record gaps only". I counted it correctly only by reading step 11 closely.
6. **"Overdue" as a pending attestation status.** The default pending list includes "Overdue", while "Overdue" is also a not-done test status. The example does not exercise this, so I could not tell whether it caused trouble.
7. **The questions' limit on "on track".** The rules say a question asks for facts only, such as whether the work was done and where it is recorded. The example's question "Is the review on track for that date?" asks for a forecast, which is not in that list of fact types. It is mild, but it is the nearest thing to a question that is not about a recorded fact.
8. **A step reference that needs care.** Procedure step 11 says "output sections 1 to 7", and the numbered output sections do run 1 to 9. In the instruction block "Section 5" and "Section 6" refer to the output's sections and not to the procedure steps. They are right, but a reader could confuse them with the step numbers.

None of the template's fourteen proposed acceptance tests was run beyond what the example itself exercises. The example does not cover the stop conditions, the renamed column, the not-supplied export, the changed window, or the declining cases.

**Note, 2026-12-01, added after the trial.** After this trial, edits were made to the template, the example, the profile and the facts, and they were not run again. They changed: the four questions that asked whether something was "on track" now ask for the date the owner expects; the section 6 title now reads "still not acknowledged after the due date" and its group header wording was fixed, with a slot for a blank policy owner; ties in the attestation order follow export order; section 7 lists policies first, then tests, each by ID, and covers a test not left out; "due after the window" is stated to exclude items with no due date, which are in record gaps; and two record-gap lines were added for a test or attestation with the status Overdue whose due date is on or after the review date. The example now prints those two lines as "none". The output recorded above is as the run produced it.
