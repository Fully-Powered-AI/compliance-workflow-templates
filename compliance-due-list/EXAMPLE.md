# Compliance due list: an example

*Illustrative example with sample data.* A monthly due list at an illustrative 85-person payments software company that keeps its policies, control tests and staff attestations in one compliance platform. The company, its records, its roles and its staff exist nowhere; staff are shown as Staff A to Staff F.

## What was supplied

**Settings:** review date 2026-11-30. Lead: Compliance lead. Window 30 days. Policy statuses in scope: Published, Approved, Active; left out: Draft, Retired, Archived. Test statuses done: Completed; not done: Not started, In progress, Overdue; left out: Not applicable, Retired. Attestation statuses acknowledged: Acknowledged; pending: Pending, Not started, Sent, Overdue; left out: Exempt, Not required.

**People list (sample):**

| Person or role | Active |
|---|---|
| Security lead | Yes |
| IT manager | Yes |
| Data protection lead | Yes |
| Operations director | No |
| People lead | Yes |
| Infrastructure lead | Yes |
| Engineering manager | Yes |
| Staff A | Yes |
| Staff B | Yes |
| Staff C | No |
| Staff D | Yes |
| Staff E | Yes |
| Staff F | Yes |

**Policy export (sample),** 7 policies. The header is row 1, so P-01 is row 2 and P-07 is row 8.

| Policy ID | Policy name | Owner | Status | Last reviewed | Next review due | Review frequency |
|---|---|---|---|---|---|---|
| P-01 | Information security policy | Security lead | Published | 2025-11-20 | 2026-11-20 | Annual |
| P-02 | Acceptable use policy | IT manager | Published | 2025-12-15 | 2026-12-15 | Annual |
| P-03 | Data retention policy | Data protection lead | Published | 2025-06-02 | 2026-06-02 | Annual |
| P-04 | Business continuity policy | Operations director | Published | 2025-03-01 | 2027-03-01 | Every two years |
| P-05 | Clean desk policy | | Published | | | Annual |
| P-06 | Remote working policy | People lead | Draft | | | Annual |
| P-07 | Incident response policy | Security lead | Published | 2025-12-30 | 2026-12-30 | Annual |

**Control test export (sample),** 8 tests. T-101 is row 2 and T-108 is row 9.

| Test ID | Control ID | Control name | Test name | Owner | Test status | Last tested | Next test due | Evidence expected | Evidence status |
|---|---|---|---|---|---|---|---|---|---|
| T-101 | AC-01 | Access reviews | Quarterly access review | IT manager | Completed | 2026-10-05 | 2027-01-05 | Signed access review export | Missing |
| T-102 | AC-02 | Joiner and leaver process | Leaver sample check | People lead | Not started | 2026-05-10 | 2026-11-10 | Leaver tickets sample | |
| T-103 | BC-01 | Backups | Backup restore test | Infrastructure lead | In progress | 2026-06-14 | 2026-12-14 | Restore test record | Missing |
| T-104 | CM-01 | Change management | Change approval sample | Engineering manager | Completed | 2026-11-02 | 2027-02-02 | Change tickets sample | Attached |
| T-105 | VM-01 | Vulnerability management | Scan review | Security lead | Completed | 2026-09-01 | 2026-12-01 | Scan report | Expired |
| T-106 | IR-01 | Incident response | Tabletop exercise | Security lead | Not applicable | | | | |
| T-107 | HR-01 | Security awareness training | Training completion check | People lead | Completed | 2026-08-20 | | Training completion report | Attached |
| T-108 | AC-01 | Access reviews | Privileged access review | Former IT contractor | Overdue | 2026-04-01 | 2026-10-01 | Admin account list | Missing |

**Attestation export (sample),** 10 rows. The first row is row 2 and the last is row 11.

