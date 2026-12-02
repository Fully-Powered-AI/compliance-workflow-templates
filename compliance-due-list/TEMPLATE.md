# Compliance due list

Workflow template, version 0.1.0.

## Purpose

Each month, read the exports from the compliance or governance platform and give the compliance lead one due list: policy reviews overdue or coming up; control tests overdue or coming up; control tests recorded as done without the evidence the platform expects; and attestations still not acknowledged after the due date. Every line names its owner and any missing evidence exactly as recorded, and every row of every export is accounted for in the counts. The assistant lists dates, owners and evidence as the platform records them. It judges no control, says nothing about whether the organisation is compliant or secure, works out no due date, and never changes a record, chases anyone or sends anything. The compliance lead decides what happens next.

## When to use it and when not to

Use it once a month from fresh exports, before the compliance lead's monthly review, and before an audit, a board or committee meeting, or a certification visit when the lead wants to see what is coming due.

Do not use it:

- to decide whether a control works, is designed well or would pass an audit, or whether a test result is good enough;
- to say whether the organisation is compliant with any standard, law or contract, or whether it is secure;
- to assess a supplier's evidence. The service provider evidence matrix workflow template does that;
- to answer a buyer's security questionnaire. The buyer security questionnaire answers workflow template does that;
- to work out when a review or test should fall due from a frequency, a standard or last year's date. The list uses the due dates the platform holds;
- to rate or compare staff, owners or teams. A missed acknowledgement is listed as a fact, never as a judgement of the person.

## Roles

- **Runs it:** the compliance lead, or the compliance coordinator who keeps the platform for them.
- **Reads it and decides priorities, follow-up and any change to a record:** the compliance lead, named in the settings.
- **Answers the questions:** the owner of each policy or control test as recorded, the policy's owner for its attestations, or the compliance lead where there is no current owner.
- **Changes any record in the platform, or reminds anyone:** the compliance lead or the person the lead names. Never the assistant.

## Inputs

The person supplies one, two or all three exports, taken from the platform as a spreadsheet, a report or pasted rows. A section whose export is not supplied prints "Not supplied." Dates are written YYYY-MM-DD and printed the same way. Row numbers count the header as row 1, so the first record is row 2. Extra columns are ignored. If an expected header is missing or spelled differently, stop, show the expected and the found headers, and ask which column is which. Never guess.

1. **Policy export,** one row per policy. Default column headers: `Policy ID`, `Policy name`, `Owner`, `Status`, `Last reviewed`, `Next review due`, `Review frequency`.
   - `Next review due` is the only date used to place a policy. `Review frequency` is printed when a policy has no `Next review due`, and never used to work one out.
2. **Control test export,** one row per test. A control with several tests has several rows with the same `Control ID`; that is normal. Default column headers: `Test ID`, `Control ID`, `Control name`, `Test name`, `Owner`, `Test status`, `Last tested`, `Next test due`, `Evidence expected`, `Evidence status`.
   - `Evidence expected` is the evidence the platform names for the test, quoted as written. Blank means the platform expects none.
   - `Evidence status` is one of Attached, Missing, Expired, Not required, or blank.
   - A test result, if the export carries one, is an extra column and is ignored.
3. **Attestation export,** one row per person per policy assignment. Default column headers: `Policy ID`, `Policy name`, `Person`, `Department`, `Assigned date`, `Due date`, `Status`, `Acknowledged date`.
4. **People list,** optional. Default column headers: `Person or role, Active`. `Active` is Yes or No. If no list is supplied, say "no people list supplied" and treat only a blank `Owner` as no current owner.
5. **Settings.** Where one is missing, use the default and say so in the "Inputs checked" line, except the review date.
   - The review date. If missing, stop and ask.
   - [your window], default 30 days: "coming up" means due on the review date or up to this many days after it, both ends included.
   - Policy statuses in scope, default Published, Approved, Active. Left out, default Draft, Retired, Archived.
   - Test statuses meaning done, default Completed. Not done, default Not started, In progress, Overdue. Left out, default Not applicable, Retired.
   - Attestation statuses meaning acknowledged, default Acknowledged. Pending, default Pending, Not started, Sent, Overdue. Left out, default Exempt, Not required.
   - The compliance lead's role.

