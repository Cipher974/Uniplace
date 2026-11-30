# Test design

At least 10 test cases for each of the three primary modules: APP, OFF, INT. Expected results come from the Requirements and the Engine contract.
Preconditions assume a reset system unless stated. Actual result, status, automated test and issue are filled in after execution.

## Test case matrix

| Test case ID | Requirement | Module | Level | Technique | Preconditions | Steps | Test data | Expected result | Actual result | Status | Automated test | Issue |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-APP-001 | APP-01 | Applications | System | Black-box: boundary value analysis | student.amal; open posting she is eligible for and has not applied to | Enter the letter and submit; reset between accepted values | Letters of 99 and 100 characters | 99 refused with the reason; 100 accepted |  |  |  |  |
| TC-APP-002 | APP-01 | Applications | System | Black-box: boundary value analysis | As TC-APP-001 | Submit each letter; for 2001, first remove the maxlength attribute with browser developer tools | Letters of 2000 and 2001 characters (also send 2001 outside the form) | 2000 accepted; 2001 refused |  |  |  |  |
| TC-APP-003 | APP-02 | Applications | Integration | Black-box: boundary value analysis | GOOD student with 4 active applications | Submit a 5th, then a 6th | Default limit 5 | 5th accepted; 6th refused |  |  |  |  |
| TC-APP-004 | APP-02 | Applications | System | White-box: branch coverage of ApplicationService.activeLimitFor | A student in PROBATION standing (coordinator sets GPA below 2.00) with 1 active application | Submit a 2nd application, then a 3rd | Default limit 2 | 2nd accepted; 3rd refused |  |  |  |  |
| TC-APP-005 | APP-03 | Applications | System | White-box: condition coverage of the duplicate check in ApplicationService.submit | Student with an application to an open posting | Apply again when the first is active, WITHDRAWN, then REJECTED | One posting, three states | Refused when active; accepted after WITHDRAWN or REJECTED |  |  |  |  |
| TC-APP-006 | APP-06 | Applications | System | White-box: transition coverage of ApplicationStateMachine | SUBMITTED application open in two recruiter tabs | Reject in tab 1; without refreshing, shortlist in tab 2 with a justification | REJECTED to SHORTLISTED | Refused; the application stays REJECTED |  |  |  |  |
| TC-APP-007 | APP-07 | Applications | System | White-box: branch and boundary coverage of ApplicationService.shortlist | SUBMITTED applications; coordinator can change the shortlist threshold | Set the threshold relative to each score, then shortlist without a justification | Score = threshold - 1, threshold, threshold + 1 | Below: refused. Equal and above: shortlisted |  |  |  |  |
| TC-APP-008 | APP-08, APP-06 | Applications | System | Black-box: state transition testing | OFFERED application open in two student tabs | Accept in tab 1; without refreshing, click Withdraw application in tab 2 | Accepted application | The withdrawal is refused; the application stays ACCEPTED |  |  |  |  |
| TC-APP-009 | SEC-05, USR-05 | Applications | System | Black-box: access control (error guessing) | Know the ID of another student's application | Log in as student.amal and open /applications/{id} | Another student's ID | Access-denied page that reveals nothing about the record |  |  |  |  |
| TC-APP-010 | USA-06, APP-04 | Applications | System | Black-box: equivalence partitioning | Student not eligible, or at the application limit | Type a valid letter and submit | 150-character letter | Refused with every reason; the letter stays on the form |  |  |  |  |
| TC-APP-011 | APP-05 | Applications | System | Black-box: error guessing | As TC-APP-001 | Double-click Submit, then refresh | Valid letter | Exactly one application is created |  |  |  |  |
| TC-APP-012 | APP-09 | Applications | System | Black-box: decision table | Posting with several applications, including equal scores | Open Candidate ranking as the recruiter | Seats free: 1 or more | Ordered by score, then GPA, then submission time; only as many marked within seats as seats are free |  |  |  |  |
| TC-APP-013 | APP-10 | Applications | System | Black-box: boundary value analysis | More than 20 applications (generate test data if needed) | As coordinator, filter by state and move between pages | 20 and 21 matching records | At most 20 per page; the 21st is on page 2; filter is kept |  |  |  |  |
| TC-OFF-001 | OFF-01 | Offers | System | Black-box: boundary value analysis | INTERVIEW application with no offer | Issue an offer as the recruiter | Allowance = posting allowance + 0.01, then exactly the posting allowance | Higher refused; equal accepted, application becomes OFFERED |  |  |  |  |
| TC-OFF-002 | OFF-01 | Offers | System | White-box: branch coverage of date and hours checks in OfferService.issue | INTERVIEW application with no offer | Submit the offer form once per invalid value | Start 1 day before posting; end 1 day after; end before start; hours 9 and 41 | Each is refused and no offer is saved |  |  |  |  |
| TC-OFF-003 | OFF-02 | Offers | System | White-box: path coverage of OfferService.responseDeadline | INTERVIEW application; setting 72 hours | Issue an offer and compare Issued with Answer by | One offer issued after 00:00 | Answer by is exactly 72 hours after Issued |  |  |  |  |
| TC-OFF-004 | OFF-02 | Offers | System | White-box: branch coverage of OfferService.expireOverdue | Pending offer past its response deadline (set Offer response time to 0 before issuing) | Wait for the expiry job, then open the application | Setting 0 hours | Offer EXPIRED; application WITHDRAWN |  |  |  |  |
| TC-OFF-005 | OFF-03 | Offers | System | Black-box: state transition testing | Student with an offer and other active applications; posting with 1 seat and other applicants | Accept the offer | One seat | Application ACCEPTED; student's other active applications WITHDRAWN; posting FILLED; other applicants REJECTED |  |  |  |  |
| TC-OFF-006 | OFF-04 | Offers | System | White-box: concurrency test of OfferService.accept | Two pending offers for a 1-seat posting | Click Accept in two separate browsers at the same moment; repeat after a reset | Two students | Exactly one succeeds; the other gets an explanation |  |  |  |  |
| TC-OFF-007 | OFF-05 | Offers | API | Black-box: decision table | Engine running | POST /api/v1/allowance | 3000/month, 2027-01-01 to 2027-03-31, 40 h, lateDays 0; then 29 h | 40 h: total 9900.00. 29 h: total 9000.00 |  |  |  |  |
| TC-OFF-008 | OFF-05 | Offers | API | Black-box: boundary value analysis | Engine running | POST /api/v1/allowance | 3000/month, same dates, 40 h, lateDays 0, 1, 7, 8, 29 | 9900.00, 9405.00, 9405.00, 8910.00, 7920.00 |  |  |  |  |
| TC-OFF-009 | OFF-05 | Offers | API | Black-box: equivalence partitioning | Engine running | POST /api/v1/allowance | (a) 4900/month, 2027-01-01 to 2027-01-31, 40 h; (b) 3000/month, 2027-01-01 to 2027-02-15, 20 h; lateDays 0 | (a) 5000.00; (b) 4500.00 |  |  |  |  |
| TC-OFF-010 | USA-05 | Offers | System | Black-box: use case testing | Student with a pending offer | Click Decline, then cancel the confirmation | Pending offer | A confirmation is asked; cancelling changes nothing |  |  |  |  |
| TC-OFF-011 | SEC-05, USR-05 | Offers | System | Black-box: access control (error guessing) | Offer belonging to a QTech application | As recruiter.gulfbank, open that application; as another student, try to accept the offer | Other user's IDs | Both refused with an access-denied page; offer unchanged |  |  |  |  |
| TC-OFF-012 | OFF-06 | Offers | System | Black-box: decision table | An accepted offer | Open the application as the student, coordinator and recruiter | Three roles | Statement with every line visible to student and coordinator, not to the recruiter |  |  |  |  |
| TC-OFF-013 | OFF-07 | Offers | System | Black-box: equivalence partitioning | Accepted placement whose start date is in the future | As coordinator, record the agreement date | Today, then tomorrow | Today: accepted, no penalty. Tomorrow: refused as a future date |  |  |  |  |
| TC-INT-001 | INT-01 | Interviews | System | Black-box: use case testing | SHORTLISTED application | Schedule an interview | Free Sunday, 10:00 to 11:00, a location | Interview saved; application becomes INTERVIEW; student notified |  |  |  |  |
| TC-INT-002 | INT-02, INT-05 | Interviews | API | Black-box: boundary value analysis | Engine running | POST /api/v1/schedule/validate | 2027-01-10 from 10:00 for 14, 15, 120, 121 minutes (+03:00) | Invalid, valid, valid, invalid |  |  |  |  |
| TC-INT-003 | INT-02 | Interviews | API | Black-box: boundary value analysis | Engine running | POST /api/v1/schedule/validate | 2027-01-10: 07:59-09:00, 08:00-09:00, 17:00-18:00, 17:01-18:01 (+03:00) | Invalid, valid, valid, invalid |  |  |  |  |
| TC-INT-004 | INT-02 | Interviews | API | Black-box: equivalence partitioning | Engine running | POST /api/v1/schedule/validate | 10:00-11:00 on 2027-01-07 (Thu), 08 (Fri), 09 (Sat), 10 (Sun) | Valid, invalid, invalid, valid |  |  |  |  |
| TC-INT-005 | INT-03 | Interviews | API | Black-box: boundary value analysis | Engine running | Validate against an existing 10:00-11:00 slot, in each slot list | Candidates 11:00-12:00 and 10:59-11:59 | Back-to-back valid; overlap invalid |  |  |  |  |
| TC-INT-006 | INT-03, INT-05 | Interviews | System | White-box: data flow: slots built in InterviewService.schedule | Recruiter and student each have an interview | Schedule through the Portal at an overlapping time and at a back-to-back time | Same day, Qatar time | Overlap refused for either person; back-to-back accepted |  |  |  |  |
| TC-INT-007 | INT-01 | Interviews | System | White-box: branch coverage of InterviewService.schedule | Applications in SUBMITTED and SHORTLISTED | Trigger each refusal; use two tabs for the wrong state and developer tools for 201 characters | Wrong state; missing time; blank location; 201 characters; end = start | Each refused; nothing saved |  |  |  |  |
| TC-INT-008 | INT-04 | Interviews | System | White-box: branch coverage of cancel and requestReschedule | INTERVIEW application open in two tabs for each role | Request a reschedule in both tabs; cancel the interview in both recruiter tabs | One application | Second request refused; cancel returns to SHORTLISTED; second cancel refused |  |  |  |  |
| TC-INT-009 | REL-01, INT-05 | Interviews | System | Black-box: fault injection | SHORTLISTED application; Engine stopped | Schedule a valid interview | Valid slot | Refused with a clear message; nothing saved |  |  |  |  |
| TC-INT-010 | USA-01 | Interviews | System | Black-box: equivalence partitioning | SHORTLISTED application | Schedule on a Friday | 10:00-11:00 | Refused, naming the rule and the value |  |  |  |  |