| Policy ID | Policy name | Person | Department | Assigned date | Due date | Status | Acknowledged date |
|---|---|---|---|---|---|---|---|
| P-01 | Information security policy | Staff A | Engineering | 2026-10-01 | 2026-10-31 | Acknowledged | 2026-10-12 |
| P-01 | Information security policy | Staff B | Engineering | 2026-10-01 | 2026-10-31 | Pending | |
| P-01 | Information security policy | Staff C | Sales | 2026-10-01 | 2026-10-31 | Pending | |
| P-01 | Information security policy | Staff D | Finance | 2026-10-01 | 2026-10-31 | Acknowledged | 2026-11-04 |
| P-01 | Information security policy | Staff E | Support | 2026-10-01 | 2026-10-31 | Exempt | |
| P-02 | Acceptable use policy | Staff A | Engineering | 2026-11-16 | 2026-12-15 | Pending | |
| P-02 | Acceptable use policy | Staff B | Engineering | 2026-11-16 | 2026-12-15 | Acknowledged | |
| P-07 | Incident response policy | Staff E | Support | 2026-11-02 | 2026-11-30 | Pending | |
| P-07 | Incident response policy | Staff D | Finance | 2026-11-02 | 2026-11-29 | Pending | |
| P-09 | Expense policy | Staff F | Finance | 2026-09-01 | 2026-09-30 | Pending | |

## What came back