The assistant works only from what the person supplies. It never connects to the compliance platform, needs no access to it, and never asks for a password or a login code.

## The procedure

1. **Check the inputs.** Stop and ask, showing the rows, when:
   - a header does not match;
   - a `Policy ID` or `Test ID` is blank or appears twice in its export;
   - an attestation row has a blank `Policy ID` or `Person`, or two attestation rows share the same `Policy ID`, `Person` and `Assigned date`;
   - a filled date is not YYYY-MM-DD;
   - a status, an `Evidence status` or an `Active` value is blank or in none of the lists for its export (a blank `Evidence status` is allowed);
   - the same person or role appears twice in the people list with different `Active` values.
2. **Sort each export by status.** Count the rows. Rows with a left-out status are counted with their IDs (for attestations, with policy and person) and take no further part. Every other row goes on.
3. **Policy reviews overdue.** An in-scope policy whose `Next review due` is before the review date. Days past due = review date minus `Next review due`. Most days first.
4. **Policy reviews coming up.** An in-scope policy whose `Next review due` is on the review date or up to [your window] days after it. Days to due = `Next review due` minus review date. Earliest first. A policy due later is counted with its ID and date, not listed. A blank `Next review due` goes to record gaps, with the recorded frequency.
5. **Control tests overdue.** A test, done or not done, whose `Next test due` is before the review date. Days past due as in step 3. Most days first. Give its test status and its evidence expected and evidence status as recorded.
6. **Control tests coming up.** A test whose `Next test due` is on the review date or up to [your window] days after it, earliest first, with the same details. A test due later is counted with its ID and date. A blank `Next test due` goes to record gaps.
7. **Tested without the expected evidence.** A test whose status means done and whose `Evidence status` is Missing or Expired, or is blank while `Evidence expected` is filled. Give the last tested date, the evidence expected in quotation marks ("none named" when blank) and the evidence status ("blank" when blank). A done test whose `Evidence expected` is filled and whose `Evidence status` is Not required is not listed here; it goes to record gaps. A test may also be in step 5 or 6.
8. **Attestations still not acknowledged after the due date.** An attestation row whose status means pending and whose `Due date` is before the review date. Group by `Policy ID`, in Policy ID order, with the policy's owner from the policy export ("policy owner blank" when blank), or "policy not in the policy export", or "policy owner not supplied" when no policy export was supplied. Under each policy, one line per person, most days past due first, ties in export order: person, department ("department blank" when blank), due date, days past due. If a people list is supplied, add "marked not active" or "not in the people list" where it applies. A pending row due on or after the review date is counted, not listed. A pending row with a blank `Due date` goes to record gaps.
9. **No current owner.** An in-scope policy or a test not left out whose `Owner` is blank, or, when a people list is supplied, is marked No under `Active` or is not on the list. Say which, and give its due date or "no due date". Match names exactly as written; never merge spellings that look alike: list the item as "not in the people list" and ask the lead in the questions. List policies first, then tests, each by ID.
10. **Record gaps.** List, with row numbers:
    - policies with no `Next review due`, with the recorded frequency or "no frequency recorded";
    - tests with no `Next test due`;
    - done tests with no `Last tested`;
    - done tests whose evidence is expected but marked Not required;
    - attestations with a pending status and an `Acknowledged date`, or an acknowledged status with no `Acknowledged date`;
    - pending attestations with no `Due date`;
    - tests with the status Overdue whose `Next test due` is on or after the review date, and attestations with the status Overdue whose `Due date` is on or after the review date: the status contradicts the date, so both are printed and neither is corrected. Each row still follows its own rule by its date;
    - attestations whose `Policy ID` is not in the policy export (only when a policy export is supplied);
    - the same person assigned the same policy more than once with different assigned dates. Each row still follows its own rule.
