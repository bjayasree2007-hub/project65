# Ensemble PRD Creation Instructions
## Student Attendance Monitoring and Early Warning — v1.0
**Purpose:** Feed this instruction file to Ensemble's PRD creation/refinement workflow. Produce a product requirements document, not a technical design or implementation. Preserve the confirmed meeting decisions below. Identify unresolved product decisions explicitly, rather than assuming they are approved.

## 1. Problem and outcome
Students may fall below the college's minimum monthly attendance requirement without realizing it until too late. Build a simple monthly attendance monitoring and email-warning system so eligible students are informed in time to improve their attendance. The V1 outcome is an automated, accurate, targeted warning, not a punitive or disciplinary process.

## 2. Users and scope
- College-authorized staff/admin: maintain student records, each student's registered Gmail address, attendance records, working-day calendar and configurable alert settings; review workflow results.
- Student: receives a private email when eligible; no student portal, login, SMS, parent notifications or manual attendance device required for V1.
- Authorized automation: performs daily evaluation using official attendance and calendar information and sends an approved warning to individual registered student Gmail IDs only if eligible.
- Data maintenance and notification history are in scope. Analytics dashboards, marks, fees, biometrics, GPS, prediction of absence and other unrelated modules are out of scope.

## 3. Confirmed business rules
1. Monitor each student's **overall monthly attendance** for the current calendar month, not subject-specific or semester cumulative attendance. Aggregate that student's eligible recorded attendance opportunities within the month. Reset the reporting period when the month changes.
2. The attendance cutoff is configurable, default **70%**. A student with attendance strictly less than the active threshold qualifies; exactly 70% or more does not. Do not hardcode the value or send unnecessary emails to compliant students.
3. Daily evaluation begins only **after completion of the first 20 actual college working days in the month** (default 20; make the day count adjustable if needed to preserve recovery time). Do not count holidays, weekends or other non-working days unless the college calendar explicitly marks them as working. Day 20 is eligible only after that day's attendance is finalized. Do not alert before then.
4. Run the evaluation daily after finalized attendance; on non-working days do not increase the working-day counter. Evaluate only finalized data. Do not send based on missing, incomplete or invalid attendance records.
5. Send an individualized Gmail-addressed warning only to an eligible student. Include the month, attendance percentage, configured threshold, attended versus held classes, and constructive guidance to improve attendance. No CC/BCC to other students and no disclosure of classmates' records.
6. Prevent repeated or duplicate notifications. Recommended V1 default: one provider-accepted alert per student per month, with daily checks continuing to identify newly eligible students; retry failed delivery safely. Confirm this frequency as a product decision if the college instead wants a controlled repeat reminder following recovery and decline. Never resend merely because a workflow was rerun.
7. If an authoritative remaining class schedule is available, calculate how many remaining classes the student must attend to meet the threshold. If the threshold cannot be reached even with perfect attendance in the remaining classes, state that accurately and recommend contacting staff. If the schedule is unavailable, do not invent remaining classes or promise recovery. Twenty working days can leave fewer than ten calendar days; warn the admin if the month contains fewer than 20 eligible days and allow the trigger to be configured earlier rather than silently changing it.
8. Students with no finalized eligible classes are "insufficient data", not 0% attendance. A missing or invalid email must be recorded for admin correction, not guessed.
9. Maintain visibility of evaluation outcomes (eligible, not eligible, deferred, duplicated, sent, delivery failure). Use actual delivery status, not just workflow execution success.

## 4. Attendance data and decision policy
Required business information: unique student identifier, name, registered Gmail address, status/enrollment; approved college calendar including working days, holidays and cancellations; held class sessions and individual attendance; finalized/complete status; monthly period; active configurable cutoff, working-day trigger, and notification history. 
Recommended V1 formula (confirm college treatment of excused leave and cancelled classes): attendance percentage = finalized attended class sessions / finalized held eligible class sessions × 100. Compare the precise value, not rounded display values. Cancelled/non-required sessions do not enter the denominator; absence is explicit rather than inferred from missing entry. Staff corrections must be reflected at the next check. The system should not guess undefined attendance policy. 
If the remaining schedule is known, show recovery guidance as an estimate based on the confirmed schedule and the active threshold. No automatic change of student attendance or policy by the agent.

## 5. User journeys
A. Admin adds student records and Gmail addresses, defines working calendar, enters or imports attendance, finalizes records, and configures threshold. 
B. Scheduled daily check: verify month/calendar/attendance completeness, confirm 20 completed working days, calculate each student percentage, determine eligible students and suppress duplicates, send personal warnings, record outcomes.
C. Student reads their own warning and attends remaining classes to improve attendance; no warning is sent to a compliant student.
D. Admin reviews exceptions and delivery records, corrects incomplete data and runs a safe retry.
Describe expected UI or user interactions only as necessary; do not prescribe technology in PRD.

## 6. Mandatory demo and acceptance criteria
Use synthetic student data only with fictional IDs and non-routable example addresses (not actual student Gmail accounts). Simulate email delivery for all demonstrations unless an authorized test inbox has been explicitly supplied. 
Seed a demo month with at least 20 completed actual working days, several non-working days and a confirmed remaining schedule. For example, two held sessions per completed day yield 40 sessions after day 20 and four additional scheduled sessions for a simple recovery illustration.
| Case | Attended / held | Expected on finalized working day 20, default 70% |
|---|---:|---|
| S001 | 27/40 (67.5%) | Eligible; simulate one personal warning; four of four remaining sessions needed |
| S002 | 28/40 (70%) | No alert; exact boundary |
| S003 | 32/40 (80%) | No alert |
| S004 | 20/40 (50%) | Eligible; threshold unattainable from four remaining sessions, if schedule confirmed |
| S005 | no finalized eligible sessions | No alert; insufficient data |
| S006 | 26/40 (65%), no valid recipient | No send; exception logged |
Mandatory additional cases: day 19 (no send), day 20 before finalization (no send), day 20 after close (eligible only below threshold), holiday excluded, short month, changed cutoff to 75% (70% becomes eligible), changed trigger, duplicate runs, failed delivery and safe retry, corrected data, new month/reset, invalid data, missing schedule and unauthorized recipients. Report measured results and expected outcome for each; do not send real emails during development. The demo records must be part of the deliverable, not an optional nice-to-have.

## 7. PRD output contract
Produce a structured PRD: outcome, personas, scope/non-scope, data requirements, numbered functional requirements, business rules, user journeys, nonfunctional expectations (accuracy, privacy, reliability, traceability, maintainability), acceptance criteria, testable demo scenarios, assumptions and decisions. Keep technical stack, endpoints, database schema and agent implementation in the TRD. 
Open decisions to confirm without blocking first draft: attendance unit (proposed classes) and excused leave rule, exact daily run time after finalization, one-alert-per-month default versus controlled re-alerting, recovery guidance available schedule source, college-approved recipient and sender policy. No new scope without approval.