## Requirement to test traceability matrix

| Requirement | Test cases | Automated tests | Issues found | Covered? |
| --- | --- | --- | --- | --- |
| APP-01 | TC-APP-001, TC-APP-002 |  |  |  |
| APP-02 | TC-APP-003, TC-APP-004 |  |  |  |
| APP-03 | TC-APP-005 |  |  |  |
| APP-04 | TC-APP-010 |  |  |  |
| APP-05 | TC-APP-011 |  |  |  |
| APP-06 | TC-APP-006, TC-APP-008 |  |  |  |
| APP-07 | TC-APP-007 |  |  |  |
| APP-08 | TC-APP-008 |  |  |  |
| APP-09 | TC-APP-012 |  |  |  |
| APP-10 | TC-APP-013 |  |  |  |
| INT-01 | TC-INT-001, TC-INT-007 |  |  |  |
| INT-02 | TC-INT-002, TC-INT-003, TC-INT-004 |  |  |  |
| INT-03 | TC-INT-005, TC-INT-006 |  |  |  |
| INT-04 | TC-INT-008 |  |  |  |
| INT-05 | TC-INT-002, TC-INT-006, TC-INT-009 |  |  |  |
| OFF-01 | TC-OFF-001, TC-OFF-002 |  |  |  |
| OFF-02 | TC-OFF-003, TC-OFF-004 |  |  |  |
| OFF-03 | TC-OFF-005 |  |  |  |
| OFF-04 | TC-OFF-006 |  |  |  |
| OFF-05 | TC-OFF-007, TC-OFF-008, TC-OFF-009 |  |  |  |
| OFF-06 | TC-OFF-012 |  |  |  |
| OFF-07 | TC-OFF-013 |  |  |  |
| REL-01 | TC-INT-009 |  |  |  |
| SEC-05 | TC-APP-009, TC-OFF-011 |  |  |  |
| USA-01 | TC-INT-010 |  |  |  |
| USA-05 | TC-OFF-010 |  |  |  |
| USA-06 | TC-APP-010 |  |  |  |
| USR-05 | TC-APP-009, TC-OFF-011 |  |  |  |