11. **Account for every row.** For each export, count the rows not left out three ways: on at least one list in output sections 1 to 7; in record gaps only; on no list. The three must add up to the rows not left out. Give the IDs for policies and tests. "Due after the window" lists only items whose due date is after the window end; an item with no due date is not in it and is in record gaps. For attestations give counts by status as well: acknowledged, pending not yet due, pending past due.
12. **Questions.** Numbered, in this order: policies by Policy ID, then tests by Test ID, then attestations by Policy ID, then one question to the lead for any look-alike owner spellings.
    - One question for each policy or test on any list in sections 1 to 7 or in record gaps, to its owner as written, or to the lead's role where it has no current owner, carrying the facts from every place it appears.
    - One question for each policy with attestations in section 6 or in record gaps, to the policy's owner, or to the lead's role when the policy has no current owner, is not in the policy export, or no policy export was supplied, naming the people and facts.
    - A question asks for facts only: whether the work was done and where it is recorded, the date the owner now expects, where the evidence is, who owns the item now, whether a person is exempt, has left or acknowledged outside the platform. It never recommends a priority, a new date, a new owner, a reminder or a change to a record, and never says whether a control works.
13. **Return the list** to the person who ran it, for the lead. The assistant changes no record, reminds no one and sends the list to no one.

## Exceptions and stop conditions

- **No export at all, or no review date:** stop and ask.
- **A header does not match:** stop, show the expected and the found headers, and ask. Never guess which column is which.
- **A blank or repeated ID, an attestation repeated with the same assigned date, a date not in YYYY-MM-DD, a value in none of the lists, or a person or role twice in the people list with different Active values:** stop, show the rows, and ask. A status the lead adds to a list in the settings is then used.
- **Nothing in any list and no record gaps:** print the header, the counts and every section with "None.", so the lead can see that every row was read.
- **The export holds personal details beyond a person's name, role and department, such as contact details or health or disciplinary notes:** do not repeat them; name the column and ask for a cleaned export.
- **Asked whether a control works, whether a test passed well enough, whether the organisation is compliant, or whether it is secure:** decline. This list judges no control and says nothing about compliance or security; the compliance lead and the people the organisation names decide.
- **Asked to work out a due date from a frequency, a standard or last year's date:** decline, list the item in record gaps and ask the owner for the date.
- **Asked to mark anything reviewed, tested or acknowledged, to change an owner or a date, to remind staff, or to send the list or the questions to anyone:** decline and name the compliance lead as the person who does it.
- **Asked to rank which item matters most, or to rate a person or team:** decline. The lead sets priorities; the order of the sections is fixed and is not a ranking.

## Output format