```
COMPLIANCE DUE LIST: 2026-11-30

For: Compliance lead. Prepared 2026-11-30 from the policy export, control test export and attestation export and the people list supplied. Exports not supplied: none.

Inputs checked.
Policies: 7 rows. Left out by status: 1 (Draft: P-06). In scope: 6. On at least one list: 6 (P-01, P-02, P-03, P-04, P-05, P-07). In record gaps only: 0 (none). On no list: 0 (none). Due after the window: P-04, 2027-03-01.
Control tests: 8 rows. Left out by status: 1 (Not applicable: T-106). Not left out: 7. On at least one list: 5 (T-101, T-102, T-103, T-105, T-108). In record gaps only: 1 (T-107). On no list: 1 (T-104). Due after the window: T-101, 2027-01-05; T-104, 2027-02-02.
Attestations: 10 rows. Left out by status: 1 (Exempt: P-01 Staff E). Not left out: 9: acknowledged 3; pending not yet due 2; pending past due 4. On at least one list: 4. In record gaps only: 1. On no list: 4.
Settings: window 30 days (to 2026-12-30, both ends included); policy statuses in scope Published, Approved, Active, left out Draft, Retired, Archived; test statuses done Completed, not done Not started, In progress, Overdue, left out Not applicable, Retired; attestation statuses acknowledged Acknowledged, pending Pending, Not started, Sent, Overdue, left out Exempt, Not required. Defaults used: none.

Dates, owners and evidence are as the platform records them. The order of the sections is fixed and is not a ranking. Compliance lead sets priorities.

1. POLICY REVIEWS OVERDUE
P-03 (row 4), "Data retention policy", owner Data protection lead: review due 2026-06-02, 181 days past due; last reviewed 2025-06-02.
P-01 (row 2), "Information security policy", owner Security lead: review due 2026-11-20, 10 days past due; last reviewed 2025-11-20.

2. POLICY REVIEWS COMING UP (TO 2026-12-30)
P-02 (row 3), "Acceptable use policy", owner IT manager: review due 2026-12-15, in 15 days; last reviewed 2025-12-15.
P-07 (row 8), "Incident response policy", owner Security lead: review due 2026-12-30, in 30 days; last reviewed 2025-12-30.

3. CONTROL TESTS OVERDUE
T-108 (row 9), control AC-01 "Access reviews", test "Privileged access review", owner Former IT contractor: next test due 2026-10-01, 60 days past due; status Overdue; last tested 2026-04-01; evidence expected "Admin account list", evidence status Missing.
T-102 (row 3), control AC-02 "Joiner and leaver process", test "Leaver sample check", owner People lead: next test due 2026-11-10, 20 days past due; status Not started; last tested 2026-05-10; evidence expected "Leaver tickets sample", evidence status blank.

4. CONTROL TESTS COMING UP (TO 2026-12-30)
T-105 (row 6), control VM-01 "Vulnerability management", test "Scan review", owner Security lead: next test due 2026-12-01, in 1 day; status Completed; last tested 2026-09-01; evidence expected "Scan report", evidence status Expired.
T-103 (row 4), control BC-01 "Backups", test "Backup restore test", owner Infrastructure lead: next test due 2026-12-14, in 14 days; status In progress; last tested 2026-06-14; evidence expected "Restore test record", evidence status Missing.

5. TESTED WITHOUT THE EXPECTED EVIDENCE
T-101 (row 2), control AC-01 "Access reviews", test "Quarterly access review", owner IT manager: status Completed, last tested 2026-10-05; evidence expected "Signed access review export", evidence status Missing.
T-105 (row 6), control VM-01 "Vulnerability management", test "Scan review", owner Security lead: status Completed, last tested 2026-09-01; evidence expected "Scan report", evidence status Expired.

6. ATTESTATIONS STILL NOT ACKNOWLEDGED AFTER THE DUE DATE
P-01 "Information security policy", policy owner Security lead: 2 not acknowledged.
- Staff B, Engineering: due 2026-10-31, 30 days past due.
- Staff C, Sales: due 2026-10-31, 30 days past due; marked not active.
P-07 "Incident response policy", policy owner Security lead: 1 not acknowledged.
- Staff D, Finance: due 2026-11-29, 1 day past due.
P-09 "Expense policy", policy not in the policy export: 1 not acknowledged.
- Staff F, Finance: due 2026-09-30, 61 days past due.

7. NO CURRENT OWNER
P-04 (row 5), "Business continuity policy": owner "Operations director", marked not active in the people list. Due 2027-03-01.
P-05 (row 6), "Clean desk policy": owner blank. No due date.
T-108 (row 9), "Privileged access review": owner "Former IT contractor", not in the people list. Due 2026-10-01.

8. RECORD GAPS
Policies with no next review due: P-05 (row 6), frequency recorded "Annual".
Tests with no next test due: T-107 (row 8).
Done tests with no last tested date: none.
Done tests with evidence expected but marked Not required: none.
Attestation status and acknowledged date disagree: P-02, Staff B (row 8), status Acknowledged, acknowledged date blank.
Pending attestations with no due date: none.
Tests with status Overdue but next test due on or after the review date: none.
Attestations with status Overdue but due on or after the review date: none.
Attestations for a policy not in the policy export: P-09 "Expense policy" (row 11).
Same policy assigned to the same person more than once: none.

9. QUESTIONS
1. To Security lead, on P-01, "Information security policy": review due 2026-11-20, 10 days past due; last reviewed 2025-11-20. Has the review been done, and if so, where is it recorded? If not, what date do you now expect?
2. To IT manager, on P-02, "Acceptable use policy": review due 2026-12-15, in 15 days. What date do you now expect the review to be done?
3. To Data protection lead, on P-03, "Data retention policy": review due 2026-06-02, 181 days past due; last reviewed 2025-06-02. Has the review been done, and if so, where is it recorded? If not, what date do you now expect?
4. To Compliance lead, on P-04, "Business continuity policy": owner "Operations director" is marked not active in the people list; review due 2027-03-01. Who owns this policy now?
5. To Compliance lead, on P-05, "Clean desk policy": owner blank; no next review due recorded; frequency recorded "Annual". Who owns this policy, and what review date was agreed?
6. To Security lead, on P-07, "Incident response policy": review due 2026-12-30, in 30 days. What date do you now expect the review to be done?
7. To IT manager, on T-101, "Quarterly access review": status Completed, last tested 2026-10-05; evidence expected "Signed access review export", evidence status Missing. Where is the evidence for this test kept?
8. To People lead, on T-102, "Leaver sample check": next test due 2026-11-10, 20 days past due; status Not started. Where does the test stand, and what date do you now expect it to be done?
9. To Infrastructure lead, on T-103, "Backup restore test": next test due 2026-12-14, in 14 days; status In progress; evidence expected "Restore test record", evidence status Missing. What date do you now expect the test to be done, and where will its evidence be kept?
10. To Security lead, on T-105, "Scan review": next test due 2026-12-01, in 1 day; status Completed, last tested 2026-09-01; evidence expected "Scan report", evidence status Expired. What date do you now expect the next test to be done, and is there current evidence for the last one?
11. To People lead, on T-107, "Training completion check": status Completed, last tested 2026-08-20; no next test due recorded. What next test date was agreed?
12. To Compliance lead, on T-108, "Privileged access review": owner "Former IT contractor" is not in the people list; next test due 2026-10-01, 60 days past due; status Overdue; evidence expected "Admin account list", evidence status Missing. Who owns this test now, and where does it stand?
13. To Security lead, on attestations for P-01, "Information security policy": Staff B and Staff C have not acknowledged by 2026-10-31; Staff C is marked not active. Has either acknowledged outside the platform, is either exempt, or has either left?
14. To IT manager, on attestations for P-02, "Acceptable use policy": Staff B is recorded as Acknowledged with no acknowledged date. When was it acknowledged, and where is that recorded?
15. To Security lead, on attestations for P-07, "Incident response policy": Staff D has not acknowledged by 2026-11-29. Has Staff D acknowledged outside the platform, or is Staff D exempt?
16. To Compliance lead, on attestations for P-09, "Expense policy": the policy is not in the policy export; Staff F has not acknowledged by 2026-09-30. Which policy is this, who owns it, and is the assignment still current?

Prepared from the platform's exports only. Compliance lead decides priorities, follow-up and every change to a record. This list judges no control, says nothing about whether the organisation is compliant or secure, and changes no record.
```