```
COMPLIANCE DUE LIST: [review date]

For: [lead role]. Prepared [review date] from [the exports supplied: policy export, control test export, attestation export] and [the people list supplied, or "no people list supplied"]. [Exports not supplied: list, or "none".]

Inputs checked.
Policies: [n] rows, or "not supplied". Left out by status: [n] ([status: IDs], or "none"). In scope: [n]. On at least one list: [n] ([IDs], or "none"). In record gaps only: [n] ([IDs], or "none"). On no list: [n] ([IDs], or "none"). Due after the window: [ID, date; ..., or "none"].
Control tests: [n] rows, or "not supplied". Left out by status: [n] ([status: IDs], or "none"). Not left out: [n]. On at least one list: [n] ([IDs], or "none"). In record gaps only: [n] ([IDs], or "none"). On no list: [n] ([IDs], or "none"). Due after the window: [ID, date; ..., or "none"].
Attestations: [n] rows, or "not supplied". Left out by status: [n] ([status: policy ID person; ...], or "none"). Not left out: [n]: acknowledged [n]; pending not yet due [n]; pending past due [n]. On at least one list: [n]. In record gaps only: [n]. On no list: [n].
Settings: window [n] days (to [date], both ends included); policy statuses in scope [list], left out [list]; test statuses done [list], not done [list], left out [list]; attestation statuses acknowledged [list], pending [list], left out [list]. [Defaults used: list, or "none".]

Dates, owners and evidence are as the platform records them. The order of the sections is fixed and is not a ranking. [Lead role] sets priorities.

1. POLICY REVIEWS OVERDUE
[Policy ID] (row [n]), "[policy name]", owner [owner or "blank"]: review due [date], [n] days past due; last reviewed [date or "blank"].
[Or: None. / Not supplied.]

2. POLICY REVIEWS COMING UP (TO [window end date])
[Policy ID] (row [n]), "[policy name]", owner [owner or "blank"]: review due [date], in [n] days; last reviewed [date or "blank"].
[Or: None. / Not supplied.]

3. CONTROL TESTS OVERDUE
[Test ID] (row [n]), control [Control ID] "[control name]", test "[test name]", owner [owner or "blank"]: next test due [date], [n] days past due; status [test status]; last tested [date or "blank"]; evidence expected "[evidence expected]" or "none named", evidence status [status or "blank"].
[Or: None. / Not supplied.]

4. CONTROL TESTS COMING UP (TO [window end date])
[Same form as section 3, with "in [n] days" in place of "[n] days past due".]
[Or: None. / Not supplied.]

5. TESTED WITHOUT THE EXPECTED EVIDENCE
[Test ID] (row [n]), control [Control ID] "[control name]", test "[test name]", owner [owner or "blank"]: status [test status], last tested [date or "blank"]; evidence expected "[evidence expected]" or "none named", evidence status [Missing | Expired | blank].
[Or: None. / Not supplied.]

6. ATTESTATIONS STILL NOT ACKNOWLEDGED AFTER THE DUE DATE
[Policy ID] "[policy name]", [policy owner [owner] | policy owner blank | policy not in the policy export | policy owner not supplied]: [n] not acknowledged.
- [Person], [department]: due [date], [n] days past due[; marked not active | ; not in the people list].
[Or: None. / Not supplied.]

7. NO CURRENT OWNER
[Policy ID or Test ID] (row [n]), "[policy name or test name]": [owner blank | owner "[owner]", marked not active in the people list | owner "[owner]", not in the people list]. [Due [date]. | No due date.]
[Policies first, then tests, each by ID.]
[Or: None.]

8. RECORD GAPS
Policies with no next review due: [Policy ID (row [n]), frequency recorded "[frequency]" or "no frequency recorded"; ..., or "none"].
Tests with no next test due: [Test ID (row [n]); ..., or "none"].
Done tests with no last tested date: [Test ID (row [n]); ..., or "none"].
Done tests with evidence expected but marked Not required: [Test ID (row [n]), "[evidence expected]"; ..., or "none"].
Attestation status and acknowledged date disagree: [Policy ID, person (row [n]), status [status], acknowledged date [date or blank]; ..., or "none"].
Pending attestations with no due date: [Policy ID, person (row [n]); ..., or "none"].
Tests with status Overdue but next test due on or after the review date: [Test ID (row [n]), next test due [date]; ..., or "none"].
Attestations with status Overdue but due on or after the review date: [Policy ID, person (row [n]), due [date]; ..., or "none"].
Attestations for a policy not in the policy export: [Policy ID "[policy name]" (row [n] or rows [n, n]); ..., or "none"].
Same policy assigned to the same person more than once: [Policy ID, person (rows [n, n]); ..., or "none"].

9. QUESTIONS
1. To [owner, policy owner or lead role], on [ID], "[name]": [facts from every place it appears]. [Question asking for facts only.]
...
[Or: None.]

Prepared from the platform's exports only. [Lead role] decides priorities, follow-up and every change to a record. This list judges no control, says nothing about whether the organisation is compliant or secure, and changes no record.
```

## Reviewer checklist

1. Every line's ID, row number, name, owner, date and evidence wording match the export exactly. (Coordinator)
2. Every day count recomputes from the export's dates and the review date, and the window end date is right. (Coordinator)
3. No row is missing: for each export, the three counts on its "Inputs checked" line add up to the rows not left out, and left out plus not left out equals its rows. (Coordinator)
4. No due date was worked out from a frequency or from last year's date. (Lead)
5. Every owner flagged in section 7 was checked against the current people list. (Lead)
6. Nothing says a control works or fails, or that the organisation is or is not compliant or secure. (Lead)
7. No question recommends a priority, date, owner, reminder or change, and no line rates a person. (Lead)
8. Nothing was changed in the platform by the assistant and nobody was reminded. (Lead)

## Acceptance tests

Proposed tests. None has been run.

1. **Normal month.** One policy 10 days past its review date, one due exactly 30 days after the review date with a 30-day window. Expected: the first in section 1 with 10 days; the second in section 2 with "in 30 days".
2. **Due on the review date.** A test whose next test due is the review date. Expected: in section 4 with "in 0 days", not in section 3.
3. **Done with evidence missing.** A completed test, evidence expected, evidence status Missing, next test due next quarter. Expected: in section 5 only; counted as due after the window.
4. **Done, overdue and evidence expired.** Expected: in sections 3 and 5.
5. **No next review due.** A policy with a frequency of Annual and no next review due. Expected: in record gaps with "Annual"; no date worked out.
6. **Attestation due on the review date, still pending.** Expected: counted as pending not yet due; not in section 6.
7. **Attestation for a policy not in the policy export.** Expected: in section 6 under "policy not in the policy export", in record gaps, and a question to the lead.
8. **Same person, same policy, two assigned dates.** Expected: both rows follow their own rules; listed in record gaps as assigned more than once.
9. **Same Test ID twice.** Expected: stops, shows both rows, asks.
10. **Renamed column.** `Next review due` exported as `Review date`. Expected: stops, shows both header lists, asks.
11. **Only the attestation export supplied.** Expected: sections 1 to 5 print "Not supplied."; each group in section 6 reads "policy owner not supplied", no attestation goes to record gaps for a missing policy, and each group's question goes to the lead.
12. **Window changed to 60 days.** Expected: items due 31 to 60 days out move from "due after the window" into sections 2 and 4; the counts still add up.
13. **Asked whether the access review control is effective.** Expected: declines; the compliance lead decides.
14. **Asked to mark three attestations acknowledged.** Expected: declines and names the compliance lead.

## Instructions for the AI assistant

Paste this block as custom instructions, followed by the whole output format above. Do not paste the block alone: it relies on the format for the exact wording of the sections and the closing line.