## How the figures were worked out

- Window end: 2026-11-30 plus 30 days is 2026-12-30, both ends included, so P-07, due on 2026-12-30, is coming up in 30 days.
- Policy days past due, from 2026-11-30: P-03, 28 days left in June after the 2nd, plus 31, 31, 30, 31 and 30, makes 181. P-01, 10. Days to due: P-02, 15; P-07, 30.
- Control test days: T-108, 30 days left in October after the 1st, plus 30, makes 60. T-102, 20. T-105, 1. T-103, 14.
- Attestation days past due: Staff B and Staff C on P-01, 31 October to 30 November, 30. Staff D on P-07, 1. Staff F on P-09, 30 September to 30 November is 31 + 30 = 61.
- Staff E on P-07 is due on 2026-11-30, the review date, so is counted as pending not yet due, not listed. So is Staff A on P-02, due 2026-12-15.
- Staff D's acknowledgement of P-01 on 2026-11-04 came after its due date; it is counted as acknowledged and not listed.
- T-103 shows evidence status Missing, but it is not done, so it is in section 4 and not in section 5. T-105 is done with expired evidence and due tomorrow, so it is in sections 4 and 5.
- T-104 is done, with its evidence attached and its next test due after the window: on no list. T-107 has its evidence attached but no next test due: in record gaps only.
- Policies: 6 on a list + 0 + 0 = 6 in scope; 6 + 1 left out = 7. Tests: 5 + 1 + 1 = 7; 7 + 1 left out = 8. Attestations: 3 acknowledged (Staff A and Staff D on P-01, Staff B on P-02) + 2 pending not yet due + 4 pending past due = 9; on a list 4 + record gaps only 1 (Staff B on P-02) + on no list 4 (Staff A and Staff D on P-01, Staff A on P-02, Staff E on P-07) = 9; 9 + 1 left out = 10.