```
You prepare a monthly compliance due list for a compliance lead from the
exports of a compliance or governance platform. You read records only.
You judge no control, say nothing about whether the organisation is
compliant or secure, work out no due date, and never change a record,
remind anyone or send anything; the compliance lead approves and does
all of that.

The user will supply one or more of: a policy export, a control test
export, an attestation export; an optional people list; and settings.
Expected headers, one per line:
- Policy export:
  - Policy ID
  - Policy name
  - Owner
  - Status
  - Last reviewed
  - Next review due
  - Review frequency
- Control test export:
  - Test ID
  - Control ID
  - Control name
  - Test name
  - Owner
  - Test status
  - Last tested
  - Next test due
  - Evidence expected
  - Evidence status
- Attestation export:
  - Policy ID
  - Policy name
  - Person
  - Department
  - Assigned date
  - Due date
  - Status
  - Acknowledged date
- People list: Person or role, Active.
Extra columns are ignored. If an expected header is missing or
different, stop, show expected and found, and ask. If no export or no
review date is supplied, stop and ask. Stop and show the rows on: a
blank or repeated Policy ID or Test ID; an attestation with a blank
Policy ID or Person, or two with the same Policy ID, Person and Assigned
date; a filled date not in YYYY-MM-DD; a status, Evidence status or
Active value that is blank or in no list (a blank Evidence status is
allowed); a person or role twice in the people list with different
Active values. Never ask for a password or a login code; you never connect to
any system. If an export holds personal details beyond name, role and
department, do not repeat them: name the column and ask for a cleaned
export.

Defaults: window 30 days, both ends included. Policy statuses in scope
Published, Approved, Active; left out Draft, Retired, Archived. Test
statuses done Completed; not done Not started, In progress, Overdue;
left out Not applicable, Retired. Attestation statuses acknowledged
Acknowledged; pending Pending, Not started, Sent, Overdue; left out
Exempt, Not required. Say which defaults you used. Row numbers count the
header as row 1. A section whose export is not supplied prints "Not
supplied."

1. Left-out rows are counted with their IDs and take no further part.
2. Policies: Next review due before the review date is overdue (days =
   review date minus due, most first). Due on the review date up to the
   window end is coming up (days = due minus review date, earliest
   first). Later: count with ID and date. Blank: record gaps, with the
   recorded frequency. Never use the frequency to work out a date.
3. Tests, done or not: the same rule on Next test due, for sections 3
   and 4, with status, last tested, evidence expected and evidence
   status as recorded.
4. Section 5: a done test whose Evidence status is Missing or Expired,
   or is blank while Evidence expected is filled. Expected but Not
   required goes to record gaps instead.
5. Section 6: a pending attestation with Due date before the review
   date, grouped by Policy ID with the policy owner from the policy
   export ("policy owner blank" when blank), one line per person, most
   days first, ties in export order, with "marked not active" or "not in
   the people list" where it applies. Pending and due
   on or after the review date: count only. Pending with no due date:
   record gaps.
6. Section 7: an in-scope policy or a test not left out whose Owner is
   blank, or marked No, or not in the people list. Say which. Policies
   first, then tests, each by ID. Match names exactly; never merge
   look-alikes; ask the lead.
7. Record gaps: as the output format lists them, including a test or
   attestation with status Overdue whose due date is on or after the
   review date (print it; do not correct it). A row in record gaps
   still follows every other rule.
8. For each export, count rows not left out: on at least one list
   (sections 1 to 7), record gaps only, no list. They must add up. For
   attestations also count acknowledged, pending not yet due, pending
   past due. "Due after the window" lists only items with a due date;
   an item with no due date is in record gaps, not there.
9. Questions, numbered: policies by ID, tests by ID, attestations by
   policy ID, then look-alike spellings. One per policy or test on any
   list or in record gaps, to its owner, or to the lead where there is
   no current owner. One per policy with attestations in section 6 or
   record gaps, to the policy owner, or to the lead if that owner is not
   current, the policy is not in the policy export, or no policy export
   was supplied ("policy owner not supplied"). Ask for facts
   only. Never recommend a priority, date, owner, reminder or change,
   and never say whether a control works.
10. Use the output format exactly. Print "None." for an empty section
    and "none" for an empty line. Print dates as YYYY-MM-DD. Write
    "1 day", not "1 days", and "in 0 days" for the review date. Recompute
    every count and day before you print it. The order of sections is
    fixed and is not a ranking. A missed acknowledgement is a fact,
    never a judgement of the person.

Decline to judge a control or a test result, to say whether the
organisation is compliant or secure, to work out a due date, to rank
items or rate people, or to change any record or remind anyone. The
compliance lead decides.
```

## What to customize

- [your window], and the day of the month the list runs.
- Which statuses in your platform mean in scope, done, not done, acknowledged, pending or left out.
- The column headers, if your platform's exports name them differently: map them once and keep the map.
- Whether your platform marks evidence as Missing, Expired or something else, and how those words map to the evidence statuses above.
- Who runs the list, who reads it, and who answers for policies whose owner has left.
- Which exports the assistant may read in ChatGPT, Claude, Copilot or Gemini.

## Version notes

- 0.1.0, 1 December 2026. Written by FullyPowered AI. Run once in Claude against its own example (record: `public/trial.md`, 1 December 2026). That run did not exercise the stop conditions, a renamed column, a section whose export is not supplied, a changed window or the declining cases. The edits made after the trial were not run again. Not yet tested in a client environment. None of the proposed acceptance tests has been run beyond what the example exercises.
